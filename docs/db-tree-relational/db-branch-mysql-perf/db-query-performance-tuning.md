---
id: 'db-query-performance-tuning'
title: 'Query Performance Tuning Across Engines'
level: 'Advanced'
forest: 'Databases'
tree: 'Relational'
branch: 'MySQL/MariaDB & Query Performance'
---

# Query Performance Tuning Across Engines

**Level:** Advanced
**Tree:** [Relational](../README.md)
**Branch:** [MySQL/MariaDB & Query Performance](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

Query performance tuning is a systematic process: measure, hypothesize, change one variable, re-measure. The starting point is always the execution plan — SQL Server's Actual Execution Plan, PostgreSQL's EXPLAIN (ANALYZE, BUFFERS), and MySQL's EXPLAIN ANALYZE all reveal how the optimizer chose to satisfy a query: which access paths (index seek vs. scan), join algorithms (nested loop, hash, merge), and estimated vs. actual row counts were used. A large discrepancy between estimated and actual rows is the single most common root cause of bad plans, usually from stale or insufficient statistics.

Indexing strategy is the highest-leverage lever: a covering index (includes all columns a query needs, avoiding key lookups) can turn a full scan into a seek. Composite index column order matters — equality-filtered columns first, then range/sort columns, following the query's WHERE/ORDER BY pattern. Over-indexing has a cost too: every additional index slows every INSERT/UPDATE/DELETE and consumes storage, so indexes should be justified by actual query patterns (captured via Query Store on SQL Server, pg_stat_statements on PostgreSQL, or the Performance Schema on MySQL) rather than guesswork.

Beyond indexing, tuning includes: rewriting correlated subqueries as joins or window functions, avoiding functions on indexed columns in WHERE clauses (which defeat sargability), batching large DML operations to avoid lock escalation and long transactions, and right-sizing memory grants for sorts/hashes to avoid spilling to disk (tempdb spills in SQL Server, work_mem spills to disk in PostgreSQL). Parameter sniffing (a cached plan optimized for one parameter value performing badly for another) is a recurring cross-engine pitfall addressed through plan guides, OPTIMIZE FOR hints, or query store plan forcing. Finally, workload-level tuning — connection pooling, read replicas for reporting, and partitioning very large tables — addresses scale problems that no single query fix can solve.

## Architecture and flow

```mermaid
flowchart TD
  Q[Slow Query Reported] --> CAP[Capture Execution Plan - EXPLAIN ANALYZE]
  CAP --> CMP{Estimated vs Actual Rows Match?}
  CMP -->|No| STAT[Update Statistics / Increase Sample Rate]
  CMP -->|Yes| IDX{Scan or Seek?}
  IDX -->|Scan on large table| NEWIDX[Design Covering Index]
  IDX -->|Seek but slow| MEM{Memory Spill / Sort Spill?}
  MEM -->|Yes| TUNE[Tune Memory Grant / work_mem]
  MEM -->|No| REWRITE[Rewrite Query - joins, sargable predicates]
  NEWIDX --> RETEST[Re-run and Compare Plan]
  TUNE --> RETEST
  REWRITE --> RETEST
  STAT --> RETEST
  RETEST --> DONE[Validate Under Production-like Load]
```

## Commands

### Command 1

PostgreSQL: show the real execution plan with actual timing and buffer/cache usage, the primary diagnostic tool.

```text
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT * FROM orders WHERE customer_id = 42;
```

### Command 2

SQL Server: enable I/O and CPU time reporting for subsequent queries in the session to quantify logical reads.

```text
SET STATISTICS IO, TIME ON;
```

### Command 3

MySQL 8.0.18+: show the optimizer's actual chosen plan with real timing per operation.

```text
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 42;
```

### Command 4

PostgreSQL: find the top queries by cumulative execution time across the whole workload, not just one run.

```text
SELECT query, calls, total_exec_time, mean_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;
```

### Command 5

SQL Server: surface indexes the optimizer would have used if they existed, ranked by estimated impact.

```text
SELECT * FROM sys.dm_db_missing_index_details ORDER BY (avg_total_user_cost * avg_user_impact * (user_seeks + user_scans)) DESC;
```

## Automation scripts

### find_missing_and_unused_indexes.sql

```sql
-- Cross-checks for SQL Server: missing index suggestions AND unused existing indexes.
-- Run during a representative business period, not right after a restart (stats reset).

-- Part 1: Top missing index candidates by estimated impact
SELECT TOP 20
    d.statement AS table_name,
    d.equality_columns,
    d.inequality_columns,
    d.included_columns,
    ROUND(s.avg_total_user_cost * s.avg_user_impact * (s.user_seeks + s.user_scans), 2) AS impact_score
FROM sys.dm_db_missing_index_details d
JOIN sys.dm_db_missing_index_groups g ON d.index_handle = g.index_handle
JOIN sys.dm_db_missing_index_group_stats s ON g.index_group_handle = s.group_handle
ORDER BY impact_score DESC;

-- Part 2: Existing indexes with near-zero reads but real write cost
SELECT
    OBJECT_NAME(i.object_id) AS table_name,
    i.name AS index_name,
    s.user_seeks, s.user_scans, s.user_lookups, s.user_updates
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s
    ON i.object_id = s.object_id AND i.index_id = s.index_id AND s.database_id = DB_ID()
WHERE i.type_desc = 'NONCLUSTERED'
  AND ISNULL(s.user_seeks,0) + ISNULL(s.user_scans,0) + ISNULL(s.user_lookups,0) = 0
  AND ISNULL(s.user_updates,0) > 1000
ORDER BY s.user_updates DESC;
```

## Lab

**Objective:** Reproduce a full-scan-to-seek tuning cycle on a local PostgreSQL or SQL Server instance using a synthetic million-row table.

### Steps

1. Create a table orders with 1,000,000 synthetic rows (use generate_series in PostgreSQL or a numbers table trick in SQL Server) including customer_id, order_date, and status columns.
2. Run a filtered query WHERE customer_id = 42 and capture EXPLAIN (ANALYZE, BUFFERS) or the SQL Server actual plan; note the scan type and duration.
3. Observe a sequential/table scan and the row count read (should be ~1,000,000 for a scan vs. a handful for a seek).
4. Create a targeted index: CREATE INDEX ix_orders_customer ON orders(customer_id) (add INCLUDE columns for a covering index if the query selects extra columns).
5. Re-run the identical query and capture the new plan.
6. Update table statistics manually (ANALYZE orders; or UPDATE STATISTICS orders;) and confirm the estimated row count now matches actual.
7. Add a second predicate on order_date and test whether the single-column index is still used efficiently, then build a composite index if not.
8. Load-test with pgbench or a simple loop of 100 concurrent queries before and after indexing to quantify the throughput improvement.

### Validation

Before indexing: plan shows Seq Scan / Table Scan reading ~1,000,000 rows with execution time in the hundreds of milliseconds or more.,After indexing: plan shows Index Scan/Seek reading only the matching rows, with execution time dropping by an order of magnitude or more.,Estimated row count in the plan is within a small margin of actual row count after statistics update.,Documented before/after timing numbers demonstrate the measurable performance gain.

## Operational automation

### Automating query performance management

- **Continuous plan capture:** enable Query Store (SQL Server) or pg_stat_statements/pg_stat_monitor (PostgreSQL) permanently in production; they retain historical plans and runtime stats without needing to reproduce a slow query manually.
- **Regression detection:** scheduled jobs compare current mean execution time per query hash against a rolling baseline and alert when a query regresses beyond a threshold (Query Store's automatic plan regression detection can even auto-revert on SQL Server).
- **Index advisor pipelines:** run missing-index and unused-index reports weekly, feed candidate indexes into a review queue rather than auto-applying, since blind automation can add index bloat.
- **Statistics maintenance:** automate statistics updates on high-churn tables via Ola Hallengren's scripts or PostgreSQL autovacuum's analyze threshold tuning, keyed off row-modification counters rather than a fixed schedule.
- **Load-test gating in CI/CD:** run EXPLAIN plan diffs or a lightweight pgbench/HammerDB benchmark against schema-change pull requests to catch performance regressions before they reach production.

## Troubleshooting

### Scenario 1: A query is fast in dev/test but slow in production with identical SQL.

**Likely cause:** Data volume, distribution, or statistics differ significantly between environments, causing the optimizer to choose a different (worse) plan in production - a classic 'works on my machine' database problem.

**Resolution:** Always test performance against production-scale, production-distribution data (a sanitized restore, not a synthetic small dataset) and compare actual execution plans, not just query text.

### Scenario 2: The same query runs fast most of the time but occasionally very slow.

**Likely cause:** Parameter sniffing: the cached plan was compiled for an atypical parameter value (e.g., a customer_id with millions of rows) and is now being reused for typical small-result parameters, or vice versa.

**Resolution:** Use OPTION (RECOMPILE) for genuinely variable-skew queries, OPTIMIZE FOR a representative value, or enable Query Store plan forcing / adaptive query processing to stabilize on a good plan.

### Scenario 3: Adding an index made write-heavy operations noticeably slower without helping reads much.

**Likely cause:** The new index was redundant with an existing one, poorly targeted (wrong column order), or the table has high write volume where every index adds maintenance overhead disproportionate to the read benefit.

**Resolution:** Review existing indexes for overlap before adding new ones, verify the read benefit with before/after EXPLAIN plans, and drop the index if the write cost outweighs the rarely-hit read gain.

### Scenario 4: EXPLAIN shows an index exists and should be used, but the optimizer still chooses a full scan.

**Likely cause:** Stale statistics make the optimizer believe a scan is cheaper, or a function/type cast on the indexed column made the predicate non-sargable (e.g., WHERE CAST(customer_id AS TEXT) = '42').

**Resolution:** Update statistics, rewrite the predicate to avoid wrapping the indexed column in a function or implicit conversion, and verify data type match between the column and the literal/parameter.

### Scenario 5: A batch DELETE of millions of rows locks the table and blocks the application for minutes.

**Likely cause:** A single large DML statement holds locks (and grows the transaction log/WAL) for its entire duration, and can trigger lock escalation to a table-level lock.

**Resolution:** Batch the delete into chunks (e.g., DELETE TOP 10000 ... in a loop, or DELETE ... WHERE id IN (SELECT ... LIMIT 10000)) with short pauses between batches, and consider partitioning the table so old data can be dropped by partition switch instead of row-by-row delete.

## Interview questions

### 1. What is the difference between an index seek and an index scan, and why does it matter?

A seek uses the index's B-tree structure to navigate directly to the matching rows, with cost roughly proportional to the number of matching rows plus tree depth. A scan reads every row in the index or table sequentially to find matches, with cost proportional to total table size regardless of how selective the filter is. On a large table, a scan where a seek was possible can be orders of magnitude slower, and is the most common symptom investigated during tuning.

### 2. How do stale statistics cause bad query plans?

The query optimizer estimates row counts (cardinality) from statistics histograms to decide join order, algorithm choice, and memory grants. If statistics are stale relative to actual data (e.g., a table grew 10x since the last update), the optimizer's cost estimates are wrong, leading it to choose a plan that would have been optimal for the old data distribution but is poor for the current one - commonly seen as a nested loop join chosen for what is now a huge row count, or an undersized memory grant causing spills.

### 3. What is parameter sniffing and how do you mitigate it?

The database compiles and caches an execution plan the first time a parameterized query runs, using that call's actual parameter values to estimate cardinality. If the data distribution is skewed (some parameter values match a few rows, others match millions), the cached plan can be badly suited to later calls with different parameter values. Mitigations include OPTION(RECOMPILE) for highly variable queries, query hints to optimize for a representative value, or plan-per-value strategies enabled by adaptive query processing.

### 4. When would you choose to denormalize or add a covering index versus rewriting the query?

If the query pattern is fixed and high-frequency (e.g., a hot dashboard query), a covering index that includes all selected columns avoids key/bookmark lookups and is usually the highest ROI fix. If the query itself is structurally inefficient - correlated subqueries, unnecessary DISTINCT, or SELECT * pulling unused columns - rewriting first is cheaper than compensating with ever more indexes, and keeps write overhead lower.

### 5. How would you approach tuning a reporting query that joins ten tables and takes minutes to run?

Start with the actual execution plan to find which join or scan dominates cost, not by guessing. Check whether the largest driving table is filtered early (predicate pushdown) or the join order is scanning it repeatedly. Consider materializing an intermediate aggregate (indexed view, materialized view, or a nightly summary table) if the report doesn't need real-time data, since a report over ten normalized tables is often a candidate for a denormalized reporting schema rather than query-level micro-tuning.

## Certification alignment

- DP-300 - Optimize query performance in Azure SQL
- AWS Certified Database Specialty - performance tuning and monitoring
- Oracle Database Performance Tuning Certified Expert
- MySQL Database Administrator - query optimization domain

## References

- Use The Index, Luke! - use-the-index-luke.com
- PostgreSQL documentation - Chapter: Performance Tips (EXPLAIN)
- Microsoft Learn: Query Store overview and best practices
- Percona Blog - MySQL EXPLAIN ANALYZE and indexing strategy

## Suggested video search

SQL query execution plan tuning indexing strategy deep dive

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
