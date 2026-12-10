# Chapter 12 · Edge Security: WAF, Shield and Network Firewall

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Foundation 12 · VPC Basics, Security Groups and NACLs](../01-Foundation/12-vpc-security-groups-and-nacls.md), [Associate 01 · Custom VPC Design](../02-Associate/01-custom-vpc-design.md), [Associate 03 · Elastic Load Balancing](../02-Associate/03-elastic-load-balancing.md), [Associate 10 · CloudFront CDN](../02-Associate/10-cloudfront-cdn.md), [Chapter 11 · Threat Detection](11-threat-detection.md)
> **Exam relevance:** SCS-C02 Domain 3 (Infrastructure Security: edge and network controls) and Domain 1 (DDoS response); DOP-C02 Domain 6 (Security and Compliance)

## Learning objectives

By the end of this chapter you can:

- Build an AWS WAF web ACL with managed rule groups, rate-based rules and custom rules, and attach it to an ALB, CloudFront distribution or API Gateway stage.
- Roll out WAF rules safely using Count mode, sampled requests and logs.
- Explain what Shield Standard gives you for free and when Shield Advanced is worth its price.
- Describe AWS Network Firewall's stateless and stateful engines, domain filtering, and how it is inserted into VPC routing.
- Use Firewall Manager to enforce these controls across an Organization.
- Choose the right layer (security group, NACL, WAF, Network Firewall) for a given threat.

---

## 1. Theory

### 1.1 Defense in layers

Each control sees a different slice of a request. None replaces the others.

```
 Internet
    │
    ▼
 ┌──────────────────────────────┐  Shield Standard (always on): L3/L4 floods
 │ CloudFront / Route 53 edge   │  Shield Advanced (optional): + L7, SRT, cost protection
 │  + WAF web ACL (global)      │  WAF: HTTP layer: SQLi, XSS, bots, rate limits, geo
 └──────────────┬───────────────┘
                ▼
 ┌──────────────────────────────┐
 │ VPC                          │
 │  IGW ─► Network Firewall     │  NFW: all protocols, stateful, domain allow-lists,
 │         endpoint (optional)  │       IPS signatures, egress filtering
 │          │                   │
 │  NACL (subnet, stateless)    │  coarse allow/deny by CIDR and port
 │          │                   │
 │  ALB  + WAF web ACL (regional)│
 │          │                   │
 │  Security group (ENI, stateful) only the ALB may reach the app port
 │          ▼                   │
 │       Application            │  input validation, authn/authz (still yours)
 └──────────────────────────────┘
```

| Layer | Sees | Stateful? | Typical rule | Cannot do |
|---|---|---|---|---|
| **Security group** | IP, protocol, port, source SG | Yes | "Port 8080 only from the ALB's SG" | Deny rules, inspect HTTP, filter by domain |
| **Network ACL** | IP, protocol, port per subnet | No | "Deny 203.0.113.0/24" | Inspect content; easy to break return traffic |
| **AWS WAF** | HTTP(S) requests: path, headers, body, query, IP, geo, rate | Per request (+ rate counters) | "Block SQL injection in query strings", "Max 500 req/5 min per IP" | Non-HTTP traffic; traffic not through a supported resource |
| **Network Firewall** | Packets and flows of any protocol, TLS SNI, HTTP host, Suricata signatures | Yes (stateful engine) | "Egress only to `*.amazonaws.com` and `api.stripe.com`" | Application semantics such as a logged-in user |
| **Shield** | Volumetric and protocol attacks | n/a | Automatic | Application bugs |

**Analogy:** a concert venue. Shield is crowd control on the street. Network Firewall is the perimeter fence and the gate that checks what vehicles may leave. NACLs are barriers around each zone. WAF is the ticket checker who reads every ticket and spots forgeries. Security groups are the staff-only doors that open only for wristbands of the right color.

### 1.2 AWS WAF building blocks

| Concept | Meaning |
|---|---|
| **Web ACL** | The top-level object: an ordered list of rules plus a **default action** (Allow or Block) for requests no rule terminates |
| **Scope** | `REGIONAL` (ALB, API Gateway REST API, AppSync, Cognito user pool, App Runner, Verified Access) or `CLOUDFRONT` (global, managed from `us-east-1`) |
| **Rule** | A statement plus an action: `Allow`, `Block`, `Count`, `CAPTCHA`, `Challenge` |
| **Rule group** | Reusable set of rules: AWS managed, AWS Marketplace, or your own |
| **Priority** | Rules evaluate in ascending priority; the first terminating action (Allow/Block/CAPTCHA/Challenge that fails) wins. Count is non-terminating |
| **WCU** | Web ACL Capacity Units: each rule costs capacity based on complexity. A web ACL has a default WCU budget (check current value, around 1,500); more capacity costs extra |
| **Labels** | Rules can add labels to a request; later rules match on labels ("block if labeled `bot:verified=false` and path is `/login`") |
| **IP set / regex pattern set** | Reusable lists referenced from rules |

