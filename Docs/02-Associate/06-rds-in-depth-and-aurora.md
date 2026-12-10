# Chapter 06 · RDS in Depth and Aurora

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Foundation Chapter 13 · Databases with RDS](../01-Foundation/13-databases-with-rds.md), [Chapter 01 · Custom VPC Design](01-custom-vpc-design.md), [Chapter 05 · Route 53 and DNS Routing](05-route53-and-dns-routing.md)
> **Exam relevance:** SAA-C03 Domain 2 (Resilient Architectures) and Domain 3 (High-Performing Architectures); DVA-C02 Domain 2 (Security: IAM DB authentication); SOA-C02 Domain 2 (Reliability and Business Continuity)

## Learning objectives

By the end of this chapter you can:

- Choose between a Multi-AZ DB instance, a Multi-AZ DB cluster and Aurora, and explain what each one protects against.
- Explain how failover works, why it is a DNS change, and what your application must do to survive it.
- Design read scaling with read replicas, including cross-region replicas, and know when a replica is the wrong tool.
- Restore a database to a point in time, copy and share snapshots, and encrypt a database that was created unencrypted.
- Explain why RDS Proxy exists and when Lambda functions need it.
- Connect to a database with IAM authentication instead of a password.
- Describe Aurora's storage architecture, Aurora Replicas, Serverless v2 and Global Database.
- Use Performance Insights to find the query that is hurting your database.

---

## 1. Theory

### 1.1 Recap and what changes at Associate level

Foundation Chapter 13 taught you to create a private RDS instance with a managed password, automated backups and a parameter group. That is a working database. This chapter is about a database that **stays up, scales reads, survives a region going dark and can be audited**.

The questions an Associate-level engineer must answer:

| Question | Feature that answers it |
|---|---|
| What happens when the AZ with my database loses power? | Multi-AZ (instance or cluster), Aurora |
| How do I handle 10x more reads than writes? | Read replicas, Aurora Replicas, caching (Chapter 08) |
| How do I recover from `DELETE FROM orders;` run at 14:02? | Point-in-time recovery |
| How do I get a copy to the DR region or another account? | Snapshot copy and sharing, cross-region replicas, Aurora Global Database |
| How do 3,000 Lambda functions connect without exhausting connections? | RDS Proxy |
| How do I stop handing out long-lived DB passwords? | IAM database authentication, Secrets Manager rotation |
| Which query is slow, and why? | Performance Insights / Database Insights, Enhanced Monitoring |

### 1.2 High availability vs read scaling vs disaster recovery

These three goals are often confused, and the exam tests the difference constantly.

| Goal | Protects against | Typical feature | Readable? |
|---|---|---|---|
| **High availability (HA)** | Instance or AZ failure | Multi-AZ | Depends (instance: no, cluster: yes) |
| **Read scaling** | Too many reads on one server | Read replicas | Yes |
| **Disaster recovery (DR)** | Region failure, account compromise, human error | Cross-region replicas, snapshot copies, PITR, Global Database | Sometimes |

Rule of thumb: **synchronous replication is for HA, asynchronous replication is for scaling and DR.** A read replica is not an HA solution on its own: promotion is manual (outside Aurora) and asynchronous replication can lose the last few seconds of writes.

### 1.3 Multi-AZ DB instance (the classic deployment)

```
              App
               |
   mydb.abc123.us-east-1.rds.amazonaws.com  (CNAME)
               |
     +---------v----------+        synchronous         +--------------------+
     |  Primary (AZ a)    | -------------------------> |  Standby (AZ b)    |
     |  serves all R/W    |   block-level replication  |  NOT readable      |
     +--------------------+                            +--------------------+
```

- RDS keeps a **standby in a second AZ** and replicates every write **synchronously** at the storage level. A commit returns only after both copies have it, so failover loses no committed data (RPO effectively zero).
- The **standby cannot serve reads**. It exists only to take over.
- Supported for all RDS engines (MySQL, MariaDB, PostgreSQL, Oracle, SQL Server, Db2). SQL Server can use engine-native mirroring or Always On; it still looks the same to you.
- **Cost:** you pay for two instances and two copies of storage, roughly double.
- Converting single-AZ to Multi-AZ is an online `modify-db-instance --multi-az`; RDS takes a snapshot, restores it in the other AZ and starts syncing. Expect higher latency during the initial sync.

**Failover triggers:** primary host failure, AZ outage, loss of network to the primary, storage failure, OS patching that needs a reboot, instance class change, and a manual `reboot-db-instance --force-failover`.

### 1.4 How failover really works: it is a DNS change

Your application connects to an **endpoint name**, never to an IP. During failover:

1. RDS detects the failure (or you request it).
2. The standby is promoted to primary.
3. RDS updates the endpoint's **DNS CNAME** to point at the new primary's IP.
4. A new standby is built in the background.

Typical failover for a Multi-AZ instance is **60 to 120 seconds** (check current documentation for your engine). Most of that time is detection, crash recovery on the standby and DNS propagation.

What your application must do:

| Requirement | Why |
|---|---|
| Use the endpoint DNS name, never a cached IP | The IP changes on failover |
| Respect a low DNS TTL; the JVM in particular caches DNS forever by default unless a security manager or `networkaddress.cache.ttl` is set | Stale IP means connecting to the dead host |
| Retry failed connections and transactions with backoff | Open connections are dropped during failover |
| Make writes idempotent where possible | A retried write after a timeout may have committed already |
| Use RDS Proxy or the AWS Advanced JDBC/Python wrappers if seconds matter | They track topology and shorten the outage seen by the app |

The RDS event `RDS-EVENT-0049` (failover completed) and similar events can be sent to SNS or EventBridge so you know when it happened.

### 1.5 Multi-AZ DB cluster (two readable standbys)

A newer deployment option for **MySQL and PostgreSQL** (not Aurora, despite the similar name):

```
                       writer endpoint            reader endpoint
                            |                     /           \
                   +--------v-------+   +--------v-----+  +----v---------+
                   |  Writer (AZ a) |-->| Reader (AZ b)|  | Reader (AZ c)|
                   +----------------+   +--------------+  +--------------+
                    semi-synchronous: commit waits for ONE reader to acknowledge
```

