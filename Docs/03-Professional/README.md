# 3 · Professional — automate and secure it

The Associate level taught you to build systems that stay up. The Professional level teaches you to build them **the way teams run them in production**: every resource defined as code, every change shipped through a pipeline, every workload running in containers or serverless functions, every secret and key managed, every threat detected, and every release able to roll itself back. You stop clicking and typing one-off commands, and start writing the code that does it for you, repeatably and auditably.

Every chapter still runs from the CLI and still ends with a cleanup section. Now the CLI shares the stage with Terraform, CloudFormation, CDK, Docker, `kubectl` and GitHub Actions, and the theory sections spend more time on failure modes, trade-offs and when *not* to use a service.

**Before you start:** complete the [Associate level](../02-Associate/README.md) or be comfortable designing a multi-AZ VPC, putting an app behind a load balancer with Auto Scaling, using RDS, S3, Lambda and SQS, reasoning through IAM policy evaluation and roles, and building CloudWatch alarms and dashboards.

## After this level you will be able to

- Define and evolve AWS infrastructure as code with CloudFormation, Terraform and CDK, including state, drift, modules and safe change review.
- Build CI/CD pipelines that test, scan and deploy automatically, authenticating with OIDC instead of long-lived keys.
- Package applications as container images, store them in ECR, and run them on ECS with Fargate or on Kubernetes with EKS.
- Design serverless and event-driven workflows with Lambda and Step Functions, with retries, error handling and idempotency.
- Manage secrets and configuration with Secrets Manager, Parameter Store and AppConfig, and encrypt data at rest and in transit with KMS and ACM.
- Detect threats and misconfiguration with GuardDuty, Security Hub, Inspector and Config, and protect the edge with WAF, Shield and Network Firewall.
- Instrument distributed systems with structured logs, metrics and traces, and operate fleets with Systems Manager.
- Choose and implement deployment strategies (rolling, blue/green, canary, linear, feature flags) with automatic rollback on alarms.
- Build a containerized application end to end with Terraform and GitHub Actions, break it on purpose, watch it roll back, and tear it down.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 01 | [Infrastructure as Code with CloudFormation](01-iac-with-cloudformation.md) | Templates, parameters, intrinsic functions, change sets, drift detection, nested stacks, StackSets |
| 02 | [Terraform on AWS](02-terraform-on-aws.md) | Providers, state and remote backends with locking, modules, workspaces, plan/apply discipline, imports |
| 03 | [AWS CDK](03-aws-cdk.md) | Constructs and levels, stacks and apps, synth and diff, bootstrapping, testing infrastructure code |
| 04 | [CI/CD pipelines](04-ci-cd-pipelines.md) | CodePipeline, CodeBuild and GitHub Actions, OIDC federation, artifacts, approvals, pipeline security |
| 05 | [Containers, Docker and ECR](05-containers-docker-and-ecr.md) | Images and layers, Dockerfiles, multi-stage builds, ECR repositories, scanning, lifecycle policies |
| 06 | [ECS and Fargate](06-ecs-and-fargate.md) | Clusters, task definitions, services, `awsvpc`, execution vs task roles, ALB integration, circuit breaker, ECS Exec, capacity providers |
| 07 | [Kubernetes with EKS](07-kubernetes-with-eks.md) | Control plane and node options, `kubectl` basics, IAM for pods, load balancer controller, autoscaling, upgrades |
| 08 | [Serverless architecture and Step Functions](08-serverless-and-step-functions.md) | Event-driven design, state machines, retries and catch, Standard vs Express workflows, idempotency |
| 09 | [Secrets and configuration](09-secrets-and-configuration.md) | Secrets Manager, Parameter Store, rotation, AppConfig, injecting secrets into compute safely |
| 10 | [Encryption with KMS](10-encryption-with-kms.md) | Envelope encryption, key types, key policies and grants, rotation, multi-Region keys, encryption at rest and in transit, CloudHSM |
| 11 | [Threat detection: GuardDuty, Security Hub, Inspector, Config](11-threat-detection.md) | Managed threat detection, findings aggregation, vulnerability scanning, configuration compliance and remediation |
| 12 | [Edge security: WAF, Shield and Network Firewall](12-edge-security-waf-shield-firewall.md) | Web ACLs and managed rules, rate limiting, DDoS protection, VPC traffic inspection |
| 13 | [Observability: tracing and structured logging](13-observability-tracing-and-logging.md) | Structured logs, correlation IDs, X-Ray and OpenTelemetry tracing, service maps, SLOs |
| 14 | [Fleet operations with Systems Manager](14-fleet-operations-systems-manager.md) | Session Manager, Run Command, Patch Manager, State Manager, Automation runbooks, Inventory |
| 15 | [Deployment strategies: blue/green, canary and rollback](15-deployment-strategies.md) | Rolling, immutable, blue/green, canary, linear and feature flags; CodeDeploy for EC2, ECS and Lambda; alarm-based rollback; expand/contract migrations |
| Lab 3 | [A containerized app with CI/CD](lab-3-containerized-app-cicd.md) | Capstone: Terraform-defined ECR, ECS Fargate service and ALB; GitHub Actions with OIDC builds, scans and deploys; Secrets Manager; circuit breaker and alarm rollback; full teardown |

