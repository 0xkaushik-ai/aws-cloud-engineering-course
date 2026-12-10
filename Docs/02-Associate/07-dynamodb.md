# Chapter 07 · DynamoDB

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Foundation Chapter 13 · Databases with RDS](../01-Foundation/13-databases-with-rds.md), [Foundation Chapter 05 · IAM Fundamentals](../01-Foundation/05-iam-fundamentals.md), [Chapter 06 · RDS in Depth and Aurora](06-rds-in-depth-and-aurora.md)
> **Exam relevance:** SAA-C03 Domain 3 (High-Performing Architectures) and Domain 4 (Cost-Optimized Architectures); DVA-C02 Domain 1 (Development with AWS Services), heavily; SOA-C02 Domain 2 (Reliability) and Domain 6 (Cost and Performance)

## Learning objectives

By the end of this chapter you can:

- Explain DynamoDB's data model: tables, items, attributes, partition keys and sort keys.
- Design a primary key that spreads load and answers your access patterns.
- Choose between on-demand and provisioned capacity, and calculate RCUs and WCUs.
- Use Global and Local Secondary Indexes, and know when each is possible.
- Explain why `Query` is cheap and `Scan` is expensive, and write both.
- Use conditional writes, optimistic locking and transactions to keep data correct.
- Turn on TTL, Streams, point-in-time recovery and global tables.
- Explain what DAX is for and when single-table design makes sense.

---

## 1. Theory

### 1.1 What DynamoDB is

DynamoDB is a fully managed, serverless **key-value and document database**. There are no servers, no instance classes, no patching and no connection limits: you call an HTTPS API.

| | RDS / Aurora | DynamoDB |
|---|---|---|
| Interface | SQL over a persistent TCP connection | HTTPS API calls (`GetItem`, `Query`, `PutItem`); PartiQL optional |
| Scaling | Vertical plus read replicas | Horizontal, automatic partitioning |
| Performance | Depends on query and indexes | Single-digit millisecond at any scale, **if** the key design is right |
| Schema | Fixed tables and columns | Only the key is fixed; every item can have different attributes |
| Joins | Yes | No. Model data the way you read it |
| Connections | Limited; pooling needed | No connections to manage (good fit for Lambda) |
| HA | Multi-AZ option | Always replicated across 3 AZs in the region |

**Analogy:** RDS is a library with a catalog where you can ask any question ("all books by authors born in 1950"). DynamoDB is a giant wall of numbered lockers. If you know the locker number, you get the contents instantly, at any scale. If you don't, you have to open every locker.

The core skill is therefore **access-pattern-first design**: list every question the app asks, then design keys and indexes to answer each one with a key lookup.

### 1.2 Tables, items, attributes

- A **table** holds **items** (rows). An item is a set of **attributes** (name, type, value).
- **Maximum item size: 400 KB**, including attribute names. Store large blobs in S3 and keep the S3 key in the item.
- Data types: scalar (`S` string, `N` number, `B` binary, `BOOL`, `NULL`), document (`M` map, `L` list) and sets (`SS`, `NS`, `BS`).
- In the low-level API (and the CLI) every value is typed: `{"name": {"S": "Ada"}, "age": {"N": "36"}}`. Numbers are sent as strings.

### 1.3 Primary keys: partition key and sort key

Every table has a primary key, chosen at creation and never changeable.

| Type | Made of | Uniqueness | Example |
|---|---|---|---|
| **Simple** | Partition key only | Partition key unique | `userId` |
| **Composite** | Partition key + sort key | The pair is unique | `customerId` + `orderDate#orderId` |

**How partitioning works:**

```
         PutItem(pk="CUST#42", sk="ORDER#2026-12-10#981")
                       |
               hash("CUST#42")  --> partition 3
                       |
   +-------------+ +-------------+ +-------------------------------+
   | Partition 1 | | Partition 2 | | Partition 3                   |
   |             | |             | |  CUST#42  ORDER#2026-11-02... |
   |             | |             | |  CUST#42  ORDER#2026-12-10... |  <- sorted by sk
   +-------------+ +-------------+ +-------------------------------+
     each partition replicated in 3 AZs
```

- DynamoDB **hashes the partition key** to choose a physical partition. Items with the same partition key are stored together, **sorted by the sort key**. That group is an **item collection**.
- Each partition supports up to about **3,000 read units and 1,000 write units per second** and holds about 10 GB. DynamoDB splits partitions automatically as data and traffic grow.
- **Hot partitions** happen when a few partition key values get most of the traffic (all writes to `status=ACTIVE`, or `date=today`). **Adaptive capacity** shifts throughput to hot partitions and isolates very hot items, but it cannot make a single key exceed the per-partition limit.

**Good partition keys** have many distinct values that are accessed fairly evenly: `userId`, `deviceId`, `orderId`. **Bad partition keys:** `status`, `country`, `date`, a boolean.