**Evaluation flow:**

```
 request ─► rule P0 (Count: label it) ─► rule P1 managed group ─► rule P2 rate-based ─► ... ─► default action
                     │                         │ Block? stop           │ over limit? Block
                     └─ continue               └─ no match: continue   └─ continue
```

### 1.3 Managed rule groups

AWS Managed Rules are maintained by the AWS threat research team and updated automatically (you can pin a version).

| Rule group | Protects against | Notes |
|---|---|---|
| `AWSManagedRulesCommonRuleSet` | OWASP-style generic attacks, oversize bodies, bad user agents | The baseline for most apps. Its `SizeRestrictions_BODY` rule breaks file uploads; override it |
| `AWSManagedRulesKnownBadInputsRuleSet` | Exploit patterns such as Log4Shell (`${jndi:`) | Cheap, low false positives |
| `AWSManagedRulesSQLiRuleSet` | SQL injection | For apps with a SQL backend |
| `AWSManagedRulesLinuxRuleSet` / `UnixRuleSet` / `WindowsRuleSet` | OS-specific path traversal and command injection | Match your stack |
| `AWSManagedRulesAmazonIpReputationList` | IPs known for bots and attacks | Low cost, high value |
| `AWSManagedRulesAnonymousIpList` | VPNs, Tor, hosting providers | Beware: blocks legitimate privacy users and server-to-server callers |
| `AWSManagedRulesBotControlRuleSet` | Scrapers, bots (common and targeted levels) | Extra subscription and request fees |
| `AWSManagedRulesATPRuleSet` / `ACFPRuleSet` | Account takeover on login pages / fake account creation | Extra fees; needs login path configuration |

**Rolling out a managed group safely:**

1. Add it with `OverrideAction: Count` (the whole group counts instead of blocking).
2. Watch metrics, sampled requests and logs for a week of real traffic.
3. For each rule that would have blocked legitimate traffic, add a **rule action override** to `Count` (or scope down the group with a `ScopeDownStatement`).
4. Switch the group's override action to `None` (use the rules' own actions, i.e. block).

### 1.4 Rate-based rules

A rate-based rule counts requests per **aggregation key** over an evaluation window and applies its action to keys above the limit while they stay above it.

- **Aggregation keys:** source IP, forwarded IP (`X-Forwarded-For` behind a proxy), or a custom combination (header, cookie, query argument, label namespace, HTTP method, path...). Use a custom key such as an API key header to throttle per client instead of per IP.
- **Window:** 60, 120, 300 or 600 seconds (300 is the default).
- **Limit:** requests per window, per key. The minimum is low (check current value).
- **Scope-down statement:** only count requests that match, for example only `POST /login`. That is how you build "max 20 login attempts per IP per 5 minutes" without throttling the home page.

Rate-based rules are approximate and take a little time to react; they blunt brute force and scraping, they do not replace API Gateway usage plans or application-level throttling.

### 1.5 Custom rules

Statements you can combine with `AndStatement`, `OrStatement`, `NotStatement`:

| Statement | Example |
|---|---|
| `ByteMatchStatement` | URI path starts with `/admin` |
| `GeoMatchStatement` | Country is not in `["US","CA"]` |
| `IPSetReferenceStatement` | Source IP in the office IP set |
| `RegexPatternSetReferenceStatement` | User agent matches a scraper pattern |
| `SizeConstraintStatement` | Body larger than 8 KB |
| `SqliMatchStatement` / `XssMatchStatement` | Your own SQLi/XSS rule on a specific field |
| `LabelMatchStatement` | A label added by an earlier rule or managed group |

Example: block `/admin` unless the request comes from the office IP set:

```json
{
  "Name": "admin-only-from-office", "Priority": 5, "Action": {"Block": {}},
  "Statement": {"AndStatement": {"Statements": [
    {"ByteMatchStatement": {"FieldToMatch": {"UriPath": {}}, "PositionalConstraint": "STARTS_WITH",
      "SearchString": "/admin", "TextTransformations": [{"Priority": 0, "Type": "LOWERCASE"}]}},
    {"NotStatement": {"Statement": {"IPSetReferenceStatement": {"ARN": "arn:aws:wafv2:...:ipset/office/..."}}}}
  ]}},
  "VisibilityConfig": {"SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "admin-only"}
}
```

