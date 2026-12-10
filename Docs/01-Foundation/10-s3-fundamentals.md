# Chapter 10 · S3 Fundamentals

> **Level:** Foundation · **Time:** ~2 hours · **Prerequisites:** Chapters 04 (CLI) and 05 (IAM); Chapter 09 helps for the block storage comparison
> **Exam relevance:** Cloud Practitioner, Domain 3 (storage services) and Domain 4 (pricing); SAA-C03 questions on storage classes, multipart upload and consistency

## Learning objectives

By the end of this chapter you can:

- Explain object storage and when to use it instead of block or file storage.
- Describe buckets, keys, prefixes, the global bucket namespace and regional data placement.
- Explain what "11 nines" of durability means, and how it differs from availability.
- Choose the right storage class for a workload, including minimum durations and retrieval costs.
- Use the high-level `aws s3` commands (`ls`, `cp`, `sync`, `mv`, `rm`) and the low-level `aws s3api` commands.
- Explain multipart upload and run one by hand.
- Work with system and user-defined metadata, and explain S3's strong consistency model.

---

## 1. Theory

### 1.1 Object storage vs block vs file

**Amazon S3 (Simple Storage Service) stores objects (files plus metadata) in buckets, and serves them over HTTPS APIs, at virtually unlimited scale.**

| | Block (EBS) | File (EFS, FSx) | Object (S3) |
|---|---|---|---|
| Unit | Blocks on a device | Files in directories | Objects identified by a key |
| Access | Mounted by one OS | Mounted over NFS/SMB by many | HTTPS API (GET, PUT, DELETE) from anywhere |
| Update a byte in the middle | Yes | Yes | **No**: you replace the whole object |
| Capacity | You provision (and pay for) a size | Grows automatically | Unlimited; pay for what you store |
| Latency | Sub-millisecond | Low milliseconds | Tens of milliseconds to first byte |
| Scope | One AZ | Regional (EFS) | Regional, accessible globally |
| Good for | OS disks, databases | Shared files for many servers | Backups, media, static websites, data lakes, logs, software artifacts |

**Analogy:** EBS is your own hard drive. EFS is the office's shared drive. S3 is a giant warehouse with a valet desk: you hand over a box (object) with a label (key), and later ask for it by label. You never walk the aisles, you can't edit what's inside a box in place, and the warehouse never runs out of room.

### 1.2 Buckets

A **bucket** is a container for objects.

- **Names are globally unique** across all AWS accounts in the partition. If anyone, anywhere has `my-photos`, you can't. That's why names often include a company prefix and account ID.
- Naming rules: 3–63 characters; lowercase letters, numbers, hyphens (and dots, which are best avoided because they break HTTPS virtual-hosted URLs); must start and end with a letter or number; must not look like an IP address.
- **A bucket lives in one region.** Its data never leaves that region unless you copy or replicate it. Choose the region for latency, cost and data-residency laws.
- Default quota: 10,000 general purpose buckets per account (can be raised). A bucket can hold an unlimited number of objects.
- Bucket names can't be renamed. Once deleted, a name may be taken by someone else.

Every object has a URL:

```
https://<bucket>.s3.<region>.amazonaws.com/<key>     virtual-hosted style (preferred)
https://s3.<region>.amazonaws.com/<bucket>/<key>     path style (legacy)
s3://<bucket>/<key>                                  CLI shorthand (not a web URL)
```

S3 also has **directory buckets** for the S3 Express One Zone class (section 1.6), with different naming and behavior. This chapter covers general purpose buckets.

### 1.3 Objects, keys and prefixes

An **object** is:

| Part | Description |
|---|---|
| **Key** | Its full name, up to 1,024 bytes, e.g. `invoices/2026/03/inv-0042.pdf` |
| **Value** | The bytes: 0 bytes up to 5 TB (AWS announced support for objects up to 50 TB in late 2025; check current limits) |
| **Metadata** | Name-value pairs: system (size, `Content-Type`, `Last-Modified`, `ETag`) and user-defined (`x-amz-meta-*`) |
| **Version ID** | If versioning is enabled (Chapter 11) |
| **Tags** | Up to 10 key-value tags, used for lifecycle rules, access control and cost |

