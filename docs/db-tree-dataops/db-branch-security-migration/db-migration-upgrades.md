---
id: 'db-migration-upgrades'
title: 'Database Migration & Upgrade Strategy'
level: 'Advanced'
forest: 'Databases'
tree: 'Data Operations'
branch: 'Security & Migration'
---

# Database Migration & Upgrade Strategy

**Level:** Advanced
**Tree:** [Data Operations](../README.md)
**Branch:** [Security & Migration](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

Database migrations fall into two broad categories with very different risk profiles: **homogeneous migrations** (same engine, e.g., SQL Server to a newer SQL Server, or on-prem PostgreSQL to Azure Database for PostgreSQL) where schema and SQL dialect are largely compatible, and **heterogeneous migrations** (cross-engine, e.g., Oracle to PostgreSQL, or SQL Server to MySQL) where schema, data types, stored procedures, and even transactional semantics may need substantial rework. Tools like AWS DMS (Database Migration Service) and Azure Database Migration Service handle both patterns, with the Schema Conversion Tool (SCT)/AWS SCT layer specifically addressing heterogeneous schema and code translation, flagging constructs (proprietary stored procedure syntax, engine-specific functions) that require manual rewriting.

The core migration pattern for minimizing downtime is **full load plus change data capture (CDC)**: an initial bulk copy moves the bulk of existing data while the source stays online and serving production traffic, then a CDC/replication stream continuously applies ongoing changes made during and after the bulk copy, keeping the target converging toward the source. Cutover happens once the target's lag is near-zero: traffic briefly pauses (or is redirected), any final delta is applied, and the application's connection string switches to the new target - this pattern (sometimes called a 'trickle migration') can reduce downtime from hours to seconds/minutes compared to a dump-and-restore approach.

**In-place major version upgrades** carry their own risk: the pre-upgrade checklist should include running compatibility/deprecation checkers (Data Migration Assistant for SQL Server, pg_upgrade's --check mode for PostgreSQL), taking a verified full backup immediately before, and having a tested rollback plan (which for pg_upgrade with hard links is trickier than a simple restore, since the old and new data directories may share files). A staged approach - upgrade a non-production replica first, validate application compatibility against it, then upgrade production during a maintenance window with the validated runbook - catches most surprises before they hit production. Post-migration validation must go beyond 'the migration tool reported success': row counts, checksums/hashes of sampled data, and functional application testing against the new target are all required before decommissioning the source.

## Architecture and flow

```mermaid
flowchart TD
  SRC[Source Database - Production, stays online] --> FL[Full Load - Bulk Copy]
  FL --> TGT[Target Database]
  SRC -->|ongoing changes| CDC[Change Data Capture Stream]
  CDC --> TGT
  TGT --> LAGCHK{Replication Lag near Zero?}
  LAGCHK -->|No, keep syncing| CDC
  LAGCHK -->|Yes| CUT[Brief Cutover Window]
  CUT --> FINAL[Apply Final Delta]
  FINAL --> SWITCH[Switch App Connection String]
  SWITCH --> VALIDATE[Post-Migration Validation - row counts, checksums, functional tests]
  VALIDATE --> DECOM[Decommission Source]
```

## Commands

### Command 1

AWS DMS: create a full-load-plus-CDC replication task for a minimal-downtime cross-engine migration.

```text
aws dms create-replication-task --replication-task-identifier ora-to-pg --source-endpoint-arn ... --target-endpoint-arn ... --migration-type full-load-and-cdc --table-mappings file://mappings.json
```

### Command 2

Monitor DMS task progress: full-load percentage complete and CDC latency, used to time the cutover window.

```text
aws dms describe-replication-tasks --query 'ReplicationTasks[0].ReplicationTaskStats'
```

### Command 3

PostgreSQL: run pg_upgrade's compatibility check mode before attempting an actual major version upgrade - performs no changes, only validation.

```text
pg_upgrade --check --old-datadir=/var/lib/postgresql/13/main --new-datadir=/var/lib/postgresql/16/main --old-bindir=/usr/lib/postgresql/13/bin --new-bindir=/usr/lib/postgresql/16/bin
```

### Command 4

Microsoft Data Migration Assistant: CLI entry point for assessing a SQL Server database for compatibility issues and feature parity before upgrading or migrating to Azure SQL.

```text
DataMigrationAssistant.exe /?
```

### Command 5

MySQL Utilities: compare schema and row-level data between a source and target database to validate a completed migration.

```text
mysqldbcompare --server1=user@source_host --server2=user@target_host db1:db2
```

## Automation scripts

### post_migration_validate.py

```python
#!/usr/bin/env python3
# Post-migration validation: compares row counts and a sampled checksum between source and target databases.
# Adapt the DB-API connection details per engine (psycopg2, pymysql, pyodbc).
import hashlib
import sys

def get_row_count(cursor, table):
    cursor.execute(f"SELECT COUNT(*) FROM {table}")
    return cursor.fetchone()[0]

def get_sample_checksum(cursor, table, key_col, sample_size=1000):
    cursor.execute(f"SELECT * FROM {table} ORDER BY {key_col} LIMIT {sample_size}")
    rows = cursor.fetchall()
    h = hashlib.sha256()
    for row in rows:
        h.update(str(row).encode("utf-8"))
    return h.hexdigest()

def validate_table(src_cursor, tgt_cursor, table, key_col):
    src_count = get_row_count(src_cursor, table)
    tgt_count = get_row_count(tgt_cursor, table)
    if src_count != tgt_count:
        print(f"FAIL {table}: row count mismatch source={src_count} target={tgt_count}")
        return False
    src_hash = get_sample_checksum(src_cursor, table, key_col)
    tgt_hash = get_sample_checksum(tgt_cursor, table, key_col)
    if src_hash != tgt_hash:
        print(f"FAIL {table}: sample checksum mismatch - investigate data/type conversion drift")
        return False
    print(f"PASS {table}: {src_count} rows, checksum matches")
    return True

if __name__ == "__main__":
    print("Adapt connection setup and table list per environment, then call validate_table() per table.")
    sys.exit(0)
```

## Lab

**Objective:** Perform a homogeneous minimal-downtime migration of a PostgreSQL database between two local instances using logical replication as a CDC mechanism, then validate the result.

### Steps

1. Stand up a source PostgreSQL 15 instance and a target PostgreSQL 15 instance locally (different ports or containers).
2. Create a sample schema and load 100,000+ rows into the source using generate_series, including a primary key and an updated_at column.
3. Take an initial full copy of the schema and data to the target using pg_dump/pg_restore (this models the 'full load' phase).
4. On the source, create a publication: CREATE PUBLICATION mig_pub FOR ALL TABLES;
5. On the target, create a subscription pointing at the source: CREATE SUBSCRIPTION mig_sub CONNECTION 'host=... dbname=...' PUBLICATION mig_pub WITH (copy_data = false); (copy_data false since the full load already happened).
6. While the subscription is active, run a script that continuously inserts/updates rows on the source for several minutes, simulating live production traffic during migration.
7. Monitor replication lag via pg_stat_subscription on the target until it approaches zero, then stop the write workload on the source (simulating the cutover pause).
8. Run the post_migration_validate.py-style row count and checksum comparison between source and target, then 'cut over' a test application's connection string to the target.

### Validation

The subscription's replication status shows it actively streaming with lag decreasing toward zero during the live-write phase.,After the write workload stops and lag reaches zero, row counts match exactly between source and target.,A sampled checksum comparison across the migrated table matches between source and target, confirming no silent data corruption during the copy.,The test application successfully connects to and queries the target database after the connection string switch, with no missing recent rows.

## Operational automation

### Automating migration and upgrade operations

- **CDC pipeline automation:** use AWS DMS, Azure DMS, or native logical replication/publication-subscription to automate the full-load-plus-CDC pattern end to end, with task status polling scripted to detect when lag crosses the cutover threshold rather than requiring a human to watch a dashboard.
- **Schema conversion review automation:** run AWS SCT or Azure DMA in assessment-only mode as part of a pre-migration CI step whenever schema changes are proposed for a database slated for future migration, catching incompatible constructs early rather than at migration time.
- **Automated pre-upgrade validation:** script pg_upgrade --check, Data Migration Assistant, or the equivalent compatibility checker to run automatically against a refreshed copy of production data on a schedule, so upgrade blockers are discovered continuously, not just right before a planned upgrade window.
- **Post-migration validation automation:** integrate a script like post_migration_validate.py into the migration runbook as a mandatory automated gate before any cutover is declared final, comparing row counts and checksums across all migrated tables rather than spot-checking a few manually.
- **Staged upgrade automation:** script the 'upgrade a replica first' pattern so a disposable replica is automatically provisioned, upgraded, and handed off for application compatibility testing on every major version release, building a continuously refreshed body of evidence about upgrade readiness.

## Troubleshooting

### Scenario 1: CDC replication lag never converges to zero even though write volume on the source is stable.

**Likely cause:** The target cannot apply changes as fast as they arrive - often due to missing indexes on the target during the CDC phase, undersized target compute, or a single-threaded apply process being outpaced by a multi-threaded/parallel source write workload.

**Resolution:** Verify the target has appropriate indexes (some tools intentionally defer non-primary-key index creation until after full load to speed the bulk copy, but they must be created before or during CDC catch-up), scale up target compute temporarily during migration, and check for large individual transactions on the source that create apply bottlenecks.

### Scenario 2: Row counts match after migration but application testing reveals subtly wrong data (numbers, dates, text encoding).

**Likely cause:** A cross-engine heterogeneous migration involved an implicit data type conversion that lost precision (e.g., a source engine's higher-precision decimal type truncated on a target with different default precision) or a character encoding mismatch (e.g., source Latin-1 data misinterpreted as UTF-8 on the target).

**Resolution:** Explicitly map data types during schema conversion rather than accepting tool defaults for precision-sensitive columns, verify source and target character set/collation settings match or are properly converted, and include column-level checksum/spot-check validation (not just row counts) in the post-migration validation step, as this class of bug is exactly what the earlier truthfulness note about 'row counts aren't enough' addresses.

### Scenario 3: pg_upgrade fails during the check phase with 'incompatible extension' or 'data type X no longer exists' errors.

**Likely cause:** The database uses an extension or data type that was deprecated or changed behavior between major versions, which pg_upgrade's check mode is specifically designed to catch before any actual upgrade action is taken.

**Resolution:** Address each flagged incompatibility individually - update or remove the deprecated extension, migrate the affected columns to a supported type - and re-run pg_upgrade --check until it passes cleanly before attempting the real upgrade; never skip a failing check.

### Scenario 4: Application breaks immediately after cutover to the migrated target despite the migration itself completing successfully.

**Likely cause:** Application-level assumptions were not validated against the new target - a heterogeneous migration might have subtly different NULL handling, case-sensitivity in string comparisons, auto-increment/identity behavior, or stored procedure semantics that the migration tool converted mechanically but not functionally correctly.

**Resolution:** Always run a full functional application test suite (not just data validation) against the migrated target before declaring cutover complete, in a staged/canary rollout where feasible, and keep the source database intact and ready for rapid rollback for a defined grace period after cutover.

### Scenario 5: A major version upgrade's rollback plan fails when actually needed.

**Likely cause:** pg_upgrade in link mode shares files between old and new data directories for speed, meaning the 'old' directory may not actually be a safe, independent rollback target once the new version has started and modified shared files.

**Resolution:** Understand the specific upgrade tool's rollback semantics before relying on it - for pg_upgrade, use --clone or copy mode (not link mode) if a guaranteed-independent rollback copy is required, or take a completely separate full backup immediately before the upgrade regardless of which upgrade mode is used, and test the rollback procedure in a non-production dry run beforehand.

## Interview questions

### 1. What is the difference between a homogeneous and a heterogeneous database migration, and why does it matter for planning?

A homogeneous migration moves data between instances of the same database engine (e.g., PostgreSQL to PostgreSQL, possibly across versions or from on-prem to cloud), where schema and SQL dialect are largely directly compatible, making the migration primarily a data-movement and infrastructure problem. A heterogeneous migration moves between different engines (e.g., Oracle to PostgreSQL), requiring schema conversion, data type mapping, and often a full rewrite of stored procedures/triggers/proprietary SQL extensions, making it fundamentally a software porting project as much as a data migration - it needs significantly more time, testing, and tooling (schema conversion tools) than a homogeneous move.

### 2. Explain the full-load-plus-CDC migration pattern and why it minimizes downtime compared to a dump-and-restore.

A dump-and-restore requires stopping writes on the source for the entire duration of the export and import, which for a large database can mean hours of downtime. Full-load-plus-CDC instead performs the bulk data copy while the source stays fully online and serving traffic, then layers a change-data-capture stream on top that continuously applies every change made since (and during) the bulk copy, converging the target toward the source in near real time. Downtime is reduced to the brief cutover window needed to apply the final small delta and switch the application's connection - often seconds to a few minutes instead of hours.

### 3. Why is 'the migration tool reported success' insufficient validation before decommissioning a source database?

A successful tool run confirms the process completed without a fatal error, not that every row was migrated correctly - subtle issues like precision loss on numeric conversions, character encoding mismatches, silently dropped rows due to constraint violations handled by skipping, or NULL-handling differences between engines can all leave a migration that 'succeeded' but has incorrect data. Real validation requires comparing row counts and sampled data checksums between source and target, plus running the application's actual functional test suite against the new target, before the source is considered safe to decommission.

### 4. Describe a staged approach to a risky major-version database upgrade.

First run the vendor's compatibility/deprecation checker (Data Migration Assistant, pg_upgrade --check) against a copy of production data to surface incompatibilities without touching anything live. Next, provision a non-production replica, actually perform the upgrade there, and run the full application test suite against it to catch real-world behavioral differences the checker might miss. Only after that validation passes do you schedule the production upgrade, using the exact runbook validated on the replica, with a tested rollback plan and a fresh verified backup taken immediately before the production attempt.

### 5. A cross-engine migration tool flags a stored procedure as 'not automatically convertible.' How do you handle it?

Treat it as a manual porting task, not something to force through automated conversion: read the flagged procedure's actual logic (not just the flag), understand the business rule it implements, and hand-write an equivalent implementation in the target engine's native procedural language (PL/pgSQL, T-SQL, etc.), respecting differences in transaction handling, error handling, and any engine-specific functions used along the way. This should be scoped and estimated as its own work item during migration planning, since a database with dozens of complex stored procedures can turn a 'migration' project into effectively an application rewrite for that logic.

## Certification alignment

- AWS Certified Database Specialty - migration domain (DMS, SCT)
- DP-300 - Plan and implement data platform resources: migration to Azure SQL
- Oracle Database Migration and Upgrade Certified Expert
- AZ-305 - Azure Solutions Architect Expert: design data migration strategy

## References

- AWS Database Migration Service documentation - docs.aws.amazon.com/dms
- Microsoft Learn: Data Migration Assistant and Azure Database Migration Service
- PostgreSQL documentation - pg_upgrade chapter
- AWS Schema Conversion Tool (SCT) User Guide

## Suggested video search

database migration strategy CDC minimal downtime cutover explained

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
