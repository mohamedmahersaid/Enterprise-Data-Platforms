---
id: 'db-mongodb-fundamentals'
title: 'MongoDB Data Modeling, Replica Sets & Sharding'
level: 'Advanced'
forest: 'Databases'
tree: 'NoSQL & Distributed'
branch: 'Document & Key-Value'
---

# MongoDB Data Modeling, Replica Sets & Sharding

**Level:** Advanced
**Tree:** [NoSQL & Distributed](../README.md)
**Branch:** [Document & Key-Value](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

MongoDB is a document database storing BSON documents in collections, favoring flexible schemas and embedding related data over strict normalization. Data modeling in MongoDB is workload-driven rather than normalization-driven: **embedding** (nesting related data inside one document) suits one-to-few relationships accessed together (an order with its line items), avoiding joins and giving atomic single-document writes. **Referencing** (storing an ObjectId pointing to another collection) suits one-to-many or many-to-many relationships, large or unbounded sub-arrays, or data accessed independently. Choosing wrong leads to either unbounded document growth (documents have a 16 MB limit) or excessive application-side joins via $lookup.

**Replica sets** provide HA: one primary accepts writes, secondaries replicate via the oplog (a capped collection recording all writes) and can serve reads. An odd number of voting members (or an arbiter) prevents split-brain elections. Write concern (w: 1, w: majority) and read concern/read preference control the consistency-availability trade-off per operation - w: majority combined with journaled writes gives durability comparable to a relational commit.

**Sharding** partitions data horizontally across shards (each a replica set) using a shard key, which must be chosen carefully: a low-cardinality or monotonically increasing key (like a timestamp) creates hot shards and jumbo chunks. Config servers store cluster metadata and mongos routers direct queries to the correct shard(s) based on the shard key, or scatter-gather across all shards when the key isn't in the query filter. Aggregation pipelines ($match, $group, $lookup, $unwind) are MongoDB's primary analytics tool, and compound/partial/TTL indexes are essential for both performance and data lifecycle management.

## Architecture and flow

```mermaid
flowchart TD
  APP[Application Driver] --> MR[mongos Router]
  MR --> CFG[Config Server Replica Set - cluster metadata]
  MR --> SH1[Shard 1 - Replica Set]
  MR --> SH2[Shard 2 - Replica Set]
  MR --> SH3[Shard 3 - Replica Set]
  subgraph SH1[Shard 1]
    P1[Primary] --> S1a[Secondary]
    P1 --> S1b[Secondary]
  end
  P1 -->|oplog tailing| S1a
  P1 -->|oplog tailing| S1b
```

## Commands

### Command 1

In mongosh, show replica set member states, health, and replication lag (optimeDate per member).

```text
rs.status()
```

### Command 2

Show the query plan and actual execution stats to diagnose COLLSCAN vs IXSCAN usage.

```text
db.orders.find({customer_id: 42}).explain('executionStats')
```

### Command 3

Enable sharding on a collection using a hashed shard key to distribute writes evenly and avoid hot shards.

```text
sh.shardCollection('shop.orders', { customer_id: 'hashed' })
```

### Command 4

Create a compound index matching an equality-then-range query/sort pattern.

```text
db.orders.createIndex({ status: 1, order_date: -1 })
```

### Command 5

Check replica set status while confirming majority write concern is achievable across the set.

```text
db.runCommand({ replSetGetStatus: 1, writeConcern: { w: 'majority' } })
```

## Automation scripts

### check_replicaset_lag.js

```javascript
// mongosh script: alert if any secondary's replication lag exceeds threshold.
// Usage: mongosh --quiet mongodb://user:pass@host:27017/admin check_replicaset_lag.js
const MAX_LAG_SECONDS = 30;
const status = rs.status();
const primary = status.members.find(m => m.stateStr === 'PRIMARY');
if (!primary) {
  print('ALERT: no PRIMARY found in replica set - possible election in progress');
  quit(2);
}
let worst = 0;
status.members.forEach(m => {
  if (m.stateStr === 'SECONDARY') {
    const lagMs = primary.optimeDate - m.optimeDate;
    const lagSec = Math.round(lagMs / 1000);
    print('Secondary ' + m.name + ' lag: ' + lagSec + 's, health: ' + m.health);
    if (lagSec > worst) worst = lagSec;
    if (m.health !== 1) {
      print('ALERT: member ' + m.name + ' is unhealthy');
    }
  }
});
if (worst > MAX_LAG_SECONDS) {
  print('ALERT: max secondary lag ' + worst + 's exceeds threshold ' + MAX_LAG_SECONDS + 's');
  quit(2);
}
print('OK: replica set healthy, max lag ' + worst + 's');
```

## Lab

**Objective:** Deploy a 3-node MongoDB replica set locally, model an embedding-vs-referencing decision, and observe failover.

### Steps

1. Run three mongod instances on different ports (27017-27019) locally or via Docker Compose, each with --replSet rs0.
2. Connect with mongosh to the first instance and initiate the set: rs.initiate() with a members array listing all three hosts.
3. Confirm rs.status() shows one PRIMARY and two SECONDARY members with health: 1.
4. Model a one-to-few relationship by embedding: insert orders documents with an embedded items array; query and confirm a single read returns the full order.
5. Model a one-to-many relationship by referencing: create a customers collection and an orders collection with a customer_id reference; use $lookup to join them in an aggregation pipeline.
6. Write with { writeConcern: { w: 'majority' } } and confirm the operation waits for replication before acknowledging.
7. Kill the mongod process hosting the current PRIMARY and observe rs.status() on a surviving node during the election.
8. Reconnect the application and confirm write operations succeed against the new PRIMARY without code changes (using a replica set connection string).

### Validation

rs.status() initially shows exactly one PRIMARY and two healthy SECONDARY members.,The embedded-order query returns the order and its items in a single round trip with no $lookup needed.,The referenced-data aggregation with $lookup correctly joins customer and order documents.,After killing the primary, a new PRIMARY is elected within seconds and the driver's connection string (with all three hosts listed) automatically reconnects.

## Operational automation

### Automating MongoDB operations

- **Ops Manager / Atlas automation:** MongoDB Atlas (or self-hosted Ops Manager) automates replica set provisioning, rolling upgrades, and automatic failover, exposing infrastructure-as-code via Terraform providers for cluster tier, sharding, and network peering.
- **Continuous lag monitoring:** run check_replicaset_lag.js on a schedule and pipe into a monitoring stack (Prometheus mongodb_exporter, Atlas built-in alerts) with paging on sustained lag or member health degradation.
- **Index lifecycle automation:** use the Atlas Performance Advisor or db.collection.aggregate with $indexStats to identify unused indexes, and script createIndex/dropIndex changes through a reviewed migration pipeline rather than ad hoc console commands.
- **Backup automation:** schedule continuous, oplog-based backups (Atlas continuous backup or mongodump combined with oplog tailing) enabling point-in-time restore; validate restores automatically in a sandbox cluster monthly.
- **Shard key rollout automation:** for new collections, script pre-splitting and chunk pre-allocation before go-live to avoid a slow initial balancing period under production load.

## Troubleshooting

### Scenario 1: Writes intermittently fail with 'not master' or the driver reports no primary available.

**Likely cause:** A replica set election is in progress (network partition, primary crash, or a forced stepDown), and the driver has not yet discovered the new primary.

**Resolution:** Use a replica-set-aware connection string (all members listed, retryWrites=true) so drivers auto-discover topology changes, and design application retry logic for transient election windows rather than treating them as hard failures.

### Scenario 2: A collection's documents keep hitting the 16 MB size limit.

**Likely cause:** An embedded array (e.g., comments, log entries) is unbounded and grows indefinitely inside a single document instead of being modeled as a separate referenced collection.

**Resolution:** Refactor the unbounded sub-list into its own collection referencing the parent document's _id, or use the outlier/bucket pattern to cap array growth per document.

### Scenario 3: Sharded cluster shows severe data skew - one shard has 10x the data of others.

**Likely cause:** The shard key has low cardinality or is monotonically increasing (e.g., an ObjectId or incrementing counter), causing new writes to concentrate on a single 'hot' chunk/shard.

**Resolution:** Choose a higher-cardinality, more evenly distributed shard key (compound key or hashed shard key), and use sh.splitAt / pre-splitting to redistribute chunks; for existing skew, live-migrate to a new shard key via a resharding operation (MongoDB 5.0+).

### Scenario 4: Aggregation pipeline with $lookup is extremely slow.

**Likely cause:** The foreign field used in $lookup is not indexed, forcing a collection scan on the joined collection for every document in the pipeline.

**Resolution:** Create an index on the foreign field referenced by $lookup, and where possible restructure to embed the frequently-joined data instead of relying on cross-collection joins for hot query paths.

### Scenario 5: Application reads return stale data immediately after a write from another request.

**Likely cause:** Read preference is set to secondaryPreferred or secondary, and the read landed on a replica that has not yet applied the write via oplog replication.

**Resolution:** Use read preference primary (or 'majority' read concern with causal consistency / read-your-writes sessions) for workflows that require immediate read-after-write consistency, reserving secondary reads for eventually-consistent reporting workloads.

## Interview questions

### 1. How do you decide between embedding and referencing in MongoDB schema design?

Embed when the related data is accessed together, has a bounded size, and benefits from atomic single-document writes - typically one-to-few relationships like an order and its line items. Reference when the relationship is one-to-many or many-to-many with unbounded growth, when the related data is large or accessed independently, or when multiple parents would need updating on every change to the child, since embedding would then duplicate and desynchronize data.

### 2. How does a MongoDB replica set achieve high availability?

A replica set consists of one primary and multiple secondaries that continuously replicate the primary's oplog (a capped collection of write operations). If the primary becomes unreachable, the remaining members hold an election (using a Raft-like consensus protocol) and promote the most up-to-date, eligible secondary to primary, typically completing within a few seconds. Clients using a replica-set-aware driver automatically discover the new primary.

### 3. What determines a good shard key, and what goes wrong with a bad one?

A good shard key has high cardinality, distributes writes evenly, and matches common query patterns so queries can be routed to a single shard (targeted) rather than broadcast to all shards (scatter-gather). A bad key - low cardinality or monotonically increasing - creates hot shards where one shard absorbs disproportionate write traffic and storage, defeating the purpose of horizontal scaling and potentially requiring an expensive re-sharding operation later.

### 4. Explain write concern and read concern and how they trade off consistency versus performance.

Write concern controls how many replica set members must acknowledge a write before the driver considers it successful - w:1 is fast but risks loss if the primary fails before replicating, w:majority ensures the write survives any single-node failure at the cost of waiting for replication. Read concern controls the isolation/durability guarantee of data returned by a read - 'local' can return data that might later be rolled back, 'majority' only returns data acknowledged by a majority of the set, giving stronger consistency at a small latency cost.

### 5. Why can $lookup aggregation stages become a performance bottleneck at scale, and what's the alternative?

$lookup performs what is effectively a join by querying the foreign collection for each document (or batch) in the pipeline; without an index on the foreign field this becomes a collection scan repeated many times, and across shards it can require scatter-gather. The scalable alternative is denormalizing/embedding the frequently-needed foreign data directly into the primary document at write time, trading storage and write complexity for read performance.

## Certification alignment

- MongoDB Certified DBA Associate/Professional
- MongoDB Certified Developer Associate - data modeling
- AWS Certified Database Specialty - DocumentDB (MongoDB-compatible) architecture
- AZ-305 - Azure Solutions Architect: design data storage solutions for non-relational data

## References

- MongoDB Manual - Data Modeling and Replication chapters (mongodb.com/docs)
- MongoDB University - M103: Basic Cluster Administration
- MongoDB Manual - Sharding chapter, Shard Key selection
- MongoDB Blog - Schema Design Patterns series

## Suggested video search

MongoDB replica set and sharding architecture deep dive

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
