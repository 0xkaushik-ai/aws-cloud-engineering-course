# 2 · Associate — build it to stay up

The Foundation level taught you to use AWS: one instance, one bucket, one database. The Associate level teaches you to build systems that **keep working when parts of them fail**. You'll design your own VPCs, spread workloads across Availability Zones behind load balancers and Auto Scaling groups, choose the right database and cache, put content at the edge, and move from servers to event-driven serverless designs with Lambda, API Gateway and messaging. You'll finish with the two skills every production system depends on: precise IAM and real observability.

Every chapter still runs from the CLI, still ends with a cleanup section, and now adds design trade-offs and scenario-style exam questions.

**Before you start:** complete the [Foundation level](../01-Foundation/README.md) or be comfortable with IAM policies and roles, EC2, S3, the default VPC, security groups, RDS basics and CloudWatch alarms.

## After this level you will be able to

- Design a custom multi-AZ VPC with public, private and isolated subnets, and connect VPCs to each other and to AWS services privately.
- Put an application behind an Application or Network Load Balancer and scale it automatically with launch templates and Auto Scaling groups.
- Route users with Route 53 using alias records, health checks and failover, weighted and latency routing.
- Run relational databases with Multi-AZ, read replicas and Aurora; model data for DynamoDB; and add ElastiCache where it pays off.
- Protect and manage S3 data with versioning, lifecycle rules and replication, and serve content globally with CloudFront.
- Build serverless APIs with Lambda and API Gateway, and decouple components with SQS, SNS and EventBridge.
- Reason through IAM policy evaluation across identity, resource, boundary, session and organization policies, and use roles and STS for cross-account access.
- Instrument systems with custom metrics, Logs Insights, dashboards, composite alarms and anomaly detection.
- Build, break and repair a highly available three-tier application, and tear it down completely.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 01 | [Custom VPC design](01-custom-vpc-design.md) | CIDR planning, multi-AZ subnet tiers, route tables, NAT gateways, IPv6 |
| 02 | [VPC connectivity: peering and endpoints](02-vpc-connectivity-peering-and-endpoints.md) | VPC peering, gateway and interface endpoints, PrivateLink |
| 03 | [Elastic Load Balancing](03-elastic-load-balancing.md) | ALB, NLB and GWLB, listeners, target groups, health checks, TLS |
| 04 | [Auto Scaling and launch templates](04-auto-scaling-and-launch-templates.md) | Launch templates, Auto Scaling groups, scaling policies, lifecycle hooks, instance refresh |
| 05 | [Route 53 and DNS routing](05-route53-and-dns-routing.md) | Hosted zones, alias records, routing policies, health checks and DNS failover |
| 06 | [RDS in depth and Aurora](06-rds-in-depth-and-aurora.md) | Multi-AZ, read replicas, backups and restores, RDS Proxy, Aurora architecture |
| 07 | [DynamoDB](07-dynamodb.md) | Keys and access patterns, capacity modes, indexes, streams, TTL, global tables |
| 08 | [Caching with ElastiCache](08-caching-with-elasticache.md) | Redis/Valkey vs Memcached, caching strategies, eviction, replication and failover |
| 09 | [S3 advanced: versioning, lifecycle, replication](09-s3-advanced.md) | Versioning, MFA delete, Object Lock, lifecycle transitions, CRR/SRR, event notifications |
| 10 | [CloudFront CDN](10-cloudfront-cdn.md) | Distributions, origins, cache behaviors and policies, OAC, invalidations, signed URLs |
| 11 | [Lambda fundamentals](11-lambda-fundamentals.md) | Execution model, invocation types, cold starts, concurrency, layers, versions and aliases, destinations |
| 12 | [API Gateway](12-api-gateway.md) | REST vs HTTP vs WebSocket APIs, Lambda proxy, throttling and usage plans, authorizers, CORS, custom domains, caching |
| 13 | [Messaging: SQS, SNS and EventBridge](13-messaging-sqs-sns-eventbridge.md) | Standard vs FIFO queues, visibility timeout, DLQs and redrive, fan-out, filtering, event buses, Scheduler |
| 14 | [IAM in depth: roles, STS and policy evaluation](14-iam-in-depth.md) | Trust policies, AssumeRole, cross-account access, external ID, full policy evaluation logic, ABAC, Access Analyzer |
| 15 | [CloudWatch in depth: logs, dashboards and alerting](15-cloudwatch-in-depth.md) | Custom and high-resolution metrics, metric math, Logs Insights, metric and subscription filters, composite alarms, anomaly detection, dashboards, the agent, Synthetics |
| Lab 2 | [A highly available three-tier web app](lab-2-highly-available-three-tier-app.md) | Capstone: custom VPC across two AZs, ALB, Auto Scaling app tier in private subnets, Multi-AZ RDS, security group chaining, alarms, failover tests and full teardown |

The chapters fall into four blocks: **network** (01-02), **compute that stays up** (03-05), **data** (06-10) and **serverless, security and operations** (11-15). Work through them in order; Lab 2 uses chapters 01-06, 14 and 15 directly, and the serverless chapters prepare you for the stretch goals and for the Professional level.

## Certifications

This level maps to the three AWS Associate certifications. You don't need all three; pick the one that matches your role, and use the others' domains as a checklist.

| Certification | Who it's for | Main chapters |
|---|---|---|
| **Solutions Architect – Associate (SAA-C03)** | Designing systems: the most common first Associate exam | All chapters; especially 01-10, 13 and 14 |
| **Developer – Associate (DVA-C02)** | Building and deploying applications on AWS | 07, 08, 11, 12, 13, 14, 15 |
| **SysOps Administrator – Associate (SOA-C02)** | Operating, monitoring and troubleshooting workloads | 01-06, 09, 10, 14, 15 and Lab 2 |

SAA-C03 domains and where they are covered:

| SAA-C03 domain | Weight | Main chapters |
|---|---|---|
| 1 · Design secure architectures | 30% | 01, 02, 09, 10, 12, 14 |
| 2 · Design resilient architectures | 26% | 03, 04, 05, 06, 13, Lab 2 |
| 3 · Design high-performing architectures | 24% | 06, 07, 08, 10, 11 |
| 4 · Design cost-optimized architectures | 20% | 01, 04, 07, 09, 11, and the cost notes in every chapter |

AWS revises exam guides and codes over time (the SysOps exam in particular has been reworked). Check the current exam guide on the AWS Certification site before you book, and see the [certification map](../Appendix/certification-map.md) in the Appendix.

## How to work through this level

- **Use your own account in `us-east-1`**, with the budget from Foundation Chapter 15 still in place.
- **Watch the hourly costs.** This level introduces resources that bill whether you use them or not: NAT gateways, load balancers, Multi-AZ databases, ElastiCache nodes, provisioned concurrency and API caches. Each chapter flags them. Do labs in one sitting and run the cleanup the same day.
- **Run every cleanup section**, then run the all-regions leftovers script from Foundation Chapter 15 at the end of each week.
- **Read the scenario questions out loud.** Associate exams test choosing between correct-looking options; the review questions in each chapter are written in that style.

**Previous level:** [1 · Foundation](../01-Foundation/README.md) · **Next level:** [3 · Professional](../03-Professional/README.md) · **Course home:** [README](../README.md)
