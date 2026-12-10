# Capstone · Design, Build, Defend and Run a Production System

> **Level:** Senior · **Time:** 30-50 hours over 2-4 weeks · **Prerequisites:** all of the Senior level, plus [Lab 2](../02-Associate/lab-2-highly-available-three-tier-app.md) and [Lab 3](../03-Professional/lab-3-containerized-app-cicd.md)
> **Exam and career relevance:** every SAP-C02 domain; this is also the portfolio piece and the "walk me through a system you designed" answer for senior interviews

## Overview

Every earlier lab told you what to build. This one gives you a **business brief** and expects you to do what a senior engineer does: turn vague requirements into explicit non-functional requirements, make and record decisions, build the system with code, prove it survives failure, estimate and control its cost, and **defend it in front of reviewers**. Then you run it for a while, break it on purpose, and tear it down completely.

There is no single correct architecture. You are graded on whether your decisions are explicit, justified, consistent with the requirements and backed by evidence.

### The brief: Copperleaf Grocers

> **From:** Dana Okafor, CTO, Copperleaf Grocers
> **To:** Platform architecture
>
> We run 120 grocery stores in three states. Today online ordering is a vendor product we are leaving in nine months. We want our own ordering platform: customers browse a catalog, build a basket, book a delivery or pickup slot and pay. Stores pick and pack from a staff app.
>
> Facts and wishes:
>
> - About 40,000 orders a day today, expected to double in 18 months. The evening peak (17:00-20:00) is around 6x the daily average; the week before major holidays is 3x a normal week.
> - The ordering API must be available 99.9% of each month. Losing the catalog for a few minutes is tolerable; losing confirmed orders is not.
> - If a whole AWS region goes down, we must be taking orders again within **1 hour**, losing at most **5 minutes** of order data.
> - Card payments go through our payment processor's hosted fields; we must not store card numbers. We do store names, addresses and phone numbers.
> - We want a SOC 2 Type II report within 12 months. Audit logs must be kept for at least a year and must not be alterable by engineers.
> - Three product teams (catalog, ordering, stores) and a platform team of two. Teams must be able to deploy several times a day without asking the platform team.
> - Production cloud cost at launch should be below an amount you propose and defend, and cost per order must be reported monthly.
> - Our current CI is GitHub. We will not hand out long-lived AWS keys to it again (we had an incident).

You are the platform architecture team. Everything below is your response.

### Reference architecture (one possible answer, not the required one)

```
                          Route 53 (failover or latency records, health checks)
                                         |
                           CloudFront + AWS WAF (static app, API caching rules)
                                         |
          us-east-1 (primary)                                 us-west-2 (DR: pilot light / warm standby)
 +------------------------------------------------+       +---------------------------------------+
 | VPC 10.20.0.0/16, 2-3 AZs                       |       | VPC 10.21.0.0/16                       |
 |  public:   ALB, NAT (or endpoints-only)         |       |  ALB (pre-created), ECS service at    |
 |  private:  ECS Fargate services                 |       |  0-1 tasks, scaled up on failover     |
 |            catalog | ordering | stores          |       |                                       |
 |            SQS (order events), EventBridge      |       |                                       |
 |  data:     Aurora PostgreSQL / RDS Multi-AZ  ---|-------|-> cross-region replica or global db  |
 |            DynamoDB (baskets, slots) ----------|-------|-> global table (optional)            |
 |            S3 (images, exports) ---------------|-------|-> replication                        |
 +------------------------------------------------+       +---------------------------------------+
   AWS Backup (cross-region copy) . KMS CMKs . Secrets Manager . CloudWatch, X-Ray/ADOT

 Organization:  Management | Security OU: Log Archive, Security Tooling | Infrastructure OU: Shared Services
                Workloads OU: copperleaf-dev, copperleaf-staging, copperleaf-prod | Sandbox OU
 CI/CD: GitHub Actions --OIDC--> deploy roles per account; IaC in Terraform or CDK
```

## What you'll practice

