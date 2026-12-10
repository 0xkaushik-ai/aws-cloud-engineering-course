# Chapter 12 · API Gateway

> **Level:** Associate · **Time:** ~3.5 hours · **Prerequisites:** [Chapter 11 · Lambda Fundamentals](11-lambda-fundamentals.md), [Chapter 05 · Route 53 and DNS Routing](05-route53-and-dns-routing.md), [Chapter 10 · CloudFront CDN](10-cloudfront-cdn.md), [Chapter 05 · IAM Fundamentals](../01-Foundation/05-iam-fundamentals.md)
> **Exam relevance:** SAA-C03 (Domain 1: secure architectures, Domain 2: resilient and decoupled architectures), DVA-C02 (Domain 1: development, Domain 2: security, Domain 3: deployment), SOA-C02 (monitoring and networking)

## Learning objectives

By the end of this chapter you can:

- Choose between REST APIs, HTTP APIs and WebSocket APIs, and justify the choice in an exam question or a design review.
- Build a Lambda proxy integration and return a response API Gateway accepts.
- Use stages, deployments and stage variables to separate environments.
- Protect an API with throttling, usage plans and API keys, and explain why API keys are not authentication.
- Pick the right authorizer: IAM, Cognito user pools, JWT or a Lambda authorizer.
- Configure CORS correctly for each API type.
- Put an API behind a custom domain with an ACM certificate and Route 53.
- Enable REST API caching and know when it is worth the hourly charge.

---

## 1. Theory

### 1.1 What API Gateway does

**Amazon API Gateway is a managed front door for HTTP and WebSocket APIs.** It accepts requests from clients, authenticates and throttles them, transforms them if needed, forwards them to a backend (Lambda, any HTTP endpoint, a private ALB/NLB, or an AWS service directly), and returns the response.

```
 Client ──HTTPS──► API Gateway ─────────────────────────────────► Backend
                   │ TLS termination, custom domain               Lambda function
                   │ authorization (IAM/Cognito/JWT/Lambda)       HTTP endpoint
                   │ throttling, usage plans, quotas              VPC link -> private ALB/NLB
                   │ request validation and transformation        AWS service (SQS, Step Functions...)
                   │ caching (REST), access logs, metrics
```

What it removes from your code: TLS, routing, authentication plumbing, rate limiting, request validation and metrics. What it adds: another hop of latency (single-digit to low tens of ms), per-request cost, and hard limits such as a maximum integration timeout (historically 29 seconds; REST regional APIs can now request more; check current value) and a 10 MB payload limit.

API Gateway is **regional, multi-AZ and scales automatically**. You never size it.

### 1.2 Three API types

| | **REST API** (v1) | **HTTP API** (v2) | **WebSocket API** (v2) |
|---|---|---|---|
| Model | Request/response | Request/response | Persistent two-way connection |
| Price and latency | Higher | Lower (cheaper per million requests; check current prices) | Per message + connection minutes |
| Endpoint types | Edge-optimized, Regional, **Private** (only inside your VPC) | Regional | Regional |
| Authorizers | IAM, Cognito user pools, Lambda (TOKEN/REQUEST) | IAM, **JWT** (Cognito or any OIDC issuer), Lambda (REQUEST) | IAM, Lambda (on `$connect`) |
| API keys and usage plans | Yes | No | No |
| Caching | Yes | No | No |
| Request validation, mapping templates (VTL) | Yes | No (parameter mapping only) | Route selection, some mapping |
| AWS WAF | Yes | No (put CloudFront + WAF in front) | No |
| Resource policies | Yes | No | No |
| CORS | Manual (OPTIONS method + headers) | Built-in configuration | n/a |
| Default stage with auto-deploy | No | Yes (`$default`) | Optional |

**Rule of thumb:** start with an **HTTP API**. Choose **REST** when you need any of: API keys and usage plans, caching, WAF directly on the API, private APIs, request validation, VTL transformations, or direct AWS service integrations with transformation. Choose **WebSocket** when the server must push to clients (chat, live dashboards, multiplayer state).

**Edge-optimized vs Regional (REST):** edge-optimized puts an AWS-managed CloudFront distribution in front, which helps geographically spread clients. Regional is better when clients are in the same region or when you want to put **your own** CloudFront distribution (with your cache policies and WAF) in front. Private APIs are reachable only through an interface VPC endpoint (`execute-api`), [Chapter 02](02-vpc-connectivity-peering-and-endpoints.md).

### 1.3 Integrations and the Lambda proxy

