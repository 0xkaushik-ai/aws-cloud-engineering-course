# Chapter 07 · EC2 Fundamentals

> **Level:** Foundation · **Time:** ~2.5 hours · **Prerequisites:** Chapters 03–06 (a safe account, CLI configured, IAM basics, networking basics)
> **Exam relevance:** Cloud Practitioner, Domain 3 (Cloud Technology and Services) and Domain 4 (Billing, Pricing and Support); foundation for SAA-C03 compute questions

## Learning objectives

By the end of this chapter you can:

- Explain what an EC2 instance really is, and how the Nitro System makes it possible.
- Describe what an AMI contains and why AMIs are regional.
- Decode an instance type name such as `t3.micro`, `m7g.large` or `c6in.xlarge`.
- Explain how burstable (T-family) CPU credits work, and when they bite.
- Choose between On-Demand, Reserved Instances, Savings Plans, Spot and Dedicated options.
- Walk an instance through its lifecycle states and know what you pay for in each.
- Launch, tag, inspect, stop, start and terminate an instance from the AWS CLI.

---

## 1. Theory

### 1.1 What an EC2 instance is

**Amazon EC2 (Elastic Compute Cloud) rents you virtual servers, called instances, that run on AWS hardware in an Availability Zone you choose.**

An instance is a virtual machine: a slice of a physical server's CPU, memory, network and (optionally) local disk, presented to your operating system as if it were a whole computer. You pick:

| Choice | What it decides | Example |
|---|---|---|
| **AMI** (Amazon Machine Image) | The operating system and preinstalled software on the boot disk | Amazon Linux 2023 |
| **Instance type** | How much CPU, memory, network and local storage you get | `t3.micro` = 2 vCPU, 1 GiB RAM |
| **Network placement** | VPC, subnet (and therefore AZ), security groups, public IP or not | Default VPC, `us-east-1a` |
| **Storage** | Root volume size/type and any extra volumes | 8 GiB gp3 root volume |
| **Identity** | Key pair for SSH, IAM instance profile for AWS API access | Chapter 08 |
| **Purchase option** | How you pay | On-Demand, Spot, Savings Plan |

EC2 is **IaaS** (Chapter 01): AWS runs the hardware and hypervisor; you own the guest OS, its patches, the software on it and its firewall rules.

**Analogy:** EC2 is a hotel. The building, plumbing and security guards are AWS's job. You pick the room size (instance type), bring your own luggage (AMI and data), and you are responsible for locking your door (security groups, patches, credentials). You pay per night, or get a discount for booking a year ahead.

### 1.2 Virtualization and the Nitro System

A physical server in an AWS data center might have 96 or more CPU cores and hundreds of GiB of RAM. A **hypervisor** divides that machine into isolated virtual machines so many customers can share it safely (the "resource pooling" characteristic from Chapter 01).

AWS originally used the open-source **Xen** hypervisor. Since 2017 almost all new instance types run on the **AWS Nitro System**, which moves most virtualization work out of software and onto dedicated hardware:

```
   Classic virtualization                   AWS Nitro System
 ┌──────────────────────────┐        ┌──────────────────────────┐
 │  VM 1   VM 2   VM 3      │        │  VM 1   VM 2   VM 3      │
 ├──────────────────────────┤        ├──────────────────────────┤
 │ Hypervisor + "dom0" host │        │ Nitro Hypervisor (thin,  │
 │ OS doing networking,     │        │ only CPU + memory)       │
 │ storage, management      │        ├──────────────────────────┤
 │ (steals host CPU)        │        │ Nitro Cards (hardware):  │
 ├──────────────────────────┤        │  VPC networking, EBS,    │
 │ Physical server          │        │  instance storage, mgmt  │
 └──────────────────────────┘        │ Nitro Security Chip      │
                                     │ Physical server          │
                                     └──────────────────────────┘
```

| Nitro component | Job |
|---|---|
| **Nitro Cards** | Dedicated hardware for VPC networking, EBS access, local NVMe storage and system control |
| **Nitro Security Chip** | Protects the hardware and firmware; no AWS operator can log in to the host |
| **Nitro Hypervisor** | A minimal, KVM-based hypervisor that only manages CPU and memory allocation |

Why it matters to you:

- **Performance:** nearly all of the host's resources go to instances, close to bare-metal speed.
- **Security:** a smaller attack surface and no interactive operator access to the host.
- **Features:** EBS volumes appear as NVMe devices (`/dev/nvme0n1`, Chapter 09), and `.metal` instance types give you the whole physical server with no hypervisor at all.

### 1.3 AMIs: the template for the boot disk

An **AMI** is a template used to launch instances. It contains:

1. One or more **EBS snapshots** (Chapter 09), at minimum the root volume with the OS.
2. A **block device mapping** that says which volumes to create at launch, and their size and type.
3. **Launch permissions**: who may use it (private, shared with specific accounts, or public).
4. Metadata: architecture (`x86_64` or `arm64`), virtualization type, boot mode.

Key facts:

| Fact | Consequence |
|---|---|
| **AMIs are regional.** `ami-0abc...` in `us-east-1` does not exist in `eu-west-1`. | Never hard-code an AMI ID; copy AMIs between regions with `copy-image` |
| **AMI IDs change every time a new version is released.** | Resolve the latest ID at launch time from an SSM public parameter |
| **AMIs have an architecture.** | An `arm64` AMI only runs on Graviton types (`t4g`, `m7g`), an `x86_64` AMI only on Intel/AMD types |
| **You can create your own** from a configured instance (`create-image`). | "Golden images" with your software baked in start faster than installing at boot |

Sources of AMIs: AWS-provided (Amazon Linux, Windows), AWS Marketplace (vendors, sometimes with a license fee), community AMIs (anyone; treat with caution), and your own.

AWS publishes the current Amazon Linux 2023 AMI ID for every region as a **Systems Manager public parameter**:

```
/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64
```

This course always resolves AMIs that way, so commands keep working as AWS releases new images.

### 1.4 Instance types and how to read their names

AWS offers hundreds of instance types. The name tells you almost everything:

```
   m  7  g  .  large               c  6  i  n  .  xlarge
   │  │  │      │                  │  │  │  │      │
   │  │  │      └─ size            │  │  │  │      └─ size
   │  │  └─ attribute: Graviton    │  │  │  └─ attribute: network-optimized
   │  └─ generation 7              │  │  └─ attribute: Intel
   └─ family: general purpose      │  └─ generation 6
                                   └─ family: compute optimized
```

**Families (the first letter or letters):**

| Family | Category | Optimized for | Typical use |
|---|---|---|---|
| **t** | General purpose, burstable | Low baseline CPU with bursts | Dev/test, small websites, the Free Tier |
| **m** | General purpose | Balanced CPU:memory (1:4 GiB) | Application servers, mid-size databases |
| **c** | Compute optimized | High CPU:memory (1:2 GiB) | Batch processing, video encoding, game servers |
| **r**, **x**, **u** | Memory optimized | Lots of RAM (r 1:8, x up to 1:16+) | In-memory caches, large databases, SAP HANA |
| **i**, **d**, **h** | Storage optimized | Fast local NVMe or dense HDD | NoSQL databases, data warehouses, Hadoop |
| **p**, **g**, **inf**, **trn** | Accelerated computing | GPUs or AWS ML chips | ML training/inference, graphics |
| **hpc** | High performance computing | Fast interconnect | Tightly coupled simulations |
| **mac** | macOS | Apple hardware | Building iOS/macOS apps |

**Attribute letters (after the generation number):**

| Letter | Meaning |
|---|---|
| `a` | AMD processor |
| `g` | AWS Graviton (ARM) processor; typically ~20% cheaper per hour than the x86 equivalent |
| `i` | Intel processor |
| `d` | Local NVMe instance store disks included |
| `n` | Enhanced networking bandwidth |
| `e` | Extra memory or storage |
| `z` | High CPU frequency |
| `flex` | "Flex" variant: cheaper, for workloads that don't need full CPU all the time |

**Sizes** scale roughly by doubling: `nano`, `micro`, `small`, `medium`, `large`, `xlarge`, `2xlarge`, `4xlarge` ... `48xlarge`, plus `metal`. Within a family, each step up roughly doubles vCPU, memory and price.

