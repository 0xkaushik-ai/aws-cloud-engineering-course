# Chapter 02 · VPC Connectivity: Peering and Endpoints

> **Level:** Associate · **Time:** ~3 hours · **Prerequisites:** [Chapter 01 · Custom VPC Design](01-custom-vpc-design.md), [Foundation 05 · IAM Fundamentals](../01-Foundation/05-iam-fundamentals.md), [Foundation 11 · S3 Security and Static Website Hosting](../01-Foundation/11-s3-security-and-static-websites.md)
> **Exam relevance:** SAA-C03 Domain 1 (Secure Architectures) and Domain 4 (Cost-Optimized Architectures); SOA-C02 Domain 5 (Networking and Content Delivery); DVA-C02 Domain 2 (Security) for endpoint and bucket policies

## Learning objectives

By the end of this chapter you can:

- Connect two VPCs with a peering connection, update the route tables on both sides, and explain why peering is not transitive.
- List what peering cannot do (overlapping CIDRs, edge-to-edge routing) and pick a different tool when you hit those limits.
- Reach S3 and DynamoDB privately and for free with gateway endpoints.
- Reach other AWS services and third-party services privately with interface endpoints (AWS PrivateLink).
- Write endpoint policies and pair them with bucket policies that require a specific endpoint.
- Explain when a Transit Gateway replaces a mesh of peering connections.
- Compare the cost of sending traffic through a NAT gateway against gateway and interface endpoints, and find the break-even point.

---

## 1. Theory

Chapter 01 gave you a well-designed VPC. Now it has to talk to things: other VPCs (another team, another environment, an acquired company) and AWS services (S3, DynamoDB, SQS, Secrets Manager, ECR). By default, the only way for a private subnet to reach an AWS service API is over the internet through a NAT gateway. That works, but it costs money per GB and it sends traffic out of your private network. This chapter gives you private, cheaper paths.

### 1.1 The connectivity menu

| Need | Tool | Transitive? | Typical cost |
|---|---|---|---|
| Connect two VPCs fully | **VPC peering** | No | No hourly charge; data transfer charges by AZ and region |
| Connect many VPCs (and on-premises) | **Transit Gateway** | Yes, via TGW route tables | Per attachment per hour, plus per GB processed |
| Reach S3 or DynamoDB privately | **Gateway endpoint** | n/a | Free |
| Reach most other AWS services privately | **Interface endpoint** (PrivateLink) | n/a | Per endpoint per AZ per hour, plus per GB |
| Expose one service to other VPCs or accounts | **PrivateLink endpoint service** | n/a | Consumer pays the interface endpoint costs; provider pays for its NLB |
| Reach the internet from private subnets | NAT gateway (chapter 01) | n/a | Per hour, plus per GB processed |

Exact prices change; **check the current values** on the VPC and Transit Gateway pricing pages. The relative order (gateway endpoint free, interface endpoint cheap per GB, NAT expensive per GB) is what matters for design.

### 1.2 VPC peering

A **VPC peering connection** is a private, one-to-one network link between two VPCs. Traffic stays on the AWS backbone, is not a single point of failure, and has no bandwidth bottleneck of its own; AWS implements it in the existing VPC fabric rather than as a box in the path.

Peering works:

- Between VPCs in the **same account or different accounts**.
- Between VPCs in the **same region or different regions** (inter-region peering; traffic is encrypted).

The lifecycle has two sides:

```
 Requester VPC A (10.31.0.0/16)                  Accepter VPC B (10.32.0.0/16)
        │  1. create-vpc-peering-connection  ─────────►  pending-acceptance
        │                                     ◄─────────  2. accept-vpc-peering-connection
        │                     status: active
        │  3. route 10.32.0.0/16 → pcx-...          4. route 10.31.0.0/16 → pcx-...
        │  5. SG allows 10.32.0.0/16 (or B's SG)    6. SG allows 10.31.0.0/16 (or A's SG)
```

**An active peering connection does nothing on its own.** Both sides need routes pointing the other VPC's CIDR at the `pcx-` ID, and both sides' security groups and NACLs must allow the traffic. Forgetting the return route on the accepter side is the single most common peering bug: packets arrive but replies have nowhere to go.

#### Peering rules you will be tested on

