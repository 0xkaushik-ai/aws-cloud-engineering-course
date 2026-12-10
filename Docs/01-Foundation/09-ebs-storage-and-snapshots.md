# Chapter 09 · EBS Storage and Snapshots

> **Level:** Foundation · **Time:** ~2.5 hours · **Prerequisites:** Chapters 07 and 08 (launching and connecting to EC2), basic Linux file system commands
> **Exam relevance:** Cloud Practitioner, Domain 3 (storage services); SAA-C03 and SysOps questions on volume types, snapshots and encryption

## Learning objectives

By the end of this chapter you can:

- Explain block storage and how it differs from object and file storage.
- Choose between gp3, gp2, io2, st1 and sc1 for a workload, using IOPS and throughput.
- Explain why an EBS volume lives in one Availability Zone, and how to move data across AZs and regions.
- Attach, format, mount and persist a new volume on Linux.
- Grow a volume and its file system with no downtime.
- Create, copy and restore incremental snapshots, and encrypt volumes.
- Tell EBS and instance store apart, and describe what Data Lifecycle Manager automates.

---

## 1. Theory

### 1.1 What block storage is

**Amazon EBS (Elastic Block Store) provides network-attached virtual disks for EC2 instances.**

The operating system sees an EBS volume exactly as it would see a physical disk: a raw device split into fixed-size **blocks**, which the OS formats with a file system (ext4, XFS, NTFS) and reads and writes block by block.

| Storage type | Unit | Accessed by | AWS service | Analogy |
|---|---|---|---|---|
| **Block** | Fixed-size blocks on a device | One OS (usually), via a file system it manages | EBS, instance store | A hard drive in your computer |
| **File** | Files in a shared directory tree | Many clients over NFS/SMB | EFS, FSx | A shared network drive in an office |
| **Object** | Whole objects with metadata, by key | Anyone over HTTPS APIs | S3 (Chapter 10) | A valet coat check: hand over a coat, get a ticket |

Block storage is what you want for an OS boot disk, a database's data files, or anything that needs low-latency random reads and writes and a normal file system.

### 1.2 How EBS works

```
          Availability Zone us-east-1a
 ┌──────────────────────────────────────────────────────┐
 │   EC2 instance                 EBS storage fleet      │
 │  ┌────────────┐   network     ┌───────────────────┐  │
 │  │ /dev/nvme0 │◄─────────────►│ vol-root (8 GiB)  │  │
 │  │ /dev/nvme1 │◄─────────────►│ vol-data (20 GiB) │  │
 │  └────────────┘   (Nitro card)│ replicated within │  │
 │                               │ the AZ            │  │
 │                               └───────────────────┘  │
 └──────────────────────────────────────────────────────┘
           Snapshots ──────► stored in S3 (regional, multi-AZ)
```

Key properties:

- **Network-attached.** The volume isn't inside the server; it's reached over AWS's network. That's why it survives stop/start and can be detached and attached to another instance.
- **AZ-scoped.** A volume exists in exactly one AZ and can only attach to instances in that AZ. To move data to another AZ or region, take a **snapshot** and create a new volume from it.
- **Replicated within the AZ** to protect against hardware failure. gp3/gp2/st1/sc1/io1 are designed for 99.8–99.9% annual durability; io2 for 99.999%. That's good, but not "never lose data": you still need snapshots.
- **One instance at a time**, normally. io1/io2 support **Multi-Attach** to up to 16 Nitro instances in the same AZ, for cluster-aware applications only.
- **Billed for provisioned size**, not used space, per GB-month, whether attached or not.
- **Sizes:** from 1 GiB; maximum depends on type (up to 64 TiB).

On Nitro instances, volumes appear as **NVMe devices** (`/dev/nvme0n1`, `/dev/nvme1n1`) even if you attached them as `/dev/sdf` or `/dev/xvdf`. Amazon Linux creates symlinks so `/dev/sdf` still works.

### 1.3 IOPS, throughput and latency

Two numbers describe disk performance:

| Metric | Meaning | Matters for |
|---|---|---|
| **IOPS** (input/output operations per second) | How many separate reads/writes per second | Databases, small random I/O, boot volumes |
| **Throughput** (MiB/s) | How much data per second | Large sequential reads: logs, big data, streaming, backups |

They relate through I/O size: `throughput = IOPS × I/O size`. 3,000 IOPS of 16 KiB I/Os is ~47 MiB/s; 500 IOPS of 1 MiB I/Os is 500 MiB/s.