| Integration | What API Gateway sends | Typical use |
|---|---|---|
| **Lambda proxy** (`AWS_PROXY`) | The whole request (method, path, headers, query, body, auth context) as one JSON event | Most serverless APIs |
| Lambda non-proxy (`AWS`, REST only) | Whatever your mapping template builds | Legacy, or when you must reshape requests |
| **HTTP proxy** (`HTTP_PROXY`) | The request, passed through to a URL | Fronting an existing service |
| **AWS service** | A call to another AWS API (e.g. `SQS SendMessage`, `StepFunctions StartExecution`) | "Storage-first" APIs with no Lambda in the path |
| **Private integration** via **VPC link** | Request to a private ALB/NLB/Cloud Map service | Containers or EC2 in private subnets |
| Mock (REST) | A fixed response | CORS preflight, stubs |

With a **Lambda proxy**, your function must return a specific shape, or the client gets **502 Bad Gateway** ("Malformed Lambda proxy response"):

```python
def handler(event, context):
    # HTTP API, payload format 2.0: event["requestContext"]["http"]["method"], event["rawPath"]
    # REST API, payload format 1.0: event["httpMethod"], event["path"]
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"ok": True}),      # body must be a STRING
    }
```

HTTP APIs support **payload format 2.0**, which is simpler and also lets a function return a plain dict (API Gateway then assumes status 200 and JSON). REST APIs use format 1.0. Know which one your code expects: reading `event["httpMethod"]` on a 2.0 payload is a classic `KeyError`.

Status codes you must recognise:

| Code | Usual meaning |
|---|---|
| 403 `Missing Authentication Token` | Wrong path or method (the route doesn't exist), not necessarily an auth problem |
| 403 | Authorizer or resource policy denied; or IAM auth failed |
| 429 | Throttled (rate, burst or quota exceeded) |
| 502 | Backend returned an invalid response (bad Lambda proxy shape, function crashed) |
| 503 | Backend unavailable |
| 504 | Integration timeout exceeded |

### 1.4 Stages and deployments

A **stage** is a named, addressable snapshot of your API: `https://{api-id}.execute-api.us-east-1.amazonaws.com/{stage}/...`.

- **REST APIs:** changes do nothing until you **create a deployment** to a stage. Each stage has its own settings: throttling, caching, logging, canary.
- **HTTP APIs:** the `$default` stage can **auto-deploy** every change, and its URL has no stage prefix.
- **Stage variables** are key/value pairs per stage, usable in integration URIs. Classic pattern: `prod` stage points at Lambda alias `prod`, `dev` stage at alias `dev`, using `${stageVariables.alias}` in the integration ARN.
- **Canary deployments (REST):** a stage can send a percentage of traffic to a new deployment before promotion.

Many teams prefer **separate APIs per environment** (often in separate accounts) over stages, because a mistake in "dev" then can't touch "prod". Stages remain useful for versions (`v1`, `v2`) and quick tests.

### 1.5 Throttling and usage plans

API Gateway uses a **token bucket**: a steady-state **rate** (requests per second refilled) and a **burst** (bucket size). Requests over the limit get **429 Too Many Requests**.

Limits apply in layers, and the most restrictive wins:

```
 AWS account limit per region (default 10,000 rps steady, 5,000 burst; check current values; raisable)
   └─ stage-level default throttling
        └─ route/method-level throttling (e.g. POST /orders: 50 rps)
             └─ per-client: usage plan attached to an API key (REST only)
```

**Usage plans (REST only)** give each client (API key) a throttle and a **quota** (e.g. 10,000 requests per month). This is how you build tiered public APIs: "free: 10 rps, 1,000/day", "pro: 100 rps, 100,000/day".

**API keys are not authentication.** They are identifiers for metering and throttling, sent in the `x-api-key` header, and easily leaked from a client app. Always combine them with a real authorizer.

Throttling protects your **backend** too: a Lambda function with reserved concurrency of 50 ([Chapter 11](11-lambda-fundamentals.md)) behind an API with no throttle turns a traffic spike into a flood of 502s and 429s instead of a smooth 429.

### 1.6 Authorizers

| Authorizer | How the client proves identity | Where it fits | API types |
|---|---|---|---|
| **IAM** (SigV4) | Request signed with AWS credentials | Service-to-service, internal tools, apps using Cognito identity pools | REST, HTTP, WebSocket |
| **Cognito user pool** | `Authorization: <ID or access token>` from a Cognito user pool | Your own user sign-up/sign-in | REST |
| **JWT** | `Authorization: Bearer <JWT>` validated against an issuer and audience | Cognito, Auth0, Okta, Entra ID or any OIDC provider | HTTP |
| **Lambda authorizer** | Anything: a custom token, header, query string, IP | Legacy tokens, custom logic, multi-tenant lookups | REST (TOKEN or REQUEST), HTTP (REQUEST), WebSocket |

```
 Lambda authorizer flow
 Client ──token──► API Gateway ──(cache miss)──► authorizer Lambda ──► returns IAM policy
                         │                                              (REST) or
                         │◄─────────── Allow/Deny + context ────────────  {isAuthorized} (HTTP)
                         └── cache result for TTL (default 300 s) keyed by token
                         └── Allow: call backend with context   Deny: 403
```

Things that matter in practice:

- **Authorizer caching** saves Lambda invocations and latency but means a revoked token can work until the TTL expires. With REST TOKEN authorizers, the returned policy is cached for **all methods**: if it only allows `GET /orders`, a cached result can deny or allow other routes unexpectedly. Return a policy covering every method the token may use, or use REQUEST authorizers with the route in the cache key.
- **JWT authorizers** validate signature, expiry, issuer and audience with no Lambda at all, and can check **scopes** per route. Prefer them on HTTP APIs.
- **Resource policies (REST)** add a second layer: allow only certain source IPs, VPCs, VPC endpoints or AWS accounts.

### 1.7 CORS

Browsers block JavaScript on `https://app.example.com` from reading responses from `https://api.example.com` unless the API returns the right **CORS** headers. For "non-simple" requests (e.g. `Content-Type: application/json`, an `Authorization` header, `PUT`/`DELETE`), the browser first sends an **OPTIONS preflight**.

```
 Browser                                API
   │ OPTIONS /orders                     │
   │ Origin: https://app.example.com     │
   │ Access-Control-Request-Method: POST │
   │────────────────────────────────────►│
   │ 204  Access-Control-Allow-Origin: https://app.example.com
   │      Access-Control-Allow-Methods: GET,POST
   │      Access-Control-Allow-Headers: content-type,authorization
   │◄────────────────────────────────────│
   │ POST /orders  (real request)        │
```

- **HTTP API:** configure CORS on the API (`--cors-configuration`); API Gateway answers preflights itself and adds headers to responses.
- **REST API with Lambda proxy:** enabling CORS in the console creates an `OPTIONS` mock method, but **your Lambda must still return `Access-Control-Allow-Origin` in its own responses**, including error responses. Also add CORS headers to gateway responses (`DEFAULT_4XX`, `DEFAULT_5XX`), or a 403 from the authorizer looks like a CORS error in the browser.
- CORS is enforced by browsers only. It is **not** a security control against curl, scripts or other servers.

### 1.8 Custom domains

The default URL (`abc123.execute-api.us-east-1.amazonaws.com`) changes if you recreate the API. A **custom domain** (`api.example.com`) decouples clients from it:

1. Request an **ACM certificate** for the name. Edge-optimized REST endpoints need the certificate in **us-east-1**; regional endpoints need it **in the API's region**.
2. Create the custom domain name in API Gateway.
3. Map it to an API and stage (**API mappings**, or base path mappings in v1), e.g. `api.example.com/v1` -> API A `prod`, `api.example.com/v2` -> API B `prod`.
4. In Route 53, create an **alias A/AAAA record** pointing at the target domain name API Gateway gives you ([Chapter 05](05-route53-and-dns-routing.md)).

Once clients use the custom domain, consider disabling the default `execute-api` endpoint so nobody bypasses settings attached to the domain (e.g. mutual TLS).

### 1.9 Caching (REST only)

A REST API stage can provision a **dedicated cache** (sizes from 0.5 GB up to 237 GB). Responses are cached per method, keyed by path and chosen parameters/headers, with a TTL (default 300 s, maximum 3,600 s, 0 disables).

- **Billed per hour** for as long as it exists, whether or not it gets hits. Even the smallest size adds a noticeable monthly cost; check current prices.
- Clients can bypass with `Cache-Control: max-age=0` if they are allowed `execute-api:InvalidateCache`. Restrict that, or anyone can stampede your backend.
- Flush the whole stage cache with `aws apigateway flush-stage-cache`.

**When NOT to use it:** personalised responses (unless the user identity is in the cache key), write-heavy APIs, or when CloudFront in front of the API would cache more cheaply at the edge.

### 1.10 Observability

- **CloudWatch metrics:** `Count`, `4XXError`, `5XXError`, `Latency` (total) and `IntegrationLatency` (backend only). `Latency - IntegrationLatency` is API Gateway's own overhead plus authorizer time.
- **Access logs:** one structured line per request to a log group you choose, in a format you define with `$context` variables. Always enable them in production.
- **Execution logs (REST):** verbose request/response tracing. Useful for debugging; expensive and may log sensitive data at `INFO` with full data. Turn on briefly.
- **X-Ray tracing:** per-stage switch on REST APIs ([Professional Chapter 13](../03-Professional/13-observability-tracing-and-logging.md)).

---

## 2. Real-world scenario

### "Fieldly" opens its API to partners

**The company:** Fieldly sells farm-management software. Its mobile app talks to a Node.js monolith on two EC2 instances. 40 agricultural partners now want programmatic access to weather and soil data.

**The problem:**

- Partners will poll endpoints such as `GET /fields/{id}/forecast`; one pilot partner polled every second from 300 devices and slowed the app for everyone.
- Fieldly needs per-partner limits: 10 rps and 50,000 calls/day for standard partners, 100 rps for premium.
- The mobile app uses Cognito user pools; partners have their own OAuth identity provider.
- Forecast data changes every 15 minutes, but each request costs ~400 ms of database work.
- The mobile team also wants a new lightweight backend for push-style "frost alert" updates.

**The solution:**

| Need | API Gateway feature | Section |
|---|---|---|
| Partner API with per-partner rate and quota | **REST API** with usage plans "standard" and "premium", one API key per partner | 1.5 |
| Real authentication for partners | Lambda authorizer validating partner OAuth tokens, cached 300 s, keyed by token | 1.6 |
| Forecast DB load | Stage cache 0.5 GB, TTL 600 s, keyed on `{id}` | 1.9 |
| Protect the monolith | Method throttle on `/fields/{id}/forecast` + private integration over a VPC link to an internal ALB | 1.3, 1.5 |
| Stable URL | `partners.fieldly.example` custom domain, ACM cert, Route 53 alias | 1.8 |
| Mobile API | **HTTP API** with a **JWT authorizer** against the Cognito user pool, Lambda proxy integrations | 1.2, 1.6 |
| Frost alerts | **WebSocket API**; a Lambda posts to connected clients through the `@connections` callback URL | 1.2 |

**Outcome:** the noisy partner now gets 429s at 10 rps instead of degrading the app. The cache serves ~92% of forecast requests, and database CPU dropped from 70% to 15%. Partners onboard in minutes: create a key, attach it to a plan.

**Lesson:** pick the API type per audience. Partner-facing APIs need REST's metering and caching; the internal mobile API gets HTTP API's lower price and latency.

---

## 3. Commands

These commands build an **HTTP API** in front of a Lambda function, then show the REST-only features. Region `us-east-1`.

```bash
export AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

### 3.1 The backend function

Reuse the role from [Chapter 11](11-lambda-fundamentals.md) section 3.1 (`lab-lambda-role` with `AWSLambdaBasicExecutionRole`), or recreate it.

```bash
mkdir -p apigw-lab && cd apigw-lab
cat > api.py <<'EOF'
import json

def handler(event, context):
    method = event["requestContext"]["http"]["method"]
    path = event["rawPath"]
    claims = event.get("requestContext", {}).get("authorizer", {}).get("jwt", {}).get("claims", {})
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"method": method, "path": path, "user": claims.get("sub", "anonymous")}),
    }