**Text transformations** normalize input before matching (`LOWERCASE`, `URL_DECODE`, `HTML_ENTITY_DECODE`, `COMPRESS_WHITE_SPACE`). Without them, `/ADMIN` or `%2Fadmin` bypasses the rule.

**Body inspection limit:** WAF inspects only the first part of a request body (a fixed size for ALB, configurable up to a larger size for CloudFront, API Gateway and others; check current values). Decide what to do with oversize bodies (`OversizeHandling`: `CONTINUE`, `MATCH`, `NO_MATCH`).

### 1.6 Attaching, logging and monitoring WAF

- **Regional resources:** `aws wafv2 associate-web-acl --web-acl-arn ... --resource-arn ...`. One web ACL per resource; one web ACL can protect many resources.
- **CloudFront:** set the web ACL ARN in the distribution config (`WebACLId`). The web ACL must have scope `CLOUDFRONT` and be created in `us-east-1`.
- **Where to attach:** if you have CloudFront in front of an ALB, put the main web ACL on CloudFront (attacks are absorbed at the edge, closer to the attacker) and lock the ALB so only CloudFront can reach it (the CloudFront managed prefix list in the ALB security group, plus a secret header checked by a listener rule or WAF rule).

**Logging destinations:** CloudWatch Logs, S3 or Kinesis Data Firehose. The destination name **must start with `aws-waf-logs-`**. Logs contain every request's matched rules, labels, headers and action. Use **redacted fields** for `Authorization` and cookies. Use **logging filters** to keep only blocked or counted requests if volume is high.

**Metrics:** every rule with `CloudWatchMetricsEnabled` emits `AllowedRequests`, `BlockedRequests`, `CountedRequests` in the `AWS/WAFV2` namespace. Alarm on a sudden jump in `BlockedRequests` (attack or a bad rule change) and on a sudden jump in `AllowedRequests` (flood that is getting through).

### 1.7 AWS Shield

| | **Shield Standard** | **Shield Advanced** |
|---|---|---|
| Price | Free, automatic for all customers | Monthly subscription per Organization plus data transfer fees, with a one-year commitment (check current price; it is thousands of dollars per month) |
| Protects | Common L3/L4 attacks (SYN floods, UDP reflection) on all AWS edge and regional services | Specific protected resources: CloudFront, Route 53 hosted zones, Global Accelerator, ALB, CLB, Elastic IPs |
| Detection | Generic | Tailored baselines per resource, health-based detection using Route 53 health checks |
| L7 | No | Automatic application-layer DDoS mitigation (creates WAF rules for you) |
| Response team | No | **Shield Response Team (SRT)** 24x7, and proactive engagement (SRT contacts you) |
| Cost protection | No | Credits for scaling charges caused by a DDoS attack |
| WAF | Paid normally | WAF and Firewall Manager charges for protected resources included |
| Visibility | Basic | Attack diagnostics and metrics |

**When Shield Advanced is worth it:** revenue-critical public applications where an hour down costs more than the yearly subscription, regulatory requirements for DDoS response, or a history of being targeted. For a typical internal or low-profile app, Shield Standard plus CloudFront plus WAF rate rules is enough.

DDoS-resilient architecture matters more than any subscription: put CloudFront and Route 53 in front (huge edge capacity), keep origins private, autoscale, and keep static content cached.

### 1.8 AWS Network Firewall

A managed, highly available network firewall you insert into the VPC routing path. It filters **any protocol**, inbound, outbound and east-west.

**Two engines:**

| Engine | Works like | Rules | Actions |
|---|---|---|---|
| **Stateless** | NACL, evaluated first, per packet, by priority | 5-tuple matches | `aws:pass`, `aws:drop`, `aws:forward_to_sfe` (send to the stateful engine) |
| **Stateful** | Suricata-compatible IPS, tracks flows | 5-tuple "standard" rules, **domain lists** (TLS SNI and HTTP Host), full **Suricata** rule syntax, AWS managed threat signature groups | pass, drop, reject, alert |

Most designs set the stateless default action to `aws:forward_to_sfe` and do all real work in the stateful engine. Stateful **rule order** is either *strict order* (priority-based, recommended, with a default drop/alert) or *action order* (pass rules first, then drop, then alert).

**Domain filtering** is the killer feature for egress: "instances in this VPC may reach only `.amazonaws.com`, `github.com` and `api.stripe.com`". A compromised server cannot download tooling or exfiltrate to an arbitrary host. Because it uses SNI/Host without decrypting, a determined attacker can spoof SNI; Network Firewall supports TLS inspection (decryption with your certificate) when you need more, at the cost of complexity and latency.

**Deployment model:**

