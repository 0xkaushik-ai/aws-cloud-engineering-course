# Chapter 02 · AWS Global Infrastructure

> **Level:** Foundation · **Time:** ~2 hours · **Prerequisites:** Chapter 01
> **Exam relevance:** Cloud Practitioner, Domain 3 (Cloud Technology and Services: global infrastructure)

## Learning objectives

By the end of this chapter you can:

- Explain what a Region, an Availability Zone and a data center are, and how they relate.
- Describe edge locations, Regional Edge Caches, Local Zones, Wavelength Zones and Outposts, and when each is used.
- Choose a Region for a workload using the four factors: compliance, latency, price and service availability.
- Classify a service as global, regional or zonal, and explain why that matters for design.
- Read and write Amazon Resource Names (ARNs) and Region codes.
- List Regions and AZs from the CLI, including AZ IDs, and tell AZ names and AZ IDs apart.

---

## 1. Theory

### 1.1 The physical reality behind "the cloud"

The cloud is somebody else's computers, and AWS has a lot of them. They are organized in a strict hierarchy so that a failure in one place does not take down another.

```
AWS global network (private fiber backbone)
│
├── Region: us-east-1 (N. Virginia)
│   ├── Availability Zone: us-east-1a  ── one or more data centers
│   ├── Availability Zone: us-east-1b  ── one or more data centers
│   ├── ... (us-east-1 has 6 AZs)
│   └── Local Zones attached to the region (e.g. us-east-1-bos-1a, Boston)
│
├── Region: eu-central-1 (Frankfurt)
│   └── AZs eu-central-1a, -1b, -1c
│
└── Edge locations / PoPs (600+ worldwide), used by CloudFront, Route 53, Global Accelerator, Shield
```

As of late 2026 AWS runs 35+ Regions with 110+ Availability Zones and announces new ones every year. The exact numbers change; check the "AWS Global Infrastructure" page or run the commands in section 3 rather than memorizing counts.

### 1.2 Regions

A **Region** is a separate geographic area (Frankfurt, Tokyo, São Paulo) that contains at least three Availability Zones.

Key properties:

| Property | What it means for you |
|---|---|
| **Isolated** | Regions are independent. An outage in `us-east-1` should not affect `eu-west-1`. |
| **Data stays put** | AWS does not move your data out of a Region unless you tell it to (replication, copying, a global service). This is the basis of data residency compliance. |
| **Separate endpoints** | Each regional service has its own API endpoint per Region, e.g. `ec2.eu-west-1.amazonaws.com`. |
| **Separate resources** | An EC2 instance launched in `us-east-1` is invisible when your CLI points at `eu-west-1`. This is the number-one "where did my server go?" moment for beginners. |
| **Different prices** | The same t3.micro costs different amounts in different Regions. |
| **Different services** | New services usually launch in a few large Regions first. |

**Region codes** follow the pattern `<area>-<direction>-<number>`:

| Code | Name | Notes |
|---|---|---|
| `us-east-1` | US East (N. Virginia) | Oldest and largest; new services land here first; home of global-service control planes (IAM, billing, CloudFront certs) |
| `us-east-2` | US East (Ohio) | Often slightly cheaper alternative to us-east-1 |
| `us-west-2` | US West (Oregon) | Popular, wide service coverage |
| `eu-west-1` | Europe (Ireland) | Largest EU Region |
| `eu-central-1` | Europe (Frankfurt) | Common for German data residency |
| `ap-southeast-1` | Asia Pacific (Singapore) | |
| `ap-northeast-1` | Asia Pacific (Tokyo) | |
| `sa-east-1` | South America (São Paulo) | Typically one of the most expensive |
| `me-central-1` | Middle East (UAE) | Opt-in Region |

**Opt-in Regions.** Regions launched after March 2019 (for example `af-south-1`, `ap-east-1`, `eu-south-1`, `me-central-1`) are disabled by default. You must enable them in the account before you can use them. This limits blast radius: an attacker with stolen keys can't quietly spin up miners in a Region you never look at, unless it's enabled.

**Partitions.** Regions are grouped into partitions that are completely separate (separate accounts, separate IAM):

