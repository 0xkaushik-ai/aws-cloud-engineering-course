# Chapter 07 · Data Platforms: Data Lake, Glue, Athena, Kinesis

> **Level:** Senior · **Time:** ~4.5 hours · **Prerequisites:** [S3 Advanced](../02-Associate/09-s3-advanced.md), [Messaging: SQS, SNS and EventBridge](../02-Associate/13-messaging-sqs-sns-eventbridge.md), [Encryption with KMS](../03-Professional/10-encryption-with-kms.md), [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md)
> **Exam relevance:** SAP-C02 Domain 2 (Design for new solutions) and Domain 4 (Accelerate workload migration and modernization: analytics); also SAA-C03 analytics questions (Athena, Glue, Kinesis, Lake Formation)

## Learning objectives

By the end of this chapter you can:

- Design a data lake on S3 with raw, curated and consumption zones, and explain why the zones exist.
- Choose file formats, compression and partitioning that make queries cheaper by an order of magnitude.
- Use the Glue Data Catalog, crawlers and ETL jobs, and know when a crawler is the wrong tool.
- Run Athena queries and put hard guardrails on their cost.
- Govern access with Lake Formation instead of hundreds of bucket policies.
- Choose between Kinesis Data Streams, Amazon Data Firehose and Amazon MSK, and between batch and streaming in general.
- Place Redshift correctly in the picture.

---

## 1. Theory

### 1.1 Why a data lake

Operational databases (RDS, DynamoDB) are optimized for many small reads and writes. Analytics needs the opposite: scans over billions of rows, joins across systems, history that operational stores purge. Copying everything into one warehouse is expensive and rigid. A **data lake** stores data of any shape cheaply in S3, and separate engines (Athena, Glue, EMR, Redshift Spectrum, SageMaker) read it in place.

The core architectural idea is **separation of storage and compute**: S3 holds the data once, many engines query it, and you pay for compute only while it runs.

```
 Sources                 Ingest                   Storage (S3)                   Consume
 -------                 ------                   ------------                   -------
 RDS / Aurora ---DMS---> |                    +-> raw/       (as received)
 SaaS apps   ---AppFlow->|  batch or stream   |   curated/   (clean, Parquet) --> Athena (SQL)
 App events  ---Kinesis->|------------------> |   consumption/ (aggregates)   --> Redshift
 Logs        ---Firehose>|                    |                               --> QuickSight
 Files       ---S3 copy->|                    +-- Glue Data Catalog (schemas) --> EMR / SageMaker
                                                  Lake Formation (permissions)
```

### 1.2 Zones (layers)

| Zone | Also called | Content | Format | Who writes | Who reads |
|---|---|---|---|---|---|
| **Raw** | Landing, bronze | Exactly what arrived, immutable | Whatever the source produced (JSON, CSV, Avro) | Ingestion only | Data engineers, reprocessing |
| **Curated** | Cleansed, silver | Validated, deduplicated, typed, PII handled | Parquet (or a table format such as Apache Iceberg) | ETL jobs | Analysts, data scientists |
| **Consumption** | Gold, marts | Business aggregates, denormalized | Parquet / Iceberg | ETL jobs | Dashboards, BI tools |

Why bother:

- **Reprocessing.** When a transformation bug is found, you re-run from raw. Without immutable raw data, the bug is permanent.
- **Different permissions.** Raw often contains PII; curated can mask it. Separate prefixes or buckets make that enforceable.
- **Different lifecycles.** Raw can move to S3 Glacier tiers after 90 days; curated stays hot.

Commonly each zone is a separate bucket (cleaner policies, separate KMS keys), often in a dedicated **data lake account**, with producers and consumers in their own accounts.

### 1.3 File formats: the biggest cost lever

Athena charges per byte scanned (check current price per TB). Redshift Spectrum is similar. So the format determines the bill.

