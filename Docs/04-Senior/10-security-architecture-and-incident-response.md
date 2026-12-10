# Chapter 10 · Security Architecture and Incident Response

> **Level:** Senior · **Time:** ~5 hours · **Prerequisites:** [Chapter 02 · Multi-Account Strategy](02-multi-account-strategy.md), [Chapter 03 · Identity at Scale](03-identity-at-scale.md), [Professional Chapter 10 · Encryption with KMS](../03-Professional/10-encryption-with-kms.md), [Professional Chapter 11 · Threat Detection](../03-Professional/11-threat-detection.md), [Professional Chapter 12 · Edge Security](../03-Professional/12-edge-security-waf-shield-firewall.md), [Associate Chapter 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md)
> **Exam relevance:** SAP-C02 Domain 1 (Design Solutions for Organizational Complexity: security controls across accounts) and Domain 2 (Design for New Solutions: security); Security Specialty (SCS-C02) incident response and logging domains; Well-Architected Security pillar

## Learning objectives

By the end of this chapter you can:

- Design layered defenses and explain what each layer stops and what it misses.
- Apply zero trust principles on AWS without turning them into a slogan.
- Classify controls as preventive, detective or responsive, and decide where each belongs.
- Design the security account structure: log archive, security tooling (audit) and forensics accounts.
- Run the NIST incident response lifecycle on AWS, with roles, communications and evidence handling.
- Execute playbooks for a compromised access key, a compromised EC2 instance and a public S3 bucket from the CLI.
- Isolate resources without destroying evidence, and revoke active sessions.
- Run a blameless post-incident review that produces durable fixes.

---

## 1. Theory

### 1.1 Security architecture is about assuming failure

At Professional level you turned on GuardDuty, Security Hub, WAF and KMS. At Senior level the question changes from "which services do we enable?" to **"when (not if) a control fails, what stops the attacker next, how fast do we notice, and how do we respond?"**

Three assumptions shape a senior security design:

1. **Credentials will leak.** A developer will paste a key into a public repository, a laptop will be stolen, a CI token will be exfiltrated.
2. **Software will be vulnerable.** An unpatched library will be exploited before you patch it.
3. **People will misconfigure things.** Someone will make a bucket public or open port 22 to the world.

A design that is only safe when none of these happen is not a security design. The goal is **bounded impact and fast detection**.

### 1.2 Defense in depth

Layers, each with its own controls, so that one failure is caught by another:

```
+--------------------------------------------------------------------+
| Organization:  SCPs, RCPs, account boundaries, delegated admins     |
|  +--------------------------------------------------------------+  |
|  | Identity:  SSO + MFA, least privilege, permission boundaries  |  |
|  |  +--------------------------------------------------------+  |  |
|  |  | Edge:  CloudFront, WAF, Shield, rate limiting          |  |  |
|  |  |  +--------------------------------------------------+  |  |  |
|  |  |  | Network:  private subnets, SGs, NACLs, endpoints, |  |  |  |
|  |  |  |           Network Firewall, no public IPs         |  |  |  |
|  |  |  |  +--------------------------------------------+  |  |  |  |
|  |  |  |  | Compute: hardened AMIs, IMDSv2, patching,   |  |  |  |  |
|  |  |  |  |          Inspector, SSM instead of SSH      |  |  |  |  |
|  |  |  |  |  +--------------------------------------+  |  |  |  |  |
|  |  |  |  |  | Application: authn/z, input checks,   |  |  |  |  |  |
|  |  |  |  |  |  secrets in Secrets Manager           |  |  |  |  |  |
|  |  |  |  |  |  +--------------------------------+  |  |  |  |  |  |
|  |  |  |  |  |  | Data: KMS encryption, key      |  |  |  |  |  |  |
|  |  |  |  |  |  | policies, Block Public Access, |  |  |  |  |  |  |
|  |  |  |  |  |  | backups, Object Lock           |  |  |  |  |  |  |
|  |  |  |  |  |  +--------------------------------+  |  |  |  |  |  |
+--------------------------------------------------------------------+
   Across all layers: logging (CloudTrail, VPC Flow Logs), detection
   (GuardDuty, Security Hub, Config, Inspector), response automation
```

How to defend this in a review: for each layer, name **what it stops**, **what it does not stop** and **which other layer covers the gap**. Example: a security group stops inbound traffic from the internet, but not an attacker using a stolen IAM key against the S3 API. That gap is covered by identity controls (short-lived credentials, MFA), data controls (bucket policies with `aws:SourceVpce` or `aws:PrincipalOrgID`), and detection (GuardDuty anomalous API findings).

**When layering goes wrong:** layers that all depend on the same thing (one admin role that can disable all of them) are one layer. Make sure the controls that protect the controls (CloudTrail, GuardDuty, SCPs) are themselves protected by SCPs and live in accounts that workload teams cannot administer.

### 1.3 Zero trust on AWS

Zero trust means **no implicit trust from network location**. Being "inside the VPC" or "on the corporate network" should not grant access by itself. Every request is authenticated, authorized and evaluated in context.

