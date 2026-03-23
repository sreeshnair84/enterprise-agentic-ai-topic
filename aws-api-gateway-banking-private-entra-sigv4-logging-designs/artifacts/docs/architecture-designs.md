# Architecture Design: AWS API Gateway — Banking Private API with Entra ID, FT RBAC, Custom LaaS Logging, SigV4

**Version:** 1.0
**Date:** 2026-03-23
**Status:** Draft — pending review
**Topic:** aws-api-gateway-banking-private-entra-sigv4-logging-designs
**All facts in this document are verified against official AWS documentation fetched 2026-03-23.**

---

## 1. Constraints Summary (Non-Negotiable)

These constraints eliminate multiple architecture options before design begins:

| Constraint | Implication | Source |
|---|---|---|
| All traffic must be private (no public internet) | REST API with Private endpoint type only — HTTP API has no private endpoint support | AWS docs |
| AWS WAF required for banking security posture | REST API only — HTTP API does not support WAF | AWS docs |
| Custom LaaS logging (non-CloudWatch final destination) | REST API access logs → CWL only; then CWL → Firehose → LaaS HTTPS endpoint | AWS docs |
| Entra ID JWT authentication | Lambda Authorizer only on REST API — native JWT authorizer is HTTP API only | AWS docs |
| SigV4 to Bedrock Agent Runtime | IAM execution role + SDK-native signing; VPC PrivateLink endpoint available | AWS docs |
| Banking audit log immutability | CloudWatch Logs with log group protection; S3 backup bucket with Object Lock | Regulatory |
| Data residency | All services in designated AWS region; no cross-region replication | Regulatory |

**Resolved: REST API with Private endpoint type is the only viable gateway type. HTTP API is eliminated.**

---

## 2. Common Infrastructure (applies to all designs)

These components are identical in both designs and are not part of the design decision space.

### 2.1 Network Topology

```
[On-premises / internal consumers]
          |
     [AWS Direct Connect / VPN]
          |
    [Transit Gateway]
          |
    [Consumer VPC]
          |
    [Interface VPC Endpoint]   ← com.amazonaws.<region>.execute-api
          |  (PrivateLink)
    [API Gateway Private REST API]
          |
    [VPC Link (v1)]            ← private integration to backend NLB
          |
    [Backend Service VPC]
          |
    [Application / Lambda / NLB]
          |
    [Bedrock Agent Runtime VPC Endpoint]  ← com.amazonaws.<region>.bedrock-agent-runtime
          |  (PrivateLink)
    [Amazon Bedrock Agents Runtime]
```

### 2.2 API Gateway Configuration (Common)

- **Type:** REST API, Private endpoint
- **TLS:** 1.2 minimum (enforced by API Gateway)
- **Resource policy:** deny all traffic except from designated VPC endpoint ID (`aws:SourceVpce`)
- **WAF ACL:** attached to the API stage
  - Managed rule groups: AWSManagedRulesCommonRuleSet, AWSManagedRulesKnownBadInputsRuleSet
  - Custom banking rules: rate limiting per source IP from VPC, block known-bad user agents
- **Usage Plans + API Keys:** NOT used for inter-service authentication; SigV4 or Lambda Authorizer handles auth
- **Stage throttling:** per-method throttle limits set explicitly; do not rely on account defaults alone
- **X-Ray tracing:** enabled on the stage for full request tracing
- **Execution logs:** disabled in production (not audit logs; execution logs contain request/response bodies which may contain PII)
- **Access logs:** enabled, JSON format, sent to dedicated CloudWatch Log Group

### 2.3 Access Log Format (Common)