| Format | Layout | Compression | Schema | Good for | Bad for |
|---|---|---|---|---|---|
| CSV | Row, text | Poor (gzip not splittable) | None | Interchange, humans | Analytics at any scale |
| JSON | Row, text | Poor | Self-describing, loose | Events, raw zone | Repeated scans |
| Avro | Row, binary | Good | Embedded, evolves well | Streaming, write-heavy | Column-selective queries |
| **Parquet** | **Columnar**, binary | Excellent (Snappy/ZSTD per column) | Embedded | Analytics, the default for curated | Single-row lookups, frequent updates |
| ORC | Columnar, binary | Excellent | Embedded | Hive ecosystems | Less tooling outside Hadoop |

Columnar formats win for analytics in three ways:

1. **Column pruning:** `SELECT amount, region` reads only those two columns, not all 60.
2. **Compression:** values in a column are similar, so they compress far better (often 5-10x versus CSV).
3. **Predicate pushdown:** Parquet stores min/max statistics per row group; the engine skips blocks that cannot match `WHERE amount > 1000`.

**Table formats** (Apache Iceberg, Apache Hudi, Delta Lake) add a metadata layer on top of Parquet files: ACID transactions, row-level updates and deletes (needed for GDPR erasure), time travel and schema evolution. Athena, Glue, EMR and Redshift support Iceberg. For a new curated zone that needs updates or deletes, Iceberg is the usual default today; for append-only logs, plain partitioned Parquet is simpler.

### 1.4 Partitioning

Partitioning puts data in prefixes by a column value, so the engine reads only matching prefixes:

```
s3://lake-curated/orders/year=2026/month=12/day=09/part-0000.parquet
s3://lake-curated/orders/year=2026/month=12/day=10/part-0000.parquet
```

A query with `WHERE year='2026' AND month='12' AND day='10'` reads one prefix instead of years of data.

Rules of thumb:

- **Partition by what you filter on,** most often date. Partitioning by a column nobody filters on only adds overhead.
- **Avoid high cardinality.** Partitioning by `customer_id` with 2 million customers creates millions of tiny prefixes; listing and planning become the bottleneck.
- **Target file sizes of roughly 128 MB-1 GB.** Thousands of 10 KB files (the "small files problem", typical of streaming ingestion) make queries slow and S3 request costs high. Compact them with a scheduled job, or let Iceberg compaction do it.
- **Partition projection** in Athena computes partitions from a pattern in the table properties instead of looking them up in the catalog. It removes the need to run crawlers or `MSCK REPAIR TABLE` to add new date partitions, and speeds up planning for highly partitioned tables.

### 1.5 AWS Glue

Glue is several products under one name:

| Component | What it does | Notes |
|---|---|---|
| **Data Catalog** | Central metastore: databases, tables, schemas, partitions, locations | Used by Athena, EMR, Redshift Spectrum, Lake Formation. Hive-metastore compatible |
| **Crawlers** | Scan S3 (or JDBC sources), infer schema, create/update catalog tables | Convenient; can mis-infer types and create many tables from inconsistent folders |
| **ETL jobs** | Serverless Apache Spark (or Python shell, or Ray) jobs | Billed per DPU-hour; job bookmarks track processed data |
| **Glue Studio / DataBrew** | Visual job authoring; no-code data prep | Productivity tools over the same engine |
| **Data Quality** | Rules (DQDL) evaluated on tables or in jobs | Gate curated zone writes on quality |
| **Schema Registry** | Versioned Avro/JSON/Protobuf schemas for streams | Works with Kinesis and MSK producers |
| **Workflows / triggers** | Orchestrate crawlers and jobs | Step Functions or Amazon MWAA (Airflow) for complex pipelines |

**When not to use a crawler:** when you already know the schema (you produce the data). Define the table in IaC (`AWS::Glue::Table`, Terraform `aws_glue_catalog_table`) or with a CTAS statement. Crawlers are best for discovery and for third-party data with unknown layout. Crawlers that run every hour against stable data are wasted money and a source of surprise schema changes.

### 1.6 Amazon Athena

Athena is serverless SQL (Trino/Presto-based engine) over data described in the Glue Data Catalog.

