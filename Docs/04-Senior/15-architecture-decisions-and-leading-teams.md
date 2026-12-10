# Chapter 15 · Architecture Decisions, Design Reviews and Leading Cloud Teams

> **Level:** Senior · **Time:** ~4 hours · **Prerequisites:** [Chapter 01 · The Well-Architected Framework](01-well-architected-framework.md), [Chapter 08 · Cost Optimization and FinOps](08-cost-optimization-and-finops.md), and ideally every chapter of this level
> **Exam relevance:** SAP-C02, all domains: the exam's long scenario questions are trade-off analyses in disguise. This chapter is also the core of senior and staff interviews

## Learning objectives

By the end of this chapter you can:

- Write an Architecture Decision Record (ADR) that someone can understand and challenge two years later.
- Run a structured trade-off analysis with explicit criteria, weights and assumptions.
- Write a design document that gets useful review instead of rubber stamps.
- Run a design review as author and as reviewer.
- Distinguish one-way-door from two-way-door decisions and match speed and rigor to each.
- Make build-vs-buy decisions on total cost of ownership and strategic fit.
- Explain technical choices to executives in cost, risk and time.
- Mentor engineers, design a humane on-call rotation and run blameless postmortems.
- Generate architecture evidence from AWS (cost, inventory, compliance) with the CLI.

---

## 1. Theory

### 1.1 What changes at senior level

At junior levels you are judged on whether your solution works. At senior level you are judged on whether **your decisions** hold up: whether they were right given what was known, whether the trade-offs were explicit, whether others understood and could challenge them, and whether the team became better at deciding without you.

| Junior question | Senior question |
|---|---|
| How do I build this? | Should we build this at all, and what are we giving up? |
| Which service is best? | Which option is best **for these constraints**, and what would change my mind? |
| Does it work? | Will it still work when the team, traffic and requirements change? |
| I fixed it | Why could it break, and how do we stop the whole class of failure? |
| I know the answer | Does the team know how to find the answer? |

There is rarely a "best" architecture. There are options with different costs, risks and benefits, and a decision that fits the current context. Your job is to make that context and those trade-offs visible.

### 1.2 Architecture Decision Records

An **ADR** is a short document that captures one significant decision: the context, the decision itself, and its consequences. ADRs are stored with the code (usually `docs/adr/` in the repository), numbered, and never rewritten after acceptance: when a decision changes, a new ADR **supersedes** the old one.

**Why they matter:**

- Two years later, someone asks "why on earth did we use DynamoDB here?". Without an ADR, the answer is folklore or nobody. With one, they read the constraints that applied then and can decide whether they still apply.
- Writing forces clarity: if you cannot write the "options considered" section, you have not considered options.
- They make decisions reviewable asynchronously, which scales better than meetings.

**What deserves an ADR:** decisions that are expensive to reverse, affect more than one team, set a precedent or were controversial. Not every library choice.

**Status lifecycle:**

```
Proposed ──review──► Accepted ──(later)──► Deprecated
    │                    │
    └──► Rejected        └──► Superseded by ADR-0xx
```

**Template:**

```markdown
# ADR-NNNN: <Decision in a short imperative phrase>

- **Status:** Proposed | Accepted | Rejected | Deprecated | Superseded by ADR-XXXX
- **Date:** YYYY-MM-DD
- **Deciders:** <names/roles who own the decision>
- **Consulted:** <people/teams whose input was sought>
- **Informed:** <who needs to know>

## Context
What problem are we solving, and why now? Include the constraints that shape the
decision: requirements (with numbers), deadlines, budget, team skills, compliance,
existing systems. State assumptions explicitly.

## Decision drivers
The criteria the options are judged on, in priority order.

## Options considered
### Option 1: <name>
Short description. Pros. Cons. Rough cost. Risks.
### Option 2: <name>
...
### Option 3: <name> (including "do nothing" where it is realistic)
...

## Decision
The chosen option, stated plainly, and the main reason.

## Consequences
- Positive: what gets better.
- Negative: what we accept as a cost (be honest; every decision has some).
- Follow-up work this creates.
- Reversibility: how hard would it be to undo, and what would it cost?

## Revisit triggers
Conditions under which this decision should be re-evaluated
(e.g. "traffic exceeds X", "team grows beyond Y", "pricing changes").

## Links
Design doc, benchmarks, cost model, related ADRs.
```