**S3 has no folders.** The namespace is flat. `invoices/2026/03/inv-0042.pdf` is one key that happens to contain slashes. The console and the CLI *display* folders by grouping keys on the `/` **delimiter**. The part before the last slash is called the **prefix**.

```
Keys in the bucket (flat list)             How tools display them
invoices/2026/03/inv-0042.pdf              invoices/
invoices/2026/04/inv-0050.pdf                └─ 2026/
logo.png                                         ├─ 03/inv-0042.pdf
                                                 └─ 04/inv-0050.pdf
                                           logo.png
```

Prefixes matter for performance too: S3 supports at least **3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD requests per second per prefix**, and scales by spreading load across prefixes.

### 1.4 Durability and availability

- **Durability** = the chance your data is *not lost*. S3 Standard is designed for **99.999999999% (11 nines)** annual durability: store 10 million objects and expect to lose one every 10,000 years on average. S3 achieves this by storing data redundantly across **at least three AZs** (except One Zone classes) and constantly checking and repairing it.
- **Availability** = the chance you can *reach* your data right now. S3 Standard is designed for 99.99% availability (SLA 99.9%).

All storage classes have 11 nines of durability; they differ in availability, AZ redundancy, minimum durations and retrieval cost.

**Durability does not protect you from yourself.** If you delete or overwrite an object, S3 durably does exactly that. Versioning, replication and Object Lock (Chapter 11 and the Associate level) protect against human error.

### 1.5 Consistency model

Since December 2020 S3 provides **strong read-after-write consistency** for all operations, automatically and at no cost:

- After a successful `PUT` of a new object or an overwrite, any subsequent `GET` returns the new data.
- After a successful `DELETE`, a `GET` returns 404.
- `LIST` operations immediately reflect the change.

What S3 does **not** provide: locking between concurrent writers. If two clients write the same key at the same time, the last write wins (conditional writes with `If-None-Match` / `If-Match` let applications guard against this).

### 1.6 Storage classes

| Class | Designed for | AZs | Availability (design) | Min. storage duration | Min. billable size | Retrieval fee | Storage price us-east-1 (approx. per GB-month) |
|---|---|---|---|---|---|---|---|
| **S3 Standard** | Frequently accessed data | ≥3 | 99.99% | None | None | None | $0.023 |
| **S3 Intelligent-Tiering** | Unknown or changing access patterns; moves objects between tiers automatically | ≥3 | 99.9% | None | Objects < 128 KB not auto-tiered | None (small monitoring fee per object) | $0.023 down to ~$0.00099 |
| **S3 Standard-IA** (Infrequent Access) | Accessed less than ~monthly, needs milliseconds access | ≥3 | 99.9% | 30 days | 128 KB | Per GB | $0.0125 |
| **S3 One Zone-IA** | Re-creatable infrequent data | **1** | 99.5% | 30 days | 128 KB | Per GB | $0.01 |
| **S3 Glacier Instant Retrieval** | Archive accessed ~quarterly, milliseconds access | ≥3 | 99.9% | 90 days | 128 KB | Per GB (higher) | $0.004 |
| **S3 Glacier Flexible Retrieval** | Archive; minutes to hours to restore | ≥3 | 99.99% (after restore) | 90 days | 40 KB overhead | Per GB and per request; bulk restores free | $0.0036 |
| **S3 Glacier Deep Archive** | Long-term retention, restore in 12–48 hours | ≥3 | 99.99% (after restore) | 180 days | 40 KB overhead | Per GB and per request | $0.00099 |
| **S3 Express One Zone** | Single-digit millisecond latency for hot data (ML, analytics) | 1 (you pick the AZ) | 99.95% | None | None | None | Higher (~$0.11) but much cheaper requests |

How to read it:

- **Cheaper storage = more expensive or slower access.** IA and Glacier classes charge per GB retrieved; Glacier Flexible and Deep Archive require a **restore** before you can read the object.
- **Minimum duration:** delete or move an IA object after 10 days and you're still billed for 30.
- **Minimum size:** a 4 KB object in Standard-IA is billed as 128 KB. IA is wrong for millions of tiny files.
- Glacier restore tiers: **Expedited** (1–5 minutes, Flexible only), **Standard** (3–5 hours Flexible; 12 hours Deep Archive), **Bulk** (5–12 hours Flexible; 48 hours Deep Archive).
- You choose the class per object at upload (`--storage-class`), and **lifecycle rules** (Associate level) move objects between classes automatically by age.

**Analogy:** Standard is the clothes in your wardrobe. IA is the suitcase on top of the wardrobe. Glacier Flexible is the storage unit across town. Deep Archive is the box in your parents' attic in another country: very cheap, but getting it back takes days.

### 1.7 Pricing dimensions

An S3 bill has more than one line:

1. **Storage** per GB-month, by class.
2. **Requests**: PUT/COPY/POST/LIST (~$0.005 per 1,000 in Standard) and GET (~$0.0004 per 1,000).
3. **Retrieval** per GB (IA and Glacier classes).
4. **Data transfer out** to the internet (~$0.09/GB after the first 100 GB a month free across AWS). Data **in** is free; transfer to EC2 in the same region is free.
5. Optional features: replication, Inventory, Intelligent-Tiering monitoring, S3 Transfer Acceleration.

The Free Tier (legacy accounts, first 12 months) includes 5 GB of Standard storage, 20,000 GETs and 2,000 PUTs per month.

### 1.8 Uploads: single PUT vs multipart

| | Single `PutObject` | Multipart upload |
|---|---|---|
| Max object size | 5 GB | Up to the S3 object maximum |
| Parts | One | 1–10,000 parts, each 5 MiB–5 GiB (last part may be smaller) |
| Resilience | A failure means re-sending everything | Retry only the failed part |
| Speed | One stream | Parts upload in parallel |
| Recommended | Small objects | Objects over ~100 MB |

Multipart has three steps: **create** (get an `UploadId`), **upload parts** (each returns an `ETag`), **complete** (send the list of part numbers and ETags; S3 assembles the object).

The high-level `aws s3 cp` and `sync` commands **do multipart automatically** for files over 8 MB (configurable with `aws configure set default.s3.multipart_threshold`).

**Incomplete multipart uploads are invisible in normal listings but billed.** Abort them, and add a lifecycle rule "abort incomplete multipart uploads after 7 days" to every bucket.

### 1.9 Metadata

- **System metadata:** set by S3 or by you through standard headers: `Content-Type`, `Content-Length`, `Cache-Control`, `Content-Encoding`, `Content-Disposition`, `Last-Modified`, `ETag` (an MD5 hash for single-part unencrypted or SSE-S3 uploads; a different format for multipart), storage class, encryption.
- **User-defined metadata:** your own key-value pairs, sent as `x-amz-meta-<name>` headers, up to 2 KB total.
- Metadata is set at upload. **Changing it requires copying the object over itself** with new metadata.
- `Content-Type` matters: a website file uploaded as `binary/octet-stream` downloads instead of displaying. `aws s3 cp` guesses it from the file extension.

### 1.10 The two CLI layers

| | `aws s3` (high-level) | `aws s3api` (low-level) |
|---|---|---|
| Style | Unix-like: `ls`, `cp`, `mv`, `rm`, `sync`, `mb`, `rb` | One command per API operation: `put-object`, `list-objects-v2`, `head-object` ... |
| Directories | Recursive operations, wildcard filters | One object per call |
| Multipart | Automatic | Manual |
| Output | Human-readable text | JSON |
| Use when | Moving files around | Setting specific options, scripting with `--query`, bucket configuration |

---

## 2. Real-world scenario

### "Tellstory" and the 80 TB media archive

**The company:** Tellstory is a podcast and video production house with 80 TB of raw footage, edited masters and audio, stored on a NAS in its office.

**The problem:**