| Rule | Consequence |
|---|---|
| **No overlapping CIDRs** | Two VPCs that both use `10.0.0.0/16` can never be peered. This is why chapter 01 insisted on an IP plan |
| **Not transitive** | If A peers with B and B peers with C, A cannot reach C through B. You need an A-C peering |
| **No edge-to-edge routing** | A cannot use B's internet gateway, NAT gateway, VPN connection, Direct Connect or gateway endpoint |
| **One peering per VPC pair** | You can't create two peerings between the same two VPCs |
| **SG references across peers** | In the same region you can reference the peer VPC's security group in your rules (cross-account uses `account-id/sg-id`) |
| **DNS** | By default, the peer's public DNS hostnames resolve to public IPs. Enable "DNS resolution from remote VPC" to get private IPs |

```
 Non-transitive peering:

     VPC A ◄──pcx-ab──► VPC B ◄──pcx-bc──► VPC C
       │                                      ▲
       └────────────── NO PATH ───────────────┘   (needs its own pcx-ac)

 Full mesh for n VPCs needs n(n-1)/2 peerings:  5 VPCs = 10,  20 VPCs = 190
```

That last line is why peering stops scaling. Each new VPC needs a peering and route updates in every other VPC. Beyond a handful of VPCs, use Transit Gateway.

**Cost.** Peering has no hourly charge. Data that stays within one AZ over a peering connection is free; data crossing AZs is charged at the inter-AZ rate in each direction; inter-region peering is charged at inter-region transfer rates. Check the current values.

### 1.3 Transit Gateway (introduction)

A **Transit Gateway (TGW)** is a regional, managed router. Each VPC (and each VPN or Direct Connect gateway) **attaches** to it once, and the TGW routes between attachments.

```
           VPC A     VPC B     VPC C     VPC D
              \        |         |        /
               └───── Transit Gateway ───┘ ──── Site-to-Site VPN ──── on-premises
                        (TGW route tables)
```

| | VPC peering | Transit Gateway |
|---|---|---|
| Topology | Point-to-point mesh | Hub and spoke |
| Transitive | No | Yes |
| Connections for 20 VPCs | 190 peerings | 20 attachments |
| Segmentation | Implicit (only peered VPCs talk) | TGW route tables (e.g. prod and dev isolated, both reach shared services) |
| On-premises | Not through peering | VPN and Direct Connect attach to the TGW |
| Bandwidth | No aggregate limit | Per-attachment burst limits (check current values) |
| Cost | Data transfer only | Per attachment-hour **plus** per GB processed |
| Latency | Lowest (no extra hop) | One extra hop |

Rule of thumb: **two or three VPCs that rarely change, use peering. Many VPCs, multiple accounts, or on-premises, use Transit Gateway.** The design details (route table segmentation, appliance inspection, inter-region TGW peering) are in Senior chapter 04.

### 1.4 VPC endpoints: reaching AWS services without the internet

AWS service APIs such as `s3.us-east-1.amazonaws.com` live on public endpoints. From a private subnet, the default path is instance → NAT gateway → internet gateway → public AWS endpoint. A **VPC endpoint** gives a private path instead. There are two kinds (three, counting Gateway Load Balancer endpoints from chapter 03).

```
 Without endpoint:   EC2 (private) ─► NAT GW ─► IGW ─► S3 public endpoint      ($ per GB at NAT)
 Gateway endpoint:   EC2 (private) ─► route table prefix list ─► S3            (free)
 Interface endpoint: EC2 (private) ─► ENI 10.20.17.44 in your subnet ─► SQS    ($ per hour per AZ + $ per GB)
```

### 1.5 Gateway endpoints (S3 and DynamoDB only)

A **gateway endpoint** is a route-table target. When you create one, AWS adds a route to each route table you choose:

```
Destination                    Target
pl-63a5400a (com.amazonaws.us-east-1.s3)   vpce-0a1b2c3d4e5f
```

The destination is a **managed prefix list**: AWS's list of S3 IP ranges in that region. Because it is a more specific route than `0.0.0.0/0`, S3 traffic takes the endpoint instead of the NAT.

| Property | Gateway endpoint |
|---|---|
| Services | **Amazon S3 and DynamoDB only** |
| Cost | **Free** |
| How traffic finds it | Route table entry (prefix list) |
| DNS changes | None; you keep using the normal regional service name |
| Region | Same region only (S3 buckets in other regions still go via NAT) |
| Reachable from | Only the VPC it belongs to. **Not** from peered VPCs, VPN or Direct Connect (no edge-to-edge) |
| Security groups | Not applicable; control with endpoint policy and the service's resource policies. SG rules can reference the prefix list for outbound |
| HA | Built in; nothing to deploy per AZ |

Add an S3 gateway endpoint to every VPC you create unless you have a reason not to. It's free and it usually cuts the NAT bill.