**A complete example:**

```markdown
# ADR-0007: Use Aurora PostgreSQL Serverless v2 for the orders service

- **Status:** Accepted
- **Date:** 2026-11-18
- **Deciders:** Orders team tech lead, Principal engineer (platform)
- **Consulted:** DBA guild, FinOps, Security
- **Informed:** Engineering all-hands

## Context
The orders service moves from a shared self-managed PostgreSQL on EC2 to its own
database as part of the monolith split. Requirements:
- Relational model with multi-row transactions (orders, line items, payments).
- Traffic: ~150 writes/s average, ~1,500 writes/s during flash sales (2-4 h, ~10/year).
- RPO ≤ 1 min, RTO ≤ 15 min within the region (Chapter 06 tiering: Tier 1).
- Team of 5 with strong SQL skills, no DynamoDB production experience.
- Budget: database cost should not exceed current EC2 cost by more than 30%.
Assumption: no multi-region active/active requirement for at least 18 months.

## Decision drivers
1. Correctness of transactions. 2. Operational burden. 3. Cost under spiky load.
4. Team familiarity. 5. Path to multi-region DR.

## Options considered
### Option 1: RDS for PostgreSQL, Multi-AZ, provisioned
+ Familiar, predictable, cheapest at steady load.
- Must be sized for flash-sale peak or scaled manually before events; failover
  typically slower than Aurora.
### Option 2: Aurora PostgreSQL Serverless v2
+ Scales capacity in fine-grained steps within seconds; same SQL; fast failover with
  a reader in another AZ; Aurora Global Database available later for DR.
- Higher per-unit cost than provisioned at steady load; capacity limits (min/max ACU)
  must be tuned; cost less predictable.
### Option 3: DynamoDB
+ Virtually unlimited scale, on-demand capacity, global tables.
- Data model rewrite; multi-item transactions have limits; team has no experience;
  reporting queries move to a separate analytics path.

## Decision
Option 2, Aurora PostgreSQL Serverless v2 with one reader in a second AZ, min 2 ACU,
max sized from the load test. It handles flash-sale spikes without pre-scaling
while keeping the relational model and the team's skills.

## Consequences
- Positive: no manual pre-scaling for sales; failover tested at under 60 s in staging;
  clear path to Aurora Global Database for regional DR.
- Negative: estimated monthly cost about 20% above Option 1 at steady state
  (cost model linked). Lock-in to Aurora-specific features is limited, since the
  application uses only standard PostgreSQL features.
- Follow-up: load test to set max ACU; FIS failover experiment (Chapter 13);
  budget alert on the database cost allocation tag.
- Reversibility: medium. Moving back to RDS PostgreSQL is a dump/restore or DMS
  migration with a short cutover; no application changes expected.

## Revisit triggers
- Steady-state ACU usage stays high enough that provisioned instances with reserved
  pricing would be at least 30% cheaper for three consecutive months.
- A multi-region active/active write requirement appears.

## Links
Design doc DD-112, load test results, cost model sheet, ADR-0003 (service decomposition).
```

### 1.3 Trade-off analysis

Most architecture debates go in circles because people argue different criteria without saying so ("it's faster" versus "it's cheaper" versus "we know it"). Make the criteria explicit.

**Weighted decision matrix:**

| Criterion (weight) | RDS provisioned | Aurora Serverless v2 | DynamoDB |
|---|---|---|---|
| Transactional correctness (5) | 5 | 5 | 3 |
| Operational burden (4) | 3 | 4 | 5 |
| Cost under spiky load (3) | 2 | 4 | 4 |
| Team familiarity (3) | 5 | 4 | 1 |
| DR path (2) | 3 | 5 | 5 |
| **Weighted total** | **3.76** | **4.41** | **3.53** |

(Weighted total = sum of weight × score ÷ sum of weights.)

**Use the matrix as a conversation tool, not an oracle.**

- Agree weights **before** scoring, otherwise people tune weights to their preferred answer.
- Run a sensitivity check: if a reasonable change of one weight flips the result, the options are close and other factors (reversibility, team preference) can decide.
- Any option scoring 1 on a must-have criterion is eliminated, regardless of total.

**Other lenses worth applying to every design:**