| Partition | ARN prefix | Example Regions |
|---|---|---|
| Standard AWS | `arn:aws:` | us-east-1, eu-west-1, ... |
| AWS GovCloud (US) | `arn:aws-us-gov:` | us-gov-west-1, us-gov-east-1 |
| China | `arn:aws-cn:` | cn-north-1 (Beijing), cn-northwest-1 (Ningxia) |
| European Sovereign Cloud | `arn:aws-eusc:` | eusc-de-east-1 (Brandenburg) |

You won't touch the non-standard partitions in this course, but you'll see the prefix in every ARN.

### 1.3 Availability Zones

An **Availability Zone (AZ)** is one or more discrete data centers with redundant power, networking and cooling, inside a Region.

- AZs in a Region are physically separated (AWS states "many kilometers", within about 100 km of each other) so a fire, flood or power failure in one is unlikely to hit another.
- They are close enough to be linked by high-bandwidth, low-latency private fiber: typically single-digit milliseconds round trip, which allows synchronous replication (e.g. RDS Multi-AZ).
- **High availability in AWS means spreading across AZs.** If you run one server in one AZ, an AZ outage takes you down. Run two servers in two AZs behind a load balancer and you survive it.

**Analogy:** a Region is a city. Each AZ is a separate hospital in that city, with its own generator and water supply. A power cut on one side of town closes one hospital, not all of them.

#### AZ names vs AZ IDs

AZ names like `us-east-1a` are **shuffled per account**. Your `us-east-1a` might be my `us-east-1c`. AWS does this so that everyone picking "a" doesn't overload one physical zone.

The **AZ ID** (e.g. `use1-az1`) is the same physical zone for every account. Use AZ IDs when you coordinate across accounts, for example when sharing subnets or aligning a vendor's PrivateLink endpoint with your own subnets.

| Account | AZ name | AZ ID (physical) |
|---|---|---|
| Account A | us-east-1a | use1-az4 |
| Account B | us-east-1a | use1-az1 |
| Account B | us-east-1c | use1-az4 |

### 1.4 The edge: edge locations and Regional Edge Caches

**Edge locations** (also called Points of Presence, PoPs) are small sites in hundreds of cities, many more than there are Regions. You cannot launch an EC2 instance in one. They run a fixed set of services that benefit from being close to users:

| Service at the edge | What it does there |
|---|---|
| **Amazon CloudFront** | Caches your content (images, video, HTML, API responses) near users |
| **Amazon Route 53** | Answers DNS queries from the nearest location |
| **AWS Global Accelerator** | Lets user traffic enter the AWS backbone at the nearest edge, then rides private fiber to your Region |
| **AWS Shield / AWS WAF** | Absorbs and filters attacks at the edge, before they reach your origin |
| **Lambda@Edge / CloudFront Functions** | Runs small pieces of code at the edge |

**Regional Edge Caches** sit between edge locations and your origin. They have larger caches, so content that has fallen out of a small edge cache can still be served without going all the way back to your S3 bucket or server.

```
User in Lisbon ──► Edge location (Lisbon) ──► Regional Edge Cache (e.g. Paris area) ──► Origin: S3 in us-east-1
                    cache hit? serve (~10 ms)    cache hit? serve                         cache miss: fetch (~90 ms)
```

### 1.5 Extending AWS closer to users: Local Zones, Wavelength, Outposts

Sometimes even the nearest Region is too far, or the data cannot leave a building. AWS offers three ways to put AWS compute closer:

| Option | Where it lives | Who owns the building | Typical latency to users | Use case |
|---|---|---|---|---|
| **Local Zones** | AWS infrastructure in a large metro (Los Angeles, Boston, Lagos...) attached to a parent Region | AWS | Single-digit ms to users in that city | Video editing, real-time gaming, live media, local data residency |
| **Wavelength Zones** | AWS compute inside a telecom carrier's 5G network (e.g. Verizon) | Carrier | Very low from mobile devices (traffic never leaves the carrier network) | AR/VR, connected vehicles, mobile game streaming |
| **AWS Outposts** | AWS-managed racks or servers in **your** data center | You | LAN latency to your on-prem systems | Data that must stay on-premises, low latency to factory or hospital systems, hybrid cloud |

