# Chapter 09 · S3 Advanced: Versioning, Lifecycle, Replication

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Foundation Chapter 10 · S3 Fundamentals](../01-Foundation/10-s3-fundamentals.md), [Foundation Chapter 11 · S3 Security and Static Websites](../01-Foundation/11-s3-security-and-static-websites.md), [Foundation Chapter 05 · IAM Fundamentals](../01-Foundation/05-iam-fundamentals.md)
> **Exam relevance:** SAA-C03 Domain 1 (Secure Architectures), Domain 2 (Resilient Architectures) and Domain 4 (Cost-Optimized Architectures), heavily; DVA-C02 Domain 1 (presigned URLs, event notifications); SOA-C02 Domain 2 (Reliability) and Domain 6 (Cost Optimization)

## Learning objectives

By the end of this chapter you can:

- Explain versioning states, delete markers and MFA delete, and recover a deleted object.
- Write lifecycle rules that transition and expire current and noncurrent versions, and know the minimum-duration rules.
- Decide when S3 Intelligent-Tiering beats hand-written lifecycle rules.
- Configure Cross-Region and Same-Region Replication, and list everything replication does **not** do.
- Make data immutable with S3 Object Lock and Glacier Vault Lock.
- Use presigned URLs, event notifications, Access Points and Transfer Acceleration.
- Design key names and request patterns for high S3 throughput.
- Use S3 Storage Lens to find waste across an organization.

---

## 1. Theory

### 1.1 Recap

Foundation Chapters 10 and 11 covered buckets, objects, storage classes, Block Public Access, bucket policies, encryption, an introduction to versioning and presigned URLs, and static website hosting. This chapter turns S3 into a **data-management platform**: keeping history, moving data to cheaper tiers automatically, copying it between regions, and locking it so nobody (not even an administrator) can delete it.

### 1.2 Versioning in depth

A bucket is in one of three states:

| State | Behavior | Can go back to |
|---|---|---|
| **Unversioned** (default) | Overwrite replaces; delete removes | Enabled |
| **Enabled** | Every PUT creates a new version with a unique `VersionId`; delete adds a **delete marker** | Suspended (never back to unversioned) |
| **Suspended** | New writes get version ID `null` and overwrite the previous `null` version; existing versions are kept | Enabled |

**What a delete does in a versioned bucket:**

```
Before:  photo.jpg  v3 (current)   v2   v1
DELETE photo.jpg  (no version ID)
After:   photo.jpg  [delete marker] (current)   v3   v2   v1
         GET photo.jpg  → 404 Not Found   (but every version still exists and is billed)

DELETE photo.jpg?versionId=<delete-marker-id>   → v3 becomes current again (undelete)
DELETE photo.jpg?versionId=v2                   → v2 is permanently gone
```

Key points:

- A **simple DELETE** never destroys data in a versioned bucket. A **DELETE with a version ID** does, permanently.
- **Every version is billed** as a full object. A 100 MB file overwritten 50 times costs 5 GB. Lifecycle rules for noncurrent versions (section 1.4) control this.
- Versioning is required for replication and Object Lock.
- Permissions: `s3:DeleteObjectVersion` is separate from `s3:DeleteObject`. Grant it sparingly.

### 1.3 MFA delete

With **MFA delete** enabled, two operations require the bucket owner's MFA code in the request:

- Permanently deleting an object version.
- Changing the bucket's versioning state.

Rules that make it unusual:

- Only the **root user** of the bucket-owning account can enable or disable it, and only through the **CLI/API** (not the console), passing the root MFA device serial and a current code.
- Lifecycle expiration does not work together with MFA delete in the usual way; MFA delete makes automation harder. Many organizations prefer **Object Lock** or SCPs that deny `s3:DeleteObjectVersion` instead.

### 1.4 Lifecycle rules

Lifecycle rules tell S3 to **transition** objects to cheaper storage classes or **expire** (delete) them on a schedule. They run asynchronously (typically once a day) and cost nothing to configure; transitions are billed per request.

A rule has a **filter** (prefix, tags, object size) and **actions**:

| Action | Applies to |
|---|---|
| `Transitions` | Current versions, after N days since creation |
| `Expiration` (`Days` or `Date`) | Current versions: in versioned buckets this adds a delete marker |
| `Expiration.ExpiredObjectDeleteMarker` | Removes delete markers that have no versions behind them |
| `NoncurrentVersionTransitions` | Old versions, N days after they became noncurrent |
| `NoncurrentVersionExpiration` (`NoncurrentDays`, `NewerNoncurrentVersions`) | Permanently delete old versions, optionally keeping the newest N |
| `AbortIncompleteMultipartUpload` | Cleans up abandoned multipart upload parts (invisible in `ls`, but billed) |

**The transition waterfall:** you can only move "downhill":

```
STANDARD
   └─> STANDARD_IA ──┐
   └─> INTELLIGENT_TIERING
   └─> ONEZONE_IA ───┤
                     └─> GLACIER_IR ─> GLACIER (Flexible Retrieval) ─> DEEP_ARCHIVE
```

**Minimums that the exam loves:**