| Lens | Question |
|---|---|
| Well-Architected pillars (Chapter 01) | What does this option do to each of the six pillars? |
| Failure modes | How does each option fail, how would we know, and what is the blast radius? |
| Cost over time | Cost now, at 10x scale, and the cost to exit |
| Cognitive load | How many new concepts must the team learn and operate? |
| Reversibility | One-way or two-way door (section 1.6)? |
| Second-order effects | What does this make easier or harder for other teams next year? |

### 1.4 Writing design documents

A design doc comes before significant work; an ADR records the decisions that come out of it. A good design doc is 3-10 pages and reads like an argument:

1. **Summary** (one paragraph a busy executive can read).
2. **Context and problem:** why now, with data.
3. **Goals and non-goals.** Non-goals are the most valuable section: they prevent scope creep and stop reviewers from asking for things you deliberately excluded.
4. **Requirements:** functional and non-functional with numbers (latency, throughput, availability, RPO/RTO, compliance, cost ceiling).
5. **Proposed design:** diagram, data flow, key components, APIs, data model.
6. **Alternatives considered** and why they lost.
7. **Failure modes and operations:** what breaks, how you detect it, runbooks, on-call impact.
8. **Security and compliance:** data classification, IAM model, encryption, threat model summary.
9. **Cost model:** monthly estimate with assumptions and how it scales.
10. **Rollout and rollback plan;** migration if replacing something.
11. **Open questions:** what you want reviewers to focus on.

**Writing advice:** lead with the conclusion; use numbers instead of adjectives ("p99 under 200 ms at 2,000 rps", not "fast"); one diagram per level of detail; state your assumptions so reviewers can attack them instead of attacking you.

### 1.5 Running design reviews

**As the author:**

- Send the doc at least two working days before; ask reviewers to comment in the doc first.
- Say what kind of review you want: "Is the direction right?" is different from "Are there holes in the failover design?"
- In the meeting, do not present the doc slide by slide. Spend the time on open questions and the most-commented sections.
- Separate **blocking concerns** from suggestions; record decisions and owners for follow-ups.

**As a reviewer:**

| Do | Avoid |
|---|---|
| Ask about requirements and constraints before solutions | "Why didn't you use my favorite technology?" |
| Probe failure modes: "What happens when X is slow, not down?" | Bikeshedding names and formatting in the meeting |
| Ask for numbers: "What's the write rate at peak?" | Vague objections ("feels complex") without a concrete alternative |
| Label comments: blocking / should / nit | Rewriting the design in comments |
| Check that non-goals are acceptable to the business | Approving because the author is senior |

**A senior reviewer's checklist** (keep it short enough to use):

1. Are requirements quantified, including availability, RPO/RTO and cost?
2. What is the blast radius of each component's failure?
3. How will we know it is broken (SLIs, alarms) and who gets paged?
4. Is the IAM model least privilege; where does sensitive data flow?
5. What happens at 10x load, and which limit or quota is hit first (Chapter 09)?
6. How do we deploy, roll back and migrate?
7. What does it cost, and what is the dominant cost driver?
8. Which decisions are one-way doors, and are they justified?

**Lightweight vs heavyweight reviews.** Not every change needs a review board. Match the process to the decision type: two-way doors get a short doc and one reviewer; one-way doors with organization-wide impact get a full doc and a review with security, operations and FinOps represented.

### 1.6 Reversible and irreversible decisions

Jeff Bezos's description of **one-way and two-way doors** is the most useful decision heuristic in this chapter:

| | Two-way door (reversible) | One-way door (irreversible or expensive to reverse) |
|---|---|---|
| Examples | Instance type, feature flag, a library, log format, a canary percentage | Primary database engine for a large dataset, region for regulated data, public API contracts, account structure, multi-tenant data model, signing a 3-year commitment |
| Speed | Decide quickly, with ~70% of the information you wish you had | Slow down, gather data, prototype, review widely |
| Who decides | The team doing the work | Wider review; explicit owner; ADR mandatory |
| Failure mode | Treating it as one-way: analysis paralysis | Treating it as two-way: lock-in discovered too late |

**Turn one-way doors into two-way doors** where the cost is reasonable: abstractions at the right boundaries (not everywhere), feature flags, strangler-fig migrations, data in open formats (Parquet on S3), shorter commitment terms while uncertain, contract tests on APIs. Note the trade-off: every abstraction layer has a cost; "multi-cloud portability" for every service is usually an expensive way to keep a door open that nobody will walk through.

