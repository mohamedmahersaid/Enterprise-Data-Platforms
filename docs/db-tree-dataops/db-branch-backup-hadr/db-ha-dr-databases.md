---
id: 'db-ha-dr-databases'
title: 'High Availability & Disaster Recovery Patterns for Databases'
level: 'Expert'
forest: 'Databases'
tree: 'Data Operations'
branch: 'Backup, Recovery & HA/DR'
---

# High Availability & Disaster Recovery Patterns for Databases

**Level:** Expert
**Tree:** [Data Operations](../README.md)
**Branch:** [Backup, Recovery & HA/DR](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

High availability (HA) and disaster recovery (DR) address different failure scopes and use different tools, though they are often designed together. **HA** protects against component-level failures within a site (a node crash, storage failure, or process hang) and aims for automatic, fast (seconds to low minutes) recovery with minimal or zero data loss - implemented via clustering (SQL Server AlwaysOn, PostgreSQL Patroni, MySQL Group Replication/Galera), synchronous replication, and automatic failover orchestration. **DR** protects against site-level or regional failures (datacenter loss, natural disaster, large-scale outage) and typically accepts a higher RTO/RPO in exchange for surviving a much larger blast radius - implemented via asynchronous replication to a geographically distant site, backup shipping, or standby infrastructure that must be activated (sometimes manually) during a real disaster.

Common topology patterns include active-passive (a warm standby that only serves traffic during failover, simplest to reason about but wastes standby capacity), active-active (multiple sites accept writes simultaneously, maximizing resource use but requiring conflict resolution or careful partitioning to avoid write conflicts), and read-scale topologies (a single write region with multiple read replicas globally, common for read-heavy applications where write latency to a single region is acceptable). The **CAP theorem** underlies these trade-offs: during a network partition, a distributed database must choose between consistency (reject/delay operations that can't be guaranteed correct) and availability (keep serving, accepting potential inconsistency) - no distributed system can have both simultaneously during a partition, which is why understanding an engine's specific behavior under partition (not just its marketing label) is essential.

DR planning must define not just replication mechanics but the full failover runbook: DNS/traffic redirection, application configuration changes, data reconciliation after a split-brain or stale-DR-promotion event, and a tested failback procedure to return to the primary site once it recovers - failback is frequently the most neglected and error-prone part of DR, since teams rehearse failover far more often than the reverse.

## Architecture and flow

```mermaid
flowchart TD
  subgraph HA[High Availability - Within Site, Automatic]
    P1[Primary] -->|sync replication| S1[Secondary - same DC]
    CLU[Cluster Manager - Patroni/WSFC] -->|health check + auto promote| P1
    CLU --> S1
  end
  subgraph DR[Disaster Recovery - Cross Site]
    P1 -->|async replication, high latency link| DR1[DR Site Standby - Region B]
    DR1 -.manual or automated activation.-> PROMOTE{Promote DR to Primary?}
    PROMOTE -->|Yes: site disaster confirmed| NEWPRI[DR Site becomes Primary]
    NEWPRI -.failback after repair.-> P1
  end
  CAP[CAP Theorem] -.governs behavior during network partition.-> HA
  CAP -.governs behavior during network partition.-> DR
```

## Commands

### Command 1

SQL Server: check AG-level health including primary_recovery_health and secondary_recovery_health across the whole group.

```text
SELECT * FROM sys.dm_hadr_availability_group_states;
```

### Command 2

PostgreSQL/Patroni: list cluster members, roles, and lag - the primary CLI for checking HA cluster state.

```text
patronictl -c /etc/patroni.yml list
```

### Command 3

PostgreSQL/Patroni: perform a controlled, zero-data-loss switchover to a target replica, the standard HA maintenance operation.

```text
patronictl -c /etc/patroni.yml switchover
```

### Command 4

Azure SQL Database: list active geo-replication links and their replication state for a DR-configured database.

```text
az sql db replica list-links -g mygroup -s myserver -n mydb
```

### Command 5

AWS RDS: check read replica / Multi-AZ status information, useful for confirming DR replica health before a failover decision.

```text
aws rds describe-db-instances --db-instance-identifier mydb --query 'DBInstances[0].StatusInfos'
```

## Automation scripts

### dr_failover_readiness_check.py

```python
#!/usr/bin/env python3
# Check DR replica lag against RPO threshold before permitting a failover decision.
# Works against a generic 'lag_seconds' metric exposed by the platform's monitoring API - adapt endpoint per engine.
import sys
import requests

METRICS_URL = "http://monitoring.internal/api/db/dr-replica/lag"
RPO_SECONDS = 300  # 5-minute RPO commitment

def main():
    try:
        resp = requests.get(METRICS_URL, timeout=10)
        resp.raise_for_status()
        lag = resp.json().get("lag_seconds")
    except Exception as exc:
        print(f"ERROR: could not retrieve DR lag metric: {exc}", file=sys.stderr)
        sys.exit(1)

    if lag is None:
        print("ERROR: lag metric missing from response", file=sys.stderr)
        sys.exit(1)

    print(f"Current DR replication lag: {lag}s (RPO commitment: {RPO_SECONDS}s)")
    if lag > RPO_SECONDS:
        print(f"WARNING: failing over now would breach RPO by {lag - RPO_SECONDS}s of potential data loss")
        sys.exit(2)
    print("OK: DR replica is within RPO - failover would meet the data-loss commitment")

if __name__ == "__main__":
    main()
```

## Lab

**Objective:** Model an HA-plus-DR topology locally using PostgreSQL: a synchronous local HA pair and an asynchronous simulated-DR replica, then run and document both a failover and a failback.

### Steps

1. Set up three PostgreSQL instances: primary, local-sync-standby (simulating same-datacenter HA), and remote-async-standby (simulating a DR site, perhaps with artificial network delay via tc/netem to mimic WAN latency).
2. Configure the local standby with synchronous_standby_names on the primary so it must acknowledge writes; leave the remote standby asynchronous.
3. Write a test workload continuously (a small script inserting timestamped rows every second) while observing lag on both standbys.
4. Simulate an HA event: kill the primary and confirm the local sync standby (via Patroni or manual promotion) takes over quickly with zero data loss (compare last row on old primary vs. new primary).
5. Simulate a DR event on the new topology: kill the current primary entirely (as if the whole 'site' is gone) and promote the remote async standby, documenting exactly how many rows (if any) were lost versus the last acknowledged write.
6. Document the RTO (time from failure to the promoted node accepting writes) and RPO (data loss window) observed for both the HA and DR scenarios.
7. Plan and execute a failback: once the original primary is 'repaired' (restarted), reconfigure it as a new standby of the current primary rather than naively bringing it back as primary (which would cause split-brain).
8. Write a one-page runbook summarizing the exact commands and decision points for both failover and failback.

### Validation

The HA failover (sync standby) shows zero row loss when comparing timestamps immediately before and after promotion.,The DR failover (async standby) shows a measurable but bounded row loss consistent with the observed replication lag, demonstrating the RPO trade-off.,RTO is measured and recorded for both scenarios with actual timestamps, not estimated.,The failback procedure successfully reintegrates the original primary as a standby without causing a split-brain (no two nodes accepting writes simultaneously).

## Operational automation

### Automating HA/DR operations

- **Automated HA failover:** Patroni, WSFC/AlwaysOn, or Galera/Group Replication handle HA failover automatically; the automation task is ensuring the surrounding stack (connection strings, proxies, service discovery) reacts without manual intervention, validated by regular chaos-style failover drills.
- **DR readiness monitoring:** run dr_failover_readiness_check.py (or the platform-native equivalent) continuously, feeding an RPO-compliance dashboard so the actual current data-loss exposure is always known before a real disaster forces the decision.
- **Failover decision automation with human gate:** DR failover (unlike HA) is often intentionally kept as a human-approved action given its higher risk (site-wide, potentially involving irreversible decisions like DNS cutover), automated only up to a 'ready to promote, awaiting approval' state with one-click execution.
- **DR drill scheduling:** quarterly automated (or semi-automated) full DR drills that promote the DR replica in an isolated network, validate application functionality, then failback and reconcile - treating DR readiness as continuously tested rather than assumed.
- **Runbook-as-code:** encode the failover and failback sequence as idempotent, parameterized scripts (not a Word document) so execution under incident pressure is consistent and auditable.

## Troubleshooting

### Scenario 1: After a DR failover, some transactions the application believes were committed are missing.

**Likely cause:** The DR replica used asynchronous replication, and the RPO gap (replication lag at the moment of disaster) meant those transactions had not yet reached the DR site.

**Resolution:** This is an expected trade-off of async DR replication, not a bug - the fix is either accepting the documented RPO, tightening it with more frequent replication/smaller lag tolerance, or implementing application-level reconciliation (idempotent replay from an upstream queue/log) to recover the gap from another source of truth if one exists.

### Scenario 2: Two nodes both believe they are primary after a network partition (split-brain).

**Likely cause:** The HA cluster lost quorum communication between sites but both sides independently decided they had enough votes to remain/become primary, often due to a witness or quorum node placed in a way that both partitions could reach it, or a manual promotion during the partition without confirming the old primary was truly down (STONITH not enforced).

**Resolution:** Implement fencing (STONITH - Shoot The Other Node In The Head) so a demoted/isolated node is forcibly prevented from accepting writes, place the quorum witness/tie-breaker in a genuinely independent third location, and never manually promote a DR replica without first confirming (not assuming) the primary is truly unreachable to all clients.

### Scenario 3: Failback after a DR event causes data loss or corruption.

**Likely cause:** The original primary was brought back online and treated as authoritative again without first being resynchronized as a standby of the current (promoted) primary, so its stale data overwrote or conflicted with newer data written during the DR period.

**Resolution:** Always treat the original primary, once recovered, as a new standby needing full resynchronization (or a fresh base backup) from the current primary before it can be considered for a controlled switchback - never simply restart it as primary.

### Scenario 4: DR drill reveals the promoted replica cannot handle production traffic volume.

**Likely cause:** The DR site was sized for cost efficiency assuming it would rarely be used, with smaller compute/storage tiers than production, and nobody validated it under real load until the drill.

**Resolution:** Size DR infrastructure based on required capacity during an actual disaster (not steady-state cost optimization), or use elastic/cloud infrastructure that can scale up rapidly during activation, and include a load test as a standard part of every DR drill.

### Scenario 5: HA automatic failover triggers unnecessarily during a brief network blip, causing a disruptive failover for a non-failure.

**Likely cause:** Health-check timeouts/thresholds are too aggressive relative to normal network jitter, causing false-positive failure detection.

**Resolution:** Tune failure-detection timeouts to be longer than the worst-case expected transient network hiccup while still meeting the RTO requirement, and require multiple consecutive failed health checks (not a single miss) before triggering failover.

## Interview questions

### 1. Distinguish high availability from disaster recovery in terms of scope, tooling, and typical RTO/RPO.

HA addresses component-level failures within a site - a crashed node, a failed disk - with automatic failover in seconds to low minutes and typically zero or near-zero data loss via synchronous replication and cluster managers like Patroni or AlwaysOn. DR addresses site-level or regional disasters, uses geographically distant standbys with asynchronous replication (since synchronous replication over WAN distances would add unacceptable latency), and typically accepts a higher RTO (minutes to hours) and non-zero RPO (seconds to minutes of potential data loss), often requiring a human decision to activate rather than fully automatic failover.

### 2. Explain the CAP theorem's relevance to choosing a database replication topology.

During a network partition between nodes, a distributed system must choose consistency (refuse or delay operations it cannot guarantee are correct across all nodes, sacrificing availability) or availability (keep serving requests on both sides of the partition, risking inconsistent data). A synchronous-commit HA pair effectively favors consistency - the primary blocks writes if it can't confirm the secondary received them. An asynchronous multi-region active-active topology favors availability - all sites keep accepting writes during a partition, requiring conflict resolution afterward. There's no configuration that avoids this trade-off entirely during an actual partition; the choice must be made deliberately per workload.

### 3. What is split-brain and how do cluster managers prevent it?

Split-brain occurs when a network partition causes two nodes to independently believe they are the legitimate primary and both accept writes, leading to diverging, conflicting data that is often very difficult to reconcile. Cluster managers prevent it through quorum-based decision making (a node can only become/remain primary if it can confirm majority agreement) combined with fencing/STONITH mechanisms that forcibly isolate or power-off a node that should be demoted but might otherwise keep accepting traffic, ensuring at most one node can ever act as primary at a time.

### 4. Why is failback often riskier than failover, and how should it be handled?

Failover is heavily rehearsed and often automated because it's the 'exciting' incident-response path; failback - returning to the original primary after it's repaired - is neglected in practice because it happens rarely and under less time pressure, but it carries real risk: if the recovered original primary is brought back as primary without first being resynchronized as a standby of the currently active (promoted) node, its stale data can silently overwrite newer data. Failback should always treat the recovering node as a new standby requiring full resync, followed by a deliberate, low-risk planned switchover rather than an automatic or rushed cutback.

### 5. How would you size and validate a DR site that is rarely used?

Size it for the load it must actually absorb during a real disaster - not scaled down purely for steady-state cost savings - or use elastic infrastructure (cloud auto-scaling) that can grow rapidly on activation while staying cost-efficient when idle. Validate it is production-ready through regular DR drills that include an actual promotion, a realistic load test against the promoted environment, and application-level functional testing, not just confirming replication lag looks healthy on a dashboard, since replication health alone doesn't prove the site can handle real traffic.

## Certification alignment

- DP-300 - Implement high availability and disaster recovery for Azure SQL solutions
- AWS Certified Solutions Architect Professional - multi-region DR architecture patterns
- AZ-305 - Azure Solutions Architect Expert: design business continuity solutions
- CISSP Domain 7 - Security Operations: disaster recovery processes and BCP

## References

- Microsoft Learn: Business continuity and database-level HA/DR overview
- Patroni documentation - patroni.readthedocs.io (failover, switchover)
- AWS Well-Architected Framework - Reliability Pillar: DR strategies
- Google SRE Book - Chapter: Managing Critical State: Distributed Consensus for Reliability

## Suggested video search

database high availability vs disaster recovery architecture CAP theorem explained

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
