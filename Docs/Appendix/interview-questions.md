# Self-Assessment and Interview Questions

This file has two parts:

1. **Self-assessment checklists**, one per level. Tick an item only if you can do it from memory, in your own account, without copying from the chapter. Every unticked item points to a chapter to revisit.
2. **Interview questions**, grouped by level, with model answers hidden in `<details>` blocks. Answer out loud first, ideally to another person, then compare. A model answer is a strong answer, not the only one: interviewers care about reasoning, trade-offs and honesty about what you don't know.

How to use the interview questions:

- **Foundation** questions match a junior or graduate cloud role, or a support engineer.
- **Associate** questions match a cloud engineer or developer who builds on AWS.
- **Professional** questions match a DevOps, platform or cloud security engineer.
- **Senior** questions match senior, staff and architect roles. Many are open-ended design scenarios: there is no single right answer, and the model answer shows the shape of a good one.

---

## Part 1 · Self-assessment checklists

### Foundation: "understand and use it"

- [ ] Explain cloud computing, IaaS/PaaS/SaaS and the shared responsibility model in two minutes. *(F01)*
- [ ] Explain Regions, AZs and edge locations, and choose a Region for a workload with reasons. *(F02)*
- [ ] Secure a new account: root MFA, no root keys, an admin identity, a billing alert. *(F03)*
- [ ] Configure the CLI with named profiles and use `--query` and `--output`. *(F04)*
- [ ] Write an IAM policy for "read one S3 prefix" and attach it through a role. *(F05)*
- [ ] Split a /16 into /24 subnets and explain what a route table does. *(F06)*
- [ ] Launch an EC2 instance with IMDSv2, a role and user data from the CLI. *(F07)*
- [ ] Connect to an instance with Session Manager with no port 22 open. *(F08)*
- [ ] Resize an EBS volume, snapshot it and restore it to another AZ. *(F09)*
- [ ] Upload, list, sync and delete S3 objects; pick a storage class. *(F10)*
- [ ] Host a static website and share a private object with a presigned URL, with Block Public Access on. *(F11)*
- [ ] Explain the difference between a security group and a NACL, and debug a connection that fails. *(F12)*
- [ ] Create an RDS instance in private subnets with a managed password and backups. *(F13)*
- [ ] Create a CloudWatch alarm that emails you, and find who terminated an instance with CloudTrail. *(F14)*
- [ ] Set a budget, read Cost Explorer, and find forgotten resources in every Region. *(F15)*
- [ ] Complete Lab 1 and its teardown without looking at the solution. *(Lab 1)*

### Associate: "build it to stay up"

- [ ] Design a VPC with public, private and data subnets in two AZs, with NAT and sized CIDRs. *(A01)*
- [ ] Choose between peering, gateway endpoints and interface endpoints and explain the costs. *(A02)*
- [ ] Put instances behind an ALB with health checks and HTTPS. *(A03)*
- [ ] Build an ASG from a launch template with target tracking and an instance refresh. *(A04)*
- [ ] Configure alias, weighted, latency and failover routing in Route 53. *(A05)*
- [ ] Explain Multi-AZ vs read replicas vs Aurora, and test a failover. *(A06)*
- [ ] Design a DynamoDB key schema from access patterns, including a GSI. *(A07)*
- [ ] Add a cache-aside layer with ElastiCache and explain invalidation trade-offs. *(A08)*
- [ ] Turn on versioning, lifecycle rules and cross-Region replication for a bucket. *(A09)*
- [ ] Put CloudFront with OAC in front of S3 and an ALB, and control caching. *(A10)*
- [ ] Write, deploy, version and alias a Lambda function, and explain cold starts and concurrency. *(A11)*
- [ ] Expose a Lambda through API Gateway with throttling and authorization. *(A12)*
- [ ] Decouple producers and consumers with SQS, SNS fan-out and EventBridge rules, with DLQs. *(A13)*
- [ ] Walk through IAM policy evaluation including SCPs, boundaries and resource policies; assume a cross-account role. *(A14)*
- [ ] Build a dashboard, metric filters and composite alarms; query logs with Logs Insights. *(A15)*
- [ ] Complete Lab 2 and survive killing an AZ's instances during the test. *(Lab 2)*

### Professional: "automate and secure it"

- [ ] Write a CloudFormation stack with parameters, outputs and change sets; detect drift. *(P01)*
- [ ] Manage infrastructure with Terraform using remote state, locking and modules. *(P02)*
- [ ] Build and deploy a CDK app and explain constructs and synthesis. *(P03)*
- [ ] Build a pipeline that tests, scans and deploys, with OIDC instead of stored keys. *(P04)*
- [ ] Write a small, secure Dockerfile and push the image to ECR with scanning. *(P05)*
- [ ] Run a service on ECS Fargate behind an ALB with task roles and autoscaling. *(P06)*
- [ ] Deploy to EKS, explain pod identity / IRSA, and debug a failing pod. *(P07)*
- [ ] Orchestrate a workflow with Step Functions with retries and error handling. *(P08)*
- [ ] Store secrets in Secrets Manager or Parameter Store and rotate them without downtime. *(P09)*
- [ ] Explain envelope encryption, key policies and grants; share an encrypted snapshot across accounts. *(P10)*
- [ ] Enable GuardDuty, Security Hub, Inspector and Config, and triage a finding. *(P11)*
- [ ] Protect an app with WAF managed rules and rate limiting; explain Shield and Network Firewall. *(P12)*
- [ ] Add structured logs, metrics and traces to a service and find a slow dependency. *(P13)*
- [ ] Patch and run commands across a fleet with Systems Manager. *(P14)*
- [ ] Do a blue/green or canary release with automatic rollback on an alarm. *(P15)*
- [ ] Complete Lab 3: the entire stack is created and destroyed only through code and the pipeline. *(Lab 3)*