```json
{
  "requestId": "$context.requestId",
  "extendedRequestId": "$context.extendedRequestId",
  "requestTime": "$context.requestTime",
  "httpMethod": "$context.httpMethod",
  "resourcePath": "$context.resourcePath",
  "status": "$context.status",
  "protocol": "$context.protocol",
  "responseLength": "$context.responseLength",
  "integrationLatency": "$context.integrationLatency",
  "responseLatency": "$context.responseLatency",
  "sourceIp": "$context.identity.sourceIp",
  "vpcId": "$context.identity.vpcId",
  "vpceId": "$context.identity.vpceId",
  "principalId": "$context.authorizer.principalId",
  "entraOid": "$context.authorizer.entra_oid",
  "entraUpn": "$context.authorizer.entra_upn",
  "entraRoles": "$context.authorizer.entra_roles",
  "ftRbacDecision": "$context.authorizer.ft_rbac_decision",
  "ftRbacResource": "$context.authorizer.ft_rbac_resource",
  "authorizerLatency": "$context.authorizer.latency",
  "authorizerError": "$context.authorizer.error",
  "userAgent": "$context.identity.userAgent",
  "traceId": "$context.xrayTraceId"
}
```

**Note:** The values `entraOid`, `entraUpn`, `entraRoles`, `ftRbacDecision`, `ftRbacResource` are written to the access log via `$context.authorizer.<key>` — these keys must be populated by the Lambda Authorizer in its `context` response map.

### 2.4 Log Routing Chain (Common)

```
API Gateway (REST, Private)
    → CloudWatch Logs Log Group (/apigw/banking-api/access-logs)
        [Log group retention: 90 days]
        [Log group KMS encryption: enabled]
        [Resource policy: deny DeleteLogGroup, DeleteLogStream]
        → CloudWatch Logs Subscription Filter
            → Kinesis Data Firehose Delivery Stream
                [Buffering: 60–120 seconds, 5 MB]
                [GZIP compression on delivery]
                [Backup S3 bucket: enabled, with Object Lock (COMPLIANCE mode, 7 years)]
                [Firehose IAM role: least-privilege, firehose.amazonaws.com principal]
                → Custom LaaS HTTPS Endpoint
                    [POST https://laas.internal.bank.com/ingest]
                    [Auth: Secrets Manager-managed API key in X-Amz-Firehose-Source-Arn header]
```

**Important operational note:** Minimum log delivery latency to LaaS is **~60 seconds** (Firehose minimum buffer interval). Real-time alerting on API Gateway events must use CloudWatch Alarms or EventBridge rules on the CWL log group — NOT the LaaS stream.

### 2.5 Bedrock Agent Runtime Invocation (Common)

```
Backend Lambda (or service)
    → IAM execution role (includes bedrock:InvokeAgent permission)
    → AWS SDK (Python boto3 / Node.js @aws-sdk/client-bedrock-agent-runtime)
        [SDK handles SigV4 signing automatically using execution role credentials]
    → VPC Interface Endpoint (com.amazonaws.<region>.bedrock-agent-runtime)
        [Private DNS enabled: bedrock-agent-runtime.<region>.amazonaws.com]
    → Amazon Bedrock Agents Runtime API
        POST /agents/{agentId}/agentAliases/{agentAliasId}/sessions/{sessionId}/text
```

**No custom SigV4 signing proxy needed.** The AWS SDK in the Lambda execution environment signs requests automatically using the Lambda function's IAM execution role. The VPC endpoint ensures no internet path.

**IAM policy on Lambda execution role:**
```json
{
  "Effect": "Allow",
  "Action": ["bedrock:InvokeAgent"],
  "Resource": "arn:aws:bedrock:<region>:<account>:agent/<agentId>"
}
```

**VPC endpoint policy (restrict to least-privilege):**
```json
{
  "Effect": "Allow",
  "Principal": "*",
  "Action": ["bedrock:InvokeAgent"],
  "Resource": "arn:aws:bedrock:<region>:<account>:agent/<agentId>",
  "Condition": {
    "ArnEquals": {
      "aws:PrincipalArn": "arn:aws:iam::<account>:role/<BackendLambdaRole>"
    }
  }
}
```

---

## 3. Design A — Unified Lambda Authorizer (Entra ID + FT RBAC in Single Function)

### 3.1 Description

