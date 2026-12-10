# Reading List

Where to go deeper than the chapters, grouped by level. Each level's list assumes the previous ones.

A few rules for using it:

- **Official documentation beats everything else for facts.** Blog posts, books and videos age; the AWS docs are updated with the service. When a source here disagrees with the current docs, trust the docs.
- **Don't read everything.** Pick one or two items per level that match your role, and read them actively: try the ideas in your own account.
- **Titles of AWS whitepapers and articles change** as AWS revises them. If a title below doesn't match exactly, search for it on the whitepapers page or in the Builders' Library; the content usually lives on under a new name.

---

## Key AWS starting points (all levels)

| Resource | What it is | URL |
|---|---|---|
| AWS Documentation | User guides, API references and developer guides for every service | https://docs.aws.amazon.com/ |
| AWS CLI Command Reference | Every CLI command and parameter, the authority for the [cheat sheet](cli-cheat-sheet.md) | https://docs.aws.amazon.com/cli/latest/ |
| AWS Whitepapers and Guides | Official whitepapers, including the Well-Architected material | https://aws.amazon.com/whitepapers/ |
| AWS Well-Architected | The framework, pillars, lenses and the Well-Architected Tool | https://aws.amazon.com/architecture/well-architected/ |
| AWS Architecture Center | Reference architectures, diagrams and patterns | https://aws.amazon.com/architecture/ |
| The Amazon Builders' Library | Articles by Amazon engineers on how Amazon builds and operates systems | https://aws.amazon.com/builders-library/ |
| AWS Skill Builder | AWS's official learning platform: free and paid courses, labs, exam prep | https://skillbuilder.aws/ |
| AWS Certification | Exam pages and official exam guides | https://aws.amazon.com/certification/ |
| AWS Pricing Calculator | Estimate the cost of an architecture | https://calculator.aws/ |
| AWS Free Tier | What's free and for how long | https://aws.amazon.com/free/ |
| AWS re:Post | Community Q&A and the AWS Knowledge Center troubleshooting articles | https://repost.aws/ |
| AWS Architecture Blog | Architecture patterns and case studies | https://aws.amazon.com/blogs/architecture/ |
| What's New with AWS | Every launch and change, to stay current | https://aws.amazon.com/new/ |

---

## Level 1 · Foundation

### AWS documentation to read

- **AWS CLI User Guide**, especially "Configuration and credential file settings" and "Filtering output" (`--query`). *(F04)*
- **IAM User Guide**: "Security best practices in IAM" and "Policy evaluation logic". *(F05)*
- **Amazon EC2 User Guide**: instance types, instance metadata (IMDSv2), and the instance lifecycle. *(F07, F08)*
- **Amazon S3 User Guide**: storage classes, "Blocking public access", and security best practices. *(F10, F11)*
- **Amazon VPC User Guide**: "How Amazon VPC works", security groups and network ACLs. *(F12)*
- **AWS Billing and Cost Management User Guide**: budgets and Cost Explorer. *(F15)*
- **Service FAQs** for EC2, S3, VPC and IAM on aws.amazon.com: short, precise, and a common source of exam facts.

### Whitepapers

- **Overview of Amazon Web Services**: a tour of the service catalog. Good for CLF-C02.
- **AWS Well-Architected Framework** (the main whitepaper): read the introduction and the pillar summaries now; return to it at Senior level.
- **Shared Responsibility Model** page and the **Introduction to AWS Security** whitepaper.

### AWS Skill Builder

- **AWS Cloud Practitioner Essentials**: the free official course for CLF-C02.
- **AWS Cloud Quest: Cloud Practitioner**: a game-based, hands-on role (check current availability).
- The **official practice question set** for CLF-C02.

### Books

- **The Linux Command Line** — William Shotts. If terminal work is still uncomfortable, fix that first; every later level assumes it.
- **AWS for Non-Engineers** — Hiroko Nishimura. A gentle, non-technical introduction, useful for CLF-C02 or for explaining AWS to colleagues.

---

## Level 2 · Associate

### AWS documentation to read

- **Elastic Load Balancing** user guides (ALB and NLB), especially health checks and target groups. *(A03)*
- **Amazon EC2 Auto Scaling User Guide**: scaling policies, lifecycle hooks, instance refresh. *(A04)*
- **Amazon Route 53 Developer Guide**: routing policies and health checks. *(A05)*
- **Amazon RDS** and **Amazon Aurora** user guides: Multi-AZ, read replicas, backups. *(A06)*
- **Amazon DynamoDB Developer Guide**: "Best practices for designing and architecting with DynamoDB" (partition keys, sort keys, secondary indexes). *(A07)*
- **AWS Lambda Developer Guide**: execution environment lifecycle, concurrency, event source mappings. *(A11)*
- **Amazon SQS Developer Guide**: visibility timeout, DLQs, FIFO. *(A13)*
- **IAM User Guide**: "Cross-account resource access" and permission boundaries. *(A14)*

