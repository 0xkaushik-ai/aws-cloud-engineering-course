# Chapter 04 · Hybrid Networking: VPN, Direct Connect, Transit Gateway

> **Level:** Senior · **Time:** ~5 hours · **Prerequisites:** [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md), [Associate Chapter 01 · Custom VPC Design](../02-Associate/01-custom-vpc-design.md), [Associate Chapter 02 · VPC Connectivity: Peering and Endpoints](../02-Associate/02-vpc-connectivity-peering-and-endpoints.md), [Associate Chapter 05 · Route 53 and DNS Routing](../02-Associate/05-route53-and-dns-routing.md)
> **Exam relevance:** Solutions Architect Professional (SAP-C02), Domain 1 (network connectivity strategies, hybrid DNS) and Domain 2 (reliability of connectivity); Advanced Networking Specialty

## Learning objectives

By the end of this chapter you can:

- Choose between Site-to-Site VPN, Direct Connect, or both, from bandwidth, latency, cost, lead-time and resilience requirements.
- Explain the BGP concepts AWS hybrid networking relies on: ASNs, prefixes, AS_PATH, longest prefix match and communities.
- Design Direct Connect with the right connection type, virtual interfaces, Direct Connect gateway and resiliency model.
- Build a Transit Gateway with multiple route tables to segment production, non-production and shared services.
- Explain inter-region Transit Gateway peering and when AWS Cloud WAN is a better fit.
- Design hybrid DNS with Route 53 Resolver inbound and outbound endpoints.
- Plan non-overlapping IP space for an organization with Amazon VPC IP Address Manager (IPAM).

---

## 1. Theory

### 1.1 The hybrid networking problem

Most large companies are hybrid for years: data centres, factories, offices and branches must reach workloads in many VPCs across many accounts and regions. A senior engineer's network design must answer:

1. **How do packets get between on-premises and AWS?** (VPN, Direct Connect)
2. **How do packets get between VPCs?** (Transit Gateway, Cloud WAN, peering, PrivateLink)
3. **Who may talk to whom?** (segmentation via route tables and firewalls)
4. **How do names resolve in both directions?** (Route 53 Resolver)
5. **Where do the IP addresses come from, without overlap?** (IPAM)

```
   On-premises                                     AWS (Network account, us-east-1)
  +----------------+    Direct Connect (primary)   +-------------------------------+
  | Data centre    |=====[DX location]=============| DX gateway                    |
  |  router (BGP)  |                               |   |                           |
  |  DNS servers   |---- Site-to-Site VPN -------->| Transit Gateway  (route tables)|
  +----------------+     (backup, internet)        |   |      |        |          |
                                                   |  Prod   NonProd  Shared svcs  |
                                                   |  VPCs   VPCs     VPC (DNS,    |
                                                   |                  inspection)  |
                                                   +---------------|---------------+
                                                       TGW peering | / Cloud WAN
                                                   us-west-2 Transit Gateway ...
```

### 1.2 BGP in the amount you need

AWS hybrid connectivity speaks **BGP** (Border Gateway Protocol), the routing protocol of the internet. You do not need to be a network engineer, but you must understand enough to design and debug.

| Concept | Meaning |
|---|---|
| **ASN** (Autonomous System Number) | Identifies a routing domain. Your side uses a private ASN (64512-65534 or 4200000000-4294967294) unless you own a public one. AWS gateways have an Amazon-side ASN (default 64512, configurable at creation). |
| **BGP session / peering** | A TCP session between two routers that exchange routes. Each VPN tunnel and each DX virtual interface has its own BGP session. |
| **Prefix advertisement** | "I can reach 10.20.0.0/16." Each side advertises the networks behind it. |
| **Longest prefix match** | A /24 route beats a /16 route for the addresses it covers, regardless of anything else. |
| **AS_PATH** | The list of ASNs a route has passed through. Shorter paths are preferred. **AS_PATH prepending** (adding your ASN several times) makes a path less attractive. |
| **MED** | A hint to the neighbour about which of your entry points to prefer. |
| **Communities** | Tags on routes that ask the other side to treat them differently. On Direct Connect, `7224:7100/7200/7300` set low/medium/high local preference on AWS's side; on public VIFs, `7224:9100/9200/9300` limit how far AWS propagates your prefixes. |
| **BFD** (Bidirectional Forwarding Detection) | Detects link failure in under a second, instead of waiting for BGP hold timers (default up to 90 seconds). Enable it on DX. |

**How AWS picks a path to on-premises** (on a virtual private gateway or Transit Gateway, simplified): longest prefix match first; then, for equal prefixes, static routes are preferred over propagated ones; among propagated routes, Direct Connect BGP routes are preferred over VPN routes. This is what makes "DX primary, VPN backup" work: advertise the same prefixes over both, and DX wins while it is up.

**Engineering consequence:** to steer traffic, advertise more specific prefixes on the preferred path, or prepend AS_PATH on the less preferred one. To fail over cleanly, use BGP (dynamic) rather than static routes wherever possible.

### 1.3 AWS Site-to-Site VPN

An IPsec VPN over the internet between your **customer gateway** (your router or firewall) and AWS.

| Property | Detail |
|---|---|
| Termination on AWS | **Virtual private gateway** (one VPC) or **Transit Gateway** (many VPCs); or Cloud WAN |
| Tunnels | Every VPN connection has **two tunnels**, terminating on different AWS endpoints. Configure both. AWS maintenance takes one down at a time. |
| Routing | Static or dynamic (BGP). Prefer BGP. |
| Bandwidth | Roughly 1.25 Gbps per tunnel at the time of writing; larger-bandwidth tunnel options have been introduced, so check current values. On Transit Gateway, **ECMP** across multiple VPN connections aggregates bandwidth. A VGW does not do ECMP across connections. |
| Latency | Internet-dependent and variable |
| Setup time | Minutes |
| Accelerated VPN | Routes tunnels through the AWS Global Accelerator edge for a more stable path; Transit Gateway only |
| Cost | Per connection-hour plus data transfer out (check current prices) |