| Part | Deliverable | Main chapters |
|---|---|---|
| 1 | Requirements, NFRs and the decision log | [01 Well-Architected](01-well-architected-framework.md), [15 Architecture decisions](15-architecture-decisions-and-leading-teams.md) |
| 2 | Multi-account foundation and identity | [02 Multi-account](02-multi-account-strategy.md), [03 Identity at scale](03-identity-at-scale.md), [14 Landing zones](14-platform-engineering-and-landing-zones.md) |
| 3 | Security baseline | [10 Security architecture and IR](10-security-architecture-and-incident-response.md), [11 Governance](11-governance-and-compliance.md), Professional [09](../03-Professional/09-secrets-and-configuration.md)-[12](../03-Professional/12-edge-security-waf-shield-firewall.md) |
| 4 | Infrastructure as Code | Professional [01](../03-Professional/01-iac-with-cloudformation.md)-[03](../03-Professional/03-aws-cdk.md) |
| 5 | HA multi-AZ application | Associate [01](../02-Associate/01-custom-vpc-design.md)-[06](../02-Associate/06-rds-in-depth-and-aurora.md), Professional [06](../03-Professional/06-ecs-and-fargate.md) |
| 6 | CI/CD with no long-lived keys | Professional [04](../03-Professional/04-ci-cd-pipelines.md), [15](../03-Professional/15-deployment-strategies.md) |
| 7 | Observability and SLOs | Associate [15](../02-Associate/15-cloudwatch-in-depth.md), Professional [13](../03-Professional/13-observability-tracing-and-logging.md) |
| 8 | DR plan and DR test | [05 Multi-region](05-multi-region-architecture.md), [06 Disaster recovery](06-disaster-recovery.md) |
| 9 | Quotas, load test and capacity | [09 Quotas and scaling](09-quotas-limits-and-scaling.md) |
| 10 | Cost model and FinOps controls | [08 Cost optimization](08-cost-optimization-and-finops.md) |
| 11 | Chaos experiment | [13 Chaos engineering](13-chaos-engineering-and-resilience.md) |
| 12 | Incident response tabletop | [10 Security architecture and IR](10-security-architecture-and-incident-response.md) |
| 13 | Design review presentation and defense | [15 Architecture decisions](15-architecture-decisions-and-leading-teams.md) |
| 14 | Operate, then tear down | All |

## Prerequisites

- An AWS account you control that can become (or already is) the **management account of an organization**, or an existing organization where you can create accounts. If creating several accounts is not possible, you may build everything in one account and **document** the multi-account design; you lose the points that require evidence from real accounts (see the rubric).
- A domain name or a Route 53 hosted zone you can use (optional; you can use the CloudFront and ALB DNS names instead).
- A GitHub account and repository (or another CI system that supports OIDC federation to AWS).
- Terraform 1.x or AWS CDK v2, Docker, the AWS CLI v2, `jq`, and a load testing tool such as k6 or Locust.
- The application: reuse the containerized app from Lab 3 or write a small API with three endpoints (`GET /catalog`, `POST /orders`, `GET /orders/{id}`) and a health check. The application is not graded; the platform is.
- A monthly budget alarm in the management account **before you start** (Foundation Chapter 15).

## Estimated cost

This capstone uses resources that bill by the hour. Prices change: price your own design in the AWS Pricing Calculator and treat the table as a guide to **what** is expensive, not exact numbers.

| Component | Bills when | Cost driver | How to keep it down |
|---|---|---|---|
| NAT gateways | Every hour, plus per GB processed | One per AZ per region | One NAT in non-prod, or VPC endpoints and no NAT; S3/DynamoDB gateway endpoints always |
| Application Load Balancers | Every hour, plus LCUs | One per region per environment | Share one ALB per environment; do not pre-create the DR ALB until Part 8 |
| RDS / Aurora | Every hour (Multi-AZ doubles instances) | Instance class, storage, replicas, cross-region replica | Smallest class that supports your choice; stop non-prod databases when idle (they restart after 7 days) |
| ECS Fargate | Per vCPU and GB per second | Task count and size | Scale services to 0 outside working sessions |
| WAF | Per web ACL and rule per month, plus requests | Rules and managed rule groups | One web ACL; a few managed groups |
| GuardDuty, Security Hub, Config, Inspector, Macie | By volume analysed or evaluations | Number of accounts, regions and resources | Use free trials wisely; limit Config recording to what you need in the lab |
| KMS customer managed keys | Per key per month and per request | Number of keys | A few keys per account, not per resource |
| Cross-region replication and backups | Per GB stored and transferred | Data size | Small datasets; short backup retention in the lab |
| FIS | Per action-minute | Experiment duration | Short experiments |
| Load testing | Generator compute plus target scale-out | Duration and load | Short, stepped tests |

