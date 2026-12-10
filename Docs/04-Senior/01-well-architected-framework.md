# Chapter 01 · The Well-Architected Framework

> **Level:** Senior · **Time:** ~3 hours · **Prerequisites:** the Professional level, especially [Chapter 11 · Threat Detection](../03-Professional/11-threat-detection.md), [Chapter 13 · Observability](../03-Professional/13-observability-tracing-and-logging.md) and [Chapter 15 · Deployment Strategies](../03-Professional/15-deployment-strategies.md); [Lab 3](../03-Professional/lab-3-containerized-app-cicd.md)
> **Exam relevance:** Solutions Architect Professional (SAP-C02), all four domains; the framework is the vocabulary the exam's "most operationally efficient / most cost-effective / most resilient" answer choices are written in

## Learning objectives

By the end of this chapter you can:

- Name the six pillars and explain the design principles of each in your own words.
- Explain why the pillars conflict, and make and document a trade-off between them.
- Choose and apply lenses (Serverless, SaaS, Data Analytics, Generative AI and others) and know when to write a custom lens.
- Run a Well-Architected review that produces decisions, not a checklist.
- Use the Well-Architected Tool from the CLI: workloads, answers, milestones, improvement plans and reports.
- Separate high-risk issues (HRIs) from medium-risk issues and turn them into a prioritised, funded roadmap.

---

## 1. Theory

### 1.1 What the framework is, and what it is not

The **AWS Well-Architected Framework** is a set of questions, design principles and best practices that AWS solutions architects distilled from thousands of customer reviews. It is organised into **six pillars**. Each pillar has a whitepaper, a list of questions (for example `SEC 3: How do you manage permissions for people and machines?`) and, under each question, a list of best practices that serve as the "choices" you tick.

What it **is**:

- A shared vocabulary. "This is a REL 9 gap" means the same thing to you, your manager and an AWS account team.
- A structured way to find risk you did not know you had.
- A record. A review with milestones shows how a workload's risk changed over a year.

What it is **not**:

- A compliance standard. Nobody certifies you as "Well-Architected". It maps to compliance controls loosely, never one-to-one.
- A score to maximise. A workload with zero high-risk issues may be over-engineered and over-budget.
- A design method. It tells you which questions to ask about a design; it does not draw the design for you.

**Analogy:** the framework is a pre-flight checklist written by people who investigated many crashes. A pilot who skips it is reckless. A pilot who thinks completing it means they can fly is also dangerous.

### 1.2 General design principles

Before the pillars, the framework states principles that apply everywhere. They describe the shift from on-premises thinking:

| Principle | Old world | Cloud world |
|---|---|---|
| Stop guessing capacity | Buy for peak, sit idle | Scale with demand |
| Test at production scale | Test env is a small copy | Spin up a full-size copy for a day, then delete it |
| Automate to make experimentation easier | Manual builds, fear of change | IaC makes environments cheap and repeatable |
| Allow for evolutionary architectures | Big design up front, frozen | Design for change; revisit decisions |
| Drive architectures using data | Opinions and anecdotes | Metrics, traces and cost data decide |
| Improve through game days | Hope the runbook works | Rehearse failure on purpose (Chapter 13) |

### 1.3 The six pillars

```
                    +-----------------------------+
                    |         Your workload       |
                    +-----------------------------+
   +-------------+---------+------------+-------------+----------+---------------+
   | Operational | Security| Reliability| Performance | Cost     | Sustainability|
   | Excellence  |         |            | Efficiency  | Optimiz. |               |
   +-------------+---------+------------+-------------+----------+---------------+
     run it        protect   recover &    use the        spend      minimise
     and improve   it        meet demand  right tool     wisely     environmental
                                                                    impact
```

#### Operational excellence

Goal: run and monitor systems to deliver business value, and continuously improve processes.

Design principles:

1. **Organise teams around business outcomes.** Ownership is clear; leadership sets direction.
2. **Implement observability for actionable insights.** Know the workload's health from telemetry, not from customer tickets.
3. **Safely automate where possible.** Operations as code, with guardrails.
4. **Make frequent, small, reversible changes.** Small blast radius, easy rollback (Professional Chapter 15).
5. **Refine operations procedures frequently.** Runbooks evolve with the system.
6. **Anticipate failure.** Pre-mortems and game days.
7. **Learn from all operational events and metrics.** Blameless post-incident reviews that change something.
8. **Use managed services.** Reduce the undifferentiated work your team carries.