- **Pricing model:** per TB scanned with a per-query minimum, or **provisioned capacity** (pay for DPUs per hour) for predictable heavy usage. Check current prices.
- **Workgroups** separate teams and enforce settings: result location, encryption, engine version and a **per-query data scanned limit** (`BytesScannedCutoffPerQuery`). Workgroups also publish CloudWatch metrics so you can alarm on total scanned per workgroup.
- **CTAS and INSERT INTO** turn query results into new Parquet/Iceberg tables. This is the cheapest way to build a curated layer from a raw one without running Spark.
- **Federated queries** reach DynamoDB, RDS and others through Lambda connectors. Convenient for occasional joins; not a replacement for moving data into the lake.

Cost control checklist:

1. Store curated data as Parquet/Iceberg, compressed, partitioned.
2. Enforce workgroup settings (`EnforceWorkGroupConfiguration=true`) so users cannot override the scan limit or result location.
3. Never `SELECT *` on wide tables; teach analysts column selection.
4. Use `LIMIT` for exploration, but know that `LIMIT` does not always reduce bytes scanned.
5. Lifecycle-expire the query results bucket.
6. Alarm on `ProcessedBytes` per workgroup.

### 1.7 Lake Formation: permissions at lake scale

Without Lake Formation, access is IAM plus S3 bucket policies: you grant `s3:GetObject` on prefixes. That breaks down when you need column-level access ("analysts can see orders but not `card_last4`"), row-level filters ("EU team sees only EU rows"), or hundreds of tables across accounts.

Lake Formation adds a permission layer on top of the Glue Data Catalog:

- **Register** S3 locations with Lake Formation; integrated engines (Athena, Redshift Spectrum, EMR, Glue) obtain temporary credentials from Lake Formation instead of the user's IAM permissions to S3.
- **Grant** `SELECT`, `INSERT`, `DESCRIBE` etc. on databases, tables, columns, with **data filters** for row- and cell-level security.
- **LF-Tags (tag-based access control):** tag tables and columns (`domain=sales`, `sensitivity=pii`) and grant on tag expressions. Scales to thousands of tables without per-table grants.
- **Cross-account sharing:** share catalog resources with other accounts (uses AWS RAM under the hood), the foundation of a **data mesh** where domain accounts own data products and a central catalog governs access.

Trade-off: Lake Formation's hybrid model with IAM is a frequent source of "access denied" confusion. Decide early whether a location is governed by Lake Formation or by IAM-only access, and document it. Mixing both on the same tables is where teams lose days.

### 1.8 Streaming: Kinesis Data Streams vs Firehose vs MSK

| | **Kinesis Data Streams (KDS)** | **Amazon Data Firehose** (formerly Kinesis Data Firehose) | **Amazon MSK** (managed Kafka) |
|---|---|---|---|
| Model | Durable, ordered stream; you write consumers | Fully managed delivery pipe to a destination | Apache Kafka clusters (provisioned or serverless) |
| Consumers | Many (Lambda, KCL apps, Managed Flink, Firehose) with replay | No custom consumers; delivers to S3, Redshift, OpenSearch, Splunk, HTTP endpoints and others | Any Kafka client; huge ecosystem (Kafka Connect, Streams) |
| Ordering | Per shard / partition key | Not a concern (batch delivery) | Per partition |
| Retention / replay | 24 h default, extendable (check current max) | None; buffered then delivered | Configurable, can be long |
| Latency | Sub-second | Buffering interval (seconds to minutes) | Sub-second |
| Scaling | On-demand mode or provisioned shards | Automatic | Broker sizing (provisioned) or serverless |
| Transformation | In consumers | Lambda transform, format conversion to Parquet/ORC, dynamic partitioning | In consumers / Kafka Streams / Flink |
| Ops burden | Low | Lowest | Medium (versions, partitions, broker sizing) |
| Choose when | Multiple real-time consumers, replay, custom processing | "Get this stream into S3/Redshift/OpenSearch" with minimal code | Existing Kafka skills/apps, Kafka ecosystem, migration from self-managed Kafka |

Decision shortcut:

- Need to land events in S3 as Parquet, partitioned by date, with no code? **Firehose.**
- Need several independent real-time consumers and replay? **KDS** (often with Firehose as one consumer for the lake).
- Already run Kafka or need Kafka-specific semantics and connectors? **MSK.**
- Need stream processing (windows, joins, aggregates)? **Amazon Managed Service for Apache Flink** reading from KDS or MSK.

**KDS capacity reasoning (provisioned mode):** each shard has a fixed write and read capacity (historically 1 MB/s or 1,000 records/s in, 2 MB/s out; check current values). A skewed partition key creates a **hot shard** that throttles while others idle. Pick high-cardinality partition keys. On-demand mode removes shard math at a higher unit price; it is the right default when traffic is unknown.

### 1.9 Batch versus streaming

| Question | Batch is fine | Streaming is justified |
|---|---|---|
| How fresh must results be? | Hours / next morning | Seconds to minutes (fraud, alerting, live dashboards) |
| Does action happen in real time? | Humans read a report | A system reacts automatically |
| Data volume pattern | Arrives in files or dumps | Continuous events |
| Team skills | SQL, scheduled jobs | Stateful stream processing, exactly-once concerns |
| Cost tolerance | Pay per run | Always-on consumers and infrastructure |

A senior heuristic: **"real-time" is a requirement that must be justified with an action.** If nobody acts on the data within minutes, micro-batches every 15 minutes (Firehose buffering, scheduled Athena CTAS) give 90% of the value at a fraction of the complexity. A common pattern is streaming ingest into the raw zone (Firehose), then batch transforms into curated.

### 1.10 Where Redshift fits

Amazon Redshift is a columnar, massively parallel data warehouse (provisioned RA3 clusters or Redshift Serverless).

- **Choose Redshift** for high-concurrency BI dashboards with sub-second to seconds latency, complex joins on curated data, and predictable heavy workloads where per-scan pricing would cost more.
- **Choose Athena** for ad-hoc, intermittent queries directly on the lake with no infrastructure.
- **They combine:** Redshift Spectrum queries S3 tables from the Glue catalog; zero-ETL integrations replicate from Aurora/RDS/DynamoDB into Redshift without pipelines; data sharing exposes Redshift data across accounts.

The lake remains the system of record; the warehouse is a performance layer for the workloads that need it.

### 1.11 Failure modes to design for

- **Schema drift:** a source adds or renames a field; crawler creates a new table version; dashboards break. Use a schema registry or data contracts, and data quality rules before curated writes.
- **Duplicate events:** streams are at-least-once. Curated jobs must deduplicate (event IDs, Iceberg MERGE).
- **Late data:** events for yesterday arrive today. Partition by event time but reprocess a trailing window.
- **Small files:** from streaming ingest; compaction is part of the design, not an afterthought.
- **Swamp:** a lake without catalog, owners and quality becomes unusable. Ownership per dataset is an organizational design decision.

---

## 2. Real-world scenario

### Design review: "Ridewell" and the $38,000 Athena bill

**The company:** Ridewell, a ride-hailing startup in three cities. Trip and GPS events go from the mobile apps into an API that writes JSON lines to S3, one file per request: about 40 million small files a month. Analysts query them with Athena.

**The problem:**

- Monthly Athena bill: ~$38,000 and rising. A single dashboard refresh scanned 9 TB because the table was unpartitioned JSON.
- Queries took 8-20 minutes; listing millions of objects dominated planning.
- The fraud team wants alerts on suspicious trips "in real time"; the finance team wants daily revenue by city.
- A data scientist accidentally exposed driver phone numbers in a shared notebook: everyone had `s3:GetObject` on the whole bucket.

**Options for ingestion:**

| Option | Freshness | Effort | Monthly cost estimate | Notes |
|---|---|---|---|---|
| A. Keep API writes, add nightly Glue compaction to Parquet | 24 h | Low | Low | Does not serve fraud |
| B. API -> Firehose -> S3 raw (JSON) + Athena CTAS hourly to Parquet | ~1 h | Low | Low | Fraud still not served |
| C. API -> KDS (on-demand) -> Firehose (Parquet, dynamic partitioning by city/date) + Managed Flink for fraud | Seconds for fraud, minutes for lake | Medium | Medium | One stream, two consumers |
| D. MSK + Kafka Connect + Flink | Seconds | High | Medium-high | No Kafka skills in the team |