**Rough expectation:** with the full production-like stack running in two regions, expect a cost in the range of **tens of dollars per day** (more with Multi-AZ databases, several NAT gateways and many accounts with security services). Build in phases, scale to zero between sessions, run the expensive parts (DR, load test, chaos) on scheduled days, and tear down promptly. Set a budget with alerts at 50%, 80% and 100% of what you decide to spend.

---

## Step-by-step

Each part ends with **Deliverables** (what goes into your capstone repository) and **Evidence** (commands or screenshots that prove it works). Keep everything in one Git repository:

```
copperleaf-platform/
  docs/requirements.md        docs/adr/0001-*.md ... docs/runbooks/
  docs/cost-model.md          docs/dr-plan.md     docs/slo.md
  docs/review/slides.pdf      docs/postmortems/
  infra/org/  infra/security/  infra/network/  infra/app/  infra/dr/
  app/        .github/workflows/
  evidence/   (command outputs, screenshots, test reports)
```

### Part 1: Requirements, NFRs and the decision log

1. Turn the brief into a **requirements table**: functional requirements, and non-functional requirements with numbers. For each NFR, write how you will measure it.

   | NFR | Target | Measured by |
   |---|---|---|
   | Ordering API availability | 99.9% per month (about 43 minutes of error budget) | ALB / API success ratio SLO |
   | Order data loss on region failure | RPO 5 minutes | Replication lag metric; DR test |
   | Recovery from region failure | RTO 1 hour | DR test stopwatch |
   | Peak throughput | Derive from the brief (show your math, including 2x growth and holiday 3x) | Load test |
   | Audit log immutability | 1 year, not alterable by engineers | Object Lock configuration; SCP |
   | Deployment frequency | Several per day per team, no platform ticket | Pipeline history |

2. Derive the **peak request rate** from 80,000 orders/day (after growth), the 6x evening peak, the holiday multiplier and your assumed API calls per order. Write down every assumption; reviewers will challenge them.
3. List the **open questions** you would ask the CTO, and the assumption you made for each.
4. Start an ADR log (Chapter 15 format). Minimum ADRs by the end of the capstone:
   - ADR-0001 Account and OU structure
   - ADR-0002 Compute platform (ECS Fargate vs EKS vs Lambda)
   - ADR-0003 Primary database and replication approach
   - ADR-0004 DR strategy (backup and restore vs pilot light vs warm standby vs active-active) and why it meets RTO 1 h / RPO 5 min
   - ADR-0005 IaC tool and state management
   - ADR-0006 CI/CD and deployment strategy
   - ADR-0007 Retry, timeout and queueing policy
   - One ADR you write **after** something in Parts 8-12 surprised you

**Deliverables:** `docs/requirements.md`, `docs/adr/`. **Evidence:** the ADRs, each with options, criteria, decision and consequences.

### Part 2: Multi-account foundation and identity

5. Create the organization structure from ADR-0001 (Chapter 02 commands). At minimum: Security OU (Log Archive, Security Tooling), Workloads OU with separate prod and non-prod accounts.

   ```bash
   ROOT=$(aws organizations list-roots --query 'Roots[0].Id' --output text)
   aws organizations create-organizational-unit --parent-id $ROOT --name Security
   aws organizations create-organizational-unit --parent-id $ROOT --name Workloads
   aws organizations create-account --email aws+copperleaf-prod@example.com \
     --account-name copperleaf-prod
   aws organizations describe-create-account-status --create-account-request-id <id>
   ```

6. Set up IAM Identity Center with permission sets (for example `PlatformAdmin`, `TeamDeveloper`, `ReadOnly`, `IncidentResponder`) and assign them to groups per account (Chapter 03).
7. Attach SCPs: deny leaving the organization, deny disabling CloudTrail, GuardDuty and Config, deny regions other than `us-east-1` and `us-west-2` (with the global-service exceptions from Chapter 02), deny creating IAM user access keys outside a break-glass role.
8. Add a quota request template (Chapter 09) for the quotas your design depends on, before creating more accounts.

**Evidence:**

```bash
aws organizations list-accounts --query 'Accounts[].[Name,Id,Status]' --output table
aws organizations list-policies-for-target --target-id <prod-account-id> --filter SERVICE_CONTROL_POLICY
aws sso-admin list-permission-sets --instance-arn <instance-arn>
```

### Part 3: Security baseline