#### Security

Goal: protect data, systems and assets while delivering value.

1. **Implement a strong identity foundation.** Least privilege, separation of duties, central identity, no long-lived credentials (Chapter 03).
2. **Maintain traceability.** Log and audit every action and change.
3. **Apply security at all layers.** Edge, VPC, subnet, instance, application, data.
4. **Automate security best practices.** Guardrails as code (Chapter 02 SCPs).
5. **Protect data in transit and at rest.** Classification first, then encryption and tokenisation.
6. **Keep people away from data.** Reduce direct access and manual processing.
7. **Prepare for security events.** Incident response runbooks and rehearsals (Chapter 10).

#### Reliability

Goal: perform the intended function correctly and consistently, including recovering from failure.

1. **Automatically recover from failure.** Monitor KPIs and trigger automation on breach.
2. **Test recovery procedures.** An untested backup is a hope, not a backup.
3. **Scale horizontally to increase aggregate availability.** Many small resources instead of one big one.
4. **Stop guessing capacity.** Monitor and scale.
5. **Manage change through automation.** Infrastructure changes go through IaC and pipelines.

#### Performance efficiency

Goal: use computing resources efficiently to meet requirements as demand and technology change.

1. **Democratise advanced technologies.** Consume managed ML, databases, streaming as services.
2. **Go global in minutes.** Put the workload near users.
3. **Use serverless architectures.** Remove servers you do not need to manage.
4. **Experiment more often.** Compare instance types, storage classes and architectures cheaply.
5. **Consider mechanical sympathy.** Choose the tool that matches the access pattern (key-value vs relational vs graph).

#### Cost optimisation

Goal: deliver business value at the lowest price point.

1. **Implement cloud financial management.** Invest in FinOps people, process and tools (Chapter 08).
2. **Adopt a consumption model.** Pay for what you use; turn off dev at night.
3. **Measure overall efficiency.** Cost per transaction, per customer, per business outcome.
4. **Stop spending money on undifferentiated heavy lifting.** Managed services.
5. **Analyse and attribute expenditure.** Tags and accounts give every dollar an owner.

#### Sustainability

Goal: minimise the environmental impact of running cloud workloads. Added in late 2021.

1. **Understand your impact.** Use the Customer Carbon Footprint Tool and proxy metrics (vCPU-hours per request).
2. **Establish sustainability goals.** Per-workload targets.
3. **Maximise utilisation.** Idle capacity wastes energy and money.
4. **Anticipate and adopt new, more efficient hardware and software.** Graviton, newer instance generations.
5. **Use managed services.** Shared infrastructure runs at higher utilisation.
6. **Reduce the downstream impact of your cloud workloads.** Smaller payloads, fewer device upgrades for customers.

Sustainability and cost usually point in the same direction. That makes sustainability an easy sell: most of its recommendations also save money.

### 1.4 The pillars conflict: trade-offs are the job

A junior engineer treats the pillars as six boxes to tick. A senior engineer knows they pull against each other and that the business decides the balance.

| Decision | Pillar it helps | Pillar it hurts | How to decide |
|---|---|---|---|
| Add a second region, active-passive | Reliability | Cost (often 1.5-2x), Operational excellence (more to run) | Is the required RTO below what one region can deliver? (Chapter 05) |
| Encrypt everything with customer managed KMS keys | Security | Cost (key and request charges), Performance (small latency), Ops (key policies) | Is there a data classification or regulatory driver? |
| Use Spot for the batch fleet | Cost, Sustainability | Reliability (interruptions) | Is the job checkpointable and deadline-tolerant? |
| Over-provision the database to 30% CPU | Reliability, Performance | Cost, Sustainability | What does a slow checkout cost per minute? |
| Inspect all east-west traffic with Network Firewall | Security | Cost, Performance, Ops | Does the threat model include lateral movement between workloads? |
| Move to a managed service | Ops, Security | Cost (sometimes), flexibility | Total cost of ownership including staff time |