| Principle | On AWS |
|---|---|
| Strong identity for every caller, human and machine | IAM Identity Center with MFA for humans; IAM roles (instance profiles, task roles, IRSA / Pod Identity) for workloads; no long-lived access keys |
| Least privilege, per request | Fine-grained IAM, ABAC with tags, permission boundaries, session policies |
| Context in every decision | Condition keys: `aws:PrincipalOrgID`, `aws:SourceVpce`, `aws:SourceIp`, `aws:MultiFactorAuthPresent`, resource tags |
| Network as one signal, not the gate | Data perimeters (Chapter 02 RCPs and SCPs) plus VPC endpoint policies |
| Application access without a VPN | AWS Verified Access (identity- and device-aware access to internal apps); VPC Lattice auth policies for service-to-service |
| Continuous verification | Short session durations, GuardDuty, CloudTrail analytics |

**Data perimeter** is the practical AWS form of zero trust for data: only **trusted identities** (your organization) access **trusted resources** (your organization's resources) from **expected networks** (your VPCs and corporate IP ranges). It is built from SCPs, RCPs, resource policies and VPC endpoint policies.

**When not to overdo it:** zero trust is a direction, not a product. Replacing every security group with identity-aware proxies in one quarter breaks things. Start where the risk is highest: human access to production, and access to sensitive data stores.

### 1.4 Preventive, detective and responsive controls

| Type | Purpose | AWS examples | Failure mode |
|---|---|---|---|
| **Preventive** | Stop the bad thing happening | SCPs, RCPs, IAM policies, permission boundaries, S3 Block Public Access, KMS key policies, security groups, Control Tower proactive controls (CloudFormation hooks) | Too strict: blocks legitimate work, teams look for workarounds. Cannot cover everything |
| **Detective** | Notice it happened | CloudTrail, GuardDuty, Security Hub, Config rules, Access Analyzer, Inspector, Macie, VPC Flow Logs | Alert fatigue; findings nobody owns |
| **Responsive** (corrective) | Contain and fix | EventBridge rules invoking Lambda or SSM Automation, Config remediation, Security Hub automation rules, incident playbooks | Auto-remediation that breaks production, or that destroys evidence |

**Decision framework: where should a rule live?**

1. If violating it is **never** legitimate and you can express it as a deny (disable CloudTrail, leave the organization, use an unapproved region): **preventive, at the organization level** (SCP or RCP).
2. If it is **usually** wrong but has exceptions (public bucket for a static website): **detective**, with an exception process and an owner.
3. If it is **wrong and low-risk to fix automatically** (a security group with 0.0.0.0/0 on port 22 in a non-network account): **responsive auto-remediation**, with notification.
4. If fixing it could break production or destroy evidence: **detective plus a human-run playbook**.

Most mature organizations put the top 10-20 invariants in SCPs and RCPs, a few hundred checks in Config and Security Hub, and auto-remediate a small, carefully chosen set.

### 1.5 Security account architecture

The security OU (Chapter 02, Chapter 14) usually holds:

```
                       Management account (no workloads, minimal access)
                                     |
            +------------------------+-------------------------+
            |                                                  |
      Security OU                                       Workload OUs
   +--------------------+----------------------+         (prod, non-prod)
   |                    |                      |
 Log Archive        Security Tooling        Forensics (optional)
 - org CloudTrail   (a.k.a. Audit)          - isolated VPC, no internet
   bucket           - delegated admin for   - receives snapshot copies
 - Config history     GuardDuty, Security   - analysis instances
 - VPC Flow Logs      Hub, Inspector, Macie,
 - Object Lock,       Detective, Access
   tight bucket       Analyzer, Config
   policy             aggregator
 - very few humans  - read-only cross-account
                      roles into all accounts
                    - IR automation
```

| Account | Who has access | Key design choices |
|---|---|---|
| **Log Archive** | Almost nobody; break-glass read for investigators | Bucket policy denies delete; S3 Object Lock (compliance or governance mode) for immutability; KMS key with restricted decrypt; lifecycle to cheaper storage; separate from the security tooling account so a compromised tooling account cannot erase history |
| **Security Tooling** | Security team | Delegated administrator for detection services so findings from every account aggregate here; cross-account read-only (and IR) roles; EventBridge rules routing findings to ticketing and paging |
| **Forensics** | IR team during incidents | Isolated network, encrypted copies of evidence, no route to production |

Why delegated administrators instead of the management account: the management account is not constrained by SCPs and should be used as little as possible.

**Central logging decisions to defend:**

- **Organization trail** for management events in every account and region; data events (S3 object, Lambda invoke) selectively, because they cost per event.
- **Retention** driven by compliance (often 1 year hot, 7 years archive) and by investigation needs (many breaches are discovered months later).
- **Security Lake** (OCSF format) or a SIEM for querying across sources; CloudTrail Lake for SQL over CloudTrail. Each has cost trade-offs; check current pricing before choosing.

### 1.6 The NIST incident response lifecycle

NIST SP 800-61 describes four phases. (A 2025 revision of SP 800-61 re-frames incident response around the NIST Cybersecurity Framework 2.0 functions; check the current revision. The four phases below remain the common working model.)

```
  +-------------+     +---------------------+     +----------------------------+     +------------------+
  | Preparation | --> | Detection & Analysis| --> | Containment, Eradication & | --> | Post-Incident    |
  |             |     |                     |     | Recovery                   |     | Activity         |
  +-------------+     +---------------------+     +----------------------------+     +------------------+
        ^                                                                                    |
        +------------------------------ lessons learned feed back -------------------------+
```

| Phase | What happens on AWS | Done well looks like |
|---|---|---|
| **Preparation** | Logging everywhere, detection services in all accounts and regions, IR roles pre-created in every account, playbooks written and tested, forensic account ready, contacts and on-call defined, AWS Support plan and security contacts set | A responder can assume an IR role in any account within minutes, with no ad-hoc permission changes |
| **Detection and analysis** | GuardDuty / Security Hub finding, billing anomaly, customer report; triage severity; scope with CloudTrail, Detective, Flow Logs | Clear severity levels; a named incident commander within 15 minutes for high severity |
| **Containment** | Deactivate keys, revoke sessions, quarantine instances, block public access, apply restrictive SCPs to an account | Short-term containment first, preserving evidence |
| **Eradication** | Remove persistence: unknown IAM users/roles/keys, modified trust policies, Lambda backdoors, new AMIs, unexpected regions | Search **all** regions and accounts the principal could reach |
| **Recovery** | Rebuild from known-good IaC and images, rotate secrets, restore data, monitor closely | Rebuild instead of "clean"; heightened monitoring for weeks |
| **Post-incident** | Blameless review, timeline, root causes, action items with owners | Action items change controls, not just "be more careful" |

**Roles during an incident:** incident commander (coordinates, decides), technical lead(s) (investigate and contain), communications lead (stakeholders, customers, regulators), scribe (timeline). Legal and privacy are involved early when personal data might be affected, because notification deadlines can be short.

**Evidence handling:** record who did what and when; take snapshots and copies before changing things; store evidence in the forensics account with restricted access; hash files; keep CloudTrail logs immutable.

### 1.7 Containment without destroying evidence

The instinct to "terminate it now" is understandable and usually wrong:

| Action | Contains? | Evidence cost |
|---|---|---|
| Terminate instance | Yes | Memory, disk (unless snapshotted), running processes all lost |
| Stop instance | Yes | Memory lost |
| Swap to quarantine security group | Mostly (see below) | None |
| Detach from load balancer / ASG | Removes from traffic | None |
| Remove instance profile + revoke role sessions | Stops credential use | None |
| Snapshot volumes | No, but preserves disk | None |

**Security group nuance:** security groups are stateful. Removing rules does **not** necessarily break **tracked connections** that are already established; they can continue until they go idle. To cut existing sessions too, combine the quarantine security group with a **network ACL deny** on the subnet (stateless, applies immediately, but affects every resource in that subnet), or isolate at a higher level (route table, Network Firewall). Plan which you will use in the playbook, not during the incident.

**Credentials already stolen:** removing an instance profile stops the instance from getting **new** credentials. Credentials already exfiltrated stay valid until they expire (up to several hours). You must also **revoke sessions**: attach a deny policy to the role with a condition on `aws:TokenIssueTime` (this is what the console's "Revoke active sessions" does), or deny with `ec2:SourceInstanceARN` for credentials issued to one specific instance.

**Memory capture:** if the threat may be memory-resident, capture memory (for example with an agent run through SSM Run Command) **before** stopping the instance. The quarantine network must still allow SSM, which is why IR-ready VPCs have SSM interface endpoints.

### 1.8 Automation: how far to go

| Level | Example | Risk |
|---|---|---|
| Notify | GuardDuty high-severity finding pages the on-call | Slow, but safe |
| Enrich | Lambda adds owner, account, tags and recent CloudTrail to the ticket | Low |
| Contain with approval | SSM Automation runbook prepared, human clicks "approve" | Low |
| Auto-contain | Public bucket gets Block Public Access within a minute; access key in a known-leaked list deactivated | Can break legitimate use; must notify |
| Auto-terminate | Instance with crypto-mining finding terminated | Destroys evidence; rarely justified |

A reasonable default: **automate notification and enrichment everywhere, auto-contain a short list of unambiguous cases, and keep destructive actions human-approved.**

### 1.9 Post-incident review

A post-incident review (postmortem) is **blameless**: it asks how the system allowed the event, not who to punish. People who fear blame hide information, and hidden information repeats incidents.

Structure:

1. **Summary:** what happened, impact (data, customers, duration), severity.
2. **Timeline:** from the first attacker action (from logs, often earlier than detection) to closure.
3. **Detection:** how it was detected, how long it took (time to detect), what should have detected it earlier.
4. **Response:** what worked, what slowed responders (missing roles, unclear playbook, missing logs).
5. **Root causes and contributing factors:** usually several (a key in a repo, no secret scanning, an over-broad policy, no alerting on unusual regions).
6. **Action items:** specific, owned, dated, and biased towards **preventive and systemic** fixes (an SCP, a pipeline check, removal of long-lived keys) rather than "remind developers".
7. **Metrics:** time to detect, time to contain, time to recover.

### 1.10 Defending a security architecture

| Reviewer question | Good answer contains |
|---|---|
| If this role's credentials leak, what is the blast radius? | Permissions of the role, SCP limits, data perimeter, session length |
| How would we know an attacker is in account X? | Which findings fire, who gets paged, in how long |
| Can an account admin turn off logging? | SCP denying CloudTrail/GuardDuty/Config changes; logs in a separate account with Object Lock |
| How do responders get access at 03:00? | Pre-provisioned IR roles, break-glass procedure, tested in the last game day |
| What is auto-remediated and why is that safe? | The list, the blast radius, the notification |
| When did we last exercise a playbook? | Date of the last tabletop or game day and what changed |

---

## 2. Real-world scenario

### Design review after an incident: "Tallowmere Logistics" and the leaked CI key

**The company:** Tallowmere Logistics, 35 AWS accounts in an organization, GuardDuty enabled in all accounts in `us-east-1` only, CloudTrail organization trail into a bucket in the management account.

**The incident:** a contractor's fork of an internal repository was made public. It contained a long-lived access key for an IAM user used by the CI system, with `AdministratorAccess` in the shared-services account. Within 11 minutes of the push, automated scanners found the key. The attacker:

1. called `sts:GetCallerIdentity` and listed IAM users;
2. created a new IAM user and access key (persistence);
3. launched 48 GPU instances in `ap-southeast-2`, a region the company never used, for cryptocurrency mining;
4. attempted to list S3 buckets in other accounts through a cross-account role trusted by shared-services.

**Detection:** GuardDuty raised nothing for the GPU instances because it was not enabled in `ap-southeast-2`. A cost anomaly alert fired 19 hours later. AWS also sent an abuse notification email about the exposed key, to a mailbox nobody monitored.

**Response (approximately 6 hours from the cost alert to containment):** the responder had to borrow an administrator's session because no IR role existed; deactivated the key; found and deleted the attacker's user only after a second sweep of IAM; terminated instances without snapshots.

**Design options considered in the review:**

| Option | What it fixes | Cost / effort | Decision |
|---|---|---|---|
| A. Delete the leaked key and rotate others | That key only | Hours | Done during the incident; not sufficient |
| B. Remove all long-lived CI keys: CI uses OIDC federation to assume roles | Whole class of leaks | 3 weeks | **Chosen** |
| C. SCP: deny all actions outside `us-east-1` and `us-west-2` (with exceptions for global services) | Attacker's free region | 1 week including testing | **Chosen** |
| D. GuardDuty, Security Hub and Config in **all** regions with delegated admin in a Security Tooling account | Blind regions | 2 weeks | **Chosen** |
| E. Move the org trail to a Log Archive account with Object Lock | Log tampering by a compromised management account | 1 week | **Chosen** |
| F. Pre-created IR roles in every account via StackSets, plus three tested playbooks | Slow, improvised response | 2 weeks plus quarterly tabletop | **Chosen** |
| G. Auto-terminate any instance in an unused region | Mining | Low | **Rejected**: option C prevents it; termination destroys evidence |
| H. Secret scanning in repositories and push protection | Leak at source | Days | **Chosen** |

**How it was defended:** the team mapped each option to the attack timeline and showed which step it would have stopped or detected, and how fast. Options B, C and H each would have prevented the incident independently; D and F would have cut detection and response from 25 hours to under 1 hour. That is defense in depth with evidence.

**Outcome:** the incident cost about $38,000 in compute (partially credited after a support case) and two weeks of engineering time. Six months later, a tabletop exercise for the same scenario reached containment in 22 minutes.

**Lesson:** the root cause was not "a contractor made a mistake". It was long-lived administrator keys, unmonitored regions and no prepared response. Fix the system, not the person.

---

## 3. Commands

Run these from the **security tooling account** through a pre-created IR role that can be assumed into the affected account, or directly in the affected account in the lab. All examples use `us-east-1`. Placeholders: account `111122223333`, forensics account `444455556666`.

### 3.1 Assume the incident response role

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::111122223333:role/IncidentResponder \
  --role-session-name ir-2026-0042-alice \
  --duration-seconds 3600
```

- `--role-session-name`: include the incident ID and your name; it appears in every CloudTrail event you cause, which keeps the evidence trail clean.
- Export the returned `AccessKeyId`, `SecretAccessKey` and `SessionToken`, or use a named profile with `role_arn` and `source_profile`.

### 3.2 Playbook: compromised access key

**Step 1: identify the key and its owner.**

```bash
aws iam get-access-key-last-used --access-key-id AKIAEXAMPLEKEY123456
aws iam list-access-keys --user-name ci-deployer
```

- `get-access-key-last-used`: owning user, last service, region and date. A key you believed unused that was used yesterday is a strong signal.

**Step 2: deactivate (do not delete yet; deletion loses the link between key and evidence).**

```bash
aws iam update-access-key --user-name ci-deployer \
  --access-key-id AKIAEXAMPLEKEY123456 --status Inactive
```

**Step 3: deny everything for the user, including any temporary credentials it already created.**

```bash
cat > deny-all.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{"Effect": "Deny", "Action": "*", "Resource": "*"}]
}
EOF
aws iam put-user-policy --user-name ci-deployer \
  --policy-name ir-quarantine --policy-document file://deny-all.json