| | Multi-AZ DB instance | Multi-AZ DB cluster | Aurora (provisioned) |
|---|---|---|---|
| Standbys | 1 | 2 | 0-15 Aurora Replicas |
| Standbys readable | No | Yes | Yes |
| Replication | Synchronous, storage level | Semi-synchronous, engine log | Shared cluster storage |
| Typical failover | 60-120 s | Under ~35 s | ~30 s or less |
| Engines | All RDS engines | MySQL, PostgreSQL | Aurora MySQL, Aurora PostgreSQL |
| Endpoints | One | Writer, reader, per-instance | Cluster, reader, custom, per-instance |
| Storage | EBS (gp2/gp3/io1/io2) | Local NVMe plus EBS (limited instance classes) | Aurora distributed storage |

Check the current list of supported engine versions and instance classes for Multi-AZ DB clusters: it is narrower than for single instances.

### 1.6 Read replicas

A read replica is a separate DB instance that receives changes **asynchronously** using the engine's native replication.

```
                    writes
   App ---------> Primary ----async----> Replica 1 (same AZ or other AZ)
     \                    \---async----> Replica 2
      \--- reads ---------> replicas      \--async--> Replica 3 (us-west-2, cross-region)
```

Key facts:

- **Number:** up to 15 for MySQL, MariaDB and PostgreSQL; fewer for Oracle and SQL Server. Check current quotas.
- **Prerequisite:** automated backups must be enabled on the source (retention period of at least 1 day).
- **Each replica has its own endpoint.** RDS (non-Aurora) has no built-in reader endpoint that load-balances across replicas; use Route 53 weighted records (Chapter 05), a proxy, or application logic.
- **Replica lag** is real. Monitor the `ReplicaLag` metric. Reads right after a write may be stale (read-your-own-writes problem): send those reads to the primary.
- **Promotion** turns a replica into a standalone writable instance. It breaks replication and is **manual** (`promote-read-replica`). Use it for DR or to split a database.
- A replica can itself be **Multi-AZ**, so a promoted replica can be HA immediately.
- **Cross-region replicas** give regional DR and low-latency reads for users in another region. You pay inter-region data transfer for the replication stream.
- **Encryption:** a replica in the same region uses the same KMS key as the source. A cross-region replica of an encrypted source needs a KMS key in the destination region.
- **MySQL/MariaDB** replicas can be made writable (`read_only=0`) for special cases, and you can create indexes on them only. Usually a bad idea.

**Network cost note:** replication within the same AZ is free; cross-AZ replication within a region is free for RDS replication traffic; cross-region transfer is charged. Check current pricing.

**When a read replica is the wrong tool:**

- The problem is writes, not reads. Replicas do not scale writes; you need a bigger instance, sharding, or a different data store (DynamoDB, Chapter 07).
- The same few queries are repeated thousands of times. A cache (ElastiCache, Chapter 08) is cheaper and faster.
- You need strict consistency on every read.

### 1.7 Backups and point-in-time recovery (PITR)

Automated backups combine a **daily storage snapshot** with **transaction logs uploaded to S3 every 5 minutes**. That lets RDS rebuild the database to any second within the retention period.

| Setting | Value |
|---|---|
| Retention period | 0 (disabled) to 35 days. 0 also disables read replicas |
| Backup window | Daily 30-minute window you choose; Multi-AZ takes the snapshot from the standby to avoid I/O freeze on the primary (engine dependent) |
| Latest restorable time | Usually within the last 5 minutes |
| Restore target | **Always a new DB instance** with a new endpoint |

After a PITR restore you must:

1. Point the application at the new endpoint (or rename instances: rename the old one, then rename the new one to the old name, and the endpoint follows the name).
2. Reapply the correct security groups, parameter group and option group if they differ from defaults.
3. Delete the old instance when you're sure.

Automated backups are deleted with the instance unless you choose to retain them (`--no-delete-automated-backups`). **Retained automated backups** stay until their retention period expires. You can also replicate automated backups to another region for cross-region PITR (`start-db-instance-automated-backups-replication`).

### 1.8 Manual snapshots: copy, share, restore

Manual snapshots live until you delete them, even after the instance is gone.

| Operation | Notes |
|---|---|
| **Copy within a region** | Useful to re-encrypt with a different KMS key |
| **Copy to another region** | DR. Encrypted snapshots need a destination-region KMS key |
| **Share with another account** | Up to 20 accounts per snapshot (check current), or public (never for real data) |
| **Restore** | Creates a new instance; you choose class, subnet group, security groups |

**Sharing encrypted snapshots:** you cannot share a snapshot encrypted with the AWS managed key `aws/rds`, because you cannot change that key's policy. The fix:

```
Snapshot (aws/rds) --copy with --kms-key-id CMK--> Snapshot (CMK)
      --share snapshot (restore attribute)--> other account
      --key policy grants other account kms:Decrypt, kms:CreateGrant, kms:DescribeKey--
```

The receiving account then copies the shared snapshot (ideally re-encrypting with its own key) and restores from the copy.

**AWS Backup** can manage RDS and Aurora snapshots centrally with backup plans, cross-region and cross-account copy, and vault lock. Large organisations usually use it instead of hand-made snapshot scripts (Senior Chapter 06).

### 1.9 Encryption

- **At rest:** KMS encryption of storage, automated backups, snapshots, replicas and logs. Chosen **at creation only**.
- **Same-region replicas** must have the same encryption state as the source.
- **To encrypt an existing unencrypted database:** snapshot it, copy the snapshot with `--kms-key-id` (the copy is encrypted), restore from the copy, switch the app, delete the old instance. There is downtime unless you use replication (for example AWS DMS or a native replica during the cutover).
- **In transit:** TLS. Enforce it with a parameter: `rds.force_ssl=1` (PostgreSQL, SQL Server) or `require_secure_transport=ON` (MySQL, MariaDB). Clients should verify the server certificate using the RDS CA bundle.
- **Use a customer managed key (CMK)** if you will ever share snapshots across accounts or need key-level audit and control. Deep dive in Professional [Chapter 10 · Encryption with KMS](../03-Professional/10-encryption-with-kms.md).