Local Zones and Wavelength Zones appear in the CLI as extra "zones" with zone type `local-zone` or `wavelength-zone`. You opt in to their **zone group** (e.g. `us-east-1-bos-1`) and then create a subnet in them from a VPC in the parent Region.

Outposts are ordered from AWS, shipped and installed on-site, and managed by AWS remotely. You use the familiar EC2, EBS, ECS and RDS APIs; the resources just run on hardware in your building.

### 1.6 Choosing a Region: the four factors

Evaluate in this order. The first one can rule Regions out entirely.

| # | Factor | Question to ask | Example |
|---|---|---|---|
| 1 | **Compliance / data residency** | Does law or a contract require the data to stay in a country or bloc? | A German health insurer chooses `eu-central-1` (Frankfurt) because of GDPR and national health-data rules |
| 2 | **Latency (proximity to users)** | Where are most users? | A Brazilian e-commerce site picks `sa-east-1` (São Paulo) despite its higher price |
| 3 | **Service availability** | Does the Region offer every service and instance type you need? | A team needing a newly launched AI service may be forced to `us-east-1` or `us-west-2` at first |
| 4 | **Price** | Among the remaining candidates, which is cheapest? | A batch workload with no latency needs runs in `us-east-2` or `us-east-1` for lower prices |

**Rule of thumb for learners:** use `us-east-1`. It has every service, the lowest prices for most of them, and all documentation examples assume it. But be aware it is also the busiest Region and has historically had some of the most visible outages, so production teams often prefer `us-east-2` or `us-west-2`.

Approximate price differences (on-demand Linux, illustrative, check the pricing page for current figures):

| Region | t3.micro per hour | Relative |
|---|---|---|
| us-east-1 | ~$0.0104 | 1.00x |
| eu-west-1 | ~$0.0114 | ~1.10x |
| ap-northeast-1 | ~$0.0136 | ~1.30x |
| sa-east-1 | ~$0.0168 | ~1.60x |

### 1.7 Global, regional and zonal services

Every AWS service lives at one of three scopes. Knowing the scope tells you where the resource exists, what fails with what, and which `--region` flag matters.

| Scope | Meaning | Examples | Design consequence |
|---|---|---|---|
| **Global** | One instance of the service for the whole account (control plane is usually in us-east-1) | IAM, Organizations, Route 53 (hosted zones), CloudFront distributions, WAF for CloudFront, Global Accelerator | Create once; works everywhere |
| **Regional** | Resource exists in one Region, AWS spreads it across AZs for you | S3 buckets, DynamoDB tables, Lambda functions, SQS queues, VPCs, ELB load balancers, API Gateway | Resilient to an AZ failure automatically; not to a Region failure |
| **Zonal** | Resource exists in exactly one AZ | EC2 instances, EBS volumes, subnets, RDS single-AZ instances, NAT gateways (zonal mode) | You must deploy into multiple AZs yourself for high availability |

**S3 is the classic trap.** The bucket namespace is global (bucket names must be unique across all AWS accounts), and the console shows "Global" at the top of the S3 page, but each bucket and its data live in exactly one Region.

**IAM is the opposite trap.** Users and roles are global. There is no `--region` for them, and creating a user in "eu-west-1" is meaningless.

### 1.8 Amazon Resource Names (ARNs)

Every AWS resource has a globally unique identifier called an ARN. You use ARNs in IAM policies, in CLI commands and when connecting services together.

```
arn:partition:service:region:account-id:resource-type/resource-id
 │     │        │       │         │              │
 │     │        │       │         │              └── e.g. instance/i-0abc123, user/alice, function:my-fn
 │     │        │       │         └── 12-digit account ID (empty for some global resources)
 │     │        │       └── region code (empty for global services like IAM, S3 buckets)
 │     │        └── service namespace: ec2, s3, iam, lambda...
 │     └── aws, aws-cn, aws-us-gov
 └── always "arn"
```

Real examples, notice which fields are empty:

| Resource | ARN |
|---|---|
| EC2 instance (zonal, regional ARN) | `arn:aws:ec2:us-east-1:123456789012:instance/i-0abcd1234ef567890` |
| IAM user (global: no region) | `arn:aws:iam::123456789012:user/alice` |
| S3 bucket (no region, no account) | `arn:aws:s3:::my-company-logs` |
| S3 object | `arn:aws:s3:::my-company-logs/2026/01/app.log` |
| Lambda function | `arn:aws:lambda:eu-west-1:123456789012:function:resize-image` |
| SNS topic | `arn:aws:sns:us-east-1:123456789012:billing-alerts` |

The resource part uses either `/` or `:` as a separator, depending on the service. Copy ARNs from command output rather than typing them by hand.

### 1.9 The AWS global network

Between Regions, AWS runs its own private fiber backbone (redundant 100 GbE+ links, many undersea cables). Traffic between your resources in two AWS Regions travels on this backbone, not on the public internet. Services like Global Accelerator and CloudFront let **user** traffic join the backbone at the nearest edge instead of crossing the public internet the whole way, which reduces jitter and packet loss.

---

## 2. Real-world scenario

### "MedLink" goes international

**The company:** MedLink is a telemedicine startup in Berlin with 120,000 patients in Germany. Its video-consultation app runs on 6 EC2 instances in `us-east-1`, because that's where the first developer's tutorial pointed.

**The problems:**

- A data protection audit flags that German patient records are stored in the United States. MedLink's hospital partners threaten to cancel contracts worth EUR 1.4 million a year.
- Video calls from Germany have ~95 ms round-trip latency to Virginia, causing noticeable lag.
- All 6 instances are in `us-east-1a`. A 40-minute AZ power event last year took the whole service down.
- MedLink is launching in Brazil next quarter with an expected 30,000 patients.
- A hospital in Munich wants an on-site deployment for its imaging system, which produces 2 TB of scans a day that must not leave the hospital.

**The solution:**

| Problem | Infrastructure choice | Factor / concept |
|---|---|---|
| German data in the US | Move the German workload to `eu-central-1` (Frankfurt) | Compliance / data residency |
| 95 ms latency | Frankfurt gives ~10-15 ms from most of Germany | Latency |
| Single-AZ outage | Spread instances across `eu-central-1a`, `-1b`, `-1c` behind a load balancer; RDS Multi-AZ | Zonal services need multi-AZ design |
| Brazil launch | A separate stack in `sa-east-1`; Brazilian data stays in Brazil (LGPD) | Compliance plus latency, accepting ~60% higher price |
| Static assets (JS, images) slow worldwide | CloudFront in front of S3 | Edge locations |
| Munich imaging data can't leave the building | AWS Outposts rack in the hospital, managed from `eu-central-1` | Outposts / hybrid |
| IAM users created "in us-east-1" | No change needed: IAM is global | Global services |

**Outcome:** the audit finding is closed, call latency drops by ~85%, and the next AZ event (eight months later) causes zero downtime because two of three AZs keep serving. The Brazil stack costs about $1,900 a month more than the same stack would in `us-east-1`, which the team accepts as the price of legal compliance and good latency.

**Lesson:** the Region is the first architectural decision you make and one of the hardest to change later. Pick it for compliance first, users second, services third and price last. Then design across AZs from day one.

---

## 3. Commands

All commands in this chapter are read-only except the S3 commands in 3.6, which the lab uses. Credentials come from Chapter 03; if you haven't configured them yet, read along and return later, or use AWS CloudShell in the console (it is pre-authenticated).

### 3.1 List Regions

```bash
aws ec2 describe-regions --output table
```

- `describe-regions`: returns the Regions **enabled** for your account by default.
- `--output table`: human-readable table.

To include opt-in Regions you haven't enabled, and see their status:

```bash
aws ec2 describe-regions \
  --all-regions \
  --query "Regions[].[RegionName,OptInStatus]" \
  --output table
```

- `--all-regions`: include disabled Regions too.
- `--query "Regions[].[RegionName,OptInStatus]"`: JMESPath projection; for every Region, keep two fields.
- `OptInStatus` is one of `opt-in-not-required` (always on), `opted-in` or `not-opted-in`.

Example output (truncated):