| Type | vCPU | Memory | On-Demand, us-east-1 (approx.) |
|---|---|---|---|
| `t3.micro` | 2 | 1 GiB | ~$0.0104/hr |
| `t3.small` | 2 | 2 GiB | ~$0.0208/hr |
| `m7g.large` | 2 | 8 GiB | ~$0.0816/hr |
| `m7i.large` | 2 | 8 GiB | ~$0.1008/hr |
| `c7g.xlarge` | 4 | 8 GiB | ~$0.145/hr |

Prices change; use the AWS Pricing Calculator or `aws pricing get-products` for current numbers. Note that **one vCPU on x86 is one hyperthread**, half a physical core; on Graviton one vCPU is a full core.

**Newer generation is almost always better value.** An `m7g.large` is faster *and* cheaper than an `m5.large`.

### 1.5 Burstable instances and CPU credits

T-family instances (`t2`, `t3`, `t3a`, `t4g`) are cheap because they don't give you full CPU all the time. Each has a **baseline** CPU level and earns **CPU credits** while running below it.

- **1 CPU credit = one vCPU at 100% for one minute** (or two vCPUs at 50% for a minute, and so on).
- Below baseline, the instance **earns** credits. Above baseline, it **spends** them.
- Credits accrue up to a maximum (24 hours' worth of earnings).

| Type | vCPU | Baseline per vCPU | Credits earned/hour | Max balance |
|---|---|---|---|---|
| `t2.micro` | 1 | 10% | 6 | 144 |
| `t3.micro` | 2 | 10% | 12 | 288 |
| `t3.small` | 2 | 20% | 24 | 576 |
| `t4g.micro` | 2 | 10% | 12 | 288 |

Two credit modes:

| Mode | When credits run out | Default for |
|---|---|---|
| **standard** | CPU is throttled down to baseline. The instance "gets slow". | `t2` |
| **unlimited** | CPU keeps bursting; you pay a surplus charge (about $0.05 per vCPU-hour on Linux) | `t3`, `t3a`, `t4g` |

**Analogy:** a T instance is a phone on a data plan with rollover. Light use builds up a balance for heavy days. In standard mode, when the balance hits zero you're throttled to slow speed; in unlimited mode you keep full speed and get an overage bill.

**When T instances bite:** a web server that sits at 40% CPU all day on a `t3.micro` (baseline 10%) burns credits continuously. In unlimited mode it quietly costs more than an `m`-family instance would; in standard mode it slows to a crawl. Watch the `CPUCreditBalance` CloudWatch metric (Chapter 14), and move steady workloads to `m`, `c` or `r` families.

### 1.6 Purchase options

The same `m7g.large` can cost very different amounts depending on how you buy it.

| Option | Commitment | Discount vs On-Demand | Interruptible? | Best for |
|---|---|---|---|---|
| **On-Demand** | None; billed per second (Linux, 60-second minimum) | 0% | No | Short-term, unpredictable, new workloads |
| **Savings Plans: Compute** | $/hour spend for 1 or 3 years | Up to ~66% | No | Steady spend that may change family, region, or move to Fargate/Lambda |
| **Savings Plans: EC2 Instance** | $/hour for one family in one region, 1 or 3 years | Up to ~72% | No | Steady spend locked to one family and region |
| **Reserved Instances (Standard)** | Specific type/region, 1 or 3 years | Up to ~72% | No | Older model; Savings Plans are usually simpler |
| **Reserved Instances (Convertible)** | Can be exchanged for other types | Up to ~66% | No | Flexibility within RIs |
| **Spot Instances** | None | Up to ~90% | **Yes**, with a 2-minute warning | Fault-tolerant batch, CI runners, stateless workers |
| **Dedicated Instances** | None or reserved | Premium price | No | Hardware not shared with other AWS accounts |
| **Dedicated Hosts** | On-Demand or reserved | Premium price | No | Bring-your-own-license per socket/core (Windows Server, Oracle), compliance |
| **On-Demand Capacity Reservations** | None; you pay whether you use it or not | 0% (combine with Savings Plans) | No | Guaranteeing capacity in an AZ for an event or DR |

Important distinctions for the exam:

- **Reserved Instances and Savings Plans are billing discounts, not servers.** You still launch normal instances; the discount applies automatically to matching usage.
- Payment options for RIs and Savings Plans: **All Upfront** (biggest discount), **Partial Upfront**, **No Upfront**.
- **Spot** uses spare EC2 capacity. The price moves slowly with supply and demand. When AWS needs the capacity back you get a **two-minute interruption notice** and the instance is stopped, hibernated or terminated.
- **Dedicated Instance vs Dedicated Host:** both mean no other customer shares the hardware. Only a Dedicated Host gives you visibility of and control over the physical server's sockets and cores (needed for some licenses).

A typical mature mix: a Savings Plan covers the always-on baseline, On-Demand covers daily peaks, and Spot runs batch jobs.

### 1.7 The instance lifecycle

```
                 run-instances
                      │
                      ▼
                 ┌─────────┐
                 │ pending │
                 └────┬────┘
                      ▼            reboot-instances (stays "running")
   start-instances ┌─────────┐ ◄─────────────┐
   ┌──────────────►│ running │───────────────┘
   │               └─┬─────┬─┘
   │ stop-instances  │     │ terminate-instances
   │                 ▼     ▼
   │        ┌──────────┐  ┌───────────────┐
   │        │ stopping │  │ shutting-down │
   │        └────┬─────┘  └───────┬───────┘
   │             ▼                ▼
   │        ┌─────────┐   ┌────────────┐
   └────────│ stopped │──►│ terminated │  (visible ~1 hour, then gone)
            └─────────┘   └────────────┘
```

| State | Compute billed? | EBS billed? | Notes |
|---|---|---|---|
| `pending` | No | Yes | Booting |
| `running` | **Yes** | Yes | Billed per second |
| `stopping` / `stopped` | No | **Yes** | Root EBS persists; public IPv4 (non-Elastic) is released |
| `shutting-down` / `terminated` | No | Volumes with `DeleteOnTermination=true` are deleted | Irreversible |

**Stop vs terminate:** stopping is like shutting a laptop; the disk survives and you can start it again (usually on different physical hardware, which also "fixes" a failing host). Terminating is throwing the laptop away. Instance store (local NVMe) data is lost on stop as well as terminate (Chapter 09).

**Hibernate** (optional, configured at launch) saves RAM to the encrypted root EBS volume so applications resume where they were.

### 1.8 Tags

A **tag** is a key-value label on an AWS resource: `Name=web-01`, `Environment=dev`, `Owner=alice`, `CostCenter=1234`.

- The `Name` tag is what the console shows in the Name column.
- Up to 50 tags per resource; keys and values are case-sensitive.
- Tags drive **cost allocation** (Chapter 15), **automation** ("stop every instance tagged `Environment=dev` at 7 pm"), and **access control** (IAM conditions such as `aws:ResourceTag/Owner`).
- Tag at creation with `--tag-specifications`, so a resource never exists untagged, and you can tag the instance and its volumes in one go.

A sensible minimum tagging standard: `Name`, `Environment`, `Owner`, `Project`.

### 1.9 What happens when you call run-instances

1. The API checks your IAM permissions and service quotas (vCPU limits per family).
2. EC2 picks a physical host in the subnet's AZ with capacity for that type.
3. EBS volumes are created from the AMI's snapshots.
4. A network interface (ENI) is attached with a private IP from the subnet, plus a public IP if the subnet or request asks for one.
5. The instance enters `pending`, boots, runs cloud-init (and your user data, Chapter 08), and becomes `running`.
6. Status checks (system reachability and instance reachability) must pass before it is truly healthy; this usually takes 1–3 minutes.

---

## 2. Real-world scenario

### "PixelForge" and the render bill

**The company:** PixelForge is a 12-person animation studio. It moved to AWS a year ago by recreating its office servers as EC2 instances, choosing types by guesswork.

**The problem (monthly bill ~$9,400 for EC2):**

- 6 × `m5.2xlarge` render nodes running On-Demand 24/7 ($0.384/hr each ≈ $1,680/month). They render only overnight; CPU averages 8% during the day.
- 1 × `t3.large` running the asset database at a constant 55% CPU. In unlimited mode it racks up surplus credit charges and it still feels sluggish.
- 1 × `r5.4xlarge` license server using 3 GiB of its 128 GiB RAM.
- No tags. Finance can't tell which project costs what. Two forgotten instances from a 2024 test were still running.
- AMI IDs hard-coded in scripts; a new office in Frankfurt couldn't launch anything because the IDs didn't exist in `eu-central-1`.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| Render nodes idle all day | Render jobs moved to **Spot** `c7g.4xlarge` instances launched at night, with checkpointing so an interruption just resumes the frame | Spot, compute-optimized family, Graviton |
| Database starving on a burstable type | Moved to `m7g.large` (steady CPU, no credits) covered by a 1-year **Compute Savings Plan** | Burstable credits, Savings Plans |
| Oversized license server | Right-sized to `t4g.small` (it truly is idle most of the time) | Instance families and sizes |
| No cost visibility | Tagging standard `Project`, `Environment`, `Owner` enforced at launch; forgotten instances found and terminated | Tags |
| Region-specific AMI IDs | Scripts resolve AMIs from SSM public parameters; the custom render AMI is copied to `eu-central-1` | AMIs are regional |

**Outcome:** EC2 spend dropped to about $3,100/month (-67%). Render throughput rose, because Spot made it affordable to run 20 nodes for 4 hours instead of 6 nodes for 12.

**Lesson:** choosing an instance is three decisions, not one: the **family** (what resource is the bottleneck), the **size** (how much of it), and the **purchase option** (how predictable the usage is). Get all three right and the same work costs a third.

---

## 3. Commands

All commands use `us-east-1`. Set it once so you don't repeat `--region`:

```bash
export AWS_REGION=us-east-1
```

### 3.1 Find the latest Amazon Linux 2023 AMI

```bash
aws ssm get-parameters \
  --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query "Parameters[0].Value" --output text
```

- `ssm get-parameters`: reads Systems Manager Parameter Store; AWS publishes public parameters there.
- `--names`: the parameter path for the x86_64 AL2023 image.
- `--query "Parameters[0].Value"`: keep only the AMI ID.
- `--output text`: print it without JSON quotes, so it can go into a variable.

```
ami-0abcdef1234567890
```

Inspect what the AMI is:

```bash
AMI_ID=$(aws ssm get-parameters \
  --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query "Parameters[0].Value" --output text)

aws ec2 describe-images --image-ids "$AMI_ID" \
  --query "Images[0].{Name:Name,Arch:Architecture,Root:RootDeviceName,Size:BlockDeviceMappings[0].Ebs.VolumeSize}" \
  --output table
```

### 3.2 Explore instance types

```bash
aws ec2 describe-instance-types --instance-types t3.micro m7g.large \
  --query "InstanceTypes[].{Type:InstanceType,vCPU:VCpuInfo.DefaultVCpus,MemMiB:MemoryInfo.SizeInMiB,Arch:ProcessorInfo.SupportedArchitectures[0],Burst:BurstablePerformanceSupported}" \
  --output table
```

- `--instance-types`: one or more types to describe.
- `--query`: pick vCPUs, memory, architecture and whether it's burstable.

List every Free Tier eligible type in the region:

```bash
aws ec2 describe-instance-types \
  --filters Name=free-tier-eligible,Values=true \
  --query "InstanceTypes[].InstanceType" --output text
```

Check which AZs offer a type (not every type is in every AZ):

```bash
aws ec2 describe-instance-type-offerings \
  --location-type availability-zone \
  --filters Name=instance-type,Values=t3.micro \
  --query "InstanceTypeOfferings[].Location" --output text
```

### 3.3 Check current Spot prices

```bash
aws ec2 describe-spot-price-history \
  --instance-types c7g.large \
  --product-descriptions "Linux/UNIX" \
  --start-time "$(date -u +%Y-%m-%dT%H:%M:%S)" \
  --query "SpotPriceHistory[].{AZ:AvailabilityZone,Price:SpotPrice}" \
  --output table
```

- `--product-descriptions "Linux/UNIX"`: the OS the price applies to.
- `--start-time` set to now returns the current price per AZ.

### 3.4 Launch an instance

```bash
aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --count 1 \
  --credit-specification CpuCredits=standard \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --tag-specifications \
    'ResourceType=instance,Tags=[{Key=Name,Value=ch07-demo},{Key=Project,Value=aws-course}]' \
    'ResourceType=volume,Tags=[{Key=Name,Value=ch07-demo-root},{Key=Project,Value=aws-course}]' \
  --query "Instances[0].InstanceId" --output text
```

- `--image-id`: the AMI to boot. You can also write `--image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64` and let EC2 resolve the parameter itself.
- `--instance-type t3.micro`: 2 vCPU, 1 GiB.
- `--count 1`: how many identical instances.
- `--credit-specification CpuCredits=standard`: throttle at baseline instead of paying surplus charges (safer for learning).
- `--metadata-options HttpTokens=required`: enforce IMDSv2 (Chapter 08).
- `--tag-specifications`: tag the instance and its volumes at creation.
- No `--subnet-id` or `--security-group-ids`: EC2 uses the default VPC, a default subnet and the default security group. In real work you specify both (Chapter 12).

Wait until it is running, then check status checks:

```bash
aws ec2 wait instance-running --instance-ids i-0123456789abcdef0
aws ec2 wait instance-status-ok --instance-ids i-0123456789abcdef0
```

`wait` polls the API until the condition is true (or fails after ~10 minutes).

### 3.5 Inspect instances

```bash
aws ec2 describe-instances \
  --filters Name=tag:Project,Values=aws-course Name=instance-state-name,Values=pending,running,stopped \
  --query "Reservations[].Instances[].{ID:InstanceId,Name:Tags[?Key=='Name']|[0].Value,Type:InstanceType,State:State.Name,AZ:Placement.AvailabilityZone,PublicIP:PublicIpAddress}" \
  --output table
```

```
---------------------------------------------------------------------------------------
|                                 DescribeInstances                                   |
+------------+-----------------------+------------+---------------+----------+--------+
|     AZ     |          ID           |    Name    |   PublicIP    |  State   |  Type  |
+------------+-----------------------+------------+---------------+----------+--------+
|  us-east-1a|  i-0123456789abcdef0  |  ch07-demo |  3.91.20.15   |  running |t3.micro|
+------------+-----------------------+------------+---------------+----------+--------+
```

- `--filters`: server-side filtering; several values in one filter are OR-ed, separate filters are AND-ed.
- `Tags[?Key=='Name']|[0].Value`: a JMESPath expression that extracts the Name tag.

Other useful views:

```bash
aws ec2 describe-instance-status --instance-ids i-0123456789abcdef0      # status checks
aws ec2 describe-instance-credit-specifications --instance-ids i-0123456789abcdef0
aws ec2 get-console-output --instance-id i-0123456789abcdef0 --latest --output text   # boot log
```

### 3.6 Tag an existing resource

```bash
aws ec2 create-tags --resources i-0123456789abcdef0 \
  --tags Key=Environment,Value=dev Key=Owner,Value=alice
```

- `--resources`: one or more resource IDs (instances, volumes, AMIs, snapshots...).
- `--tags`: one or more `Key=...,Value=...` pairs. Existing keys are overwritten.

### 3.7 Stop, start, change type, terminate

```bash
aws ec2 stop-instances --instance-ids i-0123456789abcdef0
aws ec2 wait instance-stopped --instance-ids i-0123456789abcdef0

aws ec2 modify-instance-attribute --instance-id i-0123456789abcdef0 \
  --instance-type Value=t3.small

aws ec2 start-instances --instance-ids i-0123456789abcdef0
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
```

- Changing instance type requires the instance to be **stopped**.
- The output of stop/start/terminate shows `PreviousState` and `CurrentState`.

### 3.8 Create and remove your own AMI

```bash
aws ec2 create-image --instance-id i-0123456789abcdef0 \
  --name "ch07-golden-$(date +%Y%m%d%H%M)" \
  --description "Chapter 07 demo image" \
  --tag-specifications 'ResourceType=image,Tags=[{Key=Project,Value=aws-course}]' 'ResourceType=snapshot,Tags=[{Key=Project,Value=aws-course}]'
```

- `--name`: must be unique in the account and region.
- By default EC2 reboots the instance for a consistent disk image; `--no-reboot` skips that at the risk of an inconsistent file system.

Deregistering an AMI does **not** delete its snapshots; delete them separately:

```bash
aws ec2 deregister-image --image-id ami-0fedcba9876543210
aws ec2 delete-snapshot --snapshot-id snap-0123456789abcdef0
```

### 3.9 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws ssm get-parameters --names /aws/service/ami-amazon-linux-latest/...` | Resolve the latest Amazon Linux AMI ID |
| `aws ec2 describe-images` | Inspect an AMI |
| `aws ec2 describe-instance-types` | vCPU, memory, architecture, Free Tier eligibility |
| `aws ec2 describe-instance-type-offerings` | Which AZs offer a type |
| `aws ec2 describe-spot-price-history` | Current and historical Spot prices |
| `aws ec2 run-instances` | Launch instances |
| `aws ec2 wait instance-running` / `instance-status-ok` | Block until ready |
| `aws ec2 describe-instances` | List and filter instances |
| `aws ec2 describe-instance-status` | Status checks |
| `aws ec2 create-tags` | Add or overwrite tags |
| `aws ec2 stop-instances` / `start-instances` / `terminate-instances` | Lifecycle actions |
| `aws ec2 modify-instance-attribute --instance-type` | Resize a stopped instance |
| `aws ec2 create-image` / `deregister-image` | Create and remove an AMI |
| `aws ec2 delete-snapshot` | Delete an AMI's leftover snapshot |

---

## 4. Hands-on lab

**Goal:** launch a tagged Free Tier instance, walk it through its lifecycle, resize it, bake an AMI from it, and clean up. Expected cost: a few cents at most (or $0 inside the Free Tier).

1. Set the region and resolve the AMI:

   ```bash
   export AWS_REGION=us-east-1
   AMI_ID=$(aws ssm get-parameters \
     --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --query "Parameters[0].Value" --output text)
   echo "$AMI_ID"
   ```

2. Confirm `t3.micro` (or `t2.micro` if your account's Free Tier lists that instead) is Free Tier eligible, using the command in section 3.2.

3. Launch the instance and save its ID:

   ```bash
   INSTANCE_ID=$(aws ec2 run-instances \
     --image-id "$AMI_ID" --instance-type t3.micro \
     --credit-specification CpuCredits=standard \
     --metadata-options HttpTokens=required,HttpEndpoint=enabled \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ch07-lab},{Key=Project,Value=aws-course}]' \
                          'ResourceType=volume,Tags=[{Key=Name,Value=ch07-lab-root},{Key=Project,Value=aws-course}]' \
     --query "Instances[0].InstanceId" --output text)
   echo "$INSTANCE_ID"
   aws ec2 wait instance-running --instance-ids "$INSTANCE_ID"
   ```

4. Describe it with the table query from section 3.5. Note its AZ, private IP and public IP.
5. Read the boot log with `get-console-output` (it may take a couple of minutes to appear). Find the line where cloud-init finishes.
6. Check the credit mode with `describe-instance-credit-specifications`. It should say `standard`.
7. Add tags `Environment=dev` and `Owner=<your name>` with `create-tags`, then filter `describe-instances` by `tag:Owner`.
8. Stop the instance, wait for `stopped`, and run `describe-instances` again. What happened to the public IP?
9. While stopped, change the type to `t3.small`, start it, and confirm the new type. Stop it again and change it back to `t3.micro` (keeps you in the Free Tier).
10. Create an AMI from the instance (section 3.8), save the image ID in `IMAGE_ID`, and wait for it:

    ```bash
    IMAGE_ID=$(aws ec2 create-image --instance-id "$INSTANCE_ID" \
      --name "ch07-lab-$(date +%Y%m%d%H%M)" \
      --tag-specifications 'ResourceType=image,Tags=[{Key=Project,Value=aws-course}]' 'ResourceType=snapshot,Tags=[{Key=Project,Value=aws-course}]' \
      --query ImageId --output text)
    aws ec2 wait image-available --image-ids "$IMAGE_ID"
    ```

11. Find the snapshot that backs the AMI and save it in `SNAP_ID`:

    ```bash
    SNAP_ID=$(aws ec2 describe-images --image-ids "$IMAGE_ID" \
      --query "Images[0].BlockDeviceMappings[0].Ebs.SnapshotId" --output text)
    echo "$SNAP_ID"
    ```

12. Look up the current Spot price for `t3.micro` in each AZ and compare it to the On-Demand price.

## 5. Cleanup

Run these in the same shell (so the variables are still set). If you lost them, look the IDs up with `describe-instances`, `describe-images --owners self` and `describe-snapshots --owner-ids self`.

```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"

aws ec2 deregister-image --image-id "$IMAGE_ID"
aws ec2 delete-snapshot --snapshot-id "$SNAP_ID"
```

Verify nothing tagged for the course is left running:

```bash
aws ec2 describe-instances \
  --filters Name=tag:Project,Values=aws-course Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query "Reservations[].Instances[].InstanceId" --output text
aws ec2 describe-images --owners self --query "Images[].ImageId" --output text
aws ec2 describe-snapshots --owner-ids self --filters Name=tag:Project,Values=aws-course --query "Snapshots[].SnapshotId" --output text
```

All three should print nothing. The root volume was deleted automatically because its `DeleteOnTermination` flag defaults to `true`.

## 6. Common mistakes

- **Hard-coding AMI IDs.** They differ per region and change with every release. Resolve them from SSM parameters.
- **Thinking "stopped" means free.** Compute stops billing; EBS volumes, Elastic IPs and snapshots keep billing.
- **Running steady workloads on T instances.** A constantly busy `t3` either throttles (standard) or quietly bills surplus credits (unlimited). Use `m`, `c` or `r` for steady load.
- **Mixing architectures.** An `arm64` AMI on an `x86_64` type (or the reverse) fails at launch with an architecture mismatch error.
- **Deregistering an AMI and forgetting its snapshots.** The snapshots keep costing money.
- **Using Spot for things that can't be interrupted** (a single database, a long job without checkpoints).
- **Not tagging.** Untagged resources become "who owns this?" mysteries and impossible cost reports.
- **Buying Reserved Instances before right-sizing.** Commit to the size you need, not the size you guessed.

## 7. Review questions

1. What does each part of `c7gn.2xlarge` mean?
2. A `t3.micro` runs at 30% CPU around the clock in the default credit mode. What happens, and what would you change?
3. Your launch script works in `us-east-1` but fails in `eu-west-1` with "The image id does not exist". Why, and how do you fix it permanently?
4. Which purchase option fits each: (a) a nightly batch job that can restart safely; (b) a database that runs 24/7 for the next three years; (c) a Windows Server license that is priced per physical core?
5. An instance is stopped for a month. What do you still pay for?
6. What is the Nitro System, and name one practical effect you'll see as a user?
7. What's the difference between a Savings Plan and a Spot Instance?

<details>
<summary>Answers</summary>

1. `c` = compute-optimized family, `7` = seventh generation, `g` = Graviton (ARM) processor, `n` = enhanced networking, `2xlarge` = size (8 vCPU).
2. `t3` defaults to unlimited mode. Baseline is 10% per vCPU, so it spends credits continuously and is billed surplus charges. Move it to a non-burstable family (for example `m7g.medium` or `m7g.large`), or a larger T size whose baseline exceeds 30%.
3. AMI IDs are regional. Resolve the ID at launch from the SSM public parameter (or `resolve:ssm:` in `--image-id`), and copy custom AMIs to each region with `copy-image`.
4. (a) Spot. (b) A Savings Plan (or Reserved Instance), 3-year term. (c) A Dedicated Host.
5. The EBS volumes (and any snapshots, and Elastic IP addresses). Compute is not billed while stopped.
6. AWS's hardware-offloaded virtualization platform (Nitro Cards, Security Chip, lightweight hypervisor). Effects: near bare-metal performance, EBS volumes showing up as NVMe devices, `.metal` instance types.
7. A Savings Plan is a billing commitment ($/hour for 1 or 3 years) that discounts normal, uninterruptible instances. Spot is spare capacity sold at a deep discount that AWS can reclaim with a two-minute notice.

</details>

## Key takeaways

- An EC2 instance is a virtual server built from an **AMI** (what's on the disk) and an **instance type** (how big the machine is), placed in a subnet in one AZ.
- Read instance names as **family, generation, attributes, size**; newer generations and Graviton usually give the best price-performance.
- **Burstable T instances** run on credits: great for spiky, light workloads, wrong for steady load.
- Pay **On-Demand** for the unknown, **Savings Plans/RIs** for the steady baseline, **Spot** for interruptible work.
- **Stopped is not free**, terminated is forever, and everything should be **tagged** at creation.

**Previous:** [Chapter 06 · Networking Basics for the Cloud](06-networking-basics.md)
**Next:** [Chapter 08 · Connecting to and Managing EC2](08-connecting-and-managing-ec2.md)