EOF
zip api.zip api.py

aws lambda create-function --function-name lab-api \
  --runtime python3.12 --architectures arm64 --handler api.handler \
  --role arn:aws:iam::${ACCOUNT_ID}:role/lab-lambda-role \
  --zip-file fileb://api.zip --timeout 10
FN_ARN=arn:aws:lambda:us-east-1:${ACCOUNT_ID}:function:lab-api
```

### 3.2 Create an HTTP API, integration and routes

```bash
API_ID=$(aws apigatewayv2 create-api --name lab-http-api --protocol-type HTTP \
  --query ApiId --output text)

INT_ID=$(aws apigatewayv2 create-integration --api-id $API_ID \
  --integration-type AWS_PROXY \
  --integration-uri $FN_ARN \
  --payload-format-version 2.0 \
  --query IntegrationId --output text)

aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "GET /items" --target integrations/$INT_ID
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "POST /items" --target integrations/$INT_ID

aws apigatewayv2 create-stage --api-id $API_ID \
  --stage-name '$default' --auto-deploy
```

- `--protocol-type HTTP`: an HTTP API (`WEBSOCKET` for WebSocket APIs).
- `--integration-type AWS_PROXY` + `--integration-uri <lambda arn>`: Lambda proxy.
- `--payload-format-version 2.0`: the event shape our handler reads.
- `--route-key "GET /items"`: method + path. `$default` as a route key catches everything unmatched.
- `--target integrations/<id>`: the backend for this route.
- `--stage-name '$default' --auto-deploy`: every change goes live immediately, no stage prefix in the URL. Quote `$default` so the shell doesn't expand it.

A one-command alternative is **quick create**: `aws apigatewayv2 create-api --name x --protocol-type HTTP --target $FN_ARN` creates the integration, a `$default` route and an auto-deploying stage.

### 3.3 Let API Gateway invoke the function

```bash
aws lambda add-permission --function-name lab-api \
  --statement-id apigw-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:${ACCOUNT_ID}:${API_ID}/*/*/items"