### 1.6 Interface endpoints and AWS PrivateLink

An **interface endpoint** places an **elastic network interface (ENI) with a private IP in each subnet you choose**. Traffic to the service goes to that ENI and across **AWS PrivateLink** to the service, never touching the internet.

| Property | Interface endpoint |
|---|---|
| Services | Most AWS services (SQS, SNS, KMS, Secrets Manager, SSM, ECR, CloudWatch, STS, ...), S3 too, plus partner and your own services |
| Cost | Per endpoint, per AZ, per hour, **plus** per GB processed |
| How traffic finds it | DNS: with **private DNS enabled**, the normal service name (`sqs.us-east-1.amazonaws.com`) resolves to the endpoint's private IPs inside the VPC |
| Security groups | **Yes**: the endpoint's ENIs have an SG; allow inbound 443 from your workloads |
| HA | One ENI per subnet; deploy in every AZ you use |
| Reachable from | The VPC, plus peered VPCs, Transit Gateway, VPN and Direct Connect (it's just an IP address) |

Private DNS requires `enableDnsSupport` and `enableDnsHostnames` on the VPC (chapter 01). Without private DNS, you must point SDKs at the endpoint-specific DNS name (`vpce-0abc...-xyz.sqs.us-east-1.vpce.amazonaws.com`).

**Gateway vs interface for S3.** S3 supports both. Use the **gateway** endpoint for traffic from inside the VPC (free). Use an **interface** endpoint for S3 when traffic comes from on-premises over VPN or Direct Connect, or from a peered VPC, because gateway endpoints are not reachable from those.

**A common bundle.** Private instances managed by Systems Manager without internet need interface endpoints for `ssm`, `ssmmessages` and `ec2messages`. Private ECS or EKS nodes pulling from ECR need `ecr.api`, `ecr.dkr` and the **S3 gateway endpoint** (image layers live in S3), plus `logs` for CloudWatch Logs.

#### PrivateLink for your own services

You can publish your own service the same way AWS does:

```
 Provider account                                   Consumer account
 ┌──────────────────────────────────┐               ┌──────────────────────────────┐
 │ App servers ◄── Network Load     │◄── PrivateLink ── Interface endpoint (ENI)    │
 │                 Balancer         │               │ in consumer subnet           │
 │ Endpoint service vpce-svc-...    │               │ consumer apps call 10.x.x.x  │
 └──────────────────────────────────┘               └──────────────────────────────┘
```

- The provider fronts the service with an **NLB** (or a Gateway Load Balancer for appliances) and creates an **endpoint service**.
- The provider allows specific consumer principals and can require manual acceptance.
- **CIDRs may overlap.** The consumer sees only an ENI in its own subnet. This is why SaaS vendors and platform teams use PrivateLink when peering is impossible.
- Traffic is one-directional: consumers initiate connections to the provider, not the reverse.

### 1.7 Endpoint policies

Both gateway and interface endpoints (for services that support it) accept an **endpoint policy**: a resource-style IAM policy attached to the endpoint. It controls **what can be done through this endpoint**.

- The default policy allows everything (`"Action": "*"`, `"Resource": "*"`, `"Principal": "*"`).
- An endpoint policy **never grants** permissions. A request through the endpoint must be allowed by the caller's IAM policy, by the resource policy (e.g. a bucket policy) if any, **and** by the endpoint policy.
- Typical use: data-exfiltration control. An S3 endpoint policy that allows only your organization's buckets stops a compromised instance from copying data to an attacker's bucket over the endpoint.

The other direction is a **bucket policy that requires the endpoint**, using the `aws:SourceVpce` (or `aws:SourceVpc`) condition key:

```
 Endpoint policy:  "Through this endpoint, you may only reach bucket X."
 Bucket policy:    "Bucket X may only be reached through endpoint vpce-123."
```

Together they form a private, two-way lock. Careful: a bucket policy that denies everything not from `vpce-123` also locks out the console and your laptop. Always exclude an administrative role, or test on a non-critical bucket first.

Amazon Linux package repositories are served from S3. A restrictive S3 endpoint policy must also allow the repository buckets, or `dnf update` breaks. Check the Amazon Linux documentation for the current bucket names in your region.

### 1.8 Cost: NAT gateway vs endpoints

Using the prices at the time of writing (NAT about $0.045 per GB processed and $0.045 per hour; interface endpoints about $0.01 per AZ-hour and $0.01 per GB; gateway endpoints free; **check current values**):

**Example 1: 10 TB a month from private instances to S3.**

| Path | Data charge | Hourly charge | Monthly |
|---|---|---|---|
| Through NAT | 10,240 GB × $0.045 ≈ $461 | (NAT exists anyway) | ≈ $461 |
| S3 gateway endpoint | $0 | $0 | **$0** |

**Example 2: 1 TB a month of ECR image pulls in a two-AZ VPC.** Image layers come from S3, the API calls from ECR.

| Path | Calculation | Monthly |
|---|---|---|
| All through NAT | 1,024 GB × $0.045 | ≈ $46 |
| `ecr.api` + `ecr.dkr` interface endpoints in 2 AZs, S3 gateway endpoint for layers | 2 endpoints × 2 AZs × 730 h × $0.01 ≈ $29, plus a few GB of API traffic | ≈ $30 |

**Break-even for an interface endpoint.** Each GB moved to an interface endpoint saves about $0.035 ($0.045 − $0.01). An endpoint in two AZs costs about $14.60 a month. So it pays for itself above roughly 420 GB a month of traffic to that service, ignoring the security benefit. Below that, an interface endpoint is a security decision, not a cost decision.

**Design rule:** gateway endpoints for S3 and DynamoDB everywhere; interface endpoints where traffic is heavy, where a regulator wants no internet path, or where a subnet is isolated and has no NAT at all.

---

## 2. Real-world scenario

### "Tallow Analytics" and the $3,900 NAT bill

**The company:** Tallow Analytics runs a data-processing platform across three VPCs in us-east-1: `ingest` (10.50.0.0/16), `processing` (10.51.0.0/16) and `shared-services` (10.52.0.0/16, with a self-hosted Git server and monitoring).

**The problems:**

- The monthly NAT gateway bill was $3,900. Cost Explorer and VPC Flow Logs showed about 80 TB a month through the NAT gateways, nearly all of it S3 reads and writes by Spark jobs in `processing`.
- `ingest` had been peered to `processing`, and `processing` to `shared-services`. Engineers in `ingest` couldn't reach Git in `shared-services` and opened a ticket saying "peering is broken".
- A compliance review required that customer data in S3 be reachable only from the platform's VPCs.
- A customer wanted to push data to Tallow's ingest API privately from its own VPC, which also used `10.50.0.0/16`.

**The solution:**

| Problem | Fix | Why it works |
|---|---|---|
| 80 TB through NAT | S3 gateway endpoint in each VPC, added to every private route table | S3 traffic follows the prefix list route; NAT processing for it drops to zero |
| "Peering is broken" | Added an `ingest` ↔ `shared-services` peering with routes on both sides | Peering is not transitive; it was never broken |
| Data reachable only from platform VPCs | Bucket policy with `Deny` unless `aws:SourceVpce` is one of the three endpoints (admin role excluded) | Requests from anywhere else are refused, even with valid credentials |
| Exfiltration risk | Endpoint policy allowing only `arn:aws:s3:::tallow-*` buckets and the Amazon Linux repo buckets | A compromised host can't write to a foreign bucket through the endpoint |
| Customer with overlapping CIDR | PrivateLink endpoint service in front of the ingest NLB; customer creates an interface endpoint | Overlap doesn't matter: the customer just sees a local ENI |
| Future growth (6 more VPCs planned) | Decision recorded to move to Transit Gateway at the fifth VPC | A full mesh of 9 VPCs would need 36 peerings |

**Outcome:** the NAT bill fell from $3,900 to about $310 a month. The S3 gateway endpoints cost nothing. The customer integration went live in a week without renumbering anyone's network.

**Lesson:** look at where NAT traffic actually goes before you accept the bill. And when two networks overlap, PrivateLink is often the only clean answer.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
```

The examples assume three VPCs with one private subnet and one route table each, stored as `$VPC_A`, `$VPC_B`, `$VPC_C`, `$RT_A`, `$RT_B`, `$RT_C`, `$SUB_A`, `$SUB_B`. The lab builds them.

### 3.1 Create and accept a peering connection

```bash
PCX_AB=$(aws ec2 create-vpc-peering-connection \
  --vpc-id $VPC_A \
  --peer-vpc-id $VPC_B \
  --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=Name,Value=a-to-b}]' \
  --query VpcPeeringConnection.VpcPeeringConnectionId --output text)

aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id $PCX_AB
```

- `--vpc-id`: the requester VPC.
- `--peer-vpc-id`: the accepter VPC.
- For another account add `--peer-owner-id 111122223333`; for another region add `--peer-region us-west-2`. The accept command then runs in the accepter's account and region.

Check its state:

```bash
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids $PCX_AB \
  --query "VpcPeeringConnections[0].{Status:Status.Code,Requester:RequesterVpcInfo.CidrBlock,Accepter:AccepterVpcInfo.CidrBlock}" \
  --output table
```

`pending-acceptance` means nobody accepted yet; `failed` usually means overlapping CIDRs; `active` is what you want.

### 3.2 Routes on both sides

```bash
aws ec2 create-route --route-table-id $RT_A \
  --destination-cidr-block 10.32.0.0/16 --vpc-peering-connection-id $PCX_AB

aws ec2 create-route --route-table-id $RT_B \
  --destination-cidr-block 10.31.0.0/16 --vpc-peering-connection-id $PCX_AB
```

- `--vpc-peering-connection-id`: the route target. You can route a narrower CIDR (one subnet) instead of the whole VPC to limit what is reachable.

### 3.3 Private DNS across the peering

```bash
aws ec2 modify-vpc-peering-connection-options \
  --vpc-peering-connection-id $PCX_AB \
  --requester-peering-connection-options AllowDnsResolutionFromRemoteVpc=true \
  --accepter-peering-connection-options AllowDnsResolutionFromRemoteVpc=true
