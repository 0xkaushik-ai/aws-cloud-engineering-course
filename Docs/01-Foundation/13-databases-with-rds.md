# Chapter 13 · Databases with RDS

> **Level:** Foundation · **Time:** ~2.5 hours · **Prerequisites:** Chapters 07, 08 and 12
> **Exam relevance:** Cloud Practitioner, Domain 3 (Cloud Technology and Services) and Domain 2 (shared responsibility for managed services)

## Learning objectives

By the end of this chapter you can:

- Explain the difference between relational and NoSQL databases, and name the AWS service for each.
- Compare running a database yourself on EC2 with using Amazon RDS.
- Name the RDS engines, instance class families and storage types.
- Create a DB subnet group, a parameter group and an RDS instance from the CLI.
- Explain automated backups, point-in-time recovery, manual snapshots and Multi-AZ.
- Keep a database private and reach it only from an EC2 instance via a security group reference.
- Let RDS manage the master password in AWS Secrets Manager.

---

## 1. Theory

### 1.1 Relational vs NoSQL

| | Relational (SQL) | NoSQL |
|---|---|---|
| Data model | Tables with rows and columns, fixed schema | Key-value, document, wide-column, graph |
| Relationships | Joins across tables, foreign keys | Usually denormalized; data that's read together is stored together |
| Transactions | Full ACID across many rows and tables | Varies; often per item, some support multi-item transactions |
| Query language | SQL | Service-specific APIs (some offer SQL-like languages) |
| Scaling | Mostly vertical (bigger instance) plus read replicas | Horizontal, partitioned across many nodes |
| Good for | Orders, accounts, inventory, anything with relations and integrity rules | Very high scale, simple access patterns, flexible schemas, session data |
| AWS services | **RDS**, **Aurora** | **DynamoDB** (key-value/document), DocumentDB, Keyspaces, Neptune (graph), ElastiCache (in-memory) |

**Analogy:** a relational database is a set of spreadsheets linked by ID columns with strict rules about what each column may contain. A key-value store is a huge coat check: hand in a ticket (key), get back exactly one coat (item), extremely fast, but you can't ask "show me all blue coats" efficiently unless you planned for that question.

This chapter covers RDS. DynamoDB is Associate level, Chapter 07.

### 1.2 Self-managed on EC2 vs managed RDS

You can install MySQL on an EC2 instance yourself. Many companies did exactly that for years. RDS takes most of the undifferentiated work away.

| Task | MySQL on EC2 | Amazon RDS |
|---|---|---|
| Hardware, power, network | AWS | AWS |
| OS installation and patching | **You** | AWS |
| Database software install and minor version patches | **You** | AWS (in your maintenance window) |
| Backups and point-in-time recovery | **You** (scripts, cron, testing restores) | AWS, automatic |
| High availability and failover | **You** (replication, monitoring, failover scripts) | One flag: Multi-AZ |
| Storage growth | **You** (resize EBS, extend filesystem) | Storage autoscaling |
| Monitoring | **You** install agents | CloudWatch metrics built in, Performance Insights |
| Schema design, queries, indexes | **You** | **You** |
| Who can connect (network, users, passwords) | **You** | **You** |
| OS-level access (SSH) | Yes | No |

**When EC2 still makes sense:** you need an engine or version RDS doesn't support, OS-level access, or very specific tuning. (**RDS Custom** for Oracle and SQL Server is a middle ground with OS access.) For everything else, RDS wins on total cost once you count engineer time.

### 1.3 Supported engines

| Engine | Notes |
|---|---|
| **MySQL** | The most common open-source choice. Free Tier eligible. |
| **PostgreSQL** | Feature-rich open source, strong with JSON and extensions. Free Tier eligible. |
| **MariaDB** | Community fork of MySQL. Free Tier eligible. |
| **Oracle** | Commercial; license included (some editions) or bring your own license. |
| **Microsoft SQL Server** | Commercial; Express, Web, Standard, Enterprise editions. |
| **IBM Db2** | Commercial; bring your own license or via AWS Marketplace. |
| **Amazon Aurora** | AWS-built engine compatible with MySQL or PostgreSQL; distributed storage, faster failover. Associate level, Chapter 06. |