```

- Deactivating the key stops new requests signed with it, but session credentials obtained earlier with `sts:GetSessionToken` or `GetFederationToken` can remain valid; an explicit deny on the user also applies to those sessions. AWS also provides a managed policy for this (`AWSCompromisedKeyQuarantine` with a version suffix; check the current name).
- If the user has a console password: `aws iam delete-login-profile --user-name ci-deployer`.

**Step 4: find what the key did.**

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIAEXAMPLEKEY123456 \
  --start-time 2026-12-01T00:00:00Z \
  --query 'Events[].[EventTime,EventName,EventSource,Username]' --output table
```

- `lookup-events` covers 90 days of management events **in the region you call**; run it in every region (attackers like unused regions), or query the organization trail in Athena or CloudTrail Lake for a single view.
- Look for persistence: `CreateUser`, `CreateAccessKey`, `CreateLoginProfile`, `AttachUserPolicy`, `UpdateAssumeRolePolicy`, `CreateRole`, `RunInstances`, `CreateFunction`, `PutBucketPolicy`.

**Step 5: sweep for persistence in all regions.**

```bash
aws iam list-users --query 'Users[?CreateDate>=`2026-12-01`].[UserName,CreateDate]'
aws iam list-roles --query 'Roles[?CreateDate>=`2026-12-01`].[RoleName,CreateDate]'

for r in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  echo "== $r"
  aws ec2 describe-instances --region "$r" \
    --filters Name=instance-state-name,Values=pending,running \
    --query 'Reservations[].Instances[].[InstanceId,InstanceType,LaunchTime]' --output text
done
```