```
              Internet
                 │
               [IGW] ── ingress route table (edge association):
                 │        app subnet CIDR → firewall endpoint
                 ▼
     ┌─ firewall subnet (per AZ, dedicated) ─┐
     │   Network Firewall endpoint (vpce-…)   │   route table: 0.0.0.0/0 → IGW
     └────────────────┬──────────────────────┘
                      ▼
     ┌─ public subnet (ALB / NAT GW) ─────────┐   route table: 0.0.0.0/0 → firewall endpoint
     └────────────────────────────────────────┘
```

- One **dedicated firewall subnet per AZ**; routing must be **symmetric** per AZ, or stateful inspection sees half a flow and drops it.
- **Distributed model:** a firewall in each VPC. Simple, more endpoints to pay for.
- **Centralized model:** an inspection VPC behind a Transit Gateway (Senior chapter 04) with appliance mode enabled; all VPCs route through it. Fewer endpoints, more routing complexity.
- **Cost:** per endpoint per hour per AZ plus per GB processed (check current pricing; an endpoint left running for a month costs hundreds of dollars). NAT gateway processing charges can be waived for traffic that first passes through a firewall endpoint in the same VPC (check current terms).

**When NOT to use it:** if you only serve HTTP behind an ALB and have no egress control requirement, WAF plus security groups is cheaper and simpler. Route 53 Resolver **DNS Firewall** is a cheaper partial alternative for egress domain filtering (it blocks DNS resolution, not direct-IP connections).

### 1.9 AWS Firewall Manager

Firewall Manager centrally applies security policies across an AWS Organization: WAF web ACLs, Shield Advanced protections, security group policies (common groups, audit for overly permissive rules), Network Firewall deployments, Route 53 DNS Firewall associations, and third-party firewalls. New accounts and new resources that match a policy's scope (for example all ALBs tagged `public=true`) are protected automatically.

Prerequisites: AWS Organizations, a Firewall Manager administrator account, and AWS Config enabled in the member accounts. Use it as soon as you have more than a handful of accounts; per-account hand-made web ACLs always drift.

### 1.10 Failure modes and trade-offs

| Failure | Cause | Prevention |
|---|---|---|
| Legitimate users blocked after a deploy | New managed group deployed straight to Block | Count mode first; alarms on BlockedRequests |
| WAF bypassed entirely | ALB reachable directly while WAF is on CloudFront | Restrict ALB SG to the CloudFront prefix list; secret origin header |
| Rate rule throttles all users | Many users behind one corporate NAT, or keyed on the CDN IP | Use forwarded IP or a custom key; scope down to sensitive paths |
| Network Firewall drops random flows | Asymmetric routing across AZs | One endpoint per AZ, AZ-matched route tables |
| Surprise NFW bill | Endpoints in every AZ of every lab VPC | Centralize, delete test firewalls |
| False sense of safety | "We have WAF" | WAF does not fix broken authorization or business-logic bugs |

---

## 2. Real-world scenario

### "Tixora" and the ticket-drop bot storm

**The company:** Tixora sells concert tickets. Its checkout runs on ECS behind an ALB, with CloudFront for static assets only.

**The problem:**

- During a popular on-sale, traffic went from 3,000 to 450,000 requests per minute in 90 seconds. Roughly 80% were bots hitting `/api/reserve` from about 6,000 IPs.
- Credential-stuffing on `/login`: 1.2 million attempts in a day, 0.4% successful (4,800 compromised accounts).
- A pentest found the app servers could reach any internet host; a test payload downloaded a miner from a paste site.
- The ALB was directly reachable, so even adding WAF to CloudFront would be bypassable.

**The solution:**

| Problem | Control | Detail |
|---|---|---|
| Edge absorption | CloudFront in front of **all** paths, web ACL at scope `CLOUDFRONT` | ALB SG allows only the CloudFront managed prefix list |
| Reserve-endpoint bots | Bot Control (targeted) + `Challenge` action on `/api/reserve` | Silent browser challenge; scripts fail |
| Per-client fairness | Rate-based rule keyed on session cookie, scope-down to `/api/reserve`, 30 per minute | Humans never hit it |
| Credential stuffing | ATP managed group on `/login` + rate rule 20 per 5 minutes per IP | Leaked-credential checks |
| Known attackers | IP reputation and known-bad-inputs groups | Rolled out in Count for 7 days first |
| Egress | Network Firewall, strict order, domain allow-list of 11 domains | Default drop; alerts to CloudWatch Logs |
| DDoS risk on on-sale days | Shield Advanced on CloudFront and Route 53 | SRT proactive engagement, cost protection |

