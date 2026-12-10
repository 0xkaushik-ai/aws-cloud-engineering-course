# Chapter 10 · Encryption with KMS

> **Level:** Professional · **Time:** ~4 hours · **Prerequisites:** [Associate 14 · IAM in Depth](../02-Associate/14-iam-in-depth.md), [Associate 09 · S3 Advanced](../02-Associate/09-s3-advanced.md), [Associate 06 · RDS in Depth and Aurora](../02-Associate/06-rds-in-depth-and-aurora.md), [Chapter 09 · Secrets and Configuration](09-secrets-and-configuration.md)
> **Exam relevance:** SCS-C02 Domain 5 (Data Protection: encryption at rest and in transit, key management) and Domain 4 (IAM: key policies and grants); DOP-C02 Domain 6 (Security and Compliance); also tested on SAA-C03 and DVA-C02

## Learning objectives

By the end of this chapter you can:

- Explain envelope encryption and why KMS never encrypts your large data directly.
- Choose between AWS owned, AWS managed and customer managed keys, and justify the choice.
- Write a key policy, understand how it combines with IAM policies, and use grants for temporary delegated access.
- Tell symmetric, asymmetric and HMAC keys apart, and pick the right one for encryption, signing or MACs.
- Configure automatic and on-demand rotation, and explain what rotation does and does not change.
- Use multi-Region keys for cross-Region workloads, and explain their trade-offs.
- Encrypt and decrypt with `encrypt`, `decrypt` and `generate-data-key` from the CLI.
- Enforce encryption at rest for S3, EBS and RDS, and encryption in transit with ACM and TLS.
- Decide between KMS, CloudHSM and external key stores, and handle key deletion safely.

---

## 1. Theory

### 1.1 Why a key management service at all

Encryption algorithms are the easy part; AES-256 is public, fast and unbroken. The hard part is the **key**: where it lives, who can use it, who used it when, how it is rotated, and how you make sure it is never lost or leaked. If a key sits in an environment variable or a config file, anyone who reads that file reads all your data.

**AWS Key Management Service (KMS)** solves this by keeping keys inside hardware security modules (HSMs) that AWS operates. Key material for KMS keys **never leaves the HSMs in plaintext**. You never see the key; you send data (or a data key) to KMS and ask it to perform a cryptographic operation on your behalf. Every request is:

- **Authenticated and authorized** by IAM and the key policy.
- **Logged** in CloudTrail (who, which key, which operation, which encryption context).
- **Regional**: a KMS key lives in one Region (multi-Region keys are a special case, section 1.7).

**Analogy:** KMS is a bank vault with a clerk. You never get the master key to the vault. You hand the clerk a sealed envelope and say "lock this" or "unlock this", the clerk checks your ID against a list, does it, and writes your name in a ledger.

### 1.2 Envelope encryption

KMS's `Encrypt` API accepts at most **4 KB** of plaintext. That is enough for a password or a data key, not for a 2 GB backup. And sending every byte of your data across the network to KMS would be slow and expensive. The answer is **envelope encryption**:

```
            ┌──────────────── KMS (HSM) ─────────────────┐
            │   KMS key (never leaves)                   │
            │        │                                   │
 GenerateDataKey ──► generates random 256-bit data key   │
            │        │                                   │
            │        ├─► plaintext data key ─────────────┼──► your app (in memory only)
            │        └─► data key encrypted under KMS key┼──► your app
            └────────────────────────────────────────────┘

 your app:  ciphertext = AES-GCM(plaintext data key, your 2 GB file)
            store  [ encrypted data key | ciphertext ]   together
            wipe   plaintext data key from memory

 to decrypt: send the encrypted data key to KMS Decrypt ─► plaintext data key
             decrypt the file locally, wipe the key again
```

| Layer | What it is | Where it lives |
|---|---|---|
| **KMS key** (root key, formerly "CMK") | Key-encryption key | Inside KMS HSMs only |
| **Data key** | Data-encryption key, unique per object/volume/file | Encrypted copy stored next to the data; plaintext only in memory |
| **Data** | Your file, volume or object | Anywhere, encrypted |

Why it works:

- **Performance:** bulk encryption happens locally with a fast symmetric cipher; KMS sees only 32-byte keys.
- **Blast radius:** each object has its own data key. Leaking one data key exposes one object.
- **Central control:** disable the KMS key and every data key it protects becomes undecryptable, instantly.
- **Re-keying is cheap:** rotating the KMS key does not require re-encrypting terabytes of data (section 1.6).

This is exactly what S3 (SSE-KMS), EBS, RDS, DynamoDB, Secrets Manager and most other AWS services do under the hood. In your own code, use the **AWS Encryption SDK** or a vetted library rather than hand-rolling envelope encryption.

`GenerateDataKeyWithoutPlaintext` returns only the encrypted data key. Use it when one component prepares keys and a different, later component will encrypt (it asks KMS to decrypt the data key when needed).

### 1.3 Encryption context

Every symmetric encrypt call can carry an **encryption context**: a set of non-secret key-value pairs, for example `{"tenant":"acme","purpose":"invoices"}`. It is cryptographically bound to the ciphertext (as additional authenticated data). Decrypt fails unless the **exact same context** is supplied.

Encryption context gives you three things:

1. **Integrity:** a ciphertext from tenant A cannot be swapped in and decrypted as tenant B.
2. **Audit:** the context appears in CloudTrail, so logs say *what* was decrypted, not only *that* something was.
3. **Authorization:** key policies can require it with conditions such as `kms:EncryptionContext:tenant`.