### 3.3 Playbook: revoke active role sessions

When a role's temporary credentials were stolen (for example from an instance), deny every session issued before now:

```bash
NOW=$(date -u +%Y-%m-%dT%H:%M:%SZ)
cat > revoke.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {"DateLessThan": {"aws:TokenIssueTime": "$NOW"}}
  }]
}
EOF
aws iam put-role-policy --role-name app-web-role \
  --policy-name AWSRevokeOlderSessions --policy-document file://revoke.json
```

- Legitimate callers simply obtain new credentials; instances refresh from the metadata service, but may see errors until they do.
- To target only credentials issued to one instance, use a deny with `"StringEquals": {"ec2:SourceInstanceARN": "arn:aws:ec2:us-east-1:111122223333:instance/i-0abc123def4567890"}` instead.

### 3.4 Playbook: compromised EC2 instance

**Step 1: record the state and tag it.**

```bash
I=i-0abc123def4567890
aws ec2 describe-instances --instance-ids $I > evidence-$I-describe.json
aws ec2 create-tags --resources $I \
  --tags Key=ir-status,Value=quarantined Key=ir-case,Value=IR-2026-0042
```

**Step 2: protect it from accidental termination and from shutting itself down.**

```bash
aws ec2 modify-instance-attribute --instance-id $I --disable-api-termination
aws ec2 modify-instance-attribute --instance-id $I --instance-initiated-shutdown-behavior stop
```