9. **Organization CloudTrail** into a bucket in Log Archive, with a bucket policy that denies deletes and S3 Object Lock. **Use governance mode with a short retention for the lab**; compliance mode cannot be shortened or removed, even by the root user, and will block teardown until it expires.

   ```bash
   aws cloudtrail create-trail --name org-trail \
     --s3-bucket-name copperleaf-org-trail-<log-archive-account-id> \
     --is-organization-trail --is-multi-region-trail --enable-log-file-validation
   aws cloudtrail start-logging --name org-trail
   ```

10. **Delegated administration** of detection services to Security Tooling, enabled in both regions:

    ```bash
    aws guardduty enable-organization-admin-account --admin-account-id <security-tooling-id>
    aws securityhub enable-organization-admin-account --admin-account-id <security-tooling-id>
    # then, from the Security Tooling account, in each region:
    aws guardduty update-organization-configuration --detector-id <id> \
      --auto-enable-organization-members ALL
    ```

11. AWS Config in workload accounts with a small conformance pack (Chapter 11), IAM Access Analyzer at organization level, S3 Block Public Access at account level, EBS default encryption with a customer managed key that the forensics or security account can use (Chapter 10).
12. **IR readiness:** an `IncidentResponder` role in every account (StackSets or Identity Center), the three playbooks from Chapter 10 adapted to your system in `docs/runbooks/`, and GuardDuty high-severity findings routed to a notification channel.
13. Edge and data: WAF web ACL on CloudFront with managed rule groups and a rate-based rule; secrets in Secrets Manager; PII columns or tables encrypted with a dedicated KMS key; TLS everywhere.

**Evidence:**

```bash
aws cloudtrail get-trail-status --name org-trail --query '[IsLogging,LatestDeliveryTime]'
aws s3api get-object-lock-configuration --bucket copperleaf-org-trail-<log-archive-account-id>
aws guardduty list-detectors --region us-west-2
aws s3control get-public-access-block --account-id <prod-account-id>
aws ec2 get-ebs-encryption-by-default
```

Also show that a `TeamDeveloper` session in prod is denied `cloudtrail:StopLogging` (copy the `AccessDenied` message into `evidence/`).

### Part 4: Infrastructure as Code

14. Structure IaC by layer and lifecycle (organization, security, network, data, app, dr), with remote state (Terraform S3 backend with locking, or CDK with bootstrapped accounts) and one deploy role per account.
15. Every resource tagged (`app`, `team`, `env`, `cost-center`, `data-classification`) through provider default tags or CDK aspects.
16. Static checks in the pipeline: format, validate, a policy-as-code or security scanner (for example Checkov, cfn-nag or cdk-nag), and a plan or diff posted to the pull request.

**Evidence:** `terraform plan` (or `cdk diff`) output showing no drift after deployment; the pipeline run with security checks passing; a deliberately insecure change (public bucket) blocked by the scanner.

### Part 5: Highly available multi-AZ application

17. VPC across at least two AZs with public, private and data subnets sized for peak plus deployment surge (Chapter 09 IP math in your ADR). Gateway endpoints for S3 and DynamoDB; interface endpoints where they replace NAT traffic.
18. ECS Fargate services (or your ADR-0002 choice) behind an ALB, at least two tasks per service spread across AZs, target-tracking auto scaling, health checks on a real dependency-aware endpoint (with care not to fail all tasks when one dependency blips).
19. Database per ADR-0003 with Multi-AZ, automated backups, deletion protection, RDS Proxy if using Lambda or many short connections, and a separate DynamoDB table for baskets or slots if your design uses one.
20. Order intake decoupled through SQS (with a DLQ and redrive) so that a slow downstream (store systems, email) does not fail checkout. Idempotency key on `POST /orders`.

**Evidence:**

```bash
aws ecs describe-services --cluster copperleaf-prod --services ordering \
  --query 'services[0].[desiredCount,runningCount,deployments[0].rolloutState]'
aws elbv2 describe-target-health --target-group-arn <ordering-tg-arn> \
  --query 'TargetHealthDescriptions[].[Target.Id,Target.AvailabilityZone,TargetHealth.State]'
aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,MultiAZ,DeletionProtection]'
```

### Part 6: CI/CD with no long-lived keys

21. GitHub Actions OIDC provider and one deploy role per account, trusting only your repository and branch or environment:

    ```bash
    aws iam create-open-id-connect-provider \
      --url https://token.actions.githubusercontent.com \
      --client-id-list sts.amazonaws.com
    ```

    Trust policy condition (excerpt):

    ```json
    "Condition": {
      "StringEquals": {"token.actions.githubusercontent.com:aud": "sts.amazonaws.com"},
      "StringLike":   {"token.actions.githubusercontent.com:sub": "repo:copperleaf/platform:environment:prod"}
    }
    ```