**When VPN is the right answer:** fast setup, bandwidth under a few Gbps, backup path for Direct Connect, branch offices, encryption required over Direct Connect (private IP VPN over a transit VIF).

**Its failure modes:** internet path quality changes, only one tunnel configured on the customer side (outage during AWS maintenance), static routes that do not fail over, MTU/MSS problems causing large packets to hang.

### 1.4 AWS Direct Connect

A **private, dedicated network connection** from your network to AWS, through a Direct Connect location (a colocation facility where AWS has routers).

```
  Your DC router --- (your circuit / partner) --- DX location: your cage/partner rack
                                                     |  cross-connect
                                                  AWS DX router
                                                     |  AWS backbone
                                                  AWS region(s)
```

**Connection types:**

| | Dedicated connection | Hosted connection |
|---|---|---|
| Provisioned by | AWS (you request a port, receive an LOA-CFA, order a cross-connect) | An AWS Direct Connect Partner |
| Speeds | 1, 10, 100 and 400 Gbps (check current list and location support) | From 50 Mbps up to 25 Gbps, partner and location dependent |
| Virtual interfaces | Many per connection (check current quota) | One per hosted connection |
| MACsec encryption | Supported on some high-speed dedicated ports | No |
| Lead time | Weeks to months (cross-connects, carriers) | Often faster, depends on partner |
| Fit | Large, steady traffic; you have presence at a DX location | Smaller needs; no colocation presence |

**Virtual interfaces (VIFs)** are VLANs with a BGP session each:

| VIF type | Reaches | Attach to |
|---|---|---|
| **Private VIF** | VPCs (private IPs) | Virtual private gateway, or Direct Connect gateway |
| **Transit VIF** | VPCs via Transit Gateway | Direct Connect gateway associated with Transit Gateways |
| **Public VIF** | AWS public endpoints (S3, DynamoDB public IPs, etc.) over the DX link | Direct (no gateway) |

**Direct Connect gateway (DXGW):** a global object. One DX connection (via a private or transit VIF to the DXGW) can reach VGWs or Transit Gateways in **many regions**. It is not a transit router between those VPCs: VPC-to-VPC traffic does not flow through it. Each association advertises an allowed-prefixes list to on-premises (with a quota per association; check current value).

**Encryption:** Direct Connect is private but **not encrypted** by default. Options: MACsec on supported dedicated ports (layer 2, line rate), or IPsec VPN over DX (private IP VPN on a transit VIF, or public VIF + VPN), or application-level TLS (usually enough, and often what auditors actually want).

### 1.5 Direct Connect resiliency models

AWS publishes resiliency recommendations (also in the **Direct Connect Resiliency Toolkit** in the console):

| Model | Layout | Protects against | Use for |
|---|---|---|---|
| **Maximum resiliency** | Separate connections terminating on separate devices in **at least two DX locations** (typically 4 connections: 2 per location) | Device failure, location failure, and a second failure during maintenance | Critical production |
| **High resiliency** | One connection at each of **two DX locations** | Device or location failure | Important production |
| **Development and test** | Two connections on separate devices in **one** location | Device failure only | Non-critical |
| Single connection | One connection | Nothing | Labs only; not recommended |

Rules of thumb:

- A **VPN backup** over the internet is a cheap safety net, but it only covers loss of DX if its bandwidth is enough for the critical traffic.
- **Same speed, same configuration** on redundant links; otherwise failover saturates the survivor.
- Diversity on your side matters too: separate carriers, separate building entries, separate routers. Two DX connections that share one fibre trench fail together.
- Test failover by shutting down a BGP session in a maintenance window. Many companies discover their backup does not work during a real outage.

### 1.6 VPN vs Direct Connect: deciding

| Requirement | Site-to-Site VPN | Direct Connect |
|---|---|---|
| Need connectivity this week | Yes | No (weeks to months) |
| Consistent latency and jitter | No | Yes |
| More than a few Gbps sustained | Hard (ECMP on TGW) | Yes |
| Lower data transfer out price | No | Yes (DX DTO rates are lower than internet rates) |
| Encryption | Built in | Add MACsec, VPN over DX or TLS |
| Up-front commitment | None | Port-hours plus circuits; contracts with carriers |
| Typical final design | Backup or branch | Primary for data centres |

A common senior answer: **start with VPN, order Direct Connect in parallel, keep VPN as backup afterwards.** Exam questions often hinge on lead time: "the company needs connectivity in one week" rules out a new dedicated DX.

### 1.7 Transit Gateway: the regional hub

Without a hub, connecting N VPCs needs N(N-1)/2 peerings, and peering is not transitive. A **Transit Gateway (TGW)** is a regional, highly available router you attach VPCs, VPNs, DX gateways, Connect (SD-WAN) attachments and peering attachments to.

| Concept | Meaning |
|---|---|
| **Attachment** | A connection of a VPC, VPN, DXGW, Connect or peering to the TGW. A VPC attachment places an ENI in one subnet per chosen AZ. |
| **TGW route table** | A routing table inside the TGW. A TGW can have many. |
| **Association** | Each attachment is associated with **exactly one** TGW route table: the table used to route traffic **coming from** that attachment. |
| **Propagation** | An attachment can propagate its routes into **one or more** route tables: makes its CIDRs reachable from attachments associated with those tables. |
| **Static and blackhole routes** | Manual routes; a blackhole route drops traffic for a prefix. |
| **Appliance mode** | Keeps both directions of a flow on the same AZ: required for stateful inspection VPCs. |
| **Sharing** | Share the TGW from the Network account to the organization with AWS RAM; workload accounts create attachments. |