**Step 3: remove it from traffic and from automatic replacement.**

```bash
aws autoscaling detach-instances --instance-ids $I \
  --auto-scaling-group-name web-asg --no-should-decrement-desired-capacity

aws elbv2 deregister-targets \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:111122223333:targetgroup/web-tg/0123456789abcdef \
  --targets Id=$I
```

- `--no-should-decrement-desired-capacity`: the ASG launches a healthy replacement, so service capacity recovers while you investigate.
- Detaching first stops the ASG from terminating the instance as "unhealthy" and destroying evidence.

**Step 4: quarantine security group (no inbound, no outbound).**

```bash
VPC=$(aws ec2 describe-instances --instance-ids $I \
  --query 'Reservations[0].Instances[0].VpcId' --output text)
QSG=$(aws ec2 create-security-group --group-name ir-quarantine \
  --description "IR quarantine - no traffic" --vpc-id $VPC \
  --query GroupId --output text)
aws ec2 revoke-security-group-egress --group-id $QSG \
  --ip-permissions '[{"IpProtocol":"-1","IpRanges":[{"CidrIp":"0.0.0.0/0"}]}]'

aws ec2 modify-instance-attribute --instance-id $I --groups $QSG
```

- A new security group has no inbound rules and one allow-all outbound rule; `revoke-security-group-egress` removes it.
- `--groups` **replaces** all security groups on the instance's primary ENI. Instances with several ENIs need `aws ec2 modify-network-interface-attribute --network-interface-id <eni> --groups $QSG` per ENI.
- Remember 1.7: existing tracked connections may survive. Add a network ACL deny if you must cut them immediately. If you need SSM for memory capture, allow HTTPS egress only to the SSM interface endpoints' security group instead of revoking all egress.

**Step 5: cut its AWS credentials.**

```bash
ASSOC=$(aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values=$I \
  --query 'IamInstanceProfileAssociations[0].AssociationId' --output text)
aws ec2 disassociate-iam-instance-profile --association-id $ASSOC
```

Then revoke sessions already issued to it (3.3, the `ec2:SourceInstanceARN` variant).

**Step 6: forensic snapshots and sharing to the forensics account.**