AWS services set their own context (for example, S3 uses the object ARN, EBS uses the volume ID). Never put secrets in the context: it is logged in plaintext.

### 1.4 Who owns the key: three types

| | **AWS owned keys** | **AWS managed keys** | **Customer managed keys** |
|---|---|---|---|
| Visible in your account | No | Yes (`aws/s3`, `aws/ebs`, `aws/rds`...) | Yes |
| Who creates it | AWS, shared across accounts | AWS, on first use of a service in your account | You |
| Key policy | Not visible, not editable | Visible, **not editable** | Fully yours |
| Grants, cross-account use | No | No cross-account use | Yes |
| Rotation | AWS decides | Automatic, every year, cannot change | Optional automatic (configurable period) and on-demand |
| Disable / delete | No | No | Yes |
| CloudTrail logs of use | No | Yes | Yes |
| Monthly key cost | None | None (request charges may apply) | Monthly fee per key plus requests (check current price) |
| Example | SSE-S3 default bucket encryption, DynamoDB default | EBS default `aws/ebs` | `alias/payments-prod` |

How to choose:

- **AWS owned:** fine when you only need "encrypted at rest" ticked and do not need audit or control.
- **AWS managed:** you get CloudTrail visibility with no management work, but you cannot restrict who uses it beyond IAM permissions on the service, cannot share snapshots encrypted with it across accounts, and cannot disable it.
- **Customer managed:** required when you need to **share encrypted resources across accounts**, control the key policy, require encryption context, separate duties (key admins vs key users), rotate on your schedule, or have the option to make data unreadable by disabling the key ("crypto-shredding").

**Exam pattern:** "share an encrypted RDS or EBS snapshot with another account" always needs a customer managed key, because you cannot grant another account access to an AWS managed key. Re-encrypt by copying the snapshot with a customer managed key, then share both the snapshot and the key.

### 1.5 Key policies, IAM policies and grants

Every KMS key has exactly one **key policy**, a resource-based policy. It is the root of trust: **no principal, not even the account root, can use a key unless the key policy allows it**, directly or by delegating to IAM.

The default key policy created by the console and by `create-key` without a policy contains this statement:

```json
{
  "Sid": "Enable IAM User Permissions",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
  "Action": "kms:*",
  "Resource": "*"
}
```

This does not mean "only the root user". It means "this account may use IAM policies to grant access to this key". Remove this statement and IAM policies alone no longer work for that key.

```
 Request: role/app calls kms:Decrypt on key K
      │
      ├── Key policy allows role/app directly?                   ──► allowed (if no explicit deny)
      ├── Key policy delegates to account AND IAM policy allows? ──► allowed
      ├── A grant on key K for role/app covering Decrypt?        ──► allowed
      └── otherwise                                              ──► AccessDenied
 Any explicit Deny (key policy, IAM, SCP, boundary) wins.
```

A well-designed key policy separates duties:

| Statement | Principals | Actions |
|---|---|---|
| Key administrators | `role/kms-admins` | `kms:Create*`, `Describe*`, `Enable*`, `List*`, `Put*`, `Update*`, `Revoke*`, `Disable*`, `Get*`, `Delete*`, `TagResource`, `UntagResource`, `ScheduleKeyDeletion`, `CancelKeyDeletion`, `RotateKeyOnDemand` |
| Key users | `role/app` | `kms:Encrypt`, `Decrypt`, `ReEncrypt*`, `GenerateDataKey*`, `DescribeKey` |
| Services that create grants | `role/app` | `kms:CreateGrant`, `ListGrants`, `RevokeGrant` with condition `kms:GrantIsForAWSResource = true` |

Administrators can manage but not use the key; users can use but not delete it. Useful condition keys:

| Condition key | Use |
|---|---|
| `kms:ViaService` | Allow use only through a service, e.g. `s3.us-east-1.amazonaws.com` |
| `kms:CallerAccount` | Restrict to callers from one account (used in AWS managed key policies) |
| `kms:EncryptionContext:<key>` | Require a specific context value |
| `kms:GrantIsForAWSResource` | Allow `CreateGrant` only when an AWS service (EBS, RDS) asks |
| `aws:PrincipalOrgID` | Allow every principal in your organization |

**Grants** are a second, lightweight authorization mechanism. A grant gives one grantee principal a set of operations on one key, optionally with constraints (an encryption context). Grants are created and revoked by API, take effect quickly (eventual consistency, usable immediately with a **grant token**), and do not require editing the key policy. AWS services use them constantly: when you attach an encrypted EBS volume, EC2 creates a grant so the host can decrypt the volume's data key, and retires it on detach.

| | Key policy | IAM policy | Grant |
|---|---|---|---|
| Attached to | The key | The principal | The key (as a separate object) |
| Typical use | Root of trust, admin/user split, cross-account | Day-to-day permissions within the account | Temporary, programmatic, service delegation |
| Size limit | Yes (check current limit) | Normal IAM limits | Many grants per key (check current quota) |
| Removal | Edit policy | Edit policy | `retire-grant` or `revoke-grant` |

**Cross-account use** needs both sides: the key policy in account A must allow account B (or a role in it), and an IAM policy in account B must allow its principal to use the key ARN. Cross-account callers must use the **key ARN**, not an alias.

### 1.6 Symmetric, asymmetric and HMAC keys

