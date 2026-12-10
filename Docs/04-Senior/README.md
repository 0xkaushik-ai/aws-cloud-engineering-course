# 4 · Senior — design, defend and scale

The Professional level taught you to automate and secure a workload. The Senior level is about **judgment**: designing systems for a whole organization, choosing between options that are all technically correct, writing down why, and defending the choice in front of people who will challenge it. You'll structure dozens of accounts, federate identity, connect data centers and regions, plan for disasters you hope never happen, find the limits of a system before customers do, respond to security incidents, govern for compliance, migrate legacy estates, break things on purpose, and build platforms other teams build on.

Every chapter still has theory, a scenario, real commands, a lab and a cleanup section. The difference is the emphasis: trade-offs, decision frameworks, failure modes and "when not to use this". The scenarios are framed as design reviews with options compared, and the review questions are long scenarios in the style of the Solutions Architect Professional exam.

**Before you start:** complete the [Professional level](../03-Professional/README.md) or be comfortable with Infrastructure as Code (CloudFormation, Terraform or CDK), CI/CD pipelines, containers on ECS or EKS, serverless with Step Functions, KMS and secrets, the AWS detection services, and deployment strategies with automatic rollback.

## After this level you will be able to

- Review a workload against the Well-Architected Framework and turn findings into a prioritized plan.
- Design an AWS Organizations structure with OUs, SCPs, RCPs and delegated administrators, and federate workforce identity with IAM Identity Center.
- Connect on-premises networks and many VPCs with Site-to-Site VPN, Direct Connect and Transit Gateway.
- Design multi-region architectures and choose a disaster recovery strategy from RPO, RTO and cost, then prove it with a test.
- Build a data platform with a data lake, Glue, Athena and Kinesis.
- Run FinOps: allocation, unit economics, commitments and organization-wide cost controls.
- Find and manage the quotas, limits and capacity constraints that decide how far a system can scale, and use backoff, isolation and shuffle sharding to survive them.
- Design layered security with central logging and security accounts, and lead an incident from detection to blameless review.
- Govern an organization for compliance with Control Tower, Config and Audit Manager, including data residency.
- Plan a migration portfolio with the 7 Rs and execute it with MGN and DMS.
- Run chaos experiments with Fault Injection Service and game days.
- Build a landing zone and an internal platform that product teams can use without tickets.
- Write ADRs and design documents, run design reviews, and explain technical choices to executives.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 01 | [The Well-Architected Framework](01-well-architected-framework.md) | The six pillars, design principles, lenses, running a review with the Well-Architected Tool, prioritizing risks |
| 02 | [Multi-account strategy: Organizations and SCPs](02-multi-account-strategy.md) | Why multiple accounts, OU design, SCPs and RCPs, allow-list vs deny-list, delegated administrators, consolidated billing |
| 03 | [Identity at scale: IAM Identity Center and federation](03-identity-at-scale.md) | Workforce identity, external IdPs, SCIM, permission sets, ABAC, break-glass access |
| 04 | [Hybrid networking: VPN, Direct Connect, Transit Gateway](04-hybrid-networking.md) | Site-to-Site VPN, Direct Connect resiliency models, Transit Gateway routing and segmentation, hybrid DNS, IPAM |
| 05 | [Multi-region architecture](05-multi-region-architecture.md) | Active-passive vs active-active, data replication, consistency trade-offs, global routing, cells, static stability, Application Recovery Controller |
| 06 | [Disaster recovery: RPO, RTO and strategies](06-disaster-recovery.md) | Backup and restore, pilot light, warm standby, multi-site; AWS Backup, Elastic Disaster Recovery, DR testing |
| 07 | [Data platforms: data lake, Glue, Athena, Kinesis](07-data-platforms.md) | Lake architecture and zones, Glue catalog and jobs, Lake Formation, Athena, streaming with Kinesis |
| 08 | [Cost optimization and FinOps](08-cost-optimization-and-finops.md) | FinOps framework, unit economics, tagging, CUR 2.0, Savings Plans and RIs, Spot, budgets and anomaly detection |
| 09 | [Quotas, limits and scaling at scale](09-quotas-limits-and-scaling.md) | Quotas vs hard limits, Service Quotas, throttling and backoff with jitter, Lambda and vCPU limits, IP exhaustion, shuffle sharding, load testing, capacity reservations |
| 10 | [Security architecture and incident response](10-security-architecture-and-incident-response.md) | Defense in depth, zero trust, preventive/detective/responsive controls, security accounts, NIST lifecycle, IR playbooks, post-incident review |
| 11 | [Governance and compliance](11-governance-and-compliance.md) | Control Tower controls, Config at organization scale, compliance frameworks, Artifact, Audit Manager, data residency, tag policies |
| 12 | [Migration strategy: the 7 Rs, MGN and DMS](12-migration-strategy.md) | Discovery and portfolio assessment, the 7 Rs, migration waves, Application Migration Service, Database Migration Service |
| 13 | [Chaos engineering and resilience testing](13-chaos-engineering-and-resilience.md) | Steady-state hypotheses, blast radius, Fault Injection Service, game days, Resilience Hub |
| 14 | [Platform engineering and landing zones](14-platform-engineering-and-landing-zones.md) | Landing zone design, Control Tower, Account Factory and AFT, golden paths, Service Catalog, platform as a product |
| 15 | [Architecture decisions, design reviews and leading cloud teams](15-architecture-decisions-and-leading-teams.md) | ADRs, trade-off analysis, design documents and reviews, one-way vs two-way doors, communicating with executives, on-call and postmortems |
| Capstone | [Design, build, defend and run a production system](capstone.md) | A business brief for a fictional grocery company; multi-account setup, IaC, CI/CD, multi-AZ and DR, security baseline, observability, cost model, ADRs, chaos experiment, IR tabletop, design review, grading rubric and full teardown |