```

With this set, `ec2-x-x-x-x.compute-1.amazonaws.com` names of instances in the peer resolve to their private IPs. Both VPCs need DNS hostnames enabled. In a cross-account peering each owner sets its own side.

### 3.4 Gateway endpoint for S3

Find the service name and the prefix list:

```bash
aws ec2 describe-vpc-endpoint-services \
  --filters Name=service-type,Values=Gateway \
  --query "ServiceNames" --output text

aws ec2 describe-prefix-lists \
  --query "PrefixLists[].{Id:PrefixListId,Name:PrefixListName}" --output table
```

Create it and attach it to route tables:

```bash
S3_EP=$(aws ec2 create-vpc-endpoint \
  --vpc-id $VPC_A \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids $RT_A \
  --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=a-s3-gw}]' \
  --query VpcEndpoint.VpcEndpointId --output text)
```

- `--vpc-endpoint-type Gateway`: free, route-table based.
- `--route-table-ids`: one or more route tables; AWS adds the prefix-list route to each.

Add or remove route tables later:

```bash
aws ec2 modify-vpc-endpoint --vpc-endpoint-id $S3_EP --add-route-table-ids $RT_X
aws ec2 modify-vpc-endpoint --vpc-endpoint-id $S3_EP --remove-route-table-ids $RT_X
```

### 3.5 Endpoint policy

Write `s3-endpoint-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OnlyOurLabBucket",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::assoc02-lab-123456789012",
        "arn:aws:s3:::assoc02-lab-123456789012/*"
      ]
    }
  ]
}
```

```bash
aws ec2 modify-vpc-endpoint --vpc-endpoint-id $S3_EP \
  --policy-document file://s3-endpoint-policy.json

aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $S3_EP \
  --query "VpcEndpoints[0].PolicyDocument" --output text

aws ec2 modify-vpc-endpoint --vpc-endpoint-id $S3_EP --reset-policy   # back to allow-all
```

- `"Principal": "*"`: required in endpoint policies; it means "any caller, subject to their own IAM permissions".

### 3.6 Bucket policy that requires the endpoint

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnlessFromOurEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::assoc02-lab-123456789012",
        "arn:aws:s3:::assoc02-lab-123456789012/*"
      ],
      "Condition": {
        "StringNotEquals": { "aws:SourceVpce": "vpce-0a1b2c3d4e5f67890" },
        "ArnNotLike": { "aws:PrincipalArn": "arn:aws:iam::123456789012:role/Admin" }
      }
    }
  ]
}
```

```bash
aws s3api put-bucket-policy --bucket assoc02-lab-123456789012 --policy file://bucket-policy.json
```

Both conditions must match for the deny to apply: the request is not from the endpoint **and** the caller is not the Admin role. Change the role name to one you actually use, or you'll lock yourself out and need the account root user to delete the policy.

### 3.7 Interface endpoint (costs money per hour)

```bash
EP_SG=$(aws ec2 create-security-group --group-name assoc02-endpoints \
  --description "HTTPS to interface endpoints" --vpc-id $VPC_A \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $EP_SG \
  --protocol tcp --port 443 --cidr 10.31.0.0/16

SQS_EP=$(aws ec2 create-vpc-endpoint \
  --vpc-id $VPC_A \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.us-east-1.sqs \
  --subnet-ids $SUB_A \
  --security-group-ids $EP_SG \
  --private-dns-enabled \
  --query VpcEndpoint.VpcEndpointId --output text)
```