22. Pipeline: build, test, scan the image (ECR scanning or Inspector), push with an immutable tag, deploy to dev automatically, staging after tests, prod after an approval gate, using blue/green or canary (Professional Chapter 15) with automatic rollback on alarms.
23. Demonstrate a **failed deployment rolling back automatically** (deploy a version whose health check fails).

**Evidence:** pipeline history, the rollback event, and proof that no IAM user access keys exist in workload accounts:

```bash
aws iam list-users --query 'Users[].UserName'
```

### Part 7: Observability and SLOs

24. Define SLIs and SLOs in `docs/slo.md` (availability and latency for the ordering API, freshness for order events). Compute the monthly error budget.
25. Structured JSON logs with request IDs, traces with X-Ray or ADOT, a dashboard per service plus one "executive" dashboard (orders per minute, error budget remaining, cost per order).
26. Alarms that page on **symptoms** (SLO burn rate, queue age) and ticket on **causes** (CPU, single task failures). Composite alarms to suppress duplicate pages. Every paging alarm links to a runbook.

**Evidence:** dashboard screenshots, alarm list with actions, a trace of one order across services, one alarm firing during Part 11.

### Part 8: DR plan and DR test

27. Write `docs/dr-plan.md`: scope, RTO/RPO per component, strategy per ADR-0004, who declares a disaster, the step-by-step failover and failback runbook, communication plan, and the **quota and capacity checks in `us-west-2`** (Chapter 09).
28. Implement data replication (for example a cross-region read replica, Aurora Global Database, DynamoDB global tables, S3 replication) and AWS Backup with cross-region copy:

    ```bash
    aws backup create-backup-vault --backup-vault-name copperleaf-dr --region us-west-2
    aws backup create-backup-plan --backup-plan file://backup-plan.json
    aws backup create-backup-selection --backup-plan-id <plan-id> \
      --backup-selection file://selection.json
    ```

    `backup-plan.json` has a rule with `CopyActions` pointing at the `us-west-2` vault ARN; `selection.json` selects resources by a `backup=daily` tag.

29. **Run the DR test** on a scheduled day: simulate loss of `us-east-1` for the application (for example scale primary services to zero and fail the Route 53 health check), promote the replica (`aws rds promote-read-replica --db-instance-identifier <dr-replica> --region us-west-2` for RDS, or a global database failover for Aurora), scale up the DR services, and measure **actual RTO and RPO** with a stopwatch and the last committed order ID.
30. Fail back, or document why you rebuilt the primary instead.

**Evidence:** DR test report with timeline, measured RTO/RPO versus targets, and what failed. A DR test that finds nothing is suspicious.

### Part 9: Quotas, load test and capacity

31. Quota inventory for both regions and every workload account (Chapter 09 commands), with alarms on the critical ones.
32. Stepped load test to 150% of your derived peak, from outside the system under test. Record the **first limit hit**, the resource and the fix. Include a retry storm check: does a slow database cause amplified load?
33. Decide (ADR) whether any capacity needs reservation for the holiday peak or the DR floor.

**Evidence:** load test report with graphs (requests, p50/p99 latency, errors, task count, database metrics) and the quota table.

### Part 10: Cost model and FinOps controls

34. Build `docs/cost-model.md`: monthly cost per component at launch volume and at 2x, in both regions, with the DR region cost shown separately. Show the **cost per order** and the assumptions behind it.
35. Compare at least two alternatives with real numbers (for example NAT gateways vs endpoints-only, Fargate vs EC2 with Savings Plans, warm standby vs pilot light) and record the decision.
36. Controls: budgets per account with alerts, Cost Anomaly Detection, cost allocation tags activated, a weekly cost-per-order query (CUR 2.0 and Athena, or Cost Explorer by tag).

**Evidence:**

```bash
aws ce get-cost-and-usage --time-period Start=<start>,End=<end> --granularity DAILY \
  --metrics UnblendedCost --group-by Type=TAG,Key=app
aws budgets describe-budgets --account-id <account-id> --query 'Budgets[].[BudgetName,BudgetLimit.Amount]'
```

Plus your **actual** capstone spend compared to your estimate, with an explanation of the difference.