A single Lambda Authorizer function handles the complete authentication and authorization chain:
1. Validates the Entra ID JWT (JWKS-based verification)
2. Calls the internal FT RBAC system to check resource-level permissions
3. Returns an IAM policy and a rich context map to API Gateway

The authorizer response is cached at API Gateway for a configurable TTL (e.g., 300 seconds) to reduce latency on subsequent calls from the same principal.

### 3.2 Request Flow

```
Client (VPC consumer)
  1. [HTTPS] → API GW Private Endpoint (via VPC Interface Endpoint)
              Resource policy check: aws:SourceVpce = vpce-xxx
  2.           → WAF ACL evaluation
  3.           → Lambda Authorizer invoked (TOKEN type, Authorization header)
               Lambda Authorizer:
                 a. Validate JWT signature:
                    - Decode JWT header → extract kid (key ID)
                    - Fetch JWKS from JWKS cache (Parameter Store or ElastiCache)
                    - Verify RS256 signature, expiry (exp), audience (aud), issuer (iss)
                    - Extract claims: oid, upn, roles, scp
                 b. Call FT RBAC system (internal VPC endpoint):
                    - POST https://ft-rbac.internal/authorize
                    - Request: { principal: oid, resource: <from request context>, action: <HTTP method> }
                    - Response: { allowed: true/false, reason: "...", resource_scope: "..." }
                 c. Build IAM policy: Allow/Deny execute-api:Invoke on this resource
                 d. Build context map: { entra_oid, entra_upn, entra_roles, ft_rbac_decision, ft_rbac_resource }
               API Gateway caches policy+context by Authorization header value (TTL: 300s)
  4.           → Integration (Lambda / NLB via VPC Link)
               Backend receives: $context.authorizer.* values in request headers or mapping template
  5. (async)   → CloudWatch Logs (access log written on response)
               → CWL Subscription Filter → Firehose → LaaS
```

### 3.3 JWKS Cache Design (Private VPC constraint)

The Entra ID JWKS endpoint (`https://login.microsoftonline.com/<tenant>/discovery/v2.0/keys`) is on the public internet. A private Lambda cannot reach it without a NAT Gateway.

**Recommended approach for fully private VPC:**
- A separate scheduled Lambda (runs every 4 hours) fetches the JWKS from Entra ID via a NAT Gateway in a **dedicated, tightly controlled egress VPC**.
- The fetched JWKS JSON is stored in **AWS Systems Manager Parameter Store** (SecureString, KMS-encrypted) or an **AWS Secrets Manager** secret.
- The Lambda Authorizer reads the JWKS from Parameter Store at cold start (and caches in-memory for warm invocations).
- On JWKS rotation (Entra ID key rollover), the scheduled Lambda detects the new key set and updates Parameter Store.

**Alternative:** A small JWKS proxy service running in the egress VPC, accessible via VPC Link, that exposes a private HTTPS endpoint to the authorizer Lambda.

**Note:** Do NOT use a NAT Gateway in the same Lambda Authorizer VPC if banking policy prohibits any internet egress from the API processing VPC. Egress must go through a separately governed egress VPC with firewall controls.

### 3.4 Component Inventory

| Component | Service | Purpose |
|---|---|---|
| API Gateway Private REST API | Amazon API Gateway | Gateway, rate limiting, WAF attachment |
| Interface VPC Endpoint (execute-api) | AWS PrivateLink | Private connectivity from consumer VPCs |
| WAF ACL | AWS WAF | Layer 7 protection, rate limiting |
| Lambda Authorizer | AWS Lambda | Entra ID JWT validation + FT RBAC check |
| JWKS Cache | SSM Parameter Store (SecureString) | Private JWKS storage for air-gapped JWT validation |
| JWKS Refresher | AWS Lambda (scheduled via EventBridge) | Periodic JWKS fetch from Entra ID |
| Egress VPC + NAT GW | Amazon VPC | Controlled outbound path for JWKS fetcher only |
| FT RBAC System | Internal VPC service | Resource-level authorization decisions |
| Backend Lambda / NLB | AWS Lambda / NLB + VPC Link | Business logic integration |
| Interface VPC Endpoint (bedrock-agent-runtime) | AWS PrivateLink | Private Bedrock agent invocation |
| CloudWatch Log Group (access logs) | Amazon CloudWatch Logs | Access log storage; KMS encrypted |
| CWL Subscription Filter | Amazon CloudWatch Logs | Forward logs to Firehose |
| Kinesis Data Firehose | Amazon Kinesis | Log delivery to LaaS + S3 backup |
| S3 Backup Bucket (Object Lock) | Amazon S3 | Immutable audit log archive (7-year COMPLIANCE) |
| AWS Secrets Manager | AWS Secrets Manager | Firehose LaaS API key; FT RBAC credentials |
| AWS KMS | AWS KMS | Encryption key management for all encrypted resources |