- `--vpc-endpoint-type Interface`: creates ENIs.
- `--subnet-ids`: one subnet per AZ; one ENI is created in each. Production uses every AZ.
- `--security-group-ids`: the endpoint ENIs' SG; must allow 443 from clients.
- `--private-dns-enabled`: makes the standard service hostname resolve to the ENI IPs inside the VPC.

Inspect the DNS names and ENIs:

```bash
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $SQS_EP \
  --query "VpcEndpoints[0].{State:State,DNS:DnsEntries[0].DnsName,ENIs:NetworkInterfaceIds}"
```

From an instance in the VPC, `dig +short sqs.us-east-1.amazonaws.com` now returns a `10.31.x.x` address.

### 3.8 Publishing your own service with PrivateLink

Provider side (an NLB must already exist; chapter 03):

```bash
SVC_ID=$(aws ec2 create-vpc-endpoint-service-configuration \
  --network-load-balancer-arns $NLB_ARN \
  --acceptance-required \
  --query ServiceConfiguration.ServiceId --output text)

aws ec2 modify-vpc-endpoint-service-permissions --service-id $SVC_ID \
  --add-allowed-principals arn:aws:iam::444455556666:root

aws ec2 describe-vpc-endpoint-service-configurations --service-ids $SVC_ID \
  --query "ServiceConfigurations[0].ServiceName" --output text
# com.amazonaws.vpce.us-east-1.vpce-svc-0123456789abcdef0
```

Consumer side: `create-vpc-endpoint --vpc-endpoint-type Interface --service-name com.amazonaws.vpce.us-east-1.vpce-svc-...`. Provider accepts:

```bash
aws ec2 accept-vpc-endpoint-connections --service-id $SVC_ID --vpc-endpoint-ids vpce-0fedcba9876543210
```

### 3.9 Transit Gateway (reference only; costs money per attachment-hour)

```bash
TGW_ID=$(aws ec2 create-transit-gateway --description "assoc02 hub" \
  --options DefaultRouteTableAssociation=enable,DefaultRouteTablePropagation=enable \
  --query TransitGateway.TransitGatewayId --output text)

aws ec2 create-transit-gateway-vpc-attachment \
  --transit-gateway-id $TGW_ID --vpc-id $VPC_A --subnet-ids $SUB_A

aws ec2 create-route --route-table-id $RT_A \
  --destination-cidr-block 10.0.0.0/8 --transit-gateway-id $TGW_ID
```

- Default association and propagation put every attachment in one TGW route table that learns every VPC's CIDR, giving full any-to-any connectivity. Real designs use several TGW route tables to segment traffic (Senior chapter 04).
- `--subnet-ids`: one subnet per AZ in which the TGW places an interface. Many teams create small dedicated /28 "TGW subnets".

### 3.10 Command reference

| Command | Purpose |
|---|---|
| `aws ec2 create-vpc-peering-connection` | Request a peering (add `--peer-owner-id`, `--peer-region` as needed) |
| `aws ec2 accept-vpc-peering-connection` | Accept it in the accepter account/region |
| `aws ec2 create-route --vpc-peering-connection-id` | Route to the peer (both sides) |
| `aws ec2 modify-vpc-peering-connection-options` | Enable private DNS resolution across the peering |
| `aws ec2 describe-vpc-endpoint-services` | List services you can create endpoints for |
| `aws ec2 describe-prefix-lists` | Show AWS-managed prefix lists (S3, DynamoDB) |
| `aws ec2 create-vpc-endpoint --vpc-endpoint-type Gateway` | Free S3/DynamoDB endpoint |
| `aws ec2 create-vpc-endpoint --vpc-endpoint-type Interface` | PrivateLink endpoint with ENIs |
| `aws ec2 modify-vpc-endpoint --policy-document / --reset-policy` | Set or reset an endpoint policy |
| `aws ec2 create-vpc-endpoint-service-configuration` | Publish an NLB-backed service |
| `aws ec2 accept-vpc-endpoint-connections` | Approve a consumer's endpoint |
| `aws ec2 create-transit-gateway` / `create-transit-gateway-vpc-attachment` | Hub-and-spoke routing |
| `aws ec2 delete-vpc-endpoints` / `delete-vpc-peering-connection` | Cleanup |

---

## 4. Hands-on lab