**Segmentation with route tables.** Turn off default association and propagation, then build tables per segment:

```
  Attachments:        Prod VPCs     NonProd VPCs     Shared VPC      On-prem (DX/VPN)
                          |              |               |                 |
  Associated with:    RT-Prod       RT-NonProd       RT-Shared        RT-OnPrem

  Propagations into:
    RT-Prod       <- Shared, OnPrem                (Prod cannot see NonProd)
    RT-NonProd    <- Shared                        (NonProd cannot reach on-prem)
    RT-Shared     <- Prod, NonProd, OnPrem
    RT-OnPrem     <- Prod, Shared
```

Read it as: "traffic **from** an attachment is routed by its associated table; a destination is reachable only if it propagated (or has a static route) into that table." Isolation is the **absence** of routes.

**Centralised inspection.** For east-west or egress inspection, route all segments to an inspection VPC running AWS Network Firewall or third-party appliances (Professional Chapter 12), with appliance mode on that attachment. Trade-off: every inspected byte pays TGW data processing twice and firewall processing once; inspect what the threat model requires, not everything by default.

**Costs to keep in mind:** per attachment-hour and per GB processed (check current prices). A chatty microservice pair in two VPCs behind a TGW can cost more in TGW data processing than the compute. Sometimes **VPC peering** (no per-GB processing charge within an AZ, though inter-AZ data transfer still applies) or **PrivateLink** is cheaper for a single high-volume path.

### 1.8 Multi-region: TGW peering and Cloud WAN

**Inter-region TGW peering** connects TGWs in different regions (and different accounts) over the AWS backbone, encrypted. Limits that shape design:

- Peering attachments use **static routes** only: no route propagation across the peering. Each side needs static routes for the other region's prefixes.
- That is manageable for two or three regions, painful for ten.

**AWS Cloud WAN** is a managed global network built on the same technology:

| | TGW + peering | Cloud WAN |
|---|---|---|
| Scope | Regional hubs you connect yourself | One global **core network** spanning chosen regions (edge locations) |
| Configuration | Per-TGW route tables and static routes | One JSON **core network policy**: segments, attachment rules (for example "VPCs tagged `env=prod` join the prod segment"), sharing between segments |
| Cross-region routing | Static | Dynamic, automatic |
| Fit | One to three regions, fine-grained control | Many regions, many attachments, policy-driven teams |
| Cost model | Attachments + data processing | Core network edge hours + attachments + data processing (check current prices) |

Senior judgment: Cloud WAN replaces a lot of glue code, but it is a newer, more opinionated service. For a two-region company with a capable network team, TGW peering is simpler to reason about. For global footprints with frequent change, Cloud WAN's policy model pays off.

### 1.9 Hybrid DNS with Route 53 Resolver

Every VPC has the Route 53 Resolver at the VPC base address +2. It resolves public names and **private hosted zones** associated with the VPC, but on-premises servers cannot query it directly, and it does not know `corp.example.com`.

| Need | Tool |
|---|---|
| On-premises resolves AWS private names (`db.aws.example.com`) | **Inbound endpoint**: ENIs with IPs in your VPC; on-prem DNS conditionally forwards `aws.example.com` to those IPs |
| AWS resolves on-premises names (`ldap.corp.example.com`) | **Outbound endpoint** + **forwarding rule** `corp.example.com -> 10.10.0.2, 10.10.0.3` |
| Many accounts use the same rules | Create rules in the Network account, **share via AWS RAM**, associate with each VPC |
| Block malicious domains | Route 53 Resolver DNS Firewall |

```
  on-prem client --> on-prem DNS --(conditional fwd aws.example.com)--> Inbound endpoint IPs
                                                                          (shared services VPC)
  EC2 in workload VPC --> VPC resolver --(rule: corp.example.com)--> Outbound endpoint --> on-prem DNS
```

Design notes: put endpoints in at least two AZs; size for query volume (each ENI handles a limited queries per second; check current value); endpoints are billed per ENI-hour, so centralise them in one shared VPC per region rather than per account.

### 1.10 IP address planning with IPAM

Overlapping CIDRs are the most expensive network mistake to fix later. You cannot route between overlapping ranges without NAT or PrivateLink, and re-addressing a live VPC means rebuilding it.

Planning principles:

1. **Reserve a large block for AWS** that does not overlap on-premises, partners or likely acquisitions (for example `10.64.0.0/10` if on-prem uses `10.0.0.0/12`).
2. **Allocate hierarchically:** organization > region > environment > VPC.
3. **Size VPCs for growth** (/16 to /20 typical); EKS and large Lambda-in-VPC fleets eat IPs quickly. Use `100.64.0.0/10` secondary CIDRs for pod networking where appropriate.
4. **Summarise** per region so on-premises learns a few routes, not hundreds (and stays under DX prefix limits).

**Amazon VPC IP Address Manager (IPAM)** enforces this:

```
  IPAM (Network account, operating regions us-east-1, us-west-2)
   └─ Private scope
       └─ Top-level pool  10.64.0.0/10
           ├─ Regional pool us-east-1  10.64.0.0/12
           │    ├─ prod pool    10.64.0.0/13    (allocation rule: netmask /16-/20, tag env=prod)
           │    └─ nonprod pool 10.72.0.0/13
           └─ Regional pool us-west-2  10.80.0.0/12
```