| Rule | Value |
|---|---|
| Objects must stay in STANDARD at least this long before a lifecycle transition to STANDARD_IA or ONEZONE_IA | 30 days |
| Minimum storage duration charge: STANDARD_IA, ONEZONE_IA | 30 days |
| Minimum storage duration charge: GLACIER_IR, GLACIER Flexible Retrieval | 90 days |
| Minimum storage duration charge: DEEP_ARCHIVE | 180 days |
| Minimum billable object size: STANDARD_IA, ONEZONE_IA, GLACIER_IR | 128 KB |
| Default: lifecycle does not transition objects smaller than 128 KB | Override with an object-size filter |

Deleting or transitioning an object before its minimum duration still charges the remaining days. **Transitions cost per object**, so moving millions of tiny objects to Glacier can cost more than it saves: aggregate small files first.

**Example design for application logs:**

| Age | Class | Why |
|---|---|---|
| 0-30 days | STANDARD | Actively searched during incidents |
| 30-90 days | STANDARD_IA | Rare access, millisecond retrieval |
| 90-365 days | GLACIER_IR or GLACIER | Audits only |
| > 365 days | Expire (or DEEP_ARCHIVE if regulation requires 7 years) | |

### 1.5 S3 Intelligent-Tiering

When you **don't know** the access pattern, Intelligent-Tiering moves each object automatically, per object, with **no retrieval fees**:

| Tier | Moves there after | Latency |
|---|---|---|
| Frequent Access | Default | Milliseconds |
| Infrequent Access | 30 days without access | Milliseconds |
| Archive Instant Access | 90 days without access | Milliseconds |
| Archive Access (opt-in) | 90-730 days, you configure | Minutes to hours |
| Deep Archive Access (opt-in) | 180-730 days, you configure | Hours |

- Accessing an object moves it back to Frequent Access.
- You pay a small **monitoring and automation fee per object** (check current price). Objects **smaller than 128 KB** are not monitored and always stay in Frequent Access (and pay no fee).
- **No minimum storage duration** (check current terms) and no retrieval charges for the instant tiers.

**Lifecycle vs Intelligent-Tiering:**

| Situation | Choose |
|---|---|
| Access pattern known and predictable (logs, backups) | Lifecycle rules |
| Unknown or changing patterns (data lake, user uploads) | Intelligent-Tiering |
| Billions of tiny objects | Neither blindly: monitoring fees and transition costs may exceed savings. Compact first |
| Data you will certainly never read again after N days | Lifecycle expiration |

### 1.6 Replication: CRR and SRR

S3 replication copies new objects **asynchronously** from a source bucket to one or more destination buckets.

| | Cross-Region Replication (CRR) | Same-Region Replication (SRR) |
|---|---|---|
| Destination | Another region | Same region |
| Use cases | DR, compliance (copy in a distant region), lower latency for distant users | Aggregate logs from many buckets, prod-to-test copies, separate account for backup copies |

**Requirements:**

- **Versioning enabled** on source **and** destination.
- An **IAM role** that S3 assumes, with permission to read from the source and replicate to the destination.
- If the destination is in **another account**, the destination bucket policy must allow the role, and you usually set **owner override** so the destination account owns the replicas.
- For **SSE-KMS** objects, the rule must opt in (`SourceSelectionCriteria.SseKmsEncryptedObjects`) and name a destination KMS key; the role needs `kms:Decrypt` on the source key and `kms:Encrypt` on the destination key.
- If Object Lock is on the source, it must be on the destination too.

**What replication does NOT do (exam favorite):**

| Not replicated by default | Notes |
|---|---|
| Objects that existed before the rule | Use **S3 Batch Replication** to backfill |
| Delete markers | Opt in with `DeleteMarkerReplication` (V2 rule schema) |
| **Deletes of a specific version** | Never replicated, by design: protects against malicious deletes |
| Objects that are themselves replicas | Replication is **not transitive** (A→B→C needs a rule on B and still won't copy A's replicas). Use two rules from A |
| Objects encrypted with SSE-C | Supported now in some cases; check current docs |
| Lifecycle actions | Each bucket runs its own lifecycle |

**Options:**

- **Storage class override:** replicate into STANDARD_IA or GLACIER in the DR region to save money.
- **Replication Time Control (RTC):** SLA that 99.99% of objects replicate within **15 minutes**, with replication metrics and events. Extra cost.
- **Bidirectional replication:** two rules (A→B and B→A) plus **replica modification sync** to keep metadata in sync. Used with **Multi-Region Access Points** for active-active setups.
- **Filters:** by prefix or tag, with a **priority** when rules overlap.

```
us-east-1 source (versioned)                     us-west-2 destination (versioned)
  PUT invoice.pdf  ──role: s3 assumes── replicate ──>  invoice.pdf (same VersionId, STANDARD_IA)
  DELETE invoice.pdf ─(marker, if opted in)────────>  delete marker
  DELETE invoice.pdf?versionId=X  ── not replicated ──  version X still safe here
```

### 1.7 Object Lock (WORM)

**Object Lock** makes object versions **write once, read many**: they cannot be deleted or overwritten until a date, regardless of permissions.