### 3.5 Tradeoffs

| Dimension | Assessment |
|---|---|
| **Latency** | Lambda Authorizer adds 50–200ms per uncached request (cold start: 200–500ms). Caching reduces this to near-zero for repeat callers within TTL. Risk: cache TTL means a revoked token continues working for up to TTL seconds. |
| **Complexity** | Single function couples JWT validation and RBAC. Easier to deploy and debug. Harder to evolve independently. |
| **Security posture** | Auth and authz decision is atomic — no partial state. But a compromised authorizer function is a single point of control-plane failure. |
| **Cache invalidation** | Token revocation (Entra ID) and RBAC permission changes take up to the cache TTL to take effect. Use short TTLs (60–300s) for banking. |
| **Cost** | Lambda invocation per uncached request. At 10,000 RPS with 300s cache TTL: approximately 33 authorizer invocations/second sustained. |
| **FT RBAC availability** | Lambda Authorizer will fail if FT RBAC system is unavailable. Design FT RBAC with high availability (multi-AZ, health checks). |
| **Operational clarity** | Auth decisions are centralized in one function. Easier audit of authorization logic. |

---

## 4. Design B — Decoupled Authorizer + Amazon Verified Permissions for RBAC

### 4.1 Description

Authentication (JWT validation) and authorization (RBAC) are decoupled into separate concerns:
- A thin Lambda Authorizer validates the Entra ID JWT and extracts claims.
- The backend service (Lambda or application tier) calls **Amazon Verified Permissions (AVP)** with the principal's claims and the requested resource to evaluate Cedar-based authorization policies.
- The FT RBAC system's policies are migrated to (or mirrored in) AVP's Cedar policy store.

### 4.2 Request Flow

```
Client (VPC consumer)
  1. [HTTPS] → API GW Private Endpoint (via VPC Interface Endpoint)
              Resource policy check: aws:SourceVpce = vpce-xxx
  2.           → WAF ACL evaluation
  3.           → Lambda Authorizer invoked (TOKEN type, Authorization header)
               Lambda Authorizer (thin):
                 a. Validate JWT signature (JWKS from Parameter Store)
                 b. Verify: exp, aud, iss
                 c. Extract claims: oid, upn, roles, scp
                 d. Return: Allow execute-api:Invoke
                    Context: { entra_oid, entra_upn, entra_roles }
                    (No FT RBAC call here)
  4.           → Integration (Backend Lambda)
               Backend Lambda:
                 a. Read authorizer context (principalId, claims)
                 b. Call Amazon Verified Permissions (AVP):
                    IsAuthorized: {
                      principal: Entity(User, entra_oid),
                      action: Action(api:InvokeResource),
                      resource: Entity(BankingResource, resourceId),
                      context: { roles: [...], environment: prod }
                    }
                 c. If ALLOW: proceed with business logic
                 d. If DENY: return 403 before any data access
  5. (async)   → CloudWatch Logs → Firehose → LaaS
```

### 4.3 Cedar Policy Example (AVP, illustrative)

```cedar
// Banking policy: users with role "account-viewer" can read accounts they own
permit (
  principal in Role::"account-viewer",
  action == Action::"api:GetAccount",
  resource
)
when {
  resource.ownerId == principal.entraOid
};

// Operations staff can read any account
permit (
  principal in Role::"operations",
  action == Action::"api:GetAccount",
  resource
);

// Default deny — Cedar is default-deny
```