**Decision:** Option C. KDS gives the fraud team a replayable stream with its own consumer; Firehose converts to Parquet and partitions by `city` and `dt` for the lake with no code. Finance's daily needs are met by an Athena CTAS into a consumption table each morning. Option D was rejected on team skills; there was no existing Kafka investment to protect.

**Governance changes:** raw and curated split into separate buckets in a data lake account; Lake Formation registered both; LF-Tags `sensitivity=pii` on phone and email columns; analysts get `SELECT` on `sensitivity=public` columns only. Athena workgroups per team with a 200 GB per-query cutoff.

**Outcome:** Athena spend fell to ~$1,900/month (data scanned per dashboard refresh dropped from 9 TB to ~60 GB). Typical query time fell under 20 seconds. Fraud alerts arrive within ~5 seconds of the trip event. The PII exposure path is closed at the catalog level, not by trusting notebook hygiene.

**Lesson:** in data platforms, format and partitioning decisions are cost decisions. Streaming was justified for one consumer (fraud), and the design kept everything else on cheaper micro-batch paths.

---

## 3. Commands

Replace `111122223333` and bucket names (S3 bucket names are global; add a suffix).

### 3.1 Buckets and sample data

```bash
aws s3 mb s3://ridewell-raw-111122223333 --region us-east-1
aws s3 mb s3://ridewell-curated-111122223333 --region us-east-1
aws s3 mb s3://ridewell-athena-results-111122223333 --region us-east-1
```

Generate a CSV and upload it under a date-partitioned prefix:

```bash
python3 - <<'EOF'
import csv, random, datetime
cities = ["lisbon", "porto", "madrid"]
with open("trips.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["trip_id","city","driver_id","fare","distance_km","ts"])
    base = datetime.datetime(2026, 12, 1)
    for i in range(200000):
        ts = base + datetime.timedelta(seconds=random.randint(0, 9*86400))
        w.writerow([f"t{i}", random.choice(cities), f"d{random.randint(1,500)}",
                    round(random.uniform(4, 60), 2), round(random.uniform(1, 30), 1),
                    ts.strftime("%Y-%m-%d %H:%M:%S")])
EOF
aws s3 cp trips.csv s3://ridewell-raw-111122223333/trips/trips.csv
```

### 3.2 Glue database and crawler

```bash
aws glue create-database --database-input '{"Name":"ridewell_raw"}'

aws glue create-crawler \
  --name ridewell-raw-trips \
  --role arn:aws:iam::111122223333:role/GlueCrawlerRole \
  --database-name ridewell_raw \
  --targets '{"S3Targets":[{"Path":"s3://ridewell-raw-111122223333/trips/"}]}'

aws glue start-crawler --name ridewell-raw-trips
aws glue get-crawler --name ridewell-raw-trips --query 'Crawler.State'
aws glue get-tables --database-name ridewell_raw --query 'TableList[].{Name:Name,Cols:StorageDescriptor.Columns[].Name}'
```

- `--role`: an IAM role trusted by `glue.amazonaws.com` with the managed policy `AWSGlueServiceRole` plus `s3:GetObject`/`s3:ListBucket` on the raw bucket.
- `--targets`: one or more S3 paths. The crawler names the table after the folder (`trips`).
- State goes `RUNNING` -> `STOPPING` -> `READY`.

### 3.3 Athena workgroup with a scan limit

```bash
aws athena create-work-group \
  --name analysts \
  --configuration '{
    "ResultConfiguration": {"OutputLocation": "s3://ridewell-athena-results-111122223333/analysts/"},
    "EnforceWorkGroupConfiguration": true,
    "PublishCloudWatchMetricsEnabled": true,
    "BytesScannedCutoffPerQuery": 10737418240
  }'
```

- `BytesScannedCutoffPerQuery`: queries that would exceed this (10 GB here) are cancelled. Minimum is 10 MB.
- `EnforceWorkGroupConfiguration`: clients cannot override these settings.
- `PublishCloudWatchMetricsEnabled`: emits per-workgroup metrics for alarms.