Each engine has **major versions** (e.g. MySQL 8.0, 8.4; PostgreSQL 16, 17). AWS publishes an end-of-standard-support date for each. If you keep running a major version past that date, RDS enrolls it in **RDS Extended Support**, which is billed per vCPU-hour and can cost more than the instance itself. Always create new databases on a current major version.

### 1.4 Instance classes

RDS instance classes look like EC2 types with a `db.` prefix.

| Family | Examples | Use |
|---|---|---|
| **Burstable** | `db.t3.micro`, `db.t4g.micro`, `db.t4g.medium` | Dev, test, small apps; earns CPU credits when idle. Micro sizes are Free Tier eligible. |
| **General purpose** | `db.m6g.large`, `db.m7g.xlarge`, `db.m6i.large` | Balanced production workloads |
| **Memory optimized** | `db.r6g.large`, `db.r7g.2xlarge`, `db.x2g` | Large working sets, many connections, heavy caching |

The `g` suffix means AWS Graviton (ARM) processors, typically 10-20% cheaper for the same performance. You can change the class later with a short outage (or a failover, on Multi-AZ).

### 1.5 Storage

| Type | Characteristics |
|---|---|
| **gp3** (General Purpose SSD) | Default choice. Baseline 3,000 IOPS and 125 MiB/s for volumes under 400 GiB (MySQL/PostgreSQL/MariaDB); more can be provisioned above that size. |
| **gp2** (General Purpose SSD, older) | IOPS scale with size (3 IOPS per GiB). Still common in older setups. |
| **io1 / io2** (Provisioned IOPS SSD) | Consistent, high IOPS for heavy production databases. More expensive. |
| **Magnetic** | Legacy; don't use for new databases. |

- Minimum size is **20 GiB** for MySQL, MariaDB and PostgreSQL on gp2/gp3.
- **Storage autoscaling** (`--max-allocated-storage`) grows the volume automatically when free space runs low.
- Storage can grow but **can never shrink**. Start small.
- Encryption at rest with KMS is set **at creation** and can't be turned on later for an existing instance (you'd restore an encrypted copy of a snapshot instead).

### 1.6 DB subnet groups

A **DB subnet group** is a named list of subnets in **at least two Availability Zones** that tells RDS where it may place the database. Even a single-AZ instance needs one, so it can be moved or given a standby later. For production, use **private** subnets. In this level's labs we use the default VPC's subnets and keep the instance private with `--no-publicly-accessible` and security groups.

### 1.7 Parameter groups and option groups

- A **DB parameter group** holds engine settings (`max_connections`, `time_zone`, `slow_query_log`...). Every instance uses one.
- The **default parameter group** can't be edited. To change any setting, create your own group for the matching **family** (e.g. `mysql8.4`, `postgres17`) and attach it.
- **Dynamic** parameters apply immediately; **static** parameters apply only after a reboot (the instance shows `pending-reboot`).
- An **option group** adds engine features such as Oracle TDE or SQL Server native backup. MySQL and PostgreSQL rarely need one.

### 1.8 Backups, snapshots and point-in-time recovery

| | Automated backups | Manual snapshots |
|---|---|---|
| Created by | RDS, daily in your backup window, plus transaction logs every ~5 minutes | You, on demand |
| Retention | 0-35 days (0 disables them; not recommended) | Until **you** delete them, even after the instance is gone |
| Point-in-time restore | Yes, to any second within the retention period (up to the last ~5 minutes) | No, restores to the moment of the snapshot |
| Typical use | Recovering from "someone ran `DELETE` without `WHERE` at 14:02" | Before risky changes, long-term archive, copying to another region or account |

**Restoring always creates a new DB instance** with a new endpoint. You never restore "in place". Your application must be pointed at the new endpoint (or you rename instances).

Backup storage up to the size of your provisioned database storage is free per region. When you delete an instance, RDS offers to take a **final snapshot**; in production, always say yes.

### 1.9 Multi-AZ (introduction)