- The NAS is at 92% capacity. The next expansion costs $38,000.
- Backups go to USB drives taken home by the office manager every Friday.
- About 70 TB is footage from finished projects that is opened maybe twice a year, usually when a client asks for a re-edit. 6 TB is active projects; 4 TB is final masters shared with clients.
- Remote editors download 50 GB files over VPN; transfers fail halfway and restart from zero.
- Compliance requires keeping raw footage 7 years.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| NAS full, no off-site backup | All data moved to one S3 bucket in `us-east-1` with 11 nines durability across 3 AZs | Object storage, durability |
| 70 TB of cold footage | Finished projects stored in **Glacier Flexible Retrieval**; footage older than 3 years in **Deep Archive** | Storage classes |
| 6 TB of active work | **S3 Standard**, synced from editors' machines with `aws s3 sync` | `sync` |
| Masters accessed unpredictably | **Intelligent-Tiering** | Automatic tiering |
| 50 GB transfers failing | CLI uploads use multipart with tuned part size; failed parts retry alone | Multipart upload |
| Finding files | Key layout `projects/<client>/<year>/<project>/<type>/...` and user metadata `x-amz-meta-client` | Keys, prefixes, metadata |

**Cost comparison (storage only, approximate):** 70 TB in Glacier Flexible ≈ $255/month; 6 TB Standard ≈ $140; 4 TB Intelligent-Tiering ≈ $50–90. About $450–500/month, versus a $38,000 NAS expansion plus power, maintenance and USB drives. A client re-edit request now means a 3–5 hour Standard restore, which is acceptable.

**Lesson:** the storage class is a business decision about how fast you need data back. Most data is cold; paying "hot" prices for it is the most common S3 overspend.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="ch10-demo-$ACCOUNT_ID"
echo "$BUCKET"
```

Including the account ID makes the global name unique and easy to recognise.

### 3.1 Make and list buckets

```bash
aws s3 mb "s3://$BUCKET" --region us-east-1
aws s3 ls
```

- `mb`: make bucket. `--region` decides where the data lives.

The low-level equivalent, outside `us-east-1`, needs a location constraint:

```bash
aws s3api create-bucket --bucket "ch10-eu-$ACCOUNT_ID" --region eu-west-1 \
  --create-bucket-configuration LocationConstraint=eu-west-1
```

In `us-east-1` you **omit** `--create-bucket-configuration` (passing `LocationConstraint=us-east-1` is an error).

```bash
aws s3api get-bucket-location --bucket "$BUCKET"
```

```json
{ "LocationConstraint": null }
```

`null` means `us-east-1` (a historical quirk).

### 3.2 Copy files in and out: cp

```bash
echo "hello S3" > hello.txt
aws s3 cp hello.txt "s3://$BUCKET/docs/hello.txt"
aws s3 cp "s3://$BUCKET/docs/hello.txt" ./downloaded.txt
aws s3 cp ./site "s3://$BUCKET/site/" --recursive
aws s3 cp big.iso "s3://$BUCKET/archive/big.iso" --storage-class GLACIER_IR
aws s3 cp report.csv "s3://$BUCKET/reports/report.csv" \
  --content-type text/csv --metadata team=finance,quarter=q1 --cache-control "max-age=3600"
```

- Local → S3 uploads, S3 → local downloads, S3 → S3 copies server-side (no download).
- `--recursive`: every file under a directory or prefix.
- `--storage-class`: `STANDARD`, `INTELLIGENT_TIERING`, `STANDARD_IA`, `ONEZONE_IA`, `GLACIER_IR`, `GLACIER` (Flexible Retrieval), `DEEP_ARCHIVE`.
- `--content-type`, `--cache-control`: system metadata. `--metadata`: user metadata (stored as `x-amz-meta-team` etc.).
- `--exclude` / `--include` filter files, e.g. `--recursive --exclude "*" --include "*.jpg"`.

### 3.3 List: ls

```bash
aws s3 ls "s3://$BUCKET/"
aws s3 ls "s3://$BUCKET/" --recursive --human-readable --summarize
```

```
                           PRE docs/
                           PRE site/
2026-12-10 10:15:02    9 Bytes docs/hello.txt
...
Total Objects: 14
   Total Size: 2.1 MiB