### Senior: "design, defend and scale"

- [ ] Run a Well-Architected review and turn the findings into a prioritized plan. *(S01)*
- [ ] Design an OU and account structure with SCPs for a company of 200 engineers. *(S02)*
- [ ] Set up Identity Center with an external IdP, permission sets and break-glass access. *(S03)*
- [ ] Design hybrid connectivity with Transit Gateway, VPN and Direct Connect, including redundancy. *(S04)*
- [ ] Decide when multi-Region is worth it and design data replication for it. *(S05)*
- [ ] Pick a DR strategy from RPO/RTO and cost, and run a DR test. *(S06)*
- [ ] Design a data lake with ingestion, catalog, query and access control. *(S07)*
- [ ] Build a cost model, showback/chargeback and a commitment strategy. *(S08)*
- [ ] Find the quotas and limits that will break a design at 10x scale. *(S09)*
- [ ] Write and exercise an incident response runbook for a leaked credential. *(S10)*
- [ ] Map a compliance requirement to preventive, detective and corrective controls. *(S11)*
- [ ] Plan a migration of 100 applications using the 7 Rs, MGN and DMS. *(S12)*
- [ ] Design and run a chaos experiment safely with a stop condition. *(S13)*
- [ ] Design a landing zone and a paved-road platform that teams want to use. *(S14)*
- [ ] Write an ADR, run a design review, and explain a decision to non-engineers. *(S15)*
- [ ] Complete the capstone and defend it in a review. *(Capstone)*

---

## Part 2 · Interview questions

### Foundation

**F1. What is the shared responsibility model? Give an example where the line differs by service.**

<details><summary>Model answer</summary>

AWS is responsible for security *of* the cloud (facilities, hardware, the virtualization layer, the managed service software); the customer is responsible for security *in* the cloud (data, identities, configuration, network rules, encryption choices). The line moves with the service model: on EC2 you patch the OS and configure the firewall; on RDS AWS patches the OS and database engine but you control network access, users and encryption; on S3 or Lambda AWS manages almost everything below your data, code and access policies. In every case, IAM and data protection stay with the customer.
</details>

**F2. What is the difference between a Region and an Availability Zone, and why does it matter for design?**

<details><summary>Model answer</summary>

A Region is a geographic area; an AZ is one or more isolated data centers within it, with independent power and networking and low-latency links to the other AZs. Most failures are contained within one AZ, so deploying across at least two AZs is the baseline for high availability. Regions are fully independent; using more than one protects against Region-wide events or meets data-residency needs, at much higher cost and complexity.
</details>

**F3. How do you secure a brand new AWS account?**

<details><summary>Model answer</summary>

Enable MFA on the root user, make sure the root user has no access keys, set a strong password and up-to-date contact details, and then stop using root. Create an admin identity (ideally through IAM Identity Center, otherwise an IAM user with MFA). Enable a billing alert or budget, turn on CloudTrail (an org trail or a multi-Region trail), and enable S3 Block Public Access at the account level. Later: GuardDuty, Config, and multi-account structure.
</details>

**F4. What's the difference between an IAM user, a group and a role?**

<details><summary>Model answer</summary>

A user is a long-lived identity with a password and/or access keys. A group is a collection of users used to attach permissions; it is not an identity itself and cannot be referenced as a principal. A role has permissions but no long-term credentials: it is assumed by a service, user or external identity to receive temporary credentials from STS. Applications on AWS should always use roles.
</details>

**F5. A user has `AdministratorAccess` but gets AccessDenied when deleting a bucket. Where do you look?**

<details><summary>Model answer</summary>

An explicit deny somewhere: an inline policy, a permission boundary, a Service Control Policy from Organizations, or the bucket policy itself. Also check that the right identity is being used (`aws sts get-caller-identity`), that MFA conditions are met, and that the bucket is empty (that error is different, `BucketNotEmpty`). CloudTrail shows the denied call and often the reason.
</details>

**F6. Security group vs network ACL?**

<details><summary>Model answer</summary>

Security groups attach to network interfaces, are stateful (return traffic is allowed automatically), only have allow rules, and evaluate all rules together. NACLs attach to subnets, are stateless (you must allow return traffic, including ephemeral ports), have numbered allow and deny rules evaluated in order. Use security groups as the main control and reference other security groups instead of IP ranges; use NACLs for coarse subnet-level denies.
</details>

**F7. What makes a subnet "public"?**

<details><summary>Model answer</summary>

Its route table has a route to an internet gateway (typically `0.0.0.0/0 -> igw-...`). Instances in it also need a public IP or Elastic IP to be reachable, and the security group and NACL must allow the traffic. A subnet without that route is private.
</details>

**F8. How would you connect to an EC2 instance in a private subnet without opening SSH?**

<details><summary>Model answer</summary>

