# Certification Map

This course is built to make you a capable engineer, not to teach to any one exam. It does, however, cover most of what the main AWS certifications test. This page maps each relevant certification to the chapters that prepare you for it, suggests an order to take them in, and collects practical exam tips.

> **Check the current exam guide before you study.** AWS publishes an official exam guide for every certification with the current exam code, domains, weights, in-scope services and question format. AWS revises exams every few years, renames them and retires old versions. The codes and weights below were correct when this course was written; treat every number on this page as "check current exam guide".

Chapter codes: F = [Foundation](../01-Foundation/README.md), A = [Associate](../02-Associate/README.md), P = [Professional](../03-Professional/README.md), S = [Senior](../04-Senior/README.md). For example, A07 is Associate chapter 07.

---

## 1. Overview

| Certification | Code (check current) | Level in this course | Recommended experience (per AWS, check current) |
|---|---|---|---|
| Cloud Practitioner | CLF-C02 | Foundation | Around 6 months of exposure to AWS; no hands-on requirement |
| Solutions Architect – Associate | SAA-C03 | Associate | About 1 year designing on AWS |
| Developer – Associate | DVA-C02 | Associate (+ parts of Professional) | About 1 year developing on AWS |
| SysOps Administrator – Associate, renamed **CloudOps Engineer – Associate** | SOA-C02, replaced by a new version (check current) | Associate (+ parts of Professional) | About 1 year operating AWS workloads |
| DevOps Engineer – Professional | DOP-C02 | Professional | About 2 years provisioning, operating and managing AWS |
| Security – Specialty | SCS-C02 (check current: a newer version may have replaced it) | Professional (+ Senior S02, S03, S10, S11) | Several years in IT security, about 2 years securing AWS |
| Solutions Architect – Professional | SAP-C02 | Senior | About 2 years designing and deploying on AWS |
| Advanced Networking – Specialty | ANS-C01 | Senior S04, S05 + Associate A01, A02, A05 | Deep networking experience, on-premises and AWS |

Typical format (check current): foundational about 65 questions in 90 minutes; associate about 65 questions in 130 minutes; professional and specialty about 65-75 questions in 170-180 minutes. Questions are multiple choice (one answer) and multiple response (two or more answers); some exams have added newer question types such as ordering, matching and case studies. A portion of questions are unscored. Scores are scaled from 100 to 1000; passing scores are around 700 for foundational, 720 for associate and 750 for professional and specialty exams (check current). Certifications are valid for three years.

---

## 2. Certification by certification

### 2.1 AWS Certified Cloud Practitioner (CLF-C02)

**Who it's for:** anyone who needs to talk about AWS with confidence: new engineers, managers, sales, finance. Optional for engineers, but a cheap confidence-builder.

| Domain (weights: check current exam guide) | Approx. weight | Chapters |
|---|---|---|
| 1 · Cloud Concepts | 24% | F01, F02, F15, S01 (Well-Architected pillars at a high level) |
| 2 · Security and Compliance | 30% | F01, F03, F05, F11, F12, F14 |
| 3 · Cloud Technology and Services | 34% | F02, F04, F06-F14, plus a skim of A07, A10, A11, A13 for service names |
| 4 · Billing, Pricing and Support | 12% | F15 |

**Covered by:** the whole Foundation level. The exam is broad and shallow: it asks what a service is for more than how to configure it. Skim the names and purposes of services this course doesn't teach in depth (for example Amazon Connect, AWS Outposts, Amazon SageMaker), because they can appear as answer options.

### 2.2 AWS Certified Solutions Architect – Associate (SAA-C03)

**Who it's for:** the most popular AWS certification and the best first technical one. Tests designing architectures that are secure, resilient, performant and cost-effective.

| Domain (weights: check current exam guide) | Approx. weight | Chapters |
|---|---|---|
| 1 · Design Secure Architectures | 30% | F05, F11, F12, A02, A14, P09, P10, P12, S02 (SCP basics) |
| 2 · Design Resilient Architectures | 26% | A01, A03, A04, A05, A06, A13, S06 (DR strategies) |
| 3 · Design High-Performing Architectures | 24% | A06, A07, A08, A09, A10, A11, A12, S07 (Kinesis, Athena, Glue basics) |
| 4 · Design Cost-Optimized Architectures | 20% | F15, A09 (storage classes), F07 (purchase options), S08 |

**Covered by:** Foundation + Associate levels, plus the listed Professional and Senior chapters at overview depth. SAA questions are long scenarios: learn to spot the key constraint ("most cost-effective", "least operational overhead", "without changing the application").

### 2.3 AWS Certified Developer – Associate (DVA-C02)

**Who it's for:** developers who write code against AWS services, especially serverless.