The rule: **make the trade-off explicit and write it down.** An undocumented trade-off looks like a mistake to the next reviewer. A documented one (an Architecture Decision Record, Chapter 15) looks like judgment.

Security is the one pillar most organisations treat as non-negotiable at a baseline: you can choose how much reliability to buy, but you rarely get to choose to leak customer data.

### 1.5 Lenses

The core framework is generic. **Lenses** add questions for a specific technology or industry. In the Well-Architected Tool, the default lens is `wellarchitected`; you can apply more lenses to the same workload.

| Lens family | Examples | Use when |
|---|---|---|
| Technology | Serverless Applications, Container Build, Data Analytics, Machine Learning, Generative AI, IoT, Hybrid Networking | The workload is dominated by one technology |
| Industry | Financial Services, Healthcare, Government, Games, Mergers and Acquisitions | Regulators or industry patterns add requirements |
| Workload type | SaaS, Streaming Media, Connected Mobility | The business model shapes the architecture |
| Custom lens | Your own questions, in JSON, imported into the Tool | You have internal standards ("all services must publish an SLO") |

AWS adds and retires lenses regularly, and only some are in the Tool's **lens catalog** (others are whitepapers only). Check the current list with `aws wellarchitected list-lenses` rather than trusting a book.

**Custom lenses** are where senior engineers get leverage. Your platform team's standards (tagging, logging, SLOs, approved base images) become questions every team answers in the same tool, with the same risk rules, and you get a portfolio view across all workloads.

### 1.6 Risk levels: HRI and MRI

For each question, the Tool compares your selected best practices against the question's risk rules and assigns:

| Risk | Meaning |
|---|---|
| **High risk (HRI)** | Missing best practices that commonly lead to significant negative impact: data loss, outages, breaches, large waste |
| **Medium risk (MRI)** | Gaps that matter but are less likely to cause a serious event on their own |
| **No risk** | Best practices are in place |
| **Not applicable** | The question does not apply; you must give a reason |
| **Unanswered** | Not reviewed yet |

Two cautions:

- **Risk ratings are generic.** The Tool does not know that your "internal wiki" workload has no customer data. You must apply judgment: a reviewer can mark an HRI as accepted risk, with a written reason, but should not silently ignore it.
- **Ticking boxes you do not actually do hides risk.** The biggest failure mode of WA reviews is aspirational answers. "We have runbooks" means the on-call engineer at 3 a.m. can find and follow them, not that a page exists somewhere.

### 1.7 Running a review that matters

A review is a conversation, not a questionnaire. The format that works:

```
 Before (1-2 weeks)         During (2-4 hours per session)       After (2 weeks)
 +--------------------+     +------------------------------+     +-------------------------+
 | Pick the workload  |     | Architecture walkthrough     |     | Triage HRIs/MRIs        |
 | Name the owner     | --> | (diagram, data flows, deps)  | --> | Estimate, prioritise    |
 | Gather diagrams,   |     | Pillar questions, one at a   |     | Put work in the backlog |
 | SLOs, incidents,   |     | time, evidence-based         |     | Save a milestone        |
 | cost reports       |     | Capture risks and notes      |     | Schedule the re-review  |
 +--------------------+     +------------------------------+     +-------------------------+
```

Practical rules:

1. **Review one workload, not "our AWS".** A workload is a set of components that together deliver business value: the checkout service, not the account.
2. **The right people in the room.** The workload owner, a senior engineer who knows the code, someone from operations/on-call, and a facilitator who is *not* on the team (independence matters).
3. **Ask for evidence.** "Show me the last restore test." "Show me the alarm that would fire." "Who has admin in prod?" If there is no evidence, the answer is no.
4. **Do it in sessions by pillar.** Six pillars in one marathon produces fatigue and bad answers. Security and reliability usually need the most time.
5. **Timebox per question.** Park debates; the goal is to find risk, not fix it during the meeting.
6. **Use notes.** Every answer gets a note with the evidence or the gap. Notes are what make next year's review fast.
7. **Save a milestone at the end.** It freezes the state so you can show improvement later.

