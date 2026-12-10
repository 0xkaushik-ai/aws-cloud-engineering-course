# Chapter 05 · Route 53 and DNS Routing

> **Level:** Associate · **Time:** ~3 hours · **Prerequisites:** [Foundation 06 · Networking Basics](../01-Foundation/06-networking-basics.md), [Chapter 01 · Custom VPC Design](01-custom-vpc-design.md), [Chapter 03 · Elastic Load Balancing](03-elastic-load-balancing.md)
> **Exam relevance:** SAA-C03 Domain 2 (Resilient Architectures) and Domain 3 (High-Performing Architectures); SOA-C02 Domain 2 (Reliability and Business Continuity) and Domain 5 (Networking and Content Delivery)

## Learning objectives

By the end of this chapter you can:

- Explain how a DNS query reaches Route 53, and what delegation and name servers have to do with it.
- Create public and private hosted zones and explain split-horizon DNS.
- Choose the right record type, and explain when an alias record beats a CNAME.
- Pick a TTL and predict how it affects change propagation and failover speed.
- Choose between the simple, weighted, latency, failover, geolocation, geoproximity, IP-based and multivalue routing policies.
- Create health checks (endpoint, calculated and CloudWatch alarm-based) and attach them to records.
- Register a domain, or point an existing one at Route 53.
- Build DNS-based active-passive failover and test it.

---

## 1. Theory

Your ALB has a name like `assoc03-alb-1234567890.us-east-1.elb.amazonaws.com`. Nobody types that. **Amazon Route 53** maps names people use (`www.example.com`) to the resources that serve them, and, more importantly for this level, decides **which** resource to return based on health, location, latency and weights. DNS is the first step of every request, so it is also your first lever for high availability and multi-region design.

### 1.1 Route 53's three jobs

| Job | What it does | Section |
|---|---|---|
| **Domain registration** | Buy and renew domain names (`.com`, `.io`, many more) | 1.10 |
| **Authoritative DNS** | Answer queries for your domains from hosted zones, with routing policies | 1.2-1.8 |
| **Health checking** | Probe endpoints and feed results into DNS answers | 1.9 |

The name comes from TCP/UDP port 53, which DNS uses. Route 53 has a **100% availability SLA**, a rarity among AWS services.

### 1.2 How a query reaches Route 53

```
 Browser ──► OS stub resolver ──► Recursive resolver (ISP, 8.8.8.8, or the VPC resolver)
                                       │ 1. "www.example.com?" → root servers: "ask .com"
                                       │ 2. → .com TLD servers: "ask ns-123.awsdns-15.com"   ← delegation
                                       │ 3. → Route 53 name server: "www = 203.0.113.10, TTL 60"
                                       ▼
                                  caches the answer for TTL seconds, returns it to the browser
```

**Delegation** is step 2: the `.com` registry holds **NS records** for `example.com` pointing at four Route 53 name servers. You set those at your **registrar**. If the registrar's NS records don't match your hosted zone's name servers, Route 53 is never asked, whatever you configure.

### 1.3 Hosted zones

A **hosted zone** is a container for the records of one domain (and its subdomains).

| | Public hosted zone | Private hosted zone |
|---|---|---|
| Answers queries from | The internet | Only the VPCs you associate it with |
| Name servers | Four Route 53 servers (a **delegation set**) | None needed; the VPC resolver (base + 2) answers |
| Typical names | `example.com` | `corp.internal`, `db.prod.internal`, or even `example.com` |
| VPC requirements | n/a | `enableDnsSupport` **and** `enableDnsHostnames` on each VPC |
| Cross-account | n/a | Associate VPCs in other accounts (authorize, then associate) |

Every new zone gets an **SOA** record and an **NS** record automatically. Don't delete them.

**Split-horizon DNS:** create a public and a private zone with the **same name**. Inside the associated VPCs, the private zone wins: `api.example.com` resolves to an internal ALB; outside, to the public one. If the private zone has no record for a name, the VPC resolver does **not** fall back to the public zone; that name simply doesn't resolve inside the VPC. Copy any record you need in both.

**Subdomain delegation:** a team can own `dev.example.com` in its own hosted zone (even in another account). In the parent zone, create an NS record for `dev` pointing at the child zone's four name servers.

### 1.4 Record types

