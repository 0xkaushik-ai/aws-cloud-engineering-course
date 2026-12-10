# Chapter 10 · CloudFront CDN

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Foundation Chapter 11 · S3 Security and Static Websites](../01-Foundation/11-s3-security-and-static-websites.md), [Chapter 03 · Elastic Load Balancing](03-elastic-load-balancing.md), [Chapter 05 · Route 53 and DNS Routing](05-route53-and-dns-routing.md), [Chapter 09 · S3 Advanced](09-s3-advanced.md)
> **Exam relevance:** SAA-C03 Domain 3 (High-Performing Architectures) and Domain 1 (Secure Architectures); DVA-C02 Domain 1 (Development) and Domain 2 (Security: signed URLs); SOA-C02 Domain 5 (Networking and Content Delivery)

## Learning objectives

By the end of this chapter you can:

- Explain how a CDN works: edge locations, regional edge caches, Origin Shield, hits and misses.
- Put S3, an ALB or any HTTP server behind CloudFront, and lock an S3 origin with Origin Access Control.
- Design cache behaviors with cache policies, origin request policies and response headers policies.
- Control freshness with TTLs, `Cache-Control` headers, versioned file names and invalidations.
- Serve a custom domain over HTTPS with an ACM certificate from us-east-1.
- Protect private content with signed URLs and signed cookies.
- Choose between CloudFront Functions and Lambda@Edge.
- Configure geo restriction and origin failover.

---

## 1. Theory

### 1.1 What a CDN does

A **content delivery network (CDN)** keeps copies of your content in data centers close to your users. Without one, a user in Sydney fetching an image from us-east-1 crosses the Pacific on every request (≈200 ms round trip, many round trips per page). With CloudFront, the second user in Sydney gets it from a Sydney edge location in a few milliseconds.

```
 User (Sydney) ──TLS──> Edge location (Sydney)
                           │ cache hit?  yes → respond in ~10 ms
                           │ no
                           v
                        Regional edge cache (Asia Pacific, bigger, longer retention)
                           │ hit? yes → respond, fill edge
                           │ no
                           v
                   (optional) Origin Shield (one chosen region, collapses misses)
                           │
                           v   over the AWS backbone, persistent connections
                        Origin: S3 bucket / ALB / API Gateway / any HTTP server
```

**Benefits beyond caching:**

| Benefit | How |
|---|---|
| Lower latency even for uncached (dynamic) content | TLS terminates near the user; traffic rides the AWS backbone; connections to the origin are reused |
| Origin offload | Hits never reach your servers or bucket. Lower cost and fewer instances |
| Security | DDoS protection with AWS Shield Standard included; AWS WAF integration; origin hidden behind CloudFront (Professional [Chapter 12](../03-Professional/12-edge-security-waf-shield-firewall.md)) |
| Cost | Data transfer from AWS origins to CloudFront is free; CloudFront egress is often cheaper than EC2/S3 egress. A generous always-free tier exists (check current) |
| Edge logic | Redirects, header manipulation, authentication at the edge |

**Key terms:**

- **Distribution:** your CloudFront configuration, with a domain like `d111111abcdef8.cloudfront.net`.
- **Origin:** where CloudFront fetches content when it doesn't have it.
- **Cache hit ratio:** share of requests served from cache. Watch it in the CloudFront console reports and the `CacheHitRate` metric (with additional metrics enabled).
- **Price class:** which edge locations you use. `PriceClass_All`, `PriceClass_200`, `PriceClass_100` (cheapest regions only: North America, Europe, and a few others; check current list).
- **Origin Shield:** an extra caching layer in one region you pick, so all edges miss into one place. Raises hit ratio and protects fragile origins; extra cost.

### 1.2 Origins

| Origin type | Typical use | Notes |
|---|---|---|
| **S3 bucket (REST endpoint)** | Static assets, SPA, downloads | Keep bucket private; use **Origin Access Control** |
| **S3 static website endpoint** | Need S3 website redirects/index documents | Treated as a **custom origin** (HTTP only); bucket must be public, so OAC can't be used. Prefer REST endpoint + CloudFront Function for index rewrites |
| **Application Load Balancer** | Dynamic web apps, APIs | ALB must be reachable by CloudFront; restrict it (see below) |
| **EC2 / any HTTP server** | Custom origins | Public DNS name required unless you use VPC origins |
| **VPC origins** | Private ALB, NLB or EC2 in private subnets | CloudFront reaches them without them being internet-facing (newer feature; check supported origin types) |
| **API Gateway, Lambda function URLs, MediaStore/MediaPackage** | APIs, serverless, video | |

**Locking a custom origin (ALB) so users can't bypass CloudFront:**

1. Allow only CloudFront's IP ranges into the ALB security group using the **AWS-managed prefix list** `com.amazonaws.global.cloudfront.origin-facing`.
2. Add a **custom origin header** (for example `X-Origin-Verify: <secret>`) in CloudFront and have an ALB listener rule (or WAF) reject requests without it.
3. Or use **VPC origins** and keep the ALB internal.