When to review: before a major launch, after a major incident, annually for critical workloads, and when the architecture changes significantly (new region, new data store, new compliance scope).

### 1.8 The Well-Architected Tool

The **AWS Well-Architected Tool** is a free service in the console and API (`wellarchitected`). Key concepts:

| Concept | What it is |
|---|---|
| **Workload** | The thing under review, with name, environment (`PRODUCTION`/`PREPRODUCTION`), regions, owner |
| **Lens** | A set of pillars and questions applied to the workload |
| **Answer** | Selected choices, notes, applicability for one question |
| **Milestone** | A frozen snapshot of the workload's answers at a point in time |
| **Improvement plan** | The list of questions with risk, linked to AWS guidance on how to fix |
| **Profile** | Business context (goals, priorities) that tells the Tool which questions to prioritise |
| **Review template** | Pre-filled answers for common components, so teams do not repeat the same answers |
| **Sharing** | Share a workload or custom lens with other accounts or the whole organization |

Integrations worth knowing: **AWS Trusted Advisor** checks can be linked to questions to show live evidence; **Jira** integration syncs improvement items into tickets; and Organizations-wide sharing gives a central architecture team a portfolio view.

### 1.9 From findings to a roadmap

A review that ends with "43 high-risk issues" and no plan has done harm: it creates anxiety without action. Turn findings into a roadmap:

**Step 1: deduplicate and group.** Many HRIs share a root cause. "No MFA", "IAM users with keys", "no central identity" are one initiative: adopt IAM Identity Center.

**Step 2: score each initiative.** A simple matrix works better than a sophisticated one nobody uses:

```
                 Low effort              High effort
            +----------------------+----------------------+
 High risk  |  DO NOW (weeks)      |  PLAN & FUND         |
 reduction  |  e.g. enable backups |  e.g. multi-AZ DB    |
            |  with restore test   |  migration           |
            +----------------------+----------------------+
 Low risk   |  BATCH INTO HYGIENE  |  ACCEPT OR DEFER     |
 reduction  |  e.g. tagging fixes  |  (write it down)     |
            +----------------------+----------------------+
```

**Step 3: translate into business terms.** Executives fund risk reduction, not "REL 9". "If the us-east-1 database fails we lose up to 24 hours of orders (about $1.2M) because backups are daily and never tested" gets funding. "REL 9 HRI" does not.

**Step 4: put the work in the normal backlog** with owners and dates. A separate "WA backlog" is where findings go to die.

**Step 5: re-review and record a milestone.** The milestone comparison ("HRIs: 14 to 3 in two quarters") is the evidence that the investment worked.

**Accepting risk is a legitimate outcome.** A senior engineer's job is not zero risk; it is risk that the business understood and chose. Record accepted risks with an owner and a review date.

### 1.10 Failure modes of WA programmes

| Failure mode | Symptom | Fix |
|---|---|---|
| Checkbox theatre | Every answer "yes", no evidence | Independent facilitator, evidence rule |
| Review as audit | Teams hide problems | Blameless framing; findings never used in performance reviews |
| No follow-through | Same HRIs next year | Findings in team backlog, milestone tracking, executive sponsor |
| Too generic | Teams ignore irrelevant questions | Custom lens, profiles, mark N/A with reasons |
| One-time event | Big review, then nothing for three years | Lightweight re-reviews tied to launches and incidents |
| Reviewing everything | 200 workloads, zero depth | Tier workloads by criticality; review tier 1 deeply |

---

## 2. Real-world scenario

### "Larkspur Payments": first Well-Architected review before a Series C

**The company:** Larkspur processes card payments for 4,000 small merchants. One AWS account, everything in us-east-1. 60 engineers. A new enterprise customer requires evidence of resilience and security practices before signing a $3M/year contract.

**The review:** an external facilitator ran four sessions on the core payment API (ECS on Fargate, Aurora PostgreSQL, SQS, ElastiCache). Findings:

| Pillar | HRIs | Top issues found (with evidence) |
|---|---|---|
| Security | 6 | 31 IAM users with active keys, 9 unused for 90+ days; no SCPs; developers have admin in prod |
| Reliability | 5 | Aurora snapshots never restored; single-region; no load tests above 2x normal traffic |
| Operational excellence | 3 | Runbooks out of date; alarms page on CPU, not on customer-facing errors |
| Cost | 2 | No tagging; 40% of spend unattributed |
| Performance | 1 | Cache with no eviction monitoring |
| Sustainability | 0 | (Mostly MRIs: x86 instances that could run on Graviton) |

**The decision:** the CTO had budget for roughly two engineer-quarters. Three options were proposed:

| Option | What | Cost | Risk reduced | Verdict |
|---|---|---|---|---|
| A: Fix every HRI | All 17 HRIs, including multi-region | ~5 engineer-quarters + ~$40k/month infra | Highest | Not fundable; delays the contract |
| B: Multi-region first | Active-passive in us-west-2 | ~2 engineer-quarters + ~$25k/month | Region failure (rare) | Wrong priority: identity and backup gaps are far more likely to hurt |
| C: Grouped initiatives | Identity (Identity Center, delete IAM users, SCPs), backup restore tests and RTO measurement, SLO-based alarms, tagging | ~2 engineer-quarters, ~$2k/month | 14 of 17 HRIs | **Chosen** |

The remaining 3 HRIs (single region, partial load testing, cache monitoring) were **accepted with a written rationale**: the customer contract required 99.9% availability, which a well-run multi-AZ single-region deployment can meet, and the measured restore-from-snapshot RTO (after the first test) was 47 minutes, within the 4-hour contractual RTO.

**Outcome:** a milestone after one quarter showed HRIs at 3 (all accepted). The milestone report and the accepted-risk register went to the customer's security team. The contract was signed. Multi-region went on the roadmap for the following year, tied to a revenue trigger.

**Lesson:** the review's value was not the list of 17 issues; it was the grouping, the business framing and the explicit acceptance of the rest. A senior engineer defends what was *not* done as clearly as what was.

---

## 3. Commands

All commands use the `wellarchitected` API, which is free. Use a profile with the `WellArchitectedConsoleFullAccess` managed policy or equivalent.

### 3.1 List the available lenses

```bash
aws wellarchitected list-lenses \
  --query "LensSummaries[].[LensAlias,LensName,LensType]" \
  --output table
```

- `list-lenses`: returns AWS official lenses, and any custom or shared lenses you can see.
- `--query`: JMESPath keeps alias, name and type (`AWS_OFFICIAL`, `CUSTOM_SHARED`, `CUSTOM_SELF`).

The alias of the core framework is `wellarchitected`. Some official lenses use an alias string and others use a full ARN; use whatever value `LensAlias` returns.

### 3.2 Create a workload

```bash
aws wellarchitected create-workload \
  --workload-name "payments-api" \
  --description "Card payment API: ECS Fargate, Aurora PostgreSQL, SQS" \
  --environment PRODUCTION \
  --aws-regions us-east-1 \
  --review-owner "platform-architecture@example.com" \
  --lenses wellarchitected \
  --tags team=payments,tier=1
```

- `--workload-name`: unique per account and region.
- `--description`: what the workload does; reviewers read this first.
- `--environment`: `PRODUCTION` or `PREPRODUCTION`.
- `--aws-regions`: the regions the workload runs in (use `--non-aws-regions` for on-premises parts).
- `--review-owner`: the person or team accountable for the review.
- `--lenses`: one or more lens aliases to apply from the start.
- `--tags`: tags on the workload resource itself.

The CLI generates the required idempotency token (`--client-request-token`) for you. Output:

```json
{
    "WorkloadId": "0a1b2c3d4e5f60718293a4b5c6d7e8f9",
    "WorkloadArn": "arn:aws:wellarchitected:us-east-1:123456789012:workload/0a1b2c3d4e5f60718293a4b5c6d7e8f9"
}
```

Save the ID: `WID=0a1b2c3d4e5f60718293a4b5c6d7e8f9`.

### 3.3 List the questions for one pillar

```bash
aws wellarchitected list-answers \
  --workload-id "$WID" \
  --lens-alias wellarchitected \
  --pillar-id security \
  --query "AnswerSummaries[].[QuestionId,QuestionTitle,Risk]" \
  --output table
```