### 1.7 Build vs buy

| Factor | Favors build | Favors buy (SaaS, managed service, open source with support) |
|---|---|---|
| Strategic differentiation | Core to what customers pay you for | Commodity capability (auth, logging, CI, email) |
| Fit | No product meets essential requirements | A product meets 80%+ and the gap is acceptable |
| Total cost of ownership | You already have the team and the run cost is low | Building and *maintaining* would need a permanent team |
| Time to market | Time is not critical | Needed this quarter |
| Control and data | Data or compliance rules out third parties | Vendor meets compliance (check their SOC 2, data residency) |
| Exit cost | | Data export and open standards make leaving feasible |

**TCO is where build decisions go wrong.** Count: initial build, ongoing maintenance (often a large fraction of the build effort every year), on-call, security patching, upgrades, documentation, onboarding new engineers, and the opportunity cost of what that team is not building. Compare to subscription cost, integration cost, vendor risk and exit cost.

**On AWS specifically:** "buy" often means "use the managed service". Running Kafka on EC2 versus Amazon MSK, Elasticsearch on EC2 versus OpenSearch Service, your own Kubernetes control plane versus EKS: the managed option usually wins unless you need something it cannot do, or operate at a scale where the price difference pays for a dedicated team.

### 1.8 Communicating with executives

Executives decide on **cost, risk, time and strategic fit**. Translate technical arguments into those terms.

| Engineer says | Executive hears | Say instead |
|---|---|---|
| "We need to refactor to microservices" | Expensive hobby | "Release frequency is limited to once a month by the shared codebase; this costs us X in delayed features. A 6-month split of the two busiest domains lets those teams release weekly." |
| "We should go multi-region" | Double the cost for an unknown benefit | "A regional outage would stop checkout for 4-8 hours. At current revenue, that's roughly $Y. Pilot light DR costs $Z/month and brings recovery under 1 hour." |
| "Our tech debt is high" | Engineers complaining | "Incidents in the billing system took 120 engineer-hours last quarter. Fixing the top two causes costs 3 weeks and should halve that." |
| "We need a platform team" | Headcount request | "35 teams each spend about a week per quarter on pipeline and infra maintenance. A 5-person platform team removes most of that and cuts new-service setup from 6 weeks to days." |

**Structure for an executive update or decision request:**

1. **The ask or the conclusion first** ("I need a decision on X by Friday; I recommend Y").
2. **Why it matters** in business terms (revenue, risk, customer, regulatory).
3. **Options** (usually 2-3) with cost, risk and time for each, including "do nothing".
4. **Recommendation** and what you need from them.
5. **Risks** and how they will be managed.

Keep it to one page. Have the details ready; do not lead with them. Never hide uncertainty: give ranges and say what would narrow them.

### 1.9 Mentoring and growing engineers

The multiplier of a senior engineer is the team around them.

- **Delegate decisions, not just tasks.** Give a mid-level engineer ownership of a two-way-door decision and review the ADR, rather than making the decision yourself.
- **Ask before telling.** "What options did you consider?" and "How would this fail?" teach a way of thinking; giving the answer teaches dependence.
- **Make review a teaching tool:** explain the "why" in comments; label nits as nits.
- **Create stretch opportunities with a safety net:** leading a game day, presenting a design review, owning an incident review.
- **Write things down:** your decision records and design docs are training material for the next generation.
- **Sponsor, not only mentor:** put people's names forward for visible work.

### 1.10 On-call culture

On-call is where architecture meets human cost. A senior engineer designs systems **and** rotations that people can sustain.

| Healthy | Unhealthy |
|---|---|
| Rotation of at least 5-8 people per tier | 2 people alternating weeks |
| Alerts are actionable, urgent and tied to customer impact (SLO-based) | Alerts on CPU > 80% that nobody acts on |
| Every page gets a review if it was noise; noisy alerts are fixed or removed | "Just ack it, it always does that" |
| Runbooks linked from every alert | Knowledge in one person's head |
| Teams that build it run it, with support from the platform | A separate ops team receives what developers throw over the wall |
| Compensation or time off for on-call load | On-call as unpaid expectation |
| Metrics: pages per shift, out-of-hours pages, time to acknowledge | No measurement |