API_URL=$(aws apigatewayv2 get-api --api-id $API_ID --query ApiEndpoint --output text)
curl -s $API_URL/items
```

```json
{"method": "GET", "path": "/items", "user": "anonymous"}
```

- `--source-arn arn:aws:execute-api:region:account:api-id/stage/method/path`: wildcards for stage and method, limited to `/items`. Without this permission, API Gateway returns **500** (`Internal server error`) and the API's logs say it couldn't invoke the function.

### 3.4 Throttling and access logs on the stage

```bash
aws logs create-log-group --log-group-name /apigw/lab-http-api
aws logs put-retention-policy --log-group-name /apigw/lab-http-api --retention-in-days 7

aws apigatewayv2 update-stage --api-id $API_ID --stage-name '$default' \
  --default-route-settings ThrottlingBurstLimit=5,ThrottlingRateLimit=2 \
  --access-log-settings "DestinationArn=arn:aws:logs:us-east-1:${ACCOUNT_ID}:log-group:/apigw/lab-http-api,Format='{\"requestId\":\"\$context.requestId\",\"ip\":\"\$context.identity.sourceIp\",\"route\":\"\$context.routeKey\",\"status\":\"\$context.status\",\"latency\":\"\$context.responseLatency\"}'"
```

- `--default-route-settings`: stage-wide throttle for every route (rate in rps, burst in requests). Per-route overrides use `--route-settings`.
- `--access-log-settings`: destination log group and a JSON format built from `$context` variables. The `\$` escapes stop the shell expanding them.

Test it:

```bash
for i in $(seq 1 20); do curl -s -o /dev/null -w "%{http_code}\n" $API_URL/items; done | sort | uniq -c
```

You should see some `429`s.

### 3.5 CORS on an HTTP API

```bash
aws apigatewayv2 update-api --api-id $API_ID --cors-configuration \
  '{"AllowOrigins":["https://app.example.com"],"AllowMethods":["GET","POST"],"AllowHeaders":["content-type","authorization"],"MaxAge":300}'

curl -s -i -X OPTIONS $API_URL/items \
  -H "Origin: https://app.example.com" \
  -H "Access-Control-Request-Method: POST" | grep -i access-control
```

```
access-control-allow-origin: https://app.example.com
access-control-allow-methods: GET,POST
access-control-allow-headers: authorization,content-type
access-control-max-age: 300
```

### 3.6 JWT authorizer with Cognito

```bash
POOL_ID=$(aws cognito-idp create-user-pool --pool-name lab-users \
  --query UserPool.Id --output text)
CLIENT_ID=$(aws cognito-idp create-user-pool-client --user-pool-id $POOL_ID \
  --client-name lab-cli --explicit-auth-flows ALLOW_USER_PASSWORD_AUTH ALLOW_REFRESH_TOKEN_AUTH \
  --query UserPoolClient.ClientId --output text)

AUTH_ID=$(aws apigatewayv2 create-authorizer --api-id $API_ID \
  --name cognito-jwt --authorizer-type JWT \
  --identity-source '$request.header.Authorization' \
  --jwt-configuration Audience=$CLIENT_ID,Issuer=https://cognito-idp.us-east-1.amazonaws.com/$POOL_ID \
  --query AuthorizerId --output text)

ROUTE_ID=$(aws apigatewayv2 get-routes --api-id $API_ID \
  --query "Items[?RouteKey=='POST /items'].RouteId" --output text)
aws apigatewayv2 update-route --api-id $API_ID --route-id $ROUTE_ID \
  --authorization-type JWT --authorizer-id $AUTH_ID
```

- `--identity-source`: where the token comes from.
- `--jwt-configuration Audience=...,Issuer=...`: API Gateway fetches the issuer's public keys and checks signature, expiry, `iss` and `aud` (for Cognito ID tokens `aud` is the app client ID; access tokens carry `client_id`, which HTTP API JWT authorizers also accept).
- Only `POST /items` is protected; `GET /items` stays public.

Create a user and call the API:

```bash
aws cognito-idp admin-create-user --user-pool-id $POOL_ID --username ana \
  --message-action SUPPRESS
aws cognito-idp admin-set-user-password --user-pool-id $POOL_ID --username ana \
  --password 'Lab-Passw0rd!2026' --permanent
TOKEN=$(aws cognito-idp initiate-auth --client-id $CLIENT_ID \
  --auth-flow USER_PASSWORD_AUTH --auth-parameters USERNAME=ana,PASSWORD='Lab-Passw0rd!2026' \
  --query AuthenticationResult.IdToken --output text)

curl -s -X POST $API_URL/items                                   # {"message":"Unauthorized"} (401)
curl -s -X POST $API_URL/items -H "Authorization: Bearer $TOKEN" # {"method":"POST",...,"user":"<sub>"}
```

### 3.7 REST API features: deployment, stage cache, usage plan

REST APIs use the `aws apigateway` (v1) command set.

```bash
REST_ID=$(aws apigateway create-rest-api --name lab-rest-api \
  --endpoint-configuration types=REGIONAL --query id --output text)