- `--pillar-id`: one of `operationalExcellence`, `security`, `reliability`, `performance`, `costOptimization`, `sustainability`.
- `Risk`: `UNANSWERED` until you answer.

### 3.4 Read one question and its choices

```bash
aws wellarchitected get-answer \
  --workload-id "$WID" \
  --lens-alias wellarchitected \
  --question-id "<QuestionId from list-answers>" \
  --query "Answer.{Q:QuestionTitle,Choices:Choices[].[ChoiceId,Title]}"
```

Each choice has a `ChoiceId`. There is always a "None of these" choice.

### 3.5 Answer a question with notes

```bash
aws wellarchitected update-answer \
  --workload-id "$WID" \
  --lens-alias wellarchitected \
  --question-id "<QuestionId>" \
  --selected-choices "<ChoiceId-1>" "<ChoiceId-2>" \
  --notes "Evidence: CloudTrail org trail in log-archive account (screenshot in wiki/PAY-112). Gap: no alerts on root login."
```

- `--selected-choices`: the best practices you can prove are in place. Space-separated list.
- `--notes`: free text (with a length limit; check the current maximum). Always write the evidence or the gap.

To mark a question not applicable:

```bash
aws wellarchitected update-answer \
  --workload-id "$WID" \
  --lens-alias wellarchitected \
  --question-id "<QuestionId>" \
  --no-is-applicable \
  --reason OUT_OF_SCOPE \
  --notes "Workload has no end-user devices."
```

- `--no-is-applicable`: boolean flag; the opposite is `--is-applicable`.
- `--reason`: one of `OUT_OF_SCOPE`, `BUSINESS_PRIORITIES`, `ARCHITECTURE_CONSTRAINTS`, `OTHER`, `NONE`.

### 3.6 See the risk summary

```bash
aws wellarchitected get-lens-review \
  --workload-id "$WID" \
  --lens-alias wellarchitected \
  --query "LensReview.PillarReviewSummaries[].[PillarId,RiskCounts]"
```

Example output (abbreviated):

```json
[
    ["security",    {"HIGH": 2, "MEDIUM": 1, "NONE": 1, "UNANSWERED": 7, "NOT_APPLICABLE": 0}],
    ["reliability", {"HIGH": 0, "MEDIUM": 0, "NONE": 0, "UNANSWERED": 13, "NOT_APPLICABLE": 0}]
]
```

### 3.7 Get the improvement plan

```bash
aws wellarchitected list-lens-review-improvements \
  --workload-id "$WID" \
  --lens-alias wellarchitected \
  --pillar-id security \
  --query "ImprovementSummaries[?Risk=='HIGH'].[QuestionId,QuestionTitle,ImprovementPlanUrl]" \
  --output table
```

- `ImprovementPlanUrl`: links to AWS guidance for that question. This is the raw material for your roadmap.

### 3.8 Save a milestone

```bash
aws wellarchitected create-milestone \
  --workload-id "$WID" \
  --milestone-name "2026-Q4 baseline review"

aws wellarchitected list-milestones --workload-id "$WID"
```

A milestone freezes the answers. Later, compare risk counts between milestones with `get-lens-review --milestone-number <n>`.

### 3.9 Export the report as PDF

```bash
aws wellarchitected get-lens-review-report \
  --workload-id "$WID" \
  --lens-alias wellarchitected \
  --query "LensReviewReport.Base64String" \
  --output text | base64 -d > payments-api-wa-report.pdf
```

- The API returns the PDF base64-encoded; `base64 -d` decodes it to a file you can share.

### 3.10 Add a lens later, and share the workload

```bash
aws wellarchitected associate-lenses \
  --workload-id "$WID" \
  --lens-aliases serverless

aws wellarchitected create-workload-share \
  --workload-id "$WID" \
  --shared-with 210987654321 \
  --permission-type READONLY
```

- `associate-lenses`: adds lenses to an existing workload (use the alias from `list-lenses`).
- `create-workload-share`: shares with an account ID (or an organization/OU ARN when org sharing is enabled). `--permission-type` is `READONLY` or `CONTRIBUTOR`.

### 3.11 Portfolio view and cleanup