### 1.10 RDS Proxy

A relational database handles a limited number of connections. Every connection costs memory on the server. Classic web servers use a connection pool inside the app, but serverless and highly elastic workloads break that model:

```
Without proxy                          With RDS Proxy
1,000 Lambda invocations               1,000 Lambda invocations
   -> 1,000 DB connections                -> 1,000 connections to the proxy
   -> "too many connections"              -> proxy multiplexes onto ~50 DB connections
   -> CPU burnt on TLS/auth handshakes    -> DB sees a steady, small pool
```

What RDS Proxy does:

- **Connection pooling and multiplexing:** many client connections share fewer database connections, reusing them between transactions.
- **Faster failover:** the proxy keeps client connections open and reroutes to the new primary without waiting for DNS. AWS quotes failover times reduced by up to 66% for RDS and Aurora (check current claim).
- **Security:** the proxy reads DB credentials from **Secrets Manager**; clients can authenticate to the proxy with **IAM**, and you can require TLS. The app never needs the DB password.
- Runs in your VPC across multiple AZs. It is **never publicly accessible**.

Things to know:

- **Pinning:** some session state (temporary tables, session variables, prepared statements depending on engine, `SET` commands) pins a client to one DB connection and reduces multiplexing. The `DatabaseConnectionsCurrentlySessionPinned` metric shows it.
- Supports RDS MySQL, MariaDB, PostgreSQL, SQL Server and Aurora MySQL/PostgreSQL. Check the current engine list.
- **Cost:** billed per vCPU of the underlying DB (or per ACU for Aurora Serverless v2), per hour. It is not Free Tier.
- **Read-only endpoints** on a proxy can send reads to Aurora Replicas.

**When NOT to use it:** a small number of long-lived app servers with a good in-app pool gain little; workloads that heavily pin sessions get almost no multiplexing benefit.

### 1.11 IAM database authentication

Instead of a password, the client presents a **short-lived authentication token** signed with its IAM credentials.

```
1. App (with IAM role) --generate-db-auth-token (local SigV4 signing, no network call)--> token (valid 15 min)
2. App --connect over TLS, user=app_iam, password=<token>--> RDS
3. RDS verifies the signature and the IAM policy (rds-db:connect) --> session opened
```

- Supported for MySQL, MariaDB, PostgreSQL and Aurora (check current list; SQL Server and Oracle use Kerberos/Active Directory instead).
- **Enable** with `--enable-iam-database-authentication`.
- **Create the DB user** mapped to IAM:
  - MySQL/MariaDB: `CREATE USER app_iam IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS';`
  - PostgreSQL: `CREATE USER app_iam; GRANT rds_iam TO app_iam;`
- **IAM policy** on the caller:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "rds-db:connect",
    "Resource": "arn:aws:rds-db:us-east-1:111122223333:dbuser:db-ABCDEFGHIJKLMNOP1234567890/app_iam"
  }]
}
```

The resource uses the **DbiResourceId** (starts with `db-`) or, for Aurora, the cluster resource ID (`cluster-...`), not the instance name.

- **Token lifetime is 15 minutes** for opening a connection; an open connection stays open after the token expires.
- **TLS is required.**
- **Limits:** there is a per-second new-connection rate consideration for IAM auth on busy instances; for high connection rates, put RDS Proxy in front. Check current guidance.

IAM auth vs Secrets Manager: IAM auth removes the password entirely; Secrets Manager with rotation keeps a password but rotates it automatically. Many teams use **Secrets Manager for the master user** and **IAM auth for application users**.

### 1.12 Aurora architecture

Aurora is AWS's MySQL- and PostgreSQL-compatible engine, rebuilt around a **distributed, log-structured storage layer** shared by all instances in the cluster.

```
                 Cluster endpoint (writer)         Reader endpoint (load-balanced)
                         |                          /            \
                  +------v------+          +-------v-----+  +-----v-------+
   Compute        |  Writer     |          | Replica 1   |  | Replica 2   |
                  |  (AZ a)     |          | (AZ b)      |  | (AZ c)      |
                  +------+------+          +------+------+  +------+------+
                         | redo log only          |                |
   ======================v=========================v================v=========
   Storage   Cluster volume: 6 copies of every 10 GB segment, 2 per AZ x 3 AZs
             write quorum 4 of 6, read quorum 3 of 6, self-healing, auto-growing
   ==========================================================================
