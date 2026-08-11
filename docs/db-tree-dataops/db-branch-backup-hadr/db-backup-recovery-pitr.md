---
id: 'db-backup-recovery-pitr'
title: 'Database Backup Strategy & Point-in-Time Recovery'
level: 'Advanced'
forest: 'Databases'
tree: 'Data Operations'
branch: 'Backup, Recovery & HA/DR'
---

# Database Backup Strategy & Point-in-Time Recovery

**Level:** Advanced
**Tree:** [Data Operations](../README.md)
**Branch:** [Backup, Recovery & HA/DR](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

Database backup strategy differs fundamentally from file backup because databases require transactional consistency and often support point-in-time recovery (PITR) - restoring to an exact instant, not just to the last full backup. The building blocks are full backups (complete data at a point in time), differential/incremental backups (changes since the last full or last backup), and transaction log backups (the continuous record of every committed change), which together let a DBA restore a full backup, apply differentials, then replay log backups up to any specific timestamp or transaction.

Each engine implements this with its own mechanics: SQL Server uses the transaction log with LSNs (log sequence numbers) and requires the FULL recovery model for log backups and PITR; PostgreSQL uses continuous WAL archiving (archive_command) combined with a periodic base backup (pg_basebackup or pgBackRest/WAL-G) and replays WAL to a target time via recovery_target_time; MySQL/MariaDB combines a physical or logical full backup with binary log replay from a known position or GTID. Backup **consistency** matters as much as backup existence: a crash-consistent snapshot (storage-level, e.g., a VM or SAN snapshot) captures the disk state as if power was cut, requiring crash recovery on restore, while an application-consistent backup (VSS-aware, or a database-native hot backup API) ensures in-flight transactions are properly flushed or rolled back.

RPO (Recovery Point Objective - how much data loss is acceptable) and RTO (Recovery Time Objective - how long recovery may take) drive the backup design: frequent log backups (every 5-15 minutes) shrink RPO; fast restore infrastructure (pre-staged standby hardware, parallel restore, or continuous log shipping to a warm standby) shrinks RTO. Critically, a backup strategy is unproven until restore is tested - a backup job reporting success only confirms data was written, not that it is recoverable, which is why automated restore verification into an isolated environment is considered mandatory in mature operations, not optional.

## Architecture and flow

```mermaid
flowchart TD
  FB[Full Backup - Sunday 00:00] --> DB1[Differential Backup - Daily]
  DB1 --> LB[Transaction Log Backups - every 15 min]
  LB --> PITR{Restore Target: Wed 14:37}
  FB -->|restore| R1[Restore Full WITH NORECOVERY]
  R1 --> R2[Apply Latest Differential WITH NORECOVERY]
  R2 --> R3[Replay Log Backups up to 14:37 WITH RECOVERY]
  R3 --> DONE[Database Online at Exact Target Time]
  subgraph Verification
    V1[Automated Restore to Sandbox] --> V2[Integrity Check / App Health Probe]
    V2 --> V3[Report: 0 errors]
  end
```

## Commands

### Command 1

SQL Server: take a full backup with page checksums verified during backup and compression to reduce storage/time.

```text
BACKUP DATABASE AppDB TO DISK='D:\Backup\AppDB_full.bak' WITH COMPRESSION, CHECKSUM;
```

### Command 2

SQL Server: back up the transaction log, required at regular intervals to enable point-in-time restore and to truncate the log.

```text
BACKUP LOG AppDB TO DISK='D:\Backup\AppDB_log.trn' WITH CHECKSUM;
```

### Command 3

SQL Server: restore full backup then replay a log backup stopping at a precise timestamp - the core PITR sequence.

```text
RESTORE DATABASE AppDB FROM DISK='AppDB_full.bak' WITH NORECOVERY; RESTORE LOG AppDB FROM DISK='AppDB_log.trn' WITH RECOVERY, STOPAT='2026-07-22T14:37:00';
```

### Command 4

PostgreSQL: take a compressed physical base backup as the foundation for WAL-based PITR.

```text
pg_basebackup -D /backup/base -Ft -z -P -h localhost -U replicator
```

### Command 5

PostgreSQL (pgBackRest): restore to a precise point in time by replaying archived WAL against a base backup.

```text
pgbackrest --stanza=main --type=time --target="2026-07-22 14:37:00" restore
```

## Automation scripts

### verify-restore.ps1

```powershell
# Automated restore verification: restores the latest SQL Server backup to a sandbox instance and checks integrity.
[CmdletBinding()]
param(
    [string]$SandboxInstance = "localhost\SANDBOX",
    [string]$BackupPath = "D:\Backup\AppDB_full.bak",
    [string]$TestDbName = "AppDB_RestoreTest"
)
Import-Module SqlServer -ErrorAction Stop
try {
    Invoke-Sqlcmd -ServerInstance $SandboxInstance -Query "IF DB_ID('$TestDbName') IS NOT NULL DROP DATABASE [$TestDbName];" -ErrorAction Stop
    $moveFiles = "MOVE 'AppDB' TO 'D:\SandboxData\$TestDbName.mdf', MOVE 'AppDB_log' TO 'D:\SandboxData\$TestDbName.ldf'"
    Invoke-Sqlcmd -ServerInstance $SandboxInstance -Query "RESTORE DATABASE [$TestDbName] FROM DISK='$BackupPath' WITH $moveFiles, REPLACE;" -ErrorAction Stop
    $check = Invoke-Sqlcmd -ServerInstance $SandboxInstance -Database $TestDbName -Query "DBCC CHECKDB WITH NO_INFOMSGS, ALL_ERRORMSGS, TABLERESULTS;" -ErrorAction Stop
    $rowCount = Invoke-Sqlcmd -ServerInstance $SandboxInstance -Database $TestDbName -Query "SELECT SUM(row_count) AS total_rows FROM sys.dm_db_partition_stats WHERE index_id IN (0,1);" -ErrorAction Stop
    Write-Output "Restore verification PASSED. Total rows: $($rowCount.total_rows). CHECKDB returned $($check.Count) result rows."
} catch {
    Write-Error "Restore verification FAILED: $($_.Exception.Message)"
    exit 1
}
```

## Lab

**Objective:** Build a full-differential-log backup chain on a local SQL Server or PostgreSQL instance and perform a precise point-in-time restore.

### Steps

1. Create a test database in FULL recovery model (SQL Server) or ensure WAL archiving is enabled (PostgreSQL).
2. Take a full backup, then insert a batch of rows tagged 'batch 1'.
3. Take a differential backup (SQL Server DIFFERENTIAL, or a new PostgreSQL base backup), then insert 'batch 2' rows and note the timestamp.
4. Back up the transaction log (SQL Server BACKUP LOG, or ensure WAL segments are archived for PostgreSQL), then insert 'batch 3' rows and note the timestamp.
5. Insert 'batch 4' rows representing an accidental bad change (simulate a mistaken DELETE or wrong UPDATE), noting the exact time.
6. Restore the full backup WITH NORECOVERY, apply the differential WITH NORECOVERY, then restore the log backup(s) WITH RECOVERY and STOPAT set to the timestamp right before batch 4.
7. Verify the restored database contains batches 1-3 but not the erroneous batch 4 change.
8. Run DBCC CHECKDB (or pg_amcheck) on the restored copy to confirm structural integrity before declaring the restore trustworthy.

### Validation

The restored database comes online and is queryable without errors.,Row counts and specific tagged rows confirm batches 1-3 are present and batch 4's erroneous change is absent.,DBCC CHECKDB (or equivalent integrity check) reports zero allocation or consistency errors.,The restore was performed using only backup files/WAL archives, without touching the original (still-intact) source database.

## Operational automation

### Automating backup and PITR operations

- **Scheduled backup chains:** automate full/differential/log backup cadence via Ola Hallengren's SQL Server Maintenance Solution, pgBackRest scheduled stanzas, or Percona XtraBackup cron jobs, matching cadence to the documented RPO per database tier.
- **Automated restore verification:** run verify-restore.ps1 (or its PostgreSQL/MySQL equivalent) nightly against the latest backup into an isolated sandbox instance; a failed or skipped verification should page on-call, since an unverified backup is not a trustworthy backup.
- **PITR runbook automation:** script the full restore-sequence (full, differentials, log replay to target time) as a parameterized function so a 3 AM incident restore is a single command with a timestamp argument, not manually assembled under pressure.
- **Offsite/immutable copy automation:** push backup files to object storage with versioning/object-lock enabled immediately after each backup job completes, satisfying the offsite and immutability legs of a 3-2-1-1-0 strategy.
- **Retention and expiry automation:** script GFS-style pruning (pgBackRest --retention, or Ola Hallengren's CleanupTime parameter) so storage growth stays bounded without manual deletion.

## Troubleshooting

### Scenario 1: Log backups fail with 'The log was not truncated because records are pending replication' or the log keeps growing despite regular log backups.

**Likely cause:** A long-running open transaction, an untended replication/AG secondary, or a database mirroring/CDC session is holding the log active beyond the last backup point.

**Resolution:** Query sys.databases.log_reuse_wait_desc (SQL Server) or check pg_stat_replication / pg_stat_activity for stalled sessions (PostgreSQL) to identify what is holding the log, resolve the blocking session or replication lag, then confirm the log backup can truncate normally.

### Scenario 2: Point-in-time restore lands the database in an inconsistent application state even though the restore command succeeded.

**Likely cause:** The restore target time fell mid-transaction (a multi-statement business transaction was only partially replayed) rather than at a clean transaction boundary.

**Resolution:** Choose STOPAT/recovery_target_time values based on application-level transaction boundaries (captured via audit logs or a marker table) rather than an arbitrary clock time, or use STOPATMARK/named restore points inserted at known-good application checkpoints.

### Scenario 3: Restore fails partway through with 'backup set is incomplete' or a broken log chain.

**Likely cause:** A log backup in the chain is missing (e.g., a backup job failed silently) or the recovery model was switched to SIMPLE at some point, which breaks the log chain and forces a new full backup baseline.

**Resolution:** Audit the backup job history for gaps before relying on the chain, alert immediately on any failed/skipped log backup, and never allow the recovery model to change without a coordinated new full backup afterward.

### Scenario 4: Nightly restore verification job takes so long it cannot finish before the next backup starts.

**Likely cause:** The sandbox restore target uses slow storage, or the verification includes a full DBCC CHECKDB on a very large database that takes hours.

**Resolution:** Use faster (even ephemeral/cloud) storage for the sandbox target, run CHECKDB with PHYSICAL_ONLY for a faster (though less exhaustive) check on very large databases, and consider verifying a rotating subset of databases nightly rather than all of them every night if time truly cannot fit.

### Scenario 5: A restore into production accidentally overwrites data because WITH REPLACE and WITH RECOVERY were used against the live database.

**Likely cause:** A runbook or script did not clearly separate 'restore to sandbox for verification' from 'restore to production for disaster recovery', and was run against the wrong target by mistake.

**Resolution:** Parameterize and hard-code safety checks into restore scripts (e.g., refuse to run WITH REPLACE against any instance name matching a production naming pattern without an explicit --confirm-production flag), and require a second-person review for any production restore.

## Interview questions

### 1. What is the difference between RPO and RTO, and how does backup design address each?

RPO (Recovery Point Objective) is the maximum acceptable data loss, measured in time - achieved by increasing backup frequency, especially transaction log backups, since they are the finest-grained recovery unit. RTO (Recovery Time Objective) is the maximum acceptable downtime during recovery - achieved by minimizing restore time through faster storage, pre-staged standby infrastructure, parallel restore, or maintaining a warm standby via log shipping/replication so failover is nearly instant instead of requiring a full restore from scratch.

### 2. Explain the difference between a crash-consistent and an application-consistent backup.

A crash-consistent backup captures the disk/storage state at an instant, as if the machine lost power - on restore, the database engine performs the same crash recovery it would after an unclean shutdown, which works but risks data corruption for some applications and always requires that recovery step. An application-consistent backup coordinates with the application or database engine (via VSS writers, or a database-native hot backup API) to flush buffers and quiesce writes at a clean boundary, so the restored copy comes up cleanly without needing crash recovery, which matters most for multi-file or clustered applications where disk-level snapshot timing alone can't guarantee consistency across all files.

### 3. Why is 'backup succeeded' insufficient to trust a disaster recovery plan?

A backup job reporting success only confirms bytes were written to the target location; it says nothing about whether the backup is actually restorable (media corruption, incomplete chain, missing log backups), whether the restored data is application-consistent, or whether the restore can complete within the required RTO. Only a periodic, automated test restore - ideally including an application-level health check against the restored copy - proves the backup strategy actually works, which is why mature operations treat restore testing as a scheduled, monitored job, not a one-time validation.

### 4. Walk through the exact restore sequence to recover a SQL Server database to 2:37 PM using full, differential, and log backups.

Restore the most recent full backup taken before 2:37 PM using WITH NORECOVERY, which leaves the database in a restoring state ready for more data. Apply the most recent differential backup taken before 2:37 PM (also WITH NORECOVERY), which only requires the changes since the full backup rather than replaying every log since then. Then apply transaction log backups in sequence, the final one using WITH RECOVERY and STOPAT='2:37 PM', which replays log records up to that exact instant and brings the database online, discarding any transactions after the target time.

### 5. How would you design backup retention differently for a financial ledger database versus a session-cache database?

The ledger database needs frequent log backups (tight RPO, since every transaction matters), long retention (often years, for regulatory/audit requirements), immutable/offline copies to defend against tampering or ransomware, and mandatory restore verification given its criticality. The session-cache database, if it only holds ephemeral, reconstructable state, may need no backup at all, or at most infrequent full backups with short retention, since losing it causes inconvenience rather than data loss - backup design should always be proportional to the actual business value and regulatory requirement of the data, not applied uniformly.

## Certification alignment

- DP-300 - Plan and implement backup and recovery for Azure SQL
- AWS Certified Database Specialty - backup, restore and point-in-time recovery across engines
- VMCE - Veeam Certified Engineer: database-aware backup and application-consistent recovery
- CISSP Domain 7 - Security Operations: recovery strategies

## References

- Microsoft Learn: Restore and recovery overview (SQL Server) - RESTORE statement, recovery models
- PostgreSQL documentation - Chapter: Continuous Archiving and Point-in-Time Recovery (PITR)
- pgBackRest User Guide - pgbackrest.org/user-guide.html
- Percona XtraBackup documentation - point-in-time recovery with binary logs

## Suggested video search

SQL Server point in time recovery transaction log backups explained

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