**Analogy:** a highway. IOPS is how many cars pass per second; throughput is how many passengers pass per second. Small cars (small I/O) need many IOPS; buses (large I/O) need throughput.

An instance type also has its own **EBS bandwidth limit**. A small instance can't drive a huge volume to full speed: check "EBS bandwidth" for the instance type.

### 1.4 Volume types

| Type | Media | Size | Max IOPS | Max throughput | Baseline / pricing model | Boot? | Use for |
|---|---|---|---|---|---|---|---|
| **gp3** (General Purpose SSD) | SSD | 1 GiB–64 TiB | 80,000 | 2,000 MiB/s | 3,000 IOPS and 125 MiB/s included at any size; pay for more | Yes | **The default** for almost everything |
| **gp2** (previous generation) | SSD | 1 GiB–16 TiB | 16,000 | 250 MiB/s | 3 IOPS per GiB (min 100), bursts to 3,000 under 1 TiB | Yes | Legacy; migrate to gp3 |
| **io2 Block Express** (Provisioned IOPS SSD) | SSD | 4 GiB–64 TiB | 256,000 | 4,000 MiB/s | Pay per provisioned IOPS (up to 1,000 IOPS per GiB); 99.999% durability; sub-millisecond latency | Yes | Critical databases needing consistent high IOPS |
| **io1** (previous generation) | SSD | 4 GiB–16 TiB | 64,000 | 1,000 MiB/s | Pay per provisioned IOPS (up to 50 per GiB) | Yes | Legacy; prefer io2 |
| **st1** (Throughput Optimized HDD) | HDD | 125 GiB–16 TiB | 500 | 500 MiB/s | 40 MiB/s per TiB baseline, burst credits | **No** | Big sequential data: logs, Kafka, data warehouses |
| **sc1** (Cold HDD) | HDD | 125 GiB–16 TiB | 250 | 250 MiB/s | 12 MiB/s per TiB baseline, burst credits | **No** | Rarely accessed bulk data, lowest cost |