```bash
aws wellarchitected list-workloads \
  --query "WorkloadSummaries[].[WorkloadName,RiskCounts.HIGH,RiskCounts.MEDIUM,UpdatedAt]" \
  --output table

aws wellarchitected delete-workload \
  --workload-id "$WID" \
  --client-request-token "$(uuidgen)"
```

- `list-workloads` with `RiskCounts` is a quick portfolio dashboard: which workloads carry the most HRIs.
- `delete-workload` permanently deletes the workload, its answers and milestones.

### 3.12 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws wellarchitected list-lenses` | Lenses available to you |
| `aws wellarchitected create-workload` | Register a workload for review |
| `aws wellarchitected list-answers` | Questions and risk per pillar |
| `aws wellarchitected get-answer` | One question with its choices |
| `aws wellarchitected update-answer` | Record selected best practices, notes, applicability |
| `aws wellarchitected get-lens-review` | Risk counts per pillar |
| `aws wellarchitected list-lens-review-improvements` | Improvement plan items with guidance links |
| `aws wellarchitected create-milestone` / `list-milestones` | Freeze and list snapshots |
| `aws wellarchitected get-lens-review-report` | PDF report (base64) |
| `aws wellarchitected associate-lenses` | Add lenses to a workload |
| `aws wellarchitected create-workload-share` | Share with another account or the org |
| `aws wellarchitected list-workloads` | Portfolio view |
| `aws wellarchitected delete-workload` | Delete a workload |

---

## 4. Hands-on lab

**Goal:** run a mini Well-Architected review of the application you built in [Lab 3](../03-Professional/lab-3-containerized-app-cicd.md) (or any workload you know well), entirely from the CLI, and produce a roadmap. Cost: free.

1. Set your region and confirm identity:

   ```bash
   export AWS_REGION=us-east-1
   aws sts get-caller-identity
   ```

2. Create the workload (section 3.2) with name `lab3-review`, environment `PREPRODUCTION`. Save the ID in `WID`.

3. List the security pillar questions (section 3.3). Pick **three** questions you can answer honestly.

4. For each, run `get-answer` (section 3.4), read the choices, and run `update-answer` with only the choices you can prove. Write the evidence or the gap in `--notes`.

5. Do the same for **three reliability questions** and **two cost optimisation questions**.

6. Mark one question as not applicable with a reason (section 3.5).

7. Run `get-lens-review` (section 3.6) and record the HRI/MRI counts.

8. Run `list-lens-review-improvements` for each pillar you touched. Open two `ImprovementPlanUrl` links and read the guidance.

9. Create a milestone named `baseline` (section 3.8) and export the PDF (section 3.9). Open it.

10. On paper or in a text file, build the roadmap:
    - Group your HRIs and MRIs into no more than four initiatives.
    - Place each initiative in the effort/risk matrix from section 1.9.
    - Write one sentence per initiative in business terms ("If X happens, we lose Y").
    - Pick one risk you would accept, and write its justification and review date.

11. Fix one low-effort gap for real (for example, enable a CloudWatch alarm or turn on S3 versioning in your Lab 3 account), update the answer, and create a second milestone `after-fix`. Compare risk counts:

    ```bash
    aws wellarchitected get-lens-review --workload-id "$WID" --lens-alias wellarchitected --milestone-number 1 \
      --query "LensReview.RiskCounts"
    aws wellarchitected get-lens-review --workload-id "$WID" --lens-alias wellarchitected \
      --query "LensReview.RiskCounts"
    ```

## 5. Cleanup

The Well-Architected Tool is free, so leaving the workload costs nothing. To remove it anyway:

```bash
aws wellarchitected delete-workload --workload-id "$WID" --client-request-token "$(uuidgen)"
aws wellarchitected list-workloads --query "WorkloadSummaries[?WorkloadName=='lab3-review']"
rm -f payments-api-wa-report.pdf
```

If in step 11 you created anything that costs money (alarms beyond the free tier, extra resources), delete it too. Remove workload shares before deleting if you created any (`delete-workload-share --share-id <id> --workload-id "$WID"`).

## 6. Common mistakes

