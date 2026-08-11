---
id: 'db-cosmosdb-dynamodb'
title: 'Cosmos DB & DynamoDB: Cloud-Native NoSQL'
level: 'Advanced'
forest: 'Databases'
tree: 'NoSQL & Distributed'
branch: 'Wide-Column & Cloud-Native'
---

# Cosmos DB & DynamoDB: Cloud-Native NoSQL

**Level:** Advanced
**Tree:** [NoSQL & Distributed](../README.md)
**Branch:** [Wide-Column & Cloud-Native](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

Azure Cosmos DB and AWS DynamoDB are fully managed, serverless-capable NoSQL databases designed for predictable low-latency performance at any scale, with the provider handling partitioning, replication, and failover transparently. Both are built around a **partition key** (Cosmos DB) or **partition key + optional sort key** (DynamoDB) that determines physical data placement; choosing a key with high cardinality and even access distribution is the single most important design decision in both, since a poorly chosen key creates a 'hot partition' that throttles regardless of overall provisioned capacity.

**Cosmos DB** offers five tunable consistency levels on a spectrum from Strong (linearizable, higher latency) through Bounded Staleness, Session (default - read-your-own-writes, most commonly used), Consistent Prefix, to Eventual (lowest latency, no ordering guarantee) - a level of consistency granularity beyond most NoSQL systems. It supports multiple APIs (Core/SQL, MongoDB, Cassandra, Gremlin, Table) over the same underlying engine, and multi-region writes with automatic conflict resolution policies (last-writer-wins by default, or custom merge procedures).

**DynamoDB** uses request-based (on-demand) or provisioned capacity measured in RCU/WCU (read/write capacity units), with auto-scaling to adjust provisioned throughput to demand. **Global Tables** provide multi-region active-active replication with last-writer-wins conflict resolution. DynamoDB Streams captures a time-ordered change log consumable by Lambda for event-driven architectures (materialized views, cross-table denormalization, audit trails) - the direct analog to Cosmos DB's Change Feed. Both platforms push developers toward single-table (or few-table) design with access patterns enumerated upfront, since neither supports arbitrary ad hoc joins efficiently, and both charge primarily by consumed throughput/RU rather than instance size, making cost directly tied to query and indexing efficiency.

## Architecture and flow

```mermaid
flowchart TD
  subgraph CosmosDB[Azure Cosmos DB]
    C1[Container - Partition Key] --> CF[Change Feed]
    CF --> AZF[Azure Function - materialized view]
    C1 -.5 consistency levels.-> CONS[Strong / Bounded Staleness / Session / Consistent Prefix / Eventual]
  end
  subgraph DynamoDB[AWS DynamoDB]
    D1[Table - Partition Key + Sort Key] --> DS[DynamoDB Streams]
    DS --> LAM[Lambda - materialized view / audit]
    D1 -.RCU/WCU or On-Demand.-> CAP[Capacity Mode]
    D1 -->|Global Tables replication| D2[Table Replica - Region 2]
  end
```

## Commands

### Command 1

Create a Cosmos DB SQL API container with a chosen partition key and provisioned throughput (RU/s).

```text
az cosmosdb sql container create --account-name myacct -d mydb -n orders --partition-key-path /customerId --throughput 400
```

### Command 2

Create a DynamoDB table with partition key CustomerId and sort key OrderId using on-demand billing.

```text
aws dynamodb create-table --table-name Orders --attribute-definitions AttributeName=CustomerId,AttributeType=S AttributeName=OrderId,AttributeType=S --key-schema AttributeName=CustomerId,KeyType=HASH AttributeName=OrderId,KeyType=RANGE --billing-mode PAY_PER_REQUEST
```

### Command 3

Query DynamoDB by partition key - the efficient, indexed access pattern versus a full table Scan.

```text
aws dynamodb query --table-name Orders --key-condition-expression 'CustomerId = :c' --expression-attribute-values '{":c":{"S":"cust42"}}'
```

### Command 4

Check current RU/s allocation and whether autoscale is enabled - key for diagnosing 429 throttling.

```text
az cosmosdb sql container throughput show --account-name myacct -d mydb -n orders
```

### Command 5

Switch a DynamoDB table to provisioned capacity with explicit RCU/WCU for predictable-cost workloads.

```text
aws dynamodb update-table --table-name Orders --billing-mode PROVISIONED --provisioned-throughput ReadCapacityUnits=10,WriteCapacityUnits=10
```

## Automation scripts

### check_dynamodb_throttling.py

```python
#!/usr/bin/env python3
# Check recent DynamoDB throttling (ThrottledRequests) via CloudWatch and alert if above threshold.
import boto3
import datetime
import sys

TABLE_NAME = "Orders"
THRESHOLD = 5

def main():
    cw = boto3.client("cloudwatch")
    end = datetime.datetime.utcnow()
    start = end - datetime.timedelta(minutes=15)
    try:
        resp = cw.get_metric_statistics(
            Namespace="AWS/DynamoDB",
            MetricName="ThrottledRequests",
            Dimensions=[{"Name": "TableName", "Value": TABLE_NAME}],
            StartTime=start,
            EndTime=end,
            Period=300,
            Statistics=["Sum"],
        )
    except Exception as exc:
        print(f"ERROR querying CloudWatch: {exc}", file=sys.stderr)
        sys.exit(1)

    total = sum(dp["Sum"] for dp in resp.get("Datapoints", []))
    print(f"Throttled requests for {TABLE_NAME} in last 15 min: {total}")
    if total > THRESHOLD:
        print(f"ALERT: throttling ({total}) exceeds threshold ({THRESHOLD}) - check partition key distribution or raise capacity")
        sys.exit(2)
    print("OK: no significant throttling detected")

if __name__ == "__main__":
    main()
```

## Lab

**Objective:** Provision a DynamoDB table (AWS free tier) or Cosmos DB free tier account, model an access-pattern-first schema, and observe RU/RCU consumption and throttling.

### Steps

1. Sign up for the AWS free tier or Azure free tier (Cosmos DB offers a free tier with 1000 RU/s and 25 GB).
2. Enumerate access patterns first, e.g., 'get all orders for a customer' and 'get an order by ID' - design the partition/sort key (DynamoDB) or partition key (Cosmos DB) to satisfy both.
3. Create the table/container with the chosen key (aws dynamodb create-table or az cosmosdb sql container create) and on-demand/serverless billing to start.
4. Load 1,000+ synthetic items distributed across at least 20 distinct partition key values using a small script (boto3 or the Cosmos SDK).
5. Query by partition key and confirm low, consistent latency; then attempt a full Scan (DynamoDB) or a cross-partition query (Cosmos DB) and compare cost/latency.
6. Deliberately concentrate 80% of writes on a single partition key value and observe throttling (429/ProvisionedThroughputExceededException) even though average throughput is within limits.
7. Enable DynamoDB Streams or Cosmos DB Change Feed and attach a simple consumer (Lambda or a local script) to log inserted items in real time.
8. Switch DynamoDB to provisioned capacity with auto-scaling, or Cosmos DB to autoscale throughput, and compare cost predictability versus on-demand for the test workload.

### Validation

Queries filtered by the correct key return in single-digit milliseconds with minimal RU/RCU consumption.,The full scan/cross-partition query shows measurably higher RU/RCU consumption and latency for the same logical result.,The hot-partition test produces visible throttling errors despite aggregate capacity being sufficient, demonstrating per-partition limits.,The stream/change-feed consumer receives every inserted item in near real time, confirming the event-driven integration works.

## Operational automation

### Automating Cosmos DB / DynamoDB operations

- **Autoscale and capacity automation:** enable Cosmos DB autoscale throughput or DynamoDB on-demand/auto-scaling provisioned capacity so throughput adapts to load without manual RU/RCU adjustment, paired with budget alerts since cost scales with consumption.
- **Throttling monitoring:** schedule the throttling-check script (or native CloudWatch/Azure Monitor alerts) to page when 429/ProvisionedThroughputExceededException rates spike, which usually signals a hot-partition or an inefficient query pattern needing a redesign, not just a capacity bump.
- **Change-feed/stream-driven automation:** attach Azure Functions to Cosmos DB Change Feed or Lambda to DynamoDB Streams to automatically maintain materialized views, fan out to search indexes (Cognitive Search, OpenSearch), or drive event notifications without polling.
- **Backup automation:** Cosmos DB continuous backup (point-in-time restore) and DynamoDB Point-in-Time Recovery (PITR) are enabled via a single flag; automate verification by scripting periodic restores into a scratch table/container and row-count validation.
- **Infrastructure as code:** define tables/containers, indexes, and throughput settings in Terraform or Bicep/ARM so partition key and index design changes go through code review rather than console clicks.

## Troubleshooting

### Scenario 1: DynamoDB requests fail with ProvisionedThroughputExceededException despite low overall table-level consumption.

**Likely cause:** A hot partition key: a small number of key values receive disproportionate traffic, and DynamoDB enforces per-partition throughput limits independent of total table capacity.

**Resolution:** Redesign the partition key for higher cardinality (e.g., add a random or calculated suffix and fan-out/fan-in on read), or switch to on-demand capacity mode which handles bursts more gracefully, while still fixing the underlying key design for sustained hot spots.

### Scenario 2: Cosmos DB queries return 429 (Request rate too large) even with autoscale enabled.

**Likely cause:** Autoscale has a maximum RU/s ceiling (typically 10x the minimum) that was undersized for a traffic spike, or a single cross-partition query with a large fan-out consumed a disproportionate RU budget in one request.

**Resolution:** Raise the autoscale max RU/s ceiling to match peak requirements, add a composite/appropriate index to reduce RU cost per query, and rewrite queries to include the partition key filter wherever possible to avoid expensive cross-partition fan-out.

### Scenario 3: A full table scan is being used routinely in application code and costs are far higher than expected.

**Likely cause:** The access pattern was not designed upfront, so the application resorts to Scan (DynamoDB) or a cross-partition, non-indexed query (Cosmos DB) instead of an indexed key-based Query.

**Resolution:** Revisit access patterns and add a Global Secondary Index (DynamoDB) or a composite index (Cosmos DB) matching the actual filter/sort need, replacing Scan/cross-partition queries with targeted Query operations.

### Scenario 4: Multi-region write conflicts silently overwrite data in unexpected ways.

**Likely cause:** Default last-writer-wins conflict resolution (both platforms' default for multi-region active-active) resolved a legitimate concurrent update by simply discarding one side based on a timestamp, which may not reflect business intent.

**Resolution:** For Cosmos DB, implement a custom conflict resolution policy (stored procedure merge logic) for fields needing merge semantics rather than overwrite; for DynamoDB Global Tables, redesign the item model to use additive/CRDT-friendly patterns (e.g., counters via atomic increments) where concurrent updates must merge rather than clobber.

### Scenario 5: Item size errors appear as the application evolves (400 KB limit in DynamoDB, 2 MB in Cosmos DB).

**Likely cause:** A single item/document accumulated an unbounded list or nested structure (e.g., an ever-growing order history embedded in a customer item) instead of being split into a separate keyed collection.

**Resolution:** Split unbounded child data into its own table/container item set keyed by the parent's ID plus a sort/partition discriminator, following the same embedding-limits lesson as other document/wide-item stores.

## Interview questions

### 1. What is the single most important design decision in both Cosmos DB and DynamoDB, and why?

Choosing the partition key. Both systems distribute data and enforce throughput limits at the partition level, so a key with low cardinality or skewed access concentrates traffic on a small number of physical partitions, causing throttling regardless of how much total capacity is provisioned - this cannot be fixed after the fact without a schema/key redesign and data migration, so it must be gotten right upfront based on real access patterns.

### 2. Explain Cosmos DB's five consistency levels and when you'd choose Session over Strong.

The spectrum from strongest to weakest is Strong (linearizable, reads always see the latest committed write, highest latency and lowest availability during partitions), Bounded Staleness (lag bounded by time or version count), Session (default - a single client's own writes are always visible to its own subsequent reads, but other clients may see slightly stale data), Consistent Prefix (reads never see out-of-order writes, but may be stale), and Eventual (lowest latency, no ordering guarantee). Session is chosen for the vast majority of applications because it gives read-your-own-writes behavior (critical for good UX) at a fraction of the latency and cost of Strong consistency, which is reserved for cases needing global linearizability.

### 3. How do DynamoDB Streams and Cosmos DB Change Feed enable event-driven architecture?

Both expose an ordered, durable log of item-level changes (inserts/updates/deletes) that downstream consumers (AWS Lambda for Streams, Azure Functions for Change Feed) can process without polling the primary table, enabling patterns like maintaining a denormalized materialized view, feeding a search index, triggering notifications, or building an audit trail - all decoupled from the primary read/write path so they don't consume the table's own provisioned throughput for consumers.

### 4. Why do DynamoDB and Cosmos DB push toward single-table design rather than normalized multi-table schemas?

Neither system supports efficient server-side joins across tables/containers, so satisfying multiple access patterns with separate normalized tables would require multiple round trips or client-side joins, adding latency and cost. Single-table design uses generic key structures (e.g., PK/SK with type-prefixed values) and denormalization/duplication so that most access patterns are satisfied by a single indexed query, at the cost of more complex write-time fan-out logic and upfront access-pattern enumeration.

### 5. A DynamoDB table's cost is growing faster than expected. What would you investigate?

Check whether Scan operations are being used instead of Query (Scan reads every item regardless of filter, consuming far more RCU), review Global Secondary Index write amplification (every GSI duplicates a write's WCU cost), verify on-demand vs. provisioned capacity is the right fit for the traffic pattern (bursty vs. steady), and look for hot-partition-driven over-provisioning where capacity was raised table-wide to compensate for a localized skew that a key redesign would fix more cheaply.

## Certification alignment

- AZ-305 - Azure Solutions Architect Expert: design data storage solutions (Cosmos DB)
- DP-420 - Designing and Implementing Cloud-Native Applications Using Microsoft Azure Cosmos DB
- AWS Certified Database Specialty - DynamoDB data modeling and capacity planning
- AWS Certified Solutions Architect Professional - NoSQL design patterns

## References

- Microsoft Learn: Azure Cosmos DB - Partitioning and consistency levels
- AWS Documentation: Amazon DynamoDB Developer Guide - Best Practices for Designing and Architecting
- Alex DeBrie - The DynamoDB Book (single-table design reference)
- Microsoft Learn: DP-420 learning path

## Suggested video search

Azure Cosmos DB partitioning consistency levels vs DynamoDB capacity modeling

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