- Requires **versioning**. Enable it when creating the bucket (it can also be enabled on existing buckets now; check current procedure). Once enabled, it cannot be disabled.
- Protection is **per object version**. A plain DELETE still adds a delete marker (the locked version stays); deleting the version itself is blocked.

| Mechanism | Who can remove or shorten it | Use |
|---|---|---|
| **Governance mode** retention | Users with `s3:BypassGovernanceRetention`, passing a bypass header | Protect against accidents; admins can still override |
| **Compliance mode** retention | **Nobody**, including the root user, until the date passes | Regulations like SEC 17a-4, FINRA, legal requirements |
| **Legal hold** | Users with `s3:PutObjectLegalHold` can turn it off | Indefinite hold during litigation; no expiry date |

- A **default retention** on the bucket applies to new objects automatically.
- Compliance mode is irreversible. **Test with governance mode and short periods.** A mistake in compliance mode with 10 years of retention is 10 years of storage cost.

**Glacier Vault Lock** is the equivalent for the older **S3 Glacier vaults** API (vaults, not buckets): you attach a vault lock policy (for example "deny delete for archives younger than 365 days"), **initiate** the lock, test it during a **24-hour** window, then **complete** it. After completion the policy is immutable. New designs normally use S3 buckets with Glacier storage classes and Object Lock instead of vaults.

### 1.8 Presigned URLs

A presigned URL embeds a signature from **your** credentials, letting anyone with the URL perform **one specific operation** (GET or PUT of one key) until it expires.

```
Browser --"I want to upload avatar.png"--> API (has IAM role)
API --generates presigned PUT URL (expires 5 min)--> Browser
Browser --PUT directly to S3 with the URL--> S3     (app servers never handle the bytes)
```

- The URL is only as powerful as the signer: if the signing role can't access the object, the URL fails.
- **Maximum expiry is 7 days** with long-term IAM user credentials (SigV4). With temporary credentials (roles), the URL stops working when the credentials expire, which can be much sooner.
- The CLI `aws s3 presign` generates **GET** URLs only. Generate PUT (upload) URLs with an SDK, for example `generate_presigned_url('put_object', ...)` in boto3, or use presigned POST for browser forms with size limits.
- Revoke early by revoking the signer's permissions or rotating its credentials.
- Restrict by policy: conditions such as `s3:signatureAge` or `aws:SourceIp` in the bucket policy.

### 1.9 Event notifications

S3 can emit an event when objects are created, removed, restored, replicated, tagged or transitioned.

| Destination | Notes |
|---|---|
| **SNS** topic | Fan-out |
| **SQS** queue (standard; FIFO not supported as a direct destination) | Buffer work |
| **Lambda** function | Direct processing (thumbnails, virus scan) |
| **EventBridge** | Turn on once per bucket; **all** events go to EventBridge, where rules filter on any field and route to 20+ target types, with archive and replay |

- Native notifications filter by **prefix and suffix** only; overlapping prefixes for the same event type are not allowed.
- The destination's resource policy must allow `s3.amazonaws.com` to send, ideally with `aws:SourceArn` and `aws:SourceAccount` conditions.
- Delivery is **at least once**, usually within seconds. Make consumers idempotent.
- **Recursive loop trap:** a Lambda that writes its output to the same prefix it is triggered by will invoke itself forever. Use separate buckets or prefixes.

Chapter 13 covers SQS, SNS and EventBridge in depth.

### 1.10 S3 Access Points

One bucket shared by many teams leads to a bucket policy with hundreds of statements. **Access Points** give each consumer its own **named endpoint with its own policy**.

```
                       +-- finance-ap  (policy: read finance/*, role FinanceAnalyst)
s3://company-data-lake +-- ml-ap       (policy: read features/*, VPC-only: vpc-0abc)
                       +-- ingest-ap   (policy: write raw/*, role IngestPipeline)
```

- Each access point has a name, an ARN and an alias usable anywhere a bucket name is accepted.
- An access point can be restricted to a **VPC** (network origin `VPC`), so it is unreachable from the internet.
- The bucket policy usually **delegates** control to access points (`s3:DataAccessPointAccount` condition), keeping the bucket policy short.
- **Multi-Region Access Points** provide one global endpoint routing to the nearest of several replicated buckets, with failover controls.

### 1.11 Transfer Acceleration

**S3 Transfer Acceleration** routes uploads and downloads through the nearest CloudFront edge location, then over the AWS backbone to the bucket's region.

- Enable per bucket; use the endpoint `<bucket>.s3-accelerate.amazonaws.com`.
- Bucket name must be DNS-compliant and contain **no dots**.
- Extra per-GB charge, and you are only charged when acceleration actually makes the transfer faster.
- Best for **large files uploaded from far away** (users in Asia uploading to us-east-1). Use the AWS speed comparison tool before paying for it.
- Combine with **multipart upload** for big objects.

### 1.12 Performance: prefixes and request rates

S3 automatically scales to high request rates **per prefix**:

- At least **3,500 PUT/COPY/POST/DELETE** and **5,500 GET/HEAD requests per second per partitioned prefix**.
- A prefix is any string between the bucket name and the object name. `logs/2026/12/10/` and `logs/2026/12/11/` are different prefixes.
- S3 partitions automatically as load grows. A sudden spike on a brand-new prefix may get temporary `503 Slow Down` errors; SDKs retry with backoff.
- To go faster, **spread requests across prefixes** (for example by hashing customer ID into the first path segment) and run parallel requests.

Other throughput tools:

| Technique | Helps with |
|---|---|
| **Multipart upload** (recommended above 100 MB, required above 5 GB) | Parallel uploads, retry only failed parts |
| **Byte-range fetches** (`Range` header) | Parallel downloads; reading only a file header |
| **Transfer Acceleration** | Long-distance transfers |
| **CloudFront** (Chapter 10) | Repeated reads from many users |
| **S3 Express One Zone** (directory buckets) | Single-digit millisecond latency, very high request rates in one AZ |
| SSE-KMS with **S3 Bucket Keys** | Avoid hitting KMS request quotas at high request rates |

### 1.13 S3 Storage Lens and other management tools

**S3 Storage Lens** gives organization-wide visibility into storage and activity:

- A **default dashboard** with free metrics (storage bytes, object counts, by account, region, bucket, storage class) for the past 14 days.
- **Advanced metrics** (paid) add activity metrics, prefix-level detail, 15 months of history, CloudWatch publishing and recommendations.
- Finds: buckets without lifecycle rules, large amounts of noncurrent versions, incomplete multipart uploads, unencrypted buckets, buckets with no replication.

Related tools:

| Tool | Purpose |
|---|---|
| **S3 Inventory** | Daily/weekly CSV/Parquet list of objects and their metadata (encryption, replication status) |
| **S3 Batch Operations** | Run one action on billions of objects (copy, tag, restore, invoke Lambda, Batch Replication) |
| **Storage Class Analysis** | Observes access patterns to suggest when to transition to IA |
| **S3 Metadata** | Queryable tables of object metadata (newer feature; check current availability) |

---

## 2. Real-world scenario

### "Northbank Records" and the compliance audit

Northbank Records stores scanned customer documents and statements for a regional bank: 220 TB in one us-east-1 bucket, growing 6 TB per month.

**The audit findings:**

- Retention: regulation requires statements be kept **7 years, unmodifiable**. Today an administrator can delete anything.
- DR: there is no copy outside us-east-1.
- Cost: everything is in STANDARD, even 6-year-old statements nobody has opened. Storage Lens also showed 14 TB of noncurrent versions and 900 GB of incomplete multipart uploads.
- Ransomware drill: a compromised role overwrote 40,000 files with encrypted junk. Recovery took 9 days because versioning was off.
- Branch offices upload large scans from Hawaii and Alaska and complain of slow uploads.

**The solution:**

| Finding | Fix |
|---|---|
| Overwrites destroy data | Versioning enabled; SCP denies `s3:PutBucketVersioning` except to a break-glass role |
| 7-year immutability | New bucket with Object Lock, **compliance mode**, default retention 7 years; statements written there. Tested first with governance mode, 1-day retention |
| No DR copy | CRR to us-west-2 in a separate **backup account**, owner override, destination class GLACIER_IR, RTC for the statements prefix |
| Deletes from a compromised role | Version deletes are not replicated; backup account has its own Object Lock |
| Cost | Lifecycle: statements to GLACIER_IR at 90 days, DEEP_ARCHIVE at 2 years; noncurrent versions expire after 60 days (keep newest 3); abort incomplete multipart uploads after 7 days. Scanned documents with unpredictable access go to Intelligent-Tiering |
| Slow remote uploads | Transfer Acceleration plus multipart upload in the scanning app |
| Existing 220 TB not in DR | S3 Batch Replication job, one time |

**Outcome:** projected storage cost fell by about 58% despite the new DR copy. The next ransomware drill restored affected objects in under 2 hours by copying the previous versions back. Auditors accepted compliance-mode Object Lock as WORM storage.

**Lesson:** versioning, lifecycle, replication and Object Lock are designed to work together. Turn on versioning first, control its cost with lifecycle, protect it with Object Lock and copy it elsewhere with replication.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
SRC=lab09-src-$ACCOUNT
DST=lab09-dst-$ACCOUNT
```

### 3.1 Versioning and recovering a deleted object

```bash
aws s3api put-bucket-versioning --bucket $SRC \
  --versioning-configuration Status=Enabled
```

- `Status=Enabled` or `Status=Suspended`.

```bash
aws s3api list-object-versions --bucket $SRC --prefix report.txt \
  --query "{Versions:Versions[].[VersionId,IsLatest,LastModified],Markers:DeleteMarkers[].[VersionId,IsLatest]}"
```

Undelete by removing the delete marker:

```bash
aws s3api delete-object --bucket $SRC --key report.txt --version-id <delete-marker-version-id>
```

Restore an older version by copying it on top:

```bash
aws s3api copy-object --bucket $SRC --key report.txt \
  --copy-source "$SRC/report.txt?versionId=<old-version-id>"