```

- Without `--recursive`, `ls` shows "folders" as `PRE` (prefix) lines.
- `--summarize` adds totals; `--human-readable` prints KiB/MiB.

### 3.4 Synchronize: sync

```bash
aws s3 sync ./site "s3://$BUCKET/site/"
aws s3 sync ./site "s3://$BUCKET/site/" --delete --dryrun
aws s3 sync "s3://$BUCKET/site/" ./restore/
```

- `sync` copies only new or changed files (by size and modification time).
- `--delete`: also delete destination files that no longer exist in the source. **Always preview with `--dryrun` first.**

### 3.5 Move and remove: mv, rm, rb

```bash
aws s3 mv "s3://$BUCKET/docs/hello.txt" "s3://$BUCKET/archive/hello.txt"
aws s3 rm "s3://$BUCKET/archive/hello.txt"
aws s3 rm "s3://$BUCKET/site/" --recursive
aws s3 rb "s3://$BUCKET" --force
```

- `mv`: copy then delete the source.
- `rm --recursive`: delete every object under a prefix.
- `rb --force`: delete all (current) objects and then the bucket. It does **not** remove old versions in a versioned bucket (Chapter 11).

### 3.6 Low-level object commands: s3api

```bash
aws s3api put-object --bucket "$BUCKET" --key notes/today.txt --body hello.txt \
  --content-type text/plain --metadata author=alice
aws s3api head-object --bucket "$BUCKET" --key notes/today.txt
```

```json
{
    "LastModified": "2026-12-10T10:20:11+00:00",
    "ContentLength": 9,
    "ETag": "\"d1d733a8041744d6e4b7b991b5f38df4\"",
    "ContentType": "text/plain",
    "ServerSideEncryption": "AES256",
    "Metadata": { "author": "alice" }
}
```

- `head-object`: metadata only, no body; the cheapest way to check an object exists.
- `ServerSideEncryption: AES256`: SSE-S3, applied by default to all new objects since January 2023.

```bash
aws s3api list-objects-v2 --bucket "$BUCKET" --prefix site/ --delimiter / \
  --query "{Files:Contents[].Key,Folders:CommonPrefixes[].Prefix}"
aws s3api get-object --bucket "$BUCKET" --key notes/today.txt today-copy.txt
aws s3api delete-object --bucket "$BUCKET" --key notes/today.txt
```

- `--prefix`: only keys starting with it. `--delimiter /`: group deeper keys into `CommonPrefixes` ("subfolders").
- `get-object`: the last positional argument is the local output file.

Change metadata by copying an object onto itself:

```bash
aws s3api copy-object --bucket "$BUCKET" --key reports/report.csv \
  --copy-source "$BUCKET/reports/report.csv" \
  --metadata-directive REPLACE --content-type text/csv --metadata team=sales
```

### 3.7 Multipart upload by hand

```bash
dd if=/dev/urandom of=big.bin bs=1M count=12
split -b 5M big.bin part-          # part-aa (5 MiB), part-ab (5 MiB), part-ac (2 MiB)

UPLOAD_ID=$(aws s3api create-multipart-upload --bucket "$BUCKET" --key multipart/big.bin \
  --query UploadId --output text)

E1=$(aws s3api upload-part --bucket "$BUCKET" --key multipart/big.bin --part-number 1 --body part-aa --upload-id "$UPLOAD_ID" --query ETag --output text)
E2=$(aws s3api upload-part --bucket "$BUCKET" --key multipart/big.bin --part-number 2 --body part-ab --upload-id "$UPLOAD_ID" --query ETag --output text)
E3=$(aws s3api upload-part --bucket "$BUCKET" --key multipart/big.bin --part-number 3 --body part-ac --upload-id "$UPLOAD_ID" --query ETag --output text)

cat > parts.json <<EOF
{ "Parts": [
  { "PartNumber": 1, "ETag": $E1 },
  { "PartNumber": 2, "ETag": $E2 },
  { "PartNumber": 3, "ETag": $E3 }
] }
EOF

aws s3api complete-multipart-upload --bucket "$BUCKET" --key multipart/big.bin \
  --upload-id "$UPLOAD_ID" --multipart-upload file://parts.json