**Goal:** build three VPCs, prove that peering is not transitive, add an S3 gateway endpoint with a restrictive policy, and see the prefix-list route appear.

**Cost:** VPCs, peering and gateway endpoints are free. The optional interface endpoint and instances cost a few cents an hour. No NAT gateways in this lab.

1. Create three VPCs and one subnet and route table in each:

   ```bash
   export AWS_REGION=us-east-1
   for X in A:10.31 B:10.32 C:10.33; do
     N=${X%%:*}; P=${X#*:}
     V=$(aws ec2 create-vpc --cidr-block $P.0.0/16 \
         --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=assoc02-$N}]" \
         --query Vpc.VpcId --output text)
     aws ec2 modify-vpc-attribute --vpc-id $V --enable-dns-hostnames '{"Value":true}'
     S=$(aws ec2 create-subnet --vpc-id $V --cidr-block $P.1.0/24 --availability-zone us-east-1a \
         --query Subnet.SubnetId --output text)
     R=$(aws ec2 create-route-table --vpc-id $V --query RouteTable.RouteTableId --output text)
     aws ec2 associate-route-table --route-table-id $R --subnet-id $S > /dev/null
     eval VPC_$N=$V SUB_$N=$S RT_$N=$R
   done
   echo $VPC_A $VPC_B $VPC_C
   ```

2. Peer A with B (section 3.1) and add routes on both sides (section 3.2).
3. Peer B with C the same way: save the ID as `$PCX_BC`, then add `10.33.0.0/16 → $PCX_BC` to `$RT_B` and `10.32.0.0/16 → $PCX_BC` to `$RT_C`.
4. Now try to make A reach C through B: add `10.33.0.0/16 → $PCX_AB` to `$RT_A`. The API accepts the route, but traffic would be dropped at B. Write one sentence explaining why, then delete that route with `aws ec2 delete-route --route-table-id $RT_A --destination-cidr-block 10.33.0.0/16`.
5. Try to create a fourth VPC with `10.32.0.0/16` and peer it with B. Observe that the peering goes to `failed`. Delete the failed peering (if listed) and the fourth VPC.
6. Create a bucket named `assoc02-lab-<your-account-id>` (Foundation chapter 10). Create an S3 gateway endpoint in VPC A (section 3.4). Run `aws ec2 describe-route-tables --route-table-ids $RT_A --output table` and find the `pl-` route.
7. Apply the endpoint policy from section 3.5 with your bucket name. Read it back to confirm.
8. *(Optional, small cost)* Launch a `t3.micro` in `$SUB_A` with an instance profile that allows S3 access, and connect through an EC2 Instance Connect Endpoint (Foundation chapter 08). Run `aws s3 ls s3://assoc02-lab-<account-id>` (works) and `aws s3 ls s3://some-other-public-bucket` (denied by the endpoint policy). There is no NAT, so the only way the first command can work is through the endpoint. Save the instance and Instance Connect Endpoint IDs for cleanup.

## 5. Cleanup

Delete in dependency order. Nothing here costs money except the optional instance and any interface endpoint, but leftover VPCs clutter the account and count against quotas.

```bash
# Optional resources
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID
aws ec2 delete-instance-connect-endpoint --instance-connect-endpoint-id $EICE_ID
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $SQS_EP      # only if you created it (it bills hourly)
aws ec2 delete-security-group --group-id $EP_SG              # only if you created it

# Gateway endpoint (also removes its prefix-list routes)
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $S3_EP

# Peerings (also blackholes routes that point at them; deleting the route tables removes those)
aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id $PCX_AB
aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id $PCX_BC

# Subnets, route tables, VPCs
for N in A B C; do
  eval S=\$SUB_$N R=\$RT_$N V=\$VPC_$N
  aws ec2 delete-subnet --subnet-id $S
  aws ec2 delete-route-table --route-table-id $R
  aws ec2 delete-vpc --vpc-id $V
done

# Bucket
aws s3 rb s3://assoc02-lab-<account-id> --force
```

If you experimented with section 3.9, delete the TGW attachment (`aws ec2 delete-transit-gateway-vpc-attachment --transit-gateway-attachment-id ...`), wait for it to reach `deleted`, then `aws ec2 delete-transit-gateway --transit-gateway-id $TGW_ID`. **Both bill by the hour.**

## 6. Common mistakes