The chapters fall into four blocks: **infrastructure as code** (01-03), **delivery and compute** (04-08), **security** (09-12) and **operations and release** (13-15). Work through them in order; Lab 3 uses chapters 02, 04, 05, 06, 09, 13 and 15 directly, and the security chapters supply its stretch goals.

## Certifications

This level maps to two AWS Professional and Specialty certifications. Both assume Associate-level knowledge and test judgement between several workable options.

| Certification | Who it's for | Main chapters |
|---|---|---|
| **DevOps Engineer – Professional (DOP-C02)** | Engineers who automate provisioning, delivery, monitoring and incident response | 01-08, 13, 14, 15 and Lab 3 |
| **Security – Specialty (SCS-C02)** | Engineers who secure workloads, data and accounts | 09-12, 14, plus the IAM and pipeline-security parts of 04 and 06 |

DOP-C02 domains and where they are covered:

| DOP-C02 domain | Weight | Main chapters |
|---|---|---|
| 1 · SDLC Automation | 22% | 04, 05, 06, 15, Lab 3 |
| 2 · Configuration Management and IaC | 17% | 01, 02, 03, 09, 14 |
| 3 · Resilient Cloud Solutions | 15% | 06, 07, 08, 15 |
| 4 · Monitoring and Logging | 15% | 13, 14, and Associate 15 |
| 5 · Incident and Event Response | 14% | 08, 11, 13, 14, 15 |
| 6 · Security and Compliance | 17% | 09, 10, 11, 12 |

SCS-C02 domains and where they are covered:

| SCS-C02 domain | Weight | Main chapters |
|---|---|---|
| 1 · Threat Detection and Incident Response | 14% | 11, 14 |
| 2 · Security Logging and Monitoring | 18% | 11, 13 |
| 3 · Infrastructure Security | 20% | 12, 14, and Associate 01-02 |
| 4 · Identity and Access Management | 16% | 04 (OIDC), 06 (task roles), 10 (key policies), and Associate 14 |
| 5 · Data Protection | 18% | 09, 10 |
| 6 · Management and Security Governance | 14% | 01, 11, and Senior chapters 02 and 11 |

AWS revises exam guides, domain weights and codes over time. Check the current exam guide on the AWS Certification site before you book, and see the [certification map](../Appendix/certification-map.md) in the Appendix.

## How to work through this level

- **Use your own account in `us-east-1`**, with the budget from Foundation Chapter 15 still in place. Some chapters (multi-Region KMS keys, for example) also use `us-west-2`.
- **Keep everything in a Git repository.** From Chapter 01 on, your infrastructure is code; commit it, and never commit state files, secrets or `.tfvars` with credentials.
- **Watch the hourly costs.** This level adds resources that bill whether you use them or not: EKS control planes, ALBs, Fargate tasks, Network Firewall endpoints, Shield Advanced (a large monthly commitment, read only), CloudHSM, and per-key and per-secret monthly fees. Each chapter flags them. Run every cleanup section the same day, and prefer `terraform destroy` or stack deletion over manual deletes.
- **Never create long-lived access keys for pipelines.** Use OIDC federation from your CI system, as in Chapter 04 and Lab 3.
- **Read the scenario questions out loud.** Professional and Specialty exams use long scenarios with several correct-looking answers; pick the one that is most automated, least privileged and least operational effort.

**Previous level:** [2 · Associate](../02-Associate/README.md) · **Next level:** [4 · Senior](../04-Senior/README.md) · **Course home:** [README](../README.md)