The chapters fall into four blocks: **organization and connectivity** (01-04), **resilience and data at scale** (05-09), **security, governance and change** (10-12) and **running and leading** (13-15). Work through them in order. The capstone draws on every chapter of this level and on the labs from earlier levels; plan two to four weeks for it.

## Certifications

This level maps to the **AWS Certified Solutions Architect – Professional (SAP-C02)** exam. Its questions are long scenarios where several answers work and you must pick the one that best fits stated constraints (cost, operational overhead, time, compliance). The design-review framing of this level is practice for exactly that.

| SAP-C02 domain | Weight | Main chapters |
|---|---|---|
| 1 · Design solutions for organizational complexity | 26% | 02, 03, 04, 08, 10, 11, 14 |
| 2 · Design for new solutions | 29% | 01, 05, 06, 07, 09, 10, 13 |
| 3 · Continuous improvement for existing solutions | 25% | 01, 06, 08, 09, 13, 15 |
| 4 · Accelerate workload migration and modernization | 20% | 04, 07, 12 |

Optional specialty certifications that build on this level: **Security – Specialty** (chapters 02, 03, 10, 11, with Professional chapters 09-12) and **Advanced Networking – Specialty** (chapter 04, 05 and the Associate networking chapters).

AWS revises exam guides, codes and domain weights over time. Check the current exam guide on the AWS Certification site before you book, and see the [certification map](../Appendix/certification-map.md) in the Appendix.

## How to work through this level

- **You need an organization, not just an account.** Several chapters (02, 03, 10, 11, 14) and the capstone create OUs, SCPs and member accounts. Use a dedicated management account for learning, never your employer's, and keep the budget from Foundation Chapter 15 on it.
- **Expect higher lab costs.** Direct Connect, Transit Gateway attachments, multi-region replicas, NAT gateways, organization-wide security services and load tests all bill. Each chapter flags them; run the cleanup the same day, and use the all-regions leftovers script weekly. Remember that closed member accounts stay suspended for a period before they disappear.
- **Write things down.** For every lab, write a short ADR or design note even when the chapter does not ask. The capstone and senior interviews both reward a habit of explicit decisions.
- **Argue with the scenarios.** Each design review in this level chose one option. Before reading the decision, pick your own and defend it; then compare.

**Previous level:** [3 · Professional](../03-Professional/README.md) · **Next:** [Appendix](../Appendix/README.md) · **Course home:** [README](../README.md)