Use Systems Manager Session Manager: the instance needs the SSM agent, an instance profile with `AmazonSSMManagedInstanceCore`, and outbound access to the SSM endpoints (through a NAT gateway or VPC interface endpoints for `ssm`, `ssmmessages` and `ec2messages`). Access is controlled with IAM and sessions can be logged. No inbound ports, keys or bastion needed.
</details>

**F9. EBS vs instance store vs EFS vs S3?**

<details><summary>Model answer</summary>

EBS: persistent block storage for one instance (multi-attach is a special case), bound to one AZ, snapshot to S3. Instance store: physically attached, very fast, lost when the instance stops or fails, good for caches and scratch. EFS: managed NFS shared by many instances across AZs. S3: object storage accessed via API, effectively unlimited, very durable, not a file system. Choose by access pattern: one server's disk, shared files, or objects.
</details>

**F10. Explain the S3 storage classes and when you'd use lifecycle rules.**

<details><summary>Model answer</summary>

Standard for frequently accessed data; Intelligent-Tiering when access patterns are unknown; Standard-IA and One Zone-IA for infrequently accessed data with retrieval fees (One Zone-IA only in one AZ); the Glacier classes for archives with retrieval times from milliseconds (Instant Retrieval) to hours (Deep Archive). Lifecycle rules move objects between classes by age and expire them, which is how you cut cost on logs and backups without manual work. Watch minimum storage durations and per-object transition fees.
</details>

**F11. How do you make an S3 object available to one person for an hour without making the bucket public?**

<details><summary>Model answer</summary>

Generate a presigned URL (`aws s3 presign ... --expires-in 3600`) with credentials that can read the object. Anyone with the URL can download until it expires, so treat it like a secret. For a website, use CloudFront with Origin Access Control instead.
</details>

**F12. What is the difference between RDS Multi-AZ and a read replica?**

<details><summary>Model answer</summary>

Multi-AZ keeps a synchronous standby in another AZ for automatic failover; in the classic deployment the standby does not serve reads. A read replica is asynchronous, serves read traffic, can be in another Region, and must be promoted manually (it may lag behind). Multi-AZ is for availability; replicas are for read scaling and DR. (Multi-AZ DB *clusters* with two readable standbys also exist for some engines.)
</details>

**F13. CloudWatch vs CloudTrail?**

<details><summary>Model answer</summary>

CloudWatch is about performance and health: metrics, logs, alarms, dashboards. CloudTrail is about audit: which identity called which API, when, from where, and with what result. "Why is the CPU high?" is CloudWatch; "who changed this security group?" is CloudTrail.
</details>

**F14. Name four EC2 pricing options and when to use each.**

<details><summary>Model answer</summary>

On-Demand for unpredictable or short-lived workloads; Savings Plans or Reserved Instances for steady baseline usage over one or three years; Spot for fault-tolerant, interruptible work such as batch, CI or stateless workers; Dedicated Hosts/Instances for licensing or compliance needs. A common mix is a commitment for the baseline, On-Demand for peaks and Spot for batch.
</details>

**F15. Your AWS bill tripled. What do you do in the first hour?**

<details><summary>Model answer</summary>

Open Cost Explorer grouped by service, then by Region and usage type, with daily granularity to find when it started. Check common culprits: NAT gateway data processing, forgotten instances or load balancers in other Regions, unattached EBS volumes and Elastic IPs, data transfer, large log ingestion. Use CloudTrail to see who created the resources. Stop the bleeding (stop or delete what is not needed), then add a budget alert and anomaly detection so it is caught in hours next time.
</details>

**F16. What does `aws sts get-caller-identity` tell you and why is it the first command in many troubleshooting sessions?**

<details><summary>Model answer</summary>

It returns the account ID, the ARN and the user ID of the credentials the CLI is currently using. Most "it doesn't work" problems turn out to be the wrong profile, account or role, so confirming identity first saves time. It needs no permissions.
</details>

---

### Associate

**A1. Design a VPC for a three-tier web app across two AZs.**

<details><summary>Model answer</summary>