```
         us-east-1a                         us-east-1b
   ┌────────────────────┐            ┌────────────────────┐
   │  Primary DB        │  synchronous │  Standby DB        │
   │  (reads + writes)  │ ──────────►  │  (not readable)    │
   └────────────────────┘ replication └────────────────────┘
            ▲
            │  mydb.abc123.us-east-1.rds.amazonaws.com  (DNS name moves on failover)
       Application
```

- **Multi-AZ DB instance:** a synchronous standby in another AZ. If the primary or its AZ fails, RDS flips the DNS endpoint to the standby, usually in 60-120 seconds. No data loss for committed transactions. The standby serves no traffic.
- **Multi-AZ DB cluster** (MySQL and PostgreSQL): one writer and two *readable* standbys in three AZs, with faster failover.
- Cost: roughly double a single-AZ instance. Not Free Tier.
- **Multi-AZ is for availability; read replicas are for read scaling.** Read replicas use asynchronous replication and have their own endpoints. Both are covered in Associate Chapter 06.

### 1.10 Never make a database publicly accessible

`PubliclyAccessible=true` gives the instance a public DNS resolution and IP. Combined with a loose security group, your database is on the internet, and bots will start guessing passwords within minutes.

The secure pattern:

1. `--no-publicly-accessible`.
2. A dedicated security group (`sg-db`) that allows the engine port **only from the application's security group** (Chapter 12, SG references).
3. Admin access via an EC2 instance in the same VPC reached with Session Manager, or via a Session Manager port-forwarding tunnel. Never by opening 3306 to your home IP "just for now".

### 1.11 Master password in Secrets Manager

When you create an instance you set a master user. Instead of choosing a password and putting it in a script, use `--manage-master-user-password`:

- RDS generates a strong password and stores it in **AWS Secrets Manager** as a secret named `rds!db-<id>`.
- The secret is **rotated automatically every 7 days** by default.
- Applications read it with `secretsmanager:GetSecretValue`, controlled by IAM, so the password never appears in code, shell history or CloudFormation templates.
- Cost: $0.40 per secret per month plus API calls (new accounts get a 30-day Secrets Manager trial).

The secret value is JSON: `{"username":"admin","password":"..."}`.

### 1.12 Shared responsibility for RDS

| AWS | You |
|---|---|
| Hardware, OS, engine installation and patching | Choosing maintenance and backup windows |
| Automated backups and failover mechanics | Turning on Multi-AZ, backups, encryption |
| Storage durability | Network exposure: subnets, `PubliclyAccessible`, security groups |
| | Database users, grants and passwords |
| | Schema, queries, indexes, and the data itself |

---

## 2. Real-world scenario

### "LedgerLeaf" and the 3 a.m. database

**The company:** LedgerLeaf sells bookkeeping software to 1,200 small businesses. Its PostgreSQL database (180 GB) runs on a single `m5.xlarge` EC2 instance that one engineer, Priya, set up three years ago.

**The problem:**

- Backups are a nightly `pg_dump` cron job to S3. Nobody has tested a restore. The worst-case data loss is 24 hours.
- In April the EBS volume filled up at 3 a.m.; the site was down for 2 hours until Priya woke up and resized it.
- The OS hasn't been patched in 14 months because "touching it is scary".
- The database password is in a config file committed to Git.
- Priya spends about 30% of her time on database operations.

**The solution:**

| Problem | RDS feature |
|---|---|
| Untested daily backups, 24 h data loss | Automated backups, 14-day retention, point-in-time recovery to ~5 minutes |
| Disk full at 3 a.m. | gp3 storage with storage autoscaling (`--max-allocated-storage 500`) |
| Unpatched OS and engine | AWS patches during a Sunday 04:00 maintenance window |
| Single server, single AZ | Multi-AZ: automatic failover in about a minute |
| Password in Git | `--manage-master-user-password`; app reads it from Secrets Manager via its IAM role |
| DB reachable from the office IP range | `--no-publicly-accessible`; `sg-db` allows 5432 only from `sg-app` |