```bash
aws ec2 create-snapshots \
  --instance-specification InstanceId=$I,ExcludeBootVolume=false \
  --description "IR-2026-0042 forensic $I" \
  --copy-tags-from-source volume \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=ir-case,Value=IR-2026-0042}]'

aws ec2 modify-snapshot-attribute --snapshot-id snap-0123456789abcdef0 \
  --attribute createVolumePermission --operation-type add --user-ids 444455556666
```

- `create-snapshots` takes crash-consistent snapshots of all attached volumes at the same point in time.
- Snapshots encrypted with the AWS managed key `aws/ebs` **cannot be shared**. Use a customer managed KMS key whose key policy allows the forensics account, or copy the snapshot re-encrypted with such a key (`aws ec2 copy-snapshot --kms-key-id ...`) before sharing. Build this into Preparation, not the incident.

**Step 7: only after evidence is captured and the investigation lead agrees:** stop or terminate, and rebuild from known-good IaC and images.

### 3.5 Playbook: public S3 bucket

**Step 1: confirm exposure.**

```bash
B=customer-exports-prod
aws s3api get-bucket-policy-status --bucket $B
aws s3api get-public-access-block --bucket $B
aws s3api get-bucket-acl --bucket $B
aws s3api get-bucket-policy --bucket $B --query Policy --output text
```

- `get-bucket-policy-status` returns `"IsPublic": true` when the bucket policy grants public access.
- `get-public-access-block` errors with `NoSuchPublicAccessBlockConfiguration` if none is set at bucket level; also check the account level (below).

**Step 2: contain.**

```bash
aws s3api put-public-access-block --bucket $B \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3control get-public-access-block --account-id 111122223333
aws s3control put-public-access-block --account-id 111122223333 \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

- `RestrictPublicBuckets` and `IgnorePublicAcls` take effect immediately without deleting the offending policy or ACL, so the evidence of what was public stays in place.
- Applying the account-level block can break buckets that are legitimately public (static sites served directly from S3). Check first; prefer CloudFront with OAC for those.

**Step 3: scope what was accessed.** Who read objects while it was public depends on what logging existed: CloudTrail **data events** for S3 or S3 server access logs. Without either, you cannot prove what was or was not downloaded, which matters for breach notification. This is a Preparation decision for buckets holding sensitive data.

```bash
aws accessanalyzer list-analyzers --query 'analyzers[].[name,type,arn]'
aws accessanalyzer list-findings --analyzer-arn <analyzer-arn> \
  --filter '{"resourceType": {"eq": ["AWS::S3::Bucket"]}, "status": {"eq": ["ACTIVE"]}}'
```

- IAM Access Analyzer lists buckets (and other resources) shared outside your zone of trust; use it to check that no other bucket is exposed the same way.

### 3.6 Detection: GuardDuty findings and routing

```bash
DET=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)

aws guardduty list-findings --detector-id $DET \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}'

aws guardduty get-findings --detector-id $DET --finding-ids <finding-id> \
  --query 'Findings[].[Type,Severity,Resource.ResourceType,Title]'

aws guardduty create-sample-findings --detector-id $DET \
  --finding-types UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS
```

- `--finding-criteria`: severity 7 and above is "High" (check current severity bands).
- `create-sample-findings`: generates clearly labelled sample findings to test routing and playbooks without a real attack.

Route high-severity findings to an SNS topic with EventBridge:

```bash
aws events put-rule --name guardduty-high \
  --event-pattern '{"source":["aws.guardduty"],"detail-type":["GuardDuty Finding"],"detail":{"severity":[{"numeric":[">=",7]}]}}'

aws events put-targets --rule guardduty-high \
  --targets Id=sns,Arn=arn:aws:sns:us-east-1:111122223333:security-paging