**Outcome:** the next on-sale peaked at 520,000 requests per minute at the edge, but only 41,000 reached the ALB. ECS scaled from 20 to 34 tasks instead of 140. Compromised accounts dropped from 4,800 a day to under 10. The pentest payload download was blocked and alerted.

**Lesson:** put the HTTP controls as close to the attacker as possible, make sure they cannot be bypassed, and treat egress as an attack surface too.

---

## 3. Commands

### 3.1 Discover managed rule groups

```bash
aws wafv2 list-available-managed-rule-groups --scope REGIONAL \
  --query "ManagedRuleGroups[].[VendorName,Name]" --output table

aws wafv2 describe-managed-rule-group --scope REGIONAL \
  --vendor-name AWS --name AWSManagedRulesCommonRuleSet \
  --query "{Capacity:Capacity,Rules:Rules[].Name}"
```

- `--scope REGIONAL` for ALB/API Gateway; `CLOUDFRONT` (with `--region us-east-1`) for CloudFront.
- `describe-managed-rule-group` shows each rule's name (needed for overrides) and the WCU cost.

### 3.2 IP set

```bash
aws wafv2 create-ip-set --name lab12-office --scope REGIONAL \
  --ip-address-version IPV4 --addresses 198.51.100.10/32
```

Returns `Summary.ARN`, `Id` and `LockToken`.

### 3.3 Web ACL with managed, rate-based and custom rules

`rules.json`:

```json
[
  {
    "Name": "aws-common", "Priority": 10,
    "Statement": {"ManagedRuleGroupStatement": {"VendorName": "AWS", "Name": "AWSManagedRulesCommonRuleSet",
      "RuleActionOverrides": [{"Name": "SizeRestrictions_BODY", "ActionToUse": {"Count": {}}}]}},
    "OverrideAction": {"Count": {}},
    "VisibilityConfig": {"SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "aws-common"}
  },
  {
    "Name": "aws-ip-reputation", "Priority": 20,
    "Statement": {"ManagedRuleGroupStatement": {"VendorName": "AWS", "Name": "AWSManagedRulesAmazonIpReputationList"}},
    "OverrideAction": {"None": {}},
    "VisibilityConfig": {"SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "aws-iprep"}
  },
  {
    "Name": "rate-per-ip", "Priority": 30, "Action": {"Block": {}},
    "Statement": {"RateBasedStatement": {"Limit": 100, "EvaluationWindowSec": 60, "AggregateKeyType": "IP"}},
    "VisibilityConfig": {"SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "rate-per-ip"}
  },
  {
    "Name": "block-admin", "Priority": 40, "Action": {"Block": {}},
    "Statement": {"ByteMatchStatement": {"FieldToMatch": {"UriPath": {}}, "PositionalConstraint": "STARTS_WITH",
      "SearchString": "/admin", "TextTransformations": [{"Priority": 0, "Type": "URL_DECODE"}, {"Priority": 1, "Type": "LOWERCASE"}]}},
    "VisibilityConfig": {"SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "block-admin"}
  }
]
```

- Managed groups use `OverrideAction` (`Count` = observe only, `None` = enforce). Your own rules use `Action`.
- `RuleActionOverrides` turns a single rule inside a group to Count.
- If your account rejects the rate `Limit` or `EvaluationWindowSec`, check the current minimums in the WAF docs.

```bash
aws wafv2 create-web-acl --name lab12-acl --scope REGIONAL \
  --default-action Allow={} \
  --rules file://rules.json \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=lab12-acl
```

- `--default-action Allow={}`: allow requests that no rule blocks (the usual choice for public sites). Use `Block={}` for allow-list designs.
- Returns `Summary.ARN`, `Summary.Id` and `Summary.LockToken`.

```bash
aws wafv2 check-capacity --scope REGIONAL --rules file://rules.json   # WCU this rule set needs
```

### 3.4 Associate, update, inspect

```bash
aws wafv2 associate-web-acl --web-acl-arn $ACL_ARN --resource-arn $ALB_ARN
aws wafv2 get-web-acl-for-resource --resource-arn $ALB_ARN --query WebACL.Name
```

For an API Gateway REST API stage the resource ARN looks like `arn:aws:apigateway:us-east-1::/restapis/<api-id>/stages/<stage>`.

```bash
TOKEN=$(aws wafv2 get-web-acl --name lab12-acl --scope REGIONAL --id $ACL_ID --query LockToken --output text)
aws wafv2 update-web-acl --name lab12-acl --scope REGIONAL --id $ACL_ID --lock-token $TOKEN \
  --default-action Allow={} --rules file://rules.json \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=lab12-acl
```