**Migration:** a `pg_dump`/`pg_restore` during a 1-hour Saturday window (larger databases would use AWS DMS, Senior level).

**Outcome:** the RDS bill (`db.m6g.xlarge` Multi-AZ, 200 GB gp3) is about 2.3 times the old EC2 bill, but it replaces most of the database work that took 30% of an engineer's time, and quarterly restore drills now take 20 minutes.

**Lesson:** compare *total* cost, not instance price. Managed services cost more per hour and less per incident.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

### 3.1 Discover engines and versions

```bash
aws rds describe-db-engine-versions --engine mysql --default-only \
  --query "DBEngineVersions[0].{Version:EngineVersion,Family:DBParameterGroupFamily}" \
  --output table
```

- `--engine mysql`: also `postgres`, `mariadb`, `oracle-ee`, `sqlserver-ex`, `aurora-mysql`...
- `--default-only`: return only the version RDS uses when you don't specify one.
- The `Family` value is what you need for a parameter group.

```bash
aws rds describe-orderable-db-instance-options --engine mysql \
  --db-instance-class db.t4g.micro \
  --query "OrderableDBInstanceOptions[].EngineVersion" --output text | head
```

Checks that a class is available for an engine in this region.

### 3.2 Security group for the database

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query "Vpcs[0].VpcId" --output text)

APP_SG=$(aws ec2 create-security-group --group-name lab13-app \
  --description "App servers" --vpc-id $VPC_ID --query GroupId --output text)

DB_SG=$(aws ec2 create-security-group --group-name lab13-db \
  --description "MySQL from app servers only" --vpc-id $VPC_ID --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 3306 --source-group $APP_SG
```

The app SG has no inbound rules at all: we'll reach the instance with Session Manager.

### 3.3 DB subnet group

```bash
SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
  --query "Subnets[?AvailabilityZone=='us-east-1a' || AvailabilityZone=='us-east-1b'].SubnetId" \
  --output text)

aws rds create-db-subnet-group \
  --db-subnet-group-name lab13-subnets \
  --db-subnet-group-description "Lab 13 subnets in two AZs" \
  --subnet-ids $SUBNETS
```

- `--subnet-ids`: space-separated list covering at least two AZs.

### 3.4 Parameter group

```bash
FAMILY=$(aws rds describe-db-engine-versions --engine mysql --default-only \
  --query "DBEngineVersions[0].DBParameterGroupFamily" --output text)

aws rds create-db-parameter-group \
  --db-parameter-group-name lab13-mysql \
  --db-parameter-group-family $FAMILY \
  --description "Lab 13 custom MySQL settings"

aws rds modify-db-parameter-group --db-parameter-group-name lab13-mysql \
  --parameters "ParameterName=slow_query_log,ParameterValue=1,ApplyMethod=immediate" \
               "ParameterName=long_query_time,ParameterValue=2,ApplyMethod=immediate"
```

- `ApplyMethod=immediate` works for dynamic parameters; static ones need `pending-reboot`.

### 3.5 Create the DB instance

```bash
aws rds create-db-instance \
  --db-instance-identifier lab13-mysql \
  --engine mysql \
  --db-instance-class db.t4g.micro \
  --allocated-storage 20 \
  --max-allocated-storage 30 \
  --storage-type gp3 \
  --storage-encrypted \
  --master-username admin \
  --manage-master-user-password \
  --db-name appdb \
  --db-subnet-group-name lab13-subnets \
  --vpc-security-group-ids $DB_SG \
  --db-parameter-group-name lab13-mysql \
  --no-publicly-accessible \
  --no-multi-az \
  --backup-retention-period 1 \
  --tags Key=Project,Value=lab13