| Type | Maps a name to | Example |
|---|---|---|
| **A** | An IPv4 address | `www → 203.0.113.10` |
| **AAAA** | An IPv6 address | `www → 2001:db8::10` |
| **CNAME** | Another name | `blog → myblog.hosting.example.net` |
| **MX** | Mail servers, with priority | `10 inbound-smtp.us-east-1.amazonaws.com` |
| **TXT** | Arbitrary text | SPF, DKIM, domain-ownership verification |
| **NS** | The name servers for a zone or subdomain | Delegation |
| **SOA** | Zone metadata (primary server, serial, negative-caching TTL) | Created automatically |
| **CAA** | Which certificate authorities may issue certificates for the domain | `0 issue "amazon.com"` |
| **SRV** | Service host and port | `_sip._tcp` |
| **PTR** | Reverse lookup, IP to name | Reverse zones |

Route 53 also supports newer types such as HTTPS, SVCB, DS (for DNSSEC) and others; check the documentation for the current list.

### 1.5 Alias records

An **alias record** is a Route 53 extension: an A or AAAA (or other type) record whose value is **an AWS resource**, resolved by Route 53 internally.

| | CNAME | Alias |
|---|---|---|
| At the zone apex (`example.com` itself) | **Not allowed** (DNS standard forbids it) | **Allowed** |
| Points at | Any DNS name | ELB, CloudFront, API Gateway, S3 website endpoint, Elastic Beanstalk, VPC interface endpoint, Global Accelerator, another record in the same zone |
| Query charge | Charged as a normal query | **Free** when the target is an AWS resource |
| TTL | You set it | Taken from the target (e.g. 60 seconds for ELB); you can't set it |
| Extra lookup for clients | Yes (two resolutions) | No: Route 53 returns the target's IPs directly |
| Health | Needs a separate health check | `EvaluateTargetHealth` uses the target's own health (e.g. ALB with no healthy targets) |
| Follows target IP changes | Yes (via the target name) | Yes, automatically |

**Rule: for anything on AWS, use an alias.** Use CNAME only for names outside AWS, and never at the apex. You can't create an alias to an EC2 instance; give it an Elastic IP and an A record, or better, put it behind a load balancer.

### 1.6 TTL and caching

The **TTL** (time to live) is how long resolvers and clients may cache an answer.

| TTL | Effect | Use for |
|---|---|---|
| 86400 (1 day) | Few queries, low cost; changes take up to a day to be seen | Rarely changing records (MX, NS) |
| 300 (5 min) | Balanced | Most records |
| 60 or less | Changes and failover seen within about a minute; more queries, more cost | Records with health-checked failover |

- **Lower the TTL well before a migration.** If the current TTL is 86400, lower it to 60 at least a day before you change the record, or some clients will keep the old answer for a day.
- **Resolvers and clients don't always obey.** Some resolvers enforce a minimum, and some applications (older JVMs, some HTTP client libraries) cache DNS indefinitely unless configured. DNS failover is never instant.
- **Negative caching:** a "name doesn't exist" (NXDOMAIN) answer is cached for the SOA's negative TTL, so querying a record before you create it can delay its appearance.

### 1.7 Routing policies

Every record has a routing policy. All records sharing a name and type within one policy need a unique **set identifier** (except simple).

| Policy | Returns | Health checks | Typical use |
|---|---|---|---|
| **Simple** | All values in the record, in random order | No | One resource, or "good enough" spreading |
| **Weighted** | One record, chosen in proportion to weights (0-255) | Yes | Canary releases, A/B tests, gradual migrations |
| **Latency** | The record in the AWS region with the lowest latency to the resolver | Yes | Multi-region apps for global users |
| **Failover** | Primary while healthy, else secondary | **Required on primary** | Active-passive DR |
| **Geolocation** | Record matching the user's continent, country or US state; a **default** catches the rest | Yes | Legal/content restrictions, language sites |
| **Geoproximity** | Nearest location by geography, adjustable with a **bias** (-99 to +99) | Yes | Shifting load between regions by distance |
| **IP-based** | Record matching the client's IP range (CIDR collections you define) | Yes | Routing specific ISPs or networks to specific endpoints |
| **Multivalue answer** | Up to eight healthy records, randomly chosen | Yes | Client-side load spreading with health filtering (not a load balancer) |

**Weighted.** Each record's share is `weight / sum of weights`. With `blue=80`, `green=20`, 20% of DNS answers return green. A weight of 0 takes a record out of rotation; if all weights are 0, all are returned equally.

**Latency.** Based on AWS's measurements between the resolver's network and AWS regions, not geography. A user in Ireland usually gets `eu-west-1`, but could get `us-east-1` if that's measurably faster.