- **Optimistic locking:** every update needs the current `LockToken`. If someone else changed the ACL, you get `WAFOptimisticLockException`; fetch the token again.
- `update-web-acl` replaces the whole rule list; always send the full file.

```bash
aws wafv2 get-sampled-requests --web-acl-arn $ACL_ARN --rule-metric-name block-admin \
  --scope REGIONAL --max-items 50 \
  --time-window StartTime=$(date -u -d '-1 hour' +%s),EndTime=$(date -u +%s)
```

- Returns up to a sample of matching requests from the last three hours, with headers and action.

### 3.5 Logging

```bash
aws logs create-log-group --log-group-name aws-waf-logs-lab12
aws wafv2 put-logging-configuration --logging-configuration \
  ResourceArn=$ACL_ARN,LogDestinationConfigs=arn:aws:logs:us-east-1:$ACCOUNT_ID:log-group:aws-waf-logs-lab12
```

- The log group name prefix `aws-waf-logs-` is mandatory.

Query blocked requests with Logs Insights:

```
fields @timestamp, httpRequest.clientIp, httpRequest.uri, terminatingRuleId, action
| filter action = "BLOCK"
| stats count() by terminatingRuleId, httpRequest.clientIp
| sort count() desc
```

### 3.6 Shield (read-only)

```bash
aws shield describe-subscription          # errors with ResourceNotFoundException if no Advanced subscription
aws shield list-protections               # resources under Shield Advanced
```

**Do not run `aws shield create-subscription` in a lab account.** It starts a one-year commitment billed monthly.

### 3.7 Network Firewall

```bash
aws network-firewall create-rule-group --rule-group-name lab12-egress-domains \
  --type STATEFUL --capacity 100 \
  --rule-group '{"RulesSource":{"RulesSourceList":{
      "Targets":[".amazonaws.com","github.com"],
      "TargetTypes":["TLS_SNI","HTTP_HOST"],
      "GeneratedRulesType":"ALLOWLIST"}}}'
```

- `--capacity`: maximum rules the group can hold; fixed at creation.
- `Targets` starting with a dot match all subdomains.
- `ALLOWLIST`: generated rules allow these domains and drop other HTTP/TLS traffic.

```bash
aws network-firewall create-firewall-policy --firewall-policy-name lab12-policy \
  --firewall-policy '{
    "StatelessDefaultActions":["aws:forward_to_sfe"],
    "StatelessFragmentDefaultActions":["aws:forward_to_sfe"],
    "StatefulRuleGroupReferences":[{"ResourceArn":"<rule-group-arn>"}]}'

aws network-firewall create-firewall --firewall-name lab12-fw \
  --firewall-policy-arn <policy-arn> --vpc-id vpc-0abc \
  --subnet-mappings SubnetId=subnet-0fw1a SubnetId=subnet-0fw1b

aws network-firewall describe-firewall --firewall-name lab12-fw \
  --query "FirewallStatus.SyncStates"          # contains the endpoint ID per AZ
```

Then point routes at the endpoint, per AZ:

```bash
aws ec2 create-route --route-table-id rtb-app-a \
  --destination-cidr-block 0.0.0.0/0 --vpc-endpoint-id vpce-0fwa
```

Logging: `aws network-firewall update-logging-configuration` sends `FLOW` and `ALERT` logs to CloudWatch Logs, S3 or Firehose.

### 3.8 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws wafv2 list-available-managed-rule-groups` / `describe-managed-rule-group` | Explore managed rules and their WCU |
| `aws wafv2 create-ip-set` / `create-regex-pattern-set` | Reusable match lists |
| `aws wafv2 create-web-acl` / `update-web-acl` / `get-web-acl` / `delete-web-acl` | Web ACL lifecycle (lock tokens) |
| `aws wafv2 check-capacity` | WCU required by a rule list |
| `aws wafv2 associate-web-acl` / `disassociate-web-acl` / `get-web-acl-for-resource` | Attach to ALB, API Gateway, etc. |
| `aws wafv2 put-logging-configuration` / `get-sampled-requests` | Logs and samples |
| `aws shield describe-subscription` / `list-protections` | Shield Advanced status (read-only) |
| `aws network-firewall create-rule-group` / `create-firewall-policy` / `create-firewall` | Network Firewall |
| `aws ec2 create-route --vpc-endpoint-id` | Insert the firewall into routing |

---

## 4. Hands-on lab

**Goal:** put a WAF web ACL in front of an ALB and watch managed, rate-based and custom rules work.

**Cost:** an ALB bills per hour plus LCUs (a few cents for this lab). WAF bills per web ACL per month and per rule (prorated) plus per million requests. Network Firewall is **not** part of this lab because an endpoint is expensive per hour; read section 3.7 instead. Do section 5 the same day.