### 1.3 Origin Access Control (OAC) for S3

```
User ──> CloudFront ──SigV4-signed request (as cloudfront.amazonaws.com)──> S3 bucket (Block Public Access ON)
                                                                             bucket policy: allow s3:GetObject
                                                                             to service principal cloudfront.amazonaws.com
                                                                             only if AWS:SourceArn = this distribution
User ──direct to S3──> 403 AccessDenied
```

- **OAC** signs CloudFront's requests to S3 with SigV4. The bucket stays private; only your distribution can read it.
- It replaces the legacy **Origin Access Identity (OAI)**. OAC supports SSE-KMS encrypted objects, all regions, and PUT/POST/DELETE to S3. Use OAC for new work; OAI still appears in exam questions as the older answer.
- **SSE-KMS:** the KMS key policy must also allow `cloudfront.amazonaws.com` to `kms:Decrypt` with the same `AWS:SourceArn` condition.
- Without `s3:ListBucket` in the bucket policy, missing objects return **403** instead of **404**. Map that with a custom error response if it matters (for SPAs, map 403/404 to `/index.html` with status 200).

### 1.4 Cache behaviors

A distribution has a **default cache behavior** (`*`) and optionally more behaviors matched by **path pattern**, evaluated in order (first match wins):

| Precedence | Path pattern | Origin | Cache policy | Notes |
|---|---|---|---|---|
| 0 | `/api/*` | ALB | CachingDisabled | All methods allowed; forward auth headers and cookies |
| 1 | `/static/*` | S3 | CachingOptimized | GET/HEAD only, compress |
| 2 | `/private/*` | S3 | CachingOptimized | Trusted key group (signed URLs required) |
| Default | `*` | S3 | CachingOptimized | Function rewrites `/about` → `/about/index.html` |

Per-behavior settings:

- **Viewer protocol policy:** `allow-all`, `redirect-to-https` (most common) or `https-only`.
- **Allowed HTTP methods:** `GET, HEAD`; `GET, HEAD, OPTIONS`; or all seven (needed for APIs and form posts). Only GET/HEAD (and optionally OPTIONS) responses are cached.
- **Compression:** gzip and Brotli at the edge when the viewer supports them.
- **Cache, origin request and response headers policies** (next section).
- **Function associations** (section 1.9), **trusted key groups** (section 1.8), **field-level encryption**, **real-time logs**.

### 1.5 Cache policies, origin request policies, response headers policies

The **cache key** is what identifies "the same object". By default it is just the domain and the path. Everything you add to the key splits the cache and lowers the hit ratio.

| Policy | Controls | Example |
|---|---|---|
| **Cache policy** | Which headers, cookies and query strings are **in the cache key** (and therefore also forwarded), plus min/default/max TTL | `CachingOptimized`: nothing extra in the key, TTL default 1 day. `CachingDisabled`: TTL 0 |
| **Origin request policy** | What is **forwarded to the origin without being in the cache key** | `AllViewerExceptHostHeader` for an API behind API Gateway; `CORS-S3Origin` |
| **Response headers policy** | Headers CloudFront **adds to responses** | `SecurityHeadersPolicy` (HSTS, X-Frame-Options...), CORS headers, custom headers |

AWS provides **managed policies** for common cases; create custom ones when needed.

```
Viewer request: GET /products?id=42&utm_source=mail  Cookie: session=abc; theme=dark  Accept-Language: de

Cache policy: query string "id" only, no cookies, no headers
   → cache key = d123.cloudfront.net/products?id=42
     (utm_source, cookies and Accept-Language don't fragment the cache)

Origin request policy: forward cookie "session" and header Accept-Language
   → origin still receives them, so it can personalize... but beware: the cached
     response will be shared by everyone with id=42. Only forward what does
     not change the response, or put it in the cache key.
```

**Rule:** anything that changes the response **must** be in the cache key. Anything the origin needs that does not change the response goes in the origin request policy. Never put `Authorization` or session cookies in a shared cached behavior unless the response is identical for all users.

### 1.6 TTLs, Cache-Control and invalidations

How long an object stays cached is decided by the origin's headers within the cache policy's limits:

| Origin sends | Result |
|---|---|
| `Cache-Control: max-age=600` (or `s-maxage=600`, which applies to shared caches only) | Cached 600 s, clamped between the policy's **minimum TTL** and **maximum TTL** |
| `Cache-Control: no-cache`, `no-store` or `private` | Not cached, unless the policy's minimum TTL > 0 |
| No caching headers | Policy's **default TTL** (86,400 s in CachingOptimized) |
| `Expires` header | Used if no `Cache-Control` |

When content changes before its TTL ends, you have two options:

| Approach | How | Trade-off |
|---|---|---|
| **Versioned file names** (preferred) | `app.3f9c1e.js`, `logo-v17.png`; HTML references the new name | Instant, free, old and new versions coexist, works with long TTLs (1 year) |
| **Invalidation** | `create-invalidation --paths "/index.html"` | Takes seconds to minutes to propagate; a number of paths per month are free, then each path is charged (check current). `/*` counts as one path but empties everything |

**Typical pattern:** HTML with a short TTL (60 s) or invalidated on each deploy, fingerprinted assets with `max-age=31536000, immutable`.

**Stale content and errors:** with `stale-while-revalidate` and `stale-if-error` directives, CloudFront can serve stale copies while refreshing or when the origin fails. Custom **error caching minimum TTL** controls how long a 5xx/4xx is cached (default 10 s): set it low for APIs.

### 1.7 HTTPS, custom domains and ACM

Two TLS connections exist:

```
Viewer ──(1) viewer protocol policy, certificate for www.example.com──> CloudFront ──(2) origin protocol policy──> Origin
```

**Custom domain checklist:**

1. Request an **ACM certificate in us-east-1** (N. Virginia) for `www.example.com` (and `example.com` if needed). CloudFront is a global service and **only** reads certificates from us-east-1, regardless of where your origin lives. This is a classic exam trap. (An ALB uses a certificate in **its own** region.)
2. Validate with DNS (a CNAME record in Route 53; ACM renews automatically while it stays).
3. Add the domain under **Alternate domain names (CNAMEs)** in the distribution and attach the certificate. You must prove control with a valid certificate covering the name.
4. **SSL support method:** `sni-only` (free; all modern clients). Dedicated IP is legacy and expensive.
5. **Security policy:** minimum TLS version, e.g. `TLSv1.2_2021`.
6. In Route 53, create an **alias A/AAAA record** pointing at the distribution (alias target hosted zone ID for CloudFront is `Z2FDTNDATAQYW2`). Apex domains (`example.com`) need an alias, not a CNAME (Chapter 05).