ROOT_ID=$(aws apigateway get-resources --rest-api-id $REST_ID \
  --query "items[?path=='/'].id" --output text)
RES_ID=$(aws apigateway create-resource --rest-api-id $REST_ID \
  --parent-id $ROOT_ID --path-part items --query id --output text)

aws apigateway put-method --rest-api-id $REST_ID --resource-id $RES_ID \
  --http-method GET --authorization-type NONE --api-key-required

aws apigateway put-integration --rest-api-id $REST_ID --resource-id $RES_ID \
  --http-method GET --type MOCK \
  --request-templates '{"application/json":"{\"statusCode\": 200}"}'
aws apigateway put-method-response --rest-api-id $REST_ID --resource-id $RES_ID \
  --http-method GET --status-code 200
aws apigateway put-integration-response --rest-api-id $REST_ID --resource-id $RES_ID \
  --http-method GET --status-code 200 \
  --response-templates '{"application/json":"{\"items\": [\"a\",\"b\"]}"}'

aws apigateway create-deployment --rest-api-id $REST_ID --stage-name prod
```

- `--endpoint-configuration types=REGIONAL`: or `EDGE` (default) or `PRIVATE`.
- `--api-key-required`: callers must send a valid `x-api-key` that belongs to a usage plan on this stage.
- `--type MOCK`: a fixed response, so this demo needs no backend. For Lambda you would use `--type AWS_PROXY --integration-http-method POST --uri arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/<fn-arn>/invocations`. Note the integration method is always **POST** for Lambda, whatever the client method.
- `create-deployment --stage-name prod`: nothing is live until you deploy.

Usage plan and API key:

```bash
KEY_ID=$(aws apigateway create-api-key --name partner-acme --enabled --query id --output text)
PLAN_ID=$(aws apigateway create-usage-plan --name standard \
  --api-stages apiId=$REST_ID,stage=prod \
  --throttle burstLimit=10,rateLimit=5 \
  --quota limit=1000,period=DAY \
  --query id --output text)
aws apigateway create-usage-plan-key --usage-plan-id $PLAN_ID --key-id $KEY_ID --key-type API_KEY

KEY_VALUE=$(aws apigateway get-api-key --api-key $KEY_ID --include-value --query value --output text)
REST_URL=https://$REST_ID.execute-api.us-east-1.amazonaws.com/prod/items
curl -s $REST_URL                                  # {"message":"Forbidden"}
curl -s $REST_URL -H "x-api-key: $KEY_VALUE"       # {"items": ["a","b"]}
```

Stage cache and method throttling via patch operations (the cache is **billed hourly**; delete it after the test):

```bash
aws apigateway update-stage --rest-api-id $REST_ID --stage-name prod --patch-operations \
  op=replace,path=/cacheClusterEnabled,value=true \
  op=replace,path=/cacheClusterSize,value=0.5 \
  op=replace,path=/~1items/GET/caching/enabled,value=true \
  op=replace,path=/~1items/GET/caching/ttlInSeconds,value=300 \
  op=replace,path=/~1items/GET/throttling/rateLimit,value=20

aws apigateway flush-stage-cache --rest-api-id $REST_ID --stage-name prod
```

- Paths use `~1` to encode `/` in the resource path (`/items` -> `~1items`).
- Turn the cache off with `op=replace,path=/cacheClusterEnabled,value=false`.

### 3.8 Custom domain (if you own a Route 53 domain)

```bash
CERT_ARN=$(aws acm request-certificate --domain-name api.example.com \
  --validation-method DNS --query CertificateArn --output text)
# create the validation CNAME in Route 53 (Chapter 05), then wait:
aws acm wait certificate-validated --certificate-arn $CERT_ARN

aws apigatewayv2 create-domain-name --domain-name api.example.com \
  --domain-name-configurations CertificateArn=$CERT_ARN,EndpointType=REGIONAL,SecurityPolicy=TLS_1_2
aws apigatewayv2 create-api-mapping --domain-name api.example.com \
  --api-id $API_ID --stage '$default' --api-mapping-key v1

aws apigatewayv2 get-domain-name --domain-name api.example.com \
  --query "DomainNameConfigurations[0].[ApiGatewayDomainName,HostedZoneId]"
```

Use the returned target name and hosted zone ID in a Route 53 alias record (`change-resource-record-sets`, [Chapter 05](05-route53-and-dns-routing.md)). Then `https://api.example.com/v1/items` reaches the HTTP API.

### 3.9 Command reference for this chapter

