# Chapter 08 · Caching with ElastiCache

> **Level:** Associate · **Time:** ~3 hours · **Prerequisites:** [Chapter 01 · Custom VPC Design](01-custom-vpc-design.md), [Chapter 06 · RDS in Depth and Aurora](06-rds-in-depth-and-aurora.md), [Chapter 07 · DynamoDB](07-dynamodb.md), [Foundation Chapter 08 · Connecting to and Managing EC2](../01-Foundation/08-connecting-and-managing-ec2.md)
> **Exam relevance:** SAA-C03 Domain 3 (High-Performing Architectures) and Domain 2 (Resilient Architectures); DVA-C02 Domain 1 (Development, caching strategies) and Domain 4 (Optimization); SOA-C02 Domain 6 (Cost and Performance Optimization)

## Learning objectives

By the end of this chapter you can:

- Explain why caching makes systems faster and cheaper, and when it makes them worse.
- Choose between Valkey/Redis OSS and Memcached, and between serverless and node-based ElastiCache.
- Implement cache-aside, write-through and TTL-based strategies, and reason about stale data.
- Handle cache invalidation, stampedes and hot keys.
- Explain cluster mode, shards, replicas, Multi-AZ and failover.
- Use a cache as a session store for stateless web servers.
- Pick an eviction policy and size a cache.
- Create, secure, test-failover and delete an ElastiCache replication group from the CLI.

---

## 1. Theory

### 1.1 Why cache

A cache is a small, fast store holding copies of data that is expensive to fetch or compute.

| Source | Typical latency |
|---|---|
| In-process memory | Nanoseconds |
| **In-memory cache over the network (ElastiCache)** | **Sub-millisecond** |
| DynamoDB | Single-digit milliseconds |
| RDS query with an index | 1-10 ms |
| RDS query with joins over large tables | 50 ms to seconds |
| External third-party API | 100 ms to seconds |

**What caching buys you:**

- **Latency:** answers in under a millisecond instead of tens of milliseconds.
- **Throughput:** one cache node handles hundreds of thousands of simple operations per second.
- **Cost:** offloading reads can let you run a smaller database, fewer replicas or fewer RCUs.
- **Protection:** the database survives traffic spikes because most reads never reach it.

**When caching hurts:**

- Data changes constantly and every read must be current (account balances during a transfer).
- Access is random with little repetition (a low **hit ratio** means you pay for the cache and still hit the DB).
- You add a cache to hide a missing index. Fix the query first (Chapter 06, Performance Insights).
- The extra moving part (invalidation bugs, cache outage) costs more than the latency it saves.

**Hit ratio** = hits / (hits + misses). Most useful caches run well above 80%. Measure it with the `CacheHits` and `CacheMisses` CloudWatch metrics.

### 1.2 Where caches live

```
 Browser cache --> CloudFront edge cache --> API Gateway cache --> App in-process cache
      (Ch 10)            (Ch 10)                 (Ch 12)                |
                                                                         v
                                                ElastiCache (this chapter) / DAX (Ch 07)
                                                                         |
                                                                         v
                                                         RDS / Aurora / DynamoDB / APIs
```

Cache as close to the user as possible for static or shared content. ElastiCache is the **shared, application-level cache**: all app servers see the same cached data.

### 1.3 ElastiCache engines: Valkey, Redis OSS, Memcached

ElastiCache is a managed in-memory data store. AWS runs the nodes, patching, monitoring, replication and failover.

- **Valkey** is the open-source (BSD-licensed) fork of Redis OSS 7.2, created in 2024 after Redis changed its license. It is wire-compatible with Redis clients and commands. AWS prices ElastiCache for Valkey lower than Redis OSS (check current pricing) and new features land on Valkey first.
- **Redis OSS** is still supported for existing workloads. You can upgrade a Redis OSS cluster to Valkey in place.
- **Memcached** is the simple, multi-threaded key-value cache.

| | Valkey / Redis OSS | Memcached |
|---|---|---|
| Data types | Strings, hashes, lists, sets, sorted sets, streams, bitmaps, HyperLogLog, geospatial, JSON | Strings (opaque blobs) only |
| Replication | Yes: primary + up to 5 replicas per shard | No |
| Multi-AZ automatic failover | Yes | No (node loss = data on that node lost) |
| Persistence / backups | Snapshots to S3, restore | No |
| Sharding | Cluster mode (server-side) | Client-side across nodes |
| Threads | Mostly single-threaded command execution (Valkey adds I/O threading) | Multi-threaded |
| Pub/sub, Lua scripts, transactions | Yes | No |
| Auth | AUTH token, RBAC users, IAM authentication | SASL (on supported versions) |
| Encryption in transit / at rest | Yes | In transit on supported versions; check current |
| Use when | Almost always: sessions, leaderboards, rate limiters, queues, cache with HA | Pure, simple, horizontally scaled cache where losing data is fine |