```

MFA delete (root user credentials only, shown for reference):

```bash
aws s3api put-bucket-versioning --bucket $SRC \
  --versioning-configuration Status=Enabled,MFADelete=Enabled \
  --mfa "arn:aws:iam::111122223333:mfa/root-account-mfa-device 123456"
```

- `--mfa`: the root MFA device serial (ARN), a space, and the current code.

### 3.2 Lifecycle rules

```bash
cat > lifecycle.json <<'EOF'
{
  "Rules": [
    {
      "ID": "logs-tiering",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30,  "StorageClass": "STANDARD_IA" },
        { "Days": 90,  "StorageClass": "GLACIER_IR" },
        { "Days": 180, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 365 }
    },
    {
      "ID": "versions-and-uploads",
      "Status": "Enabled",
      "Filter": {},
      "NoncurrentVersionTransitions": [
        { "NoncurrentDays": 30, "StorageClass": "GLACIER_IR" }
      ],
      "NoncurrentVersionExpiration": { "NoncurrentDays": 90, "NewerNoncurrentVersions": 3 },
      "Expiration": { "ExpiredObjectDeleteMarker": true },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
EOF
aws s3api put-bucket-lifecycle-configuration --bucket $SRC \
  --lifecycle-configuration file://lifecycle.json
aws s3api get-bucket-lifecycle-configuration --bucket $SRC
```

- `Filter: {}`: the whole bucket. Other filters: `Tag`, `ObjectSizeGreaterThan`, or `And` to combine.
- `NewerNoncurrentVersions: 3`: always keep the 3 newest old versions even past 90 days.
- `put-bucket-lifecycle-configuration` **replaces** all existing rules. Include every rule each time.

### 3.3 Intelligent-Tiering archive configuration

```bash
aws s3 cp scan.pdf s3://$SRC/scans/scan.pdf --storage-class INTELLIGENT_TIERING

aws s3api put-bucket-intelligent-tiering-configuration --bucket $SRC \
  --id archive-scans \
  --intelligent-tiering-configuration '{"Id":"archive-scans","Status":"Enabled","Filter":{"Prefix":"scans/"},"Tierings":[{"Days":90,"AccessTier":"ARCHIVE_ACCESS"},{"Days":180,"AccessTier":"DEEP_ARCHIVE_ACCESS"}]}'
```

- `--storage-class INTELLIGENT_TIERING`: upload straight into the class (or transition with lifecycle).
- The configuration only adds the **opt-in** archive tiers; the automatic tiers need no configuration.

### 3.4 Cross-Region Replication

Destination bucket (us-west-2) with versioning:

```bash
aws s3api create-bucket --bucket $DST --region us-west-2 \
  --create-bucket-configuration LocationConstraint=us-west-2
aws s3api put-bucket-versioning --bucket $DST --region us-west-2 \
  --versioning-configuration Status=Enabled
```

Replication role:

```bash
cat > s3-trust.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"s3.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
cat > repl-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect":"Allow","Action":["s3:GetReplicationConfiguration","s3:ListBucket"],
     "Resource":"arn:aws:s3:::$SRC"},
    {"Effect":"Allow","Action":["s3:GetObjectVersionForReplication","s3:GetObjectVersionAcl","s3:GetObjectVersionTagging"],
     "Resource":"arn:aws:s3:::$SRC/*"},
    {"Effect":"Allow","Action":["s3:ReplicateObject","s3:ReplicateDelete","s3:ReplicateTags"],
     "Resource":"arn:aws:s3:::$DST/*"}
  ]
}
EOF
aws iam create-role --role-name lab09-replication --assume-role-policy-document file://s3-trust.json
aws iam put-role-policy --role-name lab09-replication --policy-name replicate \
  --policy-document file://repl-policy.json
```

- The heredoc without quotes (`<<EOF`) lets the shell substitute `$SRC` and `$DST`.

Replication configuration:

```bash
cat > replication.json <<EOF
{
  "Role": "arn:aws:iam::$ACCOUNT:role/lab09-replication",
  "Rules": [{
    "ID": "all-to-west",
    "Status": "Enabled",
    "Priority": 1,
    "Filter": {},
    "DeleteMarkerReplication": { "Status": "Enabled" },
    "Destination": { "Bucket": "arn:aws:s3:::$DST", "StorageClass": "STANDARD_IA" }
  }]
}
EOF
aws s3api put-bucket-replication --bucket $SRC --replication-configuration file://replication.json
```

| Field | Meaning |
|---|---|
| `Role` | Role S3 assumes to replicate |
| `Filter: {}` + `Priority` | V2 rule schema; required for delete marker replication |
| `DeleteMarkerReplication` | Replicate delete markers (version deletes are never replicated) |
| `Destination.StorageClass` | Store replicas in a cheaper class |

Check status of an object:

```bash
aws s3api head-object --bucket $SRC --key report.txt --query ReplicationStatus
```

Values: `PENDING`, `COMPLETED`, `FAILED` on the source; `REPLICA` on the destination copy.

### 3.5 Object Lock

```bash
LOCK=lab09-lock-$ACCOUNT
aws s3api create-bucket --bucket $LOCK --object-lock-enabled-for-bucket

