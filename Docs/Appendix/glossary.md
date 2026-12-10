# Glossary

About 190 terms used in this course, in alphabetical order. Each entry gives a short definition and where the topic is taught.

Chapter codes: **F** = Foundation, **A** = Associate, **P** = Professional, **S** = Senior, followed by the chapter number. For example *F05* is [Foundation chapter 05](../01-Foundation/05-iam-fundamentals.md), *A07* is Associate chapter 07, *S02* is Senior chapter 02. *Lab 1-3* and *Capstone* refer to the level labs.

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Z](#z)

---

## A

- **Access key** — A long-lived credential pair (access key ID + secret) for an IAM user, used by the CLI and SDKs. Prefer roles and temporary credentials. *F05*
- **ACM (AWS Certificate Manager)** — Issues and renews public TLS certificates for free for use on ALB, CloudFront and API Gateway. *A03, A10*
- **ADR (Architecture Decision Record)** — A short document recording one design decision, its context, the options considered and the consequences. *S15*
- **Alias record** — A Route 53 extension to DNS that points a name (including the zone apex) at an AWS resource such as an ALB or CloudFront distribution, at no query charge. *A05*
- **ALB (Application Load Balancer)** — A layer-7 (HTTP/HTTPS) load balancer that routes by host, path, header and more to target groups. *A03*
- **AMI (Amazon Machine Image)** — A template (root volume snapshot plus metadata) used to launch EC2 instances. *F07*
- **API Gateway** — A managed service for publishing REST, HTTP and WebSocket APIs in front of Lambda, HTTP backends or AWS services. *A12*
- **ARN (Amazon Resource Name)** — The globally unique identifier of an AWS resource, e.g. `arn:aws:s3:::my-bucket`. *F05*
- **Athena** — Serverless SQL over data in S3, billed by data scanned. *S07*
- **Aurora** — AWS's cloud-native MySQL- and PostgreSQL-compatible database with shared distributed storage across three AZs. *A06*
- **Auto Scaling group (ASG)** — A set of EC2 instances kept at a desired count between min and max, replaced when unhealthy and scaled by policies. *A04*
- **Availability Zone (AZ)** — One or more discrete data centers with independent power and networking inside a Region. *F02*

## B

- **Backup (AWS Backup)** — A central service to schedule, retain and copy backups across services, accounts and Regions. *S06*
- **Bastion host** — A hardened instance used as a jump point into private networks. Largely replaced by Session Manager. *F08*
- **Blast radius** — How much of the system is affected when one component fails or one credential is compromised. Accounts, cells and Regions limit it. *S01, S02*
- **Blue/green deployment** — Running the new version alongside the old and switching traffic over, keeping the old for fast rollback. *P15*
- **Block Public Access (S3)** — Account- and bucket-level settings that override any policy or ACL that would make S3 data public. *F11*
- **Bucket policy** — A resource-based JSON policy attached to an S3 bucket. *F11*
- **Budget (AWS Budgets)** — A cost or usage threshold that sends alerts, or triggers actions, when actual or forecast spend crosses it. *F15*
- **Burstable instance** — A T-family EC2 instance that earns CPU credits while idle and spends them under load. *F07*

## C

- **Canary deployment** — Sending a small percentage of traffic to a new version, watching metrics, then increasing or rolling back. *P15*
- **CDK (AWS Cloud Development Kit)** — Defines infrastructure in a programming language and synthesizes CloudFormation templates. *P03*
- **Cell-based architecture** — Splitting a system into independent, identical copies (cells) that each serve a subset of customers, to limit blast radius. *S05, S13*
- **Chaos engineering** — Deliberately injecting failures in a controlled experiment to find weaknesses before real outages do. *S13*
- **CIDR** — Notation for an IP range, such as `10.0.0.0/16`; the suffix is the number of fixed network bits. *F06*
- **CloudFormation** — AWS's native infrastructure-as-code service: templates in YAML/JSON deployed as stacks. *P01*
- **CloudFront** — AWS's content delivery network, caching content at edge locations close to users. *A10*
- **CloudTrail** — Records API calls made in an account (who did what, when, from where). *F14*
- **CloudWatch** — Metrics, alarms, dashboards and logs for AWS resources and applications. *F14, A15*
- **CloudWatch Logs Insights** — An interactive query language for searching and aggregating CloudWatch Logs. *A15*
- **Cold start** — The extra latency when Lambda must create a new execution environment before running a request. *A11*
- **Compute Savings Plan** — A commitment to a dollar-per-hour spend on compute in exchange for a discount across EC2, Fargate and Lambda. *F15, S08*
- **Config (AWS Config)** — Records resource configuration history and evaluates it against rules for compliance. *P11, S11*
- **Conformance pack** — A bundle of AWS Config rules and remediations deployed as one unit. *S11*
- **Container** — A packaged application with its dependencies, running isolated on a shared kernel. *P05*
- **Control Tower** — A managed service that sets up and governs a multi-account landing zone with guardrails. *S14*
- **Cost allocation tag** — A tag activated in Billing so that costs can be grouped by it in Cost Explorer and reports. *F15, S08*
- **Cost Explorer** — A tool and API for viewing and forecasting AWS spend by service, account, tag and more. *F15*
- **CUR (Cost and Usage Report)** — The most detailed billing data, delivered to S3 for analysis with Athena or BI tools. AWS now also offers it through Data Exports. *S08*

## D

- **Data lake** — A central store (usually S3) holding raw and curated data in open formats for many consumers. *S07*
- **Dead-letter queue (DLQ)** — A queue that receives messages that failed processing too many times, for inspection and replay. *A13*
- **Defense in depth** — Layering independent controls so that one failure does not expose the system. *S10*
- **Direct Connect** — A dedicated private network connection from your premises to AWS. *S04*
- **Disaster recovery (DR)** — The strategy and processes to restore service after a large failure, measured by RPO and RTO. *S06*
- **DMS (Database Migration Service)** — Migrates and continuously replicates databases into AWS, homogeneous or heterogeneous. *S12*
- **DNS** — The system that translates names like `example.com` into IP addresses. *F06, A05*
- **DynamoDB** — AWS's serverless key-value and document NoSQL database with single-digit-millisecond latency. *A07*
- **DynamoDB global table** — A DynamoDB table replicated across Regions with multi-active writes. *A07, S05*

## E

- **EBS (Elastic Block Store)** — Network-attached block volumes for EC2, bound to one AZ. *F09*
- **EC2 (Elastic Compute Cloud)** — Virtual servers (instances) in the cloud. *F07*
- **ECR (Elastic Container Registry)** — A private registry for container images. *P05*
- **ECS (Elastic Container Service)** — AWS's container orchestrator; runs tasks on EC2 or Fargate. *P06*
- **Edge location** — A CloudFront/Route 53 point of presence close to users, separate from Regions. *F02, A10*
- **EFS (Elastic File System)** — Managed NFS file storage that many instances can mount across AZs. *F09 (compared with EBS), S06*
- **EKS (Elastic Kubernetes Service)** — Managed Kubernetes control plane on AWS. *P07*
- **Elastic IP** — A static public IPv4 address you own in your account and can move between instances. *F07*
- **ElastiCache** — Managed in-memory caching with Redis-compatible engines (including Valkey) or Memcached. *A08*
- **Encryption at rest / in transit** — Protecting stored data (e.g. KMS-encrypted volumes) and data on the network (TLS). *F11, P10*
- **Envelope encryption** — Encrypting data with a data key, then encrypting that data key with a KMS key. *P10*
- **Eventual consistency** — Reads may briefly return stale data after a write; all replicas converge. *A07*
- **EventBridge** — A serverless event bus that routes events by pattern to targets, plus schedules. *A13*
- **Explicit deny** — A `Deny` statement in any applicable policy; it always overrides an allow. *F05, A14*

## F

- **Failover routing** — A Route 53 policy that answers with a secondary record when the primary's health check fails. *A05, S05*
- **Fargate** — Serverless compute for containers: you define tasks, AWS runs the hosts. *P06*
- **Fault isolation boundary** — A unit (AZ, Region, account, cell) designed so failures do not spread beyond it. *S01, S05*
- **Federation** — Letting users sign in to AWS with identities from an external identity provider via SAML or OIDC. *S03*
- **FinOps** — The practice of making cloud spend visible, owned and optimized by engineering, finance and business together. *S08*
- **Flow Logs (VPC)** — Records of IP traffic metadata through network interfaces, subnets or VPCs. *F12*

## G

- **Gateway endpoint** — A free VPC endpoint for S3 and DynamoDB that works through route table entries. *A02*
- **Glue** — Serverless data integration: crawlers, the Data Catalog and Spark ETL jobs. *S07*
- **Golden AMI** — A pre-hardened, pre-patched base image that teams launch from. *P14*
- **GuardDuty** — Threat detection that analyzes CloudTrail, VPC Flow Logs, DNS logs and more for malicious activity. *P11*
- **Guardrail** — A preventive (SCP) or detective (Config rule) control applied across accounts. *S02, S14*

## H

- **Health check** — A periodic probe (by ELB, Route 53 or an ASG) that decides whether a target is healthy. *A03, A05*
- **Hosted zone** — A Route 53 container for the DNS records of one domain, public or private. *A05*
- **Hybrid cloud** — Running workloads across on-premises infrastructure and a public cloud, connected by network. *F01, S04*

## I

- **IaC (Infrastructure as Code)** — Defining infrastructure in versioned files and deploying it with tools, not by hand. *P01*
- **IAM (Identity and Access Management)** — Controls who can authenticate to AWS and what they are authorized to do. *F05*
- **IAM Identity Center** — The recommended way to give people access to many AWS accounts with single sign-on (formerly AWS SSO). *S03*
- **IAM role** — An identity with permissions but no long-term credentials, assumed by services or users to get temporary credentials. *F05, A14*
- **Idempotency** — An operation that has the same effect whether applied once or many times; essential for retries. *A13, P08*
- **IMDSv2** — The session-token version of the EC2 Instance Metadata Service; protects against SSRF credential theft. *F07*
- **Incident response** — The prepared process to detect, contain, eradicate and recover from security events. *S10*
- **Inspector** — Scans EC2 instances, container images and Lambda functions for software vulnerabilities. *P11*
- **Instance profile** — The container that delivers an IAM role to an EC2 instance. *F05, F07*
- **Interface endpoint (PrivateLink)** — An ENI in your subnet that privately reaches an AWS or partner service; billed hourly. *A02*
- **Internet gateway (IGW)** — The VPC component that allows traffic between public subnets and the internet. *F12, A01*

## J

- **JMESPath** — The query language behind the CLI `--query` option. *F04*
- **JSON policy document** — The format of IAM, bucket, key and other policies: Version plus a list of Statements. *F05*

## K

- **Key policy** — The resource policy on a KMS key; without it allowing access, IAM policies alone cannot use the key. *P10*
- **Kinesis Data Streams** — A managed, ordered, replayable stream for real-time data, divided into shards. *S07*
- **KMS (Key Management Service)** — Creates and controls encryption keys and integrates with most AWS services. *P10*
- **Kubernetes** — An open-source container orchestrator; on AWS, typically run as EKS. *P07*

## L

- **Lambda** — Serverless functions that run code in response to events, billed per request and duration. *A11*
- **Landing zone** — A well-architected multi-account baseline with identity, logging, networking and guardrails. *S14*
- **Latency-based routing** — A Route 53 policy that answers with the Region giving the user the lowest latency. *A05, S05*
- **Launch template** — A versioned EC2 launch configuration (AMI, type, network, user data) used by ASGs. *A04*
- **Least privilege** — Granting only the permissions needed for a task, nothing more. *F05*
- **Lifecycle policy (S3)** — Rules that transition objects to cheaper storage classes or expire them. *A09*
- **Listener** — The ELB component that checks for connections on a port and protocol and applies rules. *A03*
- **Log retention** — How long CloudWatch Logs keeps data; the default is to never expire. *F14, A15*

## M

- **Management account** — The account that creates an AWS Organization and pays its bill; keep workloads out of it. *S02*
- **Metric filter** — Turns matching log lines into a CloudWatch metric that can be alarmed on. *A15*
- **MFA (Multi-factor authentication)** — A second factor (app, hardware key) beyond the password. *F03*
- **MGN (Application Migration Service)** — Block-level replication service for lift-and-shift server migration to EC2. *S12*
- **Microservices** — An architecture of small independently deployable services communicating over APIs or events. *P06, S01*
- **Multi-AZ** — Running a resource with a standby or replicas in another AZ for automatic failover. *F13, A06*
- **Multi-region active-active** — Serving traffic from two or more Regions at once, each able to take all load. *S05*

## N

- **NACL (Network ACL)** — A stateless subnet-level firewall with ordered allow and deny rules. *F12*
- **NAT gateway** — Lets instances in private subnets start outbound internet connections; billed per hour and per GB. *A01*
- **Network Firewall** — A managed stateful network firewall and IPS for VPC traffic. *P12*
- **NLB (Network Load Balancer)** — A layer-4 (TCP/UDP/TLS) load balancer with very high throughput and static IPs per AZ. *A03*

## O

- **Observability** — The ability to understand internal state from outputs: metrics, logs and traces. *P13*
- **OIDC (OpenID Connect)** — An identity protocol on top of OAuth 2.0; used for federation and for CI systems such as GitHub Actions to assume roles without keys. *P04, S03*
- **On-Demand** — Pay-by-the-second (or hour) EC2 pricing with no commitment. *F07*
- **OpenTelemetry** — A vendor-neutral standard and SDKs for traces, metrics and logs; AWS ships the ADOT distribution. *P13*
- **Organizations (AWS Organizations)** — Groups accounts into OUs under one payer with central policies. *S02*
- **Organizational unit (OU)** — A folder of accounts in an organization to which policies are attached. *S02*
- **Origin** — The source CloudFront fetches content from, such as an S3 bucket or ALB. *A10*
- **Origin Access Control (OAC)** — Lets CloudFront read a private S3 bucket without making it public. *A10*

## P

- **Parameter Store** — The SSM key-value store for configuration and SecureString secrets. *P09*
- **Peering (VPC peering)** — A private, non-transitive connection between two VPCs. *A02*
- **Permission boundary** — A managed policy that sets the maximum permissions an IAM user or role can have. *A14*
- **Pilot light** — A DR strategy keeping core data replicated and minimal infrastructure ready to scale up in the recovery Region. *S06*
- **Placement group** — Controls how instances are placed on hardware: cluster, spread or partition. *F07*
- **Point-in-time recovery (PITR)** — Restoring a database to any second within its retention window. *F13, A07*
- **Postmortem** — A blameless written analysis of an incident with timeline, causes and action items. *S13, S15*
- **Presigned URL** — A time-limited URL granting temporary access to a specific S3 object. *F11*
- **Principal** — The entity (user, role, service, account) making a request or named in a resource policy. *F05*
- **Private subnet** — A subnet without a route to an internet gateway. *F12, A01*
- **Provisioned concurrency** — Pre-initialized Lambda execution environments that remove cold starts for a fee. *A11*

## Q

- **Quota (Service Quota)** — A per-account, per-Region limit on resources or API rates; many are adjustable. *S09*

## R

- **RDS (Relational Database Service)** — Managed relational databases (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2). *F13*
- **Read replica** — An asynchronously replicated, read-only copy of a database for scaling reads or DR. *A06*
- **Region** — A geographic area containing multiple AZs; most services are regional. *F02*
- **Reserved Instance (RI)** — A 1- or 3-year commitment to an instance configuration for a discount. *F15, S08*
- **Resource-based policy** — A policy attached to a resource (bucket, queue, key) that names which principals may access it. *F11, A14*
- **Rightsizing** — Matching instance types and sizes to actual usage. *S08*
- **Rollback** — Returning to the previous known-good version after a bad deployment. *P15*
- **Root user** — The account owner identity with unrestricted access; protect with MFA and do not use daily. *F03*
- **Route 53** — AWS's DNS service: domains, hosted zones, routing policies and health checks. *A05*
- **Route table** — Rules that decide where traffic from a subnet goes. *F12*
- **RPO (Recovery Point Objective)** — The maximum acceptable data loss, measured in time. *S06*
- **RTO (Recovery Time Objective)** — The maximum acceptable time to restore service. *S06*

## S

- **S3 (Simple Storage Service)** — Object storage with very high durability, organized in buckets. *F10*
- **S3 storage classes** — Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier tiers: trade access cost and speed for storage price. *F10, A09*
- **SAML 2.0** — An XML-based federation standard used by corporate identity providers. *S03*
- **Savings Plans** — Commitment-based discounts on compute spend (Compute or EC2 Instance Savings Plans). *F15, S08*
- **SCP (Service Control Policy)** — An Organizations policy that sets the maximum permissions for accounts in an OU; it grants nothing. *S02*
- **Secrets Manager** — Stores, encrypts and rotates secrets such as database passwords. *P09*
- **Security group** — A stateful, instance-level (ENI) virtual firewall with allow rules only. *F12*
- **Security Hub** — Aggregates security findings and runs posture checks against standards. *P11*
- **Serverless** — Running code and services without managing servers, with scaling and billing per use. *A11, P08*
- **Session Manager** — SSM feature for shell access to instances without SSH keys or open inbound ports. *F08*
- **Shared responsibility model** — AWS secures the cloud; you secure what you put in it. *F01*
- **Shield** — DDoS protection: Standard is automatic and free; Advanced adds response team and cost protection. *P12*
- **SLA / SLO / SLI** — Agreement (contractual), objective (internal target) and indicator (measured value) for reliability. *P13, S01*
- **SNS (Simple Notification Service)** — Pub/sub messaging that fans out to email, SMS, SQS, Lambda and HTTP. *A13*
- **Spot Instance** — Spare EC2 capacity at a large discount that AWS can reclaim with a two-minute warning. *F07, S08*
- **SQS (Simple Queue Service)** — A fully managed message queue; standard (at-least-once) or FIFO. *A13*
- **SSM (AWS Systems Manager)** — Operations toolkit: Session Manager, Run Command, Patch Manager, Parameter Store, Automation. *P14*
- **Stack (CloudFormation)** — A set of resources created and managed together from one template. *P01*
- **Stateful vs stateless firewall** — Stateful tracks connections and allows return traffic automatically (security groups); stateless needs both directions allowed (NACLs). *F12*
- **Step Functions** — A serverless workflow orchestrator using state machines. *P08*
- **STS (Security Token Service)** — Issues temporary credentials, for example via `AssumeRole`. *A14*
- **Subnet** — A range of IP addresses in a VPC, inside a single AZ. *F12, A01*

## T

- **Tag** — A key-value label on a resource, used for cost allocation, automation and access control (ABAC). *F15*
- **Target group** — A set of targets (instances, IPs, Lambda) that a load balancer routes to and health-checks. *A03*
- **Target tracking policy** — An ASG policy that adjusts capacity to keep a metric near a target value. *A04*
- **Terraform** — HashiCorp's multi-cloud infrastructure-as-code tool, using HCL and a state file. *P02*
- **Terraform state** — The file mapping Terraform resources to real infrastructure; store remotely and lock it. *P02*
- **Throttling** — Rejecting requests above a rate limit (API Gateway, AWS APIs, DynamoDB); clients should back off and retry. *A12, S09*
- **Toil** — Manual, repetitive operational work that scales with the service and should be automated. *P14, S14*
- **Transit Gateway** — A regional hub that connects many VPCs and on-premises networks transitively. *S04*
- **Trust policy** — The resource policy on an IAM role that says who may assume it. *F05, A14*
- **TTL (Time to live)** — How long DNS resolvers or caches keep an answer; also DynamoDB's automatic item expiry. *A05, A07*

## U

- **User data** — A script passed to an EC2 instance that runs at first boot. *F07*

## V

- **Versioning (S3)** — Keeps every version of every object, protecting against overwrite and deletion. *A09*
- **Visibility timeout** — How long an SQS message is hidden from other consumers after being received. *A13*
- **VPC (Virtual Private Cloud)** — Your logically isolated network in a Region. *F12, A01*
- **VPC endpoint** — Private connectivity from a VPC to AWS services without the internet (gateway or interface). *A02*
- **VPN (Site-to-Site)** — An encrypted IPsec tunnel over the internet between your network and a VPC or Transit Gateway. *S04*

## W

- **WAF (Web Application Firewall)** — Filters HTTP requests at CloudFront, ALB or API Gateway using managed and custom rules. *P12*
- **Warm standby** — A DR strategy running a scaled-down but fully functional copy in the recovery Region. *S06*
- **Well-Architected Framework** — AWS's six pillars (operational excellence, security, reliability, performance efficiency, cost optimization, sustainability) and review process. *S01*

## X

- **X-Ray** — AWS's distributed tracing service for following requests across services. *P13*

## Z

- **Zero trust** — A security model in which no network location is trusted by default; every request is authenticated and authorized. *S10*
- **Zonal shift** — A Route 53 Application Recovery Controller feature that moves load balancer traffic away from an impaired AZ. *S13*

---

**Back to:** [Appendix](README.md) · **Course home:** [README](../README.md)