### 3.4 Run queries

```bash
QID=$(aws athena start-query-execution \
  --work-group analysts \
  --query-execution-context Database=ridewell_raw \
  --query-string "SELECT city, count(*) AS trips, round(sum(fare),2) AS revenue FROM trips GROUP BY city" \
  --query 'QueryExecutionId' --output text)

aws athena get-query-execution --query-execution-id "$QID" \
  --query 'QueryExecution.{State:Status.State,Scanned:Statistics.DataScannedInBytes,Ms:Statistics.TotalExecutionTimeInMillis}'

aws athena get-query-results --query-execution-id "$QID" --output text
```

`DataScannedInBytes` is what you pay for. Record it.

### 3.5 CTAS: convert raw CSV to partitioned Parquet

```sql
CREATE TABLE ridewell_curated.trips
WITH (
  format = 'PARQUET',
  write_compression = 'SNAPPY',
  external_location = 's3://ridewell-curated-111122223333/trips/',
  partitioned_by = ARRAY['dt']
) AS
SELECT trip_id, city, driver_id,
       CAST(fare AS double) AS fare,
       CAST(distance_km AS double) AS distance_km,
       CAST(ts AS timestamp) AS ts,
       substr(CAST(ts AS varchar), 1, 10) AS dt
FROM ridewell_raw.trips;
```

- `partitioned_by`: partition columns must be the **last** columns in the `SELECT`.
- `external_location`: must be empty before the CTAS runs.
- Create the target database first: `aws glue create-database --database-input '{"Name":"ridewell_curated"}'`.

Run it with `start-query-execution` as in 3.4. Then compare a partition-pruned query:

```sql
SELECT city, sum(fare) FROM ridewell_curated.trips WHERE dt = '2026-12-05' GROUP BY city;
```

### 3.6 Lake Formation grant (column-level)

```bash
aws lakeformation grant-permissions \
  --principal DataLakePrincipalIdentifier=arn:aws:iam::111122223333:role/AnalystRole \
  --permissions SELECT \
  --resource '{"TableWithColumns":{"DatabaseName":"ridewell_curated","Name":"trips","ColumnNames":["trip_id","city","fare","dt"]}}'

aws lakeformation list-permissions \
  --resource '{"Table":{"DatabaseName":"ridewell_curated","Name":"trips"}}'
```

Only effective for S3 locations registered with Lake Formation (`aws lakeformation register-resource`). Not part of the lab, because changing the account's Lake Formation settings affects every catalog user.

### 3.7 Kinesis Data Streams (on-demand)

```bash
aws kinesis create-stream --stream-name ridewell-trips \
  --stream-mode-details StreamMode=ON_DEMAND

aws kinesis describe-stream-summary --stream-name ridewell-trips \
  --query 'StreamDescriptionSummary.{Status:StreamStatus,Mode:StreamModeDetails.StreamMode,Shards:OpenShardCount}'

aws kinesis put-record --stream-name ridewell-trips \
  --partition-key t12345 \
  --cli-binary-format raw-in-base64-out \
  --data '{"trip_id":"t12345","city":"lisbon","fare":14.2}'
```

- `--stream-mode-details StreamMode=ON_DEMAND`: no shard planning; billed per stream-hour plus data. **On-demand streams have an hourly charge even when idle.**
- `--partition-key`: determines the shard; use a high-cardinality key.
- `--cli-binary-format raw-in-base64-out`: CLI v2 otherwise expects `--data` to be base64.

Read it back:

```bash
SHARD=$(aws kinesis list-shards --stream-name ridewell-trips --query 'Shards[0].ShardId' --output text)
ITER=$(aws kinesis get-shard-iterator --stream-name ridewell-trips --shard-id "$SHARD" \
  --shard-iterator-type TRIM_HORIZON --query 'ShardIterator' --output text)
aws kinesis get-records --shard-iterator "$ITER"
```

The `Data` field in the output is base64.

### 3.8 Command reference