aws s3api put-object-lock-configuration --bucket $LOCK \
  --object-lock-configuration '{"ObjectLockEnabled":"Enabled","Rule":{"DefaultRetention":{"Mode":"GOVERNANCE","Days":1}}}'
```

- `--object-lock-enabled-for-bucket`: also enables versioning automatically.
- `DefaultRetention`: new objects get 1 day of governance-mode retention. **Never experiment with `COMPLIANCE`.**

Per-object retention and legal hold:

```bash
aws s3api put-object --bucket $LOCK --key statement.pdf --body statement.pdf \
  --object-lock-mode GOVERNANCE \
  --object-lock-retain-until-date 2026-12-11T12:00:00Z

aws s3api put-object-legal-hold --bucket $LOCK --key statement.pdf \
  --legal-hold Status=ON

aws s3api get-object-retention --bucket $LOCK --key statement.pdf
```

Object Lock uploads need an integrity checksum; current CLI v2 versions add one automatically. On old versions add `--content-md5`.

Deleting a governance-locked version requires the bypass permission and flag:

```bash
aws s3api delete-object --bucket $LOCK --key statement.pdf \
  --version-id <version-id> --bypass-governance-retention
```

Glacier Vault Lock (for reference; vaults, not buckets):

```bash
aws glacier initiate-vault-lock --account-id - --vault-name records \
  --policy file://vault-lock-policy.json
aws glacier complete-vault-lock --account-id - --vault-name records --lock-id <lock-id>
```

- `--account-id -`: means "the account of my credentials".
- Between initiate and complete you have 24 hours to test; `abort-vault-lock` cancels.

### 3.6 Presigned URLs

```bash
aws s3 presign s3://$SRC/report.txt --expires-in 600
```

- `--expires-in`: seconds (default 3600, maximum 604800 = 7 days).

### 3.7 Event notifications to SQS

```bash
QURL=$(aws sqs create-queue --queue-name lab09-events --query QueueUrl --output text)
QARN=$(aws sqs get-queue-attributes --queue-url $QURL --attribute-names QueueArn \
  --query Attributes.QueueArn --output text)

cat > queue-policy.json <<EOF
{"Policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"s3.amazonaws.com\"},\"Action\":\"sqs:SendMessage\",\"Resource\":\"$QARN\",\"Condition\":{\"ArnEquals\":{\"aws:SourceArn\":\"arn:aws:s3:::$SRC\"},\"StringEquals\":{\"aws:SourceAccount\":\"$ACCOUNT\"}}}]}"}
EOF
aws sqs set-queue-attributes --queue-url $QURL --attributes file://queue-policy.json

aws s3api put-bucket-notification-configuration --bucket $SRC \
  --notification-configuration "{\"QueueConfigurations\":[{\"QueueArn\":\"$QARN\",\"Events\":[\"s3:ObjectCreated:*\"],\"Filter\":{\"Key\":{\"FilterRules\":[{\"Name\":\"prefix\",\"Value\":\"uploads/\"}]}}}]}"
```

- The queue policy must exist **before** the notification configuration; S3 sends a test event to validate it.
- `put-bucket-notification-configuration` replaces the whole configuration.

To send everything to EventBridge instead: `--notification-configuration '{"EventBridgeConfiguration":{}}'`.

### 3.8 Access Points

```bash
aws s3control create-access-point --account-id $ACCOUNT \
  --name lab09-reports --bucket $SRC

aws s3 ls s3://arn:aws:s3:us-east-1:$ACCOUNT:accesspoint/lab09-reports/
```

- Add `--vpc-configuration VpcId=vpc-0abc...` to make it reachable only from that VPC.
- Attach a policy with `aws s3control put-access-point-policy --account-id $ACCOUNT --name lab09-reports --policy file://ap-policy.json`.

### 3.9 Transfer Acceleration

```bash
aws s3api put-bucket-accelerate-configuration --bucket $SRC \
  --accelerate-configuration Status=Enabled

aws configure set default.s3.use_accelerate_endpoint true
aws s3 cp big-file.bin s3://$SRC/uploads/
aws configure set default.s3.use_accelerate_endpoint false
```

- `use_accelerate_endpoint`: makes `aws s3` commands use `s3-accelerate.amazonaws.com`. Turn it off afterwards so other buckets aren't affected.

### 3.10 Storage Lens

```bash
aws s3control list-storage-lens-configurations --account-id $ACCOUNT
```

The default dashboard (`default-account-dashboard`) exists automatically; view it in the console under S3 > Storage Lens.