1. **Variables and networking (default VPC).**

   ```bash
   export AWS_REGION=us-east-1
   ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
   VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query "Vpcs[0].VpcId" --output text)
   SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC Name=default-for-az,Values=true \
     --query "Subnets[0:2].SubnetId" --output text)
   SG=$(aws ec2 create-security-group --group-name lab12-alb --description "lab12 alb" --vpc-id $VPC \
     --query GroupId --output text)
   aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 80 --cidr 0.0.0.0/0
   ```

2. **An ALB with no servers.** A fixed-response listener is enough to test WAF.

   ```bash
   ALB_ARN=$(aws elbv2 create-load-balancer --name lab12-alb --subnets $SUBNETS --security-groups $SG \
     --query "LoadBalancers[0].LoadBalancerArn" --output text)
   aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
     --default-actions 'Type=fixed-response,FixedResponseConfig={StatusCode=200,ContentType=text/plain,MessageBody=hello}'
   DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN \
     --query "LoadBalancers[0].DNSName" --output text)
   sleep 90; curl -s http://$DNS/            # hello
   ```

3. **Create the web ACL** from section 3.3 and capture identifiers:

   ```bash
   read ACL_ARN ACL_ID <<< $(aws wafv2 create-web-acl --name lab12-acl --scope REGIONAL \
     --default-action Allow={} --rules file://rules.json \
     --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=lab12-acl \
     --query "[Summary.ARN,Summary.Id]" --output text)
   ```

4. **Associate it** with the ALB (section 3.4) and enable logging (section 3.5). Association takes up to a minute.
5. **Test the custom rule.**

   ```bash
   curl -s -o /dev/null -w "%{http_code}\n" http://$DNS/            # 200
   curl -s -o /dev/null -w "%{http_code}\n" http://$DNS/admin       # 403
   curl -s -o /dev/null -w "%{http_code}\n" http://$DNS/%41DMIN     # 403 thanks to URL_DECODE + LOWERCASE
   ```

6. **Test the Count-mode managed group.**

   ```bash
   curl -s -o /dev/null -w "%{http_code}\n" "http://$DNS/?q=<script>alert(1)</script>"   # 200: counted, not blocked
   ```

   After a few minutes, `get-sampled-requests` with `--rule-metric-name aws-common` shows it with action `COUNT`.
7. **Promote the group to enforce.** Change `"OverrideAction": {"Count": {}}` to `"OverrideAction": {"None": {}}` for `aws-common`, run the `update-web-acl` commands from section 3.4, and repeat the XSS request: now `403`.
8. **Trigger the rate rule.**

   ```bash
   for i in $(seq 1 400); do curl -s -o /dev/null -w "%{http_code}\n" http://$DNS/; done | sort | uniq -c
   ```

   Run it twice within a minute or two. Rate rules react with a short delay; you should start seeing `403`s. Wait a few minutes and the IP is released automatically.
9. **Read the logs** with the Logs Insights query in section 3.5 on `aws-waf-logs-lab12`. Which rule terminated each request?
10. **Metrics.** In CloudWatch, open namespace `AWS/WAFV2` and graph `BlockedRequests` for rules `block-admin` and `rate-per-ip`.

## 5. Cleanup

Order: logging and association first, then the web ACL, then the ALB, then the security group.

```bash
aws wafv2 delete-logging-configuration --resource-arn $ACL_ARN
aws wafv2 disassociate-web-acl --resource-arn $ALB_ARN
TOKEN=$(aws wafv2 get-web-acl --name lab12-acl --scope REGIONAL --id $ACL_ID --query LockToken --output text)
aws wafv2 delete-web-acl --name lab12-acl --scope REGIONAL --id $ACL_ID --lock-token $TOKEN

IPSET_ID=$(aws wafv2 list-ip-sets --scope REGIONAL --query "IPSets[?Name=='lab12-office'].Id" --output text)
if [ -n "$IPSET_ID" ]; then
  T=$(aws wafv2 get-ip-set --name lab12-office --scope REGIONAL --id $IPSET_ID --query LockToken --output text)
  aws wafv2 delete-ip-set --name lab12-office --scope REGIONAL --id $IPSET_ID --lock-token $T
fi

aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN      # costs money while it exists
aws elbv2 wait load-balancers-deleted --load-balancer-arns $ALB_ARN
sleep 30
aws ec2 delete-security-group --group-id $SG
aws logs delete-log-group --log-group-name aws-waf-logs-lab12
```

