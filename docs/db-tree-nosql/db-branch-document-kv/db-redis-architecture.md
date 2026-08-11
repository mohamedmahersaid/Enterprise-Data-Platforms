---
id: 'db-redis-architecture'
title: 'Redis Architecture, Persistence & Clustering'
level: 'Intermediate'
forest: 'Databases'
tree: 'NoSQL & Distributed'
branch: 'Document & Key-Value'
---

# Redis Architecture, Persistence & Clustering

**Level:** Intermediate
**Tree:** [NoSQL & Distributed](../README.md)
**Branch:** [Document & Key-Value](README.md)
**Forest:** [Databases](../../../README.md)

## Explanation

Redis is an in-memory key-value store supporting rich data structures (strings, hashes, lists, sets, sorted sets, streams, HyperLogLog) used as a cache, session store, message broker, and lightweight primary database. Its single-threaded core event loop (per shard) processes commands atomically without lock contention, which is why single-key operations are extremely fast and predictable, but also why one slow command (a large KEYS scan or an O(N) operation on a huge collection) can stall the entire instance.

**Persistence** is optional and configurable: RDB snapshots write a compact point-in-time binary dump at intervals (fast restarts, but can lose data since the last snapshot), while AOF (Append-Only File) logs every write operation and can be configured to fsync every second (small loss window) or every write (durable, slower). Many production deployments combine both, or run Redis purely as a cache backed by a source of truth, treating data loss as tolerable.

**High availability** is provided by Redis Sentinel, which monitors primary/replica health, and upon primary failure orchestrates automatic failover by promoting a replica and reconfiguring the topology, with clients using Sentinel-aware libraries to discover the current primary. **Redis Cluster** goes further, sharding data across up to 16,384 hash slots distributed among master nodes, each with its own replicas, giving both horizontal scale and HA in one topology - clients must be cluster-aware since multi-key operations (like MSET spanning slots) are restricted unless keys share a hash tag.

Eviction policies (noeviction, allkeys-lru, volatile-ttl, etc.) determine behavior at maxmemory, critical for cache-mode deployments. Redis is not automatically durable or ACID-transactional in the relational sense - MULTI/EXEC provides optimistic-locking-style transactions (WATCH) without full isolation guarantees, so it must be architected with its trade-offs explicit.

## Architecture and flow

```mermaid
flowchart TD
  CLI[Cluster-Aware Client] --> M1[Master A - Slots 0-5460]
  CLI --> M2[Master B - Slots 5461-10922]
  CLI --> M3[Master C - Slots 10923-16383]
  M1 -->|async repl| R1[Replica A]
  M2 -->|async repl| R2[Replica B]
  M3 -->|async repl| R3[Replica C]
  subgraph Sentinel Alternative
    S1[Sentinel 1] --> P[Primary]
    S2[Sentinel 2] --> P
    S3[Sentinel 3] --> P
    P --> RP[Replica]
    S1 -.quorum vote on failure.-> RP
  end
```

## Commands

### Command 1

Show role (master/slave), connected replicas, and replication offset - the first command to run when diagnosing replication issues.

```text
redis-cli INFO replication
```

### Command 2

Sample the keyspace to find the largest keys per data type, a common source of latency spikes.

```text
redis-cli --bigkeys
```

### Command 3

List all cluster nodes, their role, slot ranges, and link status - essential for diagnosing cluster topology issues.

```text
redis-cli CLUSTER NODES
```

### Command 4

Set the eviction policy so Redis evicts least-recently-used keys once maxmemory is reached, appropriate for pure cache workloads.

```text
redis-cli CONFIG SET maxmemory-policy allkeys-lru
```

### Command 5

Continuously sample and report command latency in 5-second windows, useful for catching intermittent stalls.

```text
redis-cli --latency-history -i 5
```

## Automation scripts

### redis_health_check.sh