| Key type | Key spec examples | Key usage | Notes |
|---|---|---|---|
| **Symmetric** (default) | `SYMMETRIC_DEFAULT` (AES-256-GCM) | `ENCRYPT_DECRYPT` | Key never leaves KMS. Used by all AWS service integrations. The right answer 95% of the time |
| **Asymmetric RSA** | `RSA_2048`, `RSA_3072`, `RSA_4096` | `ENCRYPT_DECRYPT` or `SIGN_VERIFY` | Public key downloadable; outsiders can encrypt or verify without AWS credentials |
| **Asymmetric ECC** | `ECC_NIST_P256`, `ECC_NIST_P384`, `ECC_NIST_P521`, `ECC_SECG_P256K1` | `SIGN_VERIFY` (some also key agreement) | Signing, e.g. code signing, JWT signing |
| **HMAC** | `HMAC_256`, `HMAC_384`, ... | `GENERATE_VERIFY_MAC` | Message authentication codes, e.g. token tamper checks |

Choose asymmetric when a party **outside AWS** must encrypt to you or verify your signatures using only the public key. Asymmetric keys do not support automatic rotation, and AWS services do not use them for encryption at rest. Asymmetric encryption is also limited to small payloads (depending on key size and padding).

### 1.7 Rotation

Automatic rotation creates **new cryptographic material** for the key while keeping the same key ID, ARN, alias and policy. Old material is retained forever so existing ciphertexts still decrypt; new encryptions use the newest material. Nothing about your application changes.

```
 key 1234abcd (alias/payments)
   material v1  (2024) ── still used to DECRYPT 2024 ciphertexts
   material v2  (2025) ── still used to DECRYPT 2025 ciphertexts
   material v3  (2026) ── used for all new ENCRYPT calls
```

| Key kind | Rotation |
|---|---|
| AWS managed | Automatic, yearly, cannot be changed |
| Customer managed, symmetric, AWS-generated material | Optional automatic rotation with a configurable period (default 365 days; check current allowed range), plus on-demand rotation with `rotate-key-on-demand` |
| Imported key material (`EXTERNAL` origin) | No automatic rotation; rotate manually by creating a new key and moving the alias |
| Asymmetric, HMAC, custom key store | No automatic rotation; rotate manually |

What rotation **does not** do: it does not re-encrypt existing data, and it does not help if a key was used by the wrong principal (that is an access problem, fix the policy). If you suspect key material itself is compromised, rotation is not enough: you must re-encrypt the data under a new key and then disable the old one.

**Manual rotation** uses an alias as the indirection: create a new key, repoint `alias/payments` to it with `update-alias`, keep the old key enabled for decryption. Applications that reference the alias pick up the new key; ciphertexts carry the key ID they were encrypted under, so decryption still finds the old key.

### 1.8 Multi-Region keys

Normally a ciphertext created in `us-east-1` can only be decrypted by calling KMS in `us-east-1`. For active-active or DR architectures that is awkward: you must decrypt in one Region and re-encrypt in another.

**Multi-Region keys** are a set of interoperable keys in different Regions with the **same key ID and same key material**. Their IDs start with `mrk-`. Data encrypted with the primary in `us-east-1` can be decrypted with the replica in `us-west-2` without a cross-Region call.

```
 us-east-1                           us-west-2
 mrk-1234... (PRIMARY)  ──replicate──►  mrk-1234... (REPLICA)
   own key policy                        own key policy
   own aliases, grants                   own aliases, grants
   rotation managed here ──material syncs──►
```

| Shared across the set | Independent per key |
|---|---|
| Key ID, key material, key spec, key usage, rotation (driven from the primary) | Key policy, grants, aliases, tags, enabled/disabled state, ARN (Region differs) |

**When to use:** client-side encryption that must decrypt in several Regions, DynamoDB global tables with client-side encryption, signing keys used in multiple Regions, DR where the recovery Region must read data without the primary Region.

**When not to:** AWS services such as S3 replication and Aurora global databases re-encrypt with a Region-local key themselves; you do not need multi-Region keys for them. Multi-Region keys also weaken a "data must not leave this Region" boundary, because anyone with replica access can decrypt. Default to single-Region keys.

### 1.9 Encryption at rest across services

| Service | Options | Key facts |
|---|---|---|
| **S3** | SSE-S3 (default for all new objects since 2023), SSE-KMS, DSSE-KMS (dual layer), SSE-C (you supply the key per request), client-side | Default bucket encryption; **S3 Bucket Keys** cut KMS request volume (and cost) dramatically for SSE-KMS; bucket policy can deny uploads without the right `s3:x-amz-server-side-encryption-aws-kms-key-id` |
| **EBS** | AWS managed `aws/ebs` or customer managed | **Encryption by default** is a per-Region account setting; snapshots of encrypted volumes are encrypted; you cannot directly encrypt an existing unencrypted volume, copy a snapshot with encryption and create a new volume |
| **RDS / Aurora** | AWS managed `aws/rds` or customer managed | Must be chosen **at creation**; to encrypt an existing database, snapshot, copy the snapshot with `--kms-key-id`, restore. Read replicas in the same Region use the same key; cross-Region replicas use a key in the destination Region |
| **DynamoDB** | AWS owned (default), AWS managed, customer managed | Can be switched on an existing table |
| **Secrets Manager / SSM SecureString** | AWS managed or customer managed | Customer managed keys needed for cross-account secret access |
| **CloudWatch Logs, SNS, SQS, Lambda env vars** | Optional customer managed key | The service principal must be allowed in the key policy (e.g. `logs.us-east-1.amazonaws.com`) |