**Alert on symptoms, not causes:** page for "checkout error rate above SLO burn rate", not for "one instance has high CPU". Cause-based alerts belong on dashboards and in tickets.

### 1.11 Blameless postmortems

After an incident, the goal is to learn and to reduce the chance and impact of recurrence. **Blameless** does not mean nobody is accountable; it means we assume people acted reasonably given what they knew, and we look for the system conditions that made the failure possible.

"The engineer ran the wrong command" is never a root cause. The questions are: why was the wrong command possible, why did it look reasonable, why did nothing stop it, why did detection take 40 minutes?

**Postmortem template:**

```markdown
# Incident <ID>: <short title>
- Severity, date, duration, customer impact (numbers), detection method
## Summary (3-5 sentences)
## Timeline (UTC): detection, escalation, key actions, mitigation, resolution
## Contributing factors (not "root cause" singular: usually several)
## What went well
## What went poorly
## Where we got lucky
## Action items: owner, priority, due date, ticket link
   (prevent, detect faster, mitigate faster, reduce blast radius)
```

**Running the review:** a facilitator who was not the main responder; timeline built from data (CloudTrail, deploy logs, chat) before the meeting; language that describes actions, not people's qualities; action items tracked to completion like any other engineering work. **Share postmortems widely**: other teams learn from your failures for free.

---

## 2. Real-world scenario

### "Pelican Analytics" decides how to serve a new real-time dashboard

**The company:** a B2B analytics SaaS with 900 customers. Sales has promised a "real-time" dashboard for a large prospect. The architecture today: nightly batch to Redshift, dashboards read from Redshift. The VP of Product wants it in one quarter. Two senior engineers disagree strongly: one wants a streaming platform on self-managed Kafka on EC2, the other wants to "just poll Redshift more often".

**How the principal engineer ran the decision:**

1. **Clarified requirements before options.** Interviewing the prospect revealed that "real-time" meant **data no more than 5 minutes old**, for 12 metrics, for about 40 concurrent users per customer. This alone ruled out a lot of complexity.
2. **Wrote a design doc** with goals (5-minute freshness for 12 metrics, 99.9% dashboard availability), non-goals (sub-second streaming, ad-hoc queries on fresh data), a cost ceiling, and four options.
3. **Agreed weights before scoring** in a 30-minute meeting with both engineers. The freshness requirement was treated as pass/fail, not weighted: Option A scored only 3 because polling at one-minute intervals risked Redshift concurrency limits at peak, so it was kept as a fallback rather than eliminated.

| Criterion (weight) | A · Poll Redshift every minute | B · Self-managed Kafka on EC2 + stream processing | C · Kinesis Data Streams + Lambda aggregates into DynamoDB | D · Amazon MSK + Managed Flink |
|---|---|---|---|---|
| Meets 5-min freshness (must) | 3 (risky at load) | 5 | 5 | 5 |
| Time to deliver in 1 quarter (5) | 5 | 2 | 4 | 3 |
| Operational burden (4) | 4 | 1 | 4 | 3 |
| Cost at expected load (3) | 2 (Redshift concurrency scaling) | 3 | 4 | 2 |
| Future streaming use cases (2) | 1 | 5 | 3 | 5 |
| **Weighted total (excluding the must-have)** | **3.50** | **2.36** | **3.86** | **3.07** |

4. **Classified the decision:** C is a two-way door for the dashboard itself (the stream could later feed MSK or Flink), but the event schema published by producers is closer to a one-way door. So the team spent its rigor on the event schema (versioned, documented, in a schema registry) and moved quickly on everything else.
5. **Presented to the VP** on one page: recommendation C, delivery in 9 weeks, estimated monthly run cost, the main risk (producer changes in three services) and its mitigation, and an explicit statement that B and D remain options when a second streaming use case appears.
6. **Recorded ADR-0021** with revisit triggers: "more than two streaming consumers", or "freshness requirement under 10 seconds".

**Outcome:** the dashboard shipped in week 9. Eight months later, a fraud-detection use case appeared; ADR-0034 superseded part of ADR-0021 and introduced MSK, reusing the event schema without changing producers.

**Lesson:** the disagreement was never really about Kafka; it was about unstated requirements and criteria. Clarifying requirements, agreeing criteria first and separating one-way from two-way parts of the decision turned a stand-off into a decision both engineers could support.