Workload accounts create VPCs with `--ipv4-ipam-pool-id`; IPAM hands out the next free, non-overlapping block. IPAM also monitors utilisation and finds overlapping or unmanaged CIDRs across the organization. It has a free tier and an advanced tier with more features (check current pricing and feature split).

### 1.11 Failure modes summary

| Failure | Symptom | Design defence |
|---|---|---|
| DX location outage | All hybrid traffic down | Two DX locations (high/maximum resiliency) |
| Single tunnel configured | Outage during AWS VPN maintenance | Configure and monitor both tunnels (`TunnelState` metric) |
| Static routes on backup | VPN backup never takes over | BGP everywhere; test failover |
| Asymmetric routing through firewall | Random connection drops | TGW appliance mode; symmetric BGP policy |
| Prefix limit exceeded on a VIF | BGP session drops, total outage | Summarise routes; monitor prefix counts |
| Overlapping CIDRs after acquisition | Cannot route | IPAM from day one; private NAT or PrivateLink as fixes |
| Inbound resolver endpoint in one AZ | DNS outage on AZ failure | Two or more AZs |
| Flat TGW (one route table) | Dev can reach prod | Segmented route tables, default association off |

---

## 2. Real-world scenario

### "Meridian Manufacturing": connecting a data centre and four plants

**The company:** an industrial manufacturer moving its ERP and analytics to AWS (us-east-1, DR in us-west-2). Main data centre in Ohio; four plants with 200 Mbps internet links. Requirements from the design brief:

- ERP database replication: 2-3 Gbps sustained, latency-sensitive.
- Plants send telemetry (~50 Mbps each) and use ERP screens.
- Target: hybrid connectivity availability 99.99% for the data centre.
- Go-live of the first workload in 6 weeks.
- Prod, non-prod and a PCI-scoped payments VPC must not reach each other.

**Options for the data centre link:**

| Option | Bandwidth | Availability | Lead time | Monthly cost (relative) | Verdict |
|---|---|---|---|---|---|
| A: 4 x VPN with ECMP on TGW | ~4-5 Gbps aggregate, variable latency | Internet-dependent | Days | Low | Fails latency requirement for DB replication |
| B: One 10 Gbps DX + VPN backup | 10 Gbps | Single location is a SPOF; VPN cannot carry 3 Gbps | 6-10 weeks | Medium | Does not meet 99.99% |
| C: 2 x 10 Gbps DX at two locations (high resiliency) + VPN | 10 Gbps with one link down | Meets target with diverse carriers | 8-12 weeks | Higher | **Chosen**, with VPN bridging the first weeks |
| D: Maximum resiliency (4 x 10 Gbps) | 20 Gbps with a location down | Highest | 8-12 weeks | Highest | Over-built for current needs; revisit when DR goes active |

**Plants:** Site-to-Site VPN (two tunnels each, BGP) to the Transit Gateway; DX is not justified for 50 Mbps.

**Final design:**

| Component | Design |
|---|---|
| Data centre | 2 x 10 Gbps dedicated DX at two locations, transit VIFs to one DX gateway, associated with TGWs in us-east-1 and us-west-2; BFD on; local preference communities to prefer location 1 |
| Interim and backup | VPN to TGW from the data centre, BGP, AS_PATH prepended so DX is preferred |
| Plants | VPN per plant to TGW, BGP |
| Segmentation | TGW route tables: Prod, NonProd, PCI, Shared, OnPrem; PCI reachable only from OnPrem payment subnets and Shared |
| Multi-region | TGW peering us-east-1 <-> us-west-2 with static routes (two regions only, so Cloud WAN deferred) |
| DNS | Inbound and outbound Resolver endpoints in the Shared VPC, rules for `corp.meridian.example` shared via RAM |
| IP plan | IPAM: `10.128.0.0/10` for AWS, /12 per region, /13 per environment, VPCs /20 |

**Outcome:** first workload live in week 5 over VPN; DX in week 11. A failover test in month 4 shut down location 1's BGP: traffic moved to location 2 in under a second (BFD), with no application errors. A later acquisition's network (10.0.0.0/8 everywhere) was connected through a dedicated VPC with private NAT, without touching the IP plan.

**Lesson:** the bandwidth requirement ruled out VPN; the availability target ruled out a single DX; the timeline was solved by phasing, not by compromising the end state.

---

## 3. Commands

Network resources belong in the Network account. All commands use us-east-1 unless stated. **Transit Gateway attachments, VPN connections and Resolver endpoints bill per hour.**

### 3.1 Transit Gateway with segmentation

```bash
TGW_ID=$(aws ec2 create-transit-gateway \
  --description "core-tgw-use1" \
  --options AmazonSideAsn=64512,DefaultRouteTableAssociation=disable,DefaultRouteTablePropagation=disable,DnsSupport=enable,VpnEcmpSupport=enable \
  --tag-specifications 'ResourceType=transit-gateway,Tags=[{Key=Name,Value=core-tgw-use1}]' \
  --query "TransitGateway.TransitGatewayId" --output text)
```

- `AmazonSideAsn`: the TGW's BGP ASN; must not clash with your on-prem ASNs.
- `DefaultRouteTableAssociation=disable` / `DefaultRouteTablePropagation=disable`: no flat default table; you control segmentation.
- `VpnEcmpSupport=enable`: allows ECMP across VPN connections.

Wait until `State` is `available`:

```bash
aws ec2 describe-transit-gateways --transit-gateway-ids "$TGW_ID" \
  --query "TransitGateways[0].State" --output text
```

Attach a VPC (one subnet per AZ you want to use):