**Geolocation vs geoproximity vs latency.** Geolocation answers "**where is the user?**" (strict boundaries, good for compliance: "German users must hit the EU stack"). Always add a default record, or users in unmatched locations get no answer. Geoproximity answers "**which resource is nearest**", with a bias to expand or shrink a region's catchment. Latency answers "**which is fastest?**", usually best for performance.

**Failover** in detail:

```
 www.example.com  Failover PRIMARY   → ALB us-east-1    (health check / evaluate target health)
 www.example.com  Failover SECONDARY → S3 static "we'll be back" site, or ALB us-west-2

 Primary healthy   → answer primary
 Primary unhealthy → answer secondary
 Both unhealthy    → answer primary (Route 53 fails open)
```

**Combining policies.** Records can alias to other records in the same zone, building trees. Example: latency records for `us-east-1` and `us-west-2`, each aliasing to a failover pair or weighted set within that region. Route 53 **Traffic Flow** gives a visual editor for such trees (at extra cost per policy record).

**Multivalue vs simple with several values:** both return several IPs, but multivalue drops unhealthy ones. Neither replaces a load balancer.

### 1.8 Private DNS inside VPCs

The VPC resolver (Route 53 Resolver at VPC base + 2) answers in this order: private hosted zones associated with the VPC, VPC-specific names (`ip-10-20-1-5.ec2.internal`), interface endpoint private DNS, then public DNS. **Resolver endpoints** (inbound, so on-premises can query VPC names; outbound with forwarding rules, so VPCs can query on-premises DNS) and **DNS Firewall** are covered in Senior chapter 04.

### 1.9 Health checks

Route 53 health checkers run in several AWS locations around the world and probe your endpoint independently.

| Type | Checks | Use for |
|---|---|---|
| **Endpoint** | HTTP, HTTPS or TCP to an IP or domain name, optional path, optional **string match** in the response body | Public websites and APIs |
| **Calculated** | Combines other health checks: healthy if at least N of M children are healthy (AND, OR, threshold) | "Healthy if 2 of 3 regions' checks pass" |
| **CloudWatch alarm** | Healthy while a CloudWatch alarm is `OK` | **Private resources** (health checkers can't reach private IPs), or business metrics like error rate |

Key behaviors:

- **Interval:** 30 seconds (standard) or 10 seconds (fast, extra charge). **Failure threshold:** consecutive failures before a checker marks it unhealthy (1-10, default 3).
- An endpoint is considered **healthy if more than about 18% of checkers** report healthy (check current documentation), so a single checker location's network issue doesn't fail you over.
- HTTP/HTTPS: a 2xx or 3xx status within the timeout is success. **String matching** looks for your string in the first 5,120 bytes of the body.
- **Your firewall must allow the health checkers.** Their IP ranges are published in AWS's `ip-ranges.json` under the `ROUTE53_HEALTHCHECKS` service.
- **`Inverted`** flips the result; useful for testing failover without breaking anything.
- Health checks can send **CloudWatch metrics and alarms** (in us-east-1), so you can be paged when an endpoint goes down.
- For alias records to ELB, **`EvaluateTargetHealth: true`** makes Route 53 treat the alias as unhealthy when the load balancer has no healthy targets in any enabled AZ. You often don't need a separate health check.

**Time to fail over** ≈ `interval × failure threshold` + TTL + resolver/client caching. With 30 s × 3 and TTL 60: roughly 2.5 minutes in the best case. With 10 s × 2 and TTL 30: under a minute.

### 1.10 Domain registration

- Register through Route 53 (console or `route53domains` API, which lives in **us-east-1**). Route 53 creates a hosted zone and sets the registrar's NS records to match automatically.
- Domains are paid **yearly** (price depends on the TLD) and auto-renew by default. Registration is not refundable.
- Enable **transfer lock** and **privacy protection** (hides your contact details in WHOIS where the TLD allows).
- **Using a domain registered elsewhere:** create a public hosted zone in Route 53, then set the four NS values at your current registrar. You can also transfer the registration to Route 53, which is separate from moving DNS hosting.
- **The classic trap:** you delete and recreate a hosted zone. The new zone gets **different** name servers, but the registrar still points at the old ones, so the domain stops resolving. Update the registrar's NS records whenever you recreate a zone.
- **DNSSEC signing** is supported for public hosted zones (with a KMS key in us-east-1); know it exists.

### 1.11 Pricing model

You pay per hosted zone per month, per million queries (alias queries to AWS resources are free; latency, geo and IP-based queries cost more than simple ones), per health check per month (more for non-AWS endpoints and optional features such as fast interval and string matching), and per domain per year. **Check current values** on the Route 53 pricing page. A deleted hosted zone is billed for the month unless it is deleted within a short grace period after creation (12 hours at the time of writing).

---

## 2. Real-world scenario

### "Northwind Freight" and the 47-minute DNS outage

**The company:** Northwind Freight runs a shipment-tracking platform for customers in North America and Europe, deployed in us-east-1 with a warm standby in us-west-2 (database replicated, app servers scaled down).

**The problems:**

- DNS was hosted at the domain registrar. When us-east-1 had an incident, an engineer had to log in and change the A record by hand. Because the TTL was 3,600 seconds, customers kept hitting the broken region for up to an hour after the change. Total customer impact: 47 minutes.
- The apex `northwindfreight.com` couldn't point at the ALB (the registrar didn't support CNAME at the apex), so a tiny EC2 instance ran a redirect to `www`: a single point of failure.
- European customers had 180 ms extra latency, and a new contract required EU customer traffic to be served from an EU region.
- Internal services used hard-coded private IPs that broke every time an instance was replaced.