```

Why this matters:

- **Durability:** six copies across three AZs. Aurora tolerates losing an entire AZ plus one more copy without losing data, and losing two copies without losing write availability.
- **The writer sends only redo log records to storage**, not full pages. Less network I/O than classic replication.
- **Replicas share the same storage**, so they don't replay a full copy of the data; replica lag is typically under 100 ms.
- **Storage grows automatically** in 10 GB increments up to a maximum size per cluster (check current value; it has increased over time).
- **Storage configurations:** *Aurora Standard* (pay per I/O) and *Aurora I/O-Optimized* (no I/O charges, higher instance and storage price). I/O-Optimized usually wins when I/O is a large share of the bill; check current guidance.

**Endpoints:**

| Endpoint | Points to | Use |
|---|---|---|
| Cluster (writer) endpoint | Current writer | All writes |
| Reader endpoint | All replicas, DNS round-robin | Reads; falls back to writer if no replicas |
| Custom endpoint | A set of instances you choose | e.g. big instances for analytics queries |
| Instance endpoint | One specific instance | Diagnostics; avoid in apps |

**Failover:** if the writer fails, Aurora promotes a replica, choosing by **promotion tier** (0 is highest priority, 15 lowest; ties broken by largest size). With a replica present, failover typically takes **about 30 seconds or less**. Without any replica, Aurora must create a new writer, which takes several minutes. **Always run at least one replica in a different AZ for production.**

**Aurora features worth knowing:**

| Feature | What it does |
|---|---|
| **Aurora Replicas auto scaling** | Adds/removes replicas based on CPU or connections |
| **Fast cloning** | Copy-on-write clone of a cluster in minutes, regardless of size. Great for test environments |
| **Backtrack** (Aurora MySQL) | Rewinds the cluster in place to an earlier time, no restore needed. Must be enabled at creation |
| **Zero-ETL integrations** | Replicates into Amazon Redshift for analytics without pipelines |
| **Babelfish** (Aurora PostgreSQL) | Accepts SQL Server T-SQL and wire protocol |
| **Aurora DSQL** | A separate, distributed serverless SQL service; not the same as Aurora clusters. Out of scope here |

### 1.13 Aurora Serverless v2

Aurora Serverless v2 lets an Aurora instance scale its capacity **in place**, in fine-grained steps, while connections stay open.

- Capacity is measured in **Aurora Capacity Units (ACUs)**. One ACU is roughly 2 GiB of memory with matching CPU and networking.
- You set a **minimum and maximum ACU** per cluster. Newer engine versions support a minimum of **0 ACU with automatic pause** after a period of inactivity; check which versions support it.
- In the cluster, Serverless v2 instances use the instance class `db.serverless`. You can **mix provisioned and serverless instances** in one cluster, for example a provisioned writer and serverless readers.
- Billed per ACU-hour. Cheap for spiky or dev workloads; more expensive than a well-sized provisioned instance for a steady 24/7 load.
- Aurora Serverless **v1** is retired; any reference to "Data API only on v1" or "scaling pauses connections" is outdated.

| Workload | Better choice |
|---|---|
| Steady 70% CPU all day | Provisioned instance, Reserved Instances |
| Business hours only, idle nights | Serverless v2 with low minimum (or auto-pause) |
| Unpredictable spikes (marketing campaign) | Serverless v2, or provisioned writer plus Serverless v2 readers |
| Hundreds of tiny dev databases | Serverless v2 with auto-pause |

### 1.14 Aurora Global Database

For a database that must survive a **region** failure or serve low-latency reads worldwide:

```
   us-east-1 (primary)                              us-west-2 (secondary)
   +--------------------+   storage-level async    +---------------------+
   | Writer + replicas  | -----------------------> | Read-only replicas  |
   | cluster volume     |   typically < 1 s lag    | cluster volume      |
   +--------------------+                          +---------------------+
```

- **Replication happens at the storage layer**, using dedicated infrastructure, so the primary's performance is not affected. Typical lag is under a second.
- Several **secondary regions** are supported (check current maximum), each with up to 16 read instances (check current value).
- **RPO:** typically about 1 second. **RTO:** typically under a minute for a managed failover.
- **Switchover** (`switchover-global-cluster`): planned, no data loss; primary and secondary swap roles. Use for drills and region rotation.
- **Failover** (`failover-global-cluster --allow-data-loss`): unplanned, during a real outage; you may lose what had not replicated yet.
- **Write forwarding** lets apps in a secondary region send writes that are forwarded to the primary. Convenient, but every forwarded write pays cross-region latency.
- After failover the global writer endpoint follows the new primary (on supported versions); otherwise update DNS (Route 53 failover records, Chapter 05).

Compared with a cross-region read replica of RDS: Global Database has lower lag, faster managed failover, and supports multiple regions, but costs more and only works with Aurora. Senior [Chapter 05](../04-Senior/05-multi-region-architecture.md) and [Chapter 06](../04-Senior/06-disaster-recovery.md) build on this.

### 1.15 Performance Insights, Database Insights and Enhanced Monitoring

CloudWatch's standard RDS metrics (`CPUUtilization`, `FreeableMemory`, `DatabaseConnections`, `ReadIOPS`, `ReplicaLag`) tell you **that** the database is struggling. **Performance Insights** tells you **why**.

- **DB load** is measured in **Average Active Sessions (AAS)**: how many sessions are working or waiting at a moment. If AAS is above the vCPU count, sessions are queuing.
- Load is sliced by **wait event** (CPU, I/O, lock waits, commit), **top SQL**, **users** and **hosts**.
- Typical finding: one query with a missing index responsible for 70% of the load.
- AWS has been folding Performance Insights into **CloudWatch Database Insights** (Standard and Advanced modes). Check the current status of the Performance Insights console and its retention tiers.

**Enhanced Monitoring** is different: an agent on the DB host sends **OS-level metrics** (per-process CPU, memory, swap, file system) at intervals down to 1 second to CloudWatch Logs. It needs an IAM role (`rds-monitoring-role`).

| Tool | Granularity | Answers |
|---|---|---|
| CloudWatch RDS metrics | 1 minute | Is the DB healthy? Alarm on it |
| Enhanced Monitoring | 1-60 seconds | What is the OS doing? Which process? |
| Performance Insights / Database Insights | Per second, per query | Which SQL and which wait is causing load? |

### 1.16 Choosing a deployment

```
Need MySQL/PostgreSQL?
 ├─ No  → RDS (Oracle, SQL Server, Db2, MariaDB), Multi-AZ instance for HA
 └─ Yes
     ├─ Small, cost-sensitive, HA needed → RDS Multi-AZ instance
     ├─ Need fast failover and readable standbys on RDS → Multi-AZ DB cluster
     ├─ Many replicas, fast failover, big storage, cloning → Aurora provisioned
     ├─ Spiky or idle-heavy load → Aurora Serverless v2
     └─ Region-level DR with ~1 s RPO → Aurora Global Database
