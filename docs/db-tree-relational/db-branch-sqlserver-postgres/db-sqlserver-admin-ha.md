---
id: 'db-sqlserver-admin-ha'
title: 'SQL Server Administration & AlwaysOn Availability Groups'
level: 'Advanced'
forest: 'Databases'
tree: 'Relational'
branch: 'SQL Server & PostgreSQL'
---

# SQL Server Administration & AlwaysOn Availability Groups

**Level:** Advanced
**Tree:** [Relational](../README.md)
**Branch:** [SQL Server & PostgreSQL](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

SQL Server administration spans instance configuration, security, maintenance, and high availability. Core admin tasks include configuring max server memory (leaving headroom for the OS), tempdb sizing (multiple equally-sized data files to reduce PFS/GAM contention), and setting the recovery model per database (FULL for point-in-time recovery, SIMPLE for dev/test). Maintenance plans or Ola Hallengren's scripts handle index maintenance (REBUILD above 30% fragmentation, REORGANIZE 5-30%), statistics updates, and DBCC CHECKDB integrity checks.

**AlwaysOn Availability Groups (AGs)** are the flagship enterprise HA/DR feature, built on Windows Server Failover Clustering (WSFC). An AG groups one or more user databases that fail over together across replicas. The **primary replica** serves read-write traffic; up to eight **secondary replicas** can serve read-only workloads (readable secondaries) and backups can be offloaded to them. Availability modes are synchronous commit (zero data loss, used within a datacenter for automatic failover) and asynchronous commit (higher latency tolerance, used cross-region for DR). A **listener** provides a virtual network name/IP that applications connect to, abstracting which node is primary. Quorum design is critical: an even number of voting nodes risks split-brain, so a file share witness or cloud witness is added to odd out the vote.

Distributed AGs extend this across two independent WSFC clusters (e.g., on-prem to Azure) without stretching the cluster itself. Basic AGs (Standard Edition) support one database and no readable secondary. Operationally, DBAs must monitor the AG dashboard for synchronization health, redo queue size on secondaries, and failover history, since a lagging secondary silently erodes the DR guarantee.

## Architecture and flow

```mermaid
flowchart TD
  APP[Application] --> LST[AG Listener - Virtual Name/IP]
  LST --> PRI[Primary Replica - Read/Write]
  PRI -->|Sync Commit| SEC1[Secondary Replica 1 - Same DC, Readable]
  PRI -->|Async Commit| SEC2[Secondary Replica 2 - DR Site]
  WSFC[Windows Server Failover Cluster] --> PRI
  WSFC --> SEC1
  WSFC --> SEC2
  WIT[File Share / Cloud Witness] --> WSFC
  SEC1 --> BKP[Backup Offload]
  SEC1 --> RO[Read-Only Reporting Traffic]
```

## Commands

### Command 1

Check replica role, connected state, and synchronization health for every replica in an AG.

```text
SELECT * FROM sys.dm_hadr_availability_replica_states;
```

### Command 2

Inspect per-database sync state and queue sizes to detect a lagging secondary.

```text
SELECT database_name, synchronization_state_desc, log_send_queue_size, redo_queue_size FROM sys.dm_hadr_database_replica_states d JOIN sys.availability_databases_cluster c ON d.group_database_id = c.group_database_id;
```

### Command 3

Manually fail over a synchronous AG to a secondary replica (planned failover, no data loss).

```text
ALTER AVAILABILITY GROUP [AG1] FAILOVER;
```

### Command 4

Run a full integrity check on the database to detect corruption before it propagates to secondaries.

```text
DBCC CHECKDB('AppDB') WITH NO_INFOMSGS, ALL_ERRORMSGS;
```

### Command 5

Quick CLI check of recovery model per database, a prerequisite for AG membership (must be FULL).

```text
sqlcmd -S localhost -Q "SELECT name, recovery_model_desc FROM sys.databases;"
```

## Automation scripts

### Test-AGHealth.ps1

```powershell
# Daily AlwaysOn AG health check: replica state, redo queue, and failover readiness.
[CmdletBinding()]
param(
    [string]$Instance = "localhost",
    [string]$AGName = "AG1",
    [int]$MaxRedoQueueKB = 51200
)
Import-Module SqlServer -ErrorAction Stop
try {
    $replicas = Invoke-Sqlcmd -ServerInstance $Instance -Query "SELECT r.replica_server_name, rs.role_desc, rs.connected_state_desc, rs.synchronization_health_desc FROM sys.dm_hadr_availability_replica_states rs JOIN sys.availability_replicas r ON rs.replica_id = r.replica_id;" -ErrorAction Stop
    $dbs = Invoke-Sqlcmd -ServerInstance $Instance -Query "SELECT database_name = d.name, redo_queue_size FROM sys.dm_hadr_database_replica_states s JOIN sys.databases d ON s.database_id = d.database_id;" -ErrorAction Stop
} catch {
    Write-Error "Failed to query AG state on $Instance : $($_.Exception.Message)"
    exit 1
}
$bad = $replicas | Where-Object { $_.synchronization_health_desc -ne 'HEALTHY' }
$lagging = $dbs | Where-Object { $_.redo_queue_size -gt $MaxRedoQueueKB }
foreach ($r in $replicas) { Write-Output ("Replica {0}: role={1} connected={2} health={3}" -f $r.replica_server_name, $r.role_desc, $r.connected_state_desc, $r.synchronization_health_desc) }
if ($bad.Count -gt 0 -or $lagging.Count -gt 0) {
    Write-Warning "$($bad.Count) unhealthy replica(s), $($lagging.Count) lagging database(s) - alerting required"
    exit 2
}
Write-Output "AG $AGName is healthy on all replicas."
```

## Lab

**Objective:** Build a two-node AlwaysOn Availability Group in a nested home lab using SQL Server Developer Edition (free) and validate synchronous failover.

### Steps

1. Create two Windows Server VMs (4 GB RAM each), join both to a lab Active Directory domain, install SQL Server Developer Edition on each.
2. Enable the AlwaysOn Availability Groups feature in SQL Server Configuration Manager on both instances and restart the SQL Server service.
3. Install the Failover Clustering feature on both nodes and create a Windows Server Failover Cluster with a file share witness on a third VM.
4. In SSMS, create a sample database in FULL recovery model, take a full backup, then launch the New Availability Group Wizard.
5. Add the second node as a synchronous-commit, automatic-failover secondary; create an AG listener with a static IP.
6. Connect an application (or SSMS) to the listener name and confirm traffic reaches the primary.
7. Force a manual failover with ALTER AVAILABILITY GROUP FAILOVER and confirm the listener redirects without connection string changes.
8. Stop the SQL Server service on the primary to simulate a crash and time automatic failover to the secondary.

### Validation

sys.dm_hadr_availability_replica_states shows both replicas CONNECTED with synchronization_health_desc = HEALTHY.,After manual failover, the former secondary shows role_desc = PRIMARY and the application reconnects via the listener with no code changes.,After the simulated crash, automatic failover completes within the cluster's configured lease timeout and no committed transactions are lost.,redo_queue_size returns to 0 shortly after failover, confirming the new secondary is caught up.

## Operational automation

### Automating SQL Server AG operations

- **Health monitoring:** schedule Test-AGHealth.ps1 (or SCOM/Ola Hallengren integration) every 5 minutes; alert on synchronization_health_desc != HEALTHY or redo queue growth.
- **Deployment as code:** provision AGs with dbatools (New-DbaAvailabilityGroup) so replica list, endpoint ports, and listener config are version-controlled and repeatable across environments.
- **Automated failover drills:** a scheduled monthly job performs a planned failover during a maintenance window and validates application reconnect time, feeding an RTO metric to a dashboard.
- **Backup offload automation:** configure backup preference (Secondary Only) so Ola Hallengren jobs on the primary skip backups automatically, reducing primary I/O load.
- **Patching orchestration:** rolling-update scripts patch secondaries first, fail over, then patch the former primary, using dbatools Invoke-DbaAgFailover to script each step with pre/post health gates.

## Troubleshooting

### Scenario 1: AG dashboard shows a secondary stuck in 'NOT SYNCHRONIZING' state.

**Likely cause:** The secondary lost connectivity to the primary (network partition, endpoint port blocked) or the database was taken offline manually.

**Resolution:** Check sys.dm_hadr_availability_replica_states for connected_state_desc, verify the database mirroring endpoint (default 5022) is reachable through firewalls, and resume data movement with ALTER DATABASE ... SET HADR RESUME if it was suspended.

### Scenario 2: Automatic failover does not occur when the primary crashes.

**Likely cause:** Availability mode is asynchronous (manual failover only) or the cluster lost quorum because the witness was unreachable.

**Resolution:** Confirm the AG replica is configured for SYNCHRONOUS_COMMIT with AUTOMATIC failover mode, and verify WSFC quorum votes and witness reachability with Get-ClusterQuorum.

### Scenario 3: Readable secondary queries return stale data far behind the primary.

**Likely cause:** Redo thread on the secondary is falling behind due to I/O contention or a single-threaded redo bottleneck on a high-throughput primary.

**Resolution:** Move the secondary's tempdb and log to faster storage, reduce concurrent index maintenance on the primary during peak hours, and monitor redo_queue_size trend to catch regressions early.

### Scenario 4: Listener name resolves but connections intermittently fail after failover.

**Likely cause:** Stale DNS cache on clients, or the listener's virtual IP failed to come online on the new primary's subnet (multi-subnet AG misconfiguration).

**Resolution:** Set MultiSubnetFailover=True in client connection strings, lower the listener's DNS TTL, and verify each replica has a listener IP resource in its own subnet.

### Scenario 5: Adding a database to the AG fails with 'The remote copy of database has not been rolled forward'.

**Likely cause:** The secondary's restored copy is not caught up to the primary's most recent log backup chain, usually because the initial seeding used an old backup.

**Resolution:** Re-seed using automatic seeding or restore a fresh full plus log backup chain WITH NORECOVERY on the secondary before joining it to the AG.

## Interview questions

### 1. What is the difference between synchronous-commit and asynchronous-commit availability modes?

In synchronous-commit, the primary waits for the secondary to harden the transaction log before acknowledging commit to the client, guaranteeing zero data loss but adding latency, so it is used within low-latency same-datacenter links with automatic failover. In asynchronous-commit, the primary commits without waiting for the secondary, giving lower latency at the cost of potential data loss on failover, typically used for cross-region DR replicas with manual failover only.

### 2. Why does an AlwaysOn cluster need a witness, and what happens without one?

WSFC uses a quorum vote to decide whether the surviving nodes can continue operating after a network partition or node loss. With an even number of voting nodes (e.g., two replicas), a witness (file share or cloud witness) breaks ties so the cluster can still achieve majority quorum. Without a witness, a two-node cluster can lose quorum entirely after either node fails, taking the whole AG offline even though one node is healthy.

### 3. How do readable secondaries affect application design?

Readable secondaries serve read-only workloads (reporting, backups) offloading the primary, but they read committed data via the redo thread which lags behind the primary, so applications must tolerate eventual consistency for reads routed there. Read-only routing lists let a listener direct read-intent connections to a secondary automatically via ApplicationIntent=ReadOnly in the connection string.

### 4. Walk through what happens during an automatic failover.

The cluster detects the primary is unresponsive (lease timeout expires), WSFC confirms quorum is intact among surviving nodes, and the AG resource moves ownership to the synchronous secondary with the most current log. That secondary completes any outstanding redo, transitions to PRIMARY role, and the listener's virtual network name updates to point at the new primary's IP. Clients using MultiSubnetFailover reconnect quickly; others wait for TCP timeout and DNS resolution.

### 5. How would you patch SQL Server in an AG with minimal downtime?

Patch secondaries first while the primary keeps serving traffic. Once all secondaries are patched and healthy, perform a planned manual failover to a patched secondary (zero data loss in synchronous mode), then patch the former primary, which is now a secondary. This rolling approach keeps the AG continuously available throughout the patch cycle.

## Certification alignment

- DP-300 - Administering Microsoft Azure SQL Solutions: implement high availability and disaster recovery
- 70-764/AZ-800 - Administering SQL Server: configure AlwaysOn Availability Groups
- MCSA SQL Server: high availability and business continuity design
- CISSP Domain 7 - Security Operations: high availability and fault tolerance

## References

- Microsoft Learn: Always On availability groups (SQL Server)
- Microsoft Learn: Windows Server Failover Clustering overview
- dbatools.io documentation - New-DbaAvailabilityGroup
- Ola Hallengren SQL Server Maintenance Solution - ola.hallengren.com

## Suggested video search

SQL Server AlwaysOn Availability Groups architecture deep dive

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