| Command | Purpose |
|---|---|
| `aws glue create-database` | Create a catalog database |
| `aws glue create-crawler` / `start-crawler` | Infer schema from S3 |
| `aws glue get-tables` | Inspect catalog tables |
| `aws athena create-work-group` | Enforce result location and scan limits |
| `aws athena start-query-execution` | Run SQL |
| `aws athena get-query-execution` | State and bytes scanned |
| `aws athena get-query-results` | Fetch results |
| `aws lakeformation grant-permissions` | Table/column/row-level grants |
| `aws kinesis create-stream --stream-mode-details` | Create on-demand or provisioned stream |
| `aws kinesis put-record` / `get-records` | Write and read a stream |

---

## 4. Hands-on lab

**Goal:** measure the cost difference between raw CSV and partitioned Parquet for the same question. Cost: cents (Athena scans of a few MB, minimal S3, a crawler run). The optional Kinesis step has an hourly charge.

1. Create the three buckets and upload `trips.csv` (3.1).
2. Create `GlueCrawlerRole`:

   ```bash
   aws iam create-role --role-name GlueCrawlerRole --assume-role-policy-document '{
     "Version":"2012-10-17","Statement":[{"Effect":"Allow",
     "Principal":{"Service":"glue.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
   aws iam attach-role-policy --role-name GlueCrawlerRole \
     --policy-arn arn:aws:iam::aws:policy/service-role/AWSGlueServiceRole
   aws iam put-role-policy --role-name GlueCrawlerRole --policy-name raw-read --policy-document '{
     "Version":"2012-10-17","Statement":[{"Effect":"Allow",
     "Action":["s3:GetObject","s3:ListBucket"],
     "Resource":["arn:aws:s3:::ridewell-raw-111122223333","arn:aws:s3:::ridewell-raw-111122223333/*"]}]}'
   ```

3. Create the `ridewell_raw` database and crawler, run it, wait for `READY`, confirm the `trips` table (3.2).
4. Create the `analysts` workgroup (3.3).
5. Run the revenue-by-city query on the raw table and record `DataScannedInBytes` and duration (3.4).
6. Create the `ridewell_curated` database and run the CTAS (3.5). List the output: `aws s3 ls s3://ridewell-curated-111122223333/trips/ --recursive | head`. Note the `dt=` prefixes.
7. Run the same revenue query on `ridewell_curated.trips` (no filter), then with `WHERE dt = '2026-12-05'`. Record bytes scanned for both.
8. Fill in:

   | Query | Bytes scanned | Time |
   |---|---|---|
   | Raw CSV, all days | | |
   | Parquet, all days | | |
   | Parquet, one day | | |

   Expect Parquet to scan a small fraction of the CSV, and one partition to scan roughly a ninth of that.
9. Test the guardrail: update the workgroup to a tiny cutoff and rerun the raw query.

   ```bash
   aws athena update-work-group --work-group analysts \
     --configuration-updates BytesScannedCutoffPerQuery=10485760
   ```

   Expect the raw query to be cancelled once it exceeds 10 MB if your CSV is larger than that.
10. *(Optional, costs per hour)* Create the on-demand Kinesis stream, put and read a few records (3.7), then delete it immediately in cleanup.

## 5. Cleanup

```bash
# Kinesis (if created) - billed hourly while it exists
aws kinesis delete-stream --stream-name ridewell-trips --enforce-consumer-deletion

# Athena workgroup (recursive deletes its saved queries and history)
aws athena delete-work-group --work-group analysts --recursive-delete-option

# Glue crawler, tables, databases
aws glue delete-crawler --name ridewell-raw-trips
aws glue delete-database --name ridewell_curated
aws glue delete-database --name ridewell_raw

# S3 buckets and contents
aws s3 rb s3://ridewell-raw-111122223333 --force
aws s3 rb s3://ridewell-curated-111122223333 --force
aws s3 rb s3://ridewell-athena-results-111122223333 --force

# IAM role
aws iam delete-role-policy --role-name GlueCrawlerRole --policy-name raw-read
aws iam detach-role-policy --role-name GlueCrawlerRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSGlueServiceRole
aws iam delete-role --role-name GlueCrawlerRole

rm -f trips.csv
```