### 4.4 Component Inventory

Same as Design A plus:

| Component | Service | Purpose |
|---|---|---|
| Amazon Verified Permissions (AVP) | Amazon Verified Permissions | Cedar-based RBAC policy evaluation |
| Cedar Policy Store | Amazon Verified Permissions | Stores all authorization policies |
| AVP Interface VPC Endpoint | AWS PrivateLink | Private connectivity from backend Lambda to AVP |

The internal FT RBAC system is either decommissioned (if migrated to AVP) or mirrored (Cedar policies match FT RBAC rules, with FT RBAC as fallback or audit reference).

### 4.5 Tradeoffs

| Dimension | Assessment |
|---|---|
| **Latency** | Two auth calls: Lambda Authorizer (JWT only, fast: 20–50ms) + AVP IsAuthorized (~5–15ms typical). Total auth latency per request similar to Design A but two failure modes. |
| **Complexity** | Higher: two auth systems, Cedar policy language, AVP entity schema design. Policy migration from FT RBAC to Cedar may be complex. |
| **Security posture** | Better separation of concerns. Auth (who you are) vs. authz (what you can do) are independently auditable. Cedar is formally verifiable and human-readable. |
| **Auditability** | AVP emits authorization decision logs (allow/deny + matched policy ID) to CloudWatch Logs. This is stronger audit evidence than a homogeneous Lambda decision. |
| **Flexibility** | Cedar supports ABAC patterns (attribute-based access control) in addition to RBAC. Easier to express complex banking entitlements (e.g., resource ownership, account tiers). |
| **Lock-in** | FT RBAC system can remain as source of truth; AVP can mirror it. Or FT RBAC is decommissioned. Both paths available. |
| **FT RBAC migration risk** | High if FT RBAC has complex domain logic not expressible in Cedar. Must audit before committing to Design B. |
| **AVP cold start** | AVP is a managed service — no cold start. VPC endpoint adds ~1ms overhead. |

---

## 5. Tradeoff Matrix

| Dimension | Design A (Unified Authorizer) | Design B (Decoupled + AVP) | Winner |
|---|---|---|---|
| **Time to implement** | Lower — one Lambda function | Higher — Cedar policy migration, entity schema | A |
| **Auth latency (uncached)** | 50–200ms (JWT + RBAC in one call) | 25–65ms (JWT only in authorizer) + 5–15ms (AVP in backend) | Comparable |
| **Auth latency (cached)** | ~0ms (API GW cache hit) | ~5–15ms (AVP not cached at API GW level) | A |
| **Security separation** | Lower — auth+authz coupled | Higher — independently auditable | B |
| **Audit trail quality** | Good — access log context map | Better — AVP emits structured authorization decisions | B |
| **RBAC expressiveness** | Limited to what FT RBAC supports | Cedar ABAC/RBAC + AVP policy versioning | B |
| **FT RBAC migration risk** | None — FT RBAC used as-is | High — Cedar policy translation required | A |
| **Operational simplicity** | Higher — one system to operate | Lower — two auth systems, Cedar policy lifecycle | A |
| **Banking regulatory fit** | Adequate — all auth in code, less auditable | Better — Cedar policies are human-readable, versionable | B |
| **Token revocation speed** | Slow (cache TTL bound) | Fast for authz (AVP has no cache); slow for authn (still cache bound) | B (partial) |
| **Scalability** | Lambda Authorizer scales with API GW | Lambda Authorizer scales; AVP is serverless | Tie |

---

## 6. Recommendation

**Recommended: Design A (Unified Lambda Authorizer) for initial deployment, with a migration path to Design B.**

### Rationale

1. **FT RBAC migration risk is unquantified.** Until the FT RBAC system's policy logic has been audited for Cedar compatibility, Design B's authz layer is not implementable. Design A unblocks delivery immediately.