```
-----------------------------------------------
|               DescribeRegions               |
+-----------------+---------------------------+
|  ap-south-1     |  opt-in-not-required      |
|  af-south-1     |  not-opted-in             |
|  eu-central-1   |  opt-in-not-required      |
|  me-central-1   |  not-opted-in             |
|  us-east-1      |  opt-in-not-required      |
+-----------------+---------------------------+
```

Show only Regions that need opting in:

```bash
aws ec2 describe-regions --all-regions \
  --filters Name=opt-in-status,Values=not-opted-in \
  --query "Regions[].RegionName" --output text
```

- `--filters Name=opt-in-status,Values=not-opted-in`: server-side filter on the opt-in status.

### 3.2 Region opt-in status with the Account API

```bash
aws account list-regions --region-opt-status-contains ENABLED DISABLED --output table
aws account get-region-opt-status --region-name af-south-1
```

- `list-regions`: lists Regions with their opt status from the AWS Account Management API.
- `--region-opt-status-contains`: one or more of `ENABLED`, `ENABLING`, `DISABLING`, `DISABLED`, `ENABLED_BY_DEFAULT`.
- `get-region-opt-status --region-name`: status of one Region.

Enabling a Region is `aws account enable-region --region-name af-south-1`. Don't run it unless you need that Region; it takes several minutes and widens your attack surface.

### 3.3 List Availability Zones, with names and IDs

```bash
aws ec2 describe-availability-zones \
  --region us-east-1 \
  --query "AvailabilityZones[].[ZoneName,ZoneId,ZoneType,State]" \
  --output table
```

- `--region us-east-1`: override the default Region for this one command.
- `ZoneName` (e.g. `us-east-1a`) is per-account; `ZoneId` (e.g. `use1-az6`) is physical and identical across accounts.
- `ZoneType` is `availability-zone`, `local-zone` or `wavelength-zone`.

Example output:

```
----------------------------------------------------------------
|                  DescribeAvailabilityZones                   |
+-------------+-----------+---------------------+--------------+
|  us-east-1a |  use1-az6 |  availability-zone  |  available   |
|  us-east-1b |  use1-az1 |  availability-zone  |  available   |
|  us-east-1c |  use1-az2 |  availability-zone  |  available   |
|  us-east-1d |  use1-az4 |  availability-zone  |  available   |
|  us-east-1e |  use1-az3 |  availability-zone  |  available   |
|  us-east-1f |  use1-az5 |  availability-zone  |  available   |
+-------------+-----------+---------------------+--------------+
```

### 3.4 Discover Local Zones and Wavelength Zones

```bash
aws ec2 describe-availability-zones \
  --region us-east-1 \
  --all-availability-zones \
  --filters Name=zone-type,Values=local-zone \
  --query "AvailabilityZones[].[ZoneName,GroupName,OptInStatus]" \
  --output table
```

- `--all-availability-zones`: include zones you haven't opted in to (Local and Wavelength Zones).
- `--filters Name=zone-type,Values=local-zone`: only Local Zones. Use `wavelength-zone` for Wavelength.
- `GroupName`: the zone group you opt in to, e.g. `us-east-1-bos-1`.

Opting in (not needed for the lab; shown so you recognize it):

```bash
aws ec2 modify-availability-zone-group \
  --region us-east-1 \
  --group-name us-east-1-bos-1 \
  --opt-in-status opted-in
```

Opting in is free. You pay only for resources you launch there.

### 3.5 Query AWS's own infrastructure catalog via SSM public parameters

AWS publishes metadata about Regions and services as public Systems Manager parameters.

```bash
# Full name of a Region
aws ssm get-parameter \
  --name /aws/service/global-infrastructure/regions/eu-central-1/longName \
  --query "Parameter.Value" --output text
# Europe (Frankfurt)

# Is a service available in a Region? (lists services offered in ap-southeast-2)
aws ssm get-parameters-by-path \
  --path /aws/service/global-infrastructure/regions/ap-southeast-2/services \
  --query "Parameters[].Value" --output text | tr '\t' '\n' | sort | head -20

# In which Regions is a given service available? (e.g. Amazon Bedrock)
aws ssm get-parameters-by-path \
  --path /aws/service/global-infrastructure/services/bedrock/regions \
  --query "Parameters[].Value" --output text
```