| Command | Purpose |
|---|---|
| `aws apigatewayv2 create-api --protocol-type HTTP\|WEBSOCKET` | Create an HTTP or WebSocket API |
| `aws apigatewayv2 create-integration` / `create-route` | Backend and route for an HTTP API |
| `aws apigatewayv2 create-stage` / `update-stage` | Stage, auto-deploy, throttling, access logs |
| `aws apigatewayv2 update-api --cors-configuration` | Built-in CORS for HTTP APIs |
| `aws apigatewayv2 create-authorizer --authorizer-type JWT\|REQUEST` | JWT or Lambda authorizer |
| `aws apigatewayv2 create-domain-name` / `create-api-mapping` | Custom domain |
| `aws apigateway create-rest-api` / `create-resource` / `put-method` / `put-integration` | Build a REST API |
| `aws apigateway create-deployment` | Deploy a REST API to a stage |
| `aws apigateway create-usage-plan` / `create-api-key` / `create-usage-plan-key` | Metering, quotas, per-client throttles |
| `aws apigateway update-stage --patch-operations` | REST stage cache, method throttling, logging |
| `aws apigateway flush-stage-cache` | Invalidate the whole REST stage cache |
| `aws lambda add-permission --principal apigateway.amazonaws.com` | Allow the API to invoke a function |

---

## 4. Hands-on lab

**Goal:** a public-read, authenticated-write HTTP API with throttling, CORS and access logs, plus a metered REST endpoint. Cost: pennies (the REST cache in step 7 is the only hourly charge; delete it within the hour).

1. Create the function and HTTP API (3.1 to 3.3). `curl $API_URL/items` returns JSON.
2. Call a route that doesn't exist (`curl -i $API_URL/nope`). Note the status code and body. Compare with the 403 `Missing Authentication Token` that a REST API returns for the same mistake.
3. Break the function on purpose: change it to return a plain string body without `statusCode` using payload format 1.0 (`aws apigatewayv2 update-integration --api-id $API_ID --integration-id $INT_ID --payload-format-version 1.0`). What does the client see, and why? Restore format 2.0.
4. Add throttling and access logs (3.4). Run the curl loop and count the 429s. Then read the logs: `aws logs tail /apigw/lab-http-api --since 10m`.
5. Configure CORS (3.5) and run the preflight curl. Then send the preflight with `Origin: https://evil.example` and compare the headers.
6. Add the JWT authorizer (3.6). Confirm `GET` works without a token, `POST` returns 401 without a token and 200 with one. Decode the token's payload (`echo $TOKEN | cut -d. -f2 | base64 -d 2>/dev/null`) and find `iss`, `aud` and `exp`.
7. Build the REST API with a usage plan (3.7). Exceed the throttle with a curl loop and watch for 429. *(Optional, billed hourly)* enable the 0.5 GB cache, call the endpoint twice, then disable the cache.
8. Look at the metrics for the HTTP API:

   ```bash
   aws cloudwatch get-metric-statistics --namespace AWS/ApiGateway --metric-name Count \
     --dimensions Name=ApiId,Value=$API_ID Name=Stage,Value='$default' \
     --start-time $(date -u -d '-1 hour' +%FT%TZ) --end-time $(date -u +%FT%TZ) \
     --period 300 --statistics Sum
   ```

## 5. Cleanup

```bash
# REST API: disable the cache first if you enabled it (stops hourly billing), then delete
aws apigateway update-stage --rest-api-id $REST_ID --stage-name prod \
  --patch-operations op=replace,path=/cacheClusterEnabled,value=false 2>/dev/null
aws apigateway delete-usage-plan-key --usage-plan-id $PLAN_ID --key-id $KEY_ID
aws apigateway update-usage-plan --usage-plan-id $PLAN_ID \
  --patch-operations op=remove,path=/apiStages,value=$REST_ID:prod
aws apigateway delete-usage-plan --usage-plan-id $PLAN_ID
aws apigateway delete-api-key --api-key $KEY_ID
aws apigateway delete-rest-api --rest-api-id $REST_ID

# Custom domain (only if you created one): mapping is removed with the domain
aws apigatewayv2 delete-domain-name --domain-name api.example.com 2>/dev/null
# also delete the Route 53 alias record and validation CNAME, then:
# aws acm delete-certificate --certificate-arn $CERT_ARN

# HTTP API (deletes its routes, integrations, authorizers and stages)
aws apigatewayv2 delete-api --api-id $API_ID

# Cognito
aws cognito-idp delete-user-pool-client --user-pool-id $POOL_ID --client-id $CLIENT_ID
aws cognito-idp delete-user-pool --user-pool-id $POOL_ID

# Lambda and logs
aws lambda delete-function --function-name lab-api
aws logs delete-log-group --log-group-name /aws/lambda/lab-api
aws logs delete-log-group --log-group-name /apigw/lab-http-api

# Role: only if you created it for this chapter (see Chapter 11 cleanup)
cd .. && rm -rf apigw-lab
```

The **REST stage cache** is the only item here that bills by the hour. If you enabled it, check it's gone: `aws apigateway get-stages --rest-api-id $REST_ID` should fail with `NotFoundException` after deletion.