```

---

## 2. Real-world scenario

### "Kettlebell Health" and the Monday-morning slowdown

Kettlebell Health runs a fitness-booking platform: 400,000 users, a PostgreSQL 15 database on RDS `db.r6g.2xlarge`, single-AZ, 1.2 TB gp3. The app is containers on ECS plus 40 Lambda functions for notifications.

**The problems:**

- Every Monday at 07:00, bookings spike to 12x normal. Read latency jumps from 8 ms to 900 ms; the database CPU sits at 98%.
- Twice last quarter, Lambda bursts produced `FATAL: remaining connection slots are reserved` errors. The DB had 1,700 connections, most idle.
- A storage-host failure in the AZ caused a 47-minute outage: the team restored from a snapshot because there was no standby.
- An analyst needs a nightly copy in a separate "analytics" account; today someone exports CSVs by hand.
- Compliance requires recovery in another region within 1 hour if us-east-1 is unavailable, losing at most 5 minutes of data.

**Analysis with Performance Insights:** AAS peaked at 22 on an 8-vCPU instance. 61% of the load was one `SELECT ... FROM classes WHERE studio_id = ? AND starts_at > now()` query waiting on CPU: a sequential scan. Lock waits were negligible.

**The solution:**

| Problem | Fix |
|---|---|
| Sequential scan | Add index `(studio_id, starts_at)`. Load from that query dropped 95% |
| Read spikes | Migrate to Aurora PostgreSQL; writer `db.r6g.2xlarge` plus Serverless v2 readers (min 2, max 32 ACU) behind the reader endpoint |
| Connection storms from Lambda | RDS Proxy in front of the cluster; Lambdas connect to the proxy with IAM auth |
| 47-minute AZ outage | Aurora storage spans 3 AZs; one provisioned replica in another AZ at promotion tier 0 |
| Manual CSV exports | Nightly AWS Backup copy of a cluster snapshot encrypted with a CMK, shared to the analytics account |
| Regional DR, RPO 5 min, RTO 1 h | Aurora Global Database with a secondary cluster in us-west-2 (one small reader), quarterly switchover drills |

**Migration:** Aurora read replica of the RDS PostgreSQL instance (a supported migration path), let it catch up, then promote during a 10-minute window.

**Outcome:** Monday p99 read latency went from 900 ms to 35 ms. A forced failover drill completed in 24 seconds with the app seeing a handful of retried requests. The monthly bill went up by about 40%, driven mostly by the Global Database secondary, which the business approved against the compliance requirement.

**Lesson:** fix the query before you buy hardware. Then pick HA, read scaling and DR features separately, because each one costs money and solves a different problem.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

### 3.1 Inspect an existing instance's HA and backup settings

```bash
aws rds describe-db-instances --db-instance-identifier mydb \
  --query "DBInstances[0].{MultiAZ:MultiAZ,AZ:AvailabilityZone,Standby:SecondaryAvailabilityZone,Retention:BackupRetentionPeriod,LatestRestorable:LatestRestorableTime,Encrypted:StorageEncrypted,IAMAuth:IAMDatabaseAuthenticationEnabled,ResourceId:DbiResourceId}" \
  --output table
```

- `SecondaryAvailabilityZone`: where the standby lives (only present with Multi-AZ).
- `LatestRestorableTime`: the newest second you can restore to.
- `DbiResourceId`: needed for IAM auth policies.

### 3.2 Turn on Multi-AZ and force a failover

```bash
aws rds modify-db-instance --db-instance-identifier mydb \
  --multi-az --apply-immediately
```

- `--multi-az`: add a synchronous standby in another AZ.
- `--apply-immediately`: do it now rather than in the next maintenance window.

```bash
aws rds reboot-db-instance --db-instance-identifier mydb --force-failover
```

- `--force-failover`: reboot by failing over to the standby. Only valid for Multi-AZ instances. The standard way to test failover.

Watch the events:

```bash
aws rds describe-events --source-type db-instance --source-identifier mydb \
  --duration 60 --query "Events[].[Date,Message]" --output text
```

- `--duration 60`: events from the last 60 minutes.

### 3.3 Create a Multi-AZ DB cluster (RDS, not Aurora)

```bash
aws rds create-db-cluster \
  --db-cluster-identifier orders-maz \
  --engine postgres \
  --db-cluster-instance-class db.m6gd.large \
  --storage-type gp3 --allocated-storage 100 \
  --master-username dbadmin --manage-master-user-password \
  --db-subnet-group-name app-db-subnets \
  --vpc-security-group-ids sg-0db1111111111111 \
  --storage-encrypted --backup-retention-period 7
```

- `--engine postgres` with `--db-cluster-instance-class`: this combination creates a Multi-AZ DB cluster (one writer, two readers in three AZs).
- The subnet group must cover **three** AZs.
- Check `describe-orderable-db-instance-options` for supported classes; costs three instances. Not for the lab.

### 3.4 Read replicas, same region and cross-region

```bash
aws rds create-db-instance-read-replica \
  --db-instance-identifier mydb-replica-1 \
  --source-db-instance-identifier mydb \
  --db-instance-class db.t4g.micro \
  --availability-zone us-east-1b
```

- `--source-db-instance-identifier`: the primary (name in the same region).
- `--db-instance-class`: may differ from the primary, but an undersized replica lags.

Cross-region (run against the **destination** region):

```bash
aws rds create-db-instance-read-replica \
  --region us-west-2 \
  --db-instance-identifier mydb-dr \
  --source-db-instance-identifier arn:aws:rds:us-east-1:111122223333:db:mydb \
  --source-region us-east-1 \
  --kms-key-id arn:aws:kms:us-west-2:111122223333:key/abcd-... \
  --db-subnet-group-name app-db-subnets-west
```

- `--source-db-instance-identifier`: must be the full **ARN** for cross-region.
- `--source-region`: lets the CLI build the presigned request needed for encrypted cross-region copies.
- `--kms-key-id`: a key in the destination region (only if the source is encrypted).

Promote a replica:

```bash
aws rds promote-read-replica --db-instance-identifier mydb-replica-1 \
  --backup-retention-period 7
```

### 3.5 Point-in-time restore

```bash
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier mydb \
  --target-db-instance-identifier mydb-restored-1401 \
  --restore-time 2026-12-10T14:01:00Z \
  --db-subnet-group-name app-db-subnets \
  --vpc-security-group-ids sg-0db1111111111111 \
  --no-publicly-accessible
```

- `--restore-time`: UTC, ISO 8601. Alternative: `--use-latest-restorable-time`.
- The new instance does **not** inherit security groups from the source unless you pass them.

For Aurora:

```bash
aws rds restore-db-cluster-to-point-in-time \
  --source-db-cluster-identifier kh-aurora \
  --db-cluster-identifier kh-aurora-restored \
  --restore-to-time 2026-12-10T14:01:00Z