---

## 3. Commands

Architecture decisions should be backed by evidence. These commands produce it.

### 3.1 ADRs with git

```bash
mkdir -p docs/adr
cat > docs/adr/0000-record-architecture-decisions.md <<'EOF'
# ADR-0000: Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-10

## Context
We need to record significant architecture decisions so that future team members
understand why the system is the way it is.

## Decision
We will use ADRs as described in docs/adr/template.md, stored in this repository,
numbered sequentially and never edited after acceptance except to update status.

## Consequences
Decisions are reviewed by pull request. Superseded ADRs stay in the repository.
EOF

git checkout -b adr/0007-orders-database
cp docs/adr/template.md docs/adr/0007-orders-database.md
# edit the file
git add docs/adr/0007-orders-database.md
git commit -m "ADR-0007: propose Aurora PostgreSQL Serverless v2 for orders"
git push -u origin adr/0007-orders-database
```

- One ADR per pull request makes review focused; the PR discussion becomes part of the record.
- When accepted, change `Status` to `Accepted` in the same PR before merging.

Useful history queries:

```bash
# Every decision and when it was added
git log --diff-filter=A --format="%ad %s" --date=short -- docs/adr/

# Who changed a decision record, and why
git log --follow -p -- docs/adr/0007-orders-database.md

# Find all superseded decisions
grep -l "Superseded by" docs/adr/*.md
```

The open-source `adr-tools` package offers shortcuts such as `adr init docs/adr`, `adr new "Use Aurora for orders"` and `adr new -s 7 "Move orders to DynamoDB"` (creates a new ADR that supersedes ADR 7); plain files and git work just as well.

### 3.2 Cost evidence with Cost Explorer

```bash
# Last full month, by cost allocation tag CostCenter
aws ce get-cost-and-usage \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=TAG,Key=CostCenter \
  --query "ResultsByTime[0].Groups[].[Keys[0],Metrics.UnblendedCost.Amount]" --output table

# One service's daily cost, filtered to one application
aws ce get-cost-and-usage \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity DAILY --metrics UnblendedCost \
  --filter '{"And":[{"Dimensions":{"Key":"SERVICE","Values":["Amazon Relational Database Service"]}},{"Tags":{"Key":"App","Values":["orders"]}}]}'

# Forecast for the next three months
aws ce get-cost-forecast \
  --time-period Start=2026-12-11,End=2027-03-01 \
  --metric UNBLENDED_COST --granularity MONTHLY
```

- `--group-by Type=TAG,Key=CostCenter`: the tag must be activated as a cost allocation tag (Chapter 08). Untagged cost appears under an empty key: that number is itself evidence.
- `--filter`: a JSON expression with `And`, `Or`, `Not`, `Dimensions` and `Tags`.
- Cost Explorer API calls are billed per request (check current price); avoid running them in tight loops.

### 3.3 Inventory evidence with Resource Explorer

```bash
# One-time setup in a region: a local index and a default view
aws resource-explorer-2 create-index --type LOCAL --region us-east-1
aws resource-explorer-2 create-view --view-name all-resources \
  --included-properties Name=tags --region us-east-1
aws resource-explorer-2 associate-default-view --view-arn <view-arn> --region us-east-1

# Promote this region's index to aggregator to search all indexed regions
aws resource-explorer-2 update-index-type --arn <index-arn> --type AGGREGATOR --region us-east-1

# Search
aws resource-explorer-2 search --query-string "resourcetype:ec2:instance tag:App=orders" \
  --query "Resources[].[Arn,Region]" --output table

aws resource-explorer-2 search --query-string "resourcetype:rds:db -tag:Owner" \
  --query "Resources[].Arn"
```

- `--included-properties Name=tags`: include tags so you can search on them.
- `update-index-type --type AGGREGATOR`: one aggregator region per account; other regions need local indexes to contribute.
- Query syntax: `resourcetype:`, `region:`, `tag:Key=Value`, and a leading `-` to negate (here: RDS instances without an `Owner` tag). Check the documentation for the full filter syntax.

### 3.4 Configuration evidence with Config advanced queries