```

The SNS topic's access policy must allow `events.amazonaws.com` to publish.

### 3.7 Command reference

| Command | Purpose |
|---|---|
| `aws sts assume-role --role-session-name <case-name>` | Enter an account as a responder with a traceable session |
| `aws iam get-access-key-last-used` / `list-access-keys` | Identify a key's owner and recent use |
| `aws iam update-access-key --status Inactive` | Deactivate a key |
| `aws iam put-user-policy` / `put-role-policy` (deny, `aws:TokenIssueTime`) | Quarantine a user, revoke role sessions |
| `aws iam delete-login-profile` | Remove console access |
| `aws cloudtrail lookup-events --lookup-attributes AttributeKey=AccessKeyId,...` | What a key did (per region, 90 days) |
| `aws ec2 modify-instance-attribute --disable-api-termination` / `--groups` | Protect and isolate an instance |
| `aws autoscaling detach-instances`, `aws elbv2 deregister-targets` | Remove an instance from service |
| `aws ec2 create-security-group`, `revoke-security-group-egress` | Build a quarantine group |
| `aws ec2 disassociate-iam-instance-profile` | Stop new credential issue to an instance |
| `aws ec2 create-snapshots`, `modify-snapshot-attribute` | Forensic snapshots and sharing |
| `aws s3api get-bucket-policy-status`, `put-public-access-block` | Confirm and contain public buckets |
| `aws s3control put-public-access-block` | Account-level Block Public Access |
| `aws accessanalyzer list-findings` | Externally shared resources |
| `aws guardduty list-findings` / `get-findings` / `create-sample-findings` | Detection and testing |
| `aws events put-rule` / `put-targets` | Route findings to responders |

---

## 4. Hands-on lab

**Goal:** run three playbooks end to end against resources you create, and write an incident report.

**Cost:** one `t3.micro` instance and one small EBS snapshot for under an hour (Free Tier eligible for many accounts), an S3 bucket, a few CloudTrail lookups (free). GuardDuty is optional; it has a free trial for new detectors, then bills by volume analysed.

**Part A: compromised access key**

1. Create a "victim" user and key:

   ```bash
   aws iam create-user --user-name ir-lab-victim
   aws iam attach-user-policy --user-name ir-lab-victim \
     --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
   aws iam create-access-key --user-name ir-lab-victim
   ```

2. Act as the "attacker" in a second terminal with the new key in `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`: run `aws sts get-caller-identity`, `aws iam list-users` and `aws s3 ls`.
3. Back as yourself, run 3.2 steps 1-3. In the attacker terminal, confirm calls now fail.
4. After 10-15 minutes (CloudTrail delivery delay), run the `lookup-events` command from 3.2 step 4 and build a timeline of the attacker's calls.

**Part B: compromised EC2 instance**

5. Launch the "victim" instance in the default VPC:

   ```bash
   AMI=$(aws ssm get-parameter \
     --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
     --query Parameter.Value --output text)
   I=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ir-lab-victim}]' \
     --query 'Instances[0].InstanceId' --output text)
   aws ec2 wait instance-running --instance-ids $I
   ```

6. Run 3.4 steps 1, 2, 4 and 6 (skip the ASG and target group in step 3, and skip step 5 since there is no instance profile). Use `aws ec2 create-snapshots` without sharing, unless you have a second account.
7. Verify: `aws ec2 describe-instances --instance-ids $I --query 'Reservations[0].Instances[0].SecurityGroups'` shows only `ir-quarantine`, and `aws ec2 describe-snapshots --filters Name=tag:ir-case,Values=IR-2026-0042` lists the snapshot.

**Part C: public S3 bucket (simulated)**

8. Create a bucket. **Do not make it public.** Instead, practise the detection and containment commands on it:

   ```bash
   aws s3 mb s3://ir-lab-111122223333
   aws s3api get-bucket-policy-status --bucket ir-lab-111122223333
   aws s3api put-public-access-block --bucket ir-lab-111122223333 \
     --public-access-block-configuration \
     BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
   aws s3control get-public-access-block --account-id 111122223333
   ```

   `get-bucket-policy-status` errors with `NoSuchBucketPolicy` because no policy exists; note that this is the "not public through policy" answer.

**Part D (optional): detection pipeline**

9. If GuardDuty is enabled, generate a sample finding (3.6), create the EventBridge rule to an SNS topic subscribed to your email, and time how long the email takes.

**Part E: write it up**

10. Write a one-page post-incident review for Part A using the structure in 1.9: timeline, time to detect (you can assume it was a GuardDuty finding), time to contain, root causes, and three action items that are **preventive** (for example: no IAM users with long-lived keys, SCP region restriction, secret scanning).

## 5. Cleanup

```bash
# Part A
aws iam delete-user-policy --user-name ir-lab-victim --policy-name ir-quarantine
aws iam detach-user-policy --user-name ir-lab-victim \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam list-access-keys --user-name ir-lab-victim --query 'AccessKeyMetadata[].AccessKeyId' --output text
aws iam delete-access-key --user-name ir-lab-victim --access-key-id <key-id>
aws iam delete-user --user-name ir-lab-victim

# Part B (termination protection must be removed first)
aws ec2 modify-instance-attribute --instance-id $I --no-disable-api-termination
aws ec2 terminate-instances --instance-ids $I
aws ec2 wait instance-terminated --instance-ids $I
aws ec2 delete-security-group --group-name ir-quarantine
for s in $(aws ec2 describe-snapshots --owner-ids self \
  --filters Name=tag:ir-case,Values=IR-2026-0042 --query 'Snapshots[].SnapshotId' --output text); do
  aws ec2 delete-snapshot --snapshot-id $s
done

# Part C
aws s3 rb s3://ir-lab-111122223333 --force

# Part D (only if created)
aws events remove-targets --rule guardduty-high --ids sns
aws events delete-rule --name guardduty-high
aws guardduty archive-findings --detector-id $DET --finding-ids <sample-finding-ids>
# aws guardduty delete-detector --detector-id $DET   # only if you enabled GuardDuty just for this lab