```bash
aws ec2 create-transit-gateway-vpc-attachment \
  --transit-gateway-id "$TGW_ID" \
  --vpc-id vpc-0prod1234 \
  --subnet-ids subnet-0aaa subnet-0bbb \
  --options ApplianceModeSupport=disable,DnsSupport=enable \
  --tag-specifications 'ResourceType=transit-gateway-attachment,Tags=[{Key=Name,Value=prod-app}]'
```

Route tables, association and propagation:

```bash
RT_PROD=$(aws ec2 create-transit-gateway-route-table --transit-gateway-id "$TGW_ID" \
  --tag-specifications 'ResourceType=transit-gateway-route-table,Tags=[{Key=Name,Value=rt-prod}]' \
  --query "TransitGatewayRouteTable.TransitGatewayRouteTableId" --output text)

aws ec2 associate-transit-gateway-route-table \
  --transit-gateway-route-table-id "$RT_PROD" \
  --transit-gateway-attachment-id tgw-attach-0prod

aws ec2 enable-transit-gateway-route-table-propagation \
  --transit-gateway-route-table-id "$RT_PROD" \
  --transit-gateway-attachment-id tgw-attach-0shared
```

- Association: which table routes traffic **from** `tgw-attach-0prod`.
- Propagation: puts the shared VPC's CIDR **into** `rt-prod`.

Blackhole a prefix explicitly and inspect routes:

```bash
aws ec2 create-transit-gateway-route \
  --transit-gateway-route-table-id "$RT_PROD" \
  --destination-cidr-block 10.72.0.0/13 \
  --blackhole

aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id "$RT_PROD" \
  --filters Name=state,Values=active,blackhole \
  --query "Routes[].[DestinationCidrBlock,Type,State]" --output table
```

- `--filters` is required for `search-transit-gateway-routes`.

Send VPC traffic to the TGW (in each VPC route table):

```bash
aws ec2 create-route --route-table-id rtb-0prod \
  --destination-cidr-block 10.64.0.0/10 \
  --transit-gateway-id "$TGW_ID"
```

### 3.2 Share the TGW with the organization

```bash
aws ram create-resource-share \
  --name core-tgw-use1 \
  --resource-arns arn:aws:ec2:us-east-1:999988887777:transit-gateway/tgw-0abc \
  --principals arn:aws:organizations::111111111111:organization/o-abc123 \
  --no-allow-external-principals
```

Workload accounts can then create VPC attachments to it; the Network account controls associations.

### 3.3 Site-to-Site VPN to the Transit Gateway

```bash
CGW_ID=$(aws ec2 create-customer-gateway \
  --type ipsec.1 \
  --public-ip 198.51.100.20 \
  --bgp-asn 65010 \
  --tag-specifications 'ResourceType=customer-gateway,Tags=[{Key=Name,Value=ohio-dc-fw1}]' \
  --query "CustomerGateway.CustomerGatewayId" --output text)

VPN_ID=$(aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id "$CGW_ID" \
  --transit-gateway-id "$TGW_ID" \
  --options StaticRoutesOnly=false,TunnelInsideIpVersion=ipv4 \
  --query "VpnConnection.VpnConnectionId" --output text)
```

- `--public-ip`: your device's public IP; `--bgp-asn`: your private ASN.
- `StaticRoutesOnly=false`: use BGP.
- With `--transit-gateway-id`, the VPN becomes a TGW attachment (associate/propagate it like any other).

Get a device configuration and check tunnel state:

```bash
aws ec2 get-vpn-connection-device-types \
  --query "VpnConnectionDeviceTypes[?Vendor=='Generic'].[VpnConnectionDeviceTypeId,Platform,Software]" --output table

aws ec2 get-vpn-connection-device-sample-configuration \
  --vpn-connection-id "$VPN_ID" \
  --vpn-connection-device-type-id <id-from-above> \
  --output text > vpn-config.txt

aws ec2 describe-vpn-connections --vpn-connection-ids "$VPN_ID" \
  --query "VpnConnections[0].VgwTelemetry[].[OutsideIpAddress,Status,StatusMessage]" --output table
```

### 3.4 Direct Connect (read and gateway operations)

Ordering ports involves physical work; these commands show the parts you script:

```bash
aws directconnect describe-locations \
  --query "locations[].[locationCode,locationName,availablePortSpeeds]" --output table

DXGW_ID=$(aws directconnect create-direct-connect-gateway \
  --direct-connect-gateway-name core-dxgw \
  --amazon-side-asn 64600 \
  --query "directConnectGateway.directConnectGatewayId" --output text)

aws directconnect create-direct-connect-gateway-association \
  --direct-connect-gateway-id "$DXGW_ID" \
  --gateway-id "$TGW_ID" \
  --add-allowed-prefixes-to-direct-connect-gateway cidr=10.64.0.0/12

aws directconnect describe-connections \
  --query "connections[].[connectionName,bandwidth,connectionState,location]" --output table
aws directconnect describe-virtual-interfaces \
  --query "virtualInterfaces[].[virtualInterfaceName,virtualInterfaceType,vlan,virtualInterfaceState]" --output table
```

- `describe-locations`: DX locations available from the current region, with port speeds.
- `create-direct-connect-gateway`: global object; `--amazon-side-asn` is the DXGW's ASN.
- `--gateway-id`: a TGW or VGW ID. `--add-allowed-prefixes-to-direct-connect-gateway`: the summarised prefixes advertised to on-premises (required for TGW associations).
- The DX gateway itself has no hourly charge; ports and data transfer do.

### 3.5 Inter-region TGW peering

