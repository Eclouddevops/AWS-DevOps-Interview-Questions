# AWS ECS, Load Balancer, API Gateway, Lambda & SQS — Interview Questions & Answers

A comprehensive set of **scenario-based, deep-dive interview questions** covering Amazon ECS, Load Balancers, API Gateway, Lambda, and SQS. Includes detailed answers and additional tricky questions for senior-level preparation.

## Table of Contents
1. [ECS Deployment & Troubleshooting](#1-ecs-deployment--troubleshooting)
2. [Docker Image Optimization](#2-docker-image-optimization)
3. [Load Balancer — 503 Troubleshooting](#3-load-balancer--503-troubleshooting)
4. [API Gateway + Lambda — CORS & Frontend Issues](#4-api-gateway--lambda--cors--frontend-issues)
5. [API Gateway — Internal Server Error (500)](#5-api-gateway--internal-server-error-500)
6. [API Gateway Traffic Management & Throttling](#6-api-gateway-traffic-management--throttling)
7. [Lambda + SQS — Duplicate Message Processing](#7-lambda--sqs--duplicate-message-processing)
8. [Additional Tricky Questions](#8-additional-tricky-questions)

---

## 1. ECS Deployment & Troubleshooting

---

### Q1. How do you deploy a new application version on Amazon ECS?

**Answer:**

Deploying a new version on ECS involves updating the **Task Definition** and triggering a **Service Update**. Here is the full end-to-end flow:

**Step 1 — Build and Push a New Docker Image**
```bash
# Build new image
docker build -t my-app:v2 .

# Tag for ECR
docker tag my-app:v2 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:v2

# Authenticate and push
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin \
    123456789.dkr.ecr.us-east-1.amazonaws.com

docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:v2
```

**Step 2 — Register a New Task Definition Revision**
```json
{
  "family": "my-app",
  "containerDefinitions": [{
    "name": "my-app",
    "image": "123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:v2",
    "cpu": 512,
    "memory": 1024,
    "portMappings": [{"containerPort": 8080}],
    "essential": true
  }],
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512",
  "memory": "1024"
}
```
```bash
aws ecs register-task-definition --cli-input-json file://task-def.json
```

**Step 3 — Update the ECS Service**
```bash
aws ecs update-service \
  --cluster my-cluster \
  --service my-service \
  --task-definition my-app:2 \
  --force-new-deployment
```

**Deployment Strategies:**

| Strategy | Description | Use Case |
|----------|-------------|----------|
| **Rolling Update** | Replaces old tasks with new ones gradually | Default; zero-downtime for most apps |
| **Blue/Green (CodeDeploy)** | Runs new version in parallel, shifts traffic | High-risk changes; instant rollback |
| **Canary** | Shifts small % of traffic first | A/B testing new versions |

**Key Rolling Update parameters:**
```json
{
  "deploymentConfiguration": {
    "maximumPercent": 200,
    "minimumHealthyPercent": 100,
    "deploymentCircuitBreaker": {
      "enable": true,
      "rollback": true
    }
  }
}
```

**Tricky detail:** `minimumHealthyPercent: 100` ensures the full desired count is always running. `maximumPercent: 200` allows ECS to temporarily run double the tasks during rollover. With the circuit breaker enabled, ECS automatically rolls back if new tasks fail to reach `RUNNING` state.

---

### Q2. ECS tasks or containers are continuously restarting. How would you troubleshoot and identify the root cause?

**Answer:**

Containers restarting continuously is one of the most common ECS issues. Work through the following layers systematically:

**Step 1 — Check the ECS Service Events**
```bash
aws ecs describe-services \
  --cluster my-cluster \
  --services my-service \
  --query 'services[0].events[:5]'
```
Events like `"task failed container health checks"` or `"essential container exited"` point you in the right direction immediately.

**Step 2 — Inspect the Stopped Task Details**
```bash
# List recent stopped tasks
aws ecs list-tasks \
  --cluster my-cluster \
  --service-name my-service \
  --desired-status STOPPED

# Get the stop reason
aws ecs describe-tasks \
  --cluster my-cluster \
  --tasks <task-id> \
  --query 'tasks[0].{stopCode:stopCode, stoppedReason:stoppedReason, containers:containers[*].{name:name,exitCode:exitCode,reason:reason}}'
```

**Step 3 — Check CloudWatch Logs**
```bash
aws logs get-log-events \
  --log-group-name /ecs/my-app \
  --log-stream-name ecs/my-app/<task-id> \
  --limit 50
```

**Root Cause Checklist:**

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `Exit code 1` | Application crash / startup error | Fix application bug; check startup logs |
| `Exit code 137` | OOM killed (Out of Memory) | Increase `memory` in task definition |
| `Exit code 139` | Segfault | Application code issue |
| `CannotPullContainerError` | ECR permissions, no NAT Gateway, missing VPC endpoint | Fix IAM execution role, network path |
| Health check failing | App not starting fast enough / wrong health check path | Increase `startPeriod`; fix health check URL |
| `Essential container exited` | Sidecar killed main container | Check sidecar logs; set correct `essential` flag |
| Task stops after seconds | Missing env var / secret causing panic | Check secrets and environment variables |

**Common fixes:**

```json
// Increase startPeriod to give app time to warm up before health checks run
"healthCheck": {
  "command": ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"],
  "interval": 30,
  "timeout": 5,
  "retries": 3,
  "startPeriod": 120
}
```

**Tricky:** If a non-essential container exits with code 0 (clean exit), ECS does NOT restart the task. Only essential containers restart the task on failure. Verify which containers have `"essential": true`.

---

## 2. Docker Image Optimization

---

### Q3. Your CI/CD pipeline deployment is failing because of a large Docker image. How would you reduce the Docker image size and optimize the build process?

**Answer:**

Large Docker images cause slow push/pull times, slow ECS task startup, and pipeline failures (timeouts). Here are the most effective techniques:

**Technique 1 — Multi-Stage Builds (most impactful)**

Build dependencies are needed to compile but NOT to run. Use multi-stage builds to discard them:

```dockerfile
# BAD — includes build tools, compiler, dev dependencies in final image
FROM node:18
WORKDIR /app
COPY package*.json .
RUN npm install          # includes devDependencies
COPY . .
RUN npm run build
CMD ["node", "dist/index.js"]
```

```dockerfile
# GOOD — separate build stage from runtime stage
# Stage 1: Builder
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json .
RUN npm ci --only=production
COPY . .
RUN npm run build

# Stage 2: Runtime (only the minimum needed)
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER node
CMD ["node", "dist/index.js"]
```

**Technique 2 — Use a Minimal Base Image**

| Base Image | Size |
|------------|------|
| `ubuntu:22.04` | ~77 MB |
| `node:18` | ~950 MB |
| `node:18-alpine` | ~180 MB |
| `node:18-slim` | ~240 MB |
| `gcr.io/distroless/nodejs18` | ~160 MB (no shell, more secure) |

**Technique 3 — Use `.dockerignore`**
```
node_modules/
.git/
*.log
test/
docs/
.env
Dockerfile
README.md
coverage/
.github/
```

**Technique 4 — Layer Caching Optimization**

```dockerfile
# BAD — COPY . . before npm install invalidates cache on every code change
COPY . .
RUN npm install

# GOOD — Copy dependency files first; npm install layer is cached unless package.json changes
COPY package*.json .
RUN npm install
COPY . .
```

**Technique 5 — Squash/Flatten Layers**
```dockerfile
# BAD — each RUN creates a layer with the intermediate files
RUN apt-get update
RUN apt-get install -y curl wget
RUN apt-get clean

# GOOD — combine into one layer AND clean up in the same layer
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl wget && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

**Technique 6 — Run as Non-Root User**
Not just a size reduction, but a security best practice:
```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```

**Pipeline Optimization:**
```yaml
# GitHub Actions — cache Docker layers
- name: Cache Docker layers
  uses: actions/cache@v3
  with:
    path: /tmp/.buildx-cache
    key: ${{ runner.os }}-buildx-${{ github.sha }}
    restore-keys: |
      ${{ runner.os }}-buildx-

- name: Build with BuildKit
  run: |
    DOCKER_BUILDKIT=1 docker build \
      --cache-from type=local,src=/tmp/.buildx-cache \
      --cache-to type=local,dest=/tmp/.buildx-cache-new \
      -t my-app:${{ github.sha }} .
```

**Tricky:** Even if you `RUN rm -rf /large-file`, the file still exists in the lower layer and contributes to the image size. The deletion must happen in the SAME `RUN` command as the creation to avoid this.

---

## 3. Load Balancer — 503 Troubleshooting

---

### Q4. Your application is returning 503 Service Unavailable errors from the Load Balancer. What are the possible reasons, and how would you troubleshoot?

**Answer:**

A 503 from an ALB means **no healthy targets are available** in the target group to serve the request. This is different from a 504 (timeout) or 502 (bad response).

**Possible Root Causes:**

```
ALB → Target Group → Targets (EC2 / ECS Tasks / Lambda)
                           ↑
                    No healthy targets here = 503
```

| Category | Root Cause | Signals |
|----------|-----------|---------|
| **Health check failing** | App not responding on health check path | Target health = Unhealthy |
| **All tasks stopped** | ECS deployment failed, tasks crashing | Zero running tasks |
| **Security group** | ALB cannot reach target on health check port | Health check timeouts |
| **Target deregistration** | Deployment in progress; old tasks draining | Transient 503 during deploy |
| **Port mismatch** | App listening on 8080 but health check configured for 80 | Unhealthy targets |
| **Insufficient capacity** | ECS can't place new tasks (Fargate capacity, instance limits) | Tasks stuck in PENDING |
| **Target group empty** | No targets registered | "No registered targets" error |

**Step-by-Step Troubleshooting:**

```bash
# Step 1: Check target health
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:...:targetgroup/my-tg/xxx

# Look for:
# "State": "healthy" | "unhealthy" | "draining" | "unused"
# "Reason": {"Code": "Target.HealthCheckFailed", "Description": "..."}

# Step 2: Check ECS service — are tasks running?
aws ecs describe-services \
  --cluster my-cluster \
  --services my-service \
  --query 'services[0].{running:runningCount, desired:desiredCount, pending:pendingCount}'

# Step 3: Verify security group allows ALB to reach targets
# ALB SG → outbound to target SG on health check port
# Target SG → inbound from ALB SG on health check port

# Step 4: Test health check manually from within the VPC
curl http://<target-private-ip>:<port>/<health-check-path>
```

**Check ALB Access Logs for more detail:**
```
# Access log entry for 503:
<time> <alb-id> <client-ip>:port - - <request> 503 <response-bytes> <latency> "-" "-" - - - "-" "-"
# When target_status_code is "-", it means no target was contacted → target group was empty/all unhealthy
```

**Fix based on cause:**
- **Health check path wrong:** Update ALB target group health check to match actual endpoint (e.g., `/health` not `/`)
- **Wrong port:** Align container port in task definition with target group port
- **Security group:** Add inbound rule to target's SG from ALB's SG on the app port
- **ECS tasks crashing:** Refer to Q2 (restart troubleshooting)
- **During deployment:** Set `minimumHealthyPercent: 100` to avoid draining all targets at once

**Tricky:** A 503 can be intermittent during a rolling deployment if `minimumHealthyPercent` is set below 100. Some requests land on the old tasks while they are draining. Ensure your health check `deregistrationDelay` (default 300s) aligns with your app's connection drain time.

---

## 4. API Gateway + Lambda — CORS & Frontend Issues

---

### Q5. You created an API using API Gateway integrated with Lambda. The API works in Postman but the frontend team is facing issues. How would you troubleshoot?

**Answer:**

When an API works in Postman but not from a browser, the root cause is **almost always CORS (Cross-Origin Resource Sharing)**. Browsers enforce CORS; Postman does not.

**How to Confirm CORS is the Issue:**

Open the browser's DevTools → Console. You will see one of:
```
Access to fetch at 'https://api.example.com/data' from origin 'https://app.example.com' 
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present.
```
Or in the Network tab: a failed `OPTIONS` preflight request.

**Root Causes and Fixes:**

**Cause 1 — OPTIONS method missing (most common for REST API)**

Browsers send a preflight `OPTIONS` request before cross-origin calls. If API Gateway has no OPTIONS method configured, it returns a 403/404, which the browser interprets as a CORS failure.

Fix: Enable CORS in API Gateway for each resource:
```bash
# Via AWS Console: API Gateway → Resource → Actions → Enable CORS
# This creates the OPTIONS method with a mock integration automatically.

# Via CLI:
aws apigateway put-method \
  --rest-api-id <api-id> \
  --resource-id <resource-id> \
  --http-method OPTIONS \
  --authorization-type NONE

aws apigateway put-integration \
  --rest-api-id <api-id> \
  --resource-id <resource-id> \
  --http-method OPTIONS \
  --type MOCK \
  --request-templates '{"application/json": "{\"statusCode\": 200}"}'
```

**Cause 2 — Lambda not returning CORS headers**

Even if OPTIONS is correctly configured, your actual `GET`/`POST` Lambda handler MUST include CORS headers in its response:

```python
def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {
            "Access-Control-Allow-Origin": "https://app.example.com",
            "Access-Control-Allow-Headers": "Content-Type,Authorization",
            "Access-Control-Allow-Methods": "GET,POST,OPTIONS"
        },
        "body": json.dumps({"message": "success"})
    }
```

**Cause 3 — API Gateway Gateway Responses missing CORS headers**

If Lambda throws an error or the authorizer rejects the request, the error response comes from API Gateway itself — not Lambda. API Gateway's default error responses do NOT include CORS headers, so the browser shows "CORS error" instead of "401 Unauthorized".

Fix: Configure Gateway Responses:
```bash
aws apigateway put-gateway-response \
  --rest-api-id <api-id> \
  --response-type DEFAULT_4XX \
  --response-parameters '{"gatewayresponse.header.Access-Control-Allow-Origin":"'"'"'*'"'"'"}'
```

**Troubleshooting Checklist:**
```
✅ OPTIONS method exists on the API resource
✅ OPTIONS returns 200 with correct CORS headers
✅ Lambda handler includes Access-Control-Allow-Origin in ALL responses
✅ Gateway Responses configured for 4XX and 5XX
✅ API Gateway stage has been REDEPLOYED after any changes
✅ CloudFront (if present) passes through CORS headers and responds correctly to OPTIONS
```

**Tricky:** Redeploy is mandatory. Changes to methods, integrations, or gateway responses in a REST API do NOT take effect until you create a new Deployment and associate it with the stage.

---

### Q6. What is CORS? Why does a frontend application get CORS errors when accessing APIs, and how would you resolve them?

**Answer:**

**What is CORS?**

CORS (Cross-Origin Resource Sharing) is a **browser security mechanism** that restricts web pages from making HTTP requests to a domain different from the one that served the web page.

An **origin** = scheme + hostname + port. If any of these differ, it is a cross-origin request:
```
https://app.example.com  → https://api.example.com    ← different subdomain → cross-origin
https://app.example.com  → https://app.example.com    ← same origin → allowed
https://app.example.com  → http://app.example.com     ← different scheme → cross-origin
```

**How CORS works:**

For simple requests (GET with no custom headers), the browser sends the request and checks the response headers.

For **complex requests** (POST with JSON body, or any request with custom headers like `Authorization`), the browser first sends a **preflight OPTIONS request**:

```
Browser → Server
OPTIONS /api/data HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type, Authorization

Server → Browser
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 3600
```

If the preflight succeeds, the browser sends the actual request.

**Common CORS Error Scenarios and Fixes:**

| Error | Cause | Fix |
|-------|-------|-----|
| `No 'Access-Control-Allow-Origin' header` | Backend not returning CORS headers | Add `Access-Control-Allow-Origin` to response |
| `Wildcard with credentials` | Using `*` with `credentials: 'include'` | Specify exact origin; add `Access-Control-Allow-Credentials: true` |
| `Method not allowed` | Preflight gets 403/404 | Add OPTIONS method with mock integration |
| `Header not allowed` | Custom header not in `Allow-Headers` | Add header to `Access-Control-Allow-Headers` |
| `CORS error` on 401/403 | Gateway Response missing CORS headers | Configure API GW Gateway Responses |

**AWS API Gateway CORS configuration (HTTP API — simpler):**
```json
{
  "corsConfiguration": {
    "allowOrigins": ["https://app.example.com"],
    "allowMethods": ["GET", "POST", "PUT", "DELETE", "OPTIONS"],
    "allowHeaders": ["Content-Type", "Authorization", "X-Api-Key"],
    "exposeHeaders": ["X-Request-Id"],
    "maxAge": 3600,
    "allowCredentials": false
  }
}
```

**Tricky:** `Access-Control-Allow-Origin: *` (wildcard) **cannot** be used together with `Access-Control-Allow-Credentials: true`. If your frontend sends cookies or Authorization headers, you must echo back the exact `Origin` value from the request.

---

## 5. API Gateway — Internal Server Error (500)

---

### Q7. You configured API Gateway with Lambda integration, but testing from the AWS Console returns a 500 Internal Server Error. What are the possible reasons and how do you resolve them?

**Answer:**

A 500 from API Gateway means the backend (Lambda) either **threw an unhandled exception** or returned a **malformed response**. API Gateway converts both into a 500.

**Root Cause Analysis:**

**Cause 1 — Lambda Throws an Unhandled Exception**
```python
# BAD — unhandled exception propagates as 500
def lambda_handler(event, context):
    result = 10 / 0  # ZeroDivisionError — unhandled!
    return {"statusCode": 200, "body": "ok"}

# GOOD — handle exceptions explicitly
def lambda_handler(event, context):
    try:
        result = do_work(event)
        return {"statusCode": 200, "body": json.dumps(result)}
    except Exception as e:
        print(f"Error: {str(e)}")
        return {"statusCode": 500, "body": json.dumps({"error": "Internal server error"})}
```

**Cause 2 — Lambda Returns Wrong Response Format**
```python
# BAD — missing statusCode (required by API Gateway proxy integration)
return {"message": "hello"}

# BAD — body must be a string, not a dict
return {"statusCode": 200, "body": {"key": "value"}}

# GOOD — correct Lambda proxy integration response
return {
    "statusCode": 200,
    "headers": {"Content-Type": "application/json"},
    "body": json.dumps({"key": "value"})  # body must be a string!
}
```

**Cause 3 — Lambda Has No Permission to Be Invoked by API Gateway**
```bash
# Check if the resource-based policy exists
aws lambda get-policy --function-name my-function

# Add permission if missing
aws lambda add-permission \
  --function-name my-function \
  --statement-id apigateway-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:123456789:api-id/*/GET/resource"
```

**Cause 4 — Lambda Timeout**

If Lambda exceeds its configured timeout, API Gateway returns a 504 (but it may show as 500 in some configurations). Check Lambda timeout vs API Gateway integration timeout (max 29 seconds).

**Cause 5 — Lambda Integration Type Mismatch**
- `AWS_PROXY` (Lambda Proxy): API Gateway passes raw event; Lambda must return properly formatted response.
- `AWS` (Lambda Custom Integration): API Gateway uses mapping templates. If mapping template is incorrect → 500.

**Debugging Steps:**
```bash
# Step 1: Enable API Gateway execution logs
# In Console: API Gateway → Stage → Logs/Tracing → Enable CloudWatch Logs (ERROR level first)

# Step 2: Check Lambda CloudWatch Logs
aws logs filter-log-events \
  --log-group-name /aws/lambda/my-function \
  --filter-pattern "ERROR" \
  --start-time $(date -d '1 hour ago' +%s000)

# Step 3: Enable X-Ray tracing
aws apigateway update-stage \
  --rest-api-id <api-id> \
  --stage-name prod \
  --patch-operations op=replace,path=/tracingEnabled,value=true

# Step 4: Test Lambda directly (bypass API Gateway)
aws lambda invoke \
  --function-name my-function \
  --payload '{"httpMethod":"GET","path":"/test","body":null}' \
  output.json && cat output.json
```

---

### Q8. What is the difference between a CORS issue and a 500 Internal Server Error from API Gateway? How do you troubleshoot both?

**Answer:**

These are two completely different categories of errors but are often confused because both can appear as opaque failures in a browser.

**Key Differences:**

| Aspect | CORS Error | 500 Internal Server Error |
|--------|-----------|--------------------------|
| **Who enforces it** | Browser (client-side) | API Gateway / Backend (server-side) |
| **Postman behavior** | Works fine in Postman | Also fails in Postman/curl |
| **HTTP status** | Blocked before status is read | HTTP 500 visible |
| **Browser console** | "Blocked by CORS policy" | Network tab shows 500 |
| **Root cause** | Missing response headers | Lambda crash / bad response format |
| **API Gateway involved** | Partially (OPTIONS method) | Fully (backend execution) |

**CORS Troubleshooting Flow:**
```
1. Open Browser DevTools → Network tab
2. Find the failing request
3. If it's an OPTIONS request failing → missing OPTIONS method in API GW
4. If the actual request fails → Lambda not returning CORS headers
5. If 4xx/5xx fails without CORS headers → Gateway Responses not configured

Fix:
- Enable CORS on API GW resource (creates OPTIONS + headers)
- Add headers in Lambda response
- Configure Gateway Responses for DEFAULT_4XX and DEFAULT_5XX
```

**500 Internal Server Error Troubleshooting Flow:**
```
1. Test directly in Postman or curl → if 500 appears here too, it's NOT CORS
2. Test Lambda directly (aws lambda invoke) → isolates API GW vs Lambda
3. Check Lambda CloudWatch logs for the exact exception/error
4. Verify Lambda response format (statusCode required, body must be string)
5. Check Lambda timeout (< 29 seconds)
6. Verify Lambda has execute permission from API Gateway
7. Enable API GW execution logs for detailed trace
```

**Tricky:** A 500 error FROM API Gateway can appear as a CORS error in the browser if Gateway Responses don't include CORS headers. The browser sees: `500 response with no Access-Control-Allow-Origin` → reports it as CORS error. Always configure Gateway Responses as a first step.

---

## 6. API Gateway Traffic Management & Throttling

---

### Q9. You have a REST API with multiple endpoints and a large number of incoming requests. How would you manage, control, and distribute API traffic using AWS services?

**Answer:**

Managing high-traffic REST APIs requires a **multi-layer approach** combining caching, throttling, routing, and backend protection.

**Architecture Overview:**
```
Clients
   ↓
Route 53 (DNS with latency/weighted routing for multi-region)
   ↓
CloudFront (edge caching + WAF for rate limiting and bot protection)
   ↓
API Gateway REST API
   ├── Stage-level throttling (default limits)
   ├── Usage Plans + API Keys (per-client limits)
   ├── Method-level throttling (expensive endpoints get lower limits)
   ├── Caching (cacheable GET responses, reduce Lambda invocations)
   └── Request Validation (reject malformed requests early)
   ↓
Lambda (reserved concurrency per function to protect downstream)
   ↓
Backend (RDS via RDS Proxy, DynamoDB, etc.)
```

**Layer 1 — CloudFront + WAF (Edge)**
```json
// WAF Rate-Based Rule — block IPs exceeding 1000 req/5 min
{
  "Name": "RateLimitRule",
  "Action": {"Block": {}},
  "Statement": {
    "RateBasedStatement": {
      "Limit": 1000,
      "AggregateKeyType": "IP"
    }
  }
}
```

**Layer 2 — API Gateway Throttling**
```bash
# Stage-level default throttle
aws apigateway update-stage \
  --rest-api-id <api-id> \
  --stage-name prod \
  --patch-operations \
    op=replace,path=/defaultRouteSettings/throttlingBurstLimit,value=5000 \
    op=replace,path=/defaultRouteSettings/throttlingRateLimit,value=1000

# Method-level override for expensive endpoint
aws apigateway update-stage \
  --rest-api-id <api-id> \
  --stage-name prod \
  --patch-operations \
    op=replace,path=/~1reports~1GET/throttling/rateLimit,value=100 \
    op=replace,path=/~1reports~1GET/throttling/burstLimit,value=200
```

**Layer 3 — Usage Plans for Per-Client Limits**
```bash
# Create Usage Plan
aws apigateway create-usage-plan \
  --name "StandardPlan" \
  --throttle burstLimit=100,rateLimit=50 \
  --quota limit=10000,period=DAY

# Assign API Key to Usage Plan
aws apigateway create-api-key --name "client-123" --enabled
aws apigateway create-usage-plan-key \
  --usage-plan-id <plan-id> \
  --key-id <key-id> \
  --key-type API_KEY
```

**Layer 4 — API Gateway Caching**
```bash
# Enable caching on stage (GET endpoints — 5 minute TTL)
aws apigateway update-stage \
  --rest-api-id <api-id> \
  --stage-name prod \
  --patch-operations \
    op=replace,path=/cacheClusterEnabled,value=true \
    op=replace,path=/cacheClusterSize,value=0.5 \
    op=replace,path=/~1products~1GET/caching/enabled,value=true \
    op=replace,path=/~1products~1GET/caching/ttlInSeconds,value=300
```

**Layer 5 — Lambda Reserved Concurrency (Downstream Protection)**
```bash
aws lambda put-function-concurrency \
  --function-name process-orders \
  --reserved-concurrent-executions 500
```

---

### Q10. What are throttling and burst limits in Amazon API Gateway? How do they work, and how would you configure them?

**Answer:**

API Gateway uses a **token bucket algorithm** to implement throttling at multiple levels.

**How the Token Bucket Algorithm Works:**
```
Bucket capacity = Burst limit (tokens)
Refill rate = Steady-state rate (tokens/second)

Request arrives:
├── Bucket has tokens → consume 1 token → allow request
└── Bucket is empty → reject request → return 429 Too Many Requests

Example:
  Burst limit = 5,000
  Steady-state rate = 1,000 RPS
  → Can handle 5,000 requests instantly at startup
  → Sustains 1,000 RPS continuously thereafter
  → If traffic drops, bucket refills at 1,000 tokens/second up to 5,000
```

**Throttling Hierarchy (most specific wins):**
```
Account-level (shared across ALL APIs)
  └── 10,000 RPS steady, 5,000 burst (default, per region)
      ↓
Stage-level (per API stage)
  └── e.g., 2,000 RPS steady, 3,000 burst
      ↓
Method-level (per HTTP method + resource)
  └── e.g., GET /reports: 100 RPS, 200 burst
      ↓
Usage Plan (per API key/client)
  └── e.g., ClientA: 50 RPS, quota 10,000/day
```

**Configuration Examples:**
```bash
# Check current account-level limits
aws service-quotas get-service-quota \
  --service-code apigateway \
  --quota-code L-20C1D366

# Request limit increase
aws service-quotas request-service-quota-increase \
  --service-code apigateway \
  --quota-code L-20C1D366 \
  --desired-value 20000

# Configure stage-level throttle
aws apigateway update-stage \
  --rest-api-id abc123 \
  --stage-name prod \
  --patch-operations \
    op=replace,path=/defaultRouteSettings/throttlingRateLimit,value=2000 \
    op=replace,path=/defaultRouteSettings/throttlingBurstLimit,value=4000
```

**What happens when throttled:**
- Client receives: `HTTP 429 Too Many Requests`
- Response body: `{"message": "Too Many Requests"}`
- Clients should implement **exponential backoff with jitter**

**Tricky:** The account-level 10,000 RPS limit is **shared across ALL APIs and ALL stages** in one AWS account in a single region. A single misconfigured or abused API can throttle every other API in the same account. Use separate AWS accounts per environment (dev/staging/prod) to avoid this cross-contamination.

---

## 7. Lambda + SQS — Duplicate Message Processing

---

### Q11. Your Lambda function is processing the same SQS message multiple times. How would you prevent duplicate message processing without changing application code — at the infrastructure level only?

**Answer:**

Duplicate processing with SQS + Lambda happens because SQS provides **at-least-once delivery** — a message may be delivered more than once. Here are infrastructure-level controls:

**Root Cause Understanding:**
```
SQS Standard Queue → Lambda polls → Lambda processes → Lambda deletes message
                                                             ↑
                   If Lambda doesn't finish before visibility timeout expires,
                   SQS makes the message visible again → another Lambda picks it up
```

**Infrastructure Fix 1 — Use SQS FIFO Queue with Deduplication (most effective)**

FIFO queues guarantee **exactly-once processing** using a deduplication ID:

```bash
# Create FIFO queue with content-based deduplication
aws sqs create-queue \
  --queue-name my-queue.fifo \
  --attributes '{
    "FifoQueue": "true",
    "ContentBasedDeduplication": "true",
    "DeduplicationScope": "messageGroup",
    "FifoThroughputLimit": "perMessageGroupId"
  }'
```
- With `ContentBasedDeduplication: true`, SQS computes a SHA-256 hash of the body and deduplicates within a **5-minute window**
- If the same message arrives twice within 5 minutes, the second is discarded

**Infrastructure Fix 2 — Extend Visibility Timeout**

The most common cause of duplicates is Lambda running longer than the visibility timeout:

```bash
# Check current visibility timeout
aws sqs get-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/123456789/my-queue \
  --attribute-names VisibilityTimeout

# Increase visibility timeout to safely exceed Lambda execution time
# Rule of thumb: VisibilityTimeout = Lambda timeout × 6
aws sqs set-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/123456789/my-queue \
  --attributes VisibilityTimeout=360   # for a 60s Lambda timeout
```

**Infrastructure Fix 3 — Tune Lambda Event Source Mapping**

```bash
aws lambda update-event-source-mapping \
  --uuid <event-source-mapping-uuid> \
  --function-response-types ReportBatchItemFailures \
  --batch-size 10 \
  --maximum-batching-window-in-seconds 20 \
  --bisect-batch-on-function-error true
```

- `ReportBatchItemFailures`: Only failed messages return to queue; successful ones are deleted
- `BisectBatchOnFunctionError`: On batch failure, splits batch in half to isolate the bad message
- Smaller `batch-size` reduces the blast radius of a failure

**Infrastructure Fix 4 — Dead-Letter Queue + maxReceiveCount**

```bash
# Create DLQ
aws sqs create-queue --queue-name my-queue-dlq

# Set redrive policy on main queue
aws sqs set-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/123456789/my-queue \
  --attributes '{
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:123456789:my-queue-dlq\",\"maxReceiveCount\":\"3\"}"
  }'
```

- `maxReceiveCount: 3` means after 3 failed attempts, the message goes to the DLQ instead of retrying forever
- This prevents infinite duplicate processing of poison-pill messages

**Summary — Infrastructure Controls for Duplicate Prevention:**

| Control | Prevents Duplicates? | How |
|---------|---------------------|-----|
| FIFO Queue + ContentBasedDeduplication | ✅ Yes (5-min window) | SQS discards duplicate message IDs |
| Increase VisibilityTimeout | ✅ Reduces duplicates | Lambda finishes before message becomes visible again |
| DLQ + maxReceiveCount | ✅ Bounds retries | Stops infinite retry loops |
| BisectBatchOnFunctionError | ✅ Reduces scope | Isolates bad messages; retries fewer |
| ReportBatchItemFailures | ✅ Partial | Only failed items requeue |

---

### Q12. What are the possible reasons for duplicate message processing in Lambda + SQS, and how do you configure infrastructure to minimize it?

**Answer:**

**All Possible Root Causes:**

```
1. Visibility Timeout < Lambda Execution Time
   SQS: "Lambda took too long → message still needs processing → make it visible again"
   Result: Two Lambda instances process same message simultaneously

2. Lambda Timeout
   Lambda exceeds its configured timeout → function killed → SQS never received delete confirmation
   Result: Message becomes visible again after visibility timeout

3. Lambda Throttling
   Lambda concurrency limit hit → SQS event source mapping retries the batch
   Result: Same batch delivered again once Lambda has capacity

4. Lambda Errors (unhandled exceptions)
   Lambda throws exception → batch not deleted → entire batch requeued
   Result: All messages in the batch processed again (including already-successful ones)

5. Lambda Cold Start Delay
   Cold start pushes execution past visibility timeout
   Result: Duplicate processing begins before first execution finishes

6. SQS At-Least-Once Delivery (inherent)
   SQS Standard guarantees at-least-once delivery by design
   Result: Occasional duplicates even with perfect configuration
```

**Complete Infrastructure Configuration to Minimize Duplicates:**

**Step 1 — Right-size Visibility Timeout**
```bash
# Formula: VisibilityTimeout = (Lambda timeout) × 6 (minimum 6× safety margin)
# If Lambda timeout = 60s → VisibilityTimeout = 360s

aws sqs set-queue-attributes \
  --queue-url <queue-url> \
  --attributes VisibilityTimeout=360
```

**Step 2 — Tune Lambda Timeout to Realistic Maximum**
```bash
aws lambda update-function-configuration \
  --function-name my-processor \
  --timeout 60   # Keep this as low as realistically needed
```

**Step 3 — Set Reserved Concurrency to Prevent Throttling-Induced Duplicates**
```bash
aws lambda put-function-concurrency \
  --function-name my-processor \
  --reserved-concurrent-executions 100
```

**Step 4 — Enable ReportBatchItemFailures**
```bash
aws lambda update-event-source-mapping \
  --uuid <esmid> \
  --function-response-types ReportBatchItemFailures
```

**Step 5 — Use FIFO Queue for Business-Critical Operations**
```bash
# FIFO = exactly-once within 5-minute deduplication window
aws sqs create-queue \
  --queue-name orders.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true
```

**Step 6 — DLQ with Low maxReceiveCount**
```bash
# Move to DLQ after 3 attempts to avoid infinite loops
aws sqs set-queue-attributes \
  --queue-url <queue-url> \
  --attributes '{"RedrivePolicy":"{\"deadLetterTargetArn\":\"<dlq-arn>\",\"maxReceiveCount\":\"3\"}"}'
```

**Architecture Diagram:**
```
Producer → SQS FIFO Queue (.fifo)
              │
              ├── ContentBasedDeduplication (5-min window)
              ├── VisibilityTimeout: 360s
              └── RedrivePolicy: maxReceiveCount=3 → DLQ
                      ↓
              Lambda (Event Source Mapping)
              │   ├── BatchSize: 10
              │   ├── BisectBatchOnFunctionError: true
              │   ├── FunctionResponseTypes: ReportBatchItemFailures
              │   └── ReservedConcurrency: 100
              │
              └── On partial failure: only failed messages requeue
                  On 3 failures: message → DLQ → Alert → Manual review
```

**Tricky:** Even with FIFO + ContentBasedDeduplication, duplicates can occur if the **same message is sent with different `MessageDeduplicationId` values** — deduplication is based on the deduplication ID, not content. With `ContentBasedDeduplication: true`, the SHA-256 hash of the message body is used automatically — so producers must ensure the body is identical for it to work.

---

## 8. Additional Tricky Questions

---

### Q13. Your ECS service is running on Fargate. You updated the task definition with a new image, but the running tasks are still using the old image. Why?

**Answer:**

Updating a task definition registers a new **revision** but does NOT automatically replace running tasks. ECS services only use a new task definition revision when:
1. You explicitly call `update-service` pointing to the new revision, OR
2. The service redeploys due to task replacement (health check failure, manual stop, etc.)

**Fix:**
```bash
# Force a new deployment which replaces all running tasks
aws ecs update-service \
  --cluster my-cluster \
  --service my-service \
  --task-definition my-app:3 \          # new revision
  --force-new-deployment
```

**Tricky:** Even `--force-new-deployment` with the **same** task definition revision will restart all tasks. It's useful for picking up new secrets or SSM parameter values without changing the task definition.

---

### Q14. Your Lambda function connected to an SQS queue suddenly stops processing messages. No errors appear in CloudWatch. What could be the cause?

**Answer:**

If Lambda stops processing with no errors, the most likely causes are:

1. **Lambda concurrency set to 0 (function throttled/disabled):**
```bash
# Check reserved concurrency
aws lambda get-function-concurrency --function-name my-function
# If "ReservedConcurrentExecutions": 0 → function is disabled
```

2. **Event Source Mapping disabled:**
```bash
aws lambda list-event-source-mappings --function-name my-function
# Check "State": "Disabled" | "Enabled"

aws lambda update-event-source-mapping --uuid <id> --enabled
```

3. **SQS queue KMS key access revoked:**
```bash
# If queue uses CMK encryption and Lambda execution role lost kms:Decrypt permission
# Lambda will silently fail to read messages (no invocations, no errors)
```

4. **Account-level Lambda concurrency exhausted** by other functions — this function gets 0 capacity.

5. **SQS queue policy changed** — removed Lambda's permission to read from the queue.

**Tricky:** KMS decrypt failures on SQS are silent from Lambda's perspective — the event source mapping simply cannot read messages, so Lambda is never invoked and nothing appears in Lambda logs. Check SQS metrics: `NumberOfMessagesSent` rising but `NumberOfMessagesDeleted` flat = messages accumulating = Lambda not processing.

---

### Q15. An API Gateway REST API works in one AWS region but after you replicate it to another region, it returns 403. What is likely wrong?

**Answer:**

The most common reasons for region-specific 403s:

1. **Lambda resource-based policy not updated for new region:**
   The Lambda function in the new region does not have a permission statement allowing API Gateway to invoke it. The ARN in the policy is region-specific.
   ```bash
   aws lambda add-permission \
     --function-name my-function \
     --region us-west-2 \
     --statement-id apigw-invoke \
     --action lambda:InvokeFunction \
     --principal apigateway.amazonaws.com \
     --source-arn "arn:aws:execute-api:us-west-2:123456789:new-api-id/*"
   ```

2. **API Gateway resource policy with hard-coded region conditions:**
   If the original API has a resource policy restricting by VPC endpoint ID or region, the copied policy still references the old region's resources.

3. **Stage not deployed in the new region:**
   Copied API definition but forgot to create a deployment and stage.

4. **Custom domain/certificate not set up in the new region:**
   ACM certificates are regional; a certificate from `us-east-1` cannot be used in `us-west-2`.

---

### Q16. You have a Lambda function processing SQS messages. The function works correctly but you notice messages are taking 10 minutes to be processed even though the function only runs for 2 seconds. Why?

**Answer:**

This is a **long polling and batch accumulation** issue. The delay is caused by one or more of:

1. **Low concurrent Lambda executions** — only 1-2 executions running, processing messages serially. With batch size 10 and 500 messages, serial processing takes many minutes.

2. **`MaximumBatchingWindowInSeconds` too high** — Lambda waits to accumulate a full batch before invoking:
```bash
# If set to 300, Lambda waits 5 minutes to accumulate messages before invoking function
aws lambda update-event-source-mapping \
  --uuid <esmid> \
  --maximum-batching-window-in-seconds 0  # process immediately
```

3. **Visibility timeout too long** — a previous failed processing attempt left messages invisible for 6+ minutes before they became available again.

4. **Lambda scaling ramp-up** — SQS scaling starts at 5 concurrent executions and adds up to 300/minute. With a sudden burst, it takes time to ramp up.

**Fix:**
```bash
aws lambda update-event-source-mapping \
  --uuid <esmid> \
  --batch-size 10 \
  --maximum-batching-window-in-seconds 0 \  # no delay
  --scaling-config MinimumConcurrency=10    # keep minimum pollers warm
```

---

### Q17. You set up CloudFront in front of API Gateway. Now your API Gateway Lambda Authorizer is being invoked even for the same client making repeated identical requests. Why isn't the authorizer result being cached?

**Answer:**

This is a **cache key configuration issue**. API Gateway Lambda Authorizer caching is based on the **identity source** — the specific header, query string, or stage variable used to identify the caller.

**Common reasons authorizer cache is not working:**

1. **Authorizer TTL is 0:**
```bash
aws apigateway update-authorizer \
  --rest-api-id <api-id> \
  --authorizer-id <authorizer-id> \
  --patch-operations op=replace,path=/authorizerResultTtlInSeconds,value=300
```

2. **Identity source includes dynamic values** — if `identitySource` includes `method.request.header.X-Request-Id` (a unique per-request header), every request has a different cache key → no cache hits.

3. **CloudFront is stripping or modifying the Authorization header** before it reaches API Gateway, causing cache misses.

4. **REQUEST-type authorizer with multiple identity sources** — ALL identity sources must match for a cache hit. If any value changes between requests, cache misses.

**Tricky:** CloudFront caches responses based on its own cache behavior. If CloudFront is caching the API response, API Gateway (and therefore the authorizer) may never be called at all. If the authorizer IS being called repeatedly, verify that CloudFront is NOT caching the API responses and that the Authorization header is being forwarded to the origin.

---

### Q18. Your ALB is returning 504 Gateway Timeout errors intermittently. The backend ECS tasks appear healthy. How do you troubleshoot?

**Answer:**

A 504 means the ALB made a request to a healthy target but the target **did not respond within the ALB's idle timeout** (default 60 seconds). The target is registered and passing health checks, but the actual request processing is too slow.

**Root Cause Investigation:**

```bash
# Step 1: Check ALB access logs for response times
# In S3 access logs, look at the "target_processing_time" field
# Format: request_processing_time target_processing_time response_processing_time

# Step 2: Check ALB idle timeout setting
aws elbv2 describe-load-balancer-attributes \
  --load-balancer-arn <arn> \
  --query 'Attributes[?Key==`idle_timeout.timeout_seconds`]'
# Default: 60 seconds

# Step 3: Increase idle timeout if requests legitimately take longer
aws elbv2 modify-load-balancer-attributes \
  --load-balancer-arn <arn> \
  --attributes Key=idle_timeout.timeout_seconds,Value=120

# Step 4: Check ECS task CPU/Memory — is it starved?
aws cloudwatch get-metric-statistics \
  --namespace AWS/ECS \
  --metric-name CPUUtilization \
  --dimensions Name=ClusterName,Value=my-cluster Name=ServiceName,Value=my-service \
  --start-time $(date -d '1 hour ago' -u +%FT%TZ) \
  --end-time $(date -u +%FT%TZ) \
  --period 60 \
  --statistics Average
```

**Other Causes:**
- **Downstream dependency slow** (DB query, external API call) causing Lambda/app to hold connection
- **Keep-alive mismatch** — backend closes keep-alive connection while ALB thinks it's still usable. Fix: set backend keep-alive timeout > ALB idle timeout
- **ECS task CPU throttling** — task has low CPU limit, bursting slows response
- **Connection pool exhausted on backend** — app can't get a DB connection → request queues until timeout

**Tricky:** If the backend server's keep-alive timeout is LESS than the ALB's idle timeout, the server closes the connection while the ALB still considers it valid. The ALB sends the next request on a "dead" connection → 504. Always set your backend keep-alive timeout **greater** than the ALB idle timeout.

---

### Q19. You need to process SQS messages in strict order (e.g., user account updates must be applied sequentially). How do you design this with Lambda?

**Answer:**

SQS Standard queues do NOT guarantee order. For strict ordering, use **SQS FIFO queues with Message Groups**.

**Architecture:**
```bash
# Create FIFO queue
aws sqs create-queue \
  --queue-name account-updates.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=false

# Send messages with MessageGroupId (all messages for same user go in same group)
aws sqs send-message \
  --queue-url https://sqs.us-east-1.amazonaws.com/123/account-updates.fifo \
  --message-body '{"userId":"user-123","action":"update_email","email":"new@example.com"}' \
  --message-group-id "user-123" \
  --message-deduplication-id "txn-456"
```

**How FIFO Message Groups work with Lambda:**
```
Message Group: user-123
  │
  ├── Message 1: update_email
  ├── Message 2: update_plan
  └── Message 3: deactivate_account
       ↑
       Processed IN ORDER, one at a time per group.
       Message 2 is not delivered until Message 1 is successfully processed.
       Different user groups (user-456) are processed concurrently.
```

**Lambda Configuration for FIFO:**
```bash
aws lambda create-event-source-mapping \
  --function-name process-account-updates \
  --event-source-arn arn:aws:sqs:us-east-1:123:account-updates.fifo \
  --batch-size 10 \
  --function-response-types ReportBatchItemFailures
```

**Tricky:** FIFO queues have a **throughput limit**: 300 TPS per queue (3,000 TPS with high throughput mode). If your use case requires very high throughput with ordering, partition by `MessageGroupId` to maximize parallelism across groups while maintaining per-group ordering.

---

### Q20. How would you implement an API Gateway circuit breaker pattern to protect a downstream service?

**Answer:**

API Gateway itself does not have a native circuit breaker. You implement it in layers:

**Layer 1 — API Gateway Throttling as a Crude Circuit Breaker**
```bash
# Reduce method-level throttle to protect downstream
aws apigateway update-stage \
  --rest-api-id <api-id> \
  --stage-name prod \
  --patch-operations \
    op=replace,path=/~1orders~1POST/throttling/rateLimit,value=50
```

**Layer 2 — Lambda Reserved Concurrency as Hard Cap**
```bash
# If downstream can handle 50 concurrent connections, cap Lambda at 50
aws lambda put-function-concurrency \
  --function-name process-orders \
  --reserved-concurrent-executions 50
```

**Layer 3 — Lambda with Circuit Breaker Logic (using SSM Parameter Store as state)**
```python
import boto3, json, time

ssm = boto3.client('ssm')

def get_circuit_state():
    try:
        param = ssm.get_parameter(Name='/circuit/orders-service')
        return json.loads(param['Parameter']['Value'])
    except:
        return {"state": "closed", "failures": 0}

def lambda_handler(event, context):
    circuit = get_circuit_state()
    
    # Circuit is OPEN — reject immediately
    if circuit['state'] == 'open':
        if time.time() - circuit['opened_at'] > 30:  # 30s half-open window
            ssm.put_parameter(Name='/circuit/orders-service',
                Value=json.dumps({"state": "half-open", "failures": 0}),
                Overwrite=True, Type='String')
        else:
            return {"statusCode": 503, "body": json.dumps({"error": "Service temporarily unavailable"})}
    
    try:
        result = call_downstream_service(event)
        # Success — close circuit
        ssm.put_parameter(Name='/circuit/orders-service',
            Value=json.dumps({"state": "closed", "failures": 0}),
            Overwrite=True, Type='String')
        return {"statusCode": 200, "body": json.dumps(result)}
    except Exception as e:
        # Failure — increment counter
        failures = circuit['failures'] + 1
        if failures >= 5:  # threshold
            ssm.put_parameter(Name='/circuit/orders-service',
                Value=json.dumps({"state": "open", "failures": failures, "opened_at": time.time()}),
                Overwrite=True, Type='String')
        else:
            ssm.put_parameter(Name='/circuit/orders-service',
                Value=json.dumps({"state": "closed", "failures": failures}),
                Overwrite=True, Type='String')
        raise
```

**Layer 4 — CloudWatch Alarms + Lambda Concurrency Auto-Adjust**
```bash
# Create alarm that reduces concurrency when error rate spikes
# Alarm → SNS → Lambda that calls put-function-concurrency to reduce limit
```

**Tricky:** SSM Parameter Store has a throughput limit of 40 TPS (standard) / 1,000 TPS (advanced). For high-throughput functions, use ElastiCache Redis or DynamoDB with atomic counters instead of SSM for circuit breaker state.

---

## Quick Reference — Common Error Codes

| Error Code | Source | Meaning | Fix |
|-----------|--------|---------|-----|
| 429 | API Gateway | Throttled (rate/burst limit exceeded) | Implement backoff; increase limits |
| 502 | API Gateway | Lambda error / malformed response | Fix Lambda; check response format |
| 503 | ALB | No healthy targets | Fix health checks; ensure tasks running |
| 504 | ALB / API Gateway | Timeout | Increase timeout; optimize backend |
| 403 | API Gateway | Auth failure / missing Lambda permission | Fix IAM/Lambda resource policy |
| 403 | WAF/CloudFront | Request blocked by WAF rule | Check WAF logs; fix rule or add exception |

---

## Key Architecture Decision Table

| Requirement | Recommended AWS Service / Config |
|-------------|----------------------------------|
| Exactly-once SQS processing | SQS FIFO + ContentBasedDeduplication |
| Per-client API rate limits | API Gateway Usage Plans + API Keys |
| Protect downstream from Lambda flood | Lambda Reserved Concurrency |
| Edge DDoS protection | CloudFront + WAF + Shield Advanced |
| Zero-downtime ECS deployments | Blue/Green via CodeDeploy |
| Ordered message processing | SQS FIFO + MessageGroupId |
| Poison pill message isolation | DLQ + maxReceiveCount + BisectBatchOnFunctionError |
| Lambda cold start elimination | Provisioned Concurrency |
| Reduce Lambda DB connections | RDS Proxy |
| API caching | API Gateway Stage Cache (REST) or CloudFront |