- **Reviewing an account instead of a workload.** The questions only make sense for something with an owner, users and requirements.
- **Answering aspirationally.** Selecting a best practice because it is planned, or because one service does it. Only select what you can show.
- **Treating every HRI as must-fix.** Some are correctly accepted. The mistake is accepting them silently.
- **No notes.** Without notes, next year's review starts from zero, and nobody remembers why something was marked N/A.
- **Facilitator from the same team.** Teams are blind to their own assumptions. Swap facilitators between teams.
- **Producing a report and stopping.** No milestone, no backlog items, no re-review date.
- **Optimising one pillar in isolation.** Cutting cost by removing the standby replica is a reliability decision too; review the effect on every pillar.
- **Ignoring lenses.** A serverless workload reviewed only with the core lens misses concurrency limits, cold starts and event-source failure modes.

## 7. Review questions

1. Name the six pillars and one design principle from each.
2. Why is "zero high-risk issues" not automatically the right goal for a workload?
3. A team says every reliability best practice is in place, but cannot show a restore test. How do you answer the question in the Tool and why?
4. *Scenario:* A company has 120 workloads and a three-person architecture team. Leadership wants "all workloads Well-Architected" in a year. Propose an approach.
5. *Scenario:* A review finds that a dev team runs a prod database at 8% CPU on a large instance "for safety". Which pillars are in tension, and what evidence would you ask for before recommending a change?
6. What is a milestone, and how would you use milestones to justify an investment to a CFO?
7. When would you write a custom lens instead of using AWS lenses?
8. *Scenario (SAP-style):* A company wants a central team to see review results for workloads owned by teams in 40 member accounts, with the least operational effort. What do you recommend?

<details>
<summary>Answers</summary>

1. Operational excellence (make small, reversible changes), Security (strong identity foundation), Reliability (test recovery procedures), Performance efficiency (mechanical sympathy), Cost optimisation (measure overall efficiency), Sustainability (maximise utilisation). Any valid principle per pillar is fine.
2. Because pillars trade off. Removing every risk may cost more than the risk itself. The right goal is that every remaining risk is understood, owned and accepted by the business.
3. Do not select the restore-testing best practice. Record the gap in notes. Without evidence it is a risk, likely an HRI, and the fix (a scheduled, measured restore test) is usually low effort and high value.
4. Tier workloads by business criticality. Review tier 1 deeply with facilitators; give tier 2/3 teams a self-service process using a review template and a custom lens with platform standards. Share workloads to the central team via org-wide sharing for a portfolio view. Use milestones to track progress. Do not promise "zero HRIs"; promise "every tier 1 workload reviewed, HRIs owned and tracked".
5. Cost and sustainability versus reliability and performance. Ask for peak CPU, memory, connections and IOPS over 90 days, load test results, the cost of the instance versus a smaller one, and the business cost of slowness. Possibly recommend right-sizing with a tested scale-up path, or Graviton.
6. A frozen snapshot of the workload's answers and risk. Compare HRI counts across milestones to show measurable risk reduction per quarter of investment ("$X spent, HRIs down from 14 to 3, including the two that could have caused data loss").
7. When you have internal standards (tagging, SLOs, logging formats, approved services, regulatory controls) that you want every team to answer against consistently, with risk rules, in the same tool.
8. Enable organization sharing in the Well-Architected Tool and have teams share their workloads with the central team's account (or the organization), giving read-only access; use custom lenses and review templates shared the same way.

</details>

## Key takeaways

- The framework is six pillars of questions and principles: a vocabulary and a risk-finding tool, not a certificate.
- **The pillars conflict.** The senior skill is making the trade-off explicit, getting the business to choose, and writing it down.
- A good review is about one workload, evidence-based, facilitated independently, and ends with a milestone.
- Lenses add domain-specific questions; custom lenses turn your platform standards into reviewable questions.
- Findings become value only when grouped into initiatives, framed in business terms, put in the real backlog and re-reviewed.
- Accepted risk with an owner and a date is a valid outcome. Silent risk is not.

**Previous:** [Lab 3 · Containerized App with CI/CD](../03-Professional/lab-3-containerized-app-cicd.md) · **Next:** [Chapter 02 · Multi-Account Strategy: Organizations and SCPs](02-multi-account-strategy.md)