```

- `create-multipart-upload`: returns the `UploadId` that ties the parts together.
- `upload-part --part-number`: 1 to 10,000; every part except the last must be at least 5 MiB.
- The ETags come back already wrapped in quotes, which is why `$E1` isn't quoted again in the JSON.
- `complete-multipart-upload`: S3 assembles the parts in part-number order. The final ETag ends in `-3` (three parts).

Find and abort abandoned uploads:

```bash
aws s3api list-multipart-uploads --bucket "$BUCKET"
aws s3api abort-multipart-upload --bucket "$BUCKET" --key multipart/big.bin --upload-id "$UPLOAD_ID"
```

### 3.8 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws s3 mb` / `aws s3api create-bucket` | Create a bucket |
| `aws s3api get-bucket-location` | Which region a bucket is in |
| `aws s3 ls [--recursive --summarize]` | List buckets or objects |
| `aws s3 cp [--recursive --storage-class --metadata]` | Upload, download, copy |
| `aws s3 sync [--delete --dryrun]` | Mirror directories and prefixes |
| `aws s3 mv` / `aws s3 rm` / `aws s3 rb --force` | Move, delete objects, delete bucket |
| `aws s3api put-object` / `get-object` / `head-object` / `delete-object` | Single-object API calls |
| `aws s3api list-objects-v2 --prefix --delimiter` | Listing with prefixes |
| `aws s3api copy-object --metadata-directive REPLACE` | Change metadata |
| `aws s3api create-multipart-upload` / `upload-part` / `complete-multipart-upload` | Manual multipart upload |
| `aws s3api list-multipart-uploads` / `abort-multipart-upload` | Find and remove incomplete uploads |

---

## 4. Hands-on lab

**Goal:** create a bucket, organise objects with prefixes, try storage classes and metadata, sync a directory, perform a manual multipart upload, then delete everything. Expected cost: well under $0.01.

1. Set `AWS_REGION`, `ACCOUNT_ID` and `BUCKET` as at the start of section 3, and create the bucket with `aws s3 mb`.
2. Confirm its region with `get-bucket-location`.
3. Build a small local site and upload it:

   ```bash
   mkdir -p site/css site/img
   echo "<h1>Chapter 10</h1>" > site/index.html
   echo "body { font-family: sans-serif; }" > site/css/style.css
   echo "placeholder" > site/img/logo.txt
   aws s3 sync ./site "s3://$BUCKET/site/"
   ```

4. List the bucket with and without `--recursive`. Then use `list-objects-v2` with `--prefix site/ --delimiter /` and explain the difference between `Contents` and `CommonPrefixes`.
5. Edit `site/index.html`, run `sync` again and notice only one file is uploaded. Delete `site/img/logo.txt` locally and run `sync --delete --dryrun`, then without `--dryrun`.
6. Upload `hello.txt` to `archive/hello.txt` with `--storage-class STANDARD_IA` and user metadata `owner=<your name>`. Run `head-object` and find `StorageClass` and `Metadata` in the output.
7. Change its `Content-Type` to `text/plain; charset=utf-8` with `copy-object --metadata-directive REPLACE`, and confirm with `head-object`.
8. Perform the multipart upload in section 3.7. Run `head-object` on `multipart/big.bin` and check that `ContentLength` is 12582912 and the ETag ends in `-3`.
9. Start another multipart upload but don't complete it. Find it with `list-multipart-uploads`, then abort it.
10. Prove strong consistency: overwrite `docs/hello.txt` with new content and immediately `aws s3 cp` it back to stdout (`aws s3 cp "s3://$BUCKET/docs/hello.txt" -`). You always get the new version.

## 5. Cleanup

```bash
# Abort any incomplete multipart uploads (they are billed but don't show in ls)
aws s3api list-multipart-uploads --bucket "$BUCKET" \
  --query "Uploads[].[Key,UploadId]" --output text |
while read -r KEY UPLOAD; do
  [ -n "$KEY" ] && [ "$KEY" != "None" ] && aws s3api abort-multipart-upload --bucket "$BUCKET" --key "$KEY" --upload-id "$UPLOAD"
done

# Delete all objects and the bucket (no versioning was enabled in this chapter)
aws s3 rb "s3://$BUCKET" --force

# Only if you created the eu-west-1 example bucket in section 3.1
aws s3 rb "s3://ch10-eu-$ACCOUNT_ID" --force --region eu-west-1

# Local files
rm -rf site restore big.bin part-a? parts.json hello.txt downloaded.txt today-copy.txt
```