```

| Flag | Meaning |
|---|---|
| `--db-instance-identifier` | Name of the instance; becomes part of the endpoint |
| `--engine mysql` | Engine; no `--engine-version` means the current default |
| `--db-instance-class db.t4g.micro` | Free Tier eligible burstable class (`db.t3.micro` also qualifies) |
| `--allocated-storage 20` / `--storage-type gp3` | 20 GiB of gp3, the minimum |
| `--max-allocated-storage 30` | Turns on storage autoscaling up to 30 GiB |
| `--storage-encrypted` | Encrypt at rest with the AWS managed KMS key |
| `--master-username admin` | Admin user name |
| `--manage-master-user-password` | RDS generates the password and stores it in Secrets Manager |
| `--db-name appdb` | Creates an initial database inside the instance |
| `--db-subnet-group-name` / `--vpc-security-group-ids` | Where it lives and which firewall applies |
| `--no-publicly-accessible` | No public IP. **Always**, unless you have a very good reason |
| `--no-multi-az` | Single AZ (Free Tier); `--multi-az` for production |
| `--backup-retention-period 1` | Keep automated backups for 1 day (use 7-35 in production) |

Creation takes 5-15 minutes. Wait for it:

```bash
aws rds wait db-instance-available --db-instance-identifier lab13-mysql
```

### 3.6 Get the endpoint and the secret

```bash
aws rds describe-db-instances --db-instance-identifier lab13-mysql \
  --query "DBInstances[0].{Status:DBInstanceStatus,Endpoint:Endpoint.Address,Port:Endpoint.Port,Public:PubliclyAccessible,Secret:MasterUserSecret.SecretArn}" \
  --output table
```

```
------------------------------------------------------------------------------------------
|                                   DescribeDBInstances                                  |
+-------------------------------------------------------------+------+-------+-----------+
|                          Endpoint                           | Port | Public|  Status   |
+-------------------------------------------------------------+------+-------+-----------+
|  lab13-mysql.c1a2b3c4d5e6.us-east-1.rds.amazonaws.com       | 3306 | False | available |
+-------------------------------------------------------------+------+-------+-----------+
```

```bash
SECRET_ARN=$(aws rds describe-db-instances --db-instance-identifier lab13-mysql \
  --query "DBInstances[0].MasterUserSecret.SecretArn" --output text)

aws secretsmanager get-secret-value --secret-id $SECRET_ARN \
  --query SecretString --output text
```

```json
{"username":"admin","password":"q8#Zr...generated..."}
```

### 3.7 Connect from EC2

On an Amazon Linux 2023 instance in `lab13-app` (connected via Session Manager):

```bash
sudo dnf install -y mariadb105          # MySQL-compatible client
mysql -h lab13-mysql.c1a2b3c4d5e6.us-east-1.rds.amazonaws.com -P 3306 -u admin -p appdb
```

- `-h`: the endpoint; `-P`: port; `-u`: user; `-p`: prompt for the password; last argument: database.

For PostgreSQL:

```bash
sudo dnf install -y postgresql16
psql "host=<endpoint> port=5432 user=postgres dbname=postgres sslmode=require"
```

### 3.8 Snapshots and restore

```bash
aws rds create-db-snapshot --db-instance-identifier lab13-mysql \
  --db-snapshot-identifier lab13-before-change
aws rds wait db-snapshot-available --db-snapshot-identifier lab13-before-change

aws rds describe-db-snapshots --db-instance-identifier lab13-mysql \
  --query "DBSnapshots[].{Id:DBSnapshotIdentifier,Type:SnapshotType,Created:SnapshotCreateTime}" \
  --output table

aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier lab13-mysql \
  --target-db-instance-identifier lab13-mysql-restored \
  --use-latest-restorable-time \
  --db-subnet-group-name lab13-subnets --vpc-security-group-ids $DB_SG \
  --no-publicly-accessible
```

- `restore-db-instance-to-point-in-time`: uses automated backups; `--restore-time 2026-12-10T14:01:00Z` picks an exact moment instead of `--use-latest-restorable-time`.
- `restore-db-instance-from-db-snapshot --db-snapshot-identifier ...` restores a manual snapshot.

### 3.9 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws rds describe-db-engine-versions` | Engines, versions and parameter group families |
| `aws rds create-db-subnet-group` / `delete-db-subnet-group` | Where RDS may place instances |
| `aws rds create-db-parameter-group` / `modify-db-parameter-group` | Custom engine settings |
| `aws rds create-db-instance` | Create a database |
| `aws rds wait db-instance-available` | Block until the instance is ready |
| `aws rds describe-db-instances` | Status, endpoint, secret ARN |
| `aws rds modify-db-instance` | Change class, storage, backups, Multi-AZ |
| `aws secretsmanager get-secret-value` | Read the managed master password |
| `aws rds create-db-snapshot` / `describe-db-snapshots` / `delete-db-snapshot` | Manual snapshots |
| `aws rds restore-db-instance-to-point-in-time` / `restore-db-instance-from-db-snapshot` | Restores (always to a new instance) |
| `aws rds delete-db-instance` | Delete a database |