### 3.11 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws s3api put-bucket-versioning` | Enable/suspend versioning, MFA delete |
| `aws s3api list-object-versions` | See versions and delete markers |
| `aws s3api delete-object --version-id` | Permanently delete a version or remove a delete marker |
| `aws s3api put-bucket-lifecycle-configuration` | Transitions and expirations |
| `aws s3api put-bucket-intelligent-tiering-configuration` | Opt-in archive tiers |
| `aws s3api put-bucket-replication` | CRR/SRR rules |
| `aws s3api create-bucket --object-lock-enabled-for-bucket` | Bucket with Object Lock |
| `aws s3api put-object-lock-configuration` / `put-object-retention` / `put-object-legal-hold` | WORM settings |
| `aws glacier initiate-vault-lock` / `complete-vault-lock` | Glacier Vault Lock |
| `aws s3 presign` | Presigned GET URL |
| `aws s3api put-bucket-notification-configuration` | Event notifications |
| `aws s3control create-access-point` | Access Points |
| `aws s3api put-bucket-accelerate-configuration` | Transfer Acceleration |
| `aws s3control list-storage-lens-configurations` | Storage Lens dashboards |

---

## 4. Hands-on lab

**Goal:** versioned source bucket with lifecycle and replication to us-west-2, recover a deleted object, prove which deletes replicate, receive event notifications in SQS, and test a governance-mode Object Lock.

**Cost:** a few MB of S3 storage, a handful of requests, inter-region transfer of a few KB and an SQS queue: well under $0.10. Nothing here bills by the hour. Do **not** use compliance mode.

1. Set the variables at the top of section 3. Create the source bucket and enable versioning:

   ```bash
   aws s3api create-bucket --bucket $SRC
   aws s3api put-bucket-versioning --bucket $SRC --versioning-configuration Status=Enabled
   ```

2. Versions and recovery:

   ```bash
   echo "v1" > report.txt; aws s3 cp report.txt s3://$SRC/report.txt
   echo "v2" > report.txt; aws s3 cp report.txt s3://$SRC/report.txt
   aws s3 rm s3://$SRC/report.txt
   aws s3 ls s3://$SRC/                       # empty
   ```

   Run the `list-object-versions` command from section 3.1: two versions and one delete marker. Delete the marker by its version ID and confirm `aws s3 cp s3://$SRC/report.txt -` prints `v2`.