## 6. Common mistakes

- **Treating API keys as authentication.** They identify a client for metering; anyone holding the string can use it.
- **Forgetting `lambda add-permission`**: the API returns 500 and the function never logs anything.
- **Returning a non-string `body`** or omitting `statusCode` in a Lambda proxy response: 502.
- **Reading payload 1.0 fields on a 2.0 event** (`event["httpMethod"]` on an HTTP API).
- **Changing a REST API and forgetting to deploy it**: the old version keeps serving.
- **CORS errors that are really 403/500 errors.** The gateway's error response lacks CORS headers, so the browser reports CORS. Check the API's access logs first.
- **Requesting the ACM certificate in the wrong region** for a custom domain (us-east-1 for edge-optimized, the API's region for regional).
- **Leaving a REST cache enabled** on a test stage. It bills every hour.
- **Long-running work behind a synchronous API.** Work past the integration timeout returns 504 even though the Lambda keeps running. Accept the request, put it on SQS ([Chapter 13](13-messaging-sqs-sns-eventbridge.md)) and return 202.
- **Over-caching authorizer results** with a policy that only covers the first route requested.

## 7. Review questions

1. List four features that force you to choose a REST API over an HTTP API.
2. A client receives `{"message":"Missing Authentication Token"}` from a REST API that has no authorizers. What is the most likely cause?
3. *Scenario (SAA):* A company exposes a public API to third-party developers and must enforce different request quotas per customer tier. Which API Gateway features meet this with the least custom code?
4. *Scenario (DVA):* A React app on `https://shop.example.com` calls an HTTP API with an `Authorization` header. The browser console shows a CORS error on every call, but curl works. What must be configured?
5. *Scenario (SAA):* An API that returns product catalog data gets 2,000 requests per second; the data changes hourly and the backend database is near its CPU limit. Name two caching options and one reason to prefer each.
6. A Lambda function behind API Gateway sometimes takes 45 seconds. Clients receive 504 errors, but the function's logs show success. Explain, and propose a design fix.
7. *Scenario (SOA):* Users of an internal API must be employees signed in with the company's OIDC identity provider; the team wants no custom auth code. Which API type and authorizer?
8. What is the difference between `Latency` and `IntegrationLatency`, and what does a large gap between them suggest?

<details>
<summary>Answers</summary>

1. Any four of: API keys and usage plans, stage caching, AWS WAF directly on the API, private endpoints, resource policies, request validation, VTL mapping templates, edge-optimized endpoints, canary stage deployments.
2. The method/path combination doesn't exist (or wasn't deployed to that stage). REST APIs return this 403 for unknown routes.
3. A **REST API** with **usage plans** (throttle + quota per tier) and an **API key** per customer, plus a real authorizer (Cognito or Lambda) for authentication.
4. CORS on the HTTP API (`--cors-configuration`) with `AllowOrigins` including `https://shop.example.com`, `AllowHeaders` including `authorization` and `content-type`, and the methods used. Browsers send a preflight; curl doesn't, which is why curl works.
5. **REST API stage caching** (simple, per-method keys, sits next to the API) or **CloudFront** in front of the API (caches at edge locations, closer to users, usually cheaper at scale, can add WAF). Either with a TTL under one hour.
6. The API Gateway integration timeout (historically 29 s) expired, so the gateway returned 504 while Lambda (timeout up to 900 s) kept running to completion. Fix: make the API asynchronous: enqueue the job (SQS or Step Functions), return 202 with a job ID, and let the client poll or receive a callback/WebSocket message.
7. An **HTTP API** with a **JWT authorizer** configured with the IdP's issuer URL and audience. No Lambda needed.
8. `Latency` is the full time API Gateway spent on the request; `IntegrationLatency` is the time waiting for the backend. A large gap points to API Gateway overhead such as a slow Lambda authorizer (cache misses) or request/response transformations.

</details>

## Key takeaways

- **HTTP API by default; REST when you need usage plans, caching, WAF, private endpoints or transformations; WebSocket for server push.**
- A Lambda proxy response needs `statusCode` and a string `body`; malformed responses become 502.
- Throttling stacks from account to stage to route to usage plan; the strictest wins, and clients see 429.
- API keys meter; authorizers authenticate. IAM for AWS callers, JWT/Cognito for users, Lambda authorizers for anything custom.
- CORS is a browser rule; configure it on the API and in error responses.
- Custom domains need an ACM certificate in the right region and a Route 53 alias.
- REST caching is per stage and billed hourly; CloudFront is often the better cache.

**Previous:** [Chapter 11 · Lambda Fundamentals](11-lambda-fundamentals.md) · **Next:** [Chapter 13 · Messaging: SQS, SNS and EventBridge](13-messaging-sqs-sns-eventbridge.md)
