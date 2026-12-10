# AWS Cloud Engineering: From Foundation to Senior

A free, hands-on course that takes you from "what is the cloud?" to designing, defending and running production systems on AWS at company scale.

Most AWS courses stop at "you passed the exam". This one keeps going, through automation, security, multi-account architecture, disaster recovery, cost, and the judgment that separates senior engineers from everyone else.

## How every chapter works

Each of the 60 chapters follows the same shape:

1. **Theory**: the concepts, explained in depth with diagrams and tables.
2. **Real-world scenario**: a realistic company problem, with numbers, and how the topic solves it.
3. **Commands**: the AWS CLI (and Terraform, CDK, Docker, kubectl) commands you actually run, each one explained.

Then a **hands-on lab**, **cleanup commands** (so you never get a surprise bill), **common mistakes**, **review questions** with answers, and **key takeaways**.

## Course map

| Level | Focus | Chapters | Lab | Certification |
|---|---|---|---|---|
| [**1 · Foundation**](Docs/01-Foundation/README.md) | Understand and use it | Cloud concepts, global infrastructure, account security, CLI, IAM, networking, EC2, EBS, S3, VPC, RDS, CloudWatch, billing | Secure website on EC2 + S3 | Cloud Practitioner |
| [**2 · Associate**](Docs/02-Associate/README.md) | Build it to stay up | Custom VPCs, load balancing, Auto Scaling, Route 53, RDS/Aurora, DynamoDB, caching, CloudFront, Lambda, API Gateway, messaging, IAM in depth | Highly available three-tier app | Solutions Architect / Developer / SysOps Associate |
| [**3 · Professional**](Docs/03-Professional/README.md) | Automate and secure it | CloudFormation, Terraform, CDK, CI/CD, containers, ECS, EKS, Step Functions, secrets, KMS, threat detection, WAF, observability, deployment strategies | Containerized app via IaC and CI/CD | DevOps Engineer Pro, Security Specialty |
| [**4 · Senior**](Docs/04-Senior/README.md) | Design, defend and scale | Well-Architected, multi-account, identity at scale, hybrid networking, multi-region, DR, data platforms, FinOps, quotas, incident response, governance, migration, chaos engineering, platform engineering, leading teams | Capstone: a full production system | Solutions Architect Professional |

The [**Appendix**](Docs/Appendix/README.md) has a CLI cheat sheet, a glossary, interview questions with model answers, a certification map and a reading list.

Full chapter-by-chapter outline: [Docs/README.md](Docs/README.md)

## Getting started

1. You need basic terminal skills and an AWS account of your own.
2. Start at [Foundation · Chapter 01](Docs/01-Foundation/01-what-is-cloud-and-why-aws.md).
3. Set up a billing alarm before any lab ([Foundation · Chapter 03](Docs/01-Foundation/03-setting-up-your-account-safely.md)).
4. Always run each chapter's cleanup section.

## Repository layout

```
.
├── README.md                 ← you are here
└── Docs/
    ├── README.md             ← detailed course map
    ├── 01-Foundation/        ← 15 chapters + Lab 1
    ├── 02-Associate/         ← 15 chapters + Lab 2
    ├── 03-Professional/      ← 15 chapters + Lab 3
    ├── 04-Senior/            ← 15 chapters + Capstone
    └── Appendix/
```

## A note on accuracy

AWS changes constantly. Prices, quotas, service limits and exam details are marked "check current" where they change often. Always confirm against the official [AWS documentation](https://docs.aws.amazon.com/) before relying on a specific number. Corrections are welcome through issues and pull requests.

## Cost warning

Most labs fit in the AWS Free Tier, but some (NAT gateways, load balancers, RDS Multi-AZ, EKS) cost money while they run. Each lab lists its estimated cost. You are responsible for charges in your own account.