### The Amazon Builders' Library (start here)

- **Timeouts, retries, and backoff with jitter**
- **Implementing health checks**
- **Caching challenges and strategies**
- **Making retries safe with idempotent APIs**
- **Avoiding insurmountable queue backlogs**

### Whitepapers and guides

- **Well-Architected: Reliability Pillar** and **Performance Efficiency Pillar**.
- **Building a Scalable and Secure Multi-VPC AWS Network Infrastructure**: read the parts on VPC peering and endpoints now, Transit Gateway later.
- **AWS Serverless Applications Lens** (Well-Architected lens).

### AWS Skill Builder

- The **exam prep** courses and official practice question sets for SAA-C03, DVA-C02 and the CloudOps/SysOps associate exam.
- Self-paced labs on VPC, ELB and DynamoDB.

### re:Invent talks (topics to search for)

Search the AWS Events channel on YouTube for recent sessions; level 300 and 400 sessions are the technical deep dives.

- **Amazon DynamoDB advanced design patterns / data modeling** (deep-dive sessions recur every year).
- **VPC networking deep dives**, including the long-running "Another day, another billion flows" talk on how VPC networking works underneath.
- **Amazon Aurora and RDS deep dives** on storage and replication.
- **Lambda under the hood / Lambda performance** sessions.
- **Amazon S3 deep dive / S3 best practices** sessions.

### Books

- **Amazon Web Services in Action** — Andreas Wittig and Michael Wittig. Hands-on and practical; a good companion to this level.
- **The DynamoDB Book** — Alex DeBrie. The clearest treatment of single-table design and access-pattern-driven modeling.
- **Designing Data-Intensive Applications** — Martin Kleppmann. Replication, partitioning, consistency, streams. Start it here; you will reread it at Senior level. (A second edition has been in progress; check for the latest.)

---

## Level 3 · Professional

### AWS documentation to read

- **AWS CloudFormation User Guide**: change sets, stack policies, StackSets, drift detection. *(P01)*
- **AWS CDK Developer Guide**: constructs, the CDK lifecycle and best practices. *(P03)*
- **Amazon ECS Best Practices Guide** and the **Amazon EKS Best Practices Guide** (security, networking, reliability, cost). *(P06, P07)*
- **AWS KMS Developer Guide**: key policies, grants, "Cryptography essentials" and envelope encryption. *(P10)*
- **Amazon GuardDuty**, **AWS Security Hub** and **AWS Config** user guides. *(P11)*
- **AWS Systems Manager User Guide**: Session Manager, Patch Manager, Automation. *(P14)*

### The Amazon Builders' Library

- **Going faster with continuous delivery**
- **Automating safe, hands-off deployments**
- **Ensuring rollback safety during deployments**
- **Instrumenting distributed systems for operational visibility**
- **Using load shedding to avoid overload**

### Whitepapers and guides

