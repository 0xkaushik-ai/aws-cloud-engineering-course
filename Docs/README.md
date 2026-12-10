# AWS Cloud Engineering: From Foundation to Senior

Most AWS courses stop at "you passed the exam". This one keeps going. It teaches how to use AWS, how to build systems that stay up, how to automate and secure them, and how a senior engineer decides, defends and runs cloud architecture at company scale.

Every chapter follows the same shape:

1. **Theory**: the concepts, explained in depth.
2. **Real-world scenario**: a realistic company problem and how the topic solves it.
3. **Commands**: the AWS CLI (and other) commands you actually run, each one explained.

Each chapter also ends with a hands-on lab, cleanup commands (so you never get a surprise bill), common mistakes and review questions.

---

## Course map

| Level | Chapters | Lab |
|---|---|---|
| [**1 · Foundation**](01-Foundation/README.md)<br>("understand and use it") | 01 What cloud computing is, and why AWS · 02 AWS global infrastructure · 03 Setting up your account safely · 04 The AWS Console and CLI · 05 IAM fundamentals · 06 Networking basics for the cloud · 07 EC2 fundamentals · 08 Connecting to and managing EC2 · 09 EBS storage and snapshots · 10 S3 fundamentals · 11 S3 security and static website hosting · 12 VPC basics, security groups and NACLs · 13 Databases with RDS · 14 Monitoring with CloudWatch and CloudTrail · 15 Pricing, billing and cost control | **Lab 1:** a website on EC2 with assets in S3, locked down with IAM, monitored, with a billing alarm and full teardown |
| [**2 · Associate**](02-Associate/README.md)<br>("build it to stay up") | 01 Custom VPC design · 02 VPC connectivity: peering and endpoints · 03 Elastic Load Balancing · 04 Auto Scaling and launch templates · 05 Route 53 and DNS routing · 06 RDS in depth and Aurora · 07 DynamoDB · 08 Caching with ElastiCache · 09 S3 advanced: versioning, lifecycle, replication · 10 CloudFront CDN · 11 Lambda fundamentals · 12 API Gateway · 13 Messaging: SQS, SNS and EventBridge · 14 IAM in depth: roles, STS and policy evaluation · 15 CloudWatch in depth: logs, dashboards and alerting | **Lab 2:** a highly available three-tier web app across two Availability Zones |
| [**3 · Professional**](03-Professional/README.md)<br>("automate and secure it") | 01 Infrastructure as Code with CloudFormation · 02 Terraform on AWS · 03 AWS CDK · 04 CI/CD pipelines · 05 Containers, Docker and ECR · 06 ECS and Fargate · 07 Kubernetes with EKS · 08 Serverless architecture and Step Functions · 09 Secrets and configuration · 10 Encryption with KMS · 11 Threat detection: GuardDuty, Security Hub, Inspector, Config · 12 Edge security: WAF, Shield and Network Firewall · 13 Observability: tracing and structured logging · 14 Fleet operations with Systems Manager · 15 Deployment strategies: blue/green, canary and rollback | **Lab 3:** a containerized app built with IaC and shipped through a secure CI/CD pipeline |
| [**4 · Senior**](04-Senior/README.md)<br>("design, defend and scale") | 01 The Well-Architected Framework · 02 Multi-account strategy: Organizations and SCPs · 03 Identity at scale: IAM Identity Center and federation · 04 Hybrid networking: VPN, Direct Connect, Transit Gateway · 05 Multi-region architecture · 06 Disaster recovery: RPO, RTO and strategies · 07 Data platforms: data lake, Glue, Athena, Kinesis · 08 Cost optimization and FinOps · 09 Quotas, limits and scaling at scale · 10 Security architecture and incident response · 11 Governance and compliance · 12 Migration strategy: the 7 Rs, MGN and DMS · 13 Chaos engineering and resilience testing · 14 Platform engineering and landing zones · 15 Architecture decisions, design reviews and leading cloud teams | **Capstone:** design, build, defend and run a production system end to end |

The [**Appendix**](Appendix/README.md) has an AWS CLI cheat sheet, a glossary, self-assessment and interview questions, a certification map and a reading list.

---

## Certification map

| Level | Matching AWS certification |
|---|---|
| Foundation | AWS Certified Cloud Practitioner (CLF-C02) |
| Associate | Solutions Architect Associate (SAA-C03), Developer Associate, SysOps Administrator Associate |
| Professional | DevOps Engineer Professional, Security Specialty |
| Senior | Solutions Architect Professional (SAP-C02) |

---

## Before you start

- **Prerequisites:** basic Linux terminal use, a rough idea of what IP addresses and DNS are, and Git. Foundation chapter 06 covers the networking you need.
- **An AWS account** of your own. Chapter 03 shows how to set it up safely.
- **Cost:** most labs fit inside the AWS Free Tier. Every chapter ends with a cleanup section: always run it.

## Folder layout

```
Docs/
├── README.md            ← you are here
├── 01-Foundation/       ← 15 chapters + Lab 1
├── 02-Associate/        ← 15 chapters + Lab 2
├── 03-Professional/     ← 15 chapters + Lab 3
├── 04-Senior/           ← 15 chapters + Capstone
└── Appendix/
```