**Origin side:** S3 REST origins use HTTPS automatically. For an ALB origin, use `https-only` origin protocol policy with a certificate on the ALB (from ACM in the ALB's region) whose name matches the origin domain CloudFront uses.

### 1.8 Signed URLs and signed cookies

For private content (paid videos, customer invoices) you can require CloudFront to verify a **signature** before serving.

| | Signed URL | Signed cookies |
|---|---|---|
| Grants access to | One file (or a wildcard path with a custom policy) | Many files (e.g. all segments of an HLS video, a whole members area) |
| Client change | Use a different URL | No URL changes; browser sends cookies |
| Good for | Download links, RTMP-less single files, clients without cookies | Streaming with hundreds of segment files, sites |

**Canned vs custom policy:** a canned policy only has an expiry time. A custom policy can add a start time, an IP range and a wildcard resource.

**How it's set up (current method):**

1. Generate an RSA key pair; upload the **public key** to CloudFront.
2. Put it in a **key group**.
3. On the behavior, set **trusted key groups** to that key group.
4. Your application (holding the private key, ideally in Secrets Manager) signs URLs or sets cookies for authorized users.

The legacy method used **CloudFront key pairs created by the root user** ("trusted signers"). Avoid it; key groups are managed with IAM and don't need root.

**CloudFront signed URLs vs S3 presigned URLs (Chapter 09):** S3 presigned URLs grant direct access to the bucket, signed by an IAM identity, no caching. CloudFront signed URLs go through the CDN (cached, edge-served), signed by your key, and work even when the origin is not S3.

### 1.9 CloudFront Functions vs Lambda@Edge

Both run your code at the edge, at four possible points:

```
Viewer ──viewer request──> [cache] ──origin request──> Origin
Viewer <─viewer response── [cache] <─origin response── Origin
```

| | CloudFront Functions | Lambda@Edge |
|---|---|---|
| Runtime | JavaScript (CloudFront's own runtime) | Node.js, Python |
| Events | Viewer request, viewer response | All four |
| Runs at | All edge locations | Regional edge caches |
| Execution time | Sub-millisecond (strict limit) | Up to 5 s (viewer events), 30 s (origin events) |
| Memory / package size | Very small (2 MB memory, 10 KB code; check current) | Larger (up to GBs for origin events; check current) |
| Network calls, file system | No | Yes |
| Request body access | No | Yes (when configured) |
| Data store | CloudFront **KeyValueStore** | Anything reachable (DynamoDB, S3...) |
| Scale and cost | Millions of requests per second, very cheap | Lower scale, higher per-request and duration cost |
| Deployed from | CloudFront | Lambda in **us-east-1**, replicated globally; must reference a published version |

**Use CloudFront Functions for:** URL rewrites and redirects, header normalization (to improve hit ratio), adding security headers, simple token/JWT validation, A/B cookie assignment.

**Use Lambda@Edge for:** calling external services for authentication, generating responses from other data, image resizing at origin response, anything needing the body, network or more than a millisecond.

**When NOT to use either:** logic that belongs in the application; anything a managed policy already does (response headers policies add security headers without code).

### 1.10 Geo restriction

- **Allow list** (`whitelist` in the API) or **block list** (`blacklist`) of countries, based on the viewer's IP country. Applies to the whole distribution.
- Blocked viewers get **403**. You can configure a custom error page.
- For finer rules (per path, combined with rate limits, or showing a different page), use **AWS WAF geo match** rules or a CloudFront Function reading the `cloudfront-viewer-country` header.
- Common reasons: content licensing, sanctions compliance.

### 1.11 Origin failover

An **origin group** has a primary and a secondary origin. If the primary returns a configured status code (for example 500, 502, 503, 504, 403, 404) or times out, CloudFront retries the **same request** against the secondary.

```
             +--> Primary: S3 bucket us-east-1  ── 503 / timeout
CloudFront --+
             +--> Secondary: S3 bucket us-west-2 (CRR replica, Chapter 09)  ── 200
```

- Works for **GET, HEAD and OPTIONS** only (cacheable reads). Writes are not retried.
- Failover is **per request**; there is no health check state. Each request tries the primary first (tune origin connection timeout and attempts to fail fast).
- Combine with **S3 Cross-Region Replication** for a highly available static site, or with two ALBs in two regions for read-heavy apps. For dynamic, write-heavy failover use Route 53 failover records (Chapter 05) or a multi-region design (Senior [Chapter 05](../04-Senior/05-multi-region-architecture.md)).

### 1.12 Logging, monitoring and cost levers

- **Standard logs** (access logs) to S3, CloudWatch Logs or Firehose; **real-time logs** to Kinesis Data Streams for second-level analysis.
- CloudWatch metrics: `Requests`, `BytesDownloaded`, `4xxErrorRate`, `5xxErrorRate`, plus paid **additional metrics** such as `CacheHitRate` and `OriginLatency`. CloudFront metrics live in **us-east-1**.
- Cost levers: higher hit ratio (smaller cache key, longer TTLs, Origin Shield), price class, compression, the CloudFront Security Savings Bundle, and flat-rate pricing plans that AWS has introduced for some workloads (check current offers).

---

## 2. Real-world scenario

### "Trailmark Maps" and the slow, expensive global launch

Trailmark Maps sells offline hiking maps through a web app. The SPA and map tiles live in an S3 bucket in us-east-1 configured as a public website; the API runs on an ALB in us-east-1.

**The problems after launching in Europe and Australia:**

- Users in Sydney wait 4.8 s for the first page; each map view loads ~120 tiles.
- S3 data transfer out is the biggest line on the bill: 85 TB/month of tiles.
- The bucket is public; competitors scraped the premium tile sets.
- A security review found the ALB reachable directly, bypassing the WAF they planned.
- Deploys use the same file names, so users get mixed old/new JavaScript for up to a day.
- Licensing forbids serving two premium regions' maps to one particular country.

**The solution:**

| Problem | Fix |
|---|---|
| Distance latency | CloudFront distribution, `PriceClass_All`, HTTP/2 and HTTP/3, compression |
| S3 egress cost | Tiles cached with `CachingOptimized`, `Cache-Control: max-age=2592000` on tiles; Origin Shield in us-east-1 |
| Public bucket | Bucket made private with Block Public Access; **OAC**; SPA index handled by a CloudFront Function rewrite instead of S3 website hosting |
| Premium tile scraping | `/premium/*` behavior with **trusted key group**; app issues **signed cookies** for 6 hours after checking the subscription |
| ALB bypass | `/api/*` behavior → ALB with `CachingDisabled` and `AllViewerExceptHostHeader`; ALB security group allows only the CloudFront origin-facing prefix list, plus custom header check |
| Mixed deploys | Build tool fingerprints assets (`app.8c1d2.js`, 1-year TTL); `index.html` TTL 60 s plus one invalidation per deploy |
| Licensing | WAF geo match rule on `/premium/*` for the restricted country (geo restriction would block the whole site) |
| Custom domain | `maps.trailmark.example` with ACM certificate in us-east-1, Route 53 alias |
| Regional S3 outage | Origin group: primary bucket us-east-1, secondary CRR replica in us-west-2 for GET requests |

**Outcome:** cache hit ratio 96% for tiles. Sydney first page load fell to 1.1 s. Monthly delivery cost dropped about 45% (CloudFront egress pricing plus far fewer origin requests). Scraping stopped; the direct-to-ALB path returns 403.

**Lesson:** CloudFront is not just a cache: it is where you terminate TLS, hide and protect origins, authorize private content and run cheap edge logic. Design the cache key deliberately and prefer versioned files over invalidations.

---

## 3. Commands

CloudFront is a global service; its API endpoint is in us-east-1. Use `--region us-east-1` (or set it as default) for CloudFront and its ACM certificates.

```bash
export AWS_REGION=us-east-1
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
BUCKET=lab10-site-$ACCOUNT
```

### 3.1 Find managed policies

```bash
aws cloudfront list-cache-policies --type managed \
  --query "CachePolicyList.Items[].[CachePolicy.Id,CachePolicy.CachePolicyConfig.Name]" --output table

aws cloudfront list-origin-request-policies --type managed \
  --query "OriginRequestPolicyList.Items[].[OriginRequestPolicy.Id,OriginRequestPolicy.OriginRequestPolicyConfig.Name]" --output table

aws cloudfront list-response-headers-policies --type managed \
  --query "ResponseHeadersPolicyList.Items[].[ResponseHeadersPolicy.Id,ResponseHeadersPolicy.ResponseHeadersPolicyConfig.Name]" --output table
```

- `--type managed`: AWS-provided policies (`custom` lists yours). Use the IDs in distribution configs.

### 3.2 Create an Origin Access Control

```bash
OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config Name=lab10-oac,Description="Lab 10 S3 OAC",SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3 \
  --query OriginAccessControl.Id --output text)
```

| Field | Meaning |
|---|---|
| `SigningProtocol=sigv4` | The only supported protocol |
| `SigningBehavior=always` | Always sign origin requests (recommended); `never` and `no-override` exist |
| `OriginAccessControlOriginType=s3` | OAC for S3 (other types exist for MediaStore, Lambda URLs) |

### 3.3 Create a CloudFront Function

```bash
cat > rewrite.js <<'EOF'
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  if (uri.endsWith('/')) {
    request.uri += 'index.html';
  } else if (!uri.includes('.')) {
    request.uri += '/index.html';
  }
  return request;
}
EOF

aws cloudfront create-function --name lab10-rewrite \
  --function-config Comment="Append index.html",Runtime=cloudfront-js-2.0 \
  --function-code fileb://rewrite.js
```

- `Runtime=cloudfront-js-2.0`: current JavaScript runtime for CloudFront Functions.
- `fileb://`: send the file as raw bytes.

Test before publishing:

```bash
cat > event.json <<'EOF'
{"version":"1.0","context":{"eventType":"viewer-request"},"viewer":{"ip":"198.51.100.10"},
 "request":{"method":"GET","uri":"/docs/","headers":{},"cookies":{},"querystring":{}}}
EOF
ETAG=$(aws cloudfront describe-function --name lab10-rewrite --query ETag --output text)
aws cloudfront test-function --name lab10-rewrite --if-match $ETAG \
  --stage DEVELOPMENT --event-object fileb://event.json \
  --query "TestResult.{Output:FunctionOutput,Utilization:ComputeUtilization}"
```

- `--if-match`: the current ETag (CloudFront uses ETags for optimistic locking on every update/delete).
- `ComputeUtilization`: percentage of the allowed execution time used; keep it low.

Publish to LIVE (required before a distribution can use it):

```bash
aws cloudfront publish-function --name lab10-rewrite --if-match $ETAG
FN_ARN=$(aws cloudfront describe-function --name lab10-rewrite --stage LIVE \
  --query FunctionSummary.FunctionMetadata.FunctionARN --output text)
```

### 3.4 Create the distribution

```bash
CACHE_OPT=$(aws cloudfront list-cache-policies --type managed \
  --query "CachePolicyList.Items[?contains(CachePolicy.CachePolicyConfig.Name,'CachingOptimized')]|[0].CachePolicy.Id" --output text)

cat > dist.json <<EOF
{
  "CallerReference": "lab10-$(date +%s)",
  "Comment": "Lab 10 static site",
  "Enabled": true,
  "DefaultRootObject": "index.html",
  "PriceClass": "PriceClass_100",
  "HttpVersion": "http2and3",
  "Origins": {
    "Quantity": 1,
    "Items": [{
      "Id": "s3-site",
      "DomainName": "$BUCKET.s3.us-east-1.amazonaws.com",
      "OriginAccessControlId": "$OAC_ID",
      "S3OriginConfig": { "OriginAccessIdentity": "" }
    }]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "s3-site",
    "ViewerProtocolPolicy": "redirect-to-https",
    "CachePolicyId": "$CACHE_OPT",
    "Compress": true,
    "AllowedMethods": {
      "Quantity": 2, "Items": ["GET","HEAD"],
      "CachedMethods": { "Quantity": 2, "Items": ["GET","HEAD"] }
    },
    "FunctionAssociations": {
      "Quantity": 1,
      "Items": [{ "FunctionARN": "$FN_ARN", "EventType": "viewer-request" }]
    }
  },
  "Restrictions": {
    "GeoRestriction": { "RestrictionType": "none", "Quantity": 0 }
  }
}
EOF

DIST_ID=$(aws cloudfront create-distribution --distribution-config file://dist.json \
  --query Distribution.Id --output text)
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID --query Distribution.DomainName --output text)
```

| Field | Meaning |
|---|---|
| `CallerReference` | Unique string preventing accidental duplicate creation |
| `DefaultRootObject` | Object returned for `/` |
| `PriceClass_100` | Cheapest set of edge locations |
| `DomainName` | The bucket's **regional REST** endpoint (not the website endpoint) |
| `S3OriginConfig.OriginAccessIdentity: ""` | Empty because we use OAC, not legacy OAI |
| `ViewerProtocolPolicy` | Redirect HTTP to HTTPS |
| `CachePolicyId` | Managed CachingOptimized |
| `FunctionAssociations` | Run the rewrite function on every viewer request |
| `GeoRestriction` | `none`, `whitelist` (allow list) or `blacklist` (block list) with ISO country codes |

Wait for deployment (several minutes):

```bash
aws cloudfront wait distribution-deployed --id $DIST_ID
```

### 3.5 Bucket policy for OAC

```bash
cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontOAC",
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::$BUCKET/*",
    "Condition": { "StringEquals": { "AWS:SourceArn": "arn:aws:cloudfront::$ACCOUNT:distribution/$DIST_ID" } }
  }]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET --policy file://bucket-policy.json
```

- `Principal.Service`: the CloudFront service, not a user or role.
- `AWS:SourceArn`: only **this** distribution, not every CloudFront distribution in the world.

### 3.6 Test caching

```bash
curl -sI https://$DIST_DOMAIN/ | grep -iE 'x-cache|age|cache-control|via'
curl -sI https://$DIST_DOMAIN/ | grep -iE 'x-cache|age'
```

Example output, second call:

```
x-cache: Hit from cloudfront
age: 12
```

- `x-cache`: `Miss from cloudfront` on the first request at that edge, then `Hit from cloudfront`.
- `age`: seconds the object has been in the edge cache.

### 3.7 Invalidations

```bash
INV_ID=$(aws cloudfront create-invalidation --distribution-id $DIST_ID \
  --paths "/index.html" "/docs/*" --query Invalidation.Id --output text)
aws cloudfront wait invalidation-completed --distribution-id $DIST_ID --id $INV_ID
```

- `--paths`: one or more paths, each starting with `/`; `*` only as the last character.

### 3.8 Custom domain with ACM (reference)

```bash
aws acm request-certificate --region us-east-1 \
  --domain-name www.example.com --subject-alternative-names example.com \
  --validation-method DNS
```

- `--region us-east-1`: **mandatory** for CloudFront certificates.

In the distribution config:

```json
"Aliases": { "Quantity": 1, "Items": ["www.example.com"] },
"ViewerCertificate": {
  "ACMCertificateArn": "arn:aws:acm:us-east-1:111122223333:certificate/abcd-...",
  "SSLSupportMethod": "sni-only",
  "MinimumProtocolVersion": "TLSv1.2_2021"
}
```

Route 53 alias record (Chapter 05):

```json
{"Changes":[{"Action":"UPSERT","ResourceRecordSet":{"Name":"www.example.com","Type":"A",
  "AliasTarget":{"HostedZoneId":"Z2FDTNDATAQYW2","DNSName":"d111111abcdef8.cloudfront.net","EvaluateTargetHealth":false}}}]}
```

### 3.9 Signed URLs with a key group (reference)

```bash
openssl genrsa -out private_key.pem 2048
openssl rsa -pubout -in private_key.pem -out public_key.pem

jq -n --arg k "$(cat public_key.pem)" \
  '{CallerReference:"lab10-key-1",Name:"lab10-key",EncodedKey:$k,Comment:"Lab 10 signing key"}' > pubkey.json
PUBKEY_ID=$(aws cloudfront create-public-key --public-key-config file://pubkey.json \
  --query PublicKey.Id --output text)

aws cloudfront create-key-group \
  --key-group-config "{\"Name\":\"lab10-signers\",\"Items\":[\"$PUBKEY_ID\"]}"
```

On a cache behavior, add:

```json
"TrustedKeyGroups": { "Enabled": true, "Quantity": 1, "Items": ["<key-group-id>"] }
```

Sign a URL (canned policy, expires at the given date):

```bash
aws cloudfront sign \
  --url https://$DIST_DOMAIN/private/report.pdf \
  --key-pair-id $PUBKEY_ID \
  --private-key file://private_key.pem \
  --date-less-than 2026-12-31
```

- `--key-pair-id`: with key groups, the **public key ID**.
- `--date-less-than`: expiry. Add `--date-greater-than` or `--ip-address` to produce a custom policy.

### 3.10 Origin group for failover (reference)

```json
"OriginGroups": {
  "Quantity": 1,
  "Items": [{
    "Id": "site-failover",
    "FailoverCriteria": { "StatusCodes": { "Quantity": 4, "Items": [500, 502, 503, 504] } },
    "Members": { "Quantity": 2, "Items": [ { "OriginId": "s3-east" }, { "OriginId": "s3-west" } ] }
  }]
}
```

The behavior's `TargetOriginId` then points at `site-failover`. Both origins must be defined under `Origins`.

### 3.11 Updating a distribution (the ETag dance)

```bash
aws cloudfront get-distribution-config --id $DIST_ID > current.json
ETAG=$(jq -r .ETag current.json)
jq '.DistributionConfig | .Restrictions.GeoRestriction = {"RestrictionType":"blacklist","Quantity":1,"Items":["KP"]}' \
  current.json > updated.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://updated.json
```

- `update-distribution` needs the **complete** config (only the `DistributionConfig` part) and the current ETag.
- This example blocks one country; `jq` must be installed.

### 3.12 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws cloudfront list-cache-policies --type managed` | Managed cache policy IDs |
| `aws cloudfront create-origin-access-control` | OAC for S3 origins |
| `aws cloudfront create-function` / `test-function` / `publish-function` | CloudFront Functions lifecycle |
| `aws cloudfront create-distribution` | New distribution from JSON config |
| `aws cloudfront wait distribution-deployed` | Wait until edges have the config |
| `aws cloudfront get-distribution-config` / `update-distribution` | Change a distribution (needs ETag) |
| `aws cloudfront create-invalidation` | Remove paths from edge caches |
| `aws acm request-certificate --region us-east-1` | Certificate for a CloudFront custom domain |
| `aws cloudfront create-public-key` / `create-key-group` | Signers for signed URLs/cookies |
| `aws cloudfront sign` | Generate a signed URL |
| `aws cloudfront delete-distribution` / `delete-function` / `delete-origin-access-control` | Cleanup |

---

## 4. Hands-on lab

**Goal:** a private S3 bucket served only through CloudFront with OAC, HTTPS, a URL-rewrite function, cache hits you can observe, an invalidation and a geo restriction.

**Cost:** within CloudFront's always-free tier for this amount of traffic (check current terms) plus a few cents of S3. Invalidations: a lab uses only a couple of paths. Requires `jq` for steps 7 and cleanup.

1. Set the variables at the top of section 3. Create a private bucket and content:

   ```bash
   aws s3api create-bucket --bucket $BUCKET
   mkdir -p site/docs
   echo '<h1>Home v1</h1>' > site/index.html
   echo '<h1>Docs</h1>' > site/docs/index.html
   aws s3 sync site/ s3://$BUCKET/ --cache-control "max-age=300"
   ```

   Block Public Access is on by default; leave it on.

2. Create the OAC (section 3.2) and the function: create, test, publish (section 3.3). Confirm the test output shows `"uri":"/docs/index.html"`.
3. Create the distribution (section 3.4). While it deploys, apply the bucket policy (section 3.5).
4. After `wait distribution-deployed`, test:

   ```bash
   curl -s https://$DIST_DOMAIN/            # Home v1
   curl -s https://$DIST_DOMAIN/docs/       # Docs (rewritten by the function)
   curl -s https://$DIST_DOMAIN/docs        # Docs (rewritten too)
   curl -sI http://$DIST_DOMAIN/ | head -3  # 301 redirect to HTTPS
   curl -sI https://$BUCKET.s3.amazonaws.com/index.html | head -1   # 403: the bucket is private
   ```

5. Observe caching with section 3.6: a `Miss`, then `Hit`, with `age` increasing.
6. Change content and see stale cache, then invalidate:

   ```bash
   echo '<h1>Home v2</h1>' > site/index.html
   aws s3 cp site/index.html s3://$BUCKET/index.html --cache-control "max-age=300"
   curl -s https://$DIST_DOMAIN/            # still v1 (cached)
   ```

   Run section 3.7 with `--paths "/index.html"`, wait, and curl again: `v2`. Because the viewer-request function rewrites `/` to `/index.html` **before** the cache lookup, both URLs share one cache key here. Without such a rewrite, `/` (served via `DefaultRootObject`) and `/index.html` are cached separately and you would invalidate both.

7. Geo restriction: run section 3.11 to block a country that is not yours, wait for deployment, confirm your requests still work. (To see a 403, block your own country temporarily, then revert.)
8. Look at the `x-amz-cf-pop` response header: it names the edge location that served you.

## 5. Cleanup

A distribution must be **disabled** and fully deployed before it can be deleted, and every step needs the latest ETag.

```bash
# 1. Disable the distribution
aws cloudfront get-distribution-config --id $DIST_ID > current.json
ETAG=$(jq -r .ETag current.json)
jq '.DistributionConfig | .Enabled = false' current.json > disabled.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://disabled.json
aws cloudfront wait distribution-deployed --id $DIST_ID

# 2. Delete the distribution
ETAG=$(aws cloudfront get-distribution --id $DIST_ID --query ETag --output text)
aws cloudfront delete-distribution --id $DIST_ID --if-match $ETAG

# 3. Delete the function (only after no distribution uses it)
ETAG=$(aws cloudfront describe-function --name lab10-rewrite --query ETag --output text)
aws cloudfront delete-function --name lab10-rewrite --if-match $ETAG

# 4. Delete the OAC
ETAG=$(aws cloudfront get-origin-access-control --id $OAC_ID --query ETag --output text)
aws cloudfront delete-origin-access-control --id $OAC_ID --if-match $ETAG

# 5. Empty and delete the bucket (not versioned in this lab)
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET

# 6. If you did section 3.9: key group, then public key
#    aws cloudfront list-key-groups ; aws cloudfront get-key-group --id <id> --query ETag
#    aws cloudfront delete-key-group --id <id> --if-match <etag>
#    aws cloudfront delete-public-key --id $PUBKEY_ID --if-match <etag from get-public-key>

rm -rf site rewrite.js event.json dist.json bucket-policy.json current.json updated.json disabled.json \
  pubkey.json private_key.pem public_key.pem
```

Disabling takes several minutes; a disabled distribution costs nothing but should still be deleted. If the function delete fails with "in use", the distribution is not fully deleted yet: wait and retry.

## 6. Common mistakes

- **Requesting the ACM certificate in the origin's region.** CloudFront only uses certificates from **us-east-1**.
- **Using the S3 website endpoint as the origin** and then wondering why OAC doesn't work. Use the REST endpoint plus a function for index rewrites.
- **Leaving the bucket or ALB publicly reachable,** so users and attackers bypass CloudFront, its cache and its WAF.
- **Putting cookies, all headers or all query strings in the cache key,** destroying the hit ratio.
- **Forwarding values that change the response without putting them in the cache key,** so one user's personalized page is served to others.
- **Invalidating `/*` on every deploy** instead of fingerprinting assets.
- **Forgetting the ETag (`--if-match`)** on updates and deletes, or trying to delete an enabled distribution.
- **Using Lambda@Edge for simple header or URL changes,** paying more and adding latency where a CloudFront Function or a response headers policy would do.
- **Expecting origin failover for POST requests.** Only GET, HEAD and OPTIONS fail over.
- **Using geo restriction when only part of the site must be blocked.** Use WAF or an edge function for path-level rules.

## 7. Review questions

1. What is the difference between a cache policy and an origin request policy?
2. Why must the certificate for a CloudFront custom domain be in us-east-1, and where does an ALB's certificate live?
3. *Scenario:* A company serves a static website from a private S3 bucket. Users must not be able to access the bucket directly, and objects are encrypted with SSE-KMS. What is the recommended configuration?
4. *Scenario:* A video platform must allow only paying subscribers to stream HLS videos, each made of hundreds of segment files, through CloudFront. Signed URLs or signed cookies?
5. *Scenario:* After every deployment, some users see old JavaScript for hours. What two approaches fix this, and which is preferred?
6. *Scenario:* A company needs to add security headers and redirect `/old/*` paths at the edge for millions of requests per second at the lowest cost. Which feature?
7. *Scenario:* A static site must keep serving reads if the primary S3 bucket's region has problems. What do you configure?
8. Why might a distribution's cache hit ratio be 15% even though all content is static?

<details>
<summary>Answers</summary>

1. A cache policy defines what goes into the cache key (headers, cookies, query strings, which are then also forwarded) and the TTLs. An origin request policy defines additional values forwarded to the origin **without** affecting the cache key.
2. CloudFront is a global service whose certificate integration reads only from ACM in us-east-1. An ALB uses an ACM certificate in its own region.
3. Keep Block Public Access on, use CloudFront with an **Origin Access Control** on the S3 REST endpoint, a bucket policy allowing `cloudfront.amazonaws.com` with `AWS:SourceArn` equal to the distribution ARN, and a KMS key policy allowing CloudFront to decrypt with the same condition.
4. Signed cookies: one authorization covers all the segment files without changing every URL.
5. Use versioned (fingerprinted) file names with long TTLs (preferred), or create invalidations on deploy. Usually: fingerprint assets and give `index.html` a short TTL or invalidate it.
6. CloudFront Functions on viewer request (redirects) and viewer response (headers), or a response headers policy for the headers.
7. An origin group with the primary bucket and a secondary bucket in another region populated by S3 Cross-Region Replication, failing over on 5xx (and optionally 403/404) responses.
8. The cache key is fragmented: headers, cookies or query strings (such as tracking parameters) are included, so each request looks unique. Use a cache policy that excludes them; also check TTLs and `Cache-Control: no-cache` headers from the origin.

</details>

## Key takeaways

- CloudFront brings content and TLS close to users, offloads origins and is your front door for security.
- Keep origins private: OAC for S3, prefix lists, custom headers or VPC origins for ALBs.
- Design the cache key on purpose: cache policy for what changes the response, origin request policy for what the origin merely needs.
- Prefer versioned file names to invalidations; HTML short, assets long.
- Certificates for CloudFront come from ACM in **us-east-1**.
- Signed URLs for single files, signed cookies for many; CloudFront Functions for light edge logic, Lambda@Edge for heavy logic; origin groups for read failover.

**Previous:** [Chapter 09 · S3 Advanced: Versioning, Lifecycle, Replication](09-s3-advanced.md) · **Next:** [Chapter 11 · Lambda Fundamentals](11-lambda-fundamentals.md)
