# Chapter 01 · What Cloud Computing Is, and Why AWS

> **Level:** Foundation · **Time:** ~1.5 hours · **Prerequisites:** none
> **Exam relevance:** Cloud Practitioner, Domain 1 (Cloud Concepts)

## Learning objectives

By the end of this chapter you can:

- Explain cloud computing in one sentence and in five minutes.
- Name the five essential characteristics of cloud computing.
- Tell IaaS, PaaS, SaaS and serverless apart, with an AWS example of each.
- Compare public, private, hybrid and multi-cloud deployment.
- Explain the shared responsibility model and who secures what.
- Install the AWS CLI and run your first command.

---

## 1. Theory

### 1.1 The one-sentence definition

**Cloud computing is renting computing resources (servers, storage, databases, networking, software) over the internet, on demand, and paying only for what you use.**

Before the cloud, a company that wanted to launch a website had to:

1. Estimate peak traffic months in advance.
2. Buy servers (often $5,000 to $20,000 each).
3. Rent space in a data center, or build a server room, with power, cooling and physical security.
4. Wait weeks for delivery, then install, cable and configure.
5. Keep paying for that capacity even when nobody was using it.

With the cloud, the same company runs one command and has a server in under a minute. When traffic drops, it switches the server off and stops paying.

### 1.2 The five essential characteristics (NIST definition)

The US National Institute of Standards and Technology (NIST SP 800-145) defines cloud computing by five traits. If a service lacks one of these, it's not really "cloud".

| Characteristic | What it means | AWS example |
|---|---|---|
| **On-demand self-service** | You provision resources yourself, instantly, without talking to a person | Launch an EC2 instance from the console or CLI |
| **Broad network access** | Resources are reachable over the network from many kinds of devices | Reach your S3 files from a laptop, a phone or a server |
| **Resource pooling** | The provider serves many customers from shared hardware, isolated from each other | Your EC2 instance may share a physical host with other customers' instances |
| **Rapid elasticity** | Capacity grows and shrinks quickly, often automatically | An Auto Scaling group adds servers during a traffic spike |
| **Measured service** | Usage is metered and you pay for what you consume | EC2 is billed per second, S3 per GB-month, Lambda per request |

### 1.3 Service models: who manages what

Think of a stack of layers. The question each model answers is **where does your responsibility stop and the provider's begin?**

```
                On-premises   IaaS          PaaS          SaaS
Applications    YOU           YOU           YOU           provider
Data            YOU           YOU           YOU           provider*
Runtime         YOU           YOU           provider      provider
Middleware      YOU           YOU           provider      provider
Operating sys.  YOU           YOU           provider      provider
Virtualization  YOU           provider      provider      provider
Servers         YOU           provider      provider      provider
Storage         YOU           provider      provider      provider
Networking      YOU           provider      provider      provider
* you still own your data and decide who can access it
```

- **IaaS (Infrastructure as a Service):** you rent virtual machines, disks and networks. You manage the OS and everything above it. *AWS: EC2, EBS, VPC.*
- **PaaS (Platform as a Service):** you hand over your code and the platform runs it. *AWS: Elastic Beanstalk, App Runner, RDS (managed database).*
- **SaaS (Software as a Service):** you use finished software. *AWS: Amazon WorkMail, Amazon Chime; outside AWS: Gmail, Salesforce.*
- **Serverless / FaaS (Function as a Service):** you upload a single function; AWS runs it only when an event triggers it and bills per millisecond. *AWS: Lambda.*

**Analogy (pizza as a service):** on-premises is making pizza at home from scratch. IaaS is buying a frozen pizza and baking it in your oven. PaaS is ordering delivery. SaaS is eating out at a restaurant.

### 1.4 Deployment models