### Part 11: Chaos experiment

37. Write a steady-state hypothesis (Chapter 13), for example: "When all ordering tasks in one AZ are stopped and the database fails over, the ordering API stays above 99% success measured per minute, and p99 latency returns under 800 ms within 5 minutes."
38. Build an FIS experiment template with targets selected by tags, a stop condition on your SLO alarm, and actions appropriate to your design (for example `aws:ecs:stop-task` on tasks in one AZ, `aws:rds:reboot-db-instances` with forced failover or `aws:rds:failover-db-cluster`, `aws:network:disrupt-connectivity` on one subnet). Check available actions with `aws fis list-actions`.
39. Run it **under load** (a smaller version of the Part 9 test), observe, and write the experiment report. Fix one thing you learned and run it again.

**Evidence:** template JSON, `aws fis get-experiment` output, graphs, report and the follow-up ADR or ticket.

### Part 12: Incident response tabletop

40. Ask a peer (or write sealed injects for yourself) to run a 60-minute tabletop: "GuardDuty reports `InstanceCredentialExfiltration` for the ordering task role, and a customer reports a strange email referencing their order." Walk the NIST phases using your runbooks; actually execute the containment commands against a non-prod copy.
41. Write a blameless post-incident review with at least three preventive action items and at least one change to your design.

**Evidence:** `docs/postmortems/tabletop-1.md`, plus the commands run and their output.

### Part 13: Design review presentation and defense

42. Prepare a 20-minute presentation for "the review board" (peers, a mentor, or a recorded session answering the question bank below):
    1. Business context and requirements (2 slides)
    2. Architecture overview and request flow (2)
    3. Key decisions and rejected alternatives (3, from ADRs)
    4. Resilience: multi-AZ, DR test results, chaos results (2)
    5. Security: account structure, preventive/detective/responsive controls, IR readiness (2)
    6. Scaling and quotas: load test findings (1)
    7. Cost: model, actual spend, cost per order, optimizations (1)
    8. Risks, known gaps and the next six months (1)
43. Then 20 minutes of questions. Prepare for at least these:
    - "Why not active-active across regions?"
    - "What is the first thing that breaks at 3x?"
    - "An engineer's laptop with prod access is stolen. Walk me through the next hour."
    - "Show me how you know the RPO is met right now, not during the test."
    - "Which decision are you least sure of, and what would make you change it?"
    - "How much would this cost if every team copied your design for their product?"
    - "What did you cut to fit the budget, and what risk did that create?"

**Deliverables:** `docs/review/slides.pdf`, a written list of questions asked and your answers, and any ADRs updated as a result.

### Part 14: Operate

44. Run the production environment for at least **three days** (scale down at night if you must, and say so), with synthetic traffic or a canary generating orders. Respond to at least one real alarm and record it.
45. Do one routine change through the full pipeline during the operating period, and one rollback.

---

## Validation checklist

- [ ] Requirements document with measurable NFRs and documented assumptions
- [ ] At least 8 ADRs, including one written in response to a test result
- [ ] Separate accounts for log archive, security tooling, prod and non-prod (or a documented single-account deviation)
- [ ] SCPs in place and a denied action captured as evidence
- [ ] Organization CloudTrail to an Object Lock bucket in Log Archive; GuardDuty and Security Hub in both regions with delegated admin
- [ ] No IAM user access keys used by CI; OIDC deploy roles scoped to repository and environment
- [ ] All infrastructure in code; plan shows no drift
- [ ] Application in at least two AZs; database Multi-AZ; orders decoupled through a queue with DLQ
- [ ] Automatic rollback demonstrated
- [ ] SLOs defined, dashboards and paging alarms with runbooks
- [ ] DR test run with measured RTO and RPO against targets
- [ ] Quota inventory for both regions; load test report naming the first limit
- [ ] Cost model with cost per order; actual spend vs estimate explained
- [ ] Chaos experiment run under load with a stop condition, and a follow-up fix
- [ ] Tabletop exercise and blameless post-incident review
- [ ] Design review presented and questions answered
- [ ] Full teardown completed and verified (see below)

## Grading rubric

Score each criterion 0-4 and multiply by its weight. 100 points total; 70 is a pass, 85 is the level expected of a senior engineer.