```bash
#!/usr/bin/env bash
# Redis health check: replication lag, memory pressure, and slowlog entries.
set -euo pipefail
HOST="${REDIS_HOST:-127.0.0.1}"
PORT="${REDIS_PORT:-6379}"
MAX_MEM_PCT=90

role=$(redis-cli -h "$HOST" -p "$PORT" INFO replication | grep '^role:' | cut -d: -f2 | tr -d '\r')
echo "Role: $role"

if [ "$role" = "slave" ]; then
  offset_lag=$(redis-cli -h "$HOST" -p "$PORT" INFO replication | grep 'master_last_io_seconds_ago:' | cut -d: -f2 | tr -d '\r')
  echo "Seconds since last master IO: $offset_lag"
  if [ "$offset_lag" -gt 10 ]; then
    echo "ALERT: replica appears disconnected from master ($offset_lag s)"
    exit 2
  fi
fi

used=$(redis-cli -h "$HOST" -p "$PORT" INFO memory | grep '^used_memory:' | cut -d: -f2 | tr -d '\r')
max=$(redis-cli -h "$HOST" -p "$PORT" CONFIG GET maxmemory | tail -1)
if [ "$max" != "0" ] && [ -n "$max" ]; then
  pct=$(( used * 100 / max ))
  echo "Memory usage: ${pct}%"
  if [ "$pct" -gt "$MAX_MEM_PCT" ]; then
    echo "ALERT: memory usage ${pct}% exceeds ${MAX_MEM_PCT}%"
    exit 2
  fi
fi

slow=$(redis-cli -h "$HOST" -p "$PORT" SLOWLOG LEN)
echo "Slowlog entries: $slow"
echo "OK: Redis healthy"
```

## Lab

**Objective:** Deploy a Redis primary with a replica and Sentinel-managed failover in a home lab, then observe automatic promotion.

### Steps

1. Install Redis on three VMs or containers: redis-primary, redis-replica, and a host for three Sentinel processes (can colocate Sentinels with the Redis nodes).
2. Configure redis-replica.conf with replicaof <primary-ip> 6379.
3. Confirm INFO replication on the primary shows connected_slaves:1 and on the replica shows role:slave with master_link_status:up.
4. Configure sentinel.conf on three nodes with sentinel monitor mymaster <primary-ip> 6379 2 (quorum of 2).
5. Start all three Sentinel processes and confirm redis-cli -p 26379 SENTINEL master mymaster reports the correct primary.
6. Set a test key on the primary and confirm it appears on the replica within milliseconds.
7. Kill the primary Redis process to simulate failure and watch the Sentinel logs for the failover sequence.
8. Confirm the replica is promoted to primary and query SENTINEL master mymaster again to see the updated topology.

### Validation

Before failure: INFO replication confirms one connected replica in sync with the primary.,SENTINEL master mymaster on all three Sentinels agrees on the same primary address before and after failover.,After killing the primary, Sentinel logs show +sdown, +odown, and +switch-master events, completing failover within the configured down-after-milliseconds plus election time.,A client reconnecting via Sentinel discovery (not a hardcoded IP) is redirected to the newly promoted primary automatically.

## Operational automation

### Automating Redis operations

- **Sentinel/Cluster-aware clients:** ensure application drivers use Sentinel discovery or cluster-mode clients so failover requires zero manual reconfiguration; hardcoded primary IPs are the most common cause of extended Redis outages.
- **Automated health checks:** schedule redis_health_check.sh (or redis_exporter for Prometheus) every 30-60 seconds; alert on replica disconnect, memory pressure near maxmemory, and growing slowlog.
- **Backup automation:** schedule RDB snapshot copies to object storage after BGSAVE completes, and rotate AOF files; for Redis Cluster, back up each shard's data independently since there is no single consolidated dataset.
- **Cluster resharding automation:** use redis-cli --cluster reshard scripted with target node IDs and slot counts as part of a capacity-scaling runbook, executed during low-traffic windows.
- **Configuration-as-code:** manage redis.conf, sentinel.conf, and eviction policy through configuration management (Ansible) so every node in the fleet is provably identical.

## Troubleshooting

### Scenario 1: Redis intermittently freezes for hundreds of milliseconds to seconds under load.

**Likely cause:** A slow O(N) command (KEYS *, a large SORT, or DEL/expiry of a huge collection) blocked the single-threaded event loop, or a fork for BGSAVE/BGREWRITEAOF caused copy-on-write memory pressure.

**Resolution:** Replace KEYS with SCAN for iteration, avoid storing extremely large collections in a single key (shard them), check SLOWLOG for the offending command, and monitor latency around BGSAVE/AOF rewrite windows, tuning them to low-traffic periods.

### Scenario 2: Memory usage grows continuously until Redis is OOM-killed.

**Likely cause:** maxmemory is unset (unbounded growth) or maxmemory-policy is noeviction while the workload expects cache-style eviction, or keys are being set without TTLs in a cache use case.

**Resolution:** Set maxmemory to a safe fraction of available RAM, choose an eviction policy matching the use case (allkeys-lru for pure cache), and audit application code to ensure cache keys always set an expiry.

### Scenario 3: Sentinel failover promotes a replica that is missing recent writes.

