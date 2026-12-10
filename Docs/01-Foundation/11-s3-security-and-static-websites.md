# Chapter 11 · S3 Security and Static Website Hosting

> **Level:** Foundation · **Time:** ~2.5 hours · **Prerequisites:** Chapters 05 (IAM fundamentals) and 10 (S3 fundamentals)
> **Exam relevance:** Cloud Practitioner, Domain 2 (Security and Compliance); SAA-C03 questions on bucket policies, Block Public Access, encryption and static websites

## Learning objectives

By the end of this chapter you can:

- Explain how S3 decides whether a request is allowed, using IAM policies, bucket policies and Block Public Access.
- Explain why ACLs are disabled by default and what the Object Ownership setting does.
- Write a bucket policy that grants public read, enforces HTTPS, or grants another account access.
- Choose between SSE-S3, SSE-KMS and other encryption options, and set default encryption.
- Share a private object temporarily with a presigned URL.
- Turn on versioning and recover a deleted or overwritten object.
- Host a static website on S3, and explain its limits.
- Describe how real public-bucket breaches happened, and how the defaults now prevent them.

---

## 1. Theory

### 1.1 S3 is private by default

A new S3 bucket can be read and written **only** by its owner account's principals that have IAM permission. Nobody on the internet can read it. Since April 2023, every new bucket also gets:

| Default | Value | Effect |
|---|---|---|
| **Block Public Access** | All four settings on | Public bucket policies and public ACLs are rejected or ignored |
| **Object Ownership** | `BucketOwnerEnforced` | ACLs are disabled; the bucket owner owns every object |
| **Default encryption** (since January 2023) | SSE-S3 | Every new object is encrypted at rest |

Every public S3 exposure since then required someone to **turn protections off**. Understanding the controls is how you avoid being that someone.

### 1.2 The layers of access control

```
                 Request: "GET s3://acme-data/report.pdf"
                                   │
          ┌────────────────────────┼────────────────────────┐
          ▼                        ▼                        ▼
  Block Public Access     Identity-based policies     Resource-based policy
  (account + bucket)      (IAM user/role policies)    (bucket policy)
  "Is this making it      "Is this principal          "Does the bucket allow
   public?" → overrides    allowed to do this?"        this principal?"
          │                        │                        │
          └──────────── evaluation ┴────────────────────────┘
                 Explicit Deny anywhere  → DENIED
                 Allow in IAM OR bucket policy (same account) → ALLOWED
                 Cross-account: Allow needed in BOTH       → ALLOWED
                 Otherwise                                 → DENIED (implicit)
```

| Mechanism | Attached to | Answers | Use for |
|---|---|---|---|
| **IAM policy** (identity-based) | Users, groups, roles | "What can *this identity* do, across all resources?" | Your own people and workloads |
| **Bucket policy** (resource-based) | The bucket | "Who can do what to *this bucket* and its objects?" | Cross-account access, public access, enforcing rules on everyone (HTTPS only, encryption) |
| **ACLs** (legacy) | Bucket or individual objects | Coarse grants (READ, WRITE, FULL_CONTROL) to accounts or groups | Almost nothing today; disabled by default |
| **Block Public Access** | Account and/or bucket | "Is anything trying to make this public?" | A guardrail over all of the above |
| **Presigned URLs** | Generated per object | "Can the holder of this link do this one thing for a while?" | Temporary sharing |

Rules to remember:

- **Explicit Deny always wins**, in any policy.
- Within one account, an Allow in **either** the IAM policy **or** the bucket policy is enough (if nothing denies).
- **Across accounts**, the requester's own account must allow it (IAM) **and** the bucket policy must allow it.
- Block Public Access **overrides** any policy or ACL that would grant public access.

### 1.3 Block Public Access (BPA)

Four independent switches, settable at the **account level** (applies to every bucket in the account) and at the **bucket level**:

| Setting | What it does |
|---|---|
| `BlockPublicAcls` | Rejects PUT requests that include a public ACL |
| `IgnorePublicAcls` | Ignores any public ACLs that already exist |
| `BlockPublicPolicy` | Rejects bucket policies that grant public access |
| `RestrictPublicBuckets` | If a bucket already has a public policy, only AWS service principals and principals in the owner's account can access it |