A /16 (or smaller, planned so it doesn't overlap other networks) with, per AZ, a public subnet (ALB, NAT gateway), a private app subnet (instances or containers) and a private data subnet (RDS, ElastiCache). Public subnets route to an internet gateway; app subnets route `0.0.0.0/0` to the NAT gateway in the same AZ (one per AZ for resilience, or one shared to save cost in non-prod); data subnets have no internet route. Add gateway endpoints for S3 and DynamoDB. Security groups chain: ALB allows 443 from the internet, app allows the app port from the ALB SG, DB allows its port from the app SG. Leave unused address space for growth.
</details>

**A2. ALB vs NLB vs Gateway Load Balancer?**

<details><summary>Model answer</summary>

ALB: layer 7, HTTP/HTTPS/gRPC, content-based routing, WAF integration, Lambda targets. NLB: layer 4 TCP/UDP/TLS, very high throughput and low latency, static IP per AZ, preserves client IP, good for non-HTTP protocols and PrivateLink services. GWLB: layer 3, transparently inserts third-party virtual appliances (firewalls, IDS) into the traffic path using GENEVE. Pick ALB for web apps unless you need static IPs, non-HTTP protocols or extreme performance.
</details>

**A3. Your ASG keeps terminating and replacing instances every few minutes. Why might that be?**

<details><summary>Model answer</summary>

Most often the ELB health check is failing: wrong health check path or port, the security group doesn't allow the load balancer, or the app takes longer to start than the health check grace period. Other causes: a bad AMI or user data that fails, instances running out of memory, or a scaling policy oscillating. Check the ASG activity history, the target group health reasons and the instance console output or logs.
</details>

**A4. Explain Route 53 routing policies and give a use for each.**

<details><summary>Model answer</summary>

Simple (one answer), weighted (split traffic for canaries or migrations), latency (send users to the lowest-latency Region), failover (primary/secondary with health checks for active-passive DR), geolocation (by user location, for compliance or localization), geoproximity (by distance with bias), multivalue answer (up to several healthy records, simple client-side load spreading) and IP-based (by client CIDR). Alias records let you point at AWS resources, including the zone apex.
</details>

**A5. How do you design a DynamoDB table?**

<details><summary>Model answer</summary>

Start from access patterns, not entities. Choose a partition key with high cardinality and even access so load spreads across partitions; use a sort key to model one-to-many relationships and range queries; add GSIs for other access patterns. Avoid scans in hot paths. Choose on-demand for unpredictable traffic and provisioned with auto scaling for steady, high traffic. Use conditional writes for correctness, TTL for expiry, PITR for backups, and transactions only where needed because they cost more.
</details>

**A6. What caching strategies do you know, and what can go wrong?**

<details><summary>Model answer</summary>

Cache-aside (lazy loading): the app reads from the cache, on a miss reads the database and populates the cache. Write-through: the app writes to the cache and the database together. TTLs bound staleness. Problems: stale data, thundering herd when a popular key expires (mitigate with jittered TTLs or request coalescing), cache stampede after a cache restart, and hidden dependency (if the cache goes down, can the database take the full load?).
</details>

**A7. When would you use SQS, SNS or EventBridge?**

<details><summary>Model answer</summary>

SQS: a queue for one consumer group to process work at its own pace, with retries and DLQs; buffers spikes. SNS: pub/sub fan-out of one message to many subscribers (often SQS queues) with low latency. EventBridge: an event bus with content-based routing rules, schema registry, SaaS integrations, many AWS service events and schedules; better when many teams publish and subscribe to domain events. A common pattern is SNS or EventBridge for fan-out into per-consumer SQS queues.
</details>

**A8. A Lambda function processing SQS messages sometimes processes the same message twice. Why, and what do you do?**

<details><summary>Model answer</summary>

Standard SQS is at-least-once delivery, and messages reappear if the function times out or fails before the batch is deleted, or if the visibility timeout is shorter than processing time. Set the visibility timeout to several times the function timeout, report partial batch failures so only failed messages are retried, configure a DLQ, and most importantly make the processing idempotent (for example a conditional write keyed by message ID). FIFO queues add deduplication within a window but do not remove the need for idempotency.
</details>

**A9. Walk through IAM policy evaluation for a request within one account.**

<details><summary>Model answer</summary>

Start with implicit deny. If any applicable policy has an explicit deny, the request is denied. Then check SCPs (and resource control policies if used): the action must be allowed by them. Resource-based policies can grant access. Identity-based policies must allow it; if a permission boundary is set, it must also allow it; if a session policy is used, it must also allow it. The request is allowed only if it passes every applicable layer. Cross-account requests additionally need both the caller's identity policy and the resource's policy (or a role assumption) to allow.
</details>

**A10. How do you give an application in account A access to an S3 bucket in account B?**

<details><summary>Model answer</summary>

Option 1: create a role in account B with a trust policy allowing account A's role to assume it, and permissions for the bucket; the app assumes the role. Option 2: a bucket policy in B allowing A's role as principal, plus an identity policy in A allowing the S3 actions. If the bucket uses SSE-KMS with a customer managed key, the key policy must also allow the principal. Set Object Ownership to "bucket owner enforced" so ACLs don't cause ownership surprises.
</details>

**A11. What is a Lambda cold start, and how do you reduce its impact?**

<details><summary>Model answer</summary>

The delay when Lambda creates a new execution environment: download code, start the runtime, run initialization code. Reduce it with smaller packages, lazy initialization of heavy clients, choosing runtimes with fast startup, keeping functions out of the VPC unless needed (VPC networking is much faster than it used to be, but still adds setup), SnapStart where supported, or provisioned concurrency for latency-critical paths. Also measure: for many workloads cold starts are a small percentage of requests.
</details>

**A12. How does CloudFront securely serve content from a private S3 bucket?**

<details><summary>Model answer</summary>

Use Origin Access Control: the distribution signs requests to S3, and the bucket policy allows only the `cloudfront.amazonaws.com` service principal with a condition on the distribution's ARN. Block Public Access stays on. Use an ACM certificate in us-east-1 for the custom domain, redirect HTTP to HTTPS, and consider signed URLs or cookies for private content.
</details>

**A13. Explain S3 versioning, lifecycle and replication together. What are the gotchas?**

<details><summary>Model answer</summary>

Versioning keeps every version; a delete adds a delete marker. Lifecycle rules can transition and expire both current and noncurrent versions, which you need or storage grows forever. Replication (same- or cross-Region) needs versioning on both buckets and an IAM role; it replicates new objects only, unless you use S3 Batch Replication for existing ones; delete markers replication is optional; replica buckets can be in other accounts with ownership override. Gotchas: forgetting noncurrent version expiry, KMS permissions for encrypted objects, and assuming replication is instant (use Replication Time Control if you need an SLA).
</details>

**A14. Aurora vs RDS for PostgreSQL: when would you choose each?**

<details><summary>Model answer</summary>

Aurora: storage replicated six ways across three AZs, fast failover, up to 15 low-lag readers, Global Database for cross-Region DR, storage auto-scaling, Serverless v2 for variable load. Higher per-hour and I/O cost on some configurations (I/O-Optimized is an option). RDS: cheaper for small, steady workloads, standard engine behavior, more engine versions and extensions available sooner. Choose Aurora for high availability, read scale or cross-Region needs; RDS for small or cost-sensitive databases.
</details>

**A15. What would you put on a dashboard and alert on for a web application?**

<details><summary>Model answer</summary>

The golden signals: latency (p50/p95/p99 target response time), traffic (requests per second), errors (5xx rate, failed health checks) and saturation (CPU, memory, DB connections, queue depth). Alert on symptoms users feel (error rate, latency SLO burn) rather than on every cause; route causes to dashboards. Use composite alarms to reduce noise, and treat missing data deliberately. Every alert should have a runbook link and a clear owner.
</details>

**A16. An instance in a private subnet can't download packages from the internet. Debug it.**

<details><summary>Model answer</summary>

Check in order: the private subnet's route table has `0.0.0.0/0` to a NAT gateway; the NAT gateway is in a public subnet whose route table points to the internet gateway, and it has an Elastic IP and is in `available` state; the security group allows outbound traffic; the NACLs on both subnets allow outbound traffic and return ephemeral ports; DNS resolution is enabled in the VPC. If the packages come from S3 (e.g. Amazon Linux repos), a gateway endpoint with a restrictive policy may be in the way. VPC Reachability Analyzer can test the path.
</details>

---

### Professional

**P1. CloudFormation vs Terraform vs CDK: how do you choose?**

<details><summary>Model answer</summary>

CloudFormation: AWS-native, state managed by AWS, rollback on failure, StackSets for multi-account; YAML gets verbose. Terraform: multi-provider (AWS plus GitHub, Datadog, etc.), large module ecosystem, plan output is clear; you manage state and locking. CDK: real programming languages, high-level constructs, synthesizes CloudFormation; powerful but needs discipline to avoid over-abstraction. Choose based on team skills, whether you need non-AWS providers, and what the organization already standardizes on. Consistency across teams matters more than the tool.
</details>

**P2. How do you handle Terraform state safely in a team?**

<details><summary>Model answer</summary>

Remote state in an S3 bucket with versioning and encryption, with locking (DynamoDB table, or the native S3 lock file in newer Terraform versions; check current), access restricted to the pipeline and a few admins. Split state by environment and component to limit blast radius and speed up plans. Never commit state to Git (it can contain secrets). Run applies from CI, not laptops, and use `terraform plan` output in pull requests.
</details>

**P3. Design a CI/CD pipeline for a containerized service. What security controls do you add?**

<details><summary>Model answer</summary>

Stages: lint and unit tests, build image, scan dependencies and the image, push to ECR with an immutable tag (commit SHA), deploy to dev, integration tests, deploy to staging, approval or automated checks, progressive deploy to prod with alarms and automatic rollback. Security: OIDC federation from the CI system to a narrowly scoped deploy role (no long-lived keys), separate roles per environment, branch protection and required reviews, signed or attested images, secret scanning, least-privilege task roles, and a deployment audit trail.
</details>

**P4. ECS vs EKS vs Lambda for a new service?**

<details><summary>Model answer</summary>

Lambda for event-driven, spiky or low-traffic workloads with short execution and minimal ops. ECS on Fargate for long-running containers with the least operational overhead and deep AWS integration. EKS when you need the Kubernetes ecosystem, portability, complex scheduling, or already have Kubernetes skills and tooling; it costs more in operations (upgrades, add-ons, cluster per-hour fee). The best choice is often the one the platform team already supports well.
</details>

**P5. Explain envelope encryption and why KMS uses it.**

<details><summary>Model answer</summary>

KMS generates a data key; the plaintext data key encrypts the data locally, and the encrypted copy of the data key is stored alongside the data. To decrypt, KMS decrypts the data key (checked against IAM and the key policy, and logged in CloudTrail), then the data is decrypted locally. This avoids sending large data to KMS, keeps KMS keys inside HSMs, and lets you control and audit access through the key. Revoking key access makes the data unreadable.
</details>

**P6. You need to share an encrypted EBS snapshot with another account. What's needed?**

<details><summary>Model answer</summary>

The snapshot must be encrypted with a customer managed KMS key, not the AWS managed `aws/ebs` key, which can't be shared. Modify the snapshot's create-volume permission to add the target account, and update the key policy to allow the target account to use the key (`kms:Decrypt`, `kms:CreateGrant`, `kms:DescribeKey`, and so on); the target account then grants its own users through IAM. Usually the target copies the snapshot and re-encrypts it with its own key.
</details>

**P7. Secrets Manager vs Parameter Store?**

<details><summary>Model answer</summary>

Both store encrypted values. Secrets Manager adds built-in rotation (native for RDS and others, Lambda-based for custom), cross-Region replication and resource policies for cross-account access, and costs per secret per month. Parameter Store Standard parameters are free and good for configuration and simple secrets (SecureString), with hierarchies and versioning but no built-in rotation. A common pattern: Secrets Manager for credentials that rotate, Parameter Store for configuration.
</details>

**P8. GuardDuty raises a finding that an EC2 instance is talking to a known crypto-mining domain. Walk through your response.**

<details><summary>Model answer</summary>

Confirm and scope: read the finding, check CloudTrail for the instance role's activity and who launched it. Contain: replace the security group with an isolation group (no inbound, no outbound), detach the instance from the ASG and load balancer, and revoke the instance role's sessions (a deny policy with `aws:TokenIssueTime` condition). Preserve evidence: snapshot volumes, capture memory if you have tooling, tag the instance. Eradicate: find the entry point (vulnerable software, exposed credentials, open port), fix it in the AMI or code, redeploy clean instances. Recover and learn: postmortem, add detection or prevention (Inspector, IMDSv2, tighter SGs).
</details>

**P9. What does WAF protect against that a security group cannot?**

<details><summary>Model answer</summary>

Security groups filter by IP, port and protocol. WAF inspects HTTP requests: SQL injection and XSS patterns, bad bots, known malicious IPs, geographic restrictions, request size, specific headers and rate-based rules per client. It attaches to CloudFront, ALB, API Gateway, AppSync and others. It complements, not replaces, secure coding.
</details>

**P10. What's the difference between logs, metrics and traces, and when do you need tracing?**

<details><summary>Model answer</summary>

Metrics are cheap numeric time series for dashboards and alerts. Logs are detailed event records for investigation; structured JSON logs with request IDs make them queryable. Traces follow one request across services with timing per span. You need tracing when a request crosses several services or queues and you must find which hop is slow or failing. Correlate all three with a shared trace or request ID; OpenTelemetry is the vendor-neutral way to instrument.
</details>

**P11. Blue/green vs canary vs rolling deployments?**

<details><summary>Model answer</summary>

Rolling replaces instances in batches: cheap, but mixed versions during rollout and slower rollback. Blue/green brings up a full new environment and switches traffic at once: instant rollback, double capacity during the switch, database schema changes need care. Canary sends a small percentage of traffic to the new version, watches metrics, then increases: limits blast radius, needs good metrics and automation. For all of them, database changes should be backward compatible (expand, migrate, contract).
</details>

**P12. How do you patch 500 EC2 instances without downtime?**

<details><summary>Model answer</summary>

Prefer immutable infrastructure: build a new patched AMI in a pipeline, update the launch template, run an ASG instance refresh with a minimum healthy percentage. For long-lived instances, use Systems Manager Patch Manager with patch baselines, patch groups by tag and maintenance windows, rolling across AZs with rate and error thresholds, and check compliance afterwards. Monitor alarms during the rollout and stop on errors.
</details>

**P13. What is drift and how do you deal with it?**

<details><summary>Model answer</summary>

Drift is when real infrastructure differs from its code because of manual changes or other tools. Detect it with CloudFormation drift detection, `terraform plan`, or AWS Config. Respond by either reverting to code or codifying the change. Prevent it by removing console write access in production, using SCPs or permission sets that only let pipelines change infrastructure, and alerting on manual changes from CloudTrail.
</details>

**P14. A Step Functions workflow calls three services and one fails halfway. How do you keep data consistent?**

<details><summary>Model answer</summary>

Use retries with exponential backoff and jitter for transient errors, `Catch` blocks for permanent errors, and the saga pattern: each step that changes state has a compensating action that the failure path runs in reverse order. Make every step idempotent so retries are safe. Use a DLQ or a human review state for unrecoverable failures, and record correlation IDs for tracing.
</details>

**P15. How do you secure an EKS cluster?**

<details><summary>Model answer</summary>

Private API endpoint or restricted public CIDRs; access through EKS access entries or the auth config mapped to IAM roles with least privilege; IAM roles for pods (Pod Identity or IRSA) instead of node roles; IMDSv2 with hop limit to stop pods using the node role; network policies; images from ECR with scanning and admission policies; secrets encrypted with KMS; control plane logging; GuardDuty EKS protection; keep the cluster version and add-ons upgraded on schedule.
</details>

**P16. How do you avoid storing AWS keys in GitHub Actions?**

<details><summary>Model answer</summary>

Create an IAM OIDC identity provider for `token.actions.githubusercontent.com` and a role whose trust policy allows `sts:AssumeRoleWithWebIdentity` only for specific repositories, branches or environments (conditions on the `sub` and `aud` claims). The workflow requests an OIDC token and assumes the role, receiving short-lived credentials. No secret to rotate or leak.
</details>

---

### Senior

**S1. How would you structure AWS accounts for a 300-engineer company with 40 services?**

<details><summary>Model answer</summary>

An AWS Organization with a management account used only for billing and organization-level administration. OUs such as Security (log archive, security tooling/audit), Infrastructure (networking, shared services), Workloads split into Prod and Non-Prod, Sandbox, and Suspended. One account per workload per environment (or per team per environment) to limit blast radius and make cost attribution natural. SCPs at the OU level for guardrails (deny leaving the organization, deny disabling CloudTrail/GuardDuty, restrict Regions, deny root use). IAM Identity Center for access, account vending through Control Tower or an IaC pipeline, and a central network account with Transit Gateway. Discuss trade-offs: more accounts means cleaner isolation but more cross-account plumbing and quota management.
</details>

**S2. Scenario: design a URL shortener that handles 50,000 redirects per second worldwide with 99.99% availability.**

<details><summary>Model answer</summary>

Clarify: read-heavy (redirects) versus write rate (creations), latency target, analytics needs, custom domains. Design: CloudFront in front of everything; redirects served by CloudFront Functions or Lambda@Edge reading a key-value store close to the edge, or by a regional API (API Gateway or ALB + Lambda/containers) backed by DynamoDB global tables in two or three Regions with latency-based routing and health checks. Key generation with a random or base62 ID and conditional writes to avoid collisions. Cache popular redirects at the edge with appropriate TTLs. Analytics via asynchronous events (Kinesis or Firehose to S3, queried with Athena), never in the redirect path. Availability: multi-Region active-active, no single-Region dependency in the read path, tested failover. Discuss cost (CloudFront and DynamoDB on-demand vs provisioned), abuse (WAF rate limiting, malware URL scanning) and how 99.99% allows about 52 minutes of downtime a year.
</details>

**S3. RTO 15 minutes, RPO 1 minute for a payments database. Which DR strategy, and what does it cost?**

<details><summary>Model answer</summary>

Backup and restore cannot meet it. Pilot light with continuous replication (e.g. Aurora Global Database, with typical replication lag around a second; check current figures) can meet RPO, but RTO depends on how fast you scale up and redirect the application tier, so warm standby is safer: a scaled-down but running application stack in the second Region, data replicated continuously, DNS or Application Recovery Controller to switch. Cost is roughly a second, smaller copy of the stack plus replication and data transfer. Key points: runbooks and regular failover tests, automated but human-approved failover decision, handling of in-flight transactions and idempotency, and making sure dependencies (secrets, KMS keys, third-party endpoints, quotas) exist in the second Region.
</details>

**S4. When is multi-Region NOT worth it?**

<details><summary>Model answer</summary>

When the business can tolerate a Region outage of hours (most internal tools and many products), when the team cannot yet run a reliable single-Region multi-AZ system, when data residency forbids it, or when the cost and complexity (data replication conflicts, doubled testing, slower delivery) exceed the expected loss from rare Region events. A well-built multi-AZ architecture with good backups and a tested restore to another Region covers most needs. Multi-Region is justified by hard requirements: regulatory, very high availability SLAs, or global latency.
</details>

**S5. Scenario: a team wants to move a 20 TB Oracle database and 60 VMs to AWS in six months. How do you plan it?**

<details><summary>Model answer</summary>

Discovery first: inventory, dependencies (Application Discovery Service or existing CMDB), performance baselines, licensing. Classify each application with the 7 Rs: retire, retain, rehost (MGN), replatform (e.g. to RDS), repurchase (SaaS), refactor, relocate. Group into waves by dependency, starting with low-risk apps to build the factory. For Oracle: decide between RDS for Oracle (keep the engine, licensing considerations) and moving to Aurora PostgreSQL (Schema Conversion Tool or DMS Schema Conversion, then DMS full load + CDC, with application changes). Network: Direct Connect or VPN for replication bandwidth; 20 TB over a link must be calculated, or use an offline transfer device. Landing zone and security baseline ready before wave 1. Cutover plans with rollback, and a success metric per wave.
</details>

**S6. Your AWS bill is $2M/year and leadership wants 25% savings without slowing teams. What do you do?**

<details><summary>Model answer</summary>

Visibility: enforce cost allocation tags or account-per-team, build showback dashboards from CUR so teams own their costs. Quick wins: delete idle resources, rightsize (Compute Optimizer), gp2 to gp3, Graviton where compatible, S3 lifecycle and Intelligent-Tiering, log retention, NAT gateway traffic via VPC endpoints, turning off non-prod at night. Commitments: Savings Plans to cover the steady baseline, sized from usage history and reviewed quarterly. Architecture: Spot for batch and CI, serverless for spiky workloads, caching to cut database size. Governance: budgets and anomaly detection per team, unit cost metrics (cost per order), cost in design reviews. Report progress against a baseline and avoid one-off clean-ups that regrow.
</details>

**S7. How do you decide between building on a managed service and running it yourself?**

<details><summary>Model answer</summary>

Compare total cost of ownership, not the service price: engineering time to build, patch, scale, back up and be on call. Consider differentiation (is running Kafka our business?), required features, control and tuning needs, lock-in and exit cost, compliance, and team skills. Default to managed services for undifferentiated work, and record the decision in an ADR with the conditions under which you'd revisit it.
</details>

**S8. Scenario: an access key for an admin IAM user was pushed to a public GitHub repo 20 minutes ago. What do you do?**

<details><summary>Model answer</summary>

Contain now: deactivate the key (don't delete yet; keep it for investigation), and revoke any sessions created with it by attaching a deny policy conditioned on token issue time. Check whether AWS already applied a quarantine policy and opened a case. Investigate in CloudTrail for every action by that access key ID across all Regions: new users, keys, roles, instances (often crypto-mining in many Regions), changes to CloudTrail or GuardDuty. Remove any persistence found. Check billing for spikes. Then delete the key, rotate related secrets, purge the commit (knowing it is already copied), and fix the root cause: no IAM user keys for humans, secret scanning in pre-commit and CI, SCPs that block disabling logging. Write a blameless postmortem.
</details>

**S9. How do you give 50 teams autonomy on AWS while keeping security and cost under control?**

<details><summary>Model answer</summary>

A platform with paved roads: account vending, a landing zone with baseline networking, logging and security services pre-enabled, and golden templates or modules for common patterns (service on ECS, Lambda API, data pipeline). Guardrails, not gates: SCPs for the non-negotiables, detective controls with automatic remediation for the rest, and policy-as-code in CI. Self-service with clear ownership, showback for costs, and a small enabling team that consults and improves the platform based on feedback. Measure adoption, lead time and incidents to know it's working.
</details>

**S10. What quotas and limits would you check before a launch expected to bring 10x traffic?**

<details><summary>Model answer</summary>

Account and Region service quotas: EC2 vCPU limits per instance family, Lambda concurrent executions, API Gateway throttling, DynamoDB table and account throughput, ELB targets and rules, NAT gateway bandwidth and connections per destination, RDS connections and instance size ceilings, KMS and Secrets Manager API request rates, ECR pull rates, CloudWatch Logs ingestion and API limits, and per-AZ capacity for specific instance types. Also third-party rate limits. Check with Service Quotas and Trusted Advisor, raise limits early (some take days), load test at the target, and pre-warm or reserve capacity where needed (On-Demand Capacity Reservations).
</details>

**S11. How do you run a design review that is useful rather than a rubber stamp?**

<details><summary>Model answer</summary>

Require a short written design doc before the meeting with problem, requirements and non-goals, options considered, the proposed option, trade-offs, failure modes, security, cost estimate and rollout plan. Reviewers read it in advance or in silent reading time. Focus the discussion on risks and decisions, not style. Use Well-Architected questions as a checklist. Record decisions in an ADR with owners and follow-ups. Keep reviews proportionate to risk: small changes get lightweight review, one-way-door decisions get deep review.
</details>

**S12. Scenario: design an event ingestion pipeline for 200,000 IoT events per second, with real-time alerting and analytics over 2 years of history.**

<details><summary>Model answer</summary>

Ingest through AWS IoT Core or an API layer into Kinesis Data Streams (shards sized for throughput, or on-demand mode), partitioned by device ID. Real-time path: a consumer (Lambda, Managed Service for Apache Flink, or containers) computes windows and thresholds, writes alerts to EventBridge or SNS. Storage path: Data Firehose batches to S3 in Parquet partitioned by date, cataloged in Glue, queried with Athena; lifecycle older data to cheaper classes. Hot state in DynamoDB for the latest device status. Consider ordering, late events, duplicates (idempotent consumers), backpressure and replay (stream retention). Cost model: Kinesis shards or on-demand throughput, Firehose per GB, S3 storage, Athena per TB scanned (reduced by Parquet and partitioning).
</details>

**S13. How would you introduce chaos engineering to a team that has never done it?**

<details><summary>Model answer</summary>

Start with prerequisites: observability and a defined steady state (SLOs). Run game days first: tabletop, then manual fault injection in staging. Then controlled experiments with AWS Fault Injection Service: a clear hypothesis, a small blast radius, stop conditions tied to CloudWatch alarms, and a rollback plan. Expand to production only with buy-in and during business hours. Share findings blamelessly and track fixes. The goal is learning, not breaking things.
</details>

**S14. How do you evaluate whether a team should adopt Kubernetes?**

<details><summary>Model answer</summary>

Ask what problem it solves for them: portability, a large number of services, need for the ecosystem (operators, service mesh), existing skills. Compare with ECS/Fargate or Lambda on operational load: cluster upgrades several times a year, add-on management, security hardening, on-call expertise. If the organization can staff a platform team and has many services, EKS can pay off; for a few services, simpler compute usually wins. Recommend a decision with explicit criteria and revisit conditions.
</details>

**S15. Scenario: your single-Region SaaS had a four-hour outage because a dependency in one AZ failed. The CEO asks "how do we make sure this never happens again?" What do you say and do?**

<details><summary>Model answer</summary>

Be honest: no design guarantees "never", but we can make this class of failure much less likely and much shorter. Run a blameless postmortem to find why one AZ failure took the whole service down (a single-AZ component, a stateful dependency without failover, health checks that didn't remove the bad AZ, a capacity shortfall in the remaining AZs). Fix the specific gaps: static stability (enough capacity in surviving AZs without needing to scale up), multi-AZ for every stateful component, zonal shift or health checks that drain an AZ automatically, and alarms on user-facing symptoms. Then validate with regular AZ-failure game days. Give the CEO the plan, timeline, cost and residual risk in business terms, and set an availability SLO to track.
</details>

**S16. How do you document and communicate an architecture decision that a stakeholder disagrees with?**

<details><summary>Model answer</summary>

Write an ADR with context, the options, the criteria and why the chosen option wins on them, and the consequences including what we give up. Listen to the stakeholder's concerns and check whether they reveal a missing requirement; if so, revisit. If not, explain the trade-off in their terms (risk, cost, time to market), agree on conditions that would make us revisit, and escalate respectfully if needed. "Disagree and commit" works only when the disagreement was genuinely heard and recorded.
</details>

**S17. What does "static stability" mean and why does it matter?**

<details><summary>Model answer</summary>

A statically stable system keeps working during a failure without needing to make changes, such as launching new instances or calling a control plane. For example, running enough capacity in each AZ so that losing one AZ doesn't require scaling up, or caching configuration so a control plane outage doesn't break the data plane. It matters because control planes and capacity are often the things impaired during large events. The Amazon Builders' Library discusses this in depth.
</details>

---

**Back to:** [Appendix](README.md) · **Course home:** [README](../README.md)