| Domain (weights: check current exam guide) | Approx. weight | Chapters |
|---|---|---|
| 1 · Development with AWS Services | 32% | A07, A11, A12, A13, P08 |
| 2 · Security | 26% | A14, P09, P10, A12 (authorizers, Cognito at overview level) |
| 3 · Deployment | 24% | P01, P03, P04, P15 (Lambda aliases, CodeDeploy) |
| 4 · Troubleshooting and Optimization | 18% | A15, P13 (X-Ray, structured logs), A08 |

**Covered by:** Associate chapters A07, A11-A15, and Professional P01, P03, P04, P08-P10, P13, P15. Expect detailed questions on DynamoDB (keys, indexes, consistency, capacity calculations), Lambda configuration, API Gateway stages and SQS/SNS behavior. Learn the SDK concepts: credential provider chain, retries with exponential backoff, pagination.

### 2.4 AWS Certified SysOps Administrator – Associate (SOA-C02), now CloudOps Engineer – Associate

**Name change:** AWS renamed this certification to **AWS Certified CloudOps Engineer – Associate** with a new exam version that adds more on containers, multi-account operations and modern tooling. Check the current exam guide for the code, domains and weights. The SOA-C02 domains below give the shape of the topics.

| Domain, SOA-C02 (weights: check current exam guide) | Approx. weight | Chapters |
|---|---|---|
| 1 · Monitoring, Logging and Remediation | 20% | F14, A15, P13, P11 (Config remediation) |
| 2 · Reliability and Business Continuity | 16% | A03, A04, A06, A09, S06 |
| 3 · Deployment, Provisioning and Automation | 18% | P01, P14, A04, P15 |
| 4 · Security and Compliance | 16% | A14, P10, P11, F11 |
| 5 · Networking and Content Delivery | 18% | F12, A01, A02, A05, A10 |
| 6 · Cost and Performance Optimization | 12% | F15, S08, F09 (EBS types) |