3. Apply the lifecycle configuration (section 3.2) and read it back.
4. Create the destination bucket, role and replication rule (section 3.4). Wait 10 seconds for IAM to propagate.
5. Upload a new object and watch it replicate:

   ```bash
   echo "invoice" > invoice.txt; aws s3 cp invoice.txt s3://$SRC/invoice.txt
   aws s3api head-object --bucket $SRC --key invoice.txt --query ReplicationStatus
   aws s3api head-object --bucket $DST --key invoice.txt --region us-west-2 --query "[ReplicationStatus,StorageClass]"
   ```

   Repeat until the source shows `COMPLETED` and the destination shows `REPLICA` and `STANDARD_IA`. Check whether `report.txt` exists in `$DST` (it shouldn't: it existed before the rule).

6. Prove delete behavior:

   ```bash
   aws s3 rm s3://$SRC/invoice.txt                 # delete marker: replicated
   aws s3api list-object-versions --bucket $DST --region us-west-2 --prefix invoice.txt \
     --query "DeleteMarkers[].VersionId"
   ```

   Then permanently delete the original version in the source (`delete-object --version-id`) and confirm that version still exists in `$DST`.

7. Event notifications: run section 3.7, then `aws s3 cp invoice.txt s3://$SRC/uploads/invoice.txt` and read the event:

   ```bash
   aws sqs receive-message --queue-url $QURL --wait-time-seconds 10 \
     --query "Messages[].Body" --output text
   ```

   The first message may be an `s3:TestEvent`; receive again for the `ObjectCreated:Put` event.

8. Presign: `aws s3 presign s3://$SRC/report.txt --expires-in 60`. Open it in a browser, wait 60 seconds, reload: `AccessDenied` / `Request has expired`.
9. Object Lock: create a test file with `echo "statement" > statement.pdf`, then run section 3.5 (governance, 1 day), using `--object-lock-retain-until-date $(date -u -d '+1 day' +%Y-%m-%dT%H:%M:%SZ)` instead of the fixed date (macOS: `date -u -v+1d ...`). Get the version ID with `aws s3api list-object-versions --bucket $LOCK --query "Versions[].VersionId"`. Try `aws s3api delete-object --bucket $LOCK --key statement.pdf --version-id <id>` **without** the bypass flag: `AccessDenied`. Turn the legal hold off (`--legal-hold Status=OFF`) before cleanup.

## 5. Cleanup

Versioned buckets can't be deleted until every version and delete marker is gone; `aws s3 rb --force` does **not** remove versions. Use this helper (works for small lab buckets whose keys contain no spaces):

```bash
empty_versions() {   # usage: empty_versions <bucket> <region> [extra delete flags]
  for TYPE in Versions DeleteMarkers; do
    aws s3api list-object-versions --bucket "$1" --region "$2" \
      --query "$TYPE[].[Key,VersionId]" --output text |
    while read -r KEY VID; do
      [ -z "$KEY" ] || [ "$KEY" = "None" ] && continue
      aws s3api delete-object --bucket "$1" --region "$2" --key "$KEY" --version-id "$VID" $3
    done
  done
}

# Stop new activity first: notifications and replication
aws s3api put-bucket-notification-configuration --bucket $SRC --notification-configuration '{}'
aws s3api delete-bucket-replication --bucket $SRC

# Access point (if created)
aws s3control delete-access-point --account-id $ACCOUNT --name lab09-reports

# Object Lock bucket: legal hold off, then bypass governance retention
aws s3api put-object-legal-hold --bucket $LOCK --key statement.pdf --legal-hold Status=OFF
empty_versions $LOCK us-east-1 --bypass-governance-retention
aws s3api delete-bucket --bucket $LOCK

# Source and destination buckets
empty_versions $SRC us-east-1
aws s3api delete-bucket --bucket $SRC
empty_versions $DST us-west-2
aws s3api delete-bucket --bucket $DST --region us-west-2

# SQS queue and IAM role
aws sqs delete-queue --queue-url $QURL
aws iam delete-role-policy --role-name lab09-replication --policy-name replicate
aws iam delete-role --role-name lab09-replication

rm -f report.txt invoice.txt statement.pdf lifecycle.json s3-trust.json repl-policy.json replication.json queue-policy.json
```

If the Object Lock bucket still refuses deletion, an object is in compliance mode or under legal hold; check with `get-object-retention` and `get-object-legal-hold`. If you turned on Transfer Acceleration, it ends with the bucket. Make sure `aws configure get default.s3.use_accelerate_endpoint` is `false`.

## 6. Common mistakes

- **Enabling versioning without noncurrent-version lifecycle rules.** Storage grows forever with old versions.
- **Forgetting `AbortIncompleteMultipartUpload`.** Abandoned parts are invisible in listings and billed indefinitely.
- **Expecting replication to copy existing objects.** Use S3 Batch Replication.
- **Expecting version deletes to replicate.** They never do; that's the protection.
- **Chaining replication A→B→C** and expecting C to get A's objects. Not transitive.
- **Testing Object Lock in compliance mode.** It can't be undone, not even by root or AWS Support.
- **Transitioning millions of tiny objects to Glacier,** paying more in transition requests and overhead than you save.
- **Treating a presigned URL as private.** Anyone holding it can use it until it expires.
- **Overlapping notification prefixes,** or a Lambda that writes back into the prefix that triggers it.
- **Turning on Transfer Acceleration for a bucket name with dots,** or for users in the same region (no benefit).

## 7. Review questions

1. In a versioned bucket, what is the difference between `DELETE key` and `DELETE key?versionId=X`?
2. Who can enable MFA delete, and how?
3. Why does a lifecycle rule that transitions objects to STANDARD_IA after 10 days fail?
4. *Scenario:* A company must keep financial records for 7 years in a way that no user, including administrators and the root user, can delete them. Which S3 feature and mode?
5. *Scenario:* CRR is configured from a bucket in us-east-1 to us-west-2, but objects uploaded last year are missing in us-west-2. Why, and how do you fix it?
6. *Scenario:* A data lake has thousands of datasets with unpredictable access; some are read daily, others never. The team wants lower cost without managing rules. What do you recommend?
7. *Scenario:* A mobile app must let users upload photos directly to S3 without giving them AWS credentials and without routing the bytes through app servers. How?
8. *Scenario:* An application writes 20,000 objects per second into `s3://data/incoming/` and receives `503 Slow Down` errors. What do you change?

<details>
<summary>Answers</summary>

1. `DELETE key` adds a delete marker; all versions remain and the object can be recovered by deleting the marker. `DELETE key?versionId=X` permanently removes that version.
2. Only the bucket owner's root user, through the CLI or API, passing the root MFA device serial and code (`put-bucket-versioning ... MFADelete=Enabled --mfa ...`).
3. Objects must be at least 30 days old before lifecycle can transition them from STANDARD to STANDARD_IA (or ONEZONE_IA).
4. S3 Object Lock in **compliance mode** with a 7-year retention period (versioning is required).
5. Replication only applies to objects written after the rule was created. Use S3 Batch Replication to replicate existing objects.
6. S3 Intelligent-Tiering, optionally with the Archive and Deep Archive tiers enabled; it moves each object automatically with no retrieval fees for the instant tiers.
7. The backend (with an IAM role) generates a **presigned PUT URL** (or presigned POST) for a specific key with a short expiry; the app uploads directly to S3 with it.
8. Spread writes across multiple prefixes (for example `incoming/<hash>/...`), since each prefix supports at least 3,500 writes per second, and let the SDK retry with exponential backoff while S3 scales.

</details>

## Key takeaways

- Versioning turns deletes and overwrites into recoverable events; lifecycle rules keep its cost under control.
- Lifecycle for known patterns, Intelligent-Tiering for unknown ones; respect minimum durations and object sizes.
- Replication needs versioning on both sides and a role; it skips existing objects and never replicates version deletes.
- Object Lock (governance for safety, compliance for regulation) and Glacier Vault Lock provide WORM storage.
- Presigned URLs, event notifications and Access Points make S3 safe to share and easy to build on.
- Throughput scales per prefix: spread keys, use multipart and byte-range requests, and measure with Storage Lens.

**Previous:** [Chapter 08 · Caching with ElastiCache](08-caching-with-elasticache.md) · **Next:** [Chapter 10 · CloudFront CDN](10-cloudfront-cdn.md)