```bash
aws ec2 create-transit-gateway-peering-attachment \
  --transit-gateway-id "$TGW_ID" \
  --peer-transit-gateway-id tgw-0west \
  --peer-account-id 999988887777 \
  --peer-region us-west-2

aws ec2 accept-transit-gateway-peering-attachment \
  --transit-gateway-attachment-id tgw-attach-0peer --region us-west-2

aws ec2 create-transit-gateway-route \
  --transit-gateway-route-table-id "$RT_PROD" \
  --destination-cidr-block 10.80.0.0/12 \
  --transit-gateway-attachment-id tgw-attach-0peer
```

Peering routes are always static; add the reverse route in us-west-2.

### 3.6 Route 53 Resolver endpoints and rules

```bash
IN_EP=$(aws route53resolver create-resolver-endpoint \
  --creator-request-id "inbound-$(date +%s)" \
  --name shared-inbound \
  --direction INBOUND \
  --security-group-ids sg-0dns \
  --ip-addresses SubnetId=subnet-0aaa SubnetId=subnet-0bbb \
  --query "ResolverEndpoint.Id" --output text)

OUT_EP=$(aws route53resolver create-resolver-endpoint \
  --creator-request-id "outbound-$(date +%s)" \
  --name shared-outbound \
  --direction OUTBOUND \
  --security-group-ids sg-0dns \
  --ip-addresses SubnetId=subnet-0aaa SubnetId=subnet-0bbb \
  --query "ResolverEndpoint.Id" --output text)

RULE_ID=$(aws route53resolver create-resolver-rule \
  --creator-request-id "corp-$(date +%s)" \
  --name corp-forward \
  --rule-type FORWARD \
  --domain-name corp.example.com \
  --resolver-endpoint-id "$OUT_EP" \
  --target-ips Ip=10.10.0.2,Port=53 Ip=10.10.0.3,Port=53 \
  --query "ResolverRule.Id" --output text)

aws route53resolver associate-resolver-rule --resolver-rule-id "$RULE_ID" --vpc-id vpc-0prod1234
```

- `--creator-request-id`: an idempotency string you choose.
- `--ip-addresses`: one entry per ENI; two subnets in different AZs. Omitting `Ip=` lets AWS pick.
- The security group must allow DNS (TCP and UDP 53) from on-premises (inbound) or to on-premises DNS (outbound).
- `--rule-type FORWARD`: send matching queries to `--target-ips`. Share the rule via RAM for other accounts.

### 3.7 IPAM

```bash
IPAM_ID=$(aws ec2 create-ipam --description "org ipam" --tier free \
  --operating-regions RegionName=us-east-1 RegionName=us-west-2 \
  --query "Ipam.IpamId" --output text)

SCOPE_ID=$(aws ec2 describe-ipams --ipam-ids "$IPAM_ID" \
  --query "Ipams[0].PrivateDefaultScopeId" --output text)

TOP_POOL=$(aws ec2 create-ipam-pool --ipam-scope-id "$SCOPE_ID" --address-family ipv4 \
  --description "aws-top" --query "IpamPool.IpamPoolId" --output text)
aws ec2 provision-ipam-pool-cidr --ipam-pool-id "$TOP_POOL" --cidr 10.64.0.0/10

USE1_POOL=$(aws ec2 create-ipam-pool --ipam-scope-id "$SCOPE_ID" --address-family ipv4 \
  --source-ipam-pool-id "$TOP_POOL" --locale us-east-1 \
  --allocation-default-netmask-length 16 \
  --description "us-east-1" --query "IpamPool.IpamPoolId" --output text)
aws ec2 provision-ipam-pool-cidr --ipam-pool-id "$USE1_POOL" --cidr 10.64.0.0/12

aws ec2 create-vpc --ipv4-ipam-pool-id "$USE1_POOL" --ipv4-netmask-length 16
```

- `--tier free`: the free IPAM tier (advanced tier adds features at a per-IP cost; check current pricing).
- `--operating-regions`: regions IPAM manages.
- `--source-ipam-pool-id` and `--locale`: a regional child pool; VPCs can only be allocated from pools with a locale.
- Provisioning is asynchronous; check `aws ec2 get-ipam-pool-cidrs --ipam-pool-id <id>` for state `provisioned` before allocating.

### 3.8 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws ec2 create-transit-gateway` | Create a regional hub |
| `aws ec2 create-transit-gateway-vpc-attachment` | Attach a VPC |
| `aws ec2 create-transit-gateway-route-table` | Create a segment table |
| `aws ec2 associate-transit-gateway-route-table` | Choose the table for traffic from an attachment |
| `aws ec2 enable-transit-gateway-route-table-propagation` | Advertise an attachment's CIDRs into a table |
| `aws ec2 create-transit-gateway-route` | Static or blackhole route |
| `aws ec2 search-transit-gateway-routes` | Inspect a TGW route table |
| `aws ec2 create-transit-gateway-peering-attachment` | Inter-region peering |
| `aws ram create-resource-share` | Share TGW, resolver rules, IPAM pools |
| `aws ec2 create-customer-gateway` / `create-vpn-connection` | Site-to-Site VPN |
| `aws ec2 get-vpn-connection-device-sample-configuration` | Device configuration file |
| `aws directconnect describe-locations` / `create-direct-connect-gateway` | DX discovery and gateway |
| `aws directconnect create-direct-connect-gateway-association` | Connect DXGW to TGW or VGW |
| `aws route53resolver create-resolver-endpoint` / `create-resolver-rule` | Hybrid DNS |
| `aws ec2 create-ipam` / `create-ipam-pool` / `provision-ipam-pool-cidr` | IP address management |

---

## 4. Hands-on lab

**Goal:** allocate three VPCs from IPAM, connect them through a Transit Gateway, and prove segmentation: prod and dev can reach shared services but not each other. Optional: add a VPN attachment and read its BGP configuration.