---

## 4. Hands-on lab

**Goal:** a private MySQL database reachable only from one EC2 instance, with a managed password.

**Cost:** `db.t4g.micro` single-AZ and `t3.micro` are Free Tier eligible; the Secrets Manager secret is about $0.01 for a few hours. Finish within a day.

1. Run sections 3.2 to 3.5. While RDS is creating, continue with step 2.
2. Create an instance profile for Session Manager (skip if you kept the one from Chapter 08 and set `PROFILE` to its name):

   ```bash
   cat > ec2-trust.json <<'EOF'
   {"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
   EOF
   aws iam create-role --role-name lab13-ssm-role --assume-role-policy-document file://ec2-trust.json
   aws iam attach-role-policy --role-name lab13-ssm-role \
     --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
   aws iam create-instance-profile --instance-profile-name lab13-ssm-profile
   aws iam add-role-to-instance-profile --instance-profile-name lab13-ssm-profile --role-name lab13-ssm-role
   PROFILE=lab13-ssm-profile
   ```

3. Launch the app instance (wait ~10 seconds after step 2 so the profile propagates):

   ```bash
   INSTANCE_ID=$(aws ec2 run-instances \
     --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --instance-type t3.micro --security-group-ids $APP_SG \
     --iam-instance-profile Name=$PROFILE \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab13-app}]' \
     --query "Instances[0].InstanceId" --output text)
   aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID
   ```

4. Run `aws rds wait db-instance-available --db-instance-identifier lab13-mysql`, then section 3.6. Confirm `Public` is `False`. Copy the endpoint and the password.
5. Connect: `aws ssm start-session --target $INSTANCE_ID` (needs the Session Manager plugin, Chapter 08). On the instance, run section 3.7 and paste the password.
6. In the MySQL prompt:

   ```sql
   CREATE TABLE pets (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
   INSERT INTO pets (name) VALUES ('Rex'), ('Luna');
   SELECT * FROM pets;
   SHOW VARIABLES LIKE 'slow_query_log';
   ```

   The last line should show `ON`, proving your parameter group is in use.
7. Prove the network lock works: from your laptop, `nc -vz -w 5 <endpoint> 3306` (or `mysql -h <endpoint> -u admin -p`). It fails: the endpoint resolves to a private IP and nothing outside the VPC can reach it.
8. Run section 3.8 `create-db-snapshot` and confirm it in `describe-db-snapshots`. Skip the restore unless you want to wait another 10 minutes (and then delete `lab13-mysql-restored` too).

## 5. Cleanup

```bash
# Database (no final snapshot, and remove automated backups)
aws rds delete-db-instance --db-instance-identifier lab13-mysql \
  --skip-final-snapshot --delete-automated-backups
# If you ran the restore:
aws rds delete-db-instance --db-instance-identifier lab13-mysql-restored \
  --skip-final-snapshot --delete-automated-backups

# Manual snapshot (survives instance deletion, so delete it explicitly)
aws rds delete-db-snapshot --db-snapshot-identifier lab13-before-change

# EC2 instance
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID
aws rds wait db-instance-deleted --db-instance-identifier lab13-mysql

# RDS supporting resources (only after the instance is gone)
aws rds delete-db-parameter-group --db-parameter-group-name lab13-mysql
aws rds delete-db-subnet-group --db-subnet-group-name lab13-subnets

# Security groups (DB first, it references APP)
aws ec2 delete-security-group --group-id $DB_SG
aws ec2 delete-security-group --group-id $APP_SG

# IAM (skip if you reused the Chapter 08 profile)
aws iam remove-role-from-instance-profile --instance-profile-name lab13-ssm-profile --role-name lab13-ssm-role
aws iam delete-instance-profile --instance-profile-name lab13-ssm-profile
aws iam detach-role-policy --role-name lab13-ssm-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name lab13-ssm-role
rm -f ec2-trust.json
```