**Likely cause:** Asynchronous replication means the primary can acknowledge a write to the client before it reaches the replica; if the primary dies immediately after, that write is lost on failover.

**Resolution:** For critical writes, use WAIT to block until a minimum number of replicas acknowledge the write, accepting the added latency, and size Sentinel's down-after-milliseconds to avoid premature failover on transient blips that would otherwise lose in-flight writes unnecessarily.

### Scenario 4: Redis Cluster returns CROSSSLOT errors for multi-key operations.

**Likely cause:** The keys involved in a multi-key command (MSET, transactions, Lua scripts) hash to different slots, which Redis Cluster disallows since it cannot guarantee both slots are on the same node.

**Resolution:** Use hash tags (e.g., key names like {user1000}.profile and {user1000}.sessions) to force related keys into the same slot, enabling multi-key operations on that key set.

### Scenario 5: AOF rewrite or RDB save causes a large, sustained memory spike.

**Likely cause:** Redis forks a child process to write the snapshot; on Linux with overcommit disabled or insufficient free memory, copy-on-write pages during heavy concurrent writes can nearly double memory usage temporarily.

**Resolution:** Set vm.overcommit_memory=1 on the host, ensure the instance has headroom above maxmemory for fork overhead, and schedule BGSAVE/AOF rewrites during lower-write-volume windows where feasible.

## Interview questions

### 1. Why is Redis so fast, and what is the trade-off of its single-threaded design?

Redis's core command processing is single-threaded per shard, so every command executes atomically without lock contention or context-switch overhead, and since data lives in memory there's no disk I/O on the hot path - this gives sub-millisecond latency for simple operations. The trade-off is that one expensive O(N) command can block the event loop and stall every other client, so operators must avoid unbounded collections and dangerous commands like KEYS in production, using SCAN and per-key size limits instead.

### 2. Compare Redis Sentinel and Redis Cluster - when would you choose each?

Sentinel provides HA (automatic failover) for a primary/replica topology but does not shard data - all data lives on one primary's dataset size limit. It suits workloads that fit on a single node's memory but need automatic failover. Redis Cluster shards data across multiple masters using hash slots, giving both horizontal scale-out and per-shard HA (each master has its own replicas), suited to datasets too large for one node, at the cost of added client complexity (hash tags for multi-key ops, cluster-aware drivers).

### 3. Explain the difference between RDB and AOF persistence and their durability trade-offs.

RDB takes periodic point-in-time binary snapshots - fast to load on restart and compact, but any writes since the last snapshot are lost on a crash. AOF logs every write command and replays it on restart, configurable to fsync every second (up to 1 second of loss) or every write (near-zero loss, higher latency); AOF files are larger and slower to load than RDB. Production systems often enable both: RDB for fast restarts/backups, AOF for tighter durability, since Redis will prefer AOF for restart if both are present.

### 4. How does Redis Cluster decide which node owns a given key?

Redis Cluster divides the keyspace into 16,384 hash slots. A key's slot is computed with CRC16(key) mod 16384 (or the hash tag portion within {} braces if present), and each master node owns a contiguous or scattered range of slots. Clients (cluster-aware) cache the slot-to-node mapping and route commands directly to the owning node, following MOVED redirects when the mapping changes during resharding.

### 5. Your application uses Redis purely for session storage. What settings matter most?

Set every session key with a TTL (EXPIRE) matching the session lifetime so stale sessions are automatically reclaimed. Set maxmemory-policy to volatile-lru or volatile-ttl (not allkeys-*, so only keys with a TTL are eligible for eviction, protecting any non-session keys). Since session loss is usually tolerable (users just re-authenticate), AOF/RDB persistence can be relaxed or disabled in favor of pure in-memory performance, provided the availability strategy (Sentinel/Cluster) still protects against a single node failure.

## Certification alignment

- Redis Certified Developer / Redis Certified Administrator
- AWS Certified Database Specialty - ElastiCache for Redis architecture
- AZ-305 - Azure Solutions Architect: design caching solutions with Azure Cache for Redis
- CKA - Kubernetes StatefulSet patterns applied to Redis clustering

## References

- Redis documentation - redis.io/docs (Replication, Sentinel, Cluster specification)
- Redis University - RU202: Redis Streams, RU101: Introduction to Redis Data Structures
- Redis Cluster Specification - redis.io/docs/reference/cluster-spec
- AWS ElastiCache for Redis - Best Practices Guide

## Suggested video search

Redis Sentinel vs Redis Cluster architecture and failover explained

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