**Covered by:** Foundation + Associate, plus P01, P06, P07 (for the newer version's container content), P11, P13, P14, S02. This is the most operational associate exam: CloudWatch agent, Systems Manager, CloudFormation troubleshooting, backup and restore, and VPC troubleshooting matter a lot. Do the labs.

### 2.5 AWS Certified DevOps Engineer – Professional (DOP-C02)

**Who it's for:** engineers who build pipelines, automate infrastructure and run production.

| Domain (weights: check current exam guide) | Approx. weight | Chapters |
|---|---|---|
| 1 · SDLC Automation | 22% | P04, P15, P05 |
| 2 · Configuration Management and IaC | 17% | P01, P02, P03, P14, S02, S14 (StackSets, account vending) |
| 3 · Resilient Cloud Solutions | 15% | A03-A07, S05, S06 |
| 4 · Monitoring and Logging | 15% | A15, P13 |
| 5 · Incident and Event Response | 14% | A13 (EventBridge), P11, P14 (Automation), S10 |
| 6 · Security and Compliance | 17% | A14, P09, P10, P11, S03, S11 |

**Covered by:** the whole Professional level, built on Associate, plus Senior S02, S05, S06, S10, S11, S14. The exam leans heavily on AWS-native tools (CodePipeline, CodeBuild, CodeDeploy, CloudFormation, Systems Manager, Config, EventBridge): if you used Terraform and GitHub Actions in P02 and P04, review the AWS-native equivalents.

### 2.6 AWS Certified Security – Specialty (SCS-C02)

**Version note:** AWS has been refreshing this exam; a newer version may have replaced SCS-C02. Check the current exam guide.

| Domain, SCS-C02 (weights: check current exam guide) | Approx. weight | Chapters |
|---|---|---|
| 1 · Threat Detection and Incident Response | 14% | P11, S10 |
| 2 · Security Logging and Monitoring | 18% | F14, A15, P11, P13 |
| 3 · Infrastructure Security | 20% | F12, A01, A02, P12, S04 |
| 4 · Identity and Access Management | 16% | F05, A14, S03 |
| 5 · Data Protection | 18% | F11, A09, P09, P10 |
| 6 · Management and Security Governance | 14% | S02, S11, S14 |

**Covered by:** Professional P09-P12 and Senior S02, S03, S10, S11, built on F05, A14. Expect deep questions on KMS key policies and grants, cross-account access, S3 policy evaluation, CloudTrail and log integrity, and incident response steps. Know exactly what each security service does and does not do.

### 2.7 AWS Certified Solutions Architect – Professional (SAP-C02)

**Who it's for:** senior engineers and architects designing for large organizations.

| Domain (weights: check current exam guide) | Approx. weight | Chapters |
|---|---|---|
| 1 · Design Solutions for Organizational Complexity | 26% | S02, S03, S04, S11, S14 |
| 2 · Design for New Solutions | 29% | S01, S05, S06, S07, S09, A-level services |
| 3 · Continuous Improvement for Existing Solutions | 25% | S01, S08, S13, P13, P15 |
| 4 · Accelerate Workload Migration and Modernization | 20% | S12, P05-P08 |

**Covered by:** the whole Senior level, plus broad recall of every Associate and Professional service. The questions are long, with four plausible answers; the skill being tested is eliminating options against stated constraints (cost, operational overhead, time, compliance). Practice reading speed.

### 2.8 AWS Certified Advanced Networking – Specialty (ANS-C01)

**Who it's for:** network engineers and architects running hybrid and large multi-VPC networks.

| Domain (weights: check current exam guide) | Approx. weight | Chapters |
|---|---|---|
| 1 · Network Design | 30% | A01, A02, A05, A10, S04, S05 |
| 2 · Network Implementation | 26% | A01, A02, S04, P01/P02 (network as code) |
| 3 · Network Management and Operation | 20% | F12 (Flow Logs), A15, S04 |
| 4 · Network Security, Compliance and Governance | 24% | P12, S02, S10 |

**Covered by:** this course gives the foundation (A01, A02, A05, A10, P12, S04, S05) but ANS goes deeper than any chapter: BGP attributes and path selection, Direct Connect virtual interfaces and link aggregation, Transit Gateway route tables and Connect attachments, Route 53 Resolver endpoints and rules for hybrid DNS, PrivateLink at scale, and IPv6. Plan extra study and hands-on time beyond the course.

---

## 3. Suggested study order

```
Foundation level ──► (optional) CLF-C02
        │
Associate level ───► SAA-C03  ──► DVA-C02 and/or CloudOps Engineer Associate
        │                         (pick by role; each takes weeks, not months, after SAA)
Professional level ─► DOP-C02  ──► Security Specialty
        │
Senior level ──────► SAP-C02  ──► (optional) ANS-C01 for network-heavy roles
```

| If your role is... | Suggested path |
|---|---|
| New to cloud | CLF-C02 → SAA-C03 |
| Software developer | SAA-C03 → DVA-C02 → DOP-C02 |
| Operations / SRE | SAA-C03 → CloudOps Engineer Associate → DOP-C02 |
| Security engineer | SAA-C03 → Security Specialty (→ DOP-C02) |
| Architect | SAA-C03 → SAP-C02 (→ ANS-C01 or Security Specialty) |
| Network engineer | SAA-C03 → ANS-C01 |

Notes:

- **Skip CLF-C02 if you are technical** and go straight to SAA-C03; it covers everything CLF does, in more depth.
- **Take the Associate exams close together.** SAA, DVA and the CloudOps exam overlap heavily; sitting them within a few months reuses most of your study.
- **Professional exams have no prerequisite**, but attempting them without an associate first is hard.
- **Recertify every three years.** Passing a higher-level exam can renew lower ones in the same path; check AWS's current recertification rules.

---

## 4. Exam tips

**Preparation**

1. **Read the official exam guide first**, including the in-scope and out-of-scope services lists. Study against it, not against rumors.
2. **Take the official practice question set** on AWS Skill Builder early to calibrate, and an official or reputable practice exam near the end.
3. **Hands-on beats reading.** The labs in this course are what make scenario questions easy, because you recognize the configuration problem.
4. **Read the FAQs** for core services (EC2, S3, VPC, RDS, DynamoDB, Lambda, IAM). Many exam facts come from them.
5. **Know the "why" of each service**: "least operational overhead" usually points to managed or serverless; "most cost-effective" to storage classes, Spot or Savings Plans; "without code changes" to configuration-level options.

**During the exam**

1. **Find the constraint word first:** cheapest, fastest, least effort, most secure, highly available, without downtime. Several answers will work; only one fits the constraint.
2. **Eliminate wrong answers:** options using a service for something it can't do, options adding unnecessary components, options that need custom code when a managed feature exists.
3. **Watch "multiple response" questions**: they tell you how many to choose.
4. **Flag and move on.** Don't spend five minutes on one question; come back at the end. There is no penalty for guessing, so never leave a question blank.
5. **Manage time on professional exams**: about 2-2.5 minutes per question. Read the last sentence (the actual question) before the long scenario.

**Exam logistics (check current)**

- Online proctored or at a test center. For online, test your system beforehand, clear your desk and expect identity checks.
- Non-native English speakers can request extra time (an accommodation) before booking.
- After passing an exam, AWS has offered a discount voucher for the next one; check current benefits.

---

**Back to:** [Appendix](README.md) · **Course home:** [README](../README.md)
