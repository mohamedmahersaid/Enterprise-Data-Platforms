---
id: 'db-postgresql-admin-replication'
title: 'PostgreSQL Administration & Streaming Replication'
level: 'Advanced'
forest: 'Databases'
tree: 'Relational'
branch: 'SQL Server & PostgreSQL'
---

# PostgreSQL Administration & Streaming Replication

**Level:** Advanced
**Tree:** [Relational](../README.md)
**Branch:** [SQL Server & PostgreSQL](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

PostgreSQL administration centers on the cluster (a single data directory serving multiple databases), configured through postgresql.conf (memory, WAL, planner settings) and pg_hba.conf (client authentication rules by IP/user/database/method). Key memory settings are shared_buffers (typically 25% of RAM), work_mem (per-sort/hash operation memory), and maintenance_work_mem (for VACUUM and index builds). Autovacuum is essential: PostgreSQL's MVCC model leaves dead tuples behind on update/delete, and autovacuum reclaims space and prevents transaction ID wraparound; disabling or under-tuning it is a leading cause of bloat and outages.

**Streaming replication** ships WAL (Write-Ahead Log) records from a primary to one or more standbys in near real time. A standby runs in continuous recovery, applying WAL as it arrives; setting hot_standby = on allows it to also serve read-only queries. Replication can be asynchronous (default, small replication lag, no primary blocking) or synchronous (synchronous_standby_names forces the primary to wait for standby WAL confirmation, guaranteeing zero data loss at a latency cost). Physical replication slots prevent the primary from recycling WAL segments a standby still needs, avoiding replication breakage from WAL retention gaps, but must be monitored since a disconnected standby with a held slot can fill the primary's disk.

Logical replication (pg_logical / built-in publication-subscription since PG10) replicates at the row/table level, enabling selective replication, cross-version upgrades, and multi-master-adjacent patterns, unlike physical replication which ships the entire cluster byte-for-byte. Tools like Patroni or repmgr add automated failover and leader election on top of native streaming replication, since PostgreSQL itself does not include a built-in failover manager.

## Architecture and flow

```mermaid
flowchart TD
  APP[Application] --> LB[Connection Router / PgBouncer]
  LB -->|writes| PRI[Primary - WAL Generator]
  LB -->|reads| STB1[Hot Standby 1 - hot_standby=on]
  PRI -->|WAL Stream, async| STB1
  PRI -->|WAL Stream, sync| STB2[Standby 2 - synchronous_standby_names]
  PRI --> SLOT[Physical Replication Slot]
  SLOT --> STB1
  SLOT --> STB2
  PAT[Patroni / repmgr] -->|monitors + promotes| PRI
  PAT --> STB1
  PAT --> STB2
```

## Commands

### Command 1

On the primary, list connected standbys, their replication state and sync status.

```text
SELECT client_addr, state, sent_lsn, replay_lsn, sync_state FROM pg_stat_replication;
```

### Command 2

Check whether the local instance is a standby (true) or primary (false).

```text
SELECT pg_is_in_recovery();
```

### Command 3

On a standby, compute replication lag as wall-clock time since the last replayed transaction.

```text
SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;
```

### Command 4

Check replication slot activity and how much WAL is being retained for each slot - critical for catching a stuck slot filling disk.

```text
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal FROM pg_replication_slots;
```

### Command 5

Find tables with the most dead tuples to diagnose autovacuum tuning needs.

```text
SELECT relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;
```

## Automation scripts

### check_pg_replication.sh

```bash
#!/usr/bin/env bash
# Alert if PostgreSQL streaming replication lag exceeds a threshold or a slot is inactive.
set -euo pipefail
PGHOST="${PGHOST:-localhost}"
PGUSER="${PGUSER:-postgres}"
MAX_LAG_SECONDS=30

is_standby=$(psql -h "$PGHOST" -U "$PGUSER" -tAc "SELECT pg_is_in_recovery();")
if [ "$is_standby" = "t" ]; then
  lag=$(psql -h "$PGHOST" -U "$PGUSER" -tAc "SELECT COALESCE(EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp())), 0)::int;")
  echo "Replication lag: ${lag}s"
  if [ "$lag" -gt "$MAX_LAG_SECONDS" ]; then
    echo "ALERT: replication lag ${lag}s exceeds threshold ${MAX_LAG_SECONDS}s"
    exit 2
  fi
else
  echo "This is the primary - checking slot health"
  inactive=$(psql -h "$PGHOST" -U "$PGUSER" -tAc "SELECT count(*) FROM pg_replication_slots WHERE NOT active;")
  if [ "$inactive" -gt 0 ]; then
    echo "ALERT: $inactive inactive replication slot(s) - risk of WAL disk fill"
    exit 2
  fi
fi
echo "OK: replication healthy"
```

## Lab

**Objective:** Deploy a PostgreSQL primary and streaming standby on two home-lab VMs (or Docker containers), then simulate failover with pg_promote.

### Steps

1. Install PostgreSQL 16 on two Linux VMs (apt install postgresql or use the official Docker image).
2. On the primary, create a replication role: CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'labpass'; and add a pg_hba.conf entry allowing the standby's IP.
3. On the primary, create a physical replication slot: SELECT pg_create_physical_replication_slot('standby1_slot');
4. On the standby, stop PostgreSQL, wipe the data directory, and run pg_basebackup -h <primary> -D /var/lib/postgresql/16/main -U replicator -P -R --slot=standby1_slot.
5. Start the standby and confirm it enters recovery mode; set hot_standby = on to allow read queries.
6. Insert rows on the primary and confirm they appear on the standby via SELECT within seconds.
7. Stop the primary to simulate failure, then promote the standby: SELECT pg_promote(); or pg_ctl promote.
8. Point a test application at the promoted standby and confirm it now accepts writes.

### Validation

pg_stat_replication on the primary shows the standby with state = streaming and sync_state = async.,Replication lag reported by pg_last_xact_replay_timestamp stays under a few seconds under light load.,After pg_promote(), pg_is_in_recovery() on the former standby returns false and it accepts INSERT statements.,Data inserted on the primary before the failure is present and intact on the promoted node.

## Operational automation

### Automating PostgreSQL replication operations

- **Automated failover:** deploy Patroni with etcd/Consul/ZooKeeper as the distributed configuration store; Patroni handles leader election, automatic promotion, and re-registers the new primary with HAProxy/PgBouncer, removing manual pg_promote steps.
- **Connection routing:** front the cluster with PgBouncer or HAProxy health-checked against Patroni's REST API so application connection strings never change across failovers.
- **Slot monitoring:** scheduled script (as above) runs every minute; a stuck inactive slot pages on-call before WAL fills the primary's disk.
- **Vacuum automation:** monitor pg_stat_user_tables.n_dead_tup and autovacuum_count via a Prometheus exporter (postgres_exporter) with alerts on tables where dead tuples exceed a percentage of live rows.
- **Base backup rotation:** schedule pg_basebackup or pgBackRest nightly to an object-storage repository, retained per a GFS policy, and combined with continuous WAL archiving for PITR.

## Troubleshooting

### Scenario 1: Standby replication stops with error: requested WAL segment has already been removed.

**Likely cause:** The primary recycled a WAL segment the standby still needed because no replication slot was held, or wal_keep_size was too small.

**Resolution:** Use a physical replication slot (pg_create_physical_replication_slot) so the primary retains WAL until the standby confirms receipt, or increase wal_keep_size as a stopgap, then re-run pg_basebackup to resync the standby.

### Scenario 2: Primary's disk fills up unexpectedly with pg_wal growing unbounded.

**Likely cause:** An inactive replication slot (standby disconnected or decommissioned) is holding WAL indefinitely because the primary will not recycle segments a slot still references.

**Resolution:** Identify inactive slots with pg_replication_slots, drop stale ones with SELECT pg_drop_replication_slot('name'), and add slot-activity monitoring to prevent recurrence.

### Scenario 3: Autovacuum is running constantly but table bloat keeps growing.

**Likely cause:** autovacuum_vacuum_cost_limit is too low for the write rate, or a long-running transaction is holding back the xmin horizon, preventing dead tuples from being reclaimed.

**Resolution:** Check pg_stat_activity for long idle-in-transaction sessions and terminate them, raise autovacuum_vacuum_cost_limit / reduce cost_delay, and consider per-table autovacuum tuning for high-churn tables.

### Scenario 4: Application queries suddenly become very slow after a routine ANALYZE.

**Likely cause:** The query planner picked a different, worse execution plan because updated statistics shifted selectivity estimates, or default_statistics_target is too low for a skewed column.

**Resolution:** Compare EXPLAIN ANALYZE output before/after, raise statistics target on the skewed column with ALTER TABLE ... ALTER COLUMN ... SET STATISTICS, and re-ANALYZE.

### Scenario 5: Patroni repeatedly fails to promote a standby during a real primary outage.

**Likely cause:** The distributed configuration store (etcd) itself lost quorum, or Patroni's health-check TTL is misconfigured relative to network latency, causing flapping.

**Resolution:** Verify etcd/Consul cluster health independently, ensure it has its own odd-numbered quorum across failure domains, and tune Patroni's ttl/loop_wait/retry_timeout to match real-world network conditions.

## Interview questions

### 1. Explain the difference between physical and logical replication in PostgreSQL.

Physical replication ships raw WAL records and reproduces the entire cluster byte-for-byte on the standby, which must run the same major version and cannot be selective. Logical replication decodes WAL into row-level changes and replicates specific tables via publications/subscriptions, allowing selective replication, replication between different PostgreSQL major versions, and use cases like zero-downtime upgrades or feeding a data warehouse.

### 2. Why is autovacuum critical to PostgreSQL health, and what happens if it is neglected?

PostgreSQL's MVCC keeps old row versions (dead tuples) after UPDATE/DELETE instead of overwriting in place. Autovacuum reclaims that space and, critically, freezes old transaction IDs to prevent transaction ID wraparound, which would otherwise force the database into a protective shutdown. Neglecting it causes table and index bloat, degraded query performance, and eventually forced downtime for an emergency VACUUM FREEZE.

### 3. What is a replication slot and what risk does it introduce?

A replication slot is a primary-side marker that tells PostgreSQL not to remove WAL segments or recycle catalog rows still needed by a specific standby or logical subscriber, even if the standby is temporarily disconnected. The risk is that an abandoned or permanently disconnected slot causes the primary to retain WAL indefinitely, which can fill disk and bring the primary down; slot activity must be monitored.

### 4. How does Patroni improve on native PostgreSQL streaming replication?

Native PostgreSQL provides replication mechanics but no automated failover: promoting a standby is a manual pg_promote call. Patroni adds a control plane using a distributed consensus store (etcd/Consul/ZooKeeper) to elect a leader, perform health checks, automatically promote the most caught-up standby on primary failure, and reconfigure the cluster topology, turning PostgreSQL into a self-healing HA cluster.

### 5. A standby's replication lag is growing steadily. How do you diagnose it?

Check pg_stat_replication on the primary for the standby's sent_lsn vs write_lsn/replay_lsn gap to see if the bottleneck is network transfer or WAL replay on the standby. Check standby I/O and CPU saturation, since single-threaded WAL replay can bottleneck on slow storage. Also check for long-running read queries on the standby that block replay via max_standby_streaming_delay conflicts.

## Certification alignment

- EDB PostgreSQL Certified Professional - administration and replication
- AWS Certified Database Specialty - Aurora PostgreSQL and RDS PostgreSQL replication
- DP-300 - Administering relational databases: compare PostgreSQL HA options on Azure
- Linux Foundation LFCS - service configuration and database basics

## References

- PostgreSQL official documentation - postgresql.org/docs (Chapter: High Availability, Load Balancing, and Replication)
- Patroni documentation - patroni.readthedocs.io
- pgBackRest documentation - pgbackrest.org
- PostgreSQL Wiki: Streaming Replication

## Suggested video search

PostgreSQL streaming replication and Patroni failover explained

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