- `get-parameter --name`: read one parameter.
- `get-parameters-by-path --path`: read every parameter under a path. The CLI paginates automatically.
- `tr '\t' '\n'`: text output is tab-separated; this puts one value per line.

This is the scriptable way to answer "is service X available in Region Y?" (factor 3 in section 1.6).

### 3.6 See regional vs global in action

```bash
# Global: IAM has no region; this returns the same result whatever --region you pass
aws iam list-users --query "Users[].Arn" --region eu-west-1

# Regional: instances in one region are invisible from another
aws ec2 describe-instances --region us-east-1 --query "Reservations[].Instances[].InstanceId"
aws ec2 describe-instances --region eu-west-1 --query "Reservations[].Instances[].InstanceId"

# S3: global namespace, regional bucket
aws s3api create-bucket \
  --bucket my-region-demo-123456789012 \
  --region eu-west-1 \
  --create-bucket-configuration LocationConstraint=eu-west-1

aws s3api get-bucket-location --bucket my-region-demo-123456789012
```

- `create-bucket --bucket`: the name must be globally unique and lowercase; appending your account ID is a common trick.
- `--create-bucket-configuration LocationConstraint=eu-west-1`: required for every Region **except** `us-east-1` (where you must omit it).
- `get-bucket-location`: returns `{"LocationConstraint": "eu-west-1"}`. For `us-east-1` it returns `null`, for historical reasons.

### 3.7 Measure latency to Regions from your machine

```bash
for r in us-east-1 eu-west-1 eu-central-1 ap-northeast-1 sa-east-1; do
  t=$(curl -o /dev/null -s -w "%{time_connect}" "https://ec2.$r.amazonaws.com/ping")
  echo "$r ${t}s"
done
```

- `curl -o /dev/null -s`: discard the body, no progress bar.
- `-w "%{time_connect}"`: print only the TCP connect time, a rough round-trip measurement.
- `ec2.<region>.amazonaws.com`: the regional EC2 endpoint; any regional endpoint works.

### 3.8 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws ec2 describe-regions [--all-regions]` | List Regions and opt-in status |
| `aws account list-regions` / `get-region-opt-status` | Region opt status via the Account API |
| `aws ec2 describe-availability-zones [--all-availability-zones]` | List AZs, Local Zones, Wavelength Zones with names and IDs |
| `aws ec2 modify-availability-zone-group` | Opt in to a Local or Wavelength zone group |
| `aws ssm get-parameter --name /aws/service/global-infrastructure/...` | Region names, service availability |
| `aws s3api create-bucket --create-bucket-configuration LocationConstraint=<r>` | Create a bucket in a specific Region |
| `aws s3api get-bucket-location` | Show which Region a bucket lives in |

---

## 4. Hands-on lab

**Goal:** explore AWS's footprint from the CLI and prove to yourself which services are global, regional and zonal.

1. List every Region with its opt-in status (section 3.1). Count how many are `opt-in-not-required`.
2. List the AZs in `us-east-1` with their AZ IDs (section 3.3). Write down which AZ ID your `us-east-1a` maps to. If a classmate does the same, compare: there's a good chance yours differ.
3. List the Local Zones attached to `us-east-1` and `us-west-2` (section 3.4). Pick one and note its `GroupName`.
4. Use the SSM public parameters (section 3.5) to find the long name of `ap-south-1` and check whether `bedrock` is available in `sa-east-1`.
5. Run the latency loop (section 3.7). Which Region is closest to you? Is it the one you expected?
6. Create an S3 bucket in `eu-west-1` (section 3.6; replace `123456789012` with your account ID from `aws sts get-caller-identity --query Account --output text`). Then:
   - Run `aws s3api get-bucket-location` on it.
   - Run `aws s3api list-buckets --query "Buckets[].Name" --region ap-northeast-1`. The bucket appears even though you asked Tokyo: listing is global, the bucket is regional.