rm -f deny-all.json revoke.json evidence-*.json
```

- The security group can only be deleted after the instance is fully terminated.
- Leave the account-level Block Public Access on unless you have a reason not to.
- If you enabled GuardDuty only for this lab, deleting the detector stops charges after the trial; in a real account, leave it on everywhere.

## 6. Common mistakes

- **Terminating a compromised instance immediately,** destroying memory and disk evidence.
- **Deactivating the key but not revoking sessions,** leaving stolen temporary credentials valid for hours.
- **Investigating only the main region.** Attackers use regions you never look at.
- **Detection services enabled in some regions or accounts only.**
- **Logs in an account the attacker can reach,** without Object Lock or deny-delete policies.
- **No IR roles prepared,** so responders improvise permissions during the incident.
- **Encrypting EBS with the AWS managed key everywhere,** then discovering snapshots cannot be shared with the forensics account.
- **Auto-remediating destructive actions** without notification or evidence capture.
- **Assuming a security group change cuts existing connections.**
- **No S3 data events or access logs on sensitive buckets,** so the scope of a data exposure cannot be determined.
- **Postmortems that blame a person** and produce "be more careful" as the action item.
- **Playbooks that were never exercised,** with stale commands and missing permissions.

## 7. Review questions

1. Give one preventive, one detective and one responsive control for "S3 buckets must not be public", and explain when the responsive one is appropriate.
2. *Scenario:* GuardDuty reports `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` for the role of an instance in an Auto Scaling group. List your containment steps in order, and explain why you detach the instance from the ASG before anything else.
3. *Scenario:* You deactivated a leaked access key, but CloudTrail shows API calls from the attacker continuing for another 40 minutes. What explains this and how do you stop it?
4. Why should the Log Archive account be separate from the Security Tooling account, and what controls protect it?
5. *Scenario:* A forensic analyst cannot create a volume from a snapshot you shared with the forensics account. The volume was encrypted by default. What is wrong, and how should this be prepared in advance?
6. What are the NIST incident response phases, and which one most determines how fast you contain an incident?
7. What does zero trust mean on AWS in practice, and what is a data perimeter?
8. *Scenario:* After an incident, the draft postmortem's main action item is "remind all engineers not to commit secrets". How would you improve it?

<details>
<summary>Answers</summary>

1. Preventive: account-level S3 Block Public Access, protected by an SCP denying `s3:PutAccountPublicAccessBlock` changes. Detective: Config rule or Security Hub control for public buckets, IAM Access Analyzer. Responsive: EventBridge plus Lambda or SSM Automation applying Block Public Access to the bucket and notifying the owner. Appropriate when there is no legitimate reason for public buckets in that account (no static sites served directly from S3), so automatic containment cannot break intended use.
2. Detach from the ASG (keeping desired capacity) and deregister from target groups; enable termination protection; apply the quarantine security group (and NACL if needed); disassociate the instance profile and revoke sessions for that instance (`ec2:SourceInstanceARN` deny or `aws:TokenIssueTime` deny on the role); capture memory if needed and take snapshots; then investigate CloudTrail for what the stolen credentials did. Detach first because the ASG may terminate an instance that fails health checks after isolation, destroying the evidence.
3. The attacker used the key to create temporary credentials (for example `GetSessionToken`, or assumed a role) or created a new key or user for persistence. Attach an explicit deny-all policy to the user (applies to its sessions), revoke sessions on any roles it assumed with an `aws:TokenIssueTime` deny, and search CloudTrail for `CreateAccessKey`, `CreateUser` and `AssumeRole` to remove persistence.
4. If the tooling account (which has broad cross-account roles and many users) is compromised, the attacker must not be able to delete the evidence. Controls: minimal human access, bucket policies denying deletes, S3 Object Lock, a restricted KMS key, SCPs preventing changes to the trail and bucket, and separate administration.
5. The snapshot is encrypted with the AWS managed key `aws/ebs`, which cannot be shared across accounts. Copy it with a customer managed key whose key policy grants the forensics account, then share the copy. In advance: use a customer managed key for EBS default encryption (or have an IR key ready) with the forensics account in its key policy, and test the procedure.
6. Preparation; detection and analysis; containment, eradication and recovery; post-incident activity. Preparation determines speed: pre-created IR roles, logging, playbooks and practice are what make containment take minutes instead of hours.
7. No implicit trust from network location: every request is authenticated and authorized with context, with short-lived credentials and least privilege. A data perimeter is a set of preventive controls (SCPs, RCPs, resource and VPC endpoint policies) ensuring only trusted identities access trusted resources from expected networks.
8. Replace it with systemic, owned and dated actions: secret scanning with push protection in all repositories; remove long-lived keys by moving CI to OIDC federation; an SCP that denies creating IAM user access keys outside a break-glass process; alerting on key use from unusual locations. Keep it blameless: the system allowed the secret to be committed and to work.

</details>

## Key takeaways

- Design for credentials leaking, software being vulnerable and people misconfiguring; aim for bounded impact and fast detection.
- Defense in depth means each layer covers another's gaps, and the controls that protect the controls are themselves protected.
- Put invariants in preventive organization policies, broad checks in detective tooling, and auto-remediate only unambiguous, non-destructive cases.
- Keep logs in a separate, locked-down Log Archive account and run detection from a Security Tooling account with delegated administration, in all regions.
- Preparation decides incident outcomes: IR roles, playbooks, shareable encryption keys, data event logging and practice.
- Contain first without destroying evidence: detach, isolate, cut credentials, revoke sessions, snapshot; terminate last.
- Run blameless post-incident reviews that produce preventive, systemic action items.

**Previous:** [Chapter 09 · Quotas, Limits and Scaling at Scale](09-quotas-limits-and-scaling.md) · **Next:** [Chapter 11 · Governance and Compliance](11-governance-and-compliance.md)