- **Well-Architected: Security Pillar** and **Operational Excellence Pillar**.
- **Introduction to DevOps on AWS** and **Practicing Continuous Integration and Continuous Delivery on AWS**.
- **Implementing Microservices on AWS**.
- **AWS Security Incident Response Guide**.
- **AWS Key Management Service Best Practices** and the **AWS Prescriptive Guidance** library (https://aws.amazon.com/prescriptive-guidance/) for patterns and decision guides.

### AWS Skill Builder

- Exam prep for DOP-C02 and the Security Specialty, including the official practice question sets.
- Self-paced labs and learning plans for containers, serverless and security.

### re:Invent talks (topics to search for)

- **CI/CD and deployment safety at Amazon** (sessions on how Amazon deploys, pipelines and automatic rollback).
- **KMS deep dive / encryption best practices**.
- **IAM policy evaluation and "become an IAM policy master"** style sessions.
- **EKS and ECS best practices / container security**.
- **Observability with OpenTelemetry and CloudWatch**.

### Books

- **Terraform: Up & Running** — Yevgeniy Brikman. The standard practical Terraform book: state, modules, testing, team workflows.
- **Infrastructure as Code** — Kief Morris. Tool-neutral principles and patterns for IaC.
- **The Phoenix Project** — Gene Kim, Kevin Behr and George Spafford. A novel about DevOps transformation; quick to read, useful for explaining why.
- **The DevOps Handbook** — Gene Kim, Jez Humble, Patrick Debois, John Willis (later editions add Nicole Forsgren). The practices behind The Phoenix Project.
- **Accelerate** — Nicole Forsgren, Jez Humble and Gene Kim. The research behind the DORA metrics.
- **Kubernetes Up & Running** — Brendan Burns, Joe Beda, Kelsey Hightower (and Lachlan Evenson in later editions).
- **Observability Engineering** — Charity Majors, Liz Fong-Jones and George Miranda.
- **Continuous Delivery** — Jez Humble and David Farley.

---

## Level 4 · Senior

### AWS documentation and guides

- **Organizing Your AWS Environment Using Multiple Accounts** (whitepaper). *(S02)*
- **AWS Control Tower** and **IAM Identity Center** user guides. *(S03, S14)*
- **Hybrid Connectivity** whitepaper, and the multi-VPC networking whitepaper from Associate in full. *(S04)*
- **Disaster Recovery of Workloads on AWS: Recovery in the Cloud** (whitepaper). *(S06)*
- **AWS Fault Isolation Boundaries** and **AWS Multi-Region Fundamentals** (whitepapers/prescriptive guidance). *(S05)*
- **Availability and Beyond: Understanding and Improving the Resilience of Distributed Systems on AWS** (whitepaper). *(S13)*
- **Service Quotas User Guide**, and per-service quota pages. *(S09)*
- **AWS Migration Hub**, **Application Migration Service** and **Database Migration Service** user guides, and the prescriptive guidance on migration strategy (the 7 Rs). *(S12)*
- **AWS Fault Injection Service User Guide**. *(S13)*

### Well-Architected, all of it

- The **AWS Well-Architected Framework** whitepaper and all six pillar whitepapers, including **Cost Optimization** and **Sustainability**. *(S01, S08)*
- **Lenses** relevant to your domain, for example the SaaS Lens, Data Analytics Lens, Serverless Applications Lens or Financial Services Industry Lens.
- Run a review in the **AWS Well-Architected Tool** on a real workload.

### The Amazon Builders' Library

- **Static stability using Availability Zones**
- **Workload isolation using shuffle-sharding**
- **Avoiding fallback in distributed systems**
- **Reliability, constant work, and a good cup of coffee**
- **Minimizing correlated failures in distributed systems**
- Read the rest of the library too; at this level, all of it is relevant.

### AWS Skill Builder

- Exam prep for SAP-C02 and, if relevant, ANS-C01, with the official practice question sets.
- Advanced architecture learning plans and AWS Jam / Builder Labs style hands-on challenges (check current availability).

### re:Invent talks (topics to search for)

- **Architecting for resilience / multi-Region architectures** and talks about cell-based architecture.
- **AWS networking: Transit Gateway, Direct Connect and hybrid DNS deep dives**.
- **Multi-account strategy, Control Tower and landing zones**.
- **FinOps and cost optimization at scale**.
- **Amazon's approach to operational excellence, COE (correction of error) and incident management**.
- The **keynotes**, especially the infrastructure and CTO keynotes, to follow where the platform is heading.

### Books

- **Designing Data-Intensive Applications** — Martin Kleppmann. Reread with a design-review mindset: consistency, consensus, stream processing.
- **Site Reliability Engineering** — Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.), and **The Site Reliability Workbook**. SLOs, error budgets, on-call, postmortems. Google publishes both free online.
- **Release It!** — Michael T. Nygard. Stability patterns: timeouts, circuit breakers, bulkheads.
- **Fundamentals of Software Architecture** — Mark Richards and Neal Ford, and **Software Architecture: The Hard Parts** (Ford, Richards, Sadalage, Dehghani) for trade-off analysis.
- **Building Microservices** — Sam Newman. And **Monolith to Microservices** for migration patterns.
- **Team Topologies** — Matthew Skelton and Manuel Pais. How to organize platform and stream-aligned teams. *(S14, S15)*
- **Cloud FinOps** — J.R. Storment and Mike Fuller. The reference on FinOps practice. *(S08)*
- **Chaos Engineering: System Resiliency in Practice** — Casey Rosenthal and Nora Jones. *(S13)*
- **Security Engineering** — Ross Anderson. Broad and deep; read the chapters relevant to your threats. *(S10)*
- **The Staff Engineer's Path** — Tanya Reilly, and **Staff Engineer: Leadership beyond the management track** — Will Larson. What senior technical leadership looks like day to day. *(S15)*
- **An Elegant Puzzle: Systems of Engineering Management** — Will Larson. For engineers moving toward leading teams. *(S15)*
- **Thinking in Systems: A Primer** — Donella Meadows. Feedback loops and unintended consequences, useful for any large-system decision.

---

## Keeping current

- **What's New with AWS** (https://aws.amazon.com/new/) and the **AWS News Blog** (https://aws.amazon.com/blogs/aws/) for launches.
- **AWS Health Dashboard** (https://health.aws.amazon.com/health/status) for service events, and post-event summaries AWS publishes after major incidents: they are excellent case studies.
- **re:Invent recaps** each December, and the summit sessions through the year.
- Revisit the **Well-Architected Framework** yearly; it is updated as practices change.

---

**Back to:** [Appendix](README.md) · **Course home:** [README](../README.md)