7. Write the ARN of your bucket and the ARN of your own identity (from `aws sts get-caller-identity`). Label each field (partition, service, region, account, resource).
8. Choose a Region for this fictional workload and justify it using the four factors: a Canadian bank's internal reporting tool, used by 300 staff in Toronto, with data that must stay in Canada.

## 5. Cleanup

The only resource the lab creates is the S3 bucket. Delete it (it must be empty first; `--force` empties and deletes it):

```bash
aws s3 rb s3://my-region-demo-123456789012 --force --region eu-west-1
```

Verify it's gone:

```bash
aws s3api head-bucket --bucket my-region-demo-123456789012
# Expected: An error occurred (404) ... Not Found
```

If you opted in to a Local Zone group in section 3.4, you can opt back out (only possible when no resources exist in it):

```bash
aws ec2 modify-availability-zone-group --region us-east-1 \
  --group-name us-east-1-bos-1 --opt-in-status not-opted-in
```

## 6. Common mistakes

- **"My instance disappeared."** It didn't; your CLI or console is pointed at a different Region. Check the Region selector in the top-right of the console and `aws configure get region`.
- **Running everything in one AZ.** A single EC2 instance, or several in the same AZ, is not highly available. AWS spreads regional services across AZs for you, but zonal resources are your job.
- **Assuming `us-east-1a` is the same physical place in every account.** Use AZ IDs when it matters.
- **Choosing a Region on price alone.** A cheaper Region that violates data residency rules is the most expensive choice you can make.
- **Forgetting that S3 buckets are regional.** The namespace is global, the data is not. Cross-Region access costs data transfer and adds latency.
- **Adding a `LocationConstraint` for `us-east-1`.** `create-bucket` fails with `InvalidLocationConstraint`; omit the configuration for that Region.
- **Enabling opt-in Regions you don't use.** Each enabled Region is one more place an attacker with stolen keys can hide resources.

## 7. Review questions

1. What is the minimum number of AZs in a standard AWS Region, and why does AWS separate them physically?
2. A team runs two EC2 instances in `us-east-1a` behind a load balancer. Are they highly available? What would you change?
3. Classify each as global, regional or zonal: IAM role, EBS volume, S3 bucket, Lambda function, Route 53 hosted zone, subnet.
4. What is the difference between the AZ name `us-east-1a` and the AZ ID `use1-az1`?
5. A game studio needs under 10 ms latency for players on 5G phones. Which AWS infrastructure option fits best?
6. In the ARN `arn:aws:iam::123456789012:role/app-role`, why is the Region field empty?
7. List the four Region-selection factors in the order you should evaluate them.

<details>
<summary>Answers</summary>

1. Three. Physical separation means a localized disaster (fire, flood, power failure) affects only one AZ, so applications spread across AZs keep running.
2. No. Both are in one AZ, so an AZ failure takes both down. Place them in at least two different AZs (e.g. `us-east-1a` and `us-east-1b`).
3. IAM role: global. EBS volume: zonal. S3 bucket: regional. Lambda function: regional. Route 53 hosted zone: global. Subnet: zonal.
4. The name is a per-account label that AWS shuffles between accounts; the ID identifies the same physical AZ in every account.
5. AWS Wavelength Zones, which place compute inside the carrier's 5G network.
6. IAM is a global service, so its resources aren't tied to a Region.
7. Compliance/data residency, latency to users, service availability, price.

</details>

## Key takeaways

- **Region > Availability Zone > data center.** Regions are isolated from each other; AZs are isolated from each other but close enough for synchronous replication.
- Edge locations serve CloudFront, Route 53, Global Accelerator and Shield; you can't run EC2 there. Local Zones, Wavelength and Outposts extend AWS compute closer to users or into your own building.
- Choose a Region by **compliance, latency, service availability, then price**.
- Know each service's scope: global (IAM, Route 53, CloudFront), regional (S3, Lambda, VPC), zonal (EC2, EBS, subnets). Zonal means multi-AZ is your job.
- ARNs identify every resource: `arn:partition:service:region:account:resource`.

**Previous:** [Chapter 01 · What Cloud Computing Is, and Why AWS](01-what-is-cloud-and-why-aws.md)

**Next:** [Chapter 03 · Setting Up Your Account Safely](03-setting-up-your-account-safely.md)