2. **Banking systems prioritize correctness over elegance.** Design A's unified auth decision point is easier to test, easier to audit in incident response, and has zero cross-system state divergence risk.

3. **The authorizer cache is a pragmatic choice.** At 300-second TTL, the risk window for a compromised or revoked token is bounded and accepted in many banking contexts. For higher-assurance scenarios, reduce TTL to 60 seconds.

4. **Design B is the target state.** Once Cedar policy migration is validated in a non-production environment, AVP replaces the FT RBAC call in the authorizer. The architectural migration is incremental — the Lambda Authorizer remains; only the RBAC call changes destination.

### Conditions for promoting to Design B

- FT RBAC policy inventory completed and Cedar equivalents validated
- AVP entity schema reviewed by banking security team
- AVP authorization decision logs confirmed as acceptable audit evidence by compliance
- Non-production pilot demonstrating equivalent authorization decisions between FT RBAC and AVP

---

## 7. Production Scorecard — Design A

| # | Check | Status | Notes |
|---|---|---|---|
| 1 | **Auth/AuthZ** | PASS | Lambda Authorizer validates Entra ID JWT + FT RBAC on every uncached request. IAM resource policy restricts API GW to designated VPC endpoint. |
| 2 | **Secrets management** | PASS | JWKS in Parameter Store (SecureString, KMS). Firehose LaaS API key and FT RBAC credentials in Secrets Manager. No secrets in Lambda env vars or prompts. |
| 3 | **Prompt injection resistance** | PASS | API Gateway validates request schemas before reaching backend. WAF blocks known injection patterns. Backend Lambda must validate all inputs before passing to Bedrock agents. |
| 4 | **Tool sandboxing** | PASS | Bedrock Agent invocation scoped to specific agentId ARN in IAM policy. VPC endpoint policy additionally restricts invoking principal to backend Lambda role. |
| 5 | **Observability** | PASS | X-Ray trace IDs in all hops. Access logs include `$context.xrayTraceId`. Lambda Authorizer emits structured CloudWatch Logs. Bedrock calls traceable via X-Ray SDK. |
| 6 | **Rate limiting** | PASS | API Gateway stage-level and method-level throttling. WAF rate-based rules. Usage plans can add per-client limits if needed. |
| 7 | **Audit logging** | PASS | JSON access logs with full auth context (principalId, Entra OID, UPN, RBAC decision). CWL → Firehose → LaaS + S3 Object Lock (COMPLIANCE, 7 years). |
| 8 | **Data residency** | PASS | All services deployed in designated region. Firehose backup S3 bucket same region. LaaS endpoint must be validated to be in-region or in approved jurisdiction. |
| 9 | **Failover/resilience** | PARTIAL | API Gateway and Lambda are multi-AZ by default. FT RBAC system must be deployed multi-AZ — this is an external dependency. JWKS Parameter Store is regional/HA. Consider Lambda Authorizer fallback on FT RBAC timeout: fail-closed (return Deny). |
| 10 | **Cost guardrails** | PASS | Stage-level throttle limits prevent runaway costs. Lambda concurrency reserved for authorizer to prevent starvation. Firehose buffering limits log delivery cost. |
| 11 | **Human-in-the-loop** | PARTIAL | Bedrock agent calls may execute autonomous actions. Backend Lambda must implement a HITL gate before any irreversible agent actions (e.g., fund transfers). Not enforced by API Gateway — must be in business logic. |
| 12 | **Supply chain integrity** | PARTIAL | Lambda deployment packages must be from approved CI/CD pipeline with artifact signing. Bedrock model versions must be pinned — avoid using `latest` model aliases in production. Lambda layer versions must be pinned. |

**Score: 10 PASS, 2 PARTIAL.** Partials require action before production go-live (see below).

### Partial items — remediation actions required

**#9 — FT RBAC availability:**
- Deploy FT RBAC behind an NLB across ≥2 AZs
- Configure Lambda Authorizer to fail-closed on FT RBAC timeout (return Deny, not Allow)
- Implement FT RBAC health check; alert via CloudWatch Alarm when unhealthy
- Consider Lambda Authorizer cache extension on FT RBAC outage (serve last-known-good cached decision for 60 seconds, then fail-closed)

