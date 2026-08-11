---
id: 'db-mysql-mariadb-admin'
title: 'MySQL / MariaDB Administration & Replication'
level: 'Intermediate'
forest: 'Databases'
tree: 'Relational'
branch: 'MySQL/MariaDB & Query Performance'
---

# MySQL / MariaDB Administration & Replication

**Level:** Intermediate
**Tree:** [Relational](../README.md)
**Branch:** [MySQL/MariaDB & Query Performance](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

MySQL and its community fork MariaDB share core administration concepts: instance configuration via my.cnf, the InnoDB storage engine (the default, ACID-compliant, row-level locking), and a layered privilege system managed with GRANT/REVOKE against the mysql.user table (or CREATE USER since 5.7/10.x preferring dedicated statements). Key InnoDB tuning parameters include innodb_buffer_pool_size (typically 60-75% of RAM on a dedicated DB host, the single highest-impact setting), innodb_log_file_size (larger reduces checkpoint I/O but extends crash recovery time), and innodb_flush_log_at_trx_commit (1 for full ACID durability, 2 for a small durability/performance trade-off).

Replication has evolved from legacy binlog-position-based replication to **GTID (Global Transaction Identifier)** replication, where every transaction gets a unique ID, making failover and re-pointing replicas to a new source far more reliable since MySQL/MariaDB can auto-locate the correct resume point instead of relying on fragile file/position coordinates. Binlog format matters: ROW-based replication (recommended) replicates actual row changes rather than SQL statements, avoiding non-determinism issues that STATEMENT-based replication can introduce.

For HA beyond simple async replication, **Group Replication** (MySQL) and **Galera Cluster** (MariaDB, Percona XtraDB Cluster) provide synchronous multi-primary clustering using certification-based replication, where every node validates a transaction against a global certification database before committing, giving strong consistency without a single point of failure. MariaDB additionally offers MaxScale as a proxy/router layer for read-write splitting and automatic failover orchestration. Routine administration also includes mysqldump/mysqlpump/mariabackup for backups, pt-online-schema-change or gh-ost for online DDL on large tables, and the Performance Schema for deep instrumentation.

## Architecture and flow

```mermaid
flowchart TD
  APP[Application] --> PROXY[ProxySQL / MaxScale - R/W Split]
  PROXY -->|writes| SRC[Source - GTID enabled]
  PROXY -->|reads| REP1[Replica 1]
  PROXY -->|reads| REP2[Replica 2]
  SRC -->|Binlog Stream ROW format| REP1
  SRC -->|Binlog Stream ROW format| REP2
  subgraph Galera Cluster Alternative
    N1[Node 1] <--> N2[Node 2]
    N2 <--> N3[Node 3]
    N1 <--> N3
  end
```

## Commands

### Command 1

On a replica (MySQL 8.0.22+/MariaDB), display replication I/O and SQL thread state, seconds behind source, and last error.

```text
SHOW REPLICA STATUS\\G
```

### Command 2

Show the set of GTIDs already executed on this server - used to verify replicas are caught up or to locate a resume point.

```text
SELECT @@GLOBAL.gtid_executed;
```

### Command 3

Configure GTID-based auto-positioning replication, eliminating manual binlog file/position tracking.

```text
CHANGE REPLICATION SOURCE TO SOURCE_HOST='src1', SOURCE_USER='repl', SOURCE_PASSWORD='pw', SOURCE_AUTO_POSITION=1;
```

### Command 4

Take a consistent logical backup of all databases including a binlog position marker for point-in-time recovery.

```text
mysqldump --single-transaction --routines --triggers --all-databases --master-data=2 > full-backup.sql
```

### Command 5

Query the sys schema to find indexes that are never used and are pure write overhead - a quick performance win.

```text
SELECT * FROM sys.schema_unused_indexes;
```

## Automation scripts

### check_mysql_replication.sh

```bash
#!/usr/bin/env bash
# Check MySQL/MariaDB replica health and lag; exit non-zero on problems.
set -euo pipefail
MYSQL_ARGS="-h 127.0.0.1 -u monitor -pmonitorpass"
MAX_LAG=30

status=$(mysql $MYSQL_ARGS -e "SHOW REPLICA STATUS\G" 2>/dev/null || mysql $MYSQL_ARGS -e "SHOW SLAVE STATUS\G")
io_running=$(echo "$status" | awk -F': ' '/Replica_IO_Running|Slave_IO_Running/ {print $2; exit}')
sql_running=$(echo "$status" | awk -F': ' '/Replica_SQL_Running|Slave_SQL_Running/ {print $2; exit}')
lag=$(echo "$status" | awk -F': ' '/Seconds_Behind_Source|Seconds_Behind_Master/ {print $2; exit}')

echo "IO thread: $io_running | SQL thread: $sql_running | Lag: ${lag}s"
if [ "$io_running" != "Yes" ] || [ "$sql_running" != "Yes" ]; then
  echo "ALERT: replication thread stopped"
  exit 2
fi
if [ -n "$lag" ] && [ "$lag" != "NULL" ] && [ "$lag" -gt "$MAX_LAG" ]; then
  echo "ALERT: replication lag ${lag}s exceeds ${MAX_LAG}s"
  exit 2
fi
echo "OK: replication healthy"
```

## Lab

**Objective:** Stand up a MySQL 8.0 source and replica in a home lab with GTID replication, then simulate a source failure and re-point the replica.

### Steps

1. Install MySQL 8.0 on two VMs or Docker containers; enable gtid_mode=ON and enforce_gtid_consistency=ON in both my.cnf files.
2. On the source, create a replication user: CREATE USER 'repl'@'%' IDENTIFIED BY 'ReplPass1!'; GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
3. Take a consistent dump of the source with mysqldump --single-transaction --all-databases --source-data=2 and load it on the replica.
4. On the replica, run CHANGE REPLICATION SOURCE TO with SOURCE_AUTO_POSITION=1 and START REPLICA.
5. Insert test rows on the source and confirm they appear on the replica within seconds via SHOW REPLICA STATUS.
6. Stop MySQL on the source to simulate an outage.
7. Promote the replica to standalone (it already accepts writes once read_only is disabled): SET GLOBAL read_only = OFF;
8. Point a test client at the former replica and confirm writes succeed, then document the manual failover runbook.

### Validation

SHOW REPLICA STATUS reports Replica_IO_Running: Yes and Replica_SQL_Running: Yes with Seconds_Behind_Source near 0.,gtid_executed on the replica is a superset containing all GTIDs committed on the source before the outage.,After promotion, writes on the former replica succeed and are visible immediately (single-node consistency).,No data loss occurred for any transaction that was fully replicated before the source stopped.

## Operational automation

### Automating MySQL/MariaDB operations

- **Automated failover:** deploy Orchestrator (for MySQL) or MariaDB's built-in replication manager with MaxScale to detect source failure and automatically promote the most up-to-date GTID-complete replica, updating proxy routing.
- **Online schema changes:** integrate gh-ost or pt-online-schema-change into CI/CD pipelines so large-table DDL runs without blocking writes, with automated pause/resume on replication lag thresholds.
- **Backup automation:** schedule mariabackup or Percona XtraBackup for physical hot backups combined with binlog archiving for point-in-time recovery, uploaded to object storage nightly.
- **Health and lag monitoring:** run the replication check script every minute via cron/Task Scheduler, feeding a time-series database (Prometheus mysqld_exporter) with alerting on lag and thread state.
- **Configuration drift detection:** a scheduled job diffs SHOW VARIABLES output across all nodes against a golden baseline stored in Git.

## Troubleshooting

### Scenario 1: Replica_SQL_Running shows No with a duplicate key error.

**Likely cause:** A write was applied directly to the replica (violating read-only) or the replica diverged from the source due to a prior unclean failover.

**Resolution:** Confirm read_only=ON on all replicas to prevent stray writes, then either skip the specific GTID transaction with caution after verifying data integrity, or re-provision the replica from a fresh backup.

### Scenario 2: innodb_buffer_pool_size is set high but queries still cause heavy disk I/O.

**Likely cause:** Working set exceeds buffer pool capacity, or the buffer pool has not warmed up after a restart, or a runaway query is doing full table scans.

**Resolution:** Check innodb_buffer_pool_read_requests vs innodb_buffer_pool_reads ratio, enable buffer pool dump/restore on shutdown so it pre-warms on startup, and use EXPLAIN to find and index unindexed full scans.

### Scenario 3: Replication lag spikes during nightly batch jobs.

**Likely cause:** Single-threaded SQL replay thread (in older configurations) cannot keep up with a burst of writes from a batch job, especially with STATEMENT-based replication doing expensive statement re-execution.

**Resolution:** Enable multi-threaded replica applier (replica_parallel_workers / slave_parallel_workers with LOGICAL_CLOCK), switch to ROW-based binlog format, and stagger batch jobs outside peak read traffic on replicas.

### Scenario 4: Galera cluster node will not rejoin after a restart.

**Likely cause:** The node lost quorum context and requires State Snapshot Transfer (SST) but the donor selection failed, or grastate.dat shows an unsafe state (seqno: -1).

**Resolution:** Manually bootstrap from a known-good node if this is the last man standing, otherwise let SST (mariabackup method preferred over rsync) run to completion and verify wsrep_cluster_size returns to the expected count.

### Scenario 5: mysqldump backup takes an increasingly long maintenance window as data grows.

**Likely cause:** Logical dump/restore does not scale linearly with data volume the way physical backup does, and --single-transaction alone does not parallelize.

**Resolution:** Migrate to mariabackup or Percona XtraBackup for physical hot backups (backs up in minutes regardless of restore-time DDL replay), reserving mysqldump for small schema-only or selective exports.

## Interview questions

### 1. Why is GTID-based replication preferred over classic file/position replication?

With classic replication, re-pointing a replica to a new source after a failover requires manually finding the correct binlog file and position, which is error-prone and slow. GTIDs give every transaction a globally unique identifier, so MASTER_AUTO_POSITION (or SOURCE_AUTO_POSITION) lets a replica automatically negotiate the correct resume point with any source that has the required GTID set, making failover and topology changes far more reliable and scriptable.

### 2. What is the single most impactful InnoDB tuning parameter and why?

innodb_buffer_pool_size, because InnoDB caches table and index data in this in-memory pool; a pool sized to hold the working set turns most reads into memory hits instead of disk I/O. Undersizing it is the most common cause of poor MySQL performance, and it is typically set to 60-75% of available RAM on a dedicated database server, leaving room for connections, sort buffers, and the OS.

### 3. Compare async replication, semi-sync replication, and Galera/Group Replication for consistency guarantees.

Async replication acknowledges the client as soon as the source commits, with no guarantee the replica received the transaction, risking data loss on source failure. Semi-sync requires at least one replica to acknowledge receipt (not application) of the transaction before the source commits, reducing but not eliminating loss risk. Galera/Group Replication use certification-based synchronous replication where all nodes agree on transaction ordering before commit, giving strong consistency across a multi-primary cluster at the cost of write latency bounded by the slowest node.

### 4. How do you perform a schema change on a 500 GB table without locking writers for hours?

Use an online schema change tool like gh-ost or pt-online-schema-change, which creates a shadow table with the new schema, copies data in small batches while tracking ongoing changes via triggers or binlog tailing, then does an atomic rename swap. This avoids InnoDB's metadata lock holding writes for the duration of a full ALTER TABLE.

### 5. A replica's Seconds_Behind_Source keeps climbing. What do you check first?

First confirm whether it is the IO thread (network/source-side issue, check Replica_IO_Running and source's binlog send) or the SQL/apply thread (replica-side bottleneck) that is behind, since they report separately. If it's the apply thread, check for single-threaded replay on non-parallelizable workloads, replica disk I/O saturation, or a large unindexed query being replayed; multi-threaded replication and ROW-based binlogs are the standard fixes.

## Certification alignment

- Oracle MySQL Database Administrator Certified Professional
- MariaDB Certified DBA Associate/Professional
- AWS Certified Database Specialty - Amazon RDS/Aurora MySQL replication
- Percona certifications - XtraDB Cluster and backup operations

## References

- MySQL 8.0 Reference Manual - dev.mysql.com/doc (Replication, InnoDB chapters)
- MariaDB Knowledge Base - mariadb.com/kb (Galera Cluster, Replication)
- Percona Blog - percona.com/blog (performance and backup best practices)
- gh-ost documentation - github.com/github/gh-ost

## Suggested video search

MySQL GTID replication and Galera Cluster architecture explained

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