Deleting a Glue database deletes its tables' catalog entries, not the S3 data, which is why the buckets are removed separately.

## 6. Common mistakes

- **Querying raw JSON/CSV directly for dashboards.** The most common source of runaway Athena bills.
- **Partitioning by high-cardinality columns** or too finely (by hour for tiny volumes), creating small files.
- **Crawlers on a schedule for data whose schema you own.** Define tables in IaC.
- **No workgroup scan limit.** One analyst's `SELECT *` on a 50 TB table is a real invoice.
- **Mixing Lake Formation and IAM-only access on the same data** without a documented model.
- **Choosing streaming because it sounds modern.** Always-on cost and complexity without an action that needs seconds.
- **Hot shards** from low-cardinality partition keys in KDS.
- **No deduplication** in curated jobs fed by at-least-once streams.
- **Mutable raw zone.** Overwriting raw data destroys your ability to reprocess.

## 7. Review questions

1. Why does Parquet reduce Athena cost compared to CSV? Name three mechanisms.
2. What is the purpose of keeping an immutable raw zone?
3. *Scenario:* A company sends clickstream events and wants them in S3 as Parquet, partitioned by date, queryable within 15 minutes, with the least operational overhead. Which service?
4. *Scenario:* Three teams need to consume the same order events in real time with independent processing and the ability to replay the last 3 days. Which service and why?
5. *Scenario:* Analysts must query a sales table but must not see the `customer_email` column; the EU team must see only EU rows. How do you implement this at catalog level?
6. When would you choose Redshift over Athena for the same curated data?
7. A Glue crawler runs hourly on a bucket whose schema never changes. What would you do instead, and why?
8. What does `BytesScannedCutoffPerQuery` do, and why combine it with `EnforceWorkGroupConfiguration`?

<details>
<summary>Answers</summary>

1. Column pruning (reads only referenced columns), better compression (fewer bytes stored and scanned), and predicate pushdown with min/max statistics (skips row groups).
2. Reprocessing after bugs or changed business logic, audit/lineage, and the ability to apply different access controls and lifecycles than curated data.
3. Amazon Data Firehose with record format conversion to Parquet (using a Glue table schema) and a buffer interval within 15 minutes, with dynamic partitioning or date-based prefixes.
4. Kinesis Data Streams with retention extended to at least 3 days; each team uses its own consumer (enhanced fan-out to avoid sharing read throughput). MSK is also valid if they already use Kafka.
5. Lake Formation: register the location, grant `SELECT` with column exclusion (or LF-Tags marking the column sensitive), and create a data filter with a row filter expression (`region = 'EU'`) for the EU team.
6. High-concurrency, low-latency BI dashboards, complex repeated joins, or steady heavy query volume where Redshift's provisioned or serverless capacity is cheaper and faster than per-scan pricing.
7. Define the table (and partition projection) in IaC or via CTAS and remove the crawler; it saves crawler cost and avoids unexpected schema changes from inference.
8. It cancels any query that would scan more than the limit. Enforcement prevents clients from overriding workgroup settings, so the guardrail cannot be bypassed.

</details>

## Key takeaways

- A data lake separates storage (S3) from compute (Athena, Glue, EMR, Redshift); zones (raw, curated, consumption) give reprocessing, governance and lifecycle control.
- Columnar formats, compression and sensible partitioning are the largest cost and performance levers in analytics.
- Glue Catalog is the shared metastore; crawlers are for discovery, not for schemas you own.
- Athena workgroups with enforced scan limits are mandatory guardrails; Lake Formation provides column, row and tag-based access at scale.
- KDS for multiple real-time consumers and replay, Firehose for managed delivery, MSK for Kafka. Streaming must be justified by an action that needs it.

**Previous:** [Chapter 06 · Disaster Recovery: RPO, RTO and Strategies](06-disaster-recovery.md) · **Next:** [Chapter 08 · Cost Optimization and FinOps](08-cost-optimization-and-finops.md)