| Criterion | Weight | 4 · Exceeds | 2-3 · Meets | 0-1 · Below |
|---|---|---|---|---|
| Requirements and NFRs | 2 | Every NFR quantified, derived peak math shown, assumptions and open questions explicit | Most NFRs quantified | Requirements restate the brief |
| Decisions (ADRs) | 3 | Options, weighted criteria, consequences and revisit triggers; at least one decision changed by evidence | ADRs exist for major choices with alternatives | Decisions implicit or post-hoc |
| Multi-account and identity | 2 | Accounts, OUs, SCPs, permission sets and quota templates in code; least privilege demonstrated | Separate accounts and SCPs; SSO in use | Single account without justification, or admin everywhere |
| Security baseline and IR readiness | 3 | Preventive, detective and responsive controls mapped to threats; immutable logs; IR roles and tested playbooks | Org trail, detection services, BPA, encryption, playbooks written | Services enabled without ownership or evidence |
| IaC and CI/CD | 2 | Layered IaC, policy checks, OIDC, progressive delivery with automatic rollback demonstrated | Everything in code; pipeline deploys to prod with approval | Manual changes, long-lived keys |
| High availability | 2 | Multi-AZ everywhere, static stability reasoning, queue-based decoupling, idempotency | Multi-AZ compute and database | Single-AZ components on the critical path |
| Disaster recovery | 3 | DR test measured RTO/RPO within targets (or gap explained with a plan); quotas and capacity in DR region checked | DR plan and test performed | Plan only, never tested |
| Observability | 2 | SLOs with burn-rate alerting, traces, runbooks linked from alarms | Dashboards and alarms on key metrics | Default metrics only |
| Scaling and quotas | 1 | Load test found and fixed a limit; quota inventory and alarms in both regions | Load test run and quota inventory | No load test |
| Cost | 2 | Cost model with alternatives, cost per order, actual vs estimate reconciled, controls active | Cost estimate and budgets | No cost model |
| Chaos engineering | 1 | Hypothesis, stop condition, run under load, fix verified by re-run | Experiment run with stop condition | No experiment |
| Design review and defense | 2 | Clear story, honest about gaps, answers backed by evidence, ADRs updated after the review | Presentation complete, questions answered | Cannot explain trade-offs |
| Teardown | 0 (pass/fail) | | Verified empty accounts or closed accounts, no billing after teardown | Any leftover billing resource fails the capstone until fixed |

(The weights sum to 25; 25 x 4 = 100.)

## Stretch goals

- Active-active across both regions for reads (catalog) with a single-writer design for orders, and a write-up of why full active-active writes are or are not worth it.
- Cell-based architecture for the ordering service (Chapter 09) with a cell router.
- Security Lake or CloudTrail Lake with three saved detection queries.
- Automated evidence collection for SOC 2 controls with Audit Manager (Chapter 11).
- Graviton and Savings Plans analysis on the measured baseline.
- A platform "golden path" template that a fourth product team could use to deploy a new service in a day (Chapter 14).
- A continuous chaos experiment in staging, scheduled weekly.

---

## Full teardown

Tear down in dependency order, region by region, account by account. **Several items below cannot be deleted quickly; read the whole list before you start.**

1. **Stop traffic and experiments.** Disable synthetic canaries and load generators; delete FIS experiment templates:

   ```bash
   aws fis list-experiment-templates --query 'experimentTemplates[].id' --output text
   aws fis delete-experiment-template --id <id>
   ```

2. **Pipelines.** Disable the GitHub workflows so nothing redeploys while you delete.
3. **Application layer, both regions:** scale ECS services to 0 and delete them, then the cluster; delete ALBs, then target groups; remove Route 53 records and health checks; delete the CloudFront distribution (disable first and wait for deployment) and the WAF web ACL after the distribution is gone.

   ```bash
   aws ecs update-service --cluster copperleaf-prod --service ordering --desired-count 0
   aws ecs delete-service --cluster copperleaf-prod --service ordering --force
   ```

4. **Data layer:** decide whether you need a final snapshot (you usually do not for a capstone). Remove deletion protection first:

   ```bash
   aws rds modify-db-instance --db-instance-identifier copperleaf-orders \
     --no-deletion-protection --apply-immediately
   aws rds delete-db-instance --db-instance-identifier copperleaf-orders \
     --skip-final-snapshot --delete-automated-backups
   ```

   Delete the cross-region replica or global cluster members first if they exist (replicas before primaries; global cluster members removed before the global cluster). Delete DynamoDB tables (remove global table replicas first), empty and delete S3 buckets including all versions.