**The solution:**

| Problem | Decision |
|---|---|
| Manual failover | Route 53 public hosted zone; **failover** records: primary alias to the us-east-1 ALB, secondary alias to the us-west-2 ALB, both with `EvaluateTargetHealth`, plus an HTTPS health check on `/health` with string match `"status":"ok"` |
| Slow propagation | Alias records (TTL 60 from ELB); health check interval 10 s, threshold 3 |
| Apex can't point at the ALB | Alias A record at `northwindfreight.com`; redirect instance decommissioned |
| EU latency and data residency | New eu-central-1 stack; **geolocation** records: Europe continent → EU stack, default → the North America failover pair (an alias to the failover records) |
| Hard-coded internal IPs | Private hosted zone `nw.internal` associated with all VPCs; `db.nw.internal` is an alias to the RDS endpoint name, `orders.nw.internal` an alias to an internal ALB |
| Visibility | CloudWatch alarm on the health check's `HealthCheckStatus` metric, paging on-call |

**Outcome:** in a later game day, the team stopped all targets in us-east-1. Route 53 marked the primary unhealthy about 30 seconds later, and most clients reached us-west-2 within 2 minutes, without anyone touching DNS. EU p50 latency fell from 210 ms to 35 ms.

**Lesson:** DNS is your outermost failover switch. Make it automatic with health checks, make it fast with short TTLs and alias records, and test it before you need it.

---

## 3. Commands

Route 53 is a global service; the CLI uses us-east-1 for it regardless of your region. Domain registration commands require `--region us-east-1`.

```bash
export AWS_REGION=us-east-1
ZONE_NAME=assoc05-$(aws sts get-caller-identity --query Account --output text).com
echo $ZONE_NAME
```

This builds a unique zone name you don't own. A hosted zone for it works perfectly well for learning: you query Route 53's name servers directly, because no registry delegates to them.

### 3.1 Create a public hosted zone

```bash
ZONE_ID=$(aws route53 create-hosted-zone \
  --name $ZONE_NAME \
  --caller-reference "assoc05-$(date +%s)" \
  --hosted-zone-config Comment="assoc05 lab",PrivateZone=false \
  --query HostedZone.Id --output text)
ZONE_ID=${ZONE_ID#/hostedzone/}

aws route53 get-hosted-zone --id $ZONE_ID --query "DelegationSet.NameServers" --output text
NS1=$(aws route53 get-hosted-zone --id $ZONE_ID --query "DelegationSet.NameServers[0]" --output text)
```