```bash
# Instance types in use (right-sizing and Graviton adoption evidence)
aws configservice select-resource-config \
  --expression "SELECT configuration.instanceType, COUNT(*) WHERE resourceType = 'AWS::EC2::Instance' GROUP BY configuration.instanceType"

# RDS instances that are not Multi-AZ (reliability review)
aws configservice select-resource-config \
  --expression "SELECT resourceId, configuration.dBInstanceClass WHERE resourceType = 'AWS::RDS::DBInstance' AND configuration.multiAZ = false"
```

With an aggregator (Chapter 11), use `select-aggregate-resource-config --configuration-aggregator-name <name>` to run the same queries across the organization.

### 3.5 Well-Architected reviews as records

```bash
aws wellarchitected create-workload \
  --workload-name orders-service \
  --description "Orders service after monolith split" \
  --environment PRODUCTION \
  --aws-regions us-east-1 \
  --lenses wellarchitected \
  --review-owner "orders-team@example.com"

aws wellarchitected create-milestone --workload-id <workload-id> \
  --milestone-name "pre-launch-2026-12"

aws wellarchitected list-workloads \
  --query "WorkloadSummaries[].[WorkloadName,RiskCounts]"
```

- A milestone freezes the state of a review, so you can show how risk changed over time.

### 3.6 Command reference for this chapter

| Command | Purpose |
|---|---|
| `git log --diff-filter=A -- docs/adr/` | History of decisions |
| `aws ce get-cost-and-usage --group-by Type=TAG,...` | Cost by owner, application or cost center |
| `aws ce get-cost-forecast` | Forecast for business cases |
| `aws resource-explorer-2 create-index` / `search` | Cross-region inventory and tag searches |
| `aws configservice select-resource-config` | SQL-like configuration queries |
| `aws wellarchitected create-workload` / `create-milestone` | Recorded architecture reviews |

---

## 4. Hands-on lab

**Goal:** make and record one real architecture decision, backed by evidence from your own account, and write an executive summary of it.

**Cost:** Resource Explorer and the Well-Architected Tool are free; Config queries need Config enabled (Chapter 11); Cost Explorer API requests are billed per request (cents).

1. **Pick a decision** from your own work or from this list: "Should our dev environments shut down at night?", "Should our API use ALB + ECS or API Gateway + Lambda?", "Should we buy a Compute Savings Plan now?".
2. **Set up the ADR log** in a git repo (section 3.1): `docs/adr/template.md` from section 1.2 and ADR-0000.
3. **Gather evidence:** run at least two queries from sections 3.2-3.4 that inform the decision (for example, cost by service for last month and instance types in use). Save outputs in `docs/adr/evidence/`.
4. **Build a weighted matrix** with at least three options (include "do nothing"), weights agreed before scoring, and a sensitivity check: change the top weight by 1 and see whether the winner changes.
5. **Classify the decision** as one-way or two-way door and justify it in one sentence.
6. **Write ADR-0001** using the template, including revisit triggers, and commit it on a branch with a pull request (or a local merge if you have no remote).
7. **Write a one-page executive summary**: ask, why it matters, options with cost/risk/time, recommendation, risks.
8. **Peer review:** swap ADRs with a colleague and review each other's using the checklist in section 1.5, labeling comments as blocking, should or nit.
9. *(Optional)* Record a Well-Architected workload for the system and create a milestone (section 3.5).

## 5. Cleanup

Nothing in this lab costs money to keep, but remove what you do not want:

```bash
aws resource-explorer-2 disassociate-default-view --region us-east-1
aws resource-explorer-2 delete-view --view-arn <view-arn> --region us-east-1
aws resource-explorer-2 delete-index --arn <index-arn> --region us-east-1

aws wellarchitected delete-workload --workload-id <workload-id> \
  --client-request-token "$(uuidgen)"
```

Keep the ADR repository: it is the point of the lab. If Config was enabled only for this lab, turn it off as described in Chapter 11's cleanup.

## 6. Common mistakes

- **Deciding first, documenting later.** An ADR written to justify a done deal has no real "options considered" section, and reviewers can tell.
- **Editing accepted ADRs.** Write a new one that supersedes the old; history is the value.
- **No "do nothing" option.** It is often the real competitor and sets the baseline for cost and risk.
- **Weights chosen after scoring.** That is rationalization, not analysis.
- **Treating every decision as a one-way door.** Analysis paralysis on reversible choices slows the team more than occasional mistakes would.
- **Leading with technology when talking to executives.** Lead with the ask, the business impact and the options.
- **Design reviews as presentations.** Reviews are for questions and challenges; send the doc ahead.
- **Blame in postmortems.** "Human error" ends the learning; ask why the system allowed it.
- **Paging on causes instead of symptoms.** Leads to alert fatigue and missed real incidents.
- **Solving every problem yourself.** At senior level, your leverage is the team's judgment, not your keyboard.

