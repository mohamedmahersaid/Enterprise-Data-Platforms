---
id: 'db-cassandra-distributed'
title: 'Cassandra Distributed Architecture & Tunable Consistency'
level: 'Expert'
forest: 'Databases'
tree: 'NoSQL & Distributed'
branch: 'Wide-Column & Cloud-Native'
---

# Cassandra Distributed Architecture & Tunable Consistency

**Level:** Expert
**Tree:** [NoSQL & Distributed](../README.md)
**Branch:** [Wide-Column & Cloud-Native](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

Apache Cassandra is a masterless, wide-column distributed database built for linear horizontal scalability and high write throughput with no single point of failure. Every node is structurally identical (no primary/replica distinction); data is distributed via **consistent hashing** around a token ring, and each node owns a range of tokens. A **partition key** determines which node(s) hold a row (via hashing), and Cassandra replicates each partition to RF (replication factor) nodes, typically 3, often across multiple racks/datacenters for fault tolerance.

Cassandra's defining feature is **tunable consistency**: for each read or write, the client chooses a consistency level (ONE, QUORUM, LOCAL_QUORUM, ALL) trading off latency/availability against consistency. The formula R + W > RF guarantees strong (read-your-writes) consistency - e.g., with RF=3, QUORUM writes (2 acks) plus QUORUM reads (2 acks) always overlap on at least one up-to-date replica. Writes are extremely fast because they are append-only: a write goes to an in-memory memtable and a durable commit log, later flushed to immutable SSTable files on disk; there are no in-place updates, and deletes are tombstones, resolved during **compaction** which merges SSTables and reclaims space.

Data modeling in Cassandra is query-first, not normalized: because joins do not exist, tables are denormalized per query pattern, with the partition key chosen to distribute load evenly (avoiding hot partitions) and the clustering columns defining on-disk sort order within a partition. Anti-patterns include unbounded partitions (a partition that grows forever, e.g., keyed only by a fixed value), and using ALLOW FILTERING which forces a full scan across nodes. Operationally, `nodetool repair` combats data drift from missed writes (hinted handoff covers short outages, but repair is required for anti-entropy beyond the hint window), and vnodes distribute token ranges more evenly across heterogeneous hardware.

## Architecture and flow

```mermaid
flowchart TD
  CLI[Client Driver - Token Aware] --> N1[Node A - Tokens 0-99]
  CLI --> N2[Node B - Tokens 100-199]
  CLI --> N3[Node C - Tokens 200-299]
  N1 -->|replicates RF=3| N2
  N2 -->|replicates RF=3| N3
  N3 -->|replicates RF=3| N1
  subgraph Write Path on One Node
    W[Write Request] --> CL[Commit Log - durable]
    W --> MT[Memtable - in-memory]
    MT -->|flush| SST[SSTable - immutable on disk]
    SST -->|periodic| COMP[Compaction - merge + remove tombstones]
  end
```

## Commands

### Command 1

Show every node's state (UN=up/normal), load, and token ownership - the primary cluster health command.

```text
nodetool status
```

### Command 2

Show cluster name, snitch, partitioner, and schema version agreement across nodes - catches schema disagreement.

```text
nodetool describecluster
```

### Command 3

CQL query following the required pattern: equality on partition key, then range on clustering columns - avoids ALLOW FILTERING.

```text
SELECT * FROM keyspace.table WHERE partition_key = ? AND clustering_col > ?;
```

### Command 4

Run anti-entropy repair on the primary range of this node to reconcile any missed writes beyond the hinted-handoff window.

```text
nodetool repair -pr keyspace_name
```

### Command 5

In cqlsh, set the consistency level for subsequent statements - demonstrates the R+W>RF tunable consistency model in practice.

```text
CONSISTENCY QUORUM;
```

## Automation scripts

### cassandra_cluster_check.sh

```bash
#!/usr/bin/env bash
# Check Cassandra cluster health: node status, schema agreement, and pending compactions.
set -euo pipefail

status_out=$(nodetool status)
down_nodes=$(echo "$status_out" | grep -c '^DN' || true)
echo "$status_out"
if [ "$down_nodes" -gt 0 ]; then
  echo "ALERT: $down_nodes node(s) reported DOWN"
fi

schema_versions=$(nodetool describecluster | grep -A5 'Schema versions' | grep -Ec '^\s*[0-9a-f-]{36}:')
if [ "$schema_versions" -gt 1 ]; then
  echo "ALERT: schema disagreement detected across $schema_versions version group(s)"
fi

pending=$(nodetool compactionstats | grep 'pending tasks' | awk '{print $3}')
echo "Pending compactions: $pending"
if [ -n "$pending" ] && [ "$pending" -gt 100 ]; then
  echo "WARN: high pending compaction backlog ($pending) - check compaction throughput settings"
fi

if [ "$down_nodes" -gt 0 ] || [ "$schema_versions" -gt 1 ]; then
  exit 2
fi
echo "OK: cluster healthy"
```

## Lab

**Objective:** Build a 3-node Cassandra cluster in a home lab (Docker or VMs), model a query-first table, and observe tunable consistency and repair.

### Steps

1. Run three Cassandra containers/VMs configured with the same cluster_name and seeds pointing to node 1; set distinct listen_address per node.
2. Confirm nodetool status on any node shows all three as UN (Up/Normal) with roughly equal token ownership.
3. Create a keyspace with NetworkTopologyStrategy and replication_factor 3: CREATE KEYSPACE shop WITH replication = {'class':'NetworkTopologyStrategy','datacenter1':3};
4. Design a query-first table for 'get all orders for a customer, newest first': CREATE TABLE orders_by_customer (customer_id int, order_id timeuuid, status text, PRIMARY KEY (customer_id, order_id)) WITH CLUSTERING ORDER BY (order_id DESC);
5. Insert sample rows with CONSISTENCY QUORUM set, then read them back with CONSISTENCY QUORUM and confirm results.
6. Stop one node to simulate a failure; confirm QUORUM reads/writes still succeed (2 of 3 nodes up satisfies quorum) while ONE-node-down ALL-consistency operations would fail.
7. Restart the stopped node after inserting new data while it was down, then run nodetool repair -pr on it to reconcile missed writes.
8. Attempt a query with a non-partition-key filter and confirm Cassandra rejects it unless ALLOW FILTERING is added, then discuss why that's an anti-pattern.

### Validation

nodetool status shows all three nodes UN with balanced token/load distribution.,QUORUM reads and writes succeed with one node down (2 of 3 available), demonstrating the R+W>RF guarantee.,After the downed node rejoins and repair runs, a read from that node returns the data it missed while offline.,A non-partition-key query fails with an error suggesting ALLOW FILTERING, confirming Cassandra's query-first modeling constraint is enforced.

## Operational automation

### Automating Cassandra operations

- **Scheduled repair automation:** run nodetool repair (or Reaper, the purpose-built repair scheduling tool) on a rolling schedule across the cluster so anti-entropy repair completes within gc_grace_seconds, preventing resurrected tombstones (zombie data).
- **Health monitoring:** integrate the cluster check script (or the Cassandra Prometheus JMX exporter) into monitoring, alerting on down nodes, schema disagreement, pending compactions, and dropped mutations.
- **Capacity and compaction tuning automation:** monitor SSTable count per table and compaction throughput; auto-throttle nodetool setcompactionthroughput during business hours and raise it during maintenance windows.
- **Topology-aware deployment:** use Terraform/Ansible to provision new nodes with correct rack/datacenter assignment matching the snitch configuration, and automate token/bootstrap validation before the node is marked in-service.
- **Backup automation:** schedule nodetool snapshot across all nodes on a common schedule, ship snapshots to object storage, and periodically validate restorability in an isolated test cluster.

## Troubleshooting

### Scenario 1: Reads intermittently return stale or missing data despite QUORUM consistency.

**Likely cause:** Replication factor and consistency levels were not actually satisfying R+W>RF (e.g., writes used consistency ONE while reads used ONE, with RF=3), or hinted handoff exceeded max_hint_window and repair was never run.

**Resolution:** Audit actual write/read consistency levels used by the application against the R+W>RF formula, and schedule regular nodetool repair (or Reaper) to reconcile any data that exceeded the hint window during node downtime.

### Scenario 2: One node is significantly hotter (higher CPU/disk) than the rest of the cluster.

**Likely cause:** A hot partition: the partition key has low cardinality or a small number of values receive disproportionate traffic, concentrating reads/writes on the replicas owning that partition regardless of overall cluster size.

**Resolution:** Redesign the partition key to include a higher-cardinality component (e.g., bucket by time period or hash suffix) so traffic spreads across more partitions and therefore more nodes.

### Scenario 3: Query fails with 'Cannot execute this query as it might involve data filtering'.

**Likely cause:** The WHERE clause filters on a column that is not the partition key or a valid clustering-column prefix, which would require scanning across nodes rather than routing to specific replicas.

**Resolution:** Redesign the table to match the actual query pattern (Cassandra is query-first, not normalized), creating a secondary table or materialized view keyed appropriately, rather than forcing ALLOW FILTERING which does not scale.

### Scenario 4: Disk usage keeps growing even though old data is being deleted.

**Likely cause:** Deletes create tombstones rather than immediately freeing space; tombstones are only purged during compaction after gc_grace_seconds has elapsed, and if compaction falls behind or repair hasn't run within that window, tombstones and superseded SSTables accumulate.

**Resolution:** Monitor compaction backlog and tune compaction strategy (e.g., TimeWindowCompactionStrategy for time-series data), ensure repair runs within gc_grace_seconds, and consider lowering gc_grace_seconds only after confirming repair cadence is reliably faster than it.

### Scenario 5: Cluster-wide latency spikes after adding a new node.

**Likely cause:** The new node is streaming data during bootstrap (joining the ring) and/or the cluster is running a large repair or compaction concurrently, consuming I/O and network bandwidth shared with client traffic.

**Resolution:** Throttle streaming and compaction throughput during business hours (nodetool setstreamthroughput, setcompactionthroughput), schedule node additions and repairs for low-traffic windows, and add nodes one at a time rather than in bulk.

## Interview questions

### 1. Explain Cassandra's R + W > RF consistency formula with a concrete example.

With replication factor RF=3, if a write requires acknowledgment from R replicas and a subsequent read requires responses from W replicas, and R + W > RF, then the read and write sets are mathematically guaranteed to overlap on at least one replica, meaning the read will see the most recent write. For example, QUORUM write (2 of 3) plus QUORUM read (2 of 3) gives 2+2=4 > 3=RF, guaranteeing overlap and strong consistency, whereas ONE+ONE=2 is not greater than 3 and can return stale data.

### 2. Why is Cassandra data modeling described as 'query-first' rather than normalized?

Cassandra has no joins and enforces that queries filter by partition key (and optionally clustering columns) for efficient routing to the owning replicas; querying any other way requires an expensive full-cluster scan. Because of this, schema design starts from the application's actual query patterns and denormalizes data into purpose-built tables per query (often duplicating data across multiple tables) rather than starting from a normalized entity-relationship model and joining at query time.

### 3. What is a tombstone in Cassandra and why can it cause operational problems?

Because SSTables are immutable, a DELETE does not remove data immediately; it writes a tombstone marker that suppresses the deleted data during reads until compaction physically removes both the tombstone and the data it shadows, which only happens after gc_grace_seconds. If repair does not run within that window, a node that missed the delete (was down) can later resurrect the 'deleted' data once the tombstone is purged elsewhere - this is why regular repair is mandatory, not optional.

### 4. How does Cassandra handle a node failure without a master, and what is hinted handoff?

Because every node is a peer, there's no failover election needed - other replicas for the affected partitions simply continue serving reads/writes at the client's chosen consistency level, as long as enough replicas remain up to satisfy it. Hinted handoff lets a coordinator node temporarily store ('hint') writes intended for a down replica and replay them once it rejoins, reducing the staleness window, though it is not a substitute for regular anti-entropy repair for longer outages.

### 5. You need to add a filter on a non-key column for an existing high-traffic table. What are your options?

Options include: creating a new denormalized table keyed appropriately for the new query pattern and dual-writing to both tables; using a Cassandra materialized view (with care, as they have known consistency caveats under node failure); adding a secondary index only if the column has low-to-moderate cardinality and the table is not extremely high-throughput, since secondary indexes in Cassandra scan per-node and don't scale well for high-cardinality or high-write tables; or moving that specific access pattern to a search layer like Elasticsearch fed by CDC from Cassandra.

## Certification alignment

- DataStax Certified Cassandra Administrator / Developer
- AWS Certified Database Specialty - Keyspaces (Cassandra-compatible) architecture
- AZ-305 - Azure Solutions Architect: distributed NoSQL data store design
- CKA - StatefulSet and distributed system operational patterns

## References

- Apache Cassandra documentation - cassandra.apache.org/doc
- DataStax Academy - Cassandra data modeling courses
- The Last Pickle Blog - Cassandra repair and operations (thelastpickle.com)
- Reaper documentation - cassandra-reaper.io

## Suggested video search

Cassandra distributed architecture consistent hashing tunable consistency explained

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