5. **AWS Backup:** delete recovery points in **both** vaults, then the selections, the plan and the vaults. A vault with recovery points cannot be deleted; a vault with Vault Lock in compliance mode cannot be deleted until its retention allows.

   ```bash
   aws backup list-recovery-points-by-backup-vault --backup-vault-name copperleaf-dr --region us-west-2 \
     --query 'RecoveryPoints[].RecoveryPointArn' --output text
   aws backup delete-recovery-point --backup-vault-name copperleaf-dr \
     --recovery-point-arn <arn> --region us-west-2
   ```

6. **Infrastructure as Code:** `terraform destroy` (or `cdk destroy`) per layer in reverse order: app, data, network, security, org. Check for resources created outside IaC.
7. **Network leftovers:** NAT gateways (check they are gone; they bill hourly), Elastic IPs (released), interface endpoints, VPCs, in both regions.
8. **Container and logs:** ECR repositories (`aws ecr delete-repository --repository-name <name> --force`), CloudWatch log groups, dashboards, alarms, Synthetics canaries and their S3 artifacts.
9. **Security services:** in Security Tooling, disassociate members, then from the management account remove delegated administrators (`aws guardduty disable-organization-admin-account`, `aws securityhub disable-organization-admin-account`); disable GuardDuty detectors, Security Hub, Inspector and Macie in every account and region you enabled them; delete Config conformance packs, rules, recorders and delivery channels.
10. **CloudTrail and logs:** stop and delete the organization trail. The Log Archive bucket can only be emptied once Object Lock retention on its objects has expired (another reason to use governance mode with short retention in the lab).
11. **KMS:** schedule deletion of customer managed keys (minimum waiting period 7 days). Do this **after** everything encrypted with them is deleted.

    ```bash
    aws kms schedule-key-deletion --key-id <key-id> --pending-window-in-days 7
    ```

12. **Cost controls last but not forgotten:** delete budgets and anomaly monitors you created for the capstone (keep your management account's own budget).
13. **Identity and organization:** remove Identity Center assignments and permission sets, the GitHub OIDC provider and deploy roles, detach and delete SCPs and the quota request template association, move accounts out of OUs, delete empty OUs.
14. **Close member accounts** if you will not reuse them:

    ```bash
    aws organizations close-account --account-id <account-id>
    ```

    Closed accounts are suspended for a post-closure period (90 days at the time of writing) before permanent closure, and there is a limit on how many accounts you can close in a rolling period (check current values). Resources left in a closed account can still bill until the account is permanently closed in some cases, so empty accounts **before** closing them.
15. **Verify** with Cost Explorer over the following days (daily granularity by account and service) and with an all-regions sweep in each account:

    ```bash
    for r in us-east-1 us-west-2; do
      aws ec2 describe-nat-gateways --region $r --filter Name=state,Values=available --query 'NatGateways[].NatGatewayId'
      aws elbv2 describe-load-balancers --region $r --query 'LoadBalancers[].LoadBalancerName'
      aws rds describe-db-instances --region $r --query 'DBInstances[].DBInstanceIdentifier'
      aws ec2 describe-addresses --region $r --query 'Addresses[].PublicIp'
    done
    ```

    Every list must be empty. Run the all-regions leftovers script from Foundation Chapter 15 as a final check.

## Reflection questions

1. Which requirement in the brief turned out to drive the most cost, and would you push back on it with the CTO? How?
2. Which ADR would you reverse today, and what evidence changed your mind?
3. What did the DR test reveal that the DR plan missed?
4. What was the first limit you hit in the load test, and was it a quota, a hard limit, a design choice or a dependency?
5. If a determined attacker had a developer's SSO session in the non-prod account, how far could they get? What stops them reaching prod data?
6. What would you change if the platform had to support 30 product teams instead of 3?
7. What is your cost per order, and what is the single change that would reduce it most?
8. Which question in the design review was hardest to answer, and why?
9. What would you do differently if you started the capstone again tomorrow?

---

You have finished the course. Keep the capstone repository: it is the strongest evidence of senior skills you can show an employer. Next, use the [Appendix](../Appendix/README.md) to check yourself against the Senior checklist and interview questions and to plan your certification.

**Previous:** [Chapter 15 · Architecture Decisions, Design Reviews and Leading Cloud Teams](15-architecture-decisions-and-leading-teams.md) · **Next:** [Appendix](../Appendix/README.md) · **Course home:** [README](../README.md)