```

Aurora restores only the **cluster** (storage); you must then add an instance with `create-db-instance --db-cluster-identifier`.

### 3.6 Snapshots: copy, encrypt, share

```bash
aws rds create-db-snapshot --db-instance-identifier mydb \
  --db-snapshot-identifier mydb-2026-12-10

aws rds copy-db-snapshot \
  --source-db-snapshot-identifier mydb-2026-12-10 \
  --target-db-snapshot-identifier mydb-2026-12-10-cmk \
  --kms-key-id alias/rds-shared
```

- Copying with `--kms-key-id` re-encrypts (or encrypts an unencrypted snapshot). This is how you encrypt an existing database.

```bash
aws rds modify-db-snapshot-attribute \
  --db-snapshot-identifier mydb-2026-12-10-cmk \
  --attribute-name restore \
  --values-to-add 444455556666
```

- `--attribute-name restore`: the only attribute; controls who can restore.
- `--values-to-add`: account IDs (or `all` for public, never for real data).

Cross-region copy (run in the destination region):

```bash
aws rds copy-db-snapshot --region us-west-2 \
  --source-db-snapshot-identifier arn:aws:rds:us-east-1:111122223333:snapshot:mydb-2026-12-10-cmk \
  --target-db-snapshot-identifier mydb-2026-12-10-west \
  --kms-key-id alias/rds-west --source-region us-east-1
```

Cluster equivalents: `create-db-cluster-snapshot`, `copy-db-cluster-snapshot`, `modify-db-cluster-snapshot-attribute`.

### 3.7 Aurora Serverless v2 cluster

```bash
aws rds create-db-cluster \
  --db-cluster-identifier lab06-aurora \
  --engine aurora-postgresql \
  --master-username dbadmin --manage-master-user-password \
  --db-subnet-group-name lab06-subnets \
  --vpc-security-group-ids $DB_SG \
  --serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=2 \
  --storage-encrypted \
  --enable-iam-database-authentication \
  --backup-retention-period 1
```

| Flag | Meaning |
|---|---|
| `--engine aurora-postgresql` | Aurora PostgreSQL (or `aurora-mysql`); default version if `--engine-version` omitted |
| `--serverless-v2-scaling-configuration` | ACU range for every `db.serverless` instance in the cluster |
| `--enable-iam-database-authentication` | Allow IAM tokens instead of passwords |
| `--storage-encrypted` | KMS encryption with `aws/rds` unless `--kms-key-id` is given |

The cluster has no compute yet. Add a writer and a reader:

```bash
aws rds create-db-instance --db-instance-identifier lab06-writer \
  --db-cluster-identifier lab06-aurora --engine aurora-postgresql \
  --db-instance-class db.serverless --promotion-tier 0

aws rds create-db-instance --db-instance-identifier lab06-reader \
  --db-cluster-identifier lab06-aurora --engine aurora-postgresql \
  --db-instance-class db.serverless --promotion-tier 1 \
  --availability-zone us-east-1b
```

- `--promotion-tier`: failover priority, 0 (highest) to 15.

### 3.8 Aurora endpoints, roles and failover

```bash
aws rds describe-db-clusters --db-cluster-identifier lab06-aurora \
  --query "DBClusters[0].{Writer:Endpoint,Reader:ReaderEndpoint,Members:DBClusterMembers[].[DBInstanceIdentifier,IsClusterWriter]}"
```

```bash
aws rds failover-db-cluster --db-cluster-identifier lab06-aurora \
  --target-db-instance-identifier lab06-reader
```

- `--target-db-instance-identifier`: optional; the replica to promote.

Global Database (for reference; it costs money in two regions):

```bash
aws rds create-global-cluster --global-cluster-identifier kh-global \
  --source-db-cluster-identifier arn:aws:rds:us-east-1:111122223333:cluster:kh-aurora

aws rds create-db-cluster --region us-west-2 \
  --db-cluster-identifier kh-aurora-west \
  --engine aurora-postgresql --engine-version 16.4 \
  --global-cluster-identifier kh-global \
  --db-subnet-group-name app-db-subnets-west \
  --kms-key-id alias/rds-west

aws rds switchover-global-cluster --global-cluster-identifier kh-global \
  --target-db-cluster-identifier arn:aws:rds:us-west-2:111122223333:cluster:kh-aurora-west
```

- The secondary cluster's `--engine-version` must match the primary's (16.4 is an example; use yours).
- Use `failover-global-cluster ... --allow-data-loss` only in a real regional outage.

### 3.9 IAM database authentication

```bash
TOKEN=$(aws rds generate-db-auth-token \
  --hostname lab06-aurora.cluster-abc123.us-east-1.rds.amazonaws.com \
  --port 5432 --username app_iam --region us-east-1)

PGPASSWORD="$TOKEN" psql "host=lab06-aurora.cluster-abc123.us-east-1.rds.amazonaws.com port=5432 dbname=postgres user=app_iam sslmode=require"
```

- `generate-db-auth-token` signs locally with your current credentials; it does not call AWS and succeeds even if the user does not exist. The **connection** is what checks permissions.

### 3.10 RDS Proxy

```bash
aws rds create-db-proxy \
  --db-proxy-name kh-proxy \
  --engine-family POSTGRESQL \
  --auth '[{"AuthScheme":"SECRETS","SecretArn":"arn:aws:secretsmanager:us-east-1:111122223333:secret:rds!cluster-abc","IAMAuth":"REQUIRED"}]' \
  --role-arn arn:aws:iam::111122223333:role/rds-proxy-secrets \
  --vpc-subnet-ids subnet-aaa subnet-bbb \
  --vpc-security-group-ids sg-0proxy111111111 \
  --require-tls

aws rds register-db-proxy-targets --db-proxy-name kh-proxy \
  --db-cluster-identifier kh-aurora
