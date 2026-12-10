# 1 · Foundation — understand and use it

The Foundation level takes you from "what is the cloud?" to building, securing, monitoring and paying for a small but real workload on AWS. You'll learn the core services every AWS engineer uses daily (IAM, EC2, EBS, S3, VPC, RDS, CloudWatch, CloudTrail), always from the command line as well as the console, and always with security and cost in mind.

No previous AWS experience is needed. Basic Linux terminal skills help.

## After this level you will be able to

- Explain cloud computing, the AWS global infrastructure and the shared responsibility model in plain language.
- Set up an AWS account safely: root MFA, no root access keys, an admin identity and a billing alert.
- Drive AWS confidently from the CLI, including `--query` filtering and named profiles.
- Write IAM policies and roles that follow least privilege.
- Launch, connect to and manage EC2 instances without opening SSH, and manage their EBS storage and snapshots.
- Store and share data in S3 securely, and host a static website.
- Read and build a VPC, and control traffic with security groups and network ACLs.
- Run a managed relational database with RDS that is not exposed to the internet.
- Monitor resources with CloudWatch alarms and investigate "who did this?" with CloudTrail.
- Estimate, track and control your AWS bill, and find forgotten resources in every region.
- Tear down everything you built, in the right order.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 01 | [What cloud computing is, and why AWS](01-what-is-cloud-and-why-aws.md) | Cloud definition, service and deployment models, shared responsibility, installing the CLI |
| 02 | [AWS global infrastructure](02-aws-global-infrastructure.md) | Regions, Availability Zones, edge locations, and how to choose a region |
| 03 | [Setting up your account safely](03-setting-up-your-account-safely.md) | Root user protection, MFA, an admin identity, first billing alerts |
| 04 | [The AWS Console and CLI](04-console-and-cli.md) | Console navigation, CLI configuration, profiles, output formats and JMESPath queries |
| 05 | [IAM fundamentals](05-iam-fundamentals.md) | Users, groups, roles and policies, and the principle of least privilege |
| 06 | [Networking basics for the cloud](06-networking-basics.md) | IP addressing, CIDR, ports, DNS and routing as they apply to AWS |
| 07 | [EC2 fundamentals](07-ec2-fundamentals.md) | Instance types, AMIs, launching, user data, purchase options |
| 08 | [Connecting to and managing EC2](08-connecting-and-managing-ec2.md) | SSH, EC2 Instance Connect, Session Manager, instance lifecycle |
| 09 | [EBS storage and snapshots](09-ebs-storage-and-snapshots.md) | Volume types, attaching and resizing volumes, snapshots and restores |
| 10 | [S3 fundamentals](10-s3-fundamentals.md) | Buckets, objects, storage classes, and the `aws s3` and `aws s3api` commands |
| 11 | [S3 security and static website hosting](11-s3-security-and-static-websites.md) | Block Public Access, bucket policies, encryption, presigned URLs, static sites |
| 12 | [VPC basics, security groups and NACLs](12-vpc-security-groups-and-nacls.md) | Default VPC, public vs private subnets, route tables, stateful vs stateless firewalls, Flow Logs |
| 13 | [Databases with RDS](13-databases-with-rds.md) | Managed relational databases, backups, Multi-AZ, private access, managed passwords |
| 14 | [Monitoring with CloudWatch and CloudTrail](14-monitoring-cloudwatch-and-cloudtrail.md) | Metrics, alarms, SNS, logs, and auditing API activity |
| 15 | [Pricing, billing and cost control](15-pricing-billing-and-cost-control.md) | Cost drivers, Free Tier, Cost Explorer, Budgets, anomaly detection, support plans |
| Lab 1 | [A secure website on EC2 and S3](lab-1-secure-website.md) | Capstone: nginx on EC2 with private S3 assets, least-privilege IAM, no SSH, alarms, budget, audit and full teardown |

Work through the chapters in order: each one builds on the previous ones, and Lab 1 uses all of them.

## Certification

This level maps to the **AWS Certified Cloud Practitioner (CLF-C02)** exam. Its four domains are covered as follows:

| Exam domain | Weight | Main chapters |
|---|---|---|
| 1 · Cloud Concepts | 24% | 01, 02, 15 |
| 2 · Security and Compliance | 30% | 01, 03, 05, 11, 12, 14 |
| 3 · Cloud Technology and Services | 34% | 02, 04, 06-14 |
| 4 · Billing, Pricing and Support | 12% | 15 |

The labs and CLI work go beyond what the exam requires; they are what makes the knowledge stick and prepares you for the Associate level.

## How to work through this level

- **Use your own account**, set up as in Chapter 03, in region `us-east-1`.
- **Run every cleanup section.** Most labs fit in the Free Tier, but only if you delete what you create.
- **Keep the budget from Chapter 15 permanently**, and run its all-regions leftovers script at the end of the level.

**Next level:** [2 · Associate](../02-Associate/README.md) · **Course home:** [README](../README.md)