- `--caller-reference`: any unique string; makes the request idempotent (retrying with the same reference won't create a second zone).
- The response's `Id` looks like `/hostedzone/Z0123456789ABC`; the shell expansion strips the prefix.
- The four name servers are what you would put at the registrar.

### 3.2 Create and change records

All record changes go through `change-resource-record-sets` with a **change batch**. `simple.json`:

```json
{
  "Comment": "simple A record with two values",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.ZONE_NAME",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [ { "Value": "192.0.2.10" }, { "Value": "198.51.100.10" } ]
      }
    }
  ]
}
```

```bash
sed -i "s/ZONE_NAME/$ZONE_NAME/" simple.json
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://simple.json --query ChangeInfo.Id --output text)

aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```

- `Action`: `CREATE` (fails if it exists), `DELETE` (must match exactly), or `UPSERT` (create or replace).
- A batch is **atomic**: all changes apply or none do.
- `wait resource-record-sets-changed`: waits until the change is `INSYNC` on all Route 53 name servers (usually under a minute).

Query it straight from a Route 53 name server:

```bash
dig +short www.$ZONE_NAME @$NS1
aws route53 test-dns-answer --hosted-zone-id $ZONE_ID --record-name www.$ZONE_NAME --record-type A
```

- `dig @$NS1`: ask the authoritative server directly, skipping resolvers and caches.
- `test-dns-answer`: Route 53 simulates the answer for a public zone; add `--resolver-ip` or `--edns0-client-subnet-ip` to simulate a client location (useful for geo and latency records).

List records:

```bash
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[].{Name:Name,Type:Type,Id:SetIdentifier,TTL:TTL}" --output table
```

### 3.3 Weighted records

`weighted.json`:

```json
{
  "Changes": [
    { "Action": "UPSERT", "ResourceRecordSet": {
        "Name": "app.ZONE_NAME", "Type": "A", "SetIdentifier": "blue", "Weight": 80,
        "TTL": 60, "ResourceRecords": [ { "Value": "192.0.2.20" } ] } },
    { "Action": "UPSERT", "ResourceRecordSet": {
        "Name": "app.ZONE_NAME", "Type": "A", "SetIdentifier": "green", "Weight": 20,
        "TTL": 60, "ResourceRecords": [ { "Value": "192.0.2.21" } ] } }
  ]
}
```

- `SetIdentifier`: unique per record in the set.
- `Weight`: 0-255; share = weight / total.

### 3.4 Latency, geolocation and geoproximity fragments

Only the policy-specific fields differ. Latency:

```json
"SetIdentifier": "use1", "Region": "us-east-1"
```

Geolocation (one record per location, plus a default):

```json
"SetIdentifier": "europe",  "GeoLocation": { "ContinentCode": "EU" }
"SetIdentifier": "germany", "GeoLocation": { "CountryCode": "DE" }
"SetIdentifier": "default", "GeoLocation": { "CountryCode": "*" }
```

Geoproximity:

```json
"SetIdentifier": "use1", "GeoProximityLocation": { "AWSRegion": "us-east-1", "Bias": 25 }
```

Multivalue answer:

```json
"SetIdentifier": "web-1", "MultiValueAnswer": true, "HealthCheckId": "..."
```

Simulate a German client against geolocation records:

```bash
aws route53 test-dns-answer --hosted-zone-id $ZONE_ID --record-name geo.$ZONE_NAME \
  --record-type A --edns0-client-subnet-ip 85.214.0.1
```

### 3.5 Alias record to a load balancer

Get the ALB's DNS name and **its** hosted zone ID (a fixed ID per region for ALBs, but read it rather than hard-code it):

```bash
read ALB_DNS ALB_ZONE <<< $(aws elbv2 describe-load-balancers --names assoc03-alb \
  --query "LoadBalancers[0].[DNSName,CanonicalHostedZoneId]" --output text)
```

```json
{
  "Changes": [ { "Action": "UPSERT", "ResourceRecordSet": {
    "Name": "ZONE_NAME",
    "Type": "A",
    "AliasTarget": {
      "HostedZoneId": "ALB_ZONE",
      "DNSName": "dualstack.ALB_DNS",
      "EvaluateTargetHealth": true
    }
  } } ]
}
```

- `Name`: the zone apex itself. Allowed because this is an alias.
- No `TTL` and no `ResourceRecords`: alias records take both from the target.
- `HostedZoneId`: the **load balancer's** hosted zone, not yours.
- The `dualstack.` prefix makes the alias usable for AAAA records too, if the ALB is dual-stack.
- Replace the placeholders before submitting, as in section 3.2: `sed -i "s/ZONE_NAME/$ZONE_NAME/; s/ALB_ZONE/$ALB_ZONE/; s/ALB_DNS/$ALB_DNS/" alias.json`, then `change-resource-record-sets --change-batch file://alias.json`.

### 3.6 Health checks

`hc.json`:

```json
{
  "Type": "HTTPS",
  "FullyQualifiedDomainName": "checkip.amazonaws.com",
  "Port": 443,
  "ResourcePath": "/",
  "RequestInterval": 30,
  "FailureThreshold": 3,
  "Inverted": false
}
```

```bash
HC_ID=$(aws route53 create-health-check \
  --caller-reference "assoc05-hc-$(date +%s)" \
  --health-check-config file://hc.json \
  --query HealthCheck.Id --output text)

aws route53 change-tags-for-resource --resource-type healthcheck --resource-id $HC_ID \
  --add-tags Key=Name,Value=assoc05-primary

aws route53 get-health-check-status --health-check-id $HC_ID \
  --query "HealthCheckObservations[].{Region:Region,Status:StatusReport.Status}" --output table
```

- `Type`: `HTTP`, `HTTPS`, `HTTP_STR_MATCH`, `HTTPS_STR_MATCH` (add `SearchString`), `TCP`, `CALCULATED`, `CLOUDWATCH_METRIC`.
- `RequestInterval`: 30 or 10.
- `FailureThreshold`: 1-10.
- `get-health-check-status`: one observation per checker location.

Simulate a failure without breaking anything:

```bash
aws route53 update-health-check --health-check-id $HC_ID --inverted
aws route53 update-health-check --health-check-id $HC_ID --no-inverted
```

### 3.7 Failover records

`failover.json`:

```json
{
  "Changes": [
    { "Action": "UPSERT", "ResourceRecordSet": {
        "Name": "shop.ZONE_NAME", "Type": "A", "SetIdentifier": "primary",
        "Failover": "PRIMARY", "HealthCheckId": "HC_ID",
        "TTL": 60, "ResourceRecords": [ { "Value": "192.0.2.30" } ] } },
    { "Action": "UPSERT", "ResourceRecordSet": {
        "Name": "shop.ZONE_NAME", "Type": "A", "SetIdentifier": "secondary",
        "Failover": "SECONDARY",
        "TTL": 60, "ResourceRecords": [ { "Value": "198.51.100.30" } ] } }
  ]
}
```

- `Failover`: `PRIMARY` or `SECONDARY`.
- `HealthCheckId` on the primary is what makes failover happen. (Here the health check watches a different endpoint than the record's IP, purely so the lab has something healthy to probe. In real life, the check monitors the primary itself.)

### 3.8 Private hosted zone

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query "Vpcs[0].VpcId" --output text)

PZONE_ID=$(aws route53 create-hosted-zone \
  --name assoc05.internal \
  --vpc VPCRegion=us-east-1,VPCId=$VPC_ID \
  --caller-reference "assoc05-private-$(date +%s)" \
  --hosted-zone-config Comment="private",PrivateZone=true \
  --query HostedZone.Id --output text)
PZONE_ID=${PZONE_ID#/hostedzone/}
```

- `--vpc`: the first VPC to associate; a private zone must have at least one.
- Associate more VPCs (same account) with `aws route53 associate-vpc-with-hosted-zone --hosted-zone-id $PZONE_ID --vpc VPCRegion=us-west-2,VPCId=vpc-...`. For another account, the zone owner first runs `create-vpc-association-authorization`, then the VPC owner runs `associate-vpc-with-hosted-zone`.

### 3.9 Domain registration (read-only here; registering costs money)

```bash
aws route53domains check-domain-availability --region us-east-1 --domain-name example-assoc05-lab.com
aws route53domains list-prices --region us-east-1 --tld com
aws route53domains get-domain-suggestions --region us-east-1 \
  --domain-name freightlab.com --suggestion-count 5 --only-available
```

For a domain you already own in Route 53 Domains:

```bash
aws route53domains get-domain-detail --region us-east-1 --domain-name example.com \
  --query "{NS:Nameservers[].Name,AutoRenew:AutoRenew,Lock:StatusList}"

aws route53domains update-domain-nameservers --region us-east-1 --domain-name example.com \
  --nameservers Name=ns-1.awsdns-01.org Name=ns-2.awsdns-02.co.uk Name=ns-3.awsdns-03.com Name=ns-4.awsdns-04.net
```

Registering (`register-domain`) needs full contact details; the console is easier for a one-off purchase.

### 3.10 Command reference

| Command | Purpose |
|---|---|
| `aws route53 create-hosted-zone` | Public or private (`--vpc`) zone |
| `aws route53 get-hosted-zone` / `list-hosted-zones-by-name` | Zone details and name servers |
| `aws route53 change-resource-record-sets --change-batch` | Create, upsert, delete records (atomic batch) |
| `aws route53 wait resource-record-sets-changed` | Wait for `INSYNC` |
| `aws route53 list-resource-record-sets` | List records |
| `aws route53 test-dns-answer` | Simulate an answer, optionally for a client subnet |
| `aws route53 create-health-check` / `update-health-check` / `get-health-check-status` | Health checks |
| `aws route53 associate-vpc-with-hosted-zone` / `disassociate-vpc-from-hosted-zone` | Private zone VPCs |
| `aws route53 delete-health-check` / `delete-hosted-zone` | Cleanup |
| `aws route53domains check-domain-availability` / `list-prices` / `update-domain-nameservers` | Domains (us-east-1) |
| `dig +short name @ns` | Query an authoritative server directly |

---

## 4. Hands-on lab

**Goal:** build a hosted zone with simple, weighted and failover records, then trigger a failover and watch DNS answers change.

**Cost:** one public and one private hosted zone (billed monthly per zone, unless deleted within the grace period after creation, 12 hours at the time of writing; check current), one health check (billed monthly, prorated rules vary; check current) and a negligible number of queries. Do the lab in one sitting and run the cleanup.

1. Run the setup and section 3.1. Write down the four name servers.
2. Run section 3.2. Query `www` with `dig @$NS1` several times and note that both IPs come back in varying order (simple routing).
3. Create the weighted records from section 3.3 (replace `ZONE_NAME`). Run `test-dns-answer` for `app.$ZONE_NAME` 20 times and count how often each IP comes back:

   ```bash
   for i in $(seq 20); do
     aws route53 test-dns-answer --hosted-zone-id $ZONE_ID --record-name app.$ZONE_NAME \
       --record-type A --query "RecordData[0]" --output text
   done | sort | uniq -c
   ```

   Change `green` to weight 0 with an `UPSERT` and repeat.
4. Create the health check (section 3.6). Wait about a minute and confirm most checker locations report `Success`.
5. Create the failover records (section 3.7; replace `ZONE_NAME` and `HC_ID`). Query `shop` with `dig +short shop.$ZONE_NAME @$NS1`: you get `192.0.2.30` (primary).
6. **Fail over.** Run `aws route53 update-health-check --health-check-id $HC_ID --inverted`. Poll `get-health-check-status` and `dig` every 15 seconds. Record how long it takes for the answer to become `198.51.100.30`. Then run `--no-inverted` and time the failback.
7. Explain, with numbers, how long a real user could keep seeing the primary after the switch (TTL 60, plus resolver behavior).
8. Create the private zone (section 3.8) and an A record `db.assoc05.internal → 10.0.0.50` in it. *(Optional, small cost)* Launch a `t3.micro` in the default VPC, connect with Session Manager, and run `dig +short db.assoc05.internal` (resolves) and `dig +short www.$ZONE_NAME` (doesn't: nothing delegates to your public zone). Save the instance ID as `$INSTANCE_ID`.
9. *(Optional, needs chapter 03's ALB still running)* Create the apex alias from section 3.5 and confirm with `dig @$NS1 $ZONE_NAME` that it returns the ALB's IPs.

## 5. Cleanup

A hosted zone can only be deleted when it contains nothing but its NS and SOA records. Delete records first, then health checks, then zones.

```bash
# 0. Optional instance
aws ec2 terminate-instances --instance-ids $INSTANCE_ID

# 1. Delete all non-NS/SOA records in a zone (needs jq)
purge_zone () {
  aws route53 list-resource-record-sets --hosted-zone-id $1 \
    --query "ResourceRecordSets[?Type != 'NS' && Type != 'SOA']" --output json \
  | jq '{Changes: map({Action: "DELETE", ResourceRecordSet: .})}' > assoc05-delete.json
  if [ "$(jq '.Changes | length' assoc05-delete.json)" -gt 0 ]; then
    aws route53 change-resource-record-sets --hosted-zone-id $1 \
      --change-batch file://assoc05-delete.json
  fi
}
purge_zone $ZONE_ID
purge_zone $PZONE_ID

# 2. Health check (after the records that reference it are gone)
aws route53 delete-health-check --health-check-id $HC_ID

# 3. Zones
aws route53 delete-hosted-zone --id $ZONE_ID
aws route53 delete-hosted-zone --id $PZONE_ID

# 4. Check nothing is left
aws route53 list-hosted-zones --query "HostedZones[?contains(Name,'assoc05')].Id"
aws route53 list-health-checks --query "HealthChecks[].Id"
```

A `DELETE` must match the record exactly (TTL, values, set identifier); copying the records from `list-resource-record-sets`, as the function does, guarantees that. If you registered a domain, it renews yearly until you turn off auto-renew (`aws route53domains disable-domain-auto-renew --region us-east-1 --domain-name ...`). **Don't delete the hosted zone of a domain that's in use**: the domain stops resolving.

## 6. Common mistakes

- **Registrar NS records don't match the hosted zone.** Usually after deleting and recreating a zone. Nothing you change in Route 53 takes effect.
- **CNAME at the zone apex.** Not allowed. Use an alias record.
- **CNAME instead of alias for AWS resources.** Costs queries, adds a lookup and can't evaluate target health.
- **Long TTLs on records you might need to fail over.** A 1-day TTL means up to a day of stale answers.
- **No health check on the primary failover record.** It never fails over.
- **Geolocation without a default record.** Users in unmatched countries get no answer at all.
- **Firewall blocks Route 53 health checkers.** The endpoint is fine but marked unhealthy, so traffic fails over for no reason.
- **Health checking a private IP.** Checkers can't reach it. Use a CloudWatch alarm-based health check.
- **Private hosted zone without DNS hostnames/support on the VPC.** Names don't resolve.
- **Assuming split-horizon falls back to the public zone.** It doesn't; missing names in the private zone don't resolve inside the VPC.
- **Expecting multivalue or simple routing to replace a load balancer.** DNS spreads clients, not requests, and clients cache answers.

## 7. Review questions

1. Why can't you put a CNAME at `example.com`, and what does Route 53 offer instead?
2. Name three differences between an alias record and a CNAME.
3. *Scenario:* you plan to move `www.example.com` to a new load balancer next Tuesday. The record's TTL is 86400. What do you do, and when?
4. *Scenario:* a company must serve users in the EU from eu-central-1 for legal reasons and everyone else from us-east-1. Which routing policy, and what record must not be forgotten?
5. *Scenario:* a global app runs in us-east-1 and us-west-2 and the goal is the best response time for each user. Which policy? What would you add so that one region's failure sends everyone to the other?
6. *Scenario:* a team wants to send 5% of traffic to a new version running behind a separate ALB. Which policy and what values?
7. *Scenario:* you need DNS failover for an application whose only endpoint is an internal ALB in private subnets. Route 53 health checkers can't reach it. What kind of health check do you use?
8. A failover primary's health check fails at 10:00:00. Interval 30 s, failure threshold 3, TTL 300. Roughly when will all clients reach the secondary, and how would you shorten it?

<details>
<summary>Answers</summary>

1. The DNS standard doesn't allow a CNAME to coexist with other records at a name, and the apex always has SOA and NS records. Route 53 alias records (type A/AAAA) can point the apex at AWS resources.
2. Any three: alias works at the apex; alias queries to AWS resources are free; alias TTL comes from the target; alias returns IPs directly (no second lookup); alias can evaluate target health; alias targets only AWS resources and records in the same zone, while CNAME can point anywhere.
3. Lower the TTL to 60 (or so) at least 24 hours before the change (the old TTL), make the change on Tuesday, verify, then raise the TTL again later.
4. Geolocation, with Europe (continent or the specific countries) → eu-central-1 and a **default** record → us-east-1.
5. Latency-based routing with a record per region, each with a health check (or alias to the regional ALB with `EvaluateTargetHealth`). Unhealthy regions are removed from latency answers.
6. Weighted routing: current ALB weight 95, new ALB weight 5 (or 19 and 1), each with its own set identifier, aliasing to each ALB.
7. A CloudWatch alarm-based health check (for example on the ALB's `HealthyHostCount` or the app's error rate), attached to the failover record.
8. Unhealthy after about 90 s (10:01:30), plus up to 300 s of cached answers: about 10:06:30 at worst, more for clients that ignore TTL. Shorten with a 10-second interval, a lower failure threshold, and TTL 60 (or alias records to ELB, which use 60).

</details>

## Key takeaways

- Route 53 does **registration, authoritative DNS and health checks**; delegation (registrar NS records) must match the hosted zone.
- **Public zones answer the internet; private zones answer associated VPCs.** Same name in both gives split-horizon.
- **Use alias records for AWS resources**: apex support, free queries, target health.
- **TTL controls how fast changes and failovers reach users.** Lower it before you need it.
- Routing policies: **simple, weighted (canary), latency (performance), failover (DR), geolocation (compliance), geoproximity (bias), IP-based, multivalue.**
- Health checks drive DNS decisions; use CloudWatch alarm-based checks for private endpoints, and test failover before a real incident.

**Previous:** [Chapter 04 · Auto Scaling and Launch Templates](04-auto-scaling-and-launch-templates.md) · **Next:** [Chapter 06 · RDS in Depth and Aurora](06-rds-in-depth-and-aurora.md)