- **Adding the route on only one side of a peering.** Requests arrive, replies vanish. Always route both ways.
- **Expecting transitive peering.** A ↔ B ↔ C does not give A ↔ C. Add a direct peering or move to Transit Gateway.
- **Trying to use a peer's NAT gateway, IGW or gateway endpoint.** No edge-to-edge routing. Each VPC needs its own.
- **Forgetting to associate the gateway endpoint with the private route tables.** The endpoint exists, but S3 traffic still goes through NAT and costs money.
- **Creating an interface endpoint without private DNS and wondering why nothing uses it.** The SDK still resolves the public name.
- **Interface endpoint SG with no inbound 443.** Connections time out.
- **A bucket policy that denies all non-endpoint access, with no admin exception.** You lock out the console and your CI.
- **A tight S3 endpoint policy that breaks OS updates.** Allow the Amazon Linux repository buckets.
- **Expecting a gateway endpoint to serve on-premises or a peered VPC.** Use an S3 interface endpoint for those.
- **Building a 10-VPC peering mesh.** 45 peerings and 90 route entries later, nobody understands it. Use Transit Gateway.

## 7. Review questions

1. VPC A is peered with VPC B, and VPC B with VPC C. Can an instance in A reach an instance in C? What are two ways to make it possible?
2. Two VPCs both use `10.0.0.0/16`. Can they be peered? What can you use if a single service in one must be reachable from the other?
3. What is the difference between a gateway endpoint and an interface endpoint in terms of services supported, cost, and how traffic is steered?
4. *Scenario:* a company's private subnets send 20 TB a month to DynamoDB in the same region through a NAT gateway. What change cuts the cost most, and what does it cost?
5. *Scenario:* on-premises servers connected over Direct Connect must upload to S3 without traversing the internet. The VPC already has an S3 gateway endpoint, but uploads still fail to use it. Why, and what should you add?
6. An endpoint policy allows only `s3:GetObject` on bucket X. A user whose IAM policy allows `s3:*` on all buckets runs `aws s3 cp file s3://X/` from inside the VPC. What happens and why?
7. *Scenario:* a security team wants to guarantee that data in a bucket can only be read from the company's production VPC. Which two controls do you combine?
8. A company has 15 VPCs across 3 accounts and plans a VPN to its data center. Peering or Transit Gateway? Why?

<details>
<summary>Answers</summary>

1. No: peering is not transitive. Either create a direct A-C peering (with routes on both sides) or attach all three VPCs to a Transit Gateway.
2. No: peering requires non-overlapping CIDRs. Use AWS PrivateLink: put the service behind an NLB, create an endpoint service, and create an interface endpoint in the other VPC.
3. Gateway: S3 and DynamoDB only, free, steered by prefix-list routes in route tables. Interface: most AWS services and PrivateLink services, charged per AZ-hour and per GB, steered by DNS to ENIs with private IPs and security groups.
4. Add a DynamoDB gateway endpoint to the private route tables. It is free, and the 20 TB no longer pays NAT processing.
5. Gateway endpoints can't be used from outside the VPC (no edge-to-edge routing). Create an S3 interface endpoint and send on-premises traffic to its private IPs (or endpoint DNS name).
6. The upload is denied. The endpoint policy doesn't allow `s3:PutObject`, and a request must be allowed by every applicable policy. Endpoint policies restrict; they never grant.
7. An S3 gateway (or interface) endpoint in the production VPC, plus a bucket policy that denies requests unless `aws:SourceVpce` (or `aws:SourceVpc`) matches it, with an explicit admin exception. Optionally also restrict the endpoint policy to that bucket.
8. Transit Gateway. A full mesh of 15 VPCs needs 105 peerings, peering can't carry VPN traffic onward (no edge-to-edge routing), and TGW attachments work across accounts.

</details>

## Key takeaways

- **Peering is one-to-one, non-transitive, and needs non-overlapping CIDRs and routes on both sides.**
- Peering doesn't share gateways: no edge-to-edge routing through a peer's IGW, NAT, VPN or gateway endpoint.
- **Gateway endpoints (S3, DynamoDB) are free.** Put them in every VPC; they often remove most of the NAT bill.
- **Interface endpoints (PrivateLink) are ENIs with private IPs**, reachable from peers and on-premises, billed per AZ-hour and per GB.
- Endpoint policies restrict, never grant; pair them with `aws:SourceVpce` bucket policies for a private two-way lock.
- PrivateLink connects services across overlapping CIDRs; Transit Gateway connects many networks transitively.

**Previous:** [Chapter 01 · Custom VPC Design](01-custom-vpc-design.md) · **Next:** [Chapter 03 · Elastic Load Balancing](03-elastic-load-balancing.md)