Enforcement is the senior skill: turn on EBS encryption by default in every Region, use SCPs or IAM conditions to deny unencrypted `rds:CreateDBInstance` (`rds:StorageEncrypted`) or S3 uploads with the wrong key, and use AWS Config rules (Chapter 11) such as `encrypted-volumes` and `rds-storage-encrypted` to detect drift.

### 1.10 Encryption in transit: ACM and TLS

KMS protects data at rest. Data in transit is protected by **TLS**, and on AWS the certificates come from **AWS Certificate Manager (ACM)**.

| | ACM public certificates | ACM private CA (AWS Private CA) | Imported certificates |
|---|---|---|---|
| Issued by | Amazon's public CA | Your own private CA hosted by AWS | Any CA |
| Cost | No charge for public certs used with integrated services | Monthly CA fee plus per-certificate (check current) | No ACM charge |
| Renewal | Automatic (DNS validation keeps it automatic) | Automatic for ACM-issued private certs | **Manual**; ACM only reminds you |
| Private key export | Not for standard public certs used on integrated services (check current exportable-cert options) | Exportable private certs possible | You hold it |

Facts the exams like:

- ACM certificates attach to **ALB, NLB, CloudFront, API Gateway, App Runner** and others; you cannot install a standard ACM public certificate directly on an EC2 instance.
- Certificates for **CloudFront must be in `us-east-1`**. For an ALB, the certificate must be in the ALB's Region.
- Use **DNS validation** with a CNAME in Route 53; renewals then happen without action.
- End-to-end encryption: TLS from client to ALB with an ACM cert, then TLS from ALB to targets (HTTPS target group); targets may use self-signed certificates because the ALB does not validate them.
- Enforce TLS on S3 with a bucket policy that denies when `aws:SecureTransport` is `false`. RDS supports `rds.force_ssl` (PostgreSQL/SQL Server) or `require_secure_transport` (MySQL).
- For TLS that must terminate on the instance (end-to-end with client certificates, or NLB pass-through), use an NLB with a TCP listener and manage certs on the targets.

### 1.11 KMS vs CloudHSM vs external key stores

| | **KMS (default key store)** | **KMS custom key store backed by CloudHSM** | **KMS external key store (XKS)** | **CloudHSM directly** |
|---|---|---|---|---|
| Tenancy | Multi-tenant HSMs operated by AWS | Your single-tenant CloudHSM cluster | Your HSM outside AWS | Single-tenant HSM cluster in your VPC |
| Who controls the HSM | AWS | You (with AWS integrations) | You | You, exclusively |
| AWS service integration | Full | Full (symmetric keys) | Full for supported services | None directly; you call PKCS#11, JCE, OpenSSL engines |
| Operational burden | None | Run and size an HSM cluster (at least 2 HSMs for HA) | Run an external key manager and proxy; latency and availability are yours | High |
| Cost | Per key and per request | HSM hourly fees plus KMS | Your infrastructure plus KMS | HSM hourly fees per HSM (check current price) |
| Choose it when | Almost always | Compliance requires keys in single-tenant HSMs you control, but you still want S3/EBS/RDS integration | Regulation requires keys to stay outside AWS entirely | You need SSL offload, Oracle TDE, custom PKCS#11 apps, or full control of HSM users |