```

| Flag | Meaning |
|---|---|
| `--engine-family` | `MYSQL`, `POSTGRESQL` or `SQLSERVER` |
| `--auth` | Which secret holds DB credentials; `IAMAuth=REQUIRED` forces clients to use IAM tokens |
| `--role-arn` | Role the proxy assumes to read the secret (needs `secretsmanager:GetSecretValue`, and `kms:Decrypt` if a CMK) |
| `--require-tls` | Reject non-TLS client connections |

### 3.11 Performance Insights and Enhanced Monitoring

```bash
aws rds modify-db-instance --db-instance-identifier mydb \
  --enable-performance-insights \
  --performance-insights-retention-period 7 \
  --monitoring-interval 60 \
  --monitoring-role-arn arn:aws:iam::111122223333:role/rds-monitoring-role \
  --apply-immediately
```

- `--performance-insights-retention-period 7`: the free retention tier (check current).
- `--monitoring-interval`: Enhanced Monitoring period in seconds (0, 1, 5, 10, 15, 30, 60).

Query DB load by top SQL from the CLI:

```bash
aws pi get-resource-metrics --service-type RDS \
  --identifier db-ABCDEFGHIJKLMNOP1234567890 \
  --metric-queries '[{"Metric":"db.load.avg","GroupBy":{"Group":"db.sql","Limit":5}}]' \
  --start-time $(date -u -d '-1 hour' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period-in-seconds 300
```

- `--identifier`: the `DbiResourceId`, not the name.

### 3.12 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws rds modify-db-instance --multi-az` | Convert to Multi-AZ instance |
| `aws rds reboot-db-instance --force-failover` | Test Multi-AZ failover |
| `aws rds describe-events` | See failover and maintenance events |
| `aws rds create-db-cluster` (non-Aurora engine + instance class) | Multi-AZ DB cluster |
| `aws rds create-db-instance-read-replica` | Same- or cross-region read replica |
| `aws rds promote-read-replica` | Make a replica standalone |
| `aws rds restore-db-instance-to-point-in-time` | PITR to a new instance |
| `aws rds restore-db-cluster-to-point-in-time` | PITR for Aurora |
| `aws rds create-db-snapshot` / `copy-db-snapshot` | Manual snapshot, copy, encrypt, cross-region |
| `aws rds modify-db-snapshot-attribute` | Share a snapshot with accounts |
| `aws rds create-db-cluster` + `create-db-instance --db-cluster-identifier` | Aurora cluster and its instances |
| `aws rds failover-db-cluster` | Aurora or Multi-AZ cluster failover |
| `aws rds create-global-cluster` / `switchover-global-cluster` / `failover-global-cluster` | Aurora Global Database |
| `aws rds generate-db-auth-token` | IAM DB auth token |
| `aws rds create-db-proxy` / `register-db-proxy-targets` | RDS Proxy |
| `aws pi get-resource-metrics` | Performance Insights data |

---

## 4. Hands-on lab

**Goal:** build an Aurora PostgreSQL Serverless v2 cluster with a writer and a reader, watch a failover change DNS, check PITR boundaries, take and share-prepare a snapshot, and generate an IAM auth token.

**Cost warning:** Aurora is **not** Free Tier. Two Serverless v2 instances at 0.5 ACU each cost money every hour they exist, plus storage and I/O. Finish within 2 hours and run the cleanup. Check current Aurora Serverless v2 pricing before you start.

1. Set up variables, a security group and a DB subnet group in the default VPC:

   ```bash
   export AWS_REGION=us-east-1
   VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query "Vpcs[0].VpcId" --output text)
   DB_SG=$(aws ec2 create-security-group --group-name lab06-db \
     --description "Lab 06 Aurora, no inbound" --vpc-id $VPC_ID --query GroupId --output text)
   SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
     --query "Subnets[?AvailabilityZone=='us-east-1a' || AvailabilityZone=='us-east-1b' || AvailabilityZone=='us-east-1c'].SubnetId" --output text)
   aws rds create-db-subnet-group --db-subnet-group-name lab06-subnets \
     --db-subnet-group-description "Lab 06" --subnet-ids $SUBNETS
   ```

   The security group has no inbound rules: nothing can connect, which is fine because this lab inspects behavior through the API and DNS.

2. Create the cluster and both instances (section 3.7). Wait:

   ```bash
   aws rds wait db-instance-available --db-instance-identifier lab06-writer
   aws rds wait db-instance-available --db-instance-identifier lab06-reader
   ```

3. Record the endpoints and who is writer (section 3.8 `describe-db-clusters`). Resolve both endpoints:

   ```bash
   W=$(aws rds describe-db-clusters --db-cluster-identifier lab06-aurora --query "DBClusters[0].Endpoint" --output text)
   R=$(aws rds describe-db-clusters --db-cluster-identifier lab06-aurora --query "DBClusters[0].ReaderEndpoint" --output text)
   dig +short $W; dig +short $R
   ```

   Both names resolve publicly to **private** IPs; the CNAME chain shows which instance each points to.

4. Fail over to the reader (section 3.8 `failover-db-cluster`). Every 5 seconds, rerun `dig +short $W` and the `describe-db-clusters` query. Note how long until `IsClusterWriter` flips and the writer endpoint resolves to the other instance's IP.
5. Check recent events:

   ```bash
   aws rds describe-events --source-type db-cluster --source-identifier lab06-aurora --duration 30 \
     --query "Events[].[Date,Message]" --output text
   ```

6. Check the PITR window:

   ```bash
   aws rds describe-db-clusters --db-cluster-identifier lab06-aurora \
     --query "DBClusters[0].{Earliest:EarliestRestorableTime,Latest:LatestRestorableTime}"
   ```

7. Take a manual cluster snapshot and check its encryption key:

   ```bash
   aws rds create-db-cluster-snapshot --db-cluster-identifier lab06-aurora \
     --db-cluster-snapshot-identifier lab06-snap-1
   aws rds wait db-cluster-snapshot-available --db-cluster-snapshot-identifier lab06-snap-1
   aws rds describe-db-cluster-snapshots --db-cluster-snapshot-identifier lab06-snap-1 \
     --query "DBClusterSnapshots[0].{Encrypted:StorageEncrypted,Key:KmsKeyId}"
   ```

   The key is the `aws/rds` managed key. Explain in one sentence why you could not share this snapshot with another account as-is.

8. Generate an IAM auth token for the writer endpoint (section 3.9, first command only). Look at the token: it is a presigned URL query string. Note it would only work for a DB user granted `rds_iam` and a caller allowed `rds-db:connect`.
9. Optional (extra cost of an EC2 instance): launch a `t3.micro` with Session Manager as in Foundation Chapter 13, allow 5432 from its security group, connect with `psql` using the managed secret, run `CREATE USER app_iam; GRANT rds_iam TO app_iam;`, then connect with the token.

## 5. Cleanup

Aurora keeps billing for instances and storage until the cluster is gone. Delete in this order:

```bash
aws rds delete-db-instance --db-instance-identifier lab06-reader
aws rds delete-db-instance --db-instance-identifier lab06-writer
aws rds wait db-instance-deleted --db-instance-identifier lab06-reader
aws rds wait db-instance-deleted --db-instance-identifier lab06-writer

aws rds delete-db-cluster --db-cluster-identifier lab06-aurora \
  --skip-final-snapshot --delete-automated-backups
aws rds wait db-cluster-deleted --db-cluster-identifier lab06-aurora

aws rds delete-db-cluster-snapshot --db-cluster-snapshot-identifier lab06-snap-1

aws rds delete-db-subnet-group --db-subnet-group-name lab06-subnets
aws ec2 delete-security-group --group-id $DB_SG
```

If you did step 9, terminate the EC2 instance and delete its security group and IAM role first (Foundation Chapter 13 cleanup). Verify nothing is left:

```bash
aws rds describe-db-clusters --query "DBClusters[].DBClusterIdentifier"
aws rds describe-db-cluster-snapshots --snapshot-type manual --query "DBClusterSnapshots[].DBClusterSnapshotIdentifier"
```

## 6. Common mistakes

- **Treating a read replica as HA.** It is asynchronous and promotion is manual. Use Multi-AZ (or Aurora with a replica) for HA.
- **Expecting to read from a Multi-AZ instance standby.** You can't. Use a Multi-AZ DB cluster or Aurora if you want readable standbys.
- **Hard-coding IPs or caching DNS forever.** Failover changes the IP; the app keeps talking to the dead host.
- **Running Aurora with only a writer in production.** Failover then means creating a new instance: minutes, not seconds.
- **Forgetting that restores create a new instance** with default security groups and parameter groups.
- **Encrypting with `aws/rds` and later needing cross-account sharing.** Plan for a CMK from day one.
- **Assuming RDS Proxy fixes slow queries.** It fixes connection management, not query plans. Use Performance Insights.
- **Putting the wrong ID in IAM auth policies.** The ARN uses the `DbiResourceId` (or cluster resource ID), not the instance name.
- **Leaving Global Database secondaries and Serverless v2 minimums running in test accounts.** They bill around the clock.

## 7. Review questions

1. What is the difference between a Multi-AZ DB instance and a Multi-AZ DB cluster in terms of readability and failover time?
2. Why does an application sometimes stay broken after an RDS failover completed successfully?
3. A developer ran a bad `UPDATE` at 10:15 UTC. Retention is 7 days. What do you do, and what is the result?
4. *Scenario:* A company must share a nightly copy of an encrypted RDS database with an auditing account. The snapshot uses the default `aws/rds` key and sharing fails. What steps fix it?
5. *Scenario:* A serverless API built on Lambda occasionally fails with "too many connections" to an Aurora MySQL cluster during traffic spikes. The DB CPU is low. What is the most operationally efficient fix?
6. *Scenario:* A global application needs reads in Europe with sub-second replication lag and the ability to recover writes in another region within one minute if the primary region fails. Which service fits best?
7. How many copies of data does Aurora keep, and what are its write and read quorums?
8. Performance Insights shows AAS of 14 on a 4-vCPU instance, mostly `CPU` wait from one SQL statement. What is your first action?

<details>
<summary>Answers</summary>

1. A Multi-AZ DB instance has one synchronous standby that cannot serve reads; failover is typically 60-120 seconds. A Multi-AZ DB cluster has two readable standbys in different AZs with semi-synchronous replication; failover is typically under about 35 seconds.
2. The app or its runtime cached the old IP address (for example JVM DNS caching), or it doesn't retry dropped connections. The endpoint moved, but the app still connects to the old host.
3. Run `restore-db-instance-to-point-in-time` with `--restore-time` just before 10:15 (for example 10:14:00Z). You get a **new** instance; either point the app at it, or extract the correct rows from it and repair the original.
4. Copy the snapshot with a customer managed KMS key, grant the auditing account use of that key in the key policy, share the copied snapshot with `modify-db-snapshot-attribute --attribute-name restore`, and have the auditing account copy it with its own key.
5. Put RDS Proxy in front of the cluster and have the Lambda functions connect to the proxy endpoint (ideally with IAM auth). It pools and multiplexes connections.
6. Aurora Global Database with a secondary region in Europe: storage-based replication typically under 1 second, and managed failover in about a minute.
7. Six copies across three AZs; write quorum 4 of 6, read quorum 3 of 6.
8. Tune that SQL statement (check its plan, add the missing index or rewrite it). Scaling up or adding replicas is a later step if load is still too high.

</details>

## Key takeaways

- **Multi-AZ is for availability, read replicas are for scaling, cross-region copies are for DR.** Pick each deliberately.
- Failover is a DNS change: use endpoints, keep DNS caches short, retry, or use RDS Proxy.
- Restores always create a new database; snapshots outlive instances; encryption is chosen at creation.
- Use a CMK if snapshots will ever leave the account.
- RDS Proxy solves connection storms, IAM auth removes passwords, Performance Insights finds the guilty query.
- Aurora separates compute from a six-way replicated storage layer, which gives fast failover, cheap replicas, cloning and Global Database.

**Previous:** [Chapter 05 · Route 53 and DNS Routing](05-route53-and-dns-routing.md) · **Next:** [Chapter 07 · DynamoDB](07-dynamodb.md)