Verify: `aws s3 ls | grep ch10-` should print nothing.

## 6. Common mistakes

- **Treating S3 like a file system.** You can't append to or edit part of an object; there are no real folders; renaming a "folder" means copying every object.
- **Putting tiny or short-lived objects in IA or Glacier.** Minimum size (128 KB) and minimum duration (30/90/180 days) charges make them more expensive than Standard.
- **Forgetting incomplete multipart uploads.** They're invisible in `aws s3 ls` but billed. Add an abort lifecycle rule.
- **Running `sync --delete` without `--dryrun`.** A wrong source path deletes the destination.
- **Passing `LocationConstraint=us-east-1`.** In us-east-1 you omit the configuration.
- **Confusing durability with backup.** 11 nines won't save an object you deleted yourself. Use versioning (Chapter 11).
- **Using dots in bucket names.** They break TLS certificate matching for virtual-hosted HTTPS URLs.
- **Wrong `Content-Type`.** Browsers download instead of display; set it explicitly when the extension doesn't reveal it.

## 7. Review questions

1. Give two reasons to choose S3 over an EBS volume for storing 2 TB of user-uploaded photos.
2. The key `reports/2026/q1.csv` exists. Does a folder object named `reports/` exist? How does `aws s3 ls s3://bucket/` show it?
3. What is the difference between durability and availability? Give S3 Standard's design figures.
4. A team stores 50 million 2 KB log entries as separate objects in Standard-IA to save money. What's wrong?
5. Which storage class fits: (a) tax records kept 10 years, never read unless audited; (b) data with unpredictable access; (c) thumbnails that can be regenerated from originals, accessed rarely?
6. When must you use multipart upload, and when is it recommended?
7. You upload a new version of `index.html` and a colleague immediately downloads it. Could they get the old version?

<details>
<summary>Answers</summary>

1. Any two: you pay only for what you store (EBS bills the provisioned size); unlimited capacity; 11 nines durability across multiple AZs (EBS is one AZ); accessible over HTTPS from anywhere without a server; cheaper storage classes for old photos.
2. No. S3 has a flat namespace; `reports/` is only a prefix. `ls` shows it as `PRE reports/` by grouping keys on the `/` delimiter. (A zero-byte object named `reports/` exists only if someone created one, as the console does when you click "Create folder".)
3. Durability is the chance data isn't lost; availability is the chance you can access it at a given moment. S3 Standard: 99.999999999% durability, 99.99% availability.
4. Each object is billed as at least 128 KB in Standard-IA, so they pay for ~64 times the real size, plus higher request costs. Standard (or batching logs into larger objects) is cheaper.
5. (a) Glacier Deep Archive. (b) Intelligent-Tiering. (c) One Zone-IA.
6. Required for objects larger than 5 GB; recommended for objects over about 100 MB (parallel, resumable).
7. No. S3 has strong read-after-write consistency: after the PUT succeeds, every read returns the new object.

</details>

## Key takeaways

- S3 is **object storage**: whole objects by key over HTTPS, unlimited capacity, pay for what you store.
- Bucket names are **globally unique**, but each bucket's data lives in **one region**; "folders" are just key **prefixes**.
- **11 nines of durability** in every class; classes differ in availability, access speed, minimum duration and retrieval cost.
- Use `aws s3` for moving files and `aws s3api` for precise control; large uploads use **multipart** automatically.
- S3 is **strongly consistent**: read your own writes, immediately, every time.

**Previous:** [Chapter 09 · EBS Storage and Snapshots](09-ebs-storage-and-snapshots.md)
**Next:** [Chapter 11 · S3 Security and Static Website Hosting](11-s3-security-and-static-websites.md)