**Exam pattern:** "needs HA / persistence / sorted sets / pub-sub / backups" → Valkey or Redis OSS. "Simplest multi-threaded cache, no persistence needed" → Memcached.

### 1.4 Serverless vs node-based (self-designed) clusters

| | ElastiCache Serverless | Node-based cluster |
|---|---|---|
| Capacity planning | None; scales automatically | You choose node type, shards, replicas |
| Billing | Data stored (GB-hours) + ElastiCache Processing Units (ECPUs) | Per node-hour (reserved nodes available) |
| HA | Built in, data replicated across AZs | You configure replicas and Multi-AZ |
| Endpoint | One endpoint (plus a reader endpoint) | Primary/reader or configuration endpoint |
| Minimums | A minimum billed data size applies (check current) | Smallest node type |
| Best for | New or unpredictable workloads, small teams | Steady, large workloads where tuning and reserved nodes save money |

Both run **inside your VPC**. There is no public endpoint; reach them from EC2, ECS, EKS or Lambda in the VPC.

### 1.5 Caching strategies

#### Cache-aside (lazy loading)

The application owns the logic. The cache only holds what has been asked for.

```
read(key):
   value = cache.get(key)
   if value is None:                 # cache miss
       value = db.query(key)
       cache.set(key, value, ttl=300)
   return value
```

```
App --1 GET--> Cache (miss)
App --2 SELECT--> DB
App --3 SET with TTL--> Cache
next read: App --GET--> Cache (hit)
```

| Pros | Cons |
|---|---|
| Only requested data is cached (memory efficient) | First read is slow (miss penalty: 3 round trips) |
| Cache failure is not fatal: app falls back to DB | Data can be stale until TTL expires or you invalidate |
| Simple, works with any data source | Cold cache after a restart hammers the DB |

#### Write-through

Every write goes to the database **and** the cache.

```
write(key, value):
   db.update(key, value)
   cache.set(key, value, ttl=3600)
```

| Pros | Cons |
|---|---|
| Cache is always current for written data | Write latency includes the cache |
| Reads rarely miss for recently written data | Caches data that may never be read (memory waste) |
| | Still need lazy loading for data never written since the cache started |

**Combine them:** write-through on writes, cache-aside on reads, TTL on everything. This is the most common production pattern.

#### Write-behind (write-back)

Write to the cache, flush to the database asynchronously. Very fast writes, but data can be lost if the cache fails before flushing. Rarely the right answer on the exam; use a queue (Chapter 13) if you need buffered writes.

#### TTL (time to live)

Every cached item should expire. TTL caps how stale data can get and frees memory.

| Data | Example TTL |
|---|---|
| Product catalog | 5-60 minutes |
| Exchange rates | 30-60 seconds |
| User session | 30 minutes sliding |
| Feature flags | 30 seconds |
| Rendered home page fragment | 10-60 seconds |

**Add jitter** (TTL = 300 s ± random 30 s) so thousands of keys created together don't all expire together.

### 1.6 Cache invalidation

> "There are only two hard things in computer science: cache invalidation and naming things." (Phil Karlton)

Approaches, from simplest to most precise:

| Approach | How | Trade-off |
|---|---|---|
| **TTL only** | Let entries expire | Simple; stale for up to TTL |
| **Delete on write** | After updating the DB, `DEL key` | Next read reloads. Preferred over "update cache on write" because concurrent writers can't leave an old value |
| **Versioned keys** | `product:42:v17`; bump the version on change | Old entries age out; no race conditions |
| **Event-driven** | DynamoDB Streams / DB change events → Lambda → `DEL` | Accurate; more moving parts |

**Order matters:** update the database first, then delete the cache key. If you delete first, a concurrent reader may reload the old value before your DB write lands.

### 1.7 Stampedes, hot keys and other failure modes

**Cache stampede (thundering herd):** a popular key expires; 5,000 requests miss at once and all query the database.

Mitigations:

- **Locking / single-flight:** the first miss sets a short lock key (`SET lock:key 1 NX EX 10`); others wait briefly or serve stale data.
- **Early refresh:** refresh a key in the background shortly before it expires.
- **TTL jitter** to spread expirations.
- **Serve stale on error:** keep a longer-lived backup copy.

**Hot key:** one key (a celebrity's profile) receives so much traffic that one shard's CPU or network saturates. Mitigations: replicas plus read-from-replica, a small in-process cache in front, or duplicating the key (`profile:42#1..#5`) across shards.

**Big keys:** a 50 MB value blocks a single-threaded engine while it serializes. Keep values small; split large objects.

**Cache down:** with cache-aside, the app should keep working (slower) by going to the database. Make sure the database can survive that, or use rate limiting. Never make a pure cache a hard dependency without HA.

**Cold start:** after a failover to a new, empty node (Memcached) or a full restart, the hit ratio is zero. Warm critical keys deliberately.

### 1.8 Valkey/Redis OSS topology: replication, cluster mode, failover

**Cluster mode disabled** (one shard):

```
          Primary endpoint (writes)          Reader endpoint (reads across replicas)
                  |                               /                 \
          +-------v-------+   async     +--------v------+   +--------v------+
          | Primary  AZ a | ----------> | Replica  AZ b |   | Replica  AZ c |
          +---------------+             +---------------+   +---------------+
            all data on every node; scale reads with replicas, writes by bigger node
```

**Cluster mode enabled** (data sharded across many shards):

```
                       Configuration endpoint (cluster-aware clients)
                                   |
      +----------------------------+-----------------------------+
      |                            |                             |
  Shard 1 (slots 0-5460)    Shard 2 (5461-10922)         Shard 3 (10923-16383)
  primary + replicas        primary + replicas           primary + replicas
```

- The keyspace is split into **16,384 hash slots**; each shard owns a range. The client hashes each key to a slot and talks to the right shard.
- Scale **writes and memory** by adding shards; scale **reads** with replicas. Online resharding moves slots without downtime.
- Multi-key commands work only on keys in the same slot. Use **hash tags** (`{user42}:cart`, `{user42}:profile`) to force related keys into one slot.
- Limits: up to 5 replicas per shard and up to several hundred shards per cluster (check current quotas).

| | Cluster mode disabled | Cluster mode enabled |
|---|---|---|
| Shards | 1 | 1 to many |
| Max data | One node's memory | Sum of all shards |
| Write scaling | Vertical only | Horizontal |
| Client | Any Redis client | Cluster-aware client |
| Endpoint | Primary + reader | Configuration endpoint |

**Replication and failover:**

- Replication is **asynchronous**. A failover can lose the last few writes acknowledged by the primary.
- With **automatic failover** and **Multi-AZ** enabled, ElastiCache detects a failed primary and promotes the replica with the least lag, usually within tens of seconds to a couple of minutes. The **primary endpoint DNS** moves to the new primary, exactly as with RDS (Chapter 06): clients must reconnect and must not cache IPs.
- You can test it with `test-failover`.
- **Global Datastore** replicates a Valkey/Redis OSS cluster to other regions (one writable primary region, read-only secondaries, promotable for DR).

**Data tiering** node types (r6gd family) keep hot data in memory and cold data on local SSD for large, mostly-cold datasets at lower cost.

### 1.9 Session storage

Stateless app servers are the foundation of Auto Scaling (Chapter 04): any instance can serve any request, and instances can be terminated safely. That means sessions can't live in instance memory.

| Option | Notes |
|---|---|
| Sticky sessions on the ALB (Chapter 03) | Quick fix; sessions lost when the instance dies; uneven load |
| **ElastiCache (Valkey/Redis OSS)** | Sub-millisecond, TTL per session, HA with replicas. Most common answer |
| DynamoDB with TTL | Fully serverless, durable; slightly slower |
| Signed cookies / JWTs | No server state at all; size limits and revocation are harder |

Store `session:<id>` as a hash with a sliding TTL (`EXPIRE` on every request). Use replicas and Multi-AZ so a node failure doesn't log everyone out.

### 1.10 Eviction and memory management

When memory is full, the engine must decide what to throw away. Valkey/Redis OSS use the `maxmemory-policy` parameter:

| Policy | Evicts | Use |
|---|---|---|
| `volatile-lru` (ElastiCache default) | Least recently used keys **that have a TTL** | Mix of cache data (with TTL) and data you must keep (no TTL) |
| `allkeys-lru` | Least recently used of **all** keys | Pure cache |
| `volatile-lfu` / `allkeys-lfu` | Least frequently used | Skewed popularity (a few very hot keys) |
| `volatile-ttl` | Keys closest to expiry | Short-lived data |
| `volatile-random` / `allkeys-random` | Random | Uniform access |
| `noeviction` | Nothing; writes fail with an error when full | Data must never be silently lost (queues, locks) |

Watch the **`Evictions`** metric. Evictions on a cache that should hold the whole working set means it is too small. With `volatile-lru`, keys **without TTL** are never evicted, so a cache full of TTL-less keys starts rejecting writes.

**Reserved memory:** ElastiCache reserves a share of node memory (the `reserved-memory-percent` parameter, 25% by default in current families) for snapshots, replication buffers and failover. Don't size as if 100% of the node's RAM holds data.

Memcached uses LRU eviction per slab class.

### 1.11 Sizing a cache

1. **Working set:** how much data is accessed repeatedly? (Example: 2 million products × 3 KB serialized = ~6 GB.)
2. **Overhead:** add per-key overhead and fragmentation, commonly 20-30%. (~7.5 GB.)
3. **Reserved memory:** divide by 0.75 for the default 25% reservation. (~10 GB.)
4. **Growth:** add headroom for 6-12 months. (~13 GB.)
5. **Throughput:** check CPU (`EngineCPUUtilization`) and network limits; small burstable nodes (`t4g`) have low baseline network bandwidth.
6. **Pick:** a node type that fits (for example `cache.r7g.large`, about 13 GiB; check current specs), or shards if one node isn't enough, plus at least one replica in another AZ for production.

Key metrics:

| Metric | Watch for |
|---|---|
| `CacheHitRate` / `CacheHits` / `CacheMisses` | Low hit rate: wrong TTL, wrong data cached |
| `Evictions` | Cache too small |
| `EngineCPUUtilization` | Single-thread saturation; consider sharding |
| `DatabaseMemoryUsagePercentage` | Approaching full |
| `CurrConnections` / `NewConnections` | Connection leaks, missing pooling |
| `ReplicationLag` | Replica falling behind |

### 1.12 Security

- Place the cache in **private subnets**; security group allows port 6379 (Valkey/Redis OSS) or 11211 (Memcached) **only from the app's security group**.
- **Encryption in transit** (`--transit-encryption-enabled`) for TLS, and **at rest** (`--at-rest-encryption-enabled`, optionally with a CMK).
- **Authentication:** AUTH token (password), or **RBAC** with user groups, or **IAM authentication** for Valkey/Redis OSS 7 and later.
- In-transit and at-rest encryption are chosen at creation for node-based clusters (in-transit can be enabled later on newer versions; check current).

---

## 2. Real-world scenario

### "Shelfwise" and the product page under load

Shelfwise is an online bookshop: 1.2 million titles, an Aurora MySQL cluster (`db.r6g.xlarge` writer + 2 replicas), 20 EC2 app servers behind an ALB.

**The problem:**

- Each product page runs 9 queries (title, author, reviews summary, price, stock, recommendations). Median page time 420 ms.
- During a celebrity book launch, one title received 40% of all traffic. Reader instances hit 95% CPU; page time rose to 3 seconds.
- Users were logged out at random: sessions lived in app-server memory and Auto Scaling terminated instances overnight.
- The team proposed two more Aurora replicas at a significant monthly cost.

**The solution:**

| Problem | Fix |
|---|---|
| 9 queries per product page | Cache-aside: whole product page model as one Valkey hash `product:<isbn>`, TTL 10 min ± 60 s jitter |
| Price and stock must be fresh | Not cached in the page model; separate `stock:<isbn>` keys with 15 s TTL, deleted on update (write path: update DB, then `DEL`) |
| Celebrity-book hot key | Read from replicas, plus a 2-second in-process cache on each app server for the top 100 keys |
| Stampede on expiry | `SET lock:<isbn> NX EX 5` single-flight; other requests serve the previous copy |
| Random logouts | Sessions in Valkey hashes `session:<id>` with a 30-minute sliding TTL; ALB stickiness removed |
| HA | Node-based Valkey, cluster mode disabled, `cache.r7g.large`, 1 primary + 2 replicas across 3 AZs, Multi-AZ automatic failover, TLS + RBAC |

**Sizing:** 300,000 titles in the active working set × 4 KB ≈ 1.2 GB, plus 50,000 concurrent sessions × 2 KB ≈ 100 MB. With overhead and reserved memory, a node of about 13 GiB leaves ample headroom.

**Outcome:** hit ratio settled at 94%. Median page time dropped to 38 ms. Aurora reader CPU fell from 70% to 15%, so the team removed one replica instead of adding two. The Valkey cluster costs less than one Aurora replica. A test failover caused 11 seconds of elevated latency and no errors (the client library retried).

**Lesson:** cache what is read often and changes slowly, keep fresh-critical fields out of long-TTL keys, and plan for expiry storms and hot keys from day one.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

### 3.1 Discover engines, versions and parameter families

```bash
aws elasticache describe-cache-engine-versions --engine valkey \
  --query "CacheEngineVersions[].{Version:EngineVersion,Family:CacheParameterGroupFamily}" \
  --output table
```

- `--engine`: `valkey`, `redis` or `memcached`.
- `Family` is what a custom parameter group needs.

### 3.2 Subnet group and security group

```bash
aws elasticache create-cache-subnet-group \
  --cache-subnet-group-name lab08-subnets \
  --cache-subnet-group-description "Lab 08 cache subnets" \
  --subnet-ids subnet-aaa subnet-bbb
```

- `--subnet-ids`: private subnets in at least two AZs (for Multi-AZ).

```bash
aws ec2 authorize-security-group-ingress --group-id $CACHE_SG \
  --protocol tcp --port 6379 --source-group $APP_SG
```

- Only the app tier's security group may reach port 6379.

### 3.3 Custom parameter group (eviction policy)

```bash
FAMILY=$(aws elasticache describe-cache-engine-versions --engine valkey \
  --query "CacheEngineVersions[-1].CacheParameterGroupFamily" --output text)

aws elasticache create-cache-parameter-group \
  --cache-parameter-group-name lab08-valkey \
  --cache-parameter-group-family $FAMILY \
  --description "Pure cache: allkeys-lru"

aws elasticache modify-cache-parameter-group \
  --cache-parameter-group-name lab08-valkey \
  --parameter-name-values ParameterName=maxmemory-policy,ParameterValue=allkeys-lru
```

- `CacheEngineVersions[-1]`: the last (usually newest) version listed. Confirm in the table from 3.1.
- `--parameter-name-values`: one or more `ParameterName=...,ParameterValue=...` pairs.

### 3.4 Node-based replication group (Valkey, cluster mode disabled)

```bash
aws elasticache create-replication-group \
  --replication-group-id lab08-cache \
  --replication-group-description "Lab 08 Valkey with one replica" \
  --engine valkey \
  --cache-node-type cache.t4g.micro \
  --num-cache-clusters 2 \
  --automatic-failover-enabled \
  --multi-az-enabled \
  --cache-subnet-group-name lab08-subnets \
  --security-group-ids $CACHE_SG \
  --cache-parameter-group-name lab08-valkey \
  --transit-encryption-enabled \
  --at-rest-encryption-enabled \
  --snapshot-retention-limit 1 \
  --tags Key=Project,Value=lab08
```

| Flag | Meaning |
|---|---|
| `--engine valkey` | Engine; omitting `--engine-version` picks the default |
| `--cache-node-type cache.t4g.micro` | Small burstable node, fine for labs |
| `--num-cache-clusters 2` | Cluster mode disabled: 1 primary + 1 replica (nodes) |
| `--automatic-failover-enabled` | Promote a replica if the primary fails (needs at least 1 replica) |
| `--multi-az-enabled` | Place replicas in other AZs and fail over across AZs |
| `--transit-encryption-enabled` | TLS required for clients |
| `--at-rest-encryption-enabled` | Encrypt disk and snapshots |
| `--snapshot-retention-limit 1` | Keep 1 day of automatic backups (0 disables) |

For cluster mode enabled you would use `--num-node-groups 3 --replicas-per-node-group 1` and a parameter group with cluster mode on (`--cluster-mode enabled` on newer CLI versions).

```bash
aws elasticache wait replication-group-available --replication-group-id lab08-cache
```

### 3.5 Find endpoints and roles

```bash
aws elasticache describe-replication-groups --replication-group-id lab08-cache \
  --query "ReplicationGroups[0].NodeGroups[0].{Primary:PrimaryEndpoint.Address,Reader:ReaderEndpoint.Address,Members:NodeGroupMembers[].[CacheClusterId,CurrentRole,PreferredAvailabilityZone]}"
```

Example output:

```json
{
  "Primary": "master.lab08-cache.abc123.use1.cache.amazonaws.com",
  "Reader": "replica.lab08-cache.abc123.use1.cache.amazonaws.com",
  "Members": [["lab08-cache-001","primary","us-east-1a"],["lab08-cache-002","replica","us-east-1b"]]
}
```

### 3.6 Test failover

```bash
aws elasticache test-failover --replication-group-id lab08-cache --node-group-id 0001
```

- `--node-group-id`: the shard. With cluster mode disabled there is one, `0001`.
- Watch events:

```bash
aws elasticache describe-events --source-type replication-group \
  --source-identifier lab08-cache --duration 60 \
  --query "Events[].[Date,Message]" --output text
```

### 3.7 Snapshots

```bash
aws elasticache create-snapshot --replication-group-id lab08-cache \
  --snapshot-name lab08-manual-1
aws elasticache describe-snapshots --snapshot-name lab08-manual-1 \
  --query "Snapshots[0].SnapshotStatus"
```

### 3.8 Serverless cache and Memcached (reference)

```bash
aws elasticache create-serverless-cache \
  --serverless-cache-name app-cache \
  --engine valkey \
  --subnet-ids subnet-aaa subnet-bbb \
  --security-group-ids $CACHE_SG \
  --cache-usage-limits 'DataStorage={Maximum=10,Unit=GB},ECPUPerSecond={Maximum=5000}'
```

- `--cache-usage-limits`: upper bounds that cap cost; the cache scales within them.

```bash
aws elasticache create-cache-cluster \
  --cache-cluster-id app-memcached \
  --engine memcached \
  --cache-node-type cache.t4g.micro \
  --num-cache-nodes 2 \
  --az-mode cross-az \
  --cache-subnet-group-name lab08-subnets \
  --security-group-ids $CACHE_SG
```

- `--num-cache-nodes 2`: two independent nodes; the client shards keys across them.
- `--az-mode cross-az`: spread nodes over AZs (no replication, just less blast radius).

### 3.9 Client commands (valkey-cli / redis-cli)

From an instance in the VPC (TLS required in this lab):

```bash
redis6-cli -h $PRIMARY --tls -p 6379 PING
```

| Command | Purpose |
|---|---|
| `SET product:42 '{"title":"..."}' EX 300` | Store with a 300-second TTL |
| `GET product:42` | Read |
| `TTL product:42` | Seconds left before expiry |
| `DEL product:42` | Invalidate |
| `SET lock:product:42 1 NX EX 5` | Single-flight lock (only if absent) |
| `HSET session:abc user 42 cart 3` / `EXPIRE session:abc 1800` | Session hash with sliding TTL |
| `INCR rate:user42:202612101400` | Rate limiter counter |
| `ZADD board 900 ada` / `ZREVRANGE board 0 9 WITHSCORES` | Leaderboard |
| `INFO stats` | `keyspace_hits`, `keyspace_misses`, `evicted_keys` |
| `INFO replication` | Role and connected replicas |
| `CONFIG GET maxmemory-policy` | Usually blocked on ElastiCache; check the parameter group instead |

Never run `KEYS *` on a production cache: it blocks the engine while it walks every key. Use `SCAN`.

### 3.10 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws elasticache describe-cache-engine-versions` | Engines, versions, parameter families |
| `aws elasticache create-cache-subnet-group` | Subnets the cache may use |
| `aws elasticache create-cache-parameter-group` / `modify-cache-parameter-group` | Custom settings (eviction policy) |
| `aws elasticache create-replication-group` | Valkey/Redis OSS with replicas, Multi-AZ, encryption |
| `aws elasticache describe-replication-groups` | Endpoints and node roles |
| `aws elasticache test-failover` | Force a primary failover |
| `aws elasticache describe-events` | Failover and maintenance events |
| `aws elasticache create-snapshot` | Manual backup |
| `aws elasticache create-serverless-cache` | ElastiCache Serverless |
| `aws elasticache create-cache-cluster --engine memcached` | Memcached cluster |
| `aws elasticache delete-replication-group` / `delete-serverless-cache` / `delete-cache-cluster` | Delete caches |

---

## 4. Hands-on lab

**Goal:** a TLS-encrypted Valkey replication group across two AZs, reached from an EC2 instance through Session Manager; practise cache-aside commands, TTLs, a single-flight lock, then force a failover and watch the endpoint move.

**Cost:** two `cache.t4g.micro` nodes and one `t3.micro` instance cost a small amount per hour (ElastiCache Free Tier eligibility depends on your account's Free Tier terms; check current). Finish within 2 hours and run the cleanup.

1. Network and security groups in the default VPC:

   ```bash
   export AWS_REGION=us-east-1
   VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query "Vpcs[0].VpcId" --output text)
   APP_SG=$(aws ec2 create-security-group --group-name lab08-app --description "Lab 08 app" \
     --vpc-id $VPC_ID --query GroupId --output text)
   CACHE_SG=$(aws ec2 create-security-group --group-name lab08-cache --description "Valkey from app only" \
     --vpc-id $VPC_ID --query GroupId --output text)
   aws ec2 authorize-security-group-ingress --group-id $CACHE_SG --protocol tcp --port 6379 --source-group $APP_SG
   SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
     --query "Subnets[?AvailabilityZone=='us-east-1a' || AvailabilityZone=='us-east-1b'].SubnetId" --output text)
   aws elasticache create-cache-subnet-group --cache-subnet-group-name lab08-subnets \
     --cache-subnet-group-description "Lab 08" --subnet-ids $SUBNETS
   ```

   (Default subnets are public; in a real design the cache sits in private subnets, Chapter 01. The security group still blocks everything but the app.)

2. Create the parameter group (section 3.3) and the replication group (section 3.4). It takes 10-15 minutes.
3. While it builds, create an instance profile for Session Manager and launch an instance exactly as in Foundation Chapter 13 lab steps 2-3, replacing `lab13` with `lab08` and using `--security-group-ids $APP_SG`.
4. Get the primary and reader endpoints (section 3.5) and save `PRIMARY`.
5. Connect: `aws ssm start-session --target $INSTANCE_ID`. On the instance:

   ```bash
   sudo dnf install -y redis6
   PRIMARY=<primary endpoint>
   redis6-cli -h $PRIMARY -p 6379 --tls PING
   ```

   Expect `PONG`. If your client build reports that `--tls` is unknown, install a client built with TLS support (for example the `valkey` package if your distribution offers it).

6. Simulate cache-aside by hand:

   ```bash
   redis6-cli -h $PRIMARY --tls GET product:42            # (nil) = miss
   # "query the database", then populate with a TTL:
   redis6-cli -h $PRIMARY --tls SET product:42 '{"title":"Dune","price":9.99}' EX 60
   redis6-cli -h $PRIMARY --tls GET product:42            # hit
   redis6-cli -h $PRIMARY --tls TTL product:42            # seconds remaining
   ```

7. Single-flight lock: run `SET lock:product:42 1 NX EX 10` twice in a row. The first returns `OK`, the second `(nil)`: only one worker would reload the data.
8. Sessions: `HSET session:abc user 42 cart 3`, `EXPIRE session:abc 1800`, `HGETALL session:abc`.
9. Read from the reader endpoint: `redis6-cli -h <reader endpoint> --tls GET product:42`. Then try `SET` against the reader: it fails with `READONLY`.
10. Check stats: `redis6-cli -h $PRIMARY --tls INFO stats | grep -E 'keyspace_(hits|misses)|evicted'`.
11. From your laptop, run section 3.6 `test-failover`. On the instance, every few seconds run `getent hosts $PRIMARY` and `redis6-cli -h $PRIMARY --tls INFO replication | head -3`. Record how long until the endpoint resolves to the other node and `role:master` returns. Note whether `product:42` survived (it should, if it had replicated before the failover).

## 5. Cleanup

Node-based ElastiCache bills per node-hour until deleted.

```bash
# Cache (no final snapshot), then wait
aws elasticache delete-replication-group --replication-group-id lab08-cache \
  --no-retain-primary-cluster
aws elasticache wait replication-group-deleted --replication-group-id lab08-cache

# Manual snapshot (automatic backups go with the group; manual ones don't)
aws elasticache delete-snapshot --snapshot-name lab08-manual-1

# Parameter group and subnet group (only after the cache is gone)
aws elasticache delete-cache-parameter-group --cache-parameter-group-name lab08-valkey
aws elasticache delete-cache-subnet-group --cache-subnet-group-name lab08-subnets

# EC2 instance
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID

# Security groups (cache SG references app SG, delete it first)
aws ec2 delete-security-group --group-id $CACHE_SG
aws ec2 delete-security-group --group-id $APP_SG

# IAM role and instance profile
aws iam remove-role-from-instance-profile --instance-profile-name lab08-ssm-profile --role-name lab08-ssm-role
aws iam delete-instance-profile --instance-profile-name lab08-ssm-profile
aws iam detach-role-policy --role-name lab08-ssm-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name lab08-ssm-role
rm -f ec2-trust.json
```

If you created the serverless cache or Memcached cluster from section 3.8, delete them with `aws elasticache delete-serverless-cache --serverless-cache-name app-cache` and `aws elasticache delete-cache-cluster --cache-cluster-id app-memcached`. Verify: `aws elasticache describe-replication-groups --query "ReplicationGroups[].ReplicationGroupId"` returns an empty list.

## 6. Common mistakes

- **Caching without TTLs.** Memory fills, data goes stale forever, and with `volatile-lru` nothing can be evicted.
- **Updating the cache instead of deleting it on writes,** causing races where an older value overwrites a newer one.
- **Deleting the cache key before writing the database.** A concurrent reader repopulates the old value.
- **No plan for stampedes.** One popular key expiring takes the database down.
- **Choosing Memcached and then needing HA or persistence.** Memcached has no replication.
- **Single-node Valkey/Redis OSS in production.** A node failure loses the whole cache and every session.
- **Caching IP addresses of nodes.** Failover moves the endpoint DNS; clients must reconnect by name.
- **Running `KEYS *` or storing huge values,** blocking the engine for every client.
- **Treating a cache as the source of truth** for data you can't rebuild.
- **Opening port 6379 to `0.0.0.0/0`.** Reference the app security group only.

## 7. Review questions

1. What is the difference between cache-aside and write-through? Which one tolerates a cache outage better?
2. Why should an application delete the cache key after updating the database rather than updating the cached value?
3. *Scenario:* An application needs a cache with automatic failover across AZs, backups, and sorted sets for a leaderboard. Which engine and options do you choose?
4. *Scenario:* An e-commerce site behind an ALB loses user sessions whenever Auto Scaling terminates instances. What is the most scalable fix?
5. *Scenario:* A cache shows many `Evictions` and the hit rate has dropped from 92% to 60% after a catalog expansion. What do you check and change?
6. *Scenario:* Every hour on the hour, database CPU spikes to 100% for a minute. All cached keys were loaded at startup with a 3600-second TTL. Explain and fix.
7. When would you pick cluster mode enabled over cluster mode disabled?
8. Which `maxmemory-policy` fits a cache that also holds a few keys that must never be evicted?

<details>
<summary>Answers</summary>

1. Cache-aside loads data into the cache on a read miss; write-through writes to the cache whenever the database is written. Cache-aside tolerates a cache outage better: the app reads from the database directly. Most systems combine both with TTLs.
2. Deleting is safe under concurrency: the next reader reloads the current value. Updating the cache from two concurrent writers can leave the older value in the cache if their cache writes arrive out of order.
3. ElastiCache for Valkey (or Redis OSS) with a replica in another AZ, automatic failover and Multi-AZ enabled, and snapshot retention for backups. Sorted sets provide the leaderboard.
4. Store sessions in ElastiCache (Valkey/Redis OSS) with a TTL, making the app servers stateless (DynamoDB with TTL is also valid). Sticky sessions don't survive instance termination.
5. The working set no longer fits in memory. Check `Evictions`, memory usage and TTLs; scale up to a larger node type or add shards (cluster mode enabled), and make sure low-value data has shorter TTLs.
6. A cache stampede from synchronized expiry: every key expires at the same moment and all misses hit the database. Add TTL jitter, single-flight locking or background early refresh.
7. When the data set or the write throughput exceeds what one primary node can handle; sharding spreads memory and writes across shards.
8. `volatile-lru` (or `volatile-lfu`): give cache keys a TTL and keep the must-keep keys without TTL so they are never evicted. Monitor memory so writes don't fail when only TTL-less keys remain.

</details>

## Key takeaways

- Cache data that is read often and changes slowly; measure the hit ratio, don't guess.
- Cache-aside plus write-through plus TTL (with jitter) is the default strategy.
- Invalidate by deleting keys after database writes; plan for stampedes and hot keys.
- Valkey/Redis OSS for HA, persistence and rich data types; Memcached only for a simple, disposable cache.
- Replicas and Multi-AZ give failover via a DNS move; cluster mode scales memory and writes.
- Externalize sessions to a cache so app servers stay stateless and Auto Scaling stays safe.

**Previous:** [Chapter 07 · DynamoDB](07-dynamodb.md) · **Next:** [Chapter 09 · S3 Advanced: Versioning, Lifecycle, Replication](09-s3-advanced.md)