If you built a Network Firewall from section 3.7, remove routes pointing at its endpoints, then `aws network-firewall delete-firewall --firewall-name lab12-fw`, wait until it is gone, then `delete-firewall-policy` and `delete-rule-group`. **A forgotten firewall endpoint is one of the most expensive lab leftovers in this course.**

## 6. Common mistakes

- **Deploying managed rule groups straight to Block.** Use Count for a week, then enforce.
- **Creating a CloudFront web ACL outside `us-east-1`.** CloudFront scope only exists there.
- **WAF on CloudFront but the ALB open to the world.** Attackers go straight to the origin.
- **Rate limiting by IP behind a proxy or CDN** without using the forwarded IP or a custom key: you throttle the proxy.
- **Forgetting text transformations.** Encoded or upper-case paths bypass byte matches.
- **Logging `Authorization` headers.** Use redacted fields.
- **Expecting a NACL to do what WAF does.** NACLs cannot see URLs.
- **Asymmetric routing with Network Firewall.** Each AZ needs its own endpoint and matching routes.
- **Buying Shield Advanced for a hobby project**, or never testing your DDoS runbook when you do have it.

## 7. Review questions

1. Which layer would you use to (a) allow only the ALB to reach app port 8080, (b) block SQL injection in query strings, (c) allow egress only to three SaaS domains, (d) block a /24 at the subnet edge?
2. Why must a CloudFront web ACL be created in `us-east-1` with scope `CLOUDFRONT`?
3. What is the difference between `OverrideAction` and `Action` in a web ACL rule?
4. *Scenario:* your login page receives 200,000 attempts per hour from 5,000 IPs, 40 attempts each, while normal users try fewer than 5 times. Design WAF rules that stop this without hurting the home page.
5. *Scenario:* the CEO asks whether to buy Shield Advanced for an internal HR portal reachable only over VPN. What do you answer and why?
6. Network Firewall stateful inspection drops some flows randomly in a two-AZ VPC. What is the likely cause?
7. *Scenario:* 60 accounts each have hand-built web ACLs, and new accounts launch public ALBs without any. Which service fixes this, and what does it require?
8. Why are WAF updates performed with a lock token?

<details>
<summary>Answers</summary>

1. (a) Security group referencing the ALB's security group. (b) WAF (SQLi managed group or `SqliMatchStatement`). (c) Network Firewall with a stateful domain allow-list (or DNS Firewall as a cheaper partial control). (d) Network ACL deny rule.
2. CloudFront is a global service whose control plane lives in `us-east-1`; WAF resources for it are global-scope resources managed there.
3. `OverrideAction` applies to rule-group references (`None` keeps the group's actions, `Count` makes the whole group observe-only). `Action` applies to your own rules (Allow, Block, Count, CAPTCHA, Challenge).
4. A rate-based rule with a scope-down statement matching `POST /login`, for example limit 20 per 5 minutes per IP, action Block or CAPTCHA; plus the IP reputation group and (optionally) the ATP managed group on the login path. The home page is not in the scope-down so it is unaffected.
5. No. Shield Advanced protects internet-facing CloudFront, Route 53, Global Accelerator, ELB and Elastic IP resources from DDoS. A VPN-only portal has no public DDoS surface; Shield Standard is already on, and the cost and one-year commitment cannot be justified.
6. Asymmetric routing: traffic from one AZ returns through the other AZ's endpoint (or bypasses the firewall), so the stateful engine sees only half the flow. Use one endpoint per AZ with AZ-matched route tables, including the IGW ingress route table.
7. AWS Firewall Manager with a WAF policy scoped by resource type and tag. It needs AWS Organizations, a Firewall Manager administrator account and AWS Config enabled in member accounts.
8. Optimistic concurrency: two people editing the same ACL cannot silently overwrite each other; an update with a stale token is rejected.

</details>

## Key takeaways

- Layer controls: Shield and CloudFront at the edge, WAF for HTTP, Network Firewall for any-protocol and egress, NACLs for coarse subnet rules, security groups for least-privilege reachability.
- WAF web ACLs combine managed groups, rate-based rules and custom rules; roll out in Count mode and enforce with evidence.
- Attach WAF as close to the attacker as possible and make the origin unreachable any other way.
- Shield Standard is free and automatic; Shield Advanced buys tailored detection, the SRT and cost protection for high-value public apps.
- Network Firewall needs dedicated subnets and symmetric per-AZ routing, and it is expensive to leave running.
- Firewall Manager turns these controls into Organization-wide policy.

**Previous:** [Chapter 11 · Threat Detection: GuardDuty, Security Hub, Inspector, Config](11-threat-detection.md) · **Next:** [Chapter 13 · Observability: Tracing and Structured Logging](13-observability-tracing-and-logging.md)