The default KMS store is FIPS-validated (check the current FIPS 140 validation level on AWS's compliance page). If an exam question says "single-tenant", "dedicated HSM", "customer-exclusive control of HSM" or "PKCS#11", the answer involves CloudHSM. If it says "integrate with S3/EBS and also dedicated HSM", the answer is a KMS custom key store backed by CloudHSM.

### 1.12 Disabling and deleting keys

Deleting a KMS key is the one truly irreversible action in this chapter: **every ciphertext encrypted under it becomes permanently undecryptable**. AWS therefore never deletes a key immediately.

```
 Enabled ──disable-key──► Disabled ──enable-key──► Enabled
    │                         │
    └── schedule-key-deletion ┴──► PendingDeletion (7 to 30 days, default 30)
                                       │          │
                       cancel-key-deletion        └── waiting period ends ──► DELETED (forever)
                                       ▼
                                   Disabled  (you must enable-key again)
```

- The waiting period is **7 to 30 days**, default 30. During it the key cannot be used; any attempt fails and is logged, which is your early warning that something still depends on it.
- Build a CloudWatch alarm or EventBridge rule on CloudTrail events for use of a key in `PendingDeletion` state.
- Prefer **disabling** a key: it has the same effect on availability but is reversible.
- For multi-Region keys, a primary cannot be deleted while replicas exist.
- Imported key material can be deleted immediately with `delete-imported-key-material` (and re-imported later), which is how some customers implement instant crypto-shredding.

### 1.13 When NOT to reach for a customer managed key

- A single-account, low-sensitivity workload where SSE-S3 or the AWS managed key satisfies compliance: a customer managed key adds cost and policy work with little benefit.
- Very high request rates of small objects with SSE-KMS and no Bucket Key: you can hit KMS request quotas and pay large request bills. Enable Bucket Keys or reconsider.
- As a substitute for access control. Encryption with a key everyone can use is just extra latency. The key policy must actually be narrower than the data's other access paths.

---

## 2. Real-world scenario

### "Ledgerline" fails a bank's security review

**The company:** Ledgerline is a 40-person fintech that processes invoices for mid-size banks. It runs on AWS in `us-east-1` with a DR copy in `us-west-2`.

**The problem:** a prospective bank customer (contract value about $1.2M per year) sent a security questionnaire. Ledgerline's honest answers failed it:

- All S3 data used SSE-S3 and all RDS databases used the AWS managed `aws/rds` key. Nobody could show *who decrypted which customer's data*.
- Every developer had `kms:*` through a broad admin role.
- The bank required that it could **revoke Ledgerline's ability to read its data** at contract end, within 24 hours.
- Nightly RDS snapshots were shared with a separate backup account; this silently failed for months because the AWS managed key cannot be shared.
- An internal service-to-service API used plain HTTP inside the VPC.
- About 180 million small S3 objects were written per month with SSE-KMS in one newer bucket, and the KMS bill for it was over $500 per month.

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| No audit per customer | One customer managed key per bank tenant; application uses envelope encryption with `{"tenant": "<id>"}` encryption context | Customer managed keys, encryption context |
| Over-broad access | Key policy splits admins (security team, no decrypt) from users (only the tenant's service role, via `kms:ViaService` for S3 and RDS) | Key policy separation of duties |
| Revocation at contract end | Disabling the tenant's key makes all its data unreadable; retained data is crypto-shredded by scheduling deletion after the legal hold | Disable and delete keys |
| Broken snapshot sharing | Snapshots copied with a customer managed key that allows the backup account; backup account re-encrypts with its own key | Cross-account key policy |
| DR decryption | Client-side encrypted tenant files use multi-Region keys so the `us-west-2` stack decrypts locally | Multi-Region keys |
| Plain HTTP internally | ACM private certificates on internal ALBs; services call HTTPS | ACM, TLS in transit |
| KMS request bill | S3 Bucket Keys enabled; requests to KMS dropped by over 99% for that bucket | Bucket Keys |

**Outcome:** the review passed on the second round. Ledgerline could produce a CloudTrail Lake query showing every decryption of the bank's data by principal and object. The KMS request bill for the busy bucket dropped from over $500 to a few dollars per month, which roughly paid for the 30 new tenant keys.

**Lesson:** encryption is a checkbox; **key management** is a control. The value came from separate keys, narrow key policies, encryption context and a tested revocation story, not from turning encryption on.

---

## 3. Commands

Region `us-east-1`. Replace `123456789012` with your account ID. Customer managed keys cost a monthly fee (prorated) while they exist; see the cleanup section.

### 3.1 Create a key and an alias

```bash
KEY_ID=$(aws kms create-key \
  --description "Chapter 10 lab key" \
  --key-usage ENCRYPT_DECRYPT \
  --key-spec SYMMETRIC_DEFAULT \
  --tags TagKey=Project,TagValue=ch10 \
  --query KeyMetadata.KeyId --output text)
echo $KEY_ID

aws kms create-alias --alias-name alias/ch10-lab --target-key-id $KEY_ID
aws kms describe-key --key-id alias/ch10-lab \
  --query "KeyMetadata.[KeyId,KeyState,KeyManager,Origin,KeySpec]"
```

- `--key-usage ENCRYPT_DECRYPT` and `--key-spec SYMMETRIC_DEFAULT` are the defaults, shown for clarity.
- No `--policy` means the default key policy (account root delegation).
- Aliases must start with `alias/`; `alias/aws/` is reserved for AWS managed keys.

```
[
    "1234abcd-12ab-34cd-56ef-1234567890ab",
    "Enabled",
    "CUSTOMER",
    "AWS_KMS",
    "SYMMETRIC_DEFAULT"
]
```

### 3.2 Encrypt and decrypt small data directly

```bash
echo -n "account=4242; pin=0000" > secret.txt

aws kms encrypt \
  --key-id alias/ch10-lab \
  --plaintext fileb://secret.txt \
  --encryption-context purpose=ch10,owner=me \
  --query CiphertextBlob --output text | base64 --decode > secret.enc

aws kms decrypt \
  --ciphertext-blob fileb://secret.enc \
  --key-id alias/ch10-lab \
  --encryption-context purpose=ch10,owner=me \
  --query Plaintext --output text | base64 --decode
```

- `fileb://` reads raw bytes; with CLI v2, a plain string to `--plaintext` would be treated as base64.
- The CLI returns `CiphertextBlob` and `Plaintext` base64-encoded; `base64 --decode` gives raw bytes.
- `--key-id` on decrypt is optional for symmetric keys (the ID is embedded in the ciphertext) but recommended: it fails fast if someone hands you a ciphertext from an unexpected key.
- Omit or change `--encryption-context` on decrypt and you get `InvalidCiphertextException`.

### 3.3 Envelope encryption by hand

```bash
aws kms generate-data-key \
  --key-id alias/ch10-lab \
  --key-spec AES_256 \
  --encryption-context purpose=ch10 > datakey.json

jq -r .Plaintext datakey.json > datakey.b64                       # plaintext key, base64
jq -r .CiphertextBlob datakey.json | base64 --decode > datakey.enc # encrypted key, store this
```

- `--key-spec AES_256` returns a 256-bit data key (`--number-of-bytes` is the alternative).
- The response contains `Plaintext`, `CiphertextBlob` and `KeyId`.

Encrypt a large file locally, then discard the plaintext key (for learning only; in production use the AWS Encryption SDK):

```bash
head -c 50M /dev/urandom > big.bin
openssl enc -aes-256-cbc -pbkdf2 -salt -in big.bin -out big.bin.enc -pass file:datakey.b64
shred -u datakey.b64 datakey.json
```

To decrypt later, recover the data key from KMS:

```bash
aws kms decrypt --ciphertext-blob fileb://datakey.enc --encryption-context purpose=ch10 \
  --query Plaintext --output text > datakey.b64
openssl enc -d -aes-256-cbc -pbkdf2 -in big.bin.enc -out big.bin.out -pass file:datakey.b64
cmp big.bin big.bin.out && echo "round trip OK"
```

Note the plaintext data key is base64 text here, and `openssl` uses it as a passphrase. The point is the flow: only the 32-byte key ever crossed the network to KMS.

### 3.4 Key policy and grants

Get and replace the key policy (the policy name is always `default`):

```bash
aws kms get-key-policy --key-id $KEY_ID --policy-name default --output text > policy.json
aws kms put-key-policy --key-id $KEY_ID --policy-name default --policy file://policy.json
```

Create a grant that lets a role decrypt only with a given context:

```bash
aws kms create-grant \
  --key-id $KEY_ID \
  --grantee-principal arn:aws:iam::123456789012:role/ch10-reader \
  --operations Decrypt DescribeKey \
  --constraints EncryptionContextSubset={purpose=ch10} \
  --name ch10-reader-grant

aws kms list-grants --key-id $KEY_ID --query "Grants[].[GrantId,Name,Operations]"
aws kms revoke-grant --key-id $KEY_ID --grant-id <grant-id>
```

- `--constraints EncryptionContextSubset` requires the request context to include these pairs; `EncryptionContextEquals` requires an exact match.
- The response includes a `GrantToken` usable immediately, before the grant propagates.

### 3.5 Rotation

```bash
aws kms enable-key-rotation --key-id $KEY_ID --rotation-period-in-days 365
aws kms get-key-rotation-status --key-id $KEY_ID
aws kms rotate-key-on-demand --key-id $KEY_ID
aws kms list-key-rotations --key-id $KEY_ID
```

- `--rotation-period-in-days` is optional (default 365); check the current allowed range.
- `rotate-key-on-demand` rotates now without changing the automatic schedule; there is a limit on how many on-demand rotations a key can have (check current quota).

### 3.6 Asymmetric signing

```bash
SIGN_KEY=$(aws kms create-key --key-spec ECC_NIST_P256 --key-usage SIGN_VERIFY \
  --description "ch10 signing key" --query KeyMetadata.KeyId --output text)

echo -n "release v1.4.2 sha256:ab12..." > release.txt
aws kms sign --key-id $SIGN_KEY --message fileb://release.txt --message-type RAW \
  --signing-algorithm ECDSA_SHA_256 --query Signature --output text | base64 --decode > release.sig

aws kms verify --key-id $SIGN_KEY --message fileb://release.txt --message-type RAW \
  --signing-algorithm ECDSA_SHA_256 --signature fileb://release.sig --query SignatureValid

aws kms get-public-key --key-id $SIGN_KEY --query PublicKey --output text | base64 --decode > pub.der
```

Anyone with `pub.der` can verify the signature offline with OpenSSL; no AWS credentials needed.

### 3.7 Multi-Region keys

```bash
MRK=$(aws kms create-key --multi-region --description "ch10 MRK" \
  --query KeyMetadata.KeyId --output text)              # mrk-...
aws kms replicate-key --key-id $MRK --replica-region us-west-2
aws kms describe-key --key-id $MRK --region us-west-2 \
  --query "KeyMetadata.MultiRegionConfiguration.MultiRegionKeyType"
```

### 3.8 Encryption at rest for S3, EBS and RDS

```bash
# S3: default SSE-KMS with a Bucket Key
aws s3api put-bucket-encryption --bucket ch10-lab-123456789012 \
  --server-side-encryption-configuration '{
    "Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms",
      "KMSMasterKeyID":"arn:aws:kms:us-east-1:123456789012:key/'$KEY_ID'"},
      "BucketKeyEnabled":true}]}'

# EBS: encryption by default in this Region, with your key
aws ec2 enable-ebs-encryption-by-default
aws ec2 modify-ebs-default-kms-key-id --kms-key-id alias/ch10-lab
aws ec2 get-ebs-encryption-by-default

# RDS: encrypt an unencrypted database via snapshot copy
aws rds copy-db-snapshot \
  --source-db-snapshot-identifier mydb-snap-unencrypted \
  --target-db-snapshot-identifier mydb-snap-encrypted \
  --kms-key-id alias/ch10-lab
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier mydb-encrypted \
  --db-snapshot-identifier mydb-snap-encrypted
```

### 3.9 ACM certificate (in transit)

```bash
aws acm request-certificate --domain-name app.example.com \
  --subject-alternative-names www.app.example.com \
  --validation-method DNS --region us-east-1
aws acm describe-certificate --certificate-arn <arn> \
  --query "Certificate.DomainValidationOptions[].ResourceRecord"
```

Create the returned CNAME record in Route 53 (Associate Chapter 05); ACM issues the certificate and keeps renewing it as long as the record exists.

### 3.10 Disable and delete

```bash
aws kms disable-key --key-id $KEY_ID
aws kms enable-key --key-id $KEY_ID
aws kms schedule-key-deletion --key-id $KEY_ID --pending-window-in-days 7
aws kms cancel-key-deletion --key-id $KEY_ID     # key returns as Disabled
```

### 3.11 Command reference

| Command | Purpose |
|---|---|
| `aws kms create-key` | Create a KMS key (`--key-spec`, `--key-usage`, `--multi-region`, `--policy`) |
| `aws kms create-alias` / `update-alias` | Friendly name; repoint for manual rotation |
| `aws kms encrypt` / `decrypt` | Encrypt/decrypt up to 4 KB directly |
| `aws kms re-encrypt` | Re-encrypt ciphertext under another key without exposing plaintext |
| `aws kms generate-data-key` | Data key for envelope encryption (plaintext + encrypted) |
| `aws kms generate-data-key-without-plaintext` | Encrypted data key only |
| `aws kms get-key-policy` / `put-key-policy` | Read/replace the key policy |
| `aws kms create-grant` / `list-grants` / `revoke-grant` / `retire-grant` | Manage grants |
| `aws kms enable-key-rotation` / `get-key-rotation-status` / `rotate-key-on-demand` | Rotation |
| `aws kms sign` / `verify` / `get-public-key` | Asymmetric signing |
| `aws kms replicate-key` | Create a multi-Region replica |
| `aws kms disable-key` / `enable-key` | Reversible off switch |
| `aws kms schedule-key-deletion` / `cancel-key-deletion` | Deletion with 7-30 day waiting period |
| `aws s3api put-bucket-encryption` | Default bucket encryption, Bucket Keys |
| `aws ec2 enable-ebs-encryption-by-default` | Per-Region EBS default encryption |
| `aws rds copy-db-snapshot --kms-key-id` | Encrypt or re-key a snapshot |
| `aws acm request-certificate` | Public TLS certificate |

---

## 4. Hands-on lab

Goal: build a customer managed key with separated duties, use it for direct and envelope encryption, protect an S3 bucket with it, prove the key policy and encryption context are enforced, then schedule deletion.

1. **Create the key and alias** as in 3.1. Record `KEY_ID`.
2. **Create a reader role** `ch10-reader` that your own user can assume (trust policy with your account root as principal, as in Associate Chapter 14). Attach **no** KMS permissions to it.
3. **Edit the key policy.** Download it (3.4), and add a statement allowing `role/ch10-reader` `kms:Decrypt` with condition `"StringEquals": {"kms:EncryptionContext:purpose": "ch10"}`. Upload it.
4. **Encrypt as yourself** with context `purpose=ch10` (3.2).
5. **Decrypt as the reader:** assume `ch10-reader` (`aws sts assume-role`, export the credentials) and decrypt with `--encryption-context purpose=ch10`. It works. Try again with `purpose=other`: `AccessDeniedException` (the key policy condition) or `InvalidCiphertextException` (the context does not match the ciphertext). Unset the role credentials.
6. **Envelope encryption:** run 3.3 end to end on a 50 MB file and confirm with `cmp`.
7. **S3 with SSE-KMS:** create bucket `ch10-lab-<account-id>`, apply 3.8 default encryption, upload a file, and run `aws s3api head-object --bucket ... --key ...` to see `ServerSideEncryption: aws:kms`, the key ARN and `BucketKeyEnabled: true`.
8. **Prove the key gates access:** disable the key (`disable-key`), try `aws s3 cp s3://ch10-lab-<account-id>/file.txt -`: it fails with a KMS error, even though your S3 permissions are unchanged. Enable the key again.
9. **CloudTrail:** in the CloudTrail console Event history, filter on Event source `kms.amazonaws.com` and find your `Decrypt` and `GenerateDataKey` events, including the encryption context and the failed attempts.
10. **Rotation:** enable automatic rotation and run `rotate-key-on-demand`. Decrypt `secret.enc` from step 4 again: still works, because old material is kept.
11. **Optional:** create the signing key from 3.6, sign and verify a file, and verify it again offline with OpenSSL using `pub.der`.

---

## 5. Cleanup

KMS keys bill monthly (prorated) while they exist; scheduling deletion is the only way to remove them. Run in this order:

```bash
# S3: empty and delete the bucket
aws s3 rm s3://ch10-lab-123456789012 --recursive
aws s3api delete-bucket --bucket ch10-lab-123456789012

# EBS: if you changed the default key in 3.8, reset it (or disable default encryption)
aws ec2 reset-ebs-default-kms-key-id
# aws ec2 disable-ebs-encryption-by-default   # only if you want it off; most accounts should leave it on

# Grants and role
aws kms list-grants --key-id $KEY_ID --query "Grants[].GrantId" --output text
aws kms revoke-grant --key-id $KEY_ID --grant-id <grant-id>
aws iam delete-role --role-name ch10-reader     # detach/delete any inline policies first

# Aliases, then keys (replica before primary for multi-Region keys)
aws kms delete-alias --alias-name alias/ch10-lab
aws kms schedule-key-deletion --key-id $KEY_ID --pending-window-in-days 7
aws kms schedule-key-deletion --key-id $SIGN_KEY --pending-window-in-days 7
aws kms schedule-key-deletion --key-id $MRK --region us-west-2 --pending-window-in-days 7
aws kms schedule-key-deletion --key-id $MRK --region us-east-1 --pending-window-in-days 7

# Local files
shred -u secret.txt secret.enc datakey.enc datakey.b64 big.bin big.bin.enc big.bin.out release.* pub.der 2>/dev/null
```

If you created an RDS instance or ACM certificate while following section 3, delete them too (`aws rds delete-db-instance --skip-final-snapshot`, `aws acm delete-certificate`). An RDS instance bills hourly. The primary multi-Region key deletion may wait until its replica is deleted; check `describe-key` and rerun after the replica's waiting period if needed.

---

## 6. Common mistakes

- **Removing the "Enable IAM User Permissions" statement** from a key policy without giving anyone else admin rights. Nobody can manage the key; recovery requires AWS Support.
- **Using an AWS managed key for anything shared across accounts.** Snapshot and secret sharing silently fail; use a customer managed key.
- **Forgetting the service principal in the key policy.** CloudWatch Logs, SNS or a cross-account role gets `AccessDenied` on `kms:Decrypt`/`GenerateDataKey`.
- **Calling KMS `Encrypt` on large data.** It is limited to 4 KB; use data keys.
- **Thinking rotation re-encrypts data** or fixes a compromise. It only changes material for new encryptions.
- **Scheduling deletion of a key still in use.** Use the waiting period, an alarm on use of pending-deletion keys, and prefer disabling.
- **SSE-KMS on high-volume buckets without Bucket Keys,** causing throttling (`ThrottlingException`) and large request bills.
- **Putting sensitive values in the encryption context.** It is logged in CloudTrail in plaintext.
- **Requesting a CloudFront certificate outside `us-east-1`.**
- **Using an alias cross-account.** Cross-account callers must use the key ARN.
- **Giving key administrators `kms:Decrypt`.** Separation of duties is the point of a custom key policy.

---

## 7. Review questions

1. Explain envelope encryption and two reasons AWS services use it instead of sending data to KMS.
2. What exactly does the default key policy statement with `arn:aws:iam::<account>:root` allow?
3. *Scenario:* An RDS snapshot encrypted with `aws/rds` must be restored in a separate backup account. The share attempt fails. What do you do?
4. *Scenario:* Compliance requires that encryption keys for S3 and EBS live in single-tenant HSMs under the company's control, but the team wants native S3 and EBS integration. Which option fits?
5. A key's automatic rotation has been on for three years. Can data encrypted in year one still be decrypted? What happened to it?
6. *Scenario:* A bucket with SSE-KMS receives 4,000 small PUTs per second, and the application sees `ThrottlingException` from KMS. What is the first fix?
7. *Scenario:* An application in `us-west-2` must decrypt client-side encrypted files written in `us-east-1`, even if `us-east-1` is unavailable. What do you use, and what is the trade-off?
8. A key was scheduled for deletion yesterday with the default window, and a service now fails. What are your options and what state will the key be in afterwards?

<details>
<summary>Answers</summary>

1. KMS generates a data key; the data is encrypted locally with the plaintext data key, and only the encrypted data key is stored with the data. To decrypt, KMS decrypts the data key. Reasons: performance and network cost (KMS sees only 32 bytes; `Encrypt` is limited to 4 KB anyway), per-object keys limit blast radius, and central control (disable the KMS key to cut off all data keys) without re-encrypting bulk data on rotation.
2. It delegates authority to the account: IAM policies in that account can grant access to the key. Without it, only principals named directly in the key policy (or via grants) can use the key.
3. AWS managed keys cannot be used cross-account. Copy the snapshot with `--kms-key-id` set to a customer managed key whose key policy allows the backup account, share the snapshot, and in the backup account copy it again with a key it owns (best practice) before restoring.
4. A KMS custom key store backed by an AWS CloudHSM cluster: single-tenant HSMs you control, with standard KMS integration for S3 and EBS.
5. Yes. Rotation keeps all previous key material; KMS picks the right material from metadata in the ciphertext. The data was not re-encrypted; only new encryptions use the newest material.
6. Enable S3 Bucket Keys so S3 uses a bucket-level key derived from KMS and calls KMS far less often. If still needed, request a KMS quota increase.
7. A multi-Region key with a primary in `us-east-1` and a replica in `us-west-2`; the replica can decrypt locally. Trade-off: the same key material exists in two Regions, so policies in both Regions must be managed, and data is no longer confined to one Region's key.
8. Run `cancel-key-deletion` within the waiting period (default 30 days, so there is time). The key returns in the `Disabled` state; run `enable-key` to restore service. Then find the owner and decide properly.

</details>

## Key takeaways

- KMS keys never leave the HSMs; your code sends data keys, not data, through **envelope encryption**.
- Use **customer managed keys** when you need control: key policies, cross-account sharing, rotation choice, disable/delete.
- The **key policy is the root of trust**; IAM only works when the key policy delegates to the account.
- Encryption context adds integrity, audit detail and fine-grained authorization; never put secrets in it.
- Rotation changes future material, not past ciphertexts. Compromise requires re-encryption.
- Multi-Region keys share material across Regions; use them only when cross-Region decryption is the requirement.
- Enforce encryption by default (EBS, S3, RDS at creation) and TLS in transit with ACM; detect drift with Config.
- Key deletion waits 7-30 days for a reason: prefer disabling, and alarm on use of keys pending deletion.

**Previous:** [Chapter 09 · Secrets and Configuration](09-secrets-and-configuration.md) · **Next:** [Chapter 11 · Threat Detection: GuardDuty, Security Hub, Inspector, Config](11-threat-detection.md)