If either the account level or the bucket level blocks something, it's blocked. **Best practice: turn on all four at the account level** (Chapter 03), and only host public content from a dedicated account or, better, through CloudFront with a private bucket (Associate level).

### 1.4 Bucket policies

A bucket policy is a JSON document with the same grammar as IAM policies (Chapter 05), plus a **`Principal`** element saying who the statement applies to.

**Public read of everything in the bucket** (what a static website needs):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-site-bucket/*"
  }]
}
```

**Deny any request not using HTTPS** (good on every bucket):

```json
{
  "Sid": "DenyInsecureTransport",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
  "Condition": { "Bool": { "aws:SecureTransport": "false" } }
}
```

**Let another account read one prefix:**

```json
{
  "Sid": "PartnerRead",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::210987654321:root" },
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::my-bucket/shared/*"
}
```

Watch the **two resource forms**: `arn:aws:s3:::bucket` is the bucket itself (needed for `s3:ListBucket`), and `arn:aws:s3:::bucket/*` is the objects in it (needed for `s3:GetObject`, `s3:PutObject`). Mixing them up is the most common bucket policy bug.

A bucket policy is limited to 20 KB. "Public" in S3's eyes means granting access to `*` (or any principal) without a restricting condition such as a specific source VPC, account or IP range.

### 1.5 ACLs and Object Ownership

**Access control lists** predate IAM. Every bucket and object could carry its own ACL, and the account that *uploaded* an object owned it, even in someone else's bucket. That led to situations where a bucket owner couldn't read or delete objects in their own bucket, and to millions of objects each with their own, unaudited permissions.

**Object Ownership** fixes this:

| Setting | ACLs | Who owns uploaded objects |
|---|---|---|
| **Bucket owner enforced** (default, recommended) | **Disabled**; requests that set ACLs fail (except bucket-owner-full-control) | Always the bucket owner |
| Bucket owner preferred | Enabled | Bucket owner, if the uploader sets `bucket-owner-full-control` |
| Object writer | Enabled | The uploading account (legacy behavior) |

With ACLs disabled, **all access is defined by policies**, which are centralized, auditable and readable. The only common reason to re-enable ACLs is a legacy tool that requires them (for example some older log delivery setups).

### 1.6 Encryption

**In transit:** S3 endpoints support TLS; enforce it with the `aws:SecureTransport` bucket policy above.

**At rest (server-side encryption):**

| Option | Who manages keys | Audit of key use | Extra cost | Notes |
|---|---|---|---|---|
| **SSE-S3** (`AES256`) | AWS, fully | No | None | Default for all new objects since 2023 |
| **SSE-KMS** (`aws:kms`) | AWS KMS: the AWS managed key `aws/s3` or your own customer managed key | **Yes**, every use logged in CloudTrail | KMS requests (reduce ~99% with **S3 Bucket Keys**) | Readers need `kms:Decrypt` on the key as well as `s3:GetObject`: a second, independent lock |
| **DSSE-KMS** | KMS | Yes | Higher | Two layers of encryption, for specific compliance requirements |
| **SSE-C** | You supply the key with every request | No | None | AWS never stores the key; rarely used |
| Client-side | You, before upload | Your responsibility | None | S3 only ever sees ciphertext |

**Default encryption** is a bucket setting that applies to objects uploaded without their own encryption header. Changing it doesn't re-encrypt existing objects (copy them in place to do that).

Why SSE-KMS with a customer managed key matters for breaches: if a bucket policy is misconfigured and made public, anonymous users still **cannot decrypt** SSE-KMS objects, because they have no permission on the KMS key. Encryption becomes a second access control, not only a checkbox.

### 1.7 Presigned URLs (introduction)

A **presigned URL** embeds a signature made with *your* credentials. Whoever holds the URL can perform that one operation (usually GET, sometimes PUT) on that one object until it expires, without AWS credentials of their own.

```
https://bucket.s3.us-east-1.amazonaws.com/invoice.pdf
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256
  &X-Amz-Credential=AKIA.../20261210/us-east-1/s3/aws4_request
  &X-Amz-Date=20261210T101500Z
  &X-Amz-Expires=300
  &X-Amz-Signature=3f1c...
```

- The bucket stays private. Typical use: a web app lets a logged-in user download *their* invoice, or upload a profile picture straight to S3.
- Maximum lifetime is 7 days with IAM user credentials; with temporary credentials (roles) it ends when the session ends, whichever is sooner.
- The URL only works if the signer still has permission at the time of use.
- Treat presigned URLs like passwords while they're valid: anyone with the link can use it.

### 1.8 Versioning (introduction)

With **versioning** enabled, S3 keeps every version of every object:

```
PUT report.pdf  →  version v1
PUT report.pdf  →  version v2 (current), v1 kept
DELETE report.pdf → "delete marker" becomes current; v2 and v1 kept
                    GET report.pdf returns 404, but versions can be restored
```

- A bucket is **unversioned** (default), **versioning-enabled**, or **versioning-suspended**. Once enabled it can never go back to unversioned, only suspended.
- Each version is billed as a full object. Lifecycle rules (Associate level) expire old versions.
- Recovering from an accidental delete = delete the delete marker. Recovering an overwrite = copy the old version over the current one.
- Versioning is required for replication and Object Lock, and **MFA Delete** can additionally require an MFA code to permanently delete versions.

### 1.9 Static website hosting

S3 can serve a bucket as a simple website (HTML, CSS, JavaScript, images; **no server-side code**):

| Feature | REST endpoint | Website endpoint |
|---|---|---|
| URL (us-east-1) | `https://bucket.s3.us-east-1.amazonaws.com/key` | `http://bucket.s3-website-us-east-1.amazonaws.com` |
| HTTPS | Yes | **No, HTTP only** |
| Index document (`/` → `index.html`) | No | Yes |
| Custom error document (404 page) | No | Yes |
| Redirects | No | Yes (per bucket or by routing rules) |
| Access | Private or public | **Public only** (needs a public-read policy) |

Some regions use a dot instead of a dash: `bucket.s3-website.eu-central-1.amazonaws.com`.

To use your own domain on the website endpoint, the bucket name must equal the domain (`www.example.com`). For HTTPS, a custom domain and a private bucket, put **CloudFront** in front (Associate level), which is the production pattern.

### 1.10 How public bucket breaches happened

The pattern repeats across many well-publicized incidents from roughly 2015 to 2020:

| Case (described generally) | What was exposed | Root cause |
|---|---|---|
| A political data analytics contractor (2017) | ~198 million voter records | A bucket left readable by anyone, found by a security researcher scanning for open buckets |
| A telecom company's support vendor (2017) | Customer names, phone numbers and account PINs for millions | Bucket configured public for "easy sharing" with a partner |
| A defense and intelligence contractor (2017) | Credentials and classified-adjacent files | Bucket granting access to "Any authenticated AWS user", a legacy ACL group that means *any AWS account in the world* |
| Many marketing, recruiting and software firms | Résumés, backups, database dumps, source code | Backup scripts writing to a public bucket; test buckets never cleaned up |
| A large bank (2019) | Data on ~100 million customers | Not a public bucket: an SSRF flaw, IMDSv1 and an over-privileged EC2 role let an attacker read private buckets (Chapter 08) |

Common lessons:

1. **"Authenticated users" did not mean "our users".** ACL groups were widely misunderstood; ACLs are now disabled by default.
2. **Public was a single checkbox away.** Block Public Access now has to be explicitly removed.
3. **Nobody knew the bucket existed.** Inventory and tagging matter; tools like IAM Access Analyzer and Security Hub flag public buckets.
4. **Data was stored in plain readable form.** SSE-KMS with a customer managed key would have blocked anonymous reads even when policies were wrong.
5. **Attackers scan continuously.** Researchers and criminals enumerate bucket names automatically; an open bucket is typically found within hours.

---

## 2. Real-world scenario

### "BrightPath Learning" and the course-material leak

**The company:** BrightPath sells online courses. Its videos, PDFs and marketing site all live in S3.

**The problem:**

- A single bucket, `brightpath-content`, holds the public marketing site, paid course videos and a folder of student export CSVs. To make the site work, a developer disabled Block Public Access and added a `Principal: "*"`, `s3:GetObject` policy on `arn:aws:s3:::brightpath-content/*`.
- A forum post linked to direct URLs of paid videos. Then a researcher reported that `exports/students-2026.csv` (40,000 names and emails) was publicly downloadable.
- Paid video links shared by students never expire.
- An intern ran `aws s3 sync --delete` from an empty directory and wiped half the course PDFs. There were no backups.
- The site is served over plain HTTP; browsers show "Not secure".

**The solution:**

| Problem | Change | Concept |
|---|---|---|
| One bucket mixing public and private data | Split into `brightpath-site` (public website), `brightpath-courses` and `brightpath-exports` (private) | Least privilege by bucket |
| Exports downloadable by anyone | Private bucket, BPA on at account level for every account except the website account; SSE-KMS with a customer managed key | BPA, SSE-KMS |
| Paid content links never expire | The app issues 15-minute **presigned URLs** after checking the student's enrolment | Presigned URLs |
| Accidental mass delete | **Versioning** on course buckets; the deleted PDFs would have been one delete-marker removal away | Versioning |
| Plain HTTP and public bucket for the site | Site moved behind CloudFront with HTTPS (Associate level); short term, website endpoint for the marketing pages only | Website hosting limits |
| No HTTPS enforcement on APIs | `aws:SecureTransport` deny statement on every bucket | Bucket policy conditions |

**Outcome:** the student data exposure was reported, the bucket closed within an hour, and the new layout passed an external review. Paid content leaks dropped to links that expire before they spread.

**Lesson:** "public" should be a property of a dedicated bucket that contains nothing else, never a setting you flip on a bucket that already holds private data.

---

## 3. Commands

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="ch11-secure-$ACCOUNT_ID"
SITE_BUCKET="ch11-site-$ACCOUNT_ID"
```

### 3.1 Inspect the secure defaults

```bash
aws s3 mb "s3://$BUCKET"
aws s3api get-public-access-block --bucket "$BUCKET"
aws s3api get-bucket-ownership-controls --bucket "$BUCKET"
aws s3api get-bucket-encryption --bucket "$BUCKET"
aws s3control get-public-access-block --account-id "$ACCOUNT_ID"
```

- `get-public-access-block`: the four bucket-level BPA settings (all `true` on a new bucket).
- `get-bucket-ownership-controls`: should show `BucketOwnerEnforced`.
- `get-bucket-encryption`: shows `SSEAlgorithm: AES256` (SSE-S3).
- `s3control get-public-access-block --account-id`: the **account-level** BPA. If it returns `NoSuchPublicAccessBlockConfiguration`, nothing is set at account level.

### 3.2 Default encryption with SSE-KMS and a Bucket Key

```bash
aws s3api put-bucket-encryption --bucket "$BUCKET" \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": { "SSEAlgorithm": "aws:kms", "KMSMasterKeyID": "alias/aws/s3" },
      "BucketKeyEnabled": true
    }]
  }'
```

- `SSEAlgorithm`: `AES256` (SSE-S3), `aws:kms` (SSE-KMS) or `aws:kms:dsse`.
- `KMSMasterKeyID`: a key ID, ARN or alias. `alias/aws/s3` is the free AWS managed key; a customer managed key gives you control of its key policy.
- `BucketKeyEnabled`: S3 derives a bucket-level data key, cutting KMS request costs.

Encrypt a single upload explicitly:

```bash
aws s3 cp secret.txt "s3://$BUCKET/secret.txt" --sse aws:kms --sse-kms-key-id alias/aws/s3
```

### 3.3 Enforce HTTPS with a bucket policy

```bash
cat > tls-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyInsecureTransport",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::$BUCKET", "arn:aws:s3:::$BUCKET/*"],
    "Condition": { "Bool": { "aws:SecureTransport": "false" } }
  }]
}
EOF
aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://tls-policy.json
aws s3api get-bucket-policy --bucket "$BUCKET" --query Policy --output text
aws s3api get-bucket-policy-status --bucket "$BUCKET"
```

- `put-bucket-policy --policy file://`: replaces the whole policy (there's no "append").
- `get-bucket-policy-status`: `"IsPublic": false` here, because a Deny doesn't grant access.
- The heredoc uses `<<EOF` (not `<<'EOF'`) so `$BUCKET` is substituted.

### 3.4 Presigned URLs

```bash
echo "private report" > report.txt
aws s3 cp report.txt "s3://$BUCKET/private/report.txt"
curl -s -o /dev/null -w "%{http_code}\n" "https://$BUCKET.s3.us-east-1.amazonaws.com/private/report.txt"
# 403
aws s3 presign "s3://$BUCKET/private/report.txt" --expires-in 300
```

- `presign`: generates a GET URL signed with your current credentials.
- `--expires-in`: seconds (default 3600, max 604800 = 7 days).

`curl` the presigned URL and you get the content; after 300 seconds you get `403 AccessDenied` ("Request has expired").

### 3.5 Versioning

```bash
aws s3api put-bucket-versioning --bucket "$BUCKET" --versioning-configuration Status=Enabled
aws s3api get-bucket-versioning --bucket "$BUCKET"

echo "v1" > doc.txt && aws s3 cp doc.txt "s3://$BUCKET/doc.txt"
echo "v2" > doc.txt && aws s3 cp doc.txt "s3://$BUCKET/doc.txt"
aws s3 rm "s3://$BUCKET/doc.txt"

aws s3api list-object-versions --bucket "$BUCKET" --prefix doc.txt \
  --query "{Versions:Versions[].{Id:VersionId,Latest:IsLatest,Modified:LastModified},Markers:DeleteMarkers[].{Id:VersionId,Latest:IsLatest}}"
```

- `--versioning-configuration Status=Enabled` (or `Suspended`).
- `list-object-versions`: every version and delete marker.

Restore the deleted object by deleting its delete marker:

```bash
MARKER_ID=$(aws s3api list-object-versions --bucket "$BUCKET" --prefix doc.txt \
  --query "DeleteMarkers[?IsLatest].VersionId | [0]" --output text)
aws s3api delete-object --bucket "$BUCKET" --key doc.txt --version-id "$MARKER_ID"
aws s3 cp "s3://$BUCKET/doc.txt" -     # prints v2
```

Fetch an older version: `aws s3api get-object --bucket "$BUCKET" --key doc.txt --version-id <v1-id> old.txt`.

### 3.6 Host a static website

```bash
aws s3 mb "s3://$SITE_BUCKET"

mkdir -p www
cat > www/index.html <<'EOF'
<!DOCTYPE html><html><head><title>Chapter 11</title></head>
<body><h1>Hello from S3 static hosting</h1></body></html>
EOF
cat > www/error.html <<'EOF'
<!DOCTYPE html><html><body><h1>404: not here</h1></body></html>
EOF
aws s3 sync ./www "s3://$SITE_BUCKET/"

aws s3 website "s3://$SITE_BUCKET/" --index-document index.html --error-document error.html
```

- `aws s3 website`: enables website hosting with an index and error document. The s3api equivalent is `put-bucket-website --website-configuration file://...`.

The website endpoint returns `403 Forbidden` until objects are publicly readable. Allow a public policy on **this bucket only**:

```bash
aws s3api put-public-access-block --bucket "$SITE_BUCKET" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false
```

- ACL blocking stays on (ACLs are disabled anyway); only the two **policy** switches are turned off.
- If the **account-level** BPA has `BlockPublicPolicy` on (recommended in Chapter 03), the next command fails with `AccessDenied`. For this lab you can turn it off temporarily with `aws s3control put-public-access-block --account-id "$ACCOUNT_ID" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false`, and turn it back on in cleanup.

```bash
cat > site-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::$SITE_BUCKET/*"
  }]
}
EOF
aws s3api put-bucket-policy --bucket "$SITE_BUCKET" --policy file://site-policy.json
aws s3api get-bucket-policy-status --bucket "$SITE_BUCKET"     # "IsPublic": true

curl -i "http://$SITE_BUCKET.s3-website-us-east-1.amazonaws.com/"
curl -i "http://$SITE_BUCKET.s3-website-us-east-1.amazonaws.com/missing"
```

The first returns `200` with your page; the second returns `404` with `error.html`.

### 3.7 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws s3control get-public-access-block` / `put-public-access-block --account-id` | Account-level Block Public Access |
| `aws s3api get-public-access-block` / `put-public-access-block` | Bucket-level Block Public Access |
| `aws s3api get-bucket-ownership-controls` / `put-bucket-ownership-controls` | Object Ownership (ACLs on/off) |
| `aws s3api get-bucket-encryption` / `put-bucket-encryption` | Default encryption |
| `aws s3 cp --sse aws:kms --sse-kms-key-id` | Encrypt one upload with KMS |
| `aws s3api put-bucket-policy` / `get-bucket-policy` / `delete-bucket-policy` | Bucket policies |
| `aws s3api get-bucket-policy-status` | Is the bucket public? |
| `aws s3 presign --expires-in` | Temporary download link |
| `aws s3api put-bucket-versioning` / `get-bucket-versioning` | Versioning |
| `aws s3api list-object-versions` / `delete-object --version-id` | Inspect and remove versions/markers |
| `aws s3 website` / `aws s3api put-bucket-website` / `delete-bucket-website` | Static website hosting |

---

## 4. Hands-on lab

**Goal:** audit a new bucket's defaults, harden it, share an object temporarily, recover a deleted file with versioning, and publish a static website from a separate bucket. Expected cost: under $0.01.

1. Set the variables at the top of section 3 and create `$BUCKET`. Run the five commands in section 3.1 and write down each default.
2. Switch default encryption to SSE-KMS with a Bucket Key (section 3.2). Upload a file and confirm with `aws s3api head-object` that `ServerSideEncryption` is `aws:kms` and `BucketKeyEnabled` is `true`.
3. Apply the HTTPS-only policy (section 3.3). Confirm `get-bucket-policy-status` reports `IsPublic: false`.
4. Try to make an object public with an ACL and observe the failure:

   ```bash
   aws s3api put-object-acl --bucket "$BUCKET" --key private/report.txt --acl public-read
   ```

   (Upload `private/report.txt` first if you haven't.) The error says the bucket does not allow ACLs.

5. Generate a presigned URL valid for 120 seconds (section 3.4). Open it in a browser, then try again after it expires.
6. Enable versioning and run the version experiment in section 3.5. Restore the deleted `doc.txt` and confirm its content is `v2`. Then fetch `v1` by version ID.
7. Create the website bucket and publish the site (section 3.6). Open the website endpoint in a browser and visit a missing path to see the custom error page.
8. Try the REST endpoint over HTTPS, `https://$SITE_BUCKET.s3.us-east-1.amazonaws.com/index.html`, and compare: it works (public policy), but `https://$SITE_BUCKET.s3.us-east-1.amazonaws.com/` does not serve `index.html`.
9. Run IAM Access Analyzer's view of public buckets if you have it enabled, or simply run `get-bucket-policy-status` on both buckets and explain why only one is public.

## 5. Cleanup

The versioned bucket needs every version and delete marker removed before it can be deleted:

```bash
# 1. Versioned bucket: delete all object versions, then all delete markers, then the bucket
aws s3api delete-objects --bucket "$BUCKET" --delete "$(aws s3api list-object-versions --bucket "$BUCKET" \
  --query '{Objects: Versions[].{Key: Key, VersionId: VersionId}}' --output json)"
aws s3api delete-objects --bucket "$BUCKET" --delete "$(aws s3api list-object-versions --bucket "$BUCKET" \
  --query '{Objects: DeleteMarkers[].{Key: Key, VersionId: VersionId}}' --output json)"
aws s3api delete-bucket --bucket "$BUCKET"

# 2. Website bucket
aws s3api delete-bucket-policy --bucket "$SITE_BUCKET"
aws s3api delete-bucket-website --bucket "$SITE_BUCKET"
aws s3 rb "s3://$SITE_BUCKET" --force

# 3. If you relaxed account-level Block Public Access, turn it fully back on
aws s3control put-public-access-block --account-id "$ACCOUNT_ID" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# 4. Local files
rm -rf www tls-policy.json site-policy.json report.txt doc.txt old.txt secret.txt
```

`delete-objects` takes up to 1,000 keys per call; if the second command errors with a null `Objects` list, there were no delete markers left and you can move on. Verify with `aws s3 ls | grep ch11-` (no output).

## 6. Common mistakes

- **Disabling Block Public Access on a bucket that holds private data.** Public content belongs in its own bucket (or behind CloudFront with a private bucket).
- **`Resource: arn:aws:s3:::bucket` for object actions.** `s3:GetObject` needs `arn:aws:s3:::bucket/*`; `s3:ListBucket` needs the bucket ARN without `/*`.
- **Re-enabling ACLs "to make it work".** Fix the policy instead; ACLs scatter permissions across millions of objects.
- **Assuming SSE-S3 protects against misconfigured access.** It protects disks, not permissions; anyone allowed to `GetObject` gets plaintext. SSE-KMS with a customer managed key adds a second permission check.
- **Expecting HTTPS on the website endpoint.** It's HTTP only; use CloudFront for HTTPS and custom domains.
- **Long-lived presigned URLs for sensitive data.** Keep expiry short; anyone with the link can use it.
- **Thinking `aws s3 rb --force` empties a versioned bucket.** Old versions and delete markers remain; delete them explicitly.
- **Forgetting the account-level BPA after a lab.** Turn it back on.

## 7. Review questions

1. A user in your account has no IAM permissions for S3, but the bucket policy allows their user ARN `s3:GetObject`. Can they read objects? What if they were in a different account?
2. You attach a public-read bucket policy and get `AccessDenied` even though you're an administrator. What is the most likely cause?
3. Why are ACLs disabled by default on new buckets, and what setting controls this?
4. What extra protection does SSE-KMS with a customer managed key give over SSE-S3?
5. A user deleted `contract.pdf` from a versioned bucket. How do you get it back?
6. Give two limitations of the S3 website endpoint and the usual fix.
7. Name three root causes behind historic public S3 bucket breaches, and the modern control that addresses each.

<details>
<summary>Answers</summary>

1. Yes, within the same account an Allow in either the IAM policy or the bucket policy is enough (if nothing denies). From a different account, their own account must also allow it in an IAM policy.
2. Block Public Access, at the bucket or account level (`BlockPublicPolicy`), rejects policies that grant public access, regardless of who you are.
3. ACLs were hard to audit, misunderstood (for example "Authenticated Users" meaning any AWS account) and could leave the bucket owner unable to control objects. The Object Ownership setting `BucketOwnerEnforced` disables them and makes the bucket owner own all objects.
4. Readers need `kms:Decrypt` on the key in addition to S3 permissions, so a mistaken bucket policy alone doesn't expose plaintext; every key use is logged in CloudTrail; you control the key policy and can disable the key.
5. List versions, find the delete marker that is the current version, and delete that marker (`delete-object --version-id <marker-id>`). The previous version becomes current again.
6. HTTP only (no HTTPS), and it requires the bucket to be public (also: custom domains need the bucket name to match). Fix: serve through CloudFront with a private bucket and an ACM certificate.
7. Examples: buckets made public by a policy or ACL (Block Public Access); "any authenticated AWS user" ACL grants (ACLs disabled by Object Ownership); unknown, unmonitored buckets (Access Analyzer/Security Hub findings, tagging); readable data once exposed (SSE-KMS with customer managed keys); stolen role credentials via SSRF (IMDSv2).

</details>

## Key takeaways

- S3 is **private by default**, with Block Public Access on, ACLs disabled and encryption on for every new bucket.
- Access is the result of **IAM policies + bucket policies**, with **Block Public Access** overriding anything public and **explicit Deny** beating everything.
- Use **bucket policies, not ACLs**; enforce HTTPS; prefer **SSE-KMS** for sensitive data.
- Share private objects with short-lived **presigned URLs**; protect against mistakes with **versioning**.
- S3 website hosting is great for simple public sites, but it's **HTTP-only and public**; production sites go behind CloudFront.

**Previous:** [Chapter 10 · S3 Fundamentals](10-s3-fundamentals.md)
**Next:** [Chapter 12 · VPC Basics, Security Groups and NACLs](12-vpc-security-groups-and-nacls.md)