**Write sharding:** if one logical key is very hot (a viral post's like counter), append a random suffix (`POST#123#7`, 0-9) to spread writes over 10 partitions, then sum on read.

### 1.4 Item design and sort key patterns

The sort key lets one `Query` fetch a range of related items in order. Composite sort keys encode hierarchy:

| Partition key | Sort key | Meaning |
|---|---|---|
| `CUST#42` | `PROFILE` | Customer profile |
| `CUST#42` | `ORDER#2026-11-02#871` | An order |
| `CUST#42` | `ORDER#2026-12-10#981` | Another order |
| `CUST#42` | `ADDR#home` | An address |

Now:

- "Get the profile" → `GetItem(pk=CUST#42, sk=PROFILE)`.
- "Orders in December" → `Query(pk=CUST#42, sk BETWEEN "ORDER#2026-12-01" AND "ORDER#2026-12-31~")`.
- "Everything about customer 42" → `Query(pk=CUST#42)`.

Sort key conditions available in `Query`: `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `begins_with`. ISO 8601 dates sort correctly as strings, which is why they're popular in sort keys.

### 1.5 Read consistency

| Read type | Behavior | Cost |
|---|---|---|
| **Eventually consistent** (default) | May not reflect a write from the last moment (usually consistent within a second) | 0.5 RCU per 4 KB |
| **Strongly consistent** (`ConsistentRead=true`) | Reflects all successful writes before the read | 1 RCU per 4 KB |
| **Transactional** (`TransactGetItems`) | Serializable with transactions | 2 RCU per 4 KB |

Global Secondary Indexes support **only eventually consistent** reads.

### 1.6 Capacity modes and RCU/WCU math

**Units:**

- **1 RCU** = one strongly consistent read per second of an item up to **4 KB** (or two eventually consistent reads).
- **1 WCU** = one write per second of an item up to **1 KB**.
- Sizes **round up**: a 5 KB item costs 2 RCU (strong) to read and 5 WCU to write.
- Transactional writes cost **2 WCU per KB**.

**Worked examples (common exam style):**

| Workload | Calculation | Result |
|---|---|---|
| 100 strongly consistent reads/s of 6 KB items | 6 KB → 2 units each × 100 | **200 RCU** |
| 100 eventually consistent reads/s of 6 KB | 200 / 2 | **100 RCU** |
| 50 writes/s of 2.5 KB items | 2.5 KB → 3 units × 50 | **150 WCU** |
| 10 transactional writes/s of 500 bytes | 1 unit × 2 × 10 | **20 WCU** |

**The two capacity modes:**

| | On-demand | Provisioned |
|---|---|---|
| You set | Nothing (optionally a max throughput) | RCU and WCU per table and per GSI |
| Billing | Per read/write request unit | Per provisioned unit-hour, used or not |
| Scaling | Instant, handles spikes (very sudden jumps beyond double the previous peak may throttle briefly) | Auto scaling with target tracking (reacts in minutes) |
| Best for | New, unpredictable, spiky, or low-traffic tables | Steady, predictable traffic; can buy reserved capacity |
| Free Tier | Check current Free Tier terms | Historically 25 RCU + 25 WCU + 25 GB always free (check current) |

Switching modes is allowed a limited number of times per day (check current rule). Many teams start on-demand, measure, then move steady tables to provisioned with auto scaling.

**Throttling:** when you exceed capacity, requests fail with `ProvisionedThroughputExceededException` (or `ThrottlingException`). The AWS SDKs retry with exponential backoff automatically. Persistent throttling means a hot key or too little capacity.

**Table classes:** *Standard* and *Standard-Infrequent Access* (cheaper storage, more expensive requests) for tables where storage dominates cost.

### 1.7 Secondary indexes

Without an index, you can only query by the table's primary key. Indexes give you other ways in.

| | Global Secondary Index (GSI) | Local Secondary Index (LSI) |
|---|---|---|
| Key | **Any** partition key + optional sort key | **Same** partition key, different sort key |
| When created | Any time | **Only at table creation** |
| Consistency | Eventually consistent only | Eventually or strongly consistent |
| Capacity | Its own (provisioned mode) | Shares the table's |
| Size limit | None | Item collection (all items with one pk, table + LSIs) max **10 GB** |
| Max per table | 20 by default (check current quota) | 5 |
| Use | New access patterns, e.g. "orders by status" | Alternative sort orders within the same pk |

**Projections:** each index stores a copy of chosen attributes: `KEYS_ONLY`, `INCLUDE` (keys plus named attributes) or `ALL`. Smaller projections mean cheaper writes and storage; fetching non-projected attributes from a GSI is impossible (from an LSI it costs an extra read).

**Sparse indexes:** an item only appears in a GSI if it has the index key attributes. Give only "open" orders an `openSince` attribute, and a GSI on it contains only open orders. Cheap and fast "find all open X".

**GSI back-pressure:** if a provisioned GSI is under-provisioned, writes to the **base table** get throttled. Size GSIs at least as large as the writes they receive.

### 1.8 Query vs Scan

```
Query: go to one partition, read a contiguous range of sorted items
  [CUST#42 | ORDER#2026-12-01 ... ORDER#2026-12-31]   → reads only what matches the key

Scan: read EVERY item in the table, then (optionally) filter
  [p1 ....................][p2 ....................][p3 .....]  → pays for all of it
```

| | Query | Scan |
|---|---|---|
| Needs | Partition key value (and optional sort key condition) | Nothing |
| Reads | Only the matching item collection range | The entire table or index |
| Cost | Proportional to the result | Proportional to the table size |
| Use | Every normal access pattern | Exports, one-off admin jobs, tiny tables |

Things that trip people up:

- **`FilterExpression` is applied after the read.** You pay RCUs for everything read before filtering. A filter does not make a Scan cheap.
- **1 MB page limit:** each call returns at most 1 MB of data. If `LastEvaluatedKey` is present, call again with `ExclusiveStartKey` set to it. The CLI paginates automatically unless you use `--max-items`/`--no-paginate`.
- **`Limit`** limits items *evaluated*, not items returned after filtering.
- **Parallel scan** (`Segment`/`TotalSegments`) speeds up a full-table scan by running workers in parallel. It also burns capacity faster.
- **`ProjectionExpression`** reduces data returned over the network but **not** RCUs consumed.
- For analytics, use **export to S3** (needs PITR) and query with Athena instead of scanning (Senior [Chapter 07](../04-Senior/07-data-platforms.md)).

### 1.9 Writes: Put, Update, Delete and conditions

- `PutItem` replaces the whole item. `UpdateItem` changes specific attributes (and creates the item if absent). `DeleteItem` removes it.
- **Update expressions:** `SET a = :v`, `ADD counter :one` (atomic counter), `REMOVE attr`, `DELETE someSet :vals`.
- **Condition expressions** make a write succeed only if a condition holds, atomically. If not, you get `ConditionalCheckFailedException` (and still pay the write).

| Need | Condition |
|---|---|
| Create only if it doesn't exist (no overwrite) | `attribute_not_exists(pk)` |
| Only update if the item exists | `attribute_exists(pk)` |
| Don't sell more than in stock | `stock >= :qty` |
| **Optimistic locking** | `version = :expectedVersion`, and `SET version = version + :one` |

**Optimistic locking flow:**

```
Client A reads item (version 7)          Client B reads item (version 7)
Client A writes with "version = 7" → OK, version becomes 8
                                         Client B writes with "version = 7" → ConditionalCheckFailed
                                         Client B re-reads (version 8), retries
```

### 1.10 Transactions

`TransactWriteItems` and `TransactGetItems` give **ACID** across multiple items and tables in the same account and region.

- Up to **100 actions** per transaction and 4 MB total (check current limits).
- Actions: `Put`, `Update`, `Delete`, `ConditionCheck` (assert something about an item you don't change).
- All succeed or none do. A conflicting concurrent write causes `TransactionCanceledException` with reasons per item.
- Costs **twice** the capacity of non-transactional operations.
- `ClientRequestToken` makes a retried transaction idempotent for 10 minutes.

Example: transfer money from account A to B: `Update` A with condition `balance >= :amt`, `Update` B, `Put` a ledger entry. Don't use transactions for everything: they cost double and conflict under contention.

**Batch operations** (`BatchGetItem` up to 100 items, `BatchWriteItem` up to 25 puts/deletes) are **not** transactional: some items can succeed while others come back in `UnprocessedItems`, which you must retry.

### 1.11 TTL (Time to Live)

- Pick an attribute (say `expiresAt`) holding a **Unix epoch time in seconds** as type `N`.
- After that time, DynamoDB deletes the item in the background, **at no write cost**.
- Deletion is **not immediate**: it typically happens within a few days of expiry. Filter out expired items in queries (`expiresAt > :now`) if you must never see them.
- TTL deletions appear in Streams marked as service deletions (`userIdentity.principalId = dynamodb.amazonaws.com`), so you can archive expired items to S3 with a Lambda.
- Uses: sessions, temporary tokens, cached results, compliance-driven data expiry.

### 1.12 DynamoDB Streams

A **time-ordered log of item-level changes**, kept for **24 hours**.

| `StreamViewType` | Record contains |
|---|---|
| `KEYS_ONLY` | Just the key |
| `NEW_IMAGE` | Item after the change |
| `OLD_IMAGE` | Item before the change |
| `NEW_AND_OLD_IMAGES` | Both |

```
App --PutItem--> Table --stream--> Lambda (event source mapping) --> send email, update search index,
                                                                    aggregate counters, replicate
```

- Records for the same item appear **in order**, exactly once in the stream.
- Typical consumer: **Lambda** via an event source mapping (Chapter 11). Configure batch size, retries, bisect on error and a failure destination.
- Alternative: **Kinesis Data Streams for DynamoDB** for longer retention and more consumers.
- Streams power **global tables**.

### 1.13 Backups: on-demand and PITR

| | On-demand backup | Point-in-time recovery (PITR) |
|---|---|---|
| What | Full backup you trigger (or AWS Backup schedules) | Continuous backup |
| Retention | Until deleted | Configurable recovery period up to 35 days (check current options) |
| Restore granularity | The backup moment | Any second in the window |
| Performance impact | None | None |

Both **restore to a new table**. The restore copies data and indexes, but **not** auto scaling policies, IAM policies, CloudWatch alarms, tags, stream settings or TTL settings. Re-apply them. Turn PITR on for every production table: it's the cure for "someone ran a bad script".

### 1.14 Global tables

A global table is a set of **replica tables in multiple regions**, all writable (**multi-active**).

```
   us-east-1 table  <====== async replication (typically ~1 s) ======>  us-west-2 table
        ^  writes from US-East users                                      ^  writes from US-West users
```

- Writes in any region replicate to the others, typically within a second.
- **Conflict resolution: last writer wins**, based on timestamps. If two regions update the same item at once, one update is lost. Design so each item has a "home" region for writes, or make updates commutative.
- Strongly consistent reads apply only within a region by default. AWS has added a **multi-region strong consistency** mode for global tables with specific region and feature constraints; check current documentation before relying on it.
- Add a replica with `update-table --replica-updates`. You pay for replicated write units in each region plus cross-region transfer.
- Use for: multi-region active-active apps, low-latency global reads/writes, regional DR with near-zero RTO.

### 1.15 DAX (DynamoDB Accelerator), an introduction

DAX is an **in-memory, write-through cache in front of DynamoDB**, API-compatible with DynamoDB.

```
App (DAX client) --> DAX cluster (in your VPC, multi-AZ nodes) --> DynamoDB
   GetItem hit: microseconds          miss: reads DynamoDB, caches, returns
```

- Reduces read latency from milliseconds to **microseconds** and offloads read-heavy, repeated access (product catalog, leaderboard reads).
- **Item cache** (GetItem/BatchGetItem) and **query cache** (Query/Scan results).
- Only for **eventually consistent** reads; strongly consistent reads pass through to DynamoDB.
- Runs as a cluster of nodes you pay for by the hour, inside your VPC; needs the DAX client SDK.
- **When NOT to use DAX:** write-heavy workloads, apps needing strongly consistent reads, or when you also need caching for non-DynamoDB data (use ElastiCache, Chapter 08).

### 1.16 Single-table design, an introduction

In relational design you create one table per entity. In DynamoDB, **related entities that are read together are often stored in one table**, using generic key names (`pk`, `sk`) and prefixed values.

| pk | sk | type | other attributes |
|---|---|---|---|
| `CUST#42` | `PROFILE` | customer | name, email |
| `CUST#42` | `ORDER#2026-12-10#981` | order | total, status |
| `ORDER#981` | `ITEM#1` | orderItem | sku, qty |
| `ORDER#981` | `ITEM#2` | orderItem | sku, qty |

With a GSI where `GSI1PK = status` and `GSI1SK = orderDate`, you can also ask "all SHIPPED orders this week".

**Why:** one `Query` returns the customer and their orders ("pre-joined"), fewer round trips, one set of capacity to manage.

**Costs:** harder to understand and evolve, analytics needs exports, and the design depends on knowing access patterns up front. Many teams use a few well-designed tables instead of one. Professional [Chapter 08](../03-Professional/08-serverless-and-step-functions.md) returns to serverless data design.

### 1.17 Security and access control

- IAM controls every API call. Fine-grained access with condition keys like `dynamodb:LeadingKeys` limits a user to items whose partition key equals their identity (classic with Cognito).
- Encryption at rest is always on (AWS owned key by default, or AWS managed / customer managed KMS key).
- Use a **gateway VPC endpoint** for DynamoDB (Chapter 02) so traffic from private subnets doesn't need a NAT gateway.
- Resource-based policies on tables support cross-account access.

---

## 2. Real-world scenario

### "Parcelpoint" and the tracking-page meltdown

Parcelpoint is a delivery startup. Customers check parcel status on a tracking page. The backend stores tracking events in a PostgreSQL table `events(parcel_id, ts, status, location)` on RDS `db.m6g.large`.

**The problem:**

- Black Friday: 9 million tracking page views in a day, 2,400 reads/s at peak, plus 600 scanner events/s from depots.
- RDS CPU hit 100%; connection count maxed out from the Lambda-based API; the tracking page timed out for 3 hours.
- An index on `(parcel_id, ts)` existed. The bottleneck was connections and CPU from sheer volume, not missing indexes.
- Events older than 90 days are legally not needed but were never deleted (1.8 TB).

**Access patterns:**

1. Get all events for a parcel, newest first (99% of reads).
2. Get all parcels currently "out for delivery" for a depot (driver app).
3. Record a scanner event (writes).
4. Notify the customer when status changes.

**The design:**

| Pattern | Design |
|---|---|
| 1. Events by parcel | Table `tracking`: pk `PARCEL#<id>`, sk `EVT#<iso-timestamp>`; `Query` with `ScanIndexForward=false` |
| 2. Out-for-delivery by depot | Sparse GSI: `depotOfd = DEPOT#<id>` only set on the current "out for delivery" item, removed on delivery |
| 3. Scanner writes | `PutItem` with `attribute_not_exists(sk)` so duplicate scanner retries don't create duplicate events |
| 4. Notifications | DynamoDB Streams (`NEW_IMAGE`) → Lambda → SNS (Chapter 13) |
| 90-day retention | TTL on `expiresAt` = event time + 90 days |
| Recovery | PITR enabled |

**Capacity:** on-demand mode. Items average 0.6 KB. Peak reads: 2,400/s × 0.5 RRU (eventually consistent, under 4 KB) = 1,200 RRU/s; peak writes 600 WRU/s plus GSI writes for status changes.

**Outcome:** next peak season, p99 latency stayed at 9 ms, no throttling, no connection errors. Storage dropped from 1.8 TB to 140 GB because TTL removes old events for free. The DynamoDB bill was lower than the RDS instance plus its replica.

**Lesson:** DynamoDB shines when you know the access patterns and they are key lookups at large scale. Parcelpoint kept PostgreSQL for billing and reporting, where joins and ad-hoc SQL matter.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

### 3.1 Create a table

```bash
aws dynamodb create-table \
  --table-name lab07-orders \
  --attribute-definitions \
      AttributeName=pk,AttributeType=S \
      AttributeName=sk,AttributeType=S \
  --key-schema \
      AttributeName=pk,KeyType=HASH \
      AttributeName=sk,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --tags Key=Project,Value=lab07
```

| Flag | Meaning |
|---|---|
| `--attribute-definitions` | Types of **key attributes only** (table and index keys). Don't list other attributes |
| `--key-schema` | `HASH` = partition key, `RANGE` = sort key |
| `--billing-mode PAY_PER_REQUEST` | On-demand. Use `PROVISIONED` with `--provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5` for provisioned |

To add an LSI it must be in this command (`--local-secondary-indexes`). Wait for it:

```bash
aws dynamodb wait table-exists --table-name lab07-orders
```

### 3.2 Write items

```bash
aws dynamodb put-item --table-name lab07-orders \
  --item '{"pk":{"S":"CUST#42"},"sk":{"S":"PROFILE"},"name":{"S":"Ada"},"email":{"S":"ada@example.com"}}'

aws dynamodb put-item --table-name lab07-orders \
  --item '{"pk":{"S":"CUST#42"},"sk":{"S":"ORDER#2026-12-10#981"},"total":{"N":"59.90"},"status":{"S":"PLACED"},"version":{"N":"1"}}' \
  --condition-expression "attribute_not_exists(sk)" \
  --return-consumed-capacity TOTAL
```

- `--condition-expression "attribute_not_exists(sk)"`: fail if this exact key already exists (no silent overwrite). Run it twice and the second call returns `ConditionalCheckFailedException`.
- `--return-consumed-capacity TOTAL`: shows the units used. Great for learning the math.

### 3.3 Read: GetItem and Query

```bash
aws dynamodb get-item --table-name lab07-orders \
  --key '{"pk":{"S":"CUST#42"},"sk":{"S":"PROFILE"}}' \
  --consistent-read
```

- `--key`: the **full** primary key. `--consistent-read`: strongly consistent (1 RCU instead of 0.5).

```bash
aws dynamodb query --table-name lab07-orders \
  --key-condition-expression "pk = :p AND begins_with(sk, :o)" \
  --expression-attribute-values '{":p":{"S":"CUST#42"},":o":{"S":"ORDER#"}}' \
  --no-scan-index-forward \
  --return-consumed-capacity TOTAL
```

- `--key-condition-expression`: equality on pk, optional condition on sk.
- `--expression-attribute-values`: the `:placeholders`.
- `--no-scan-index-forward`: descending sort-key order (newest first).

Attribute names that are reserved words (`status`, `name`, `date`...) need placeholders:

```bash
aws dynamodb query --table-name lab07-orders \
  --key-condition-expression "pk = :p" \
  --filter-expression "#s = :st" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values '{":p":{"S":"CUST#42"},":st":{"S":"PLACED"}}'
```

### 3.4 Scan (and why you rarely should)

```bash
aws dynamodb scan --table-name lab07-orders \
  --filter-expression "#s = :st" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values '{":st":{"S":"PLACED"}}' \
  --return-consumed-capacity TOTAL
```

Compare `ScannedCount` with `Count` in the output: you paid for `ScannedCount`.

### 3.5 Update with optimistic locking

```bash
aws dynamodb update-item --table-name lab07-orders \
  --key '{"pk":{"S":"CUST#42"},"sk":{"S":"ORDER#2026-12-10#981"}}' \
  --update-expression "SET #s = :new, version = version + :one" \
  --condition-expression "version = :expected" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values '{":new":{"S":"SHIPPED"},":one":{"N":"1"},":expected":{"N":"1"}}' \
  --return-values ALL_NEW
```

- `--update-expression`: modify only these attributes.
- `--condition-expression`: only if nobody changed the item since we read version 1.
- `--return-values ALL_NEW`: return the item after the update.

### 3.6 Transactions

```bash
cat > txn.json <<'EOF'
[
  {"Update": {
     "TableName": "lab07-orders",
     "Key": {"pk":{"S":"PRODUCT#7"},"sk":{"S":"STOCK"}},
     "UpdateExpression": "SET qty = qty - :n",
     "ConditionExpression": "qty >= :n",
     "ExpressionAttributeValues": {":n":{"N":"2"}}
  }},
  {"Put": {
     "TableName": "lab07-orders",
     "Item": {"pk":{"S":"CUST#42"},"sk":{"S":"ORDER#2026-12-10#982"},"sku":{"S":"PRODUCT#7"},"qty":{"N":"2"}},
     "ConditionExpression": "attribute_not_exists(sk)"
  }}
]
EOF
aws dynamodb transact-write-items --transact-items file://txn.json \
  --client-request-token order-982
```

- Both actions succeed or neither does. If stock is too low, you get `TransactionCanceledException` with `ConditionalCheckFailed` for the first action.
- `--client-request-token`: idempotency token; a retry with the same token within 10 minutes doesn't apply twice.

### 3.7 Add a GSI

```bash
aws dynamodb update-table --table-name lab07-orders \
  --attribute-definitions AttributeName=status,AttributeType=S AttributeName=sk,AttributeType=S \
  --global-secondary-index-updates '[{"Create":{"IndexName":"status-index","KeySchema":[{"AttributeName":"status","KeyType":"HASH"},{"AttributeName":"sk","KeyType":"RANGE"}],"Projection":{"ProjectionType":"KEYS_ONLY"}}}]'
```

- For an on-demand table no `ProvisionedThroughput` is needed in the index definition.
- The index backfills existing items; check `IndexStatus` with `describe-table` until it is `ACTIVE`.

Query the index:

```bash
aws dynamodb query --table-name lab07-orders --index-name status-index \
  --key-condition-expression "#s = :st" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values '{":st":{"S":"SHIPPED"}}'
```

Only items that **have** a `status` attribute appear in the index (the profile item doesn't: a sparse index).

### 3.8 TTL, Streams and PITR

```bash
aws dynamodb update-time-to-live --table-name lab07-orders \
  --time-to-live-specification Enabled=true,AttributeName=expiresAt

aws dynamodb update-table --table-name lab07-orders \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES

aws dynamodb update-continuous-backups --table-name lab07-orders \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true
```

Check:

```bash
aws dynamodb describe-time-to-live --table-name lab07-orders
aws dynamodb describe-continuous-backups --table-name lab07-orders \
  --query "ContinuousBackupsDescription.PointInTimeRecoveryDescription"
aws dynamodb describe-table --table-name lab07-orders --query "Table.LatestStreamArn"
```

Restore to a new table:

```bash
aws dynamodb restore-table-to-point-in-time \
  --source-table-name lab07-orders \
  --target-table-name lab07-orders-restored \
  --use-latest-restorable-time
```

- Or `--restore-date-time 2026-12-10T14:01:00Z`.

On-demand backup:

```bash
aws dynamodb create-backup --table-name lab07-orders --backup-name lab07-before-change
```

### 3.9 Global tables

```bash
aws dynamodb update-table --table-name lab07-orders \
  --replica-updates '[{"Create":{"RegionName":"us-west-2"}}]'

aws dynamodb describe-table --table-name lab07-orders --query "Table.Replicas"
```

- Creates a replica in us-west-2 (current global tables version). Remove with `[{"Delete":{"RegionName":"us-west-2"}}]`.

### 3.10 PartiQL (SQL-like access)

```bash
aws dynamodb execute-statement \
  --statement "SELECT * FROM \"lab07-orders\" WHERE pk = 'CUST#42'"
```

PartiQL is convenient, but a `SELECT` without a key condition becomes a **Scan**. Same cost rules apply.

### 3.11 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws dynamodb create-table` | Create a table with keys and capacity mode |
| `aws dynamodb put-item` / `get-item` / `update-item` / `delete-item` | Single-item operations |
| `aws dynamodb query` | Read by partition key (and sort key condition) |
| `aws dynamodb scan` | Read the whole table (avoid) |
| `aws dynamodb transact-write-items` / `transact-get-items` | ACID multi-item operations |
| `aws dynamodb batch-write-item` / `batch-get-item` | Non-transactional batches |
| `aws dynamodb update-table --global-secondary-index-updates` | Add or remove a GSI |
| `aws dynamodb update-table --stream-specification` | Turn on Streams |
| `aws dynamodb update-time-to-live` | Enable TTL |
| `aws dynamodb update-continuous-backups` | Enable PITR |
| `aws dynamodb restore-table-to-point-in-time` | PITR restore to new table |
| `aws dynamodb create-backup` | On-demand backup |
| `aws dynamodb update-table --replica-updates` | Global table replicas |
| `aws dynamodb execute-statement` | PartiQL |

---

## 4. Hands-on lab

**Goal:** model customers and orders in one table, prove conditional writes and optimistic locking, compare Query and Scan cost, add a sparse GSI, then turn on TTL, Streams and PITR.

**Cost:** on-demand requests for this lab cost fractions of a cent; storage is tiny. PITR is charged per GB-month (pennies for a lab table). The optional global table step doubles writes and adds a second-region table: delete it promptly.

1. Create the table (section 3.1) and wait for it.
2. Load sample data:

   ```bash
   for i in $(seq 1 50); do
     aws dynamodb put-item --table-name lab07-orders --item \
       "{\"pk\":{\"S\":\"CUST#$((i % 5))\"},\"sk\":{\"S\":\"ORDER#2026-12-$(printf %02d $(( (i % 28) + 1 )))#$i\"},\"total\":{\"N\":\"$i\"},\"version\":{\"N\":\"1\"}}"
   done
   aws dynamodb put-item --table-name lab07-orders \
     --item '{"pk":{"S":"PRODUCT#7"},"sk":{"S":"STOCK"},"qty":{"N":"3"}}'
   ```

3. Run the two `put-item` commands from section 3.2. Run the second one again and observe `ConditionalCheckFailedException`.
4. Run the `query` from section 3.3 for `CUST#1` (replace `CUST#42`) and note `ConsumedCapacity`. Then run a filtered scan and compare `ScannedCount`, `Count` and consumed capacity. Write down the ratio.

   ```bash
   aws dynamodb scan --table-name lab07-orders \
     --filter-expression "#t > :min" \
     --expression-attribute-names '{"#t":"total"}' \
     --expression-attribute-values '{":min":{"N":"45"}}' \
     --return-consumed-capacity TOTAL \
     --query "{Count:Count,Scanned:ScannedCount,Capacity:ConsumedCapacity}"
   ```
5. Optimistic locking: run section 3.5 once (succeeds, version becomes 2). Run the identical command again: it fails because `version` is no longer 1.
6. Transactions: run section 3.6. Run it again with a new `--client-request-token` and a new order sort key: the first time stock goes from 3 to 1; the second time it fails because `qty >= 2` is false. Confirm with `get-item` that no second order was written.
7. Give two orders a status:

   ```bash
   aws dynamodb update-item --table-name lab07-orders \
     --key '{"pk":{"S":"CUST#1"},"sk":{"S":"ORDER#2026-12-02#1"}}' \
     --update-expression "SET #s = :s" --expression-attribute-names '{"#s":"status"}' \
     --expression-attribute-values '{":s":{"S":"SHIPPED"}}'
   ```

   Find the sort keys with your step 4 query if the dates differ. Then create the GSI (section 3.7), wait until `ACTIVE`, and query it. Only items with `status` appear.
8. Enable TTL, Streams and PITR (section 3.8). Put an item with `expiresAt` set to two minutes ago:

   ```bash
   aws dynamodb put-item --table-name lab07-orders --item \
     "{\"pk\":{\"S\":\"SESSION#abc\"},\"sk\":{\"S\":\"SESSION\"},\"expiresAt\":{\"N\":\"$(( $(date +%s) - 120 ))\"}}"
   ```

   It is still readable now. Check again tomorrow: TTL deletes are not instant.
9. *Optional:* add a us-west-2 replica (section 3.9), write an item in us-east-1, then `get-item --region us-west-2` a few seconds later. Delete the replica before cleanup.

## 5. Cleanup

```bash
# If you created a replica, remove it first and wait until Replicas is empty
aws dynamodb update-table --table-name lab07-orders \
  --replica-updates '[{"Delete":{"RegionName":"us-west-2"}}]'
aws dynamodb describe-table --table-name lab07-orders --query "Table.Replicas"

# Restored table, if you made one
aws dynamodb delete-table --table-name lab07-orders-restored

# On-demand backups survive table deletion: delete them explicitly
aws dynamodb list-backups --table-name lab07-orders --query "BackupSummaries[].BackupArn" --output text
aws dynamodb delete-backup --backup-arn <arn-from-above>

# The table (also removes its GSIs and stream; PITR stops billing)
aws dynamodb delete-table --table-name lab07-orders
aws dynamodb wait table-not-exists --table-name lab07-orders

rm -f txn.json
```

Verify with `aws dynamodb list-tables` in us-east-1 and us-west-2.

## 6. Common mistakes

- **Designing tables like relational schemas,** then discovering every page needs a Scan.
- **Low-cardinality partition keys** (`status`, `date`) that create hot partitions and throttling.
- **Believing `FilterExpression` reduces cost.** It filters after you pay for the read.
- **Forgetting pagination.** Code that ignores `LastEvaluatedKey` silently loses data past 1 MB.
- **Planning to add an LSI later.** LSIs can only be created with the table. Use GSIs for later patterns.
- **Under-provisioning a GSI,** which throttles writes on the base table.
- **Using TTL for exact-time expiry.** Deletes happen within days, not seconds.
- **Expecting global tables to merge concurrent updates.** Last writer wins; one update is lost.
- **Treating `BatchWriteItem` as atomic.** Retry `UnprocessedItems`; use transactions when you need all-or-nothing.
- **Leaving PITR off** on production tables.

## 7. Review questions

1. How many RCUs are needed for 80 strongly consistent reads per second of 9 KB items? And for eventually consistent reads?
2. How many WCUs are needed for 40 writes per second of 1.5 KB items, and for the same writes done transactionally?
3. What is the difference between a GSI and an LSI? Which one can you add to an existing table?
4. *Scenario:* An IoT table uses `deviceType` (5 possible values) as its partition key and suffers constant throttling even though total consumed capacity is far below the provisioned capacity. What is wrong and how do you fix it?
5. *Scenario:* Two support agents edit the same ticket at the same time and one agent's changes disappear. How do you prevent this with DynamoDB features alone?
6. *Scenario:* A gaming company needs leaderboard reads in microseconds for millions of players. Data is in DynamoDB, and slightly stale results are acceptable. Which service do you add?
7. *Scenario:* Session records must disappear roughly 24 hours after creation without running any cleanup job and without paying for deletes. What do you use, and what caveat applies?
8. A developer's Scan with a filter returns 12 items but consumes 4,000 RCUs. Explain why.

<details>
<summary>Answers</summary>

1. 9 KB → 3 units of 4 KB. 80 × 3 = **240 RCU** strongly consistent; **120 RCU** eventually consistent.
2. 1.5 KB → 2 units. 40 × 2 = **80 WCU**; transactional doubles it to **160 WCU**.
3. A GSI can have any partition and sort key, has its own capacity, and is eventually consistent only. An LSI keeps the table's partition key with a different sort key, supports strongly consistent reads, shares the table's capacity and limits item collections to 10 GB. Only a GSI can be added after creation.
4. A hot partition: 5 partition key values cannot spread load, and each key is limited by per-partition throughput. Use a high-cardinality key such as `deviceId` (with time in the sort key), or add a shard suffix to spread writes.
5. Optimistic locking: store a `version` attribute and update with a condition `version = :expected`, incrementing it. The second writer gets `ConditionalCheckFailedException` and must re-read.
6. DynamoDB Accelerator (DAX).
7. TTL with an epoch-seconds attribute set to creation time + 24 h. Deletion happens asynchronously, typically within a few days of expiry, so filter expired items on read if needed.
8. A Scan reads (and charges for) every item in the table; the filter is applied afterwards. Model the access pattern with a key or GSI and use Query instead.

</details>

## Key takeaways

- **Design from access patterns.** Keys and indexes are the query language of DynamoDB.
- High-cardinality partition keys spread load; sort keys give ordered ranges within a partition.
- 1 RCU = 4 KB strong read (two eventual), 1 WCU = 1 KB write; transactions cost double; sizes round up.
- Query is proportional to the answer; Scan is proportional to the table. Filters don't save capacity.
- Conditional writes, optimistic locking and transactions keep data correct without locks.
- TTL, Streams, PITR and global tables turn a table into an event source, a self-cleaning store and a multi-region database.

**Previous:** [Chapter 06 · RDS in Depth and Aurora](06-rds-in-depth-and-aurora.md) · **Next:** [Chapter 08 · Caching with ElastiCache](08-caching-with-elasticache.md)