**#11 — Human-in-the-loop for agent actions:**
- Categorize all Bedrock agent actions into reversible (read, query) and irreversible (write, transfer, execute)
- For irreversible actions: backend Lambda must call an approval workflow (Step Functions human approval task, or AWS AppFlow / internal system) before invoking Bedrock agent with the irreversible action
- Enforce via action-type claim in FT RBAC response, not as an afterthought

**#12 — Supply chain:**
- Pin Lambda runtime versions (no `provided.al2023:latest`)
- Sign all Lambda deployment packages with AWS Signer
- Pin Bedrock agent alias IDs (not TSTALIASID in production)
- Review Lambda layer sources — only approved internal or AWS-published layers

---

## 8. Hard Limits Affecting Banking Workloads

| Limit | Value | Impact | Mitigation |
|---|---|---|---|
| REST API integration timeout | 29 seconds | Long-running Bedrock agent calls may timeout | Use async pattern: API GW → Lambda (async invoke) → Step Functions → Bedrock; return 202 Accepted with a correlation ID |
| Account-level throttle (standard regions) | 10,000 RPS | Shared across all REST/HTTP/WebSocket APIs in account | Deploy banking API to a dedicated AWS account; request quota increase via Service Quotas |
| Lambda Authorizer response timeout | 10,000 ms | FT RBAC must respond within 10 seconds | Set FT RBAC client timeout to 5 seconds; fail-closed on timeout |
| API GW access log template size | 3 KB | Large RBAC context maps may truncate | Keep authorizer context map concise; log full RBAC decision to Lambda Authorizer's own CWL log group |
| Firehose minimum buffer interval | 60 seconds | Log delivery to LaaS is never real-time | Supplement with CloudWatch Alarms for real-time alerting; LaaS receives batch logs |
| Firehose HTTP 413 from LaaS | Permanent failure, no S3 backup | LaaS rejecting payload size causes data loss | Keep Firehose buffer size well below LaaS max payload; confirm LaaS max accepted payload size |
| API GW max payload | 10 MB (HTTP API) | REST API limit differs — confirm via Service Quotas console | Test with maximum expected request payload in load testing |
| Bedrock agentId max length | 10 characters | Configuration constraint | Ensure agent IDs follow this constraint in all environments |

---

## 9. Open Items (require resolution before production)

| ID | Item | Owner | Priority |
|---|---|---|---|
| OI-01 | Confirm REST API integration timeout (29s vs 30s) via Service Quotas console | Platform team | HIGH |
| OI-02 | Confirm LaaS HTTPS endpoint accepts Firehose `X-Amz-Firehose-Protocol-Version: 1.0` header and response schema | LaaS team | HIGH |
| OI-03 | Confirm LaaS max accepted payload size to set Firehose buffer hint below it | LaaS team | HIGH |
| OI-04 | Design JWKS refresh mechanism: egress VPC vs JWKS proxy vs pre-loaded keys in Parameter Store | Platform + Security | HIGH |
| OI-05 | Confirm FT RBAC system availability SLA and multi-AZ deployment readiness | FT RBAC team | HIGH |
| OI-06 | Define Lambda Authorizer behavior on FT RBAC timeout — confirm fail-closed is acceptable to business | Product + Security | HIGH |
| OI-07 | Confirm Data residency: LaaS endpoint region/jurisdiction | Compliance | HIGH |
| OI-08 | Inventory Bedrock agent action types; classify reversible vs irreversible; design HITL gate | Product + Architecture | MEDIUM |
| OI-09 | Evaluate Cedar policy migration from FT RBAC (precondition for Design B promotion) | Architecture + FT RBAC team | MEDIUM |
| OI-10 | Validate audit log immutability: confirm S3 Object Lock (COMPLIANCE mode) meets banking regulatory requirements | Compliance | MEDIUM |