**Cost:** IPAM free tier is free. **Each TGW attachment is billed per hour** (three attachments plus the optional VPN; roughly cents per hour each, check current prices). Do the lab in one sitting and run the cleanup. No EC2 instances are needed: you verify segmentation from the TGW route tables.

1. Set the region: `export AWS_REGION=us-east-1`.

2. **IPAM.** Run section 3.7 up to and including the provisioning of `USE1_POOL`, but skip its final `create-vpc`. Wait until `get-ipam-pool-cidrs` shows `provisioned` for both pools.

3. **Three VPCs from IPAM**, each with one subnet in two AZs:

   ```bash
   AZ1=$(aws ec2 describe-availability-zones --query "AvailabilityZones[0].ZoneName" --output text)
   AZ2=$(aws ec2 describe-availability-zones --query "AvailabilityZones[1].ZoneName" --output text)
   for ENV in prod dev shared; do
     VPC=$(aws ec2 create-vpc --ipv4-ipam-pool-id "$USE1_POOL" --ipv4-netmask-length 16 \
       --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=lab-$ENV}]" \
       --query "Vpc.VpcId" --output text)
     CIDR=$(aws ec2 describe-vpcs --vpc-ids "$VPC" --query "Vpcs[0].CidrBlock" --output text)
     BASE=${CIDR%.0.0/16}
     S1=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block "$BASE.1.0/24" --availability-zone "$AZ1" \
       --query "Subnet.SubnetId" --output text)
     S2=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block "$BASE.2.0/24" --availability-zone "$AZ2" \
       --query "Subnet.SubnetId" --output text)
     echo "$ENV $VPC $CIDR $S1 $S2" | tee -a lab-vpcs.txt
   done
   ```

   Confirm the three CIDRs do not overlap: IPAM guaranteed it.

4. **Transit Gateway.** Create it with default association and propagation disabled (section 3.1). Poll until `available`.

5. **Attachments.** For each line in `lab-vpcs.txt`, create a VPC attachment with both subnets. Save the IDs as `ATT_PROD`, `ATT_DEV`, `ATT_SHARED`. Poll until each is `available`:

   ```bash
   aws ec2 describe-transit-gateway-vpc-attachments --filters Name=transit-gateway-id,Values="$TGW_ID" \
     --query "TransitGatewayVpcAttachments[].[TransitGatewayAttachmentId,State]" --output table
   ```

6. **Route tables.** Create `rt-prod`, `rt-dev` and `rt-shared` (section 3.1), saving their IDs as `RT_PROD`, `RT_DEV` and `RT_SHARED`. Associate each attachment with its own table.

7. **Propagations:**
   - `rt-prod` <- `ATT_SHARED`
   - `rt-dev` <- `ATT_SHARED`
   - `rt-shared` <- `ATT_PROD` and `ATT_DEV`

8. **Verify segmentation:**

   ```bash
   for RT in "$RT_PROD" "$RT_DEV" "$RT_SHARED"; do
     echo "== $RT"
     aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id "$RT" \
       --filters Name=state,Values=active \
       --query "Routes[].[DestinationCidrBlock,TransitGatewayAttachments[0].ResourceId]" --output table
   done
   ```

   Expected: `rt-prod` and `rt-dev` contain only the shared VPC's CIDR; `rt-shared` contains both prod and dev CIDRs. There is no route from prod to dev.

9. Add a blackhole route in `rt-dev` for the prod CIDR (section 3.1) and explain why it is redundant here but useful as defence in depth when someone later adds a broad propagation.

10. **Optional VPN.** Find your public IP (`curl -s https://checkip.amazonaws.com`), create a customer gateway and a VPN connection to the TGW (section 3.3), download the generic sample configuration and find the BGP ASNs, the tunnel inside addresses and the pre-shared keys. The tunnels will stay `DOWN` because no device is configured; that is expected.

11. Design exercise: write the propagation table for adding an `onprem` attachment that prod and shared may reach but dev may not.

## 5. Cleanup

Delete in dependency order. **TGW attachments and VPN connections bill per hour until deleted.**

```bash
# Optional VPN part
aws ec2 delete-vpn-connection --vpn-connection-id "$VPN_ID"
# wait until state is deleted, then:
aws ec2 delete-customer-gateway --customer-gateway-id "$CGW_ID"

# Disassociate route tables, then delete attachments
for PAIR in "$RT_PROD:$ATT_PROD" "$RT_DEV:$ATT_DEV" "$RT_SHARED:$ATT_SHARED"; do
  aws ec2 disassociate-transit-gateway-route-table \
    --transit-gateway-route-table-id "${PAIR%%:*}" --transit-gateway-attachment-id "${PAIR##*:}"
done
for ATT in "$ATT_PROD" "$ATT_DEV" "$ATT_SHARED"; do
  aws ec2 delete-transit-gateway-vpc-attachment --transit-gateway-attachment-id "$ATT"
done
# wait until attachments show 'deleted' (describe-transit-gateway-vpc-attachments)

for RT in "$RT_PROD" "$RT_DEV" "$RT_SHARED"; do
  aws ec2 delete-transit-gateway-route-table --transit-gateway-route-table-id "$RT"
done
aws ec2 delete-transit-gateway --transit-gateway-id "$TGW_ID"

# VPCs and subnets
while read ENV VPC CIDR S1 S2; do
  aws ec2 delete-subnet --subnet-id "$S1"
  aws ec2 delete-subnet --subnet-id "$S2"
  aws ec2 delete-vpc --vpc-id "$VPC"
done < lab-vpcs.txt

# IPAM (cascade deletes pools and scopes; VPC allocations are released when VPCs are deleted)
aws ec2 delete-ipam --ipam-id "$IPAM_ID" --cascade
rm -f lab-vpcs.txt vpn-config.txt
```