Limits as of late 2025 (gp3's maximums were raised in 2025 from 16 TiB / 16,000 IOPS / 1,000 MiB/s); check the EBS documentation for current values.

Approximate us-east-1 prices per GB-month: gp3 $0.08, gp2 $0.10, io2 $0.125 plus IOPS, st1 $0.045, sc1 $0.015. The Free Tier (legacy accounts) includes 30 GB of gp2/gp3 and 1 GB of snapshots per month.

**Why gp3 beats gp2:** gp2 ties performance to size. To get 3,000 steady IOPS on gp2 you need a 1,000 GiB volume. gp3 gives 3,000 IOPS on a 1 GiB volume, is ~20% cheaper per GB, and lets you raise IOPS and throughput independently. Converting gp2 to gp3 is online, with no downtime.

**Choosing in one line:** gp3 unless you need more than gp3 can deliver (io2), or you have large sequential data where cost per GB dominates (st1/sc1).

### 1.5 Elastic Volumes: changing a volume while in use

`modify-volume` changes **size, type, IOPS and throughput** of an attached, in-use volume. Rules:

1. You can **grow** but never **shrink** a volume. (To shrink: create a smaller volume and copy the data.)
2. After a modification you must wait until it finishes optimizing and at least **6 hours** before modifying the same volume again.
3. Growing the volume does not grow the **partition** or **file system**. You must extend them inside the OS (`growpart`, then `xfs_growfs` or `resize2fs`).

### 1.6 Snapshots

A **snapshot** is a point-in-time backup of an EBS volume, stored in S3 managed by AWS (you don't see a bucket). Snapshots are **regional**: you can create volumes from them in any AZ of the region.

Snapshots are **incremental**:

```
 Day 1  volume: [A][B][C][D]      Snapshot 1 stores A B C D  (full)
 Day 2  volume: [A][B'][C][D]     Snapshot 2 stores only B'
 Day 3  volume: [A][B'][C][D'][E] Snapshot 3 stores only D' E
```

- Each snapshot can still restore the **whole** volume; it references unchanged blocks from earlier snapshots.
- **Deleting a snapshot is safe:** blocks needed by later snapshots are kept. You only free the blocks no other snapshot uses.
- You pay for the stored changed blocks (~$0.05 per GB-month standard tier). An **Archive tier** (~$0.0125/GB-month, minimum 90 days, 24–72 hour restore) suits snapshots kept for compliance.
- A snapshot is **crash-consistent**: like pulling the power plug. For databases, flush/freeze writes or stop the instance first for an application-consistent copy.
- Snapshot creation is near-instant from your point of view; the volume stays usable while the data copies in the background (`pending` → `completed`).
- **Restoring:** a new volume created from a snapshot is usable immediately, but blocks load lazily from S3 on first read, so first access is slow. **Fast Snapshot Restore** (extra cost) removes that penalty.
- **Copying** a snapshot to another region (`copy-snapshot`) is the basis of simple cross-region disaster recovery. Copying is also how you re-encrypt with a different key.
- **Sharing:** you can share a snapshot with other accounts (encrypted ones need the KMS key shared too). Making a snapshot public exposes all data on it; leave **Block Public Access for snapshots** enabled.
- **Recycle Bin** rules can retain deleted snapshots for a period so accidental deletes are recoverable.

### 1.7 Encryption

EBS encryption uses **AWS KMS** keys (Professional level covers KMS in depth):

- Encrypts data at rest on the volume, data moving between the instance and the volume, all snapshots of it, and all volumes created from those snapshots.
- Handled by the Nitro hardware: **no meaningful performance cost**.
- Uses the AWS managed key `aws/ebs` by default, or a customer managed key you control.
- **You can't encrypt an existing unencrypted volume in place.** Snapshot it, copy the snapshot with `--encrypted`, create a volume from the copy. (Or create an encrypted volume directly from an unencrypted snapshot.)
- **Turn on encryption by default** per region: every new volume and snapshot copy is then encrypted automatically. This is a one-command best practice.

### 1.8 Instance store vs EBS

Some instance types (those with a `d` in the name, plus `i`-family types) include **instance store**: NVMe disks physically attached to the host.

| | EBS | Instance store |
|---|---|---|
| Location | Network-attached | Physically on the host |
| Persistence | Survives stop/start and (optionally) terminate | **Lost on stop, hibernate, terminate or host failure.** Survives reboot only |
| Performance | Up to 256,000 IOPS (io2) | Millions of IOPS, lowest latency |
| Size | You choose, can grow | Fixed by instance type |
| Snapshots | Yes | No |
| Price | Billed separately | Included in the instance price |
| Use for | Boot disks, databases, anything you need to keep | Caches, scratch space, buffers, replicated data (e.g. Cassandra nodes) |

**Analogy:** EBS is a USB drive you can unplug and take to another computer. Instance store is RAM-like scratch space in a hotel room: fast and free, but the cleaners wipe it when you check out.

### 1.9 Data Lifecycle Manager (introduction)

Manual snapshots get forgotten. **Amazon Data Lifecycle Manager (DLM)** automates them with policies:

- **Target:** volumes or instances with a tag (e.g. `Backup=daily`).
- **Schedule:** every 12 or 24 hours, or a cron expression.
- **Retention:** keep the last N snapshots, or keep for N days.
- **Extras:** cross-region copy, cross-account sharing, archive tier, application-consistent snapshots with pre/post scripts, EBS-backed AMI policies.

DLM is free; you pay only for the snapshots. **AWS Backup** (Associate level) does the same across many services (EBS, RDS, DynamoDB, EFS) with central reporting. Creating a DLM policy needs an IAM role, which `aws dlm create-default-role` sets up for you (`AWSDataLifecycleManagerDefaultRole`).

---

## 2. Real-world scenario

### "ClinicCloud" and the 2 a.m. disk alarm

**The company:** ClinicCloud runs appointment software for 300 clinics. Its PostgreSQL database runs on one EC2 instance in `us-east-1a`.

**The problem:**

- The database sits on a 500 GiB **gp2** volume: 1,500 baseline IOPS. Monday mornings need ~4,000 IOPS; the burst bucket empties by 9:30 and queries time out.
- The volume was 94% full at 2 a.m. on a Saturday. The on-call engineer believed resizing meant downtime and a migration.
- Backups are a weekly `pg_dump` to the same disk. A deleted table on Thursday meant losing 4 days of data.
- An auditor asks for encryption at rest for patient data. The volume is unencrypted.
- The CEO asks: "If us-east-1 has a regional outage, can we restore anywhere?" Answer: no.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| IOPS starvation | `modify-volume` to **gp3** with 6,000 IOPS and 250 MiB/s, online, cheaper than gp2 | Volume types, Elastic Volumes |
| Disk nearly full | Grew the volume to 800 GiB online, then `growpart` + `xfs_growfs`; no downtime | Resizing |
| Weak backups | DLM policy on tag `Backup=hourly`: snapshots every hour kept 2 days, daily kept 35 days | Snapshots, DLM |
| Unencrypted data | Snapshot → encrypted copy → new volume swapped in during a 10-minute maintenance window; encryption by default enabled for the region | EBS encryption |
| No regional DR | DLM copies the daily snapshot to `us-west-2` | Cross-region snapshot copy |

**Outcome:** Monday timeouts disappeared, the storage bill fell ~15% despite more performance, the auditor signed off, and a test restore in `us-west-2` brought the database back in 40 minutes.

**Lesson:** EBS is not a static disk you buy once. Type, size and performance are settings you change with an API call, and snapshots turn a single-AZ disk into something you can recover anywhere.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

### 3.1 Inspect volumes

```bash
aws ec2 describe-volumes \
  --filters Name=attachment.instance-id,Values=i-0123456789abcdef0 \
  --query "Volumes[].{ID:VolumeId,Size:Size,Type:VolumeType,IOPS:Iops,Thr:Throughput,AZ:AvailabilityZone,State:State,Enc:Encrypted,Dev:Attachments[0].Device}" \
  --output table
```

- `--filters Name=attachment.instance-id`: only volumes attached to this instance. Use `Name=status,Values=available` to find unattached (forgotten, but still billed) volumes.

### 3.2 Turn on encryption by default

```bash
aws ec2 enable-ebs-encryption-by-default
aws ec2 get-ebs-encryption-by-default
```

```json
{ "EbsEncryptionByDefault": true }
```

This is per region and affects only **new** volumes.

### 3.3 Create and attach a volume

```bash
aws ec2 create-volume \
  --availability-zone us-east-1a \
  --size 2 \
  --volume-type gp3 \
  --iops 3000 \
  --throughput 125 \
  --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=ch09-data},{Key=Project,Value=aws-course}]'
```

- `--availability-zone`: must match the instance's AZ.
- `--size`: GiB.
- `--volume-type`: `gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1` or `standard` (old magnetic).
- `--iops` / `--throughput`: gp3 values (3,000 and 125 are the free baseline). io1/io2 take `--iops` only.
- `--encrypted`: use the default `aws/ebs` key; add `--kms-key-id` for your own key.

```bash
aws ec2 wait volume-available --volume-ids vol-0123456789abcdef0
aws ec2 attach-volume --volume-id vol-0123456789abcdef0 \
  --instance-id i-0123456789abcdef0 --device /dev/sdf
```

- `--device`: the name you request. On Nitro it shows up as `/dev/nvme1n1`.

### 3.4 Format and mount on Linux (on the instance)

```bash
lsblk
```

```
NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
nvme0n1       259:0    0   8G  0 disk
├─nvme0n1p1   259:1    0   8G  0 part /
├─nvme0n1p127 259:2    0   1M  0 part
└─nvme0n1p128 259:3    0  10M  0 part /boot/efi
nvme1n1       259:4    0   2G  0 disk
```

`nvme1n1` has no partitions and no mount point: that's the new volume.

```bash
sudo file -s /dev/nvme1n1        # "data" means no file system yet. NEVER mkfs a disk that has one.
sudo mkfs -t xfs /dev/nvme1n1    # create an XFS file system
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
df -hT /data
```

- `file -s`: shows whether the device already holds a file system. `mkfs` on an existing one destroys its data.
- `mkfs -t xfs`: format as XFS (Amazon Linux's default). `ext4` also works.

Make the mount survive reboots with `/etc/fstab`, using the **UUID** (device names can change between boots):

```bash
sudo blkid /dev/nvme1n1
# /dev/nvme1n1: UUID="1a2b3c4d-..." BLOCK_SIZE="512" TYPE="xfs"
echo "UUID=1a2b3c4d-... /data xfs defaults,nofail 0 2" | sudo tee -a /etc/fstab
sudo umount /data && sudo mount -a && df -h /data
```

- `nofail`: boot continues even if the volume is missing. Without it, a detached volume can leave the instance unbootable.
- `mount -a`: mounts everything in fstab; if this errors, fix fstab **before** rebooting.

### 3.5 Grow a volume and its file system

```bash
aws ec2 modify-volume --volume-id vol-0123456789abcdef0 --size 4
aws ec2 describe-volumes-modifications --volume-ids vol-0123456789abcdef0 \
  --query "VolumesModifications[0].{State:ModificationState,Progress:Progress,Target:TargetSize}"
```

- `modify-volume` also accepts `--volume-type`, `--iops` and `--throughput` (e.g. `--volume-type gp3` to convert from gp2).
- The state goes `modifying` → `optimizing` → `completed`. The new size is usable once it reaches `optimizing`.

Then on the instance:

```bash
lsblk                         # nvme1n1 now shows 4G
sudo xfs_growfs -d /data      # XFS: grow to fill the device (takes the mount point)
# ext4 instead:  sudo resize2fs /dev/nvme1n1
df -h /data
```

If the file system is on a **partition** (like the root volume `nvme0n1p1`), grow the partition first: `sudo growpart /dev/nvme0n1 1`, then `sudo xfs_growfs -d /`.

### 3.6 Snapshots

```bash
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0 \
  --description "ch09 data before change" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=ch09-snap},{Key=Project,Value=aws-course}]'
aws ec2 wait snapshot-completed --snapshot-ids snap-0123456789abcdef0
aws ec2 describe-snapshots --owner-ids self \
  --query "Snapshots[].{ID:SnapshotId,Vol:VolumeId,Size:VolumeSize,State:State,Progress:Progress,Started:StartTime}" --output table
```

- `--owner-ids self`: only your snapshots (without it you'd page through public ones too).

Restore into a different AZ, which is how you "move" a volume:

```bash
aws ec2 create-volume --snapshot-id snap-0123456789abcdef0 \
  --availability-zone us-east-1b --volume-type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=ch09-restored},{Key=Project,Value=aws-course}]'
```

Copy to another region (run against the **destination** region):

```bash
aws ec2 copy-snapshot \
  --region us-west-2 \
  --source-region us-east-1 \
  --source-snapshot-id snap-0123456789abcdef0 \
  --description "DR copy of ch09-snap" \
  --encrypted \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Project,Value=aws-course}]'
```

- `--region`: where the copy is created. `--source-region`: where the original lives.
- `--encrypted` (with optional `--kms-key-id`): encrypt the copy, or re-encrypt it with a destination-region key.

Encrypt an unencrypted volume's data: copy its snapshot with `--encrypted` in the same region, then `create-volume --snapshot-id <encrypted copy>`.

### 3.7 Detach and delete

```bash
# on the instance first: sudo umount /data  (and remove the fstab line)
aws ec2 detach-volume --volume-id vol-0123456789abcdef0
aws ec2 wait volume-available --volume-ids vol-0123456789abcdef0
aws ec2 delete-volume --volume-id vol-0123456789abcdef0
aws ec2 delete-snapshot --snapshot-id snap-0123456789abcdef0
```

### 3.8 Data Lifecycle Manager

```bash
aws dlm create-default-role --resource-type snapshot

cat > dlm-policy.json <<'EOF'
{
  "PolicyType": "EBS_SNAPSHOT_MANAGEMENT",
  "ResourceTypes": ["VOLUME"],
  "TargetTags": [{ "Key": "Backup", "Value": "daily" }],
  "Schedules": [{
    "Name": "daily-7",
    "CreateRule": { "Interval": 24, "IntervalUnit": "HOURS", "Times": ["03:00"] },
    "RetainRule": { "Count": 7 },
    "CopyTags": true
  }]
}
EOF

aws dlm create-lifecycle-policy \
  --description "Daily snapshots, keep 7" \
  --state ENABLED \
  --execution-role-arn arn:aws:iam::123456789012:role/AWSDataLifecycleManagerDefaultRole \
  --policy-details file://dlm-policy.json
aws dlm get-lifecycle-policies
```

- `TargetTags`: every volume tagged `Backup=daily` is included automatically.
- `Times` is UTC. `RetainRule.Count`: keep the 7 newest.

### 3.9 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws ec2 describe-volumes` | List and filter volumes |
| `aws ec2 enable-ebs-encryption-by-default` / `get-ebs-encryption-by-default` | Region-wide default encryption |
| `aws ec2 create-volume` | New empty volume or volume from snapshot |
| `aws ec2 attach-volume` / `detach-volume` / `delete-volume` | Attach lifecycle |
| `lsblk`, `file -s`, `mkfs -t xfs`, `mount`, `blkid`, `/etc/fstab` | Prepare and mount on Linux |
| `aws ec2 modify-volume` / `describe-volumes-modifications` | Resize or change type/IOPS online |
| `growpart`, `xfs_growfs`, `resize2fs` | Grow partition and file system |
| `aws ec2 create-snapshot` / `describe-snapshots` / `delete-snapshot` | Snapshot lifecycle |
| `aws ec2 copy-snapshot` | Copy across regions or encrypt |
| `aws dlm create-default-role` / `create-lifecycle-policy` / `get-lifecycle-policies` / `delete-lifecycle-policy` | Automated snapshots |

---

## 4. Hands-on lab

**Goal:** add a data disk to an instance, use it, grow it, back it up, restore it in another AZ, copy it to another region, and clean everything up. Expected cost: a few cents (2–4 GiB volumes for an hour, tiny snapshots).

1. Launch a `t3.micro` with Session Manager access, reusing the role and instance profile pattern from Chapter 08 (recreate `ch08-web-role` / `ch08-web-profile` if you cleaned them up), in AZ `us-east-1a`:

   ```bash
   export AWS_REGION=us-east-1
   SUBNET_ID=$(aws ec2 describe-subnets --filters Name=default-for-az,Values=true Name=availability-zone,Values=us-east-1a \
     --query "Subnets[0].SubnetId" --output text)
   INSTANCE_ID=$(aws ec2 run-instances \
     --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --instance-type t3.micro --subnet-id "$SUBNET_ID" \
     --iam-instance-profile Name=ch08-web-profile \
     --metadata-options HttpTokens=required,HttpEndpoint=enabled \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ch09-lab},{Key=Project,Value=aws-course}]' \
     --query "Instances[0].InstanceId" --output text)
   aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
   ```

2. Enable encryption by default (section 3.2).
3. Create a 2 GiB gp3 volume in `us-east-1a`, save `VOL_ID`, and attach it as `/dev/sdf`:

   ```bash
   VOL_ID=$(aws ec2 create-volume --availability-zone us-east-1a --size 2 --volume-type gp3 \
     --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=ch09-data},{Key=Project,Value=aws-course}]' \
     --query VolumeId --output text)
   aws ec2 wait volume-available --volume-ids "$VOL_ID"
   aws ec2 attach-volume --volume-id "$VOL_ID" --instance-id "$INSTANCE_ID" --device /dev/sdf
   ```

4. Connect with `aws ssm start-session --target "$INSTANCE_ID"`. Run `lsblk`, confirm the empty device, then format, mount at `/data` and add the fstab line (section 3.4).
5. Write test data: `echo "hello EBS $(date)" | sudo tee /data/hello.txt`. Reboot with `sudo reboot`, reconnect, and confirm `/data/hello.txt` is still mounted and readable.
6. From your laptop, grow the volume to 4 GiB (section 3.5). In the session, run `lsblk`, then `sudo xfs_growfs -d /data`, and confirm `df -h /data` shows ~4 GiB.
7. Take a snapshot and save `SNAP_ID`; wait for `completed`.
8. Restore the snapshot as a new volume in `us-east-1b` and save `RESTORED_VOL_ID`. Note that you could not have attached the original volume to an instance in `us-east-1b`.
9. Copy the snapshot to `us-west-2` (section 3.6) and save the returned ID in `DR_SNAP_ID`. Check it with `aws ec2 describe-snapshots --region us-west-2 --snapshot-ids "$DR_SNAP_ID"`.
10. Check the volume's encryption status with `describe-volumes`. It should show `Encrypted: true` because default encryption was on.
11. *(Optional)* Tag the data volume `Backup=daily` and create the DLM policy from section 3.8 (replace the account ID). Look at it with `get-lifecycle-policies`, then note its `PolicyId` for cleanup.

## 5. Cleanup

```bash
# Remove the fstab line first (in the session), so nothing depends on the disk:
#   sudo sed -i '/\/data/d' /etc/fstab && sudo umount /data

aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"

# The data volume is NOT deleted with the instance (DeleteOnTermination is false for volumes you attach later)
aws ec2 wait volume-available --volume-ids "$VOL_ID"
aws ec2 delete-volume --volume-id "$VOL_ID"
aws ec2 delete-volume --volume-id "$RESTORED_VOL_ID"

aws ec2 delete-snapshot --snapshot-id "$SNAP_ID"
aws ec2 delete-snapshot --region us-west-2 --snapshot-id "$DR_SNAP_ID"

# Only if you did step 11:
aws dlm delete-lifecycle-policy --policy-id policy-0123456789abcdef0
```

If you recreated the Chapter 08 role and profile for this lab, delete them with the IAM commands from Chapter 08's cleanup. Leaving encryption by default **on** is recommended and costs nothing.

Verify nothing is left:

```bash
aws ec2 describe-volumes --filters Name=tag:Project,Values=aws-course --query "Volumes[].VolumeId"
aws ec2 describe-snapshots --owner-ids self --query "Snapshots[].SnapshotId"
aws ec2 describe-snapshots --owner-ids self --region us-west-2 --query "Snapshots[].SnapshotId"
```

## 6. Common mistakes

- **Running `mkfs` on a disk that already has data.** Always check with `file -s` or `lsblk -f` first.
- **fstab entries without `nofail`, or with device names instead of UUIDs.** One bad line can stop the instance booting.
- **Growing the volume but not the file system.** `df` still shows the old size until you run `growpart` / `xfs_growfs` / `resize2fs`.
- **Trying to attach a volume across AZs.** Snapshot it and restore in the target AZ.
- **Expecting to shrink a volume.** EBS only grows.
- **Leaving detached volumes behind.** Volumes you attach later default to `DeleteOnTermination=false` and keep billing after the instance is gone.
- **Storing important data on instance store.** It vanishes on stop or host failure.
- **Treating EBS replication as a backup.** Replication protects against hardware failure, not against `rm -rf` or ransomware. Take snapshots.
- **Staying on gp2.** gp3 is cheaper and faster for most sizes; the conversion is online.

## 7. Review questions

1. Your instance is in `us-east-1a`. A colleague's volume with data you need is in `us-east-1c`. How do you get the data onto your instance?
2. A database needs a steady 5,000 IOPS on 200 GiB. Compare gp2 and gp3 for this.
3. You grew a volume from 8 GiB to 20 GiB, but `df -h` still shows 8 GiB. What's missing?
4. You delete the first (full) snapshot in a chain of three incremental snapshots. Can you still restore the third? Why?
5. How do you get an encrypted copy of an existing unencrypted volume?
6. Which storage is appropriate for: (a) a boot disk; (b) a temporary cache that's rebuilt at startup; (c) 10 TiB of log files read sequentially once a day?
7. What does Data Lifecycle Manager use to decide which volumes to snapshot?

<details>
<summary>Answers</summary>

1. Snapshot the volume, create a new volume from the snapshot in `us-east-1a`, then attach it.
2. gp2 gives 3 IOPS/GiB, so 200 GiB = 600 baseline IOPS (bursting to 3,000 temporarily); you'd need ~1,667 GiB of gp2 to sustain 5,000 IOPS. gp3 at 200 GiB gives 3,000 IOPS included; provision 5,000 IOPS for a small extra charge. gp3 is far cheaper.
3. Extending the partition (if any) with `growpart`, and the file system with `xfs_growfs` (XFS) or `resize2fs` (ext4).
4. Yes. AWS keeps any blocks that later snapshots still reference; deleting a snapshot only frees blocks no other snapshot needs.
5. Snapshot it, then copy the snapshot with `--encrypted` (or create a volume from the snapshot with `--encrypted`), and create the new volume from the encrypted snapshot.
6. (a) gp3 EBS. (b) Instance store (or a small gp3 volume if the type has no instance store). (c) st1.
7. Tags on volumes or instances (target tags in the policy).

</details>

## Key takeaways

- EBS volumes are **network-attached, AZ-scoped block disks**; snapshots are **regional** and are how data moves between AZs and regions.
- **gp3 is the default**; io2 for demanding databases; st1/sc1 for cheap sequential bulk data, never for boot.
- Volumes **grow online** but never shrink, and the file system must be extended separately.
- Snapshots are **incremental**, cheap, and the foundation of backup and disaster recovery; automate them with **DLM** or AWS Backup.
- **Enable encryption by default**, and never trust instance store with data you need to keep.

**Previous:** [Chapter 08 · Connecting to and Managing EC2](08-connecting-and-managing-ec2.md)
**Next:** [Chapter 10 · S3 Fundamentals](10-s3-fundamentals.md)