| Model | Description | When to use |
|---|---|---|
| **Public cloud** | Infrastructure owned and run by a provider, shared by many customers | Most new workloads; startups; anything that needs to scale fast |
| **Private cloud** | Cloud-style infrastructure dedicated to one organization (e.g. OpenStack, VMware) | Strict regulation, special hardware, data that legally can't leave the building |
| **Hybrid cloud** | On-premises and public cloud connected and used together | Gradual migration; keeping legacy systems on-prem while new work goes to AWS |
| **Multi-cloud** | Using more than one public provider (AWS + Azure + GCP) | Avoiding lock-in, using best-of-breed services, acquisitions |

AWS supports hybrid through services like **AWS Outposts** (AWS hardware in your data center), **Direct Connect** (a private network link) and **Storage Gateway**.

### 1.5 Six advantages of cloud computing (the AWS list)

AWS frames the business case as six advantages. Expect these on the Cloud Practitioner exam.

1. **Trade fixed expense for variable expense.** Pay for what you use instead of buying servers up front (CapEx → OpEx).
2. **Benefit from massive economies of scale.** AWS buys hardware by the million, so its per-unit cost is lower than yours could ever be.
3. **Stop guessing capacity.** Scale up or down as needed instead of over-buying "just in case".
4. **Increase speed and agility.** New resources in minutes, not weeks, so teams can experiment cheaply.
5. **Stop spending money running data centers.** Focus on your product, not on racking servers.
6. **Go global in minutes.** Deploy in regions around the world with a few clicks.

### 1.6 CapEx vs OpEx

- **CapEx (capital expenditure):** big up-front purchases of physical assets that depreciate over years. Example: buying 50 servers for $500,000.
- **OpEx (operational expenditure):** ongoing pay-as-you-go spending. Example: $8,000 a month for the equivalent EC2 capacity.

Finance teams often prefer OpEx because it ties cost to actual usage and needs no large up-front cash. But OpEx is not automatically cheaper. A badly managed cloud account can cost more than owning hardware. That's why cost control (Chapter 15) is a core skill.

### 1.7 The shared responsibility model

This is the most important security concept in AWS, and you'll come back to it in every level of this course.

> **AWS is responsible for security *of* the cloud. You are responsible for security *in* the cloud.**

| AWS is responsible for | You are responsible for |
|---|---|
| Physical data centers, guards, power, cooling | Your data, and who can access it |
| Hardware: servers, storage, network devices | IAM users, roles and permissions |
| The hypervisor that isolates customers | Guest operating system patches (on EC2) |
| The global network between regions | Security group and firewall rules |
| Managed service infrastructure | Encryption settings (turning it on, managing keys) |
| | Application code and its vulnerabilities |

The split **moves with the service model**. On EC2 (IaaS) you patch the OS. On RDS (managed) AWS patches the database engine, but you still control who can connect. On Lambda you don't see an OS at all, but your code and its permissions are still yours.

**Most real AWS breaches are on the customer's side of the line:** public S3 buckets, leaked access keys, over-permissive IAM policies, open security groups. AWS's own infrastructure is rarely the weak point.

### 1.8 Why AWS?

| Provider | Approx. market share (2025) | Strengths |
|---|---|---|
| **AWS** | ~30% | Largest service catalog (200+ services), most mature, largest community and job market |
| Microsoft Azure | ~20–22% | Strong in enterprises already using Microsoft (Active Directory, Office 365, .NET) |
| Google Cloud | ~12–13% | Strong in data analytics, machine learning, Kubernetes |

We start with AWS because it has the most jobs, the deepest documentation and the most mature certification path. And the concepts transfer: an EC2 instance is an Azure VM is a GCP Compute Engine instance. Learn one provider well and the others take weeks, not months.

AWS launched publicly in 2006 with S3 and SQS; EC2 followed later that year. Its customers range from startups to Netflix, Airbnb, NASA and many government agencies.

### 1.9 How you interact with AWS

There are four ways to work with AWS. All four call the same underlying **AWS APIs**.