The managed Secrets Manager secret is deleted automatically with the instance. Verify with `aws rds describe-db-instances --query "DBInstances[].DBInstanceIdentifier"` and `aws rds describe-db-snapshots --snapshot-type manual --query "DBSnapshots[].DBSnapshotIdentifier"`; both should be empty.

## 6. Common mistakes

- **`PubliclyAccessible=true` plus `0.0.0.0/0` on 3306.** The number one RDS security incident. Keep it private and use SG references.
- **Forgetting manual snapshots.** They outlive the instance and bill monthly until deleted.
- **Only stopping an RDS instance.** A stopped instance **restarts automatically after 7 days**, and you still pay for storage while it's stopped.
- **Editing the default parameter group.** You can't. Create a custom group of the right family.
- **Expecting a restore to overwrite the original.** Restores always create a new instance with a new endpoint.
- **Choosing an old major version.** Extended Support charges kick in after standard support ends.
- **Over-sizing storage.** It can't shrink. Start at 20 GiB with autoscaling.
- **Putting the master password in scripts.** Use `--manage-master-user-password`.

## 7. Review questions

1. Name three tasks RDS takes over compared with running MySQL on EC2, and two that remain yours.
2. Why does a DB subnet group need subnets in at least two AZs, even for a single-AZ instance?
3. You need to change `max_connections`. The instance uses `default.mysql8.4`. What do you do?
4. A developer deleted rows at 10:42 today. Backup retention is 7 days. How do you recover, and what do you get?
5. What is the difference between Multi-AZ and a read replica?
6. What does `--manage-master-user-password` do, and how does an application get the password?
7. Your RDS instance is `available` but the EC2 app instance can't connect (timeout). List two things to check.

<details>
<summary>Answers</summary>

1. RDS takes over OS and engine patching, automated backups and point-in-time recovery, and failover (Multi-AZ); storage scaling too. You still own network access (SGs, public accessibility), users and passwords, schema and queries, and your data.
2. So RDS can place a standby or move the instance to another AZ, and to support Multi-AZ later; RDS requires at least two AZs for every subnet group.
3. Create a custom parameter group for the `mysql8.4` family, set `max_connections`, attach it to the instance with `modify-db-instance --db-parameter-group-name`, and reboot if the parameter is static.
4. `restore-db-instance-to-point-in-time` with `--restore-time` just before 10:42. You get a **new** instance with a new endpoint; copy the data back or repoint the app.
5. Multi-AZ is a synchronous, non-readable standby for automatic failover (availability). A read replica is an asynchronous, readable copy with its own endpoint (read scaling).
6. RDS generates the master password, stores it in Secrets Manager and rotates it. The application reads it with `secretsmanager:GetSecretValue`, permitted by its IAM role.
7. That the DB security group allows the engine port from the app's security group (or IP); that both are in the same VPC; that the NACLs allow the traffic; that the app uses the correct endpoint and port.

</details>

## Key takeaways

- Use RDS for relational data unless you truly need OS-level control; DynamoDB for key-value at scale.
- A DB subnet group (2+ AZs), a security group and a parameter group are the building blocks around every instance.
- Automated backups give point-in-time recovery; manual snapshots last until you delete them. Restores create new instances.
- Multi-AZ = availability. Read replicas = read scaling.
- **Never make a database publicly accessible.** Allow its port only from the app's security group.
- Let RDS manage the master password in Secrets Manager.

**Previous:** [Chapter 12 · VPC Basics, Security Groups and NACLs](12-vpc-security-groups-and-nacls.md)
**Next:** [Chapter 14 · Monitoring with CloudWatch and CloudTrail](14-monitoring-cloudwatch-and-cloudtrail.md)