Propagations are removed automatically with the attachments. If `delete-ipam` fails because allocations are still being released, wait a few minutes and retry. If you created Resolver endpoints or a DX gateway while exploring section 3, delete them too (`aws route53resolver delete-resolver-endpoint`, `aws directconnect delete-direct-connect-gateway`); **Resolver endpoints bill per ENI-hour, and a DX port bills per hour from the moment it is provisioned.**

## 6. Common mistakes

- **Configuring only one VPN tunnel.** AWS maintenance will take it down. Configure both and alarm on `TunnelState`.
- **Static routes for a backup path.** They do not fail over the way you expect. Use BGP.
- **Counting on a single DX connection for production.** One device or one location is a single point of failure.
- **Forgetting DX is not encrypted.** Decide explicitly: MACsec, VPN over DX, or TLS.
- **Leaving TGW default association/propagation on** and then trying to segment. Everything already talks to everything.
- **Missing return routes.** TGW routing needs both directions, and VPC route tables need routes to the TGW.
- **No appliance mode on an inspection VPC attachment.** Asymmetric flows, dropped connections.
- **Advertising hundreds of prefixes over DX.** Exceeding the prefix limit drops the BGP session. Summarise.
- **Overlapping CIDRs** because each team picked `10.0.0.0/16`. Use IPAM from the first VPC.
- **Resolver endpoints in one AZ** or in every account. Two AZs, centralised, rules shared via RAM.
- **Underestimating lead time.** New Direct Connect takes weeks to months; plan VPN for the interim.

## 7. Review questions

1. List three ways in which Site-to-Site VPN and Direct Connect differ, and say when you would use each.
2. What is the difference between a TGW route table association and a propagation?
3. Why does a Direct Connect gateway not let two VPCs in different regions talk to each other?
4. *Scenario:* A company must connect its data centre to AWS within 5 days and later needs 8 Gbps of stable throughput with 99.99% connectivity availability. Design the phases.
5. *Scenario:* Dev VPCs must reach a shared CI VPC and the internet egress VPC but never prod. Prod must reach shared and on-premises. Write the TGW route table design.
6. *Scenario (SAP-style):* EC2 instances in 40 accounts must resolve `corp.example.com` hosted on on-premises DNS servers, with the least operational overhead. What do you do?
7. How do you make AWS prefer Direct Connect over a VPN backup for the same on-premises prefix, and how do you make on-premises prefer one of two DX locations?
8. When would you choose Cloud WAN over Transit Gateways with peering?

<details>
<summary>Answers</summary>

1. VPN runs over the internet, is quick to set up, encrypted, variable latency, limited bandwidth per tunnel. DX is a private dedicated link with consistent latency, high bandwidth, lower DTO rates, long lead time and no encryption by default. Use VPN for quick start, branches and backup; DX for data centres and heavy, steady or latency-sensitive traffic.
2. Association decides which route table is used for traffic arriving from an attachment (exactly one per attachment). Propagation inserts an attachment's routes into one or more route tables, making it a reachable destination.
3. A DXGW only routes between on-premises (VIFs) and associated gateways; it does not route between its associated VGWs/TGWs. Use TGW peering or Cloud WAN for inter-VPC traffic.
4. Phase 1: Site-to-Site VPN with BGP to a Transit Gateway (days), possibly several VPNs with ECMP. Phase 2: order two dedicated 10 Gbps DX connections at two DX locations (high resiliency) with transit VIFs to a DX gateway associated with the TGW; keep the VPN as backup with AS_PATH prepending; enable BFD; test failover.
5. Default association/propagation off. RT-Dev (associated with dev attachments): propagations from shared CI and egress VPC. RT-Prod: propagations from shared and on-prem. RT-Shared and RT-Egress: propagations from dev and prod (as needed). RT-OnPrem: propagation from prod. Optionally blackhole prod CIDRs in RT-Dev.
6. Create a Route 53 Resolver outbound endpoint in a shared services VPC (two AZs), a forwarding rule for `corp.example.com` to the on-premises DNS IPs, share the rule with the organization via AWS RAM, and associate it with each VPC (automate with IaC). The VPCs need network connectivity to on-prem through TGW/DX/VPN.
7. AWS side: same prefixes over both; AWS prefers DX-learned routes over VPN, and you can also prepend AS_PATH on the VPN. On-prem side: AWS advertises the same prefixes on both DX links; use local preference on your routers, or ask AWS to prefer one with community tags `7224:7300` (high) on the preferred VIF and `7224:7100` (low) on the other for traffic from AWS to you.
8. When the network spans many regions and attachments, changes often, and you want a central policy with segments and automatic dynamic routing between regions instead of maintaining static peering routes in many TGW route tables.

</details>

## Key takeaways

- VPN is fast and encrypted; Direct Connect is consistent and high-bandwidth. Most mature designs use DX as primary and VPN as backup.
- Understand BGP basics: longest prefix wins, AS_PATH prepending and communities steer traffic, BFD speeds failover.
- Choose a DX resiliency model deliberately: two locations for production, and test failover.
- Transit Gateway segmentation is association plus propagation; isolation is the absence of routes. Disable the default table.
- TGW peering uses static routes; Cloud WAN adds global, policy-driven routing for large footprints.
- Hybrid DNS uses Resolver inbound and outbound endpoints, centralised and shared via RAM.
- Plan IP space hierarchically with IPAM before the first VPC; overlaps are forever.

**Previous:** [Chapter 03 · Identity at Scale: IAM Identity Center and Federation](03-identity-at-scale.md) · **Next:** [Chapter 05 · Multi-Region Architecture](05-multi-region-architecture.md)