## 7. Review questions

1. What sections should an ADR contain, and why are accepted ADRs not edited?
2. What makes a decision a one-way door? Give two AWS examples and one way to make each more reversible.
3. *Scenario:* Two senior engineers argue for a week about SQS versus Kafka for a new integration. How do you unblock the decision?
4. *Scenario:* Your CFO asks why the team wants to spend $40,000 a year on cross-region DR for a system that "has never gone down". Write the core of your answer in three sentences.
5. *Scenario:* A team proposes building an in-house feature-flag service because "existing products are expensive". What do you ask before agreeing?
6. List four things a design doc should contain besides the proposed design itself.
7. *Scenario:* An engineer deleted a production table by running a script against the wrong account. Write two contributing-factor statements that are blameless and lead to useful action items.
8. What are three signs of an unhealthy on-call rotation, and what would you change first?

<details>
<summary>Answers</summary>

1. Title, status, date, deciders, context (with constraints and assumptions), decision drivers, options considered, decision, consequences (positive, negative, follow-up, reversibility), revisit triggers, links. Accepted ADRs are not edited because their value is the historical record of what was decided and why; changes are captured as new ADRs that supersede old ones.
2. A decision that is very expensive or impossible to reverse. Examples: the data model and primary database for a large dataset (mitigate with a repository layer and data exports in open formats, or a strangler migration path); a 3-year Reserved Instance or Savings Plan commitment (mitigate with shorter terms or partial coverage while uncertain); the region for regulated data; a public API contract (mitigate with versioning).
3. Stop debating solutions; write down the requirements with numbers (throughput, ordering, retention, replay, consumers) and agree weighted criteria first. Score options against them, check sensitivity, identify which parts are one-way doors, and name a decider with a deadline. Record the outcome in an ADR with revisit triggers.
4. Frame it in risk and cost: "A regional outage would stop orders for an estimated 4 to 8 hours; at our revenue that is roughly $X per hour plus contractual penalties. AWS regions rarely have major outages, but they do happen, and our customers' contracts require an RTO of 1 hour. The DR design costs $40,000 a year, less than one hour of outage, and we test it quarterly so it actually works."
5. Is it core to our product? What is the full TCO (build, run, on-call, maintenance, security) versus subscription cost? Which requirements do existing products (including AWS AppConfig) fail to meet? What is the time to market? Who maintains it in two years? What is the exit cost of each option?
6. Goals and non-goals, quantified requirements, alternatives considered, failure modes and operations, security and compliance, cost model, rollout and rollback plan, open questions.
7. Examples: "The script accepted the target account from an environment variable with no confirmation, and production and staging credentials were available in the same terminal session." "Production tables had no deletion protection, and point-in-time recovery was not enabled, so recovery took 6 hours." Action items: separate credentials and visible environment indicators, confirmation prompts or a change workflow for destructive operations, deletion protection, PITR.
8. Signs: too few people in the rotation, many non-actionable pages, frequent out-of-hours pages, alerts without runbooks, rising time to acknowledge, burnout and attrition. First change: review every page from the last month and delete or downgrade non-actionable alerts, moving to symptom-based SLO alerts; then grow the rotation and add runbooks.

</details>

## Key takeaways

- Senior work is judged by the quality and clarity of decisions, not just by working code.
- ADRs capture context, options, decision, consequences and revisit triggers; they are immutable and superseded, not edited.
- Agree criteria and weights before scoring options; always include "do nothing".
- Move fast on two-way doors, slow down on one-way doors, and turn one-way doors into two-way where it is cheap.
- Talk to executives in cost, risk, time and strategy; ask first, details last.
- Grow people through delegated decisions; run humane on-call with symptom-based alerts; learn from incidents with blameless postmortems.

**Previous:** [Chapter 14 · Platform Engineering and Landing Zones](14-platform-engineering-and-landing-zones.md) · **Next:** [Capstone · Design, Build, Defend and Run a Production System](capstone.md)