1. **AWS Management Console:** the web interface. Good for learning and exploring.
2. **AWS CLI (Command Line Interface):** commands in a terminal. Good for speed, scripting and repeatability. *This course uses it heavily.*
3. **SDKs:** libraries for Python (boto3), JavaScript, Go, Java and more, for calling AWS from your code.
4. **Infrastructure as Code:** CloudFormation, Terraform and CDK describe infrastructure in files. Covered in the Professional level.

Every action in any of these is an authenticated, signed API request. That's why AWS can log every action (CloudTrail, Chapter 14) and control every action (IAM, Chapter 05).

---

## 2. Real-world scenario

### "ShopFast" and the Black Friday problem

**The company:** ShopFast is an online store with 20 employees. Its site runs on 4 physical servers in a rented rack in a local data center.

**The problem:**

- Normal traffic: ~2,000 visitors an hour. The 4 servers sit at about 15% CPU.
- Black Friday traffic: ~60,000 visitors an hour. Last year the site crashed for 3 hours, losing an estimated $90,000 in sales.
- To survive Black Friday on its own hardware, ShopFast would need ~30 servers. That's around $300,000, for capacity used a few days a year.
- One server's disk failed in March; replacing it took 4 days.

**The cloud solution:**

| Problem | Cloud answer | Characteristic used |
|---|---|---|
| Huge, rare traffic peaks | Auto Scaling grows from 2 to 30 servers when needed, then back down | Rapid elasticity |
| $300,000 up-front purchase | Pay per second only during the peak | Measured service; CapEx → OpEx |
| 4-day hardware replacement | A failed instance is replaced automatically in minutes | On-demand self-service, resource pooling |
| Customers in Europe complain about slowness | Add a copy of the site in the Frankfurt region | Go global in minutes |

**What stays ShopFast's responsibility** (shared responsibility in action):

- Patching the OS on its EC2 servers.
- Not exposing its database to the internet.
- Protecting its admin passwords and AWS access keys with MFA.
- Encrypting customer data.

**Outcome:** normal months cost roughly the same as before. Black Friday costs a few thousand dollars extra for one week, instead of $300,000 in hardware or $90,000 in lost sales.

**Lesson:** the cloud doesn't just change where servers live. It changes the economics. You stop buying for the worst day of the year.

---

## 3. Commands

In this chapter you install the AWS CLI and run your first read-only commands. Creating a safe account and configuring credentials properly is covered in Chapter 03. If you don't have credentials yet, install the CLI now and come back to the API commands after Chapter 03.

### 3.1 Install AWS CLI v2

**Linux (x86_64):**

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

- `curl ... -o awscliv2.zip`: download the official installer.
- `unzip`: extract it.
- `sudo ./aws/install`: install to `/usr/local/aws-cli` and link `aws` into `/usr/local/bin`.

**macOS:**

```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

**Windows (PowerShell):**

```powershell
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

### 3.2 Verify the installation

```bash
aws --version
```

Expected output (the version number will differ):

```
aws-cli/2.x.x Python/3.x.x Linux/6.x exe/x86_64
```

If you see `command not found`, open a new terminal or check that `/usr/local/bin` is on your `PATH`.

### 3.3 Explore the CLI's built-in help

```bash
aws help                      # top-level help: lists all services
aws ec2 help                  # every EC2 command
aws ec2 describe-regions help # one command, with all its options
```

Every AWS CLI command has the same shape:

```
aws <service> <operation> [--options]
     │          │
     │          └── an API action, e.g. describe-instances, create-bucket
     └── e.g. ec2, s3, iam, sts
```

### 3.4 First API calls (after Chapter 03 credentials)

**Who am I?** The single most useful debugging command in AWS:

```bash
aws sts get-caller-identity
```

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/alice"
}
```

It tells you which account and which identity your CLI is using. Run it whenever something fails with "Access Denied".

**List all regions available to your account:**

```bash
aws ec2 describe-regions --query "Regions[].RegionName" --output table
```

- `--query`: a JMESPath filter that keeps only the region names.
- `--output table`: prints a readable table. Other options: `json` (default), `text`, `yaml`.

**List the Availability Zones in your current region:**

```bash
aws ec2 describe-availability-zones --query "AvailabilityZones[].ZoneName" --output text
```

**List the AWS services you've used and what they cost this month** (needs billing permissions; Chapter 15 explains it fully):

```bash
aws ce get-cost-and-usage \
  --time-period Start=$(date +%Y-%m-01),End=$(date -d tomorrow +%Y-%m-%d) \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

On macOS, replace `date -d tomorrow +%Y-%m-%d` with `date -v+1d +%Y-%m-%d`.

### 3.5 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws --version` | Check that the CLI is installed |
| `aws help` / `aws <service> help` | Built-in documentation |
| `aws sts get-caller-identity` | Show which account and identity you're using |
| `aws ec2 describe-regions` | List regions |
| `aws ec2 describe-availability-zones` | List AZs in the current region |
| `aws ce get-cost-and-usage` | Show spending by service |

---

## 4. Hands-on lab

**Goal:** install the CLI and map the cloud concepts to things you can see.

1. Install AWS CLI v2 (section 3.1) and confirm with `aws --version`.
2. Run `aws ec2 help` and find three commands whose names start with `describe-`.
3. Fill in this table from memory, then check it against section 1.3:

   | Service | IaaS, PaaS, SaaS or serverless? | Who patches the OS? |
   |---|---|---|
   | EC2 | | |
   | RDS | | |
   | Lambda | | |
   | Elastic Beanstalk | | |

4. Write three sentences describing a company you know (or invent one) that would benefit from the cloud, using at least two of the five NIST characteristics.
5. *(After Chapter 03)* Come back and run `aws sts get-caller-identity` and `aws ec2 describe-regions --output table`.

## 5. Cleanup

Nothing to clean up. This chapter creates no AWS resources, and every command in it is read-only.

## 6. Common mistakes

- **Thinking the cloud is automatically cheaper.** It's cheaper when you manage it. Forgotten resources keep billing.
- **Thinking AWS secures everything.** It secures the infrastructure. Your data, permissions and configurations are yours (shared responsibility).
- **Installing AWS CLI v1.** It's outdated. Always use v2 (`aws --version` should start with `aws-cli/2`).
- **Learning the console only.** The console is good for exploring, but real teams automate with the CLI and IaC. Build the CLI habit now.

## 7. Review questions

1. Name the five essential characteristics of cloud computing.
2. A company runs its own database on EC2. Who patches the database software? Who would patch it if they used RDS instead?
3. What is the difference between CapEx and OpEx? Give an example of each.
4. Which deployment model fits a bank that must keep customer data on-premises but wants to use AWS for its public website?
5. Which command tells you which AWS identity your CLI is using?
6. Is Lambda IaaS, PaaS, SaaS or serverless? What do you still manage when you use it?

<details>
<summary>Answers</summary>

1. On-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.
2. On EC2, the customer patches it. On RDS, AWS patches the database engine (the customer chooses the maintenance window and still controls access).
3. CapEx is an up-front purchase of assets (buying servers). OpEx is ongoing pay-as-you-go spending (monthly EC2 bill).
4. Hybrid cloud.
5. `aws sts get-caller-identity`.
6. Serverless (FaaS). You still manage your code, its dependencies, its IAM permissions and your data.

</details>

## Key takeaways

- The cloud is rented, on-demand, metered computing; it turns big up-front purchases into pay-as-you-go spending.
- Service models differ in where your responsibility stops: IaaS → PaaS → SaaS hands over more and more.
- **AWS secures the cloud; you secure what you put in it.**
- Everything in AWS is an API call, which is why it can all be automated, logged and controlled.

**Next:** [Chapter 02 · AWS Global Infrastructure](02-aws-global-infrastructure.md)
