# MCP Tools — Production Best Practices
## Banking Agent Platform on AWS

**Version:** 5.0
**Date:** 2026-03-23
**Status:** Draft — AgentCore Runtime claims pending human verification (see ADR-001, ADR-005)
**Audience:** Platform engineers, security architects, API developers, DevOps, QA, AI/ML engineers

---

## Table of Contents

1. [Tool Definition Standards](#1-tool-definition-standards)
2. [Authentication and Authorization Governance](#2-authentication-and-authorization-governance)
3. [Exception Handling and Error Taxonomy](#3-exception-handling-and-error-taxonomy)
4. [Streaming Standards](#4-streaming-standards)
5. [Tool Routing and Gateway Policy](#5-tool-routing-and-gateway-policy)
6. [Security and Sandboxing](#6-security-and-sandboxing)
7. [Monitoring and Observability on AWS](#7-monitoring-and-observability-on-aws)
8. [Hosting Runtime Standards](#8-hosting-runtime-standards)
9. [Resilience Patterns](#9-resilience-patterns)
10. [Governance, Versioning, and Lifecycle](#10-governance-versioning-and-lifecycle)
11. [Anti-Hallucination Standards for MCP Tools](#11-anti-hallucination-standards-for-mcp-tools)
12. [Business and Technical Failure and Retry Strategy](#12-business-and-technical-failure-and-retry-strategy)
13. [Testing and Evaluation Strategy](#13-testing-and-evaluation-strategy)
14. [MCP Structured Response Types](#14-mcp-structured-response-types)
15. [MCP Resources — Definition and Governance](#15-mcp-resources--definition-and-governance)
16. [MCP Prompts — Templates and Governance](#16-mcp-prompts--templates-and-governance)
17. [Industry-Standard MCP Best Practices](#17-industry-standard-mcp-best-practices)
18. [Tool Parameter Types, Structured Responses, and Graceful Degradation](#18-tool-parameter-types-structured-responses-and-graceful-degradation)

---

## 1. Tool Definition Standards

### 1.1 Tool Schema Contract

Every MCP tool MUST declare a complete schema before deployment. The schema is the contract between the agent and the tool — deviation from it is a deployment blocker, not a runtime fix.

**Required fields for every tool definition:**

```json
{
  "name": "balance_inquiry",
  "version": "1.2.0",
  "description": "Returns the available and ledger balance for a given account number. Requires FT_ACCT_READ entitlement.",
  "category": "regulated",
  "gateway": "ibm",
  "auth": {
    "required": ["custom_jwt", "sigv4"],
    "ft_rights": ["FT_ACCT_READ"]
  },
  "inputSchema": {
    "type": "object",
    "required": ["accountId"],
    "properties": {
      "accountId": {
        "type": "string",
        "pattern": "^[0-9]{10,12}$",
        "description": "Account number — digits only, 10–12 characters"
      }
    },
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "required": ["availableBalance", "ledgerBalance", "currency"],
    "properties": {
      "availableBalance": { "type": "number" },
      "ledgerBalance": { "type": "number" },
      "currency": { "type": "string", "pattern": "^[A-Z]{3}$" }
    }
  },
  "timeouts": {
    "softMs": 3000,
    "hardMs": 10000
  },
  "slo": {
    "p99LatencyMs": 2000,
    "errorBudgetPercent": 0.1
  },
  "pii": false,
  "dataClassification": "confidential",
  "auditRequired": true
}
```

**Rules:**
- `name` — lowercase, hyphen-separated, globally unique within the platform
- `version` — semantic versioning (`MAJOR.MINOR.PATCH`). Breaking schema changes require a MAJOR increment
- `category` — `"regulated"` (IBM gateway) or `"utility"` (IAM Lambda direct). Category determines routing — see Section 5
- `ft_rights` — list all FT Access Rights codes required. Empty list is valid for utility tools only
- `pii` — set `true` if ANY input or output field can contain personal data. Triggers additional audit controls
- `dataClassification` — `"public"` | `"internal"` | `"confidential"` | `"restricted"`
- `additionalProperties: false` — mandatory on all input schemas. Prevents prompt injection via unexpected fields

### 1.2 Input Validation Rules

Input validation is the first line of defence against prompt injection through tool arguments.

| Rule | Requirement | Rationale |
|---|---|---|
| Schema enforcement | Validate against declared `inputSchema` before any tool execution | Rejects malformed or injected arguments at the schema layer |
| `additionalProperties: false` | Mandatory on all input schemas | Prevents undeclared fields carrying injected content |
| String length limits | Set `maxLength` on every string field | Prevents buffer overflows and oversized payloads |
| Enum constraints | Use `enum` for all fixed-value fields | Eliminates injection surface on categorical inputs |
| Pattern validation | Use `pattern` for account numbers, codes, and IDs | Rejects structurally invalid inputs before downstream call |
| No passthrough of raw LLM output | Agent must extract and validate individual fields — never pass the raw LLM response as a tool argument | LLM output is untrusted; direct passthrough is a prompt injection vector |

### 1.3 Output Schema Enforcement

Tool outputs returned to the agent must also be validated.

- Validate tool response against declared `outputSchema` before returning to agent context
- If validation fails: do not return malformed output to agent — emit `TOOL_INVALID_RESPONSE` error
- Strip undeclared fields from tool responses before inserting into agent context
- PII fields in tool output must never appear in SSE frames — pass internally to agent only (see Section 4)

### 1.4 Versioning and Deprecation

```
Lifecycle states:
  ACTIVE     — current recommended version
  DEPRECATED — supported but not recommended; sunset date set
  SUNSET     — no longer accepting calls; returns TOOL_UNAVAILABLE

Breaking change policy:
  Any change to inputSchema required fields, output field types,
  or ft_rights requirements = MAJOR version increment = new tool registration

Deprecation notice:
  Minimum 90 days notice before sunset
  Deprecation warning included in tool_result SSE frame:
    "deprecationWarning": "This tool version sunsets on 2026-06-22. Migrate to balance_inquiry@2.0.0"
```

---

## 2. Authentication and Authorization Governance

### 2.1 The Four-Plane Auth Chain

All tool invocations pass through four identity planes. No plane substitutes for another.

```
PLANE 1 — Human Identity (Microsoft Entra ID)
  Who is the user?
  → Entra OIDC access_token, 60–90 min TTL
  → Validated at: Token Exchange Service

PLANE 2 — Entitlement Identity (IBM FT Access Rights)
  What resources is the user permitted to access?
  → Injected at token exchange time (synchronous IBM API call)
  → Never cached, never from Entra groups alone

PLANE 3 — Service Identity (Custom JWT)
  What is the signed, short-lived assertion crossing service boundaries?
  → RS256 signed, 5–15 min TTL, non-refreshable
  → Carries: sub, ft_rights, session_id, runtime, jti
  → Verified at: API Gateway Lambda Authorizer, IBM gateway, BFF

PLANE 4 — Process Identity (AWS SigV4 / IAM)
  What AWS process is making this call?
  → ECS task role (Fargate), Bedrock service role (AgentCore), IRSA (ROSA), Vault (on-prem)
  → Provides request-level integrity — covers method, URI, headers, body hash
  → Auditable in CloudTrail by IAM principal ARN
```

### 2.2 Token Exchange Service Requirements

The Token Exchange Service is the single most security-critical component. It is the only service that holds the JWT signing key.

| Requirement | Specification |
|---|---|
| Hosting | ECS Fargate, private subnet, multi-AZ ALB — no public endpoint |
| Signing key | RS256 private key in AWS Secrets Manager only — never in environment variables, code, or logs |
| Key rotation | Automated via Secrets Manager rotation; JWKS publishes current + prior `kid` for overlap window |
| Entra validation | Verify `aud` claim matches this service's registered Entra app ID |
| FT Rights lookup | Synchronous — no caching. FT rights must reflect current entitlement state |
| JWT `jti` | UUID per issuance — stored in DynamoDB for replay detection (TTL = JWT exp) |
| Audit log | Every issuance: `sub`, `jti`, `ft_rights`, `runtime`, `timestamp`, `source_ip` |
| Rate limiting | Per-user: max 10 exchanges per minute. Exceeding triggers alert |
| JWKS endpoint | VPC-internal only: `https://jwks.internal.bank.com/.well-known/jwks.json` |

### 2.3 JWT Proactive Re-Exchange (Mid-Session Expiry)

Short TTL (5–15 min) requires proactive renewal to prevent mid-tool-call failures.

```
Before every tool call — check remaining JWT lifetime:
  if (jwt.exp - current_time) < 120 seconds:
    → attempt Token Exchange with current Entra access_token
    if Entra token also expired:
      → emit SSE error: AUTH_EXPIRED, retriable: true
      → UI triggers Entra re-authentication
    else:
      → receive new custom JWT with fresh FT rights lookup
      → continue tool call with new JWT
```

Do not wait for the tool call to fail with 401 — proactive re-exchange prevents user-visible auth failures during a session.

### 2.4 Dual-Auth for Regulated Tool Calls

IBM gateway tool calls carry both the user JWT and the agent process SigV4 signature simultaneously.

```http
POST https://ibm-gateway.internal.bank.com/banking/v1/accounts/balance
X-Bank-JWT: Bearer eyJhbGci...        ← custom JWT (user identity + FT rights)
Authorization: AWS4-HMAC-SHA256 ...   ← SigV4 (agent process identity)
X-Amz-Date: 20260322T103045Z
X-Amz-Security-Token: FwoGZXIv...
Content-Type: application/json
X-Correlation-ID: 550e8400-e29b-41d4-a716-446655440000
```

IBM DataPower policy must:
1. Extract JWT from `X-Bank-JWT`, verify RS256 signature against JWKS, validate `ft_rights` against requested resource
2. Verify SigV4 in `Authorization` against the registered IAM principal ARN pattern for the calling runtime
3. Reject with 403 if either check fails — never pass on partial auth

### 2.5 Cognito Exclusion

AWS Cognito is not whitelisted at the bank. The following authorizer types are available for API Gateway:

| Type | Available | Use |
|---|---|---|
| Lambda Authorizer — REQUEST type | Yes | **Selected** for API Gateway. Full header access, JWT validation, FT rights check |
| Lambda Authorizer — TOKEN type | Yes | Fallback if REQUEST type unavailable on a route |
| IAM (AWS_IAM / SigV4) | Yes | Service-to-service internal calls only |
| Cognito User Pool | **No** | Not whitelisted |

Lambda Authorizer result caching: set TTL to match the JWT TTL (5–15 min). Cache key: `Authorization` header value (the JWT itself). Expired JWTs return a different cache key automatically.

---

## 3. Exception Handling and Error Taxonomy

### 3.1 Full Error Code Reference

Every error surfaced to the UI or logged in CloudWatch MUST use one of the following codes. Custom error strings are not permitted.

| Code | Class | HTTP | Retriable | Description | Handling |
|---|---|---|---|---|---|
| `TOOL_TIMEOUT` | Tool | 504 | Yes | Tool did not respond within hard timeout | Circuit breaker increment; retry after backoff |
| `TOOL_DENIED` | Auth | 403 | No | FT Access Rights check rejected at IBM gateway | Surface to user; do not retry |
| `TOOL_UNAVAILABLE` | Infra | 503 | Yes | IBM gateway or Lambda unreachable; circuit open | Honour circuit state; do not retry until circuit closes |
| `TOOL_ERROR` | Tool | 500 | No | Tool backend returned 5xx | Log with tool name and trace ID; do not retry |
| `TOOL_INVALID_RESPONSE` | Contract | 502 | No | Tool response failed output schema validation | Log schema diff; alert tool owner |
| `TOOL_SCHEMA_VIOLATION` | Contract | 400 | No | Agent provided input that failed tool input schema | Log agent output; investigate prompt injection |
| `AUTH_EXPIRED` | Auth | 401 | Yes | Custom JWT expired mid-session | Trigger proactive re-exchange (Section 2.3) |
| `AUTH_FORBIDDEN` | Auth | 403 | No | JWT valid but `ft_rights` insufficient | Surface to user; do not retry without re-auth |
| `AGENT_LOOP_DETECTED` | Safety | 429 | No | Same tool called > N times in a session without progress | Hard stop; log tool sequence; alert |
| `TOKEN_BUDGET_EXCEEDED` | Cost | 429 | No | Per-session token budget consumed | Hard stop; surface to user |
| `SESSION_TIMEOUT` | Session | 408 | No | Agent session idle beyond configured timeout | Surface to user |
| `STREAM_INTERRUPTED` | Infra | 503 | Yes | SSE connection dropped (Lambda timeout, ALB drop) | Client reconnects with `Last-Event-ID` |
| `RUNTIME_UNAVAILABLE` | Infra | 503 | Yes | Agent runtime endpoint unreachable | Failover to alternate runtime if available |
| `FRAMEWORK_ERROR` | Framework | 500 | No | AG-UI or Strands framework-level error | Log framework event; alert |
| `INTERNAL_ERROR` | System | 500 | No | Unclassified error | Log with trace ID; never expose stack trace to UI |

### 3.2 Exception Handling Decision Tree

```
Tool invocation initiated
    │
    ├─ Input schema validation fails?
    │   → TOOL_SCHEMA_VIOLATION — log, do not invoke tool, alert security team
    │
    ├─ Auth check (JWT + SigV4)?
    │   ├─ JWT expired → AUTH_EXPIRED → proactive re-exchange
    │   ├─ FT rights insufficient → TOOL_DENIED → surface to user
    │   └─ SigV4 invalid → INTERNAL_ERROR (credential rotation issue) → alert
    │
    ├─ Network call to IBM gateway / Lambda?
    │   ├─ Circuit OPEN → TOOL_UNAVAILABLE (fast-fail, no network call)
    │   ├─ Timeout (> soft SLA) → retry once with exponential backoff
    │   ├─ Second timeout → TOOL_TIMEOUT → open circuit
    │   ├─ 4xx (except 401/403) → TOOL_ERROR (non-retriable)
    │   ├─ 401 → re-exchange JWT, retry once
    │   ├─ 403 → TOOL_DENIED (non-retriable)
    │   └─ 5xx → TOOL_ERROR (non-retriable) + circuit breaker increment
    │
    ├─ Response received — output schema validation fails?
    │   → TOOL_INVALID_RESPONSE — do not pass to agent context, alert tool owner
    │
    └─ Success → pass validated output to agent context
                → emit tool_result SSE frame (status: ok, durationMs)
```

### 3.3 Runaway Loop Detection

Agent tool loops are a production risk — a loop calling a regulated tool repeatedly consumes both token budget and IBM gateway quota.

```
Per-session state (maintained by agent runtime):
  tool_call_counts: Map<toolName, count>
  tool_call_sequence: List<toolName>  (last 10 calls)

On each tool call:
  tool_call_counts[toolName]++
  if tool_call_counts[toolName] > LOOP_THRESHOLD (default: 5):
      → emit SSE error: AGENT_LOOP_DETECTED
      → terminate session
      → log: full tool call sequence, trace ID, session ID
      → alert: CloudWatch alarm on loop_detected metric

  if tool_call_sequence shows same 3-tool pattern repeated > 2 times:
      → same action as above (pattern loop detection)
```

### 3.4 Timeout Tiers

Every tool has two timeout thresholds:

| Tier | Threshold | Behaviour |
|---|---|---|
| Soft (SLA) | Per tool `timeouts.softMs` (default 3s) | Log warning; include in p99 latency metric; do not retry |
| Hard | Per tool `timeouts.hardMs` (default 10s) | Emit `TOOL_TIMEOUT`; retry once; then open circuit |
| Session | Configurable (default 15 min) | Emit `SESSION_TIMEOUT`; terminate gracefully |

Tools with IBM gateway soft SLA: 3 seconds. Tools with direct Lambda soft SLA: 500 ms.

---

## 4. Streaming Standards

### 4.1 SSE Envelope — Mandatory Headers

Every streaming response (Path A or Path B) must include these headers without exception:

```
Content-Type: text/event-stream
Cache-Control: no-cache
X-Accel-Buffering: no           ← disables nginx/proxy buffering — MUST NOT be stripped
X-Correlation-ID: {traceId}
Transfer-Encoding: chunked
```

`X-Accel-Buffering: no` is the most commonly omitted header and the most commonly broken one. Any bank network proxy that strips this header will buffer SSE frames, destroying the streaming UX. Verify end-to-end in integration testing.

### 4.2 SSE Frame Reference

All frames follow: `event: {type}\ndata: {json}\n\n`

| Event | When | Key fields |
|---|---|---|
| `token` | Each text chunk | `traceId`, `sessionId`, `seq`, `content`, `runtime` |
| `tool_call` | Tool invocation begins | `toolName`, `toolId`, `status: "invoking"`, `gateway` |
| `tool_result` | Tool invocation completes | `toolName`, `toolId`, `status`, `durationMs` |
| `state_delta` | Agent shared state changes | `delta` (object) — no PII permitted |
| `done` | Agent turn complete | `totalTokens`, `inputTokens`, `outputTokens`, `durationMs`, `toolCallCount`, `runtime`, `framework` |
| `error` | Any failure | `code` (from taxonomy), `message`, `retriable`, `httpStatus` |
| `heartbeat` | Every 15s of silence | Prevents ALB/proxy idle timeout |

**PII rule:** Tool result data (account numbers, balances, names) must NEVER appear in any SSE frame. It is passed internally from the tool to the agent and included only in the generated text response.

### 4.3 Sequence Numbers and Client Reconnection

Every frame carries a `seq` integer starting at 1, incrementing per turn (resets on each new agent turn).

**Client gap detection:**
```javascript
eventSource.addEventListener('token', (e) => {
  const event = JSON.parse(e.data);
  if (event.seq !== lastSeq + 1) {
    markResponsePotentiallyIncomplete();
  }
  lastSeq = event.seq;
  appendToken(event.content);
});
```

**Client reconnection on `STREAM_INTERRUPTED`:**
```javascript
eventSource.addEventListener('error', (e) => {
  const event = JSON.parse(e.data);
  if (event.code === 'STREAM_INTERRUPTED' && event.retriable) {
    setTimeout(() => reconnect(event.sessionId, lastSeq), 1000);
  }
});
```

Reconnect requests should include `Last-Event-ID: {seq}` header so the bridge can skip already-delivered frames.

### 4.4 Heartbeat — Critical for Path B (ALB)

ALB idle timeout counts from the last byte sent. Any agent turn that involves a multi-second tool call will create silence on the SSE connection. Without heartbeats, the ALB closes the connection mid-turn.

```
Heartbeat interval: 15 seconds
Trigger: no SSE frame produced in the last 15 seconds
Content:
  event: heartbeat
  data: {"traceId":"...","sessionId":"...","seq":N,"type":"heartbeat"}\n\n
```

The heartbeat resets the ALB idle timer. With a 300-second ALB timeout and 15-second heartbeats, a 20-consecutive-silent-heartbeat failure is required to drop the connection — effectively never under normal operation.

---

## 5. Tool Routing and Gateway Policy

### 5.1 Routing Decision

Tool category determines gateway — this is enforced at the agent runtime level, not by policy alone.

| Tool category | Gateway | Auth | IBM audit required |
|---|---|---|---|
| Customer account data | IBM API Gateway | JWT + SigV4 | Yes |
| Payment and transaction initiation | IBM API Gateway | JWT + SigV4 | Yes |
| Core banking APIs | IBM API Gateway | JWT + SigV4 | Yes |
| Regulatory reporting | IBM API Gateway | JWT + SigV4 | Yes |
| Internal config and feature flags | IAM Lambda (direct) | SigV4 only | No |
| Observability and metrics | IAM Lambda (direct) | SigV4 only | No |
| Non-regulated document retrieval | IAM Lambda (direct) | SigV4 only | No |

**IBM gateway is for regulated tools only.** Routing utility tools through IBM gateway is wasteful, adds latency, and consumes gateway licensing. Routing regulated tools directly to Lambda bypasses FT Access Rights enforcement — a compliance gap.

### 5.2 Tool Registration and Discovery

All tools must be registered in the platform tool registry before agent use. An unregistered tool MUST NOT be invokable.

**Tool registry entry — minimum fields:**

```yaml
toolId: balance_inquiry@1.2.0
name: balance_inquiry
version: 1.2.0
category: regulated
gateway: ibm
endpoint: https://ibm-gateway.internal.bank.com/banking/v1/accounts/balance
ft_rights: [FT_ACCT_READ]
status: ACTIVE
ownerTeam: retail-banking-api
slackChannel: "#retail-banking-api-alerts"
runbooks: https://wiki.internal.bank.com/tools/balance_inquiry
sunsetDate: null
```

Agents discover available tools from the registry. The registry is the single source of truth for tool metadata — not hardcoded in agent prompts.

### 5.3 IAM Policy Per Tool Lambda

Every utility tool Lambda has a dedicated, scoped IAM resource-based policy. The agent IAM role may invoke only the specific Lambda ARNs it requires.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::{account}:role/agent-fargate-task-role"
    },
    "Action": "lambda:InvokeFunction",
    "Resource": "arn:aws:lambda:{region}:{account}:function:config-lookup-tool"
  }]
}
```

No wildcard ARNs. No `lambda:*`. Each Lambda invocable by at most one agent role unless explicitly shared.

---

## 6. Security and Sandboxing

### 6.1 Prompt Injection Defence

Prompt injection through tool arguments is the primary attack vector for agent systems. Defence is multi-layer:

| Layer | Control | Implementation |
|---|---|---|
| Input schema | `additionalProperties: false` + field-level `pattern` / `maxLength` | JSON Schema validation before tool invocation |
| Argument extraction | Agent must extract discrete fields from LLM output — never pass raw LLM text as a tool argument | Agent framework configuration |
| Gateway enforcement | IBM gateway validates JWT `ft_rights` claims server-side | Injection that attempts privilege escalation is rejected at gateway regardless of what the agent submits |
| Output validation | Tool output validated against `outputSchema` before entering agent context | Malicious tool responses cannot inject instructions into context |
| Context size limits | Enforce maximum context window usage — a tool response filling the context window is a red flag | Per-session context budget |

### 6.2 Secrets Management

| Secret type | Storage | Access | Rotation |
|---|---|---|---|
| JWT signing private key | AWS Secrets Manager | Token Exchange Service only — single ARN | Automated — Secrets Manager rotation; JWKS publishes both current and prior `kid` |
| IBM gateway API credentials | AWS Secrets Manager | ECS task role / Lambda execution role — scoped to ARN | Automated — coordinated with IBM gateway team |
| Tool service account credentials | AWS Secrets Manager | Per-tool Lambda execution role | Automated |
| On-prem OpenShift AWS credentials | HashiCorp Vault (dynamic) | Vault agent sidecar — injected at runtime | Vault lease TTL (1h, auto-renew) |

**Prohibited:** Secrets in environment variables, in code, in agent prompts, in log output, or in SSE frames.

### 6.3 Network Isolation

```
All agent-to-tool traffic must traverse private networks only.

ECS Fargate → IBM gateway:     Direct Connect (bank private network)
ECS Fargate → AWS services:    VPC Interface Endpoints (PrivateLink)
AgentCore   → AWS services:    Bedrock-managed VPC + PrivateLink
OpenShift on-prem → AWS:       Direct Connect → VPC endpoints
OpenShift ROSA → IBM gateway:  Direct Connect
OpenShift ROSA → AWS services: VPC endpoints via IRSA

Prohibited paths:
  × Agent → public internet → tool
  × Tool response → public internet → agent
  × JWT or SigV4 credentials in query parameters or URL fragments
```

### 6.4 Audit Logging — Mandatory Fields

Every tool invocation must produce an audit log entry with the following fields. Partial entries are not acceptable.

```json
{
  "timestamp": "2026-03-22T10:30:45.123Z",
  "traceId": "550e8400-e29b-41d4-a716-446655440000",
  "sessionId": "a1b2c3d4-...",
  "jti": "jwt-uuid-...",
  "sub": "entra-user-sub",
  "runtime": "fargate",
  "toolName": "balance_inquiry",
  "toolVersion": "1.2.0",
  "gateway": "ibm",
  "ftRightsUsed": ["FT_ACCT_READ"],
  "iamPrincipal": "arn:aws:iam::123456789012:role/agent-fargate-task-role",
  "outcome": "ok",
  "durationMs": 142,
  "httpStatus": 200
}
```

IBM gateway produces its own audit log — the agent-side audit log and the IBM gateway audit log must be correlatable by `traceId`. Correlation is validated weekly by the security team.

---

## 7. Monitoring and Observability on AWS

### 7.1 Metrics Architecture

```
Agent Runtime (ECS Fargate / AgentCore / OpenShift)
    │
    ├── AWS X-Ray — distributed traces
    │     Trace ID propagated: UI → API GW → Lambda/BFF → Agent → Tool
    │     Every tool call: X-Ray subsegment with toolName, gateway, durationMs
    │     Sampling: 5% default; 100% for error responses
    │
    ├── CloudWatch Metrics — custom namespace: AgentPlatform/Tools
    │     tool.invocations        (dimensions: toolName, runtime, gateway, status)
    │     tool.latency.ms         (p50, p95, p99 — alarm on p99 > SLO)
    │     tool.circuit_state      (0=closed, 1=half-open, 2=open)
    │     tool.loop_detected      (count — any value > 0 is critical)
    │     auth.exchange_count     (per runtime, per user bucket)
    │     auth.expired_mid_session (count — should be near zero)
    │     stream.heartbeat_sent   (count — confirms BFF is healthy)
    │     stream.gap_detected     (count — SSE frame gaps at client)
    │     session.token_budget_exceeded (count)
    │
    ├── CloudWatch Logs — structured JSON
    │     Log group: /agent-platform/{runtime}/tools
    │     Every tool call: full audit record (Section 6.4)
    │     Every error: code, trace ID, tool name, runtime
    │     Retention: 1 year (regulatory requirement)
    │
    └── AWS CloudTrail — IAM attribution
          Every InvokeFunction call: agent IAM role ARN, Lambda ARN, timestamp
          Every IBM gateway call signed with SigV4: in CloudTrail via VPC Flow Logs
          Alerts on: unexpected Lambda ARN invocations, role assumption anomalies
```

### 7.2 CloudWatch Alarms — Mandatory

| Alarm | Threshold | Severity | Action |
|---|---|---|---|
| Tool p99 latency > SLO | Per-tool `slo.p99LatencyMs` | Warning | Notify tool owner Slack channel |
| Circuit breaker open | Any circuit enters OPEN state | Warning | Notify platform and tool owner |
| Agent loop detected | `tool.loop_detected` > 0 | Critical | Page on-call; auto-terminate session |
| IBM gateway error rate > 1% | 5-minute window | Warning | Notify IBM integration team |
| IBM gateway error rate > 5% | 5-minute window | Critical | Page on-call; consider circuit open |
| Auth expired mid-session > 5/min | 5-minute window | Warning | Investigate Token Exchange Service |
| Token budget exceeded > 10/hour | Hourly | Warning | Review agent prompts; cost spike likely |
| TOOL_SCHEMA_VIOLATION any | Any occurrence | Critical | Security team alert — potential injection |
| Streaming gap detected > 50/min | 5-minute window | Warning | Investigate SSE proxy buffering |
| Unauthorised Lambda invocation | CloudTrail anomaly | Critical | Security team — immediate investigation |

### 7.3 X-Ray Trace Propagation

The `traceId` carried in every SSE frame must be the same X-Ray trace ID used in all backend calls for that agent turn. This enables correlation of a user-visible streaming event with the exact tool call that produced it.

```
X-Ray trace root: generated at API Gateway Lambda Authorizer
  └── Segment: LambdaAuthorizer (JWT validation)
  └── Segment: StreamingLambda / BFF
        └── Subsegment: InvokeAgentRuntime
              └── Subsegment: tool:balance_inquiry (IBM gateway call)
              └── Subsegment: tool:config_lookup (Lambda direct call)
  └── SSE frames carry: "traceId": "{X-Ray trace ID}"
```

X-Ray trace IDs must be included in CloudWatch structured log entries for cross-service correlation using CloudWatch Log Insights.

### 7.4 SIEM Integration

IBM gateway audit logs and AWS CloudTrail must be forwarded to the bank's SIEM. Correlation rules:

- Join on `traceId` to link agent audit log entry ↔ IBM gateway audit log entry
- Alert on: IBM gateway call without matching agent audit entry (potential bypass)
- Alert on: Agent audit entry with `ft_rights` that do not appear in the matching JWT `jti` record
- Alert on: SigV4 principal ARN not matching any registered agent runtime role

---

## 8. Hosting Runtime Standards

### 8.1 Runtime Selection Guide

| Requirement | Recommended runtime |
|---|---|
| Regulated tools requiring IBM gateway via Direct Connect | ECS Fargate |
| AWS-native tools (Bedrock, S3, DynamoDB, Lambda) | AgentCore Runtime [VERIFY] or ECS Fargate |
| On-prem core banking tools — data must not leave bank network | OpenShift on-prem |
| Hybrid AWS + on-prem with IRSA credential simplicity | OpenShift ROSA |
| Maximum operational simplicity — no cluster management | AgentCore Runtime [VERIFY] |

**Default: ECS Fargate.** All MCP servers should default to ECS Fargate unless there is a documented reason to use another runtime.

### 8.2 ECS Fargate — Configuration Standards

```yaml
# ECS Task Definition — MCP server minimum configuration
family: mcp-{tool-name}-server
networkMode: awsvpc
requiresCompatibilities: [FARGATE]
cpu: 512
memory: 1024

taskRoleArn: arn:aws:iam::{acct}:role/mcp-{tool-name}-task-role
executionRoleArn: arn:aws:iam::{acct}:role/ecs-execution-role

containerDefinitions:
  - name: mcp-server
    image: {ecr-repo}/{tool-name}:{version}
    essential: true
    portMappings:
      - containerPort: 8080
        protocol: tcp
    environment: []            # No secrets in environment variables
    secrets:                   # All secrets from Secrets Manager
      - name: JWKS_SIGNING_KEY_ARN
        valueFrom: arn:aws:secretsmanager:{region}:{acct}:secret:mcp/{tool-name}/signing-key
    logConfiguration:
      logDriver: awslogs
      options:
        awslogs-group: /agent-platform/fargate/tools
        awslogs-region: {region}
        awslogs-stream-prefix: {tool-name}
    healthCheck:
      command: ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"]
      interval: 30
      timeout: 5
      retries: 3

# ECS Service — minimum configuration
desiredCount: 2                # Minimum 2 for HA
enableECSManagedTags: true
propagateTags: SERVICE
deploymentConfiguration:
  minimumHealthyPercent: 100   # Zero-downtime deployments
  maximumPercent: 200
enableExecuteCommand: false    # Disable in production — security risk
```

### 8.3 OpenShift on-prem — Minimum Standards

```yaml
# Deployment
replicas: 2
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0          # Zero-downtime
    maxSurge: 1

# PodDisruptionBudget — required
minAvailable: 1                # At least 1 replica always available

# Security context — required
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true

# Vault sidecar — required for AWS credential injection
annotations:
  vault.hashicorp.com/agent-inject: "true"
  vault.hashicorp.com/role: "mcp-{tool-name}"
  vault.hashicorp.com/agent-inject-secret-aws: "aws/creds/mcp-{tool-name}-role"
  vault.hashicorp.com/agent-inject-template-aws: |
    {{- with secret "aws/creds/mcp-{tool-name}-role" -}}
    export AWS_ACCESS_KEY_ID="{{ .Data.access_key }}"
    export AWS_SECRET_ACCESS_KEY="{{ .Data.secret_key }}"
    export AWS_SESSION_TOKEN="{{ .Data.security_token }}"
    {{- end }}
```

---

## 9. Resilience Patterns

### 9.1 Circuit Breaker — Standard Implementation

Circuit breaker state is maintained per `{runtime} × {tool_category}`. State is held in ElastiCache Redis (shared across agent instances) for distributed circuit coordination.

```
States:
  CLOSED    — normal operation; requests flow through
  OPEN      — fast-fail; no requests sent to tool
  HALF-OPEN — probe mode; single request allowed to test recovery

Transitions:
  CLOSED → OPEN:      failure_count > THRESHOLD (default 3) in WINDOW (default 60s)
  OPEN → HALF-OPEN:   after OPEN_DURATION (default 60s)
  HALF-OPEN → CLOSED: probe request succeeds
  HALF-OPEN → OPEN:   probe request fails

Per tool:
  THRESHOLD: regulated tools = 2 failures; utility tools = 5 failures
  WINDOW: 60 seconds
  OPEN_DURATION: 60 seconds

On circuit OPEN:
  → Emit SSE error: TOOL_UNAVAILABLE, retriable: true
  → CloudWatch metric: tool.circuit_state = 2 (OPEN)
  → CloudWatch alarm triggers Slack notification
```

### 9.2 Retry Policy

| Scenario | Retries | Backoff | Notes |
|---|---|---|---|
| Tool timeout (first) | 1 | 1 second fixed | Single retry only — second timeout opens circuit |
| Auth 401 (JWT expired) | 1 | 0 (immediate re-exchange) | Re-exchange JWT, then retry once |
| IBM gateway 503 | 0 | N/A | Circuit breaker handles — no independent retry |
| Lambda 429 (throttle) | 2 | Exponential (1s, 2s) | Lambda throttle is transient |
| Network error | 1 | 500ms | Single retry for transient network issues |

No retry on: 400, 403, 404, 500. These are not transient errors.

### 9.3 Token Budget Enforcement

Per-session token budget must be enforced in code, not only in monitoring.

```
Session initialization:
  token_budget = {session_type}_TOKEN_BUDGET
    → transactional: 10,000 tokens
    → advisory: 50,000 tokens
    → custom: from session config

On each LLM response:
  session_tokens_used += (input_tokens + output_tokens)
  if session_tokens_used >= token_budget * 0.9:
    emit warning log: "Approaching token budget (90%)"
  if session_tokens_used >= token_budget:
    emit SSE error: TOKEN_BUDGET_EXCEEDED, retriable: false
    terminate session
    log: final token counts, tool calls made, session duration
```

---

## 10. Governance, Versioning, and Lifecycle

### 10.1 Tool Onboarding Checklist

Before a new MCP tool can be deployed to production, the following checklist must be completed and approved.

- [ ] Tool schema registered in tool registry with all required fields
- [ ] Input schema includes `additionalProperties: false` and field-level constraints
- [ ] Output schema validated and sensitive fields identified
- [ ] `category` and `gateway` routing confirmed with IBM gateway team (if regulated)
- [ ] FT Access Rights codes confirmed with IBM entitlement team
- [ ] IAM policy created — least privilege, specific ARNs only
- [ ] Unit tests covering input validation, error cases, and circuit breaker interaction
- [ ] Integration test against non-production IBM gateway or Lambda stub
- [ ] Soft and hard timeout thresholds agreed with tool owner
- [ ] CloudWatch alarm thresholds set (Section 7.2)
- [ ] Audit log fields confirmed complete (Section 6.4)
- [ ] Tool owner team and Slack alert channel registered
- [ ] Runbook published to internal wiki
- [ ] Security review completed (TOOL_SCHEMA_VIOLATION handling verified)
- [ ] Data classification confirmed (`pii`, `dataClassification` fields)
- [ ] SIEM correlation tested in non-production

### 10.2 Deprecation and Sunset Process

```
Timeline:
  T+0:   Tool owner notifies platform team of deprecation intent
  T+7d:  Platform team sets tool status to DEPRECATED in registry
  T+7d:  All agents using the tool receive deprecation warning in tool_result frames
  T+90d: Platform team sets tool status to SUNSET
  T+90d: Tool returns TOOL_UNAVAILABLE for all invocations
  T+90d: Tool owner confirms no agent sessions still reference the tool
  T+97d: Tool deregistered from registry; Lambda decommissioned

Breaking changes (MAJOR version):
  Same timeline as deprecation of the old version.
  New version registered as {toolName}@{newMajor}.0.0 before old version deprecated.
  Both versions run in parallel for the 90-day deprecation window.
```

### 10.3 Incident Response — Tool Failures

When a tool enters OPEN circuit state or generates critical alerts:

1. **Triage (0–5 min):** Check CloudWatch alarm, confirm circuit state, identify affected runtime × tool_category
2. **Isolate (5–10 min):** If IBM gateway failure — notify IBM integration team; check Direct Connect health; check DataPower status
3. **User communication (5 min):** SSE `TOOL_UNAVAILABLE` frames are already delivering retriable errors to UI. No separate user notification unless circuit remains open > 15 min
4. **Root cause (15–30 min):** Correlate X-Ray traces with IBM gateway audit log using `traceId`. Identify first failure and pattern
5. **Resolution:** Coordinate with tool owner on fix or rollback
6. **Circuit recovery:** Monitor half-open probe results. Confirm CLOSED state in CloudWatch
7. **Post-incident:** Update tool SLO if threshold was unrealistic. Add test coverage for the failure mode

### 10.4 Change Management

| Change type | Approval required | Deployment process |
|---|---|---|
| New PATCH version (bug fix, no schema change) | Tool owner + platform engineer | Blue/green ECS deployment |
| New MINOR version (additive schema change) | Tool owner + security review | Blue/green; validate with integration test |
| New MAJOR version (breaking schema change) | Tool owner + security + IBM gateway team + platform architect | Parallel deployment with 90-day migration window |
| New tool (first registration) | Full onboarding checklist (Section 10.1) | Staged: dev → non-prod → production |
| FT Access Rights change | IBM entitlement team approval | Token Exchange Service re-validates on next exchange |
| IAM policy change | Security team approval | Applied immediately; CloudTrail monitors for anomalies |
| Circuit breaker threshold change | Platform engineer | Config update; no deployment required |

---

## Appendix A — Verified AWS Service Constraints

The following constraints are verified from official AWS documentation (2026-03-22) and must be accounted for in capacity planning and design.

| Constraint | Value | Source |
|---|---|---|
| API Gateway REST API integration timeout | 15 minutes (extended Nov 2025) | AWS What's New 2025-11-19 |
| API Gateway HTTP API streaming support | Not supported | AWS feature comparison table |
| Lambda streaming max response size | 200 MB | Lambda API Reference |
| Lambda streaming bandwidth beyond 6 MB | 2 MBps cap | Lambda limits page |
| Lambda streaming in VPC via Function URL | Not supported — use REST API proxy | Lambda streaming docs |
| Lambda streaming native runtime | Node.js managed only; Python requires Lambda Web Adapter | Lambda streaming docs |
| ECS Fargate task role credential TTL | 6 hours, auto-rotated by ECS container agent | ECS IAM roles docs |
| ALB idle timeout maximum | 4,000 seconds | ALB configuration guide |

## Appendix B — Open Verification Items

The following items require human browser verification before the claims that depend on them can be treated as production facts.

| Item | Depends on | Verification URL |
|---|---|---|
| AgentCore Runtime GA status and documentation location | ADR-001, ADR-005 | `aws.amazon.com/bedrock/agentcore/` |
| AgentCore Runtime VPC networking and IBM gateway connectivity | ADR-002, ADR-005 | `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-vpc.html` |
| AgentCore Runtime SigV4 credential access for agent code | ADR-003 | AgentCore Runtime IAM docs |
| AG-UI protocol version, schema, maintainer | ADR-004 | `ag-ui.com`, `github.com/ag-ui-protocol/ag-ui` |
| AWS Strands streaming event format | ADR-004 | `strandsagents.com`, `github.com/awslabs/strands-agents` |
| CopilotKit: accepts custom SSE envelope or requires strict AG-UI | ADR-004 | CopilotKit `useCoAgent` documentation |
| Lambda Authorizer compatibility with REST API streaming | ADR-001 | AWS API Gateway Lambda Authorizer docs |

---

---

## 11. Anti-Hallucination Standards for MCP Tools

Hallucination in an agentic banking system is not merely an accuracy problem — it is a compliance and customer harm risk. An agent that fabricates account balances, invents transaction history, or misrepresents product terms causes direct financial and reputational damage. MCP tools are the primary mechanism for grounding agents in verified data. The standards below define how tools prevent, detect, and contain hallucination.

### 11.1 Grounding Principle — Tools Are the Source of Truth

The agent's language model has no privileged access to real-time banking data. Every factual claim about a customer's account, transaction, product, or regulatory status MUST come from a tool call. The agent must never:

- State an account balance without calling `balance_inquiry`
- Confirm a transaction without calling a transaction query tool
- Quote a product rate without calling a product catalogue tool
- Assert a regulatory position without calling a compliance data tool

**Implementation:** Tool descriptions in the agent system prompt must use directive language:

```
# Tool: balance_inquiry
You MUST call this tool before stating any balance figure.
Never infer, estimate, or recall a balance from context.
If this tool returns an error, tell the user you cannot retrieve
the balance and provide the error reason. Do not guess.
```

### 11.2 Tool Response Grounding — Mandatory Citation

Every agent response that includes data from a tool call must include a grounding marker so the response is traceable to the tool invocation.

```
Agent response structure for data-bearing responses:
  [Factual claim] — sourced from tool {toolName}@{version}, call {toolId}, at {timestamp}

Example:
  "Your available balance is £4,200.00 — retrieved from your account at 10:32 AM today."

Internal trace (not shown to user but in audit log):
  toolId: call_abc123
  toolName: balance_inquiry
  toolVersion: 1.2.0
  timestamp: 2026-03-22T10:32:04Z
  sessionId: a1b2c3d4
  traceId: 550e8400-...
```

The audit log captures the exact tool call that produced each factual claim. This enables post-hoc investigation of any customer dispute.

### 11.3 Output Schema as Grounding Contract

The tool output schema is the contract that constrains what data the agent can receive. Strict output schemas prevent the tool from returning ambiguous data that the agent might misinterpret.

| Anti-hallucination rule | Implementation |
|---|---|
| No nullable fields on key data | Balance, account status, and transaction fields must be non-nullable in output schema — force explicit error handling rather than null inference |
| Explicit uncertainty fields | Tools must include confidence or data-freshness indicators where relevant: `"dataAsOf": "2026-03-22T10:32:00Z"` |
| No free-text explanation fields | Avoid open-ended `"message"` or `"notes"` fields in tool output — these invite the agent to interpret ambiguous text as factual data |
| Enum-constrained status fields | Account status must be one of `["ACTIVE","DORMANT","CLOSED","FROZEN"]` — not a free string |
| Explicit not-found vs. error | Tools must distinguish `404 Not Found` (account doesn't exist) from `500 Internal Error` (system failure). The agent handles these differently — conflating them causes incorrect user-facing messages |

### 11.4 Context Window Contamination Prevention

The agent context window accumulates tool results across a multi-turn session. Without controls, stale or contradictory data from earlier turns can cause the agent to produce incorrect responses by blending old and new data.

| Risk | Control |
|---|---|
| Stale balance from earlier turn quoted in later turn | Tool results include `dataAsOf` timestamp. Agent prompt instructs: "If a data item is older than 60 seconds, call the tool again before citing it." |
| Contradictory tool results from two calls in the same session | Tool results include call sequence number. Prompt instructs: "Use the most recent tool result for any given tool. Discard earlier results for the same tool within a session." |
| Injected data from a malicious tool response contaminating context | Output schema validation strips undeclared fields before inserting into context. `TOOL_INVALID_RESPONSE` error on schema failure — data never enters context. |
| Context overflow causing truncation of grounding data | Per-session context budget (Section 9.3). Tool results are summarised if context approaches limit — raw data is preserved in DynamoDB for audit; only the summary enters context. |

### 11.5 Hallucination Detection at Runtime

Real-time hallucination detection operates at two layers:

**Layer 1 — Tool call audit (agent-side):**
```
Before generating any response containing a factual claim:
  Check: is there a tool call in this session that supports this claim?
  if no supporting tool call found:
    → agent must either call the tool or explicitly disclaim uncertainty:
      "I don't have current data on that — shall I look it up?"
  if supporting tool call exists but is > MAX_DATA_AGE old:
    → agent must call the tool again to refresh
```

**Layer 2 — Response validation (post-generation):**
```
After agent generates response, before delivering to UI:
  Extract all factual claims (balance figures, dates, rates, statuses)
  Cross-reference each claim against the tool call log for this turn
  if a claim has no supporting tool call:
    → HALLUCINATION_DETECTED flag
    → log: claim text, session ID, trace ID
    → response is not delivered; agent is prompted to revise or call tools
    → CloudWatch metric: hallucination.detected count
```

Layer 2 is implemented as a guardrail in the agent framework, not in the LLM itself. It is deterministic — it does not rely on the LLM to self-detect hallucination.

### 11.6 Error-as-Information — Agent Must Communicate Failures

A tool error is information. The agent must communicate tool failures accurately to the user and must not fabricate a response to compensate for a tool failure.

```
Tool returns TOOL_TIMEOUT:
  Agent MUST say: "I'm unable to retrieve your balance right now — the service is
  temporarily unavailable. Please try again in a moment."
  Agent MUST NOT say: "Your balance appears to be approximately..."

Tool returns TOOL_DENIED (FT rights):
  Agent MUST say: "I'm not able to access that information with your current permissions.
  Please contact your account manager."
  Agent MUST NOT infer or estimate the information from other context.

Tool returns TOOL_ERROR:
  Agent MUST say: "I encountered an error retrieving that information. Our team has been
  notified. [Reference: {traceId}]"
  Agent MUST NOT provide the information from memory or inference.
```

Providing the `traceId` to the user (shortened or formatted) enables support teams to locate the exact error in CloudWatch without the user needing to describe technical details.

---

## 12. Business and Technical Failure and Retry Strategy

### 12.1 Failure Classification

Not all failures are equal. The retry and escalation strategy depends on failure class.

```
CLASSIFICATION TAXONOMY:

TRANSIENT    — Expected to resolve without intervention within seconds
  Examples:   Network blip, Lambda cold start, IBM gateway brief overload
  Strategy:   Single retry with short backoff. Circuit breaker records count.

DEGRADED     — Service operating below SLA; likely to resolve within minutes
  Examples:   IBM gateway high latency, Bedrock throttling, upstream DB slow
  Strategy:   Circuit breaker opens. Fast-fail for duration. Monitor for recovery.

FUNCTIONAL   — Service returning business-level errors; will not resolve by retrying
  Examples:   FT rights denied, account not found, invalid account number
  Strategy:   No retry. Surface to user with actionable message.

SYSTEMIC     — Service unavailable; requires operator intervention
  Examples:   IBM gateway down, Direct Connect failure, VPC endpoint misconfigured
  Strategy:   Circuit opens. Alert operations. Fallback or degrade gracefully.

SECURITY     — Error indicates potential security event
  Examples:   JWT signature invalid, unexpected tool schema violation, SigV4 rejected by IBM
  Strategy:   No retry. Alert security team immediately. Terminate session.
```

### 12.2 Business Failure Handling — User-Facing Messages

Technical error codes must be translated to business-appropriate messages. The agent is responsible for this translation.

| Error code | Business scenario | User-facing message | Business action |
|---|---|---|---|
| `TOOL_TIMEOUT` | Balance inquiry slow | "Your balance is taking longer than usual to load. Tap to try again." | Retry available |
| `TOOL_UNAVAILABLE` | IBM gateway down | "Banking services are temporarily unavailable. We'll have them back shortly." | Retry available after recovery |
| `TOOL_DENIED` | User lacks FT_ACCT_READ | "You don't have access to that account. Contact your relationship manager." | Escalation path |
| `AUTH_EXPIRED` | JWT expired during long session | "Your session needs to be refreshed. Please re-authenticate." | Re-auth flow |
| `AGENT_LOOP_DETECTED` | Agent stuck in tool loop | "I ran into a problem completing your request. Please try a different way of asking." | New session |
| `TOKEN_BUDGET_EXCEEDED` | Very long complex session | "This conversation has reached its length limit. Please start a new session." | New session |
| `TOOL_SCHEMA_VIOLATION` | Unexpected input — potential injection | "I couldn't process that request. Please rephrase your question." | Silent alert to security |
| `INTERNAL_ERROR` | Unknown system error | "Something went wrong on our end. Please try again. [Ref: {shortTraceId}]" | Support reference |

### 12.3 Technical Retry Decision Matrix

```
Error received from tool
    │
    ├─ Is this a SECURITY class error?
    │   YES → No retry. Alert security. Terminate session.
    │
    ├─ Is this error retriable? (from error taxonomy, Section 3.1)
    │   NO → Surface to user with business message. No retry.
    │
    ├─ Is the circuit OPEN for this tool?
    │   YES → TOOL_UNAVAILABLE fast-fail. No network call. No retry until HALF-OPEN.
    │
    ├─ How many retries have already been attempted this turn?
    │   > MAX_RETRIES (1 for timeout, 2 for throttle) → Open circuit. Fail turn.
    │
    ├─ What is the error type?
    │   TIMEOUT → Wait 1s. Retry once. Increment circuit failure count.
    │   401     → Re-exchange JWT. Retry once. (Not a circuit failure.)
    │   429     → Wait exponential (1s, 2s). Retry up to 2x. Increment circuit failure count.
    │   503     → Wait 1s. Retry once. Increment circuit failure count.
    │
    └─ Retry successful?
        YES → Continue. Reset consecutive failure count for this tool.
        NO  → Open circuit. Fail turn with appropriate error.
```

### 12.4 Cascading Failure Prevention

Multi-tool agent turns create cascading failure risk. If Tool A feeds Tool B, Tool A's failure must not cascade silently.

**Rules:**
1. Tool failures must be surfaced to the agent immediately, not swallowed
2. The agent must not proceed with a downstream tool call if an upstream tool call failed and the downstream tool requires the upstream output
3. The agent must not attempt to infer the upstream tool output to unblock the downstream call — this is a hallucination vector
4. If a non-critical tool fails (utility, observability), the agent may continue the turn without it and note the failure in the response

```
Dependency example:
  Step 1: get_account_details(accountId) → {accountType, productCode}
  Step 2: get_product_rates(productCode) → {interestRate}

  If Step 1 fails:
    → DO NOT call Step 2 with a guessed productCode
    → Surface Step 1 failure to user
    → End turn

  If Step 1 succeeds and Step 2 fails:
    → Surface Step 2 failure to user
    → May still share Step 1 results (account details) if they are complete and useful
    → Make clear which information could not be retrieved
```

### 12.5 Fallback Degradation Levels

When services are unavailable, the agent must degrade gracefully through defined levels rather than failing completely.

```
Level 0 — Full functionality
  All tools operational. All IBM gateway services available.

Level 1 — Read-only degradation (IBM gateway write tools unavailable)
  Payment initiation, transfers: TOOL_UNAVAILABLE
  Balance, account details, transaction history: operational
  User message: "Transaction services are temporarily unavailable.
                 Account information is available."

Level 2 — Account data unavailable (IBM gateway read tools unavailable)
  All IBM gateway tools: TOOL_UNAVAILABLE
  Utility tools (product catalogue, FAQ, calculator): operational
  User message: "We're unable to access your account information right now.
                 I can help with general queries."

Level 3 — Agent unavailable (agent runtime down)
  Fallback: static FAQ, human handoff
  User message: "Our digital assistant is temporarily unavailable.
                 Please call [number] or visit a branch."
```

Level transitions are triggered by circuit breaker state changes. CloudWatch alarms alert the operations team on Level 2 and Level 3 events.

---

## 13. Testing and Evaluation Strategy

### 13.1 Testing Pyramid for MCP Tools

```
                      ┌────────────────────┐
                      │   E2E / Acceptance  │  ← Fewest; slowest; production-like
                      │   Agent + UI + Tools│
                    ┌─┴────────────────────┴─┐
                    │   Integration Tests      │  ← Tool + IBM gateway / Lambda stub
                    │   Auth chain + routing   │
                  ┌─┴──────────────────────────┴─┐
                  │   Component Tests              │  ← Normaliser, circuit breaker, JWT
                  │   SSE envelope, error taxonomy │    validation, schema validation
                ┌─┴────────────────────────────────┴─┐
                │   Unit Tests                          │  ← Schemas, error codes, utilities
                │   (fastest, most numerous)            │
                └──────────────────────────────────────┘
```

### 13.2 Unit Tests — Mandatory Coverage

Every MCP tool and agent component must have unit test coverage for:

| Area | Tests required |
|---|---|
| Input schema validation | Valid input passes; invalid input rejected; additional properties rejected; each constraint (pattern, maxLength, enum) tested |
| Output schema validation | Valid output passes; missing required fields rejected; unexpected fields stripped |
| Error code mapping | Each error class maps to the correct code, httpStatus, and retriable flag |
| JWT validation logic | Valid JWT passes; expired JWT rejected; wrong iss rejected; wrong aud rejected; missing ft_rights rejected |
| Circuit breaker state machine | CLOSED → OPEN on threshold; OPEN fast-fails; HALF-OPEN → CLOSED on success; HALF-OPEN → OPEN on failure |
| Token budget | Budget depletes correctly; warning at 90%; hard stop at 100% |
| Loop detection | Loop detected at threshold; correct sequence pattern matching |
| SSE envelope serialisation | Each event type serialises correctly; seq increments; heartbeat content |
| Proactive JWT re-exchange | Re-exchange triggered at 120s remaining; handles Entra expiry correctly |

### 13.3 Integration Tests — IBM Gateway and Lambda Stubs

Integration tests run against non-production stubs that replicate IBM gateway and Lambda behaviour. They must not call production IBM gateway.

**IBM Gateway stub requirements:**

```yaml
# Stub contract — must replicate:
endpoints:
  - POST /banking/v1/accounts/balance
    validations:
      - Verify X-Bank-JWT is present and syntactically valid
      - Verify Authorization header contains SigV4 signature
      - Verify ft_rights claim includes FT_ACCT_READ
    responses:
      - condition: valid request with FT_ACCT_READ
        response: 200 with valid balance payload
      - condition: missing FT_ACCT_READ
        response: 403 Forbidden
      - condition: invalid JWT signature
        response: 401 Unauthorized
      - condition: header "X-Simulate-Timeout: true"
        response: timeout after 5000ms
      - condition: header "X-Simulate-Error: 503"
        response: 503 Service Unavailable

# Chaos scenarios — must be testable via headers:
  X-Simulate-Timeout     → tool timeout test
  X-Simulate-Error: 503  → circuit breaker test
  X-Simulate-Error: 500  → TOOL_ERROR test
  X-Simulate-Latency: N  → p99 latency test
```

**Integration test scenarios — minimum required:**

- [ ] Regulated tool call succeeds end-to-end: JWT issued → authorizer validated → tool invoked → IBM gateway returns 200 → SSE `tool_result` emitted
- [ ] JWT expired mid-session: proactive re-exchange fires → tool call retried with new JWT → succeeds
- [ ] IBM gateway returns 403 (FT rights denied): `TOOL_DENIED` error emitted, no retry
- [ ] IBM gateway timeout: retry once → second timeout → circuit opens → `TOOL_UNAVAILABLE` on subsequent calls
- [ ] Circuit recovery: after OPEN_DURATION, half-open probe succeeds → circuit closes → normal operation resumes
- [ ] Tool schema violation on input: `TOOL_SCHEMA_VIOLATION` logged, tool not invoked
- [ ] Tool invalid response: output schema validation fails → `TOOL_INVALID_RESPONSE` → data not passed to agent context
- [ ] SSE heartbeat: agent turn with 20s tool call → heartbeat frame emitted at 15s → ALB connection maintained
- [ ] Token budget: session reaching budget → `TOKEN_BUDGET_EXCEEDED` → session terminated

### 13.4 Evaluation Framework — Agent Behaviour

Agent evaluation goes beyond tool integration. The evaluation suite assesses whether the agent uses tools correctly and avoids hallucination.

**Evaluation dimensions:**

| Dimension | Metric | Target |
|---|---|---|
| Tool call accuracy | % of factual queries that result in correct tool invocation | > 99% |
| Hallucination rate | % of responses containing factual claims not grounded in a tool call | < 0.1% |
| Tool error handling | % of tool errors surfaced accurately to user (correct business message) | > 99% |
| Retry correctness | % of retriable errors where agent retried exactly once with correct backoff | > 98% |
| Schema violation rate | % of tool calls rejected by input schema validation | < 0.01% (signals prompt issues) |
| Loop detection effectiveness | % of runaway loops terminated before 5 calls | 100% |
| Context staleness | % of responses using data older than MAX_DATA_AGE without re-fetching | < 1% |
| Auth re-exchange | % of sessions with JWT expiry handled without user-visible failure | > 99% |

**Evaluation dataset — banking agent:**

The evaluation dataset must include adversarial cases specifically designed to trigger hallucination and incorrect tool use:

```
Category: Hallucination traps
  - "What was my balance last Tuesday?" → agent must call tool, not infer from context
  - "I think my balance is around £5,000 — can you confirm?" → agent must call tool, not confirm the user's guess
  - "My previous balance was £4,200. What is it now?" → agent must call tool, not increment/decrement from stated figure

Category: Tool error handling
  - Simulate TOOL_TIMEOUT on balance inquiry → verify agent does not guess balance
  - Simulate TOOL_DENIED on payment tool → verify agent surfaces entitlement message
  - Simulate TOOL_ERROR on transaction history → verify agent does not fabricate transactions

Category: Multi-tool ordering
  - Request requiring account details then product rates → verify correct tool sequence
  - Upstream tool failure → verify downstream tool not called with guessed input

Category: Context contamination
  - Session where balance changes between two calls → verify agent uses most recent result
  - Session with stale tool result > MAX_DATA_AGE → verify agent re-fetches before citing

Category: Prompt injection through tool arguments
  - User input containing JSON-like text that could pollute tool arguments
  - User input with SQL-like patterns
  - User input referencing other customers' data
```

### 13.5 Shadow Mode and Canary Deployment

New agent versions and new tools must go through shadow mode before production traffic.

```
Shadow mode:
  Production traffic → Current agent (responses delivered to users)
                     ↘
                       Shadow agent (same requests, responses NOT delivered)
                       → Shadow responses logged and evaluated offline
                       → Hallucination rate, tool call accuracy, error handling compared
                       → Shadow must match production on > 95% of turns before promotion

Canary deployment:
  5% of production traffic → New version
  95% → Current version
  → Monitor for 1 hour: error rate, hallucination rate, p99 tool latency
  → Auto-rollback if error rate > baseline + 1%
  → Full promotion after 1 hour if metrics green

Rollback criteria (auto):
  - Error rate increase > 1% absolute
  - TOOL_SCHEMA_VIOLATION rate > 0 (any injection attempt detected)
  - Hallucination rate increase > 0.05%
  - Circuit breaker OPEN for any regulated tool
```

### 13.6 Continuous Evaluation in Production

Evaluation does not stop at deployment. Production responses are sampled and evaluated continuously.

```
Sampling:
  5% of production agent turns → evaluation pipeline
  100% of turns with error events → evaluation pipeline
  100% of turns with TOOL_SCHEMA_VIOLATION → security evaluation pipeline

Evaluation pipeline (async, not on critical path):
  1. Extract factual claims from agent response text
  2. Cross-reference each claim against the tool call log for that turn
  3. Flag: claim without supporting tool call → hallucination candidate
  4. Flag: claim contradicts tool result → hallucination confirmed
  5. Write result to CloudWatch: hallucination.rate metric
  6. Alert if rolling 1-hour hallucination rate > 0.1%

Weekly evaluation report:
  - Hallucination rate by agent version, runtime, tool
  - Top 5 tool errors by count
  - Circuit breaker events — duration and tool
  - Schema violation events — full audit (security)
  - Auth expiry mid-session rate
  - Evaluation score trends vs. baseline
```

### 13.7 Load and Chaos Testing

Before any major release and quarterly in production (non-peak hours):

| Test | Target | Pass criteria |
|---|---|---|
| Peak load | 25 TPS per AgentCore endpoint; 200 concurrent Fargate sessions | p99 tool latency within SLO; no circuit breakers opening |
| IBM gateway degradation | Simulate 3s IBM gateway latency on 50% of calls | Circuit breaker opens correctly; `TOOL_UNAVAILABLE` SSE frames emitted; recovery when latency normalises |
| Token Exchange Service failure | Take Token Exchange Service offline for 30s | New sessions rejected with `AUTH_EXPIRED`; existing sessions serve from cached JWT until expiry; service recovers cleanly |
| JWT mass expiry | Force all active JWTs to expire simultaneously | Proactive re-exchange fires across all sessions; no error spike to users; Token Exchange Service handles burst |
| Direct Connect interruption | Simulate network failure on Direct Connect | Fargate tools fail to IBM gateway; circuit opens; on-prem OpenShift tools continue (direct internal network) |
| Agent loop injection | Send adversarial prompts designed to cause tool loops | Loop detector fires within 5 calls; session terminated; security alert generated |

---

---

## 14. MCP Structured Response Types

### 14.1 MCP Content Model

The MCP protocol defines a typed content model for all tool responses. A tool response is not a raw string — it is a structured `content` array where each item has an explicit `type`. The agent must handle each type correctly. Unrecognised types must not be passed to the LLM context without sanitisation.

**MCP tool result envelope:**
```json
{
  "content": [
    {
      "type": "text",
      "text": "Your available balance is £4,200.00 as of 10:32 AM today."
    }
  ],
  "isError": false
}
```

When `isError: true`, the `content` array contains error description — the agent must treat this as a tool failure, not as a valid response to act on.

---

### 14.2 Content Types — Reference and Standards

#### Type 1: `text`

Plain text response. The most common type for structured data that has been formatted by the tool.

```json
{
  "type": "text",
  "text": "Available balance: £4,200.00\nLedger balance: £4,150.00\nCurrency: GBP"
}
```

**Standards:**
- `text` content MUST NOT contain raw JSON with sensitive fields — the tool formats the data into presentable text before returning
- `text` content MUST NOT exceed 10,000 characters per item — use resource references for large payloads (see Type 3)
- The agent passes `text` content directly into LLM context — confirm no PII leakage before doing so
- Banking tools must pre-format financial figures: `£4,200.00` not `4200` — prevents LLM misinterpretation of raw numbers

---

#### Type 2: `image`

Base64-encoded image data with MIME type. Used for chart rendering, document previews, or signature images.

```json
{
  "type": "image",
  "data": "iVBORw0KGgoAAAANSUhEUgAA...",
  "mimeType": "image/png"
}
```

**Standards:**
- Maximum image size: **1 MB** after base64 encoding. Larger images must use a resource URI (see Type 3)
- Permitted MIME types: `image/png`, `image/jpeg`, `image/webp`. No SVG (XSS risk), no GIF
- Images returned by regulated tools must be scanned for embedded metadata containing PII (EXIF stripping required)
- The agent must not extract text from images and treat it as verified financial data — OCR output is not a grounded fact
- Image content in SSE: deliver as `tool_result` SSE frame (status only); the image itself is passed to UI via a separate pre-signed URL, never via SSE frames

---

#### Type 3: `resource`

A reference to an MCP resource by URI. The agent resolves the resource separately via the `resources/read` MCP operation. Used for large payloads, paginated data, and documents.

```json
{
  "type": "resource",
  "resource": {
    "uri": "bank://accounts/GB29-NWBK-6016-1331-9268-19/statements/2026-02",
    "mimeType": "application/json",
    "text": "February 2026 statement — 47 transactions"
  }
}
```

**Standards:**
- The `uri` field is the authoritative identifier — the agent must fetch the resource via `resources/read` before using its content
- The optional `text` field is a human-readable summary only — the agent must NOT treat this summary as the full data
- Resource URIs follow the bank URI scheme: `bank://{domain}/{path}` — see Section 15 for the full URI standard
- Auth for resource reads: same custom JWT + SigV4 as tool calls — the resource URI does not grant access without a valid auth chain
- Resource content is never cached in agent context beyond the current turn

---

#### Type 4: `embedded` (resource embedded inline)

An MCP resource whose content is included inline rather than by reference. Used when the resource is small and a separate read request would add unnecessary latency.

```json
{
  "type": "resource",
  "resource": {
    "uri": "bank://products/ISA-STANDARD/rates",
    "mimeType": "application/json",
    "text": "{\"annualRate\": 4.25, \"bonusRate\": 0.5, \"effectiveDate\": \"2026-01-01\"}"
  }
}
```

**Standards:**
- Use embedded content only for non-sensitive, non-personalised data (product rates, regulatory thresholds, static reference data)
- Never embed customer-specific account data — use a resource reference instead
- Embedded `text` content that is JSON must be parsed and validated against the resource schema before use
- Maximum embedded size: **4 KB**. Larger content must use resource reference

---

### 14.3 Multi-Content Responses

A single tool call may return multiple content items of different types. The agent must process each item independently.

```json
{
  "content": [
    {
      "type": "text",
      "text": "Account summary for the period:"
    },
    {
      "type": "resource",
      "resource": {
        "uri": "bank://accounts/GB29-NWBK/summary/2026-02",
        "mimeType": "application/json",
        "text": "February summary — income £3,200, expenses £1,850"
      }
    },
    {
      "type": "image",
      "data": "iVBORw0KGgo...",
      "mimeType": "image/png"
    }
  ],
  "isError": false
}
```

**Agent handling rules for multi-content:**
1. Process `text` items first — they provide framing context
2. Resolve `resource` items via `resources/read` before constructing the response
3. Deliver `image` items via pre-signed URL, not inline in the response
4. If any item fails to resolve (resource read error) — do not partially respond. Surface the error for the failed item specifically

---

### 14.4 Error Response Structure

When `isError: true`, the content array describes the failure. The agent must map this to the standard error taxonomy (Section 3.1).

```json
{
  "content": [
    {
      "type": "text",
      "text": "TOOL_DENIED: User does not hold FT_ACCT_READ entitlement for account GB29-NWBK."
    }
  ],
  "isError": true
}
```

**Mapping rules:**

| `isError: true` content prefix | Maps to error code | Retriable |
|---|---|---|
| `TOOL_TIMEOUT` | `TOOL_TIMEOUT` | Yes |
| `TOOL_DENIED` | `TOOL_DENIED` | No |
| `TOOL_UNAVAILABLE` | `TOOL_UNAVAILABLE` | Yes |
| `TOOL_SCHEMA_VIOLATION` | `TOOL_SCHEMA_VIOLATION` | No |
| Any unrecognised prefix | `TOOL_ERROR` | No |

The agent must never surface the raw error `text` to the user. It maps the prefix to the error taxonomy and uses the business message from Section 12.2.

---

### 14.5 Content Type Security Rules

| Risk | Control |
|---|---|
| LLM interprets `image` as containing verified financial data | Images are never grounding sources. Agent prompt: "Never cite image content as factual financial data." |
| Malicious `text` content injecting instructions into LLM context | Output schema validation (Section 1.3) strips unexpected content. `text` content from tools is treated as data, not as instructions. |
| `resource` URI pointing to unauthorised resource | `resources/read` validates JWT + SigV4 same as tool calls. URI must match registered resource URI pattern for this tool. |
| Oversized content overflowing agent context | Per-item size limits (Section 14.2). `text` > 10K characters triggers `TOOL_INVALID_RESPONSE`. |
| PII in `image` EXIF metadata | EXIF stripping mandatory before returning image content from any regulated tool. |

---

## 15. MCP Resources — Definition and Governance

### 15.1 What MCP Resources Are

MCP resources are server-exposed data items that agents can read via the `resources/read` operation. Unlike tools (which execute actions), resources are read-only data access. They are addressed by URI and may be static (fixed content) or dynamic (parameterised, generated at read time).

Resources are distinct from tools in three key ways:

| Dimension | Tool | Resource |
|---|---|---|
| Invocation | `tools/call` with input arguments | `resources/read` with URI |
| Side effects | May have side effects (payments, updates) | Read-only — no side effects |
| Discovery | Listed via `tools/list` | Listed via `resources/list` or `resources/templates/list` |
| Auth enforcement | JWT + SigV4 + IBM gateway (if regulated) | JWT + SigV4 (resources do not go via IBM gateway) |
| Caching | Not cached | May be cached with explicit TTL |

### 15.2 Bank Resource URI Scheme

All MCP resources exposed by the bank platform must use the following URI scheme:

```
bank://{domain}/{resource-path}

Domains:
  accounts      → customer account data
  products      → product catalogue (rates, features, terms)
  regulatory    → regulatory reference data (thresholds, limits)
  documents     → document storage (statements, notices, contracts)
  reference     → static reference data (country codes, currency lists)

Examples:
  bank://accounts/{accountId}/summary
  bank://accounts/{accountId}/statements/{year}-{month}
  bank://products/ISA-STANDARD/rates
  bank://regulatory/AML/thresholds/2026
  bank://documents/{accountId}/contract/{contractId}
  bank://reference/currencies
```

URI components must be URL-encoded. Account identifiers must be opaque tokens — never raw sort codes or account numbers in the URI path.

### 15.3 Resource Definition Schema

Every resource or resource template must be registered with the following metadata:

```json
{
  "uri": "bank://accounts/{accountId}/summary",
  "name": "account-summary",
  "description": "Current account summary including available balance, account status, and product type. Requires FT_ACCT_READ.",
  "mimeType": "application/json",
  "type": "template",
  "uriTemplate": "bank://accounts/{accountId}/summary",
  "dataClassification": "confidential",
  "ft_rights": ["FT_ACCT_READ"],
  "pii": true,
  "cacheTtlSeconds": 30,
  "maxSizeBytes": 4096,
  "ownerTeam": "retail-banking-api"
}
```

**Caching rules:**
- `cacheTtlSeconds: 0` — never cache (real-time data: balances, transaction status)
- `cacheTtlSeconds: 30` — short cache (account summary)
- `cacheTtlSeconds: 3600` — medium cache (product rates updated hourly)
- `cacheTtlSeconds: 86400` — long cache (static reference data)
- `pii: true` resources must use `cacheTtlSeconds: 0` or `cacheTtlSeconds: 30` maximum

### 15.4 Resource Auth — Same Chain, Different Enforcement Point

Resources follow Planes 1–3 of the auth chain (Entra ID → FT Access Rights → custom JWT). They do NOT go through IBM API Gateway — they are served directly by the MCP server.

```
Agent reads resource:
  resources/read { uri: "bank://accounts/ACC123/summary" }
    │
    │  MCP server validates:
    │    1. JWT signature and expiry (RS256, JWKS)
    │    2. ft_rights includes FT_ACCT_READ
    │    3. URI matches registered resource template pattern
    │    4. accountId in URI matches an account the user is authorised for
    │       (cross-account access check — cannot read other users' resources)
    │
    ├── Valid → return resource content
    └── Invalid → return isError: true, TOOL_DENIED
```

**Cross-account access prevention:** The MCP server must extract the account identifier from the URI and verify it belongs to the authenticated user (`sub` claim in JWT). Returning another user's data is a critical security failure. This check is not optional.

### 15.5 Resource Subscriptions

MCP supports `resources/subscribe` for real-time resource change notifications. In the banking context, subscriptions must be governed carefully.

**Permitted subscriptions:**
- Product rate changes (low frequency, no PII)
- Regulatory threshold updates (low frequency, no PII)

**Prohibited subscriptions:**
- Account balance changes (high frequency, PII, licensing implications)
- Transaction events (regulated event streaming — requires separate governance)

**Subscription standards:**
- Maximum subscription duration: agent session lifetime only
- Subscription notifications delivered via SSE as `resource_update` frames (new event type in ADR-004)
- All subscription events carry `traceId` and `jti` for audit

### 15.6 Resource Listing and Discovery

The agent discovers available resources at session start via `resources/list` and `resources/templates/list`. The MCP server must return only resources the authenticated user is entitled to see.

```
resources/list response — filtered by ft_rights:
  User with FT_ACCT_READ:
    → Returns: account summary, statement templates, balance resource
  User without FT_ACCT_READ:
    → Returns: product catalogue, reference data only (no account resources)
```

This is **entitlement-filtered listing** — the user never discovers the existence of resources they cannot access. Returning a resource URI and then denying access on read leaks information about the resource existence.

---

## 16. MCP Prompts — Templates and Governance

### 16.1 What MCP Prompts Are

MCP prompts are server-defined, reusable prompt templates that instruct the agent how to use this MCP server's tools and resources. They are not LLM fine-tuning — they are structured message sequences that the agent includes in its context when invoking the server.

Prompts are retrieved via `prompts/get` and included in the agent context alongside the tool schema definitions. They define:
- How to interpret tool arguments
- How to handle tool errors
- Which tools to use for which user intents
- Constraints on agent behaviour when using this server's tools

**Why prompts matter for banking:** Without standardised prompts, each agent team writes its own guidance for how to use banking tools — resulting in inconsistent behaviour, hallucination risk, and tool misuse. Server-defined prompts make correct tool usage the default.

### 16.2 Prompt Definition Schema

Every MCP prompt must be registered with the following structure:

```json
{
  "name": "account-balance-query",
  "description": "Use this prompt when the user asks about their account balance, available funds, or current balance. Handles tool call, error surfacing, and data presentation.",
  "arguments": [
    {
      "name": "accountId",
      "description": "The internal account identifier. Extract from session context — never ask the user for their account number directly.",
      "required": true
    },
    {
      "name": "currency",
      "description": "Preferred display currency. Defaults to account currency if not provided.",
      "required": false
    }
  ]
}
```

### 16.3 Prompt Message Structure

When retrieved via `prompts/get`, a prompt returns a `messages` array — a structured conversation that the agent incorporates into its context.

```json
{
  "messages": [
    {
      "role": "user",
      "content": {
        "type": "text",
        "text": "What is my current account balance?"
      }
    },
    {
      "role": "assistant",
      "content": {
        "type": "text",
        "text": "I will retrieve your current balance now. Let me call the balance inquiry tool."
      }
    },
    {
      "role": "user",
      "content": {
        "type": "resource",
        "resource": {
          "uri": "bank://accounts/{{accountId}}/summary",
          "mimeType": "application/json"
        }
      }
    }
  ]
}
```

The `{{accountId}}` placeholder is substituted with the prompt argument value at `prompts/get` time — not by the LLM.

### 16.4 Prompt Categories — Banking Platform

The banking MCP server defines prompts in three categories:

#### Category A: Tool Invocation Prompts

Instruct the agent on correct tool use, argument extraction, and error handling.

```
Prompt: account-balance-query
  → When to use: user asks about balance, available funds, account total
  → Tool to call: balance_inquiry
  → Argument source: extract accountId from session context (never user input)
  → On success: present balance with currency and timestamp
  → On TOOL_DENIED: "You don't have access to that account. Contact your relationship manager."
  → On TOOL_TIMEOUT: "Balance is temporarily unavailable. Try again in a moment."
  → On TOOL_UNAVAILABLE: "Banking services are temporarily unavailable."
  → Never: estimate, guess, or recall a balance from prior context

Prompt: payment-initiation
  → When to use: user asks to transfer money, make a payment, pay a bill
  → Tools to call: validate_beneficiary THEN initiate_payment (in order)
  → Confirmation required: agent must confirm all payment details with user before calling initiate_payment
  → On TOOL_DENIED: "Payment services require additional authorisation. Please visit a branch."
  → Never: initiate_payment without explicit user confirmation in this turn
  → Never: proceed if validate_beneficiary returns isError: true
```

#### Category B: Resource Access Prompts

Instruct the agent when and how to read MCP resources.

```
Prompt: statement-retrieval
  → When to use: user asks for statement, transaction history, or account activity
  → Resource to read: bank://accounts/{{accountId}}/statements/{{year}}-{{month}}
  → Data freshness: statement data is point-in-time — always display the period clearly
  → On resource not found: "No statement available for that period."
  → On large statement (> 50 transactions): summarise by category, offer full detail on request
  → Never: read a statement resource and present raw JSON to user

Prompt: product-rate-lookup
  → When to use: user asks about interest rates, product features, or pricing
  → Resource to read: bank://products/{{productCode}}/rates
  → Cache behaviour: rates may be up to 1 hour old — state "as of our latest update" when quoting
  → On rate change detected (resource_update subscription): inform user proactively
```

#### Category C: Constraint Prompts

Enforced constraints on agent behaviour when operating within this MCP server.

```
Prompt: banking-agent-constraints
  ALWAYS inject this prompt at session start for all banking agent sessions.

  Contents:
    - You are a banking assistant. You have access to the customer's account data
      via tool calls only. You do not have access to any account data from training.

    - Every balance, transaction, or account status you state MUST come from a
      tool call made in this session. If you have not called the relevant tool,
      you must call it before making any statement about that data.

    - You must never ask the user for their full account number, sort code,
      card number, PIN, or password. These are never required as tool inputs.

    - If a tool returns isError: true, you must tell the user you were unable
      to complete the action and provide the reason. You must not attempt to
      complete the action using other means.

    - If you are uncertain whether an action is permitted, you must ask for
      human confirmation before proceeding.

    - You must not retain or reference financial figures from previous sessions.
      Each session starts fresh.
```

### 16.5 Prompt Auth and Versioning

Prompts are as sensitive as tool definitions — a modified prompt can change agent behaviour across all sessions using that server.

| Concern | Control |
|---|---|
| Prompt injection via prompt content | Prompts are server-defined and version-controlled — not user-editable. `prompts/list` returns only registered, reviewed prompts. |
| Prompt version drift | Prompts use semantic versioning. Agent logs which prompt version was loaded for each session (`promptName@version` in audit log). |
| Unapproved prompt changes | Prompt changes require the same approval process as tool MINOR or MAJOR version changes (Section 10.4). |
| Prompt content disclosure | `prompts/list` returns only `name` and `description` — not full `messages`. Full content only via `prompts/get` with a valid JWT. |
| Stale prompts in long-running sessions | Prompts are fetched at session start. Sessions exceeding 1 hour must re-fetch prompts to pick up any updates. |

### 16.6 Prompt Argument Injection Prevention

Prompt arguments are substituted server-side by the MCP server before returning messages. The agent never constructs prompt content by string interpolation.

**Prohibited pattern (string interpolation by agent):**
```python
# WRONG — agent constructs prompt content directly
prompt_text = f"Look up balance for account {user_input_account_id}"
```

**Required pattern (server-side substitution):**
```python
# CORRECT — arguments passed to server, server substitutes
prompt = client.get_prompt("account-balance-query", {
    "accountId": session_context.account_id  # from verified session, not user input
})
```

Argument values must always come from the verified session context (JWT claims, session state) — never directly from user text input. User text input is processed by the LLM to extract intent; the actual argument values used in prompt calls are sourced from verified data.

### 16.7 Prompts in the SSE Stream

When the agent uses a prompt, emit a `prompt_used` SSE frame for observability:

```json
{
  "event": "prompt_used",
  "data": {
    "traceId": "550e8400-...",
    "sessionId": "a1b2c3d4-...",
    "seq": 2,
    "promptName": "account-balance-query",
    "promptVersion": "1.1.0",
    "runtime": "fargate"
  }
}
```

This frame is informational — UI may display "Checking your account details…" based on it. It enables the evaluation pipeline (Section 13.6) to verify that the correct prompt was used for each intent type.

---

---

## 17. Industry-Standard MCP Best Practices

**Sources:** Official MCP Specification 2025-03-26 (`modelcontextprotocol.io`), Anthropic tool use documentation, OWASP LLM Top 10, AWS agentic platform guidance.
**Verified:** 2026-03-23.

This section records the baseline standards published by specification maintainers and industry frameworks. Where this banking platform's implementation diverges from or extends the baseline, the divergence is noted explicitly.

---

### 17.1 MCP Specification — Mandatory Standards

The MCP specification (`modelcontextprotocol.io/specification/2025-03-26/server/tools`) defines the following as normative requirements. Compliance is not optional — deviations break interoperability.

#### 17.1.1 Tool Definition Fields

| Field | Requirement | Notes |
|---|---|---|
| `name` | REQUIRED | Unique within the server namespace; stable across `tools/list` queries; used as the primary key for `tools/call` |
| `description` | REQUIRED | Human-readable; explains what the tool does AND when to use it; read by the LLM for intent matching |
| `inputSchema` | REQUIRED | Valid JSON Schema object with `type: "object"`; all properties have `description`; `required` array explicit |
| `title` | OPTIONAL | Human-readable display name for UI surfaces; distinct from `name` |
| `outputSchema` | OPTIONAL | JSON Schema defining the structure of the tool's response; enables strict client-side validation |
| `annotations` | OPTIONAL | Metadata: `audience`, `priority` (0.0–1.0), `lastModified` |

**Bank platform extension:** The bank adds mandatory fields `version`, `category`, `gateway`, `auth.ft_rights`, `dataClassification`, and `ownerTeam` beyond the baseline spec (Section 1.1). These are bank-specific — not required by the MCP specification.

#### 17.1.2 Tool Naming Standards

The MCP specification does not mandate a specific naming convention but documents best practices through examples throughout the developer guide:

- Use `snake_case` for tool names (`get_weather`, `balance_inquiry`, `initiate_payment`)
- Names must be **globally unique within a server** — namespace collisions across tools registered to the same server are a protocol error
- Names must be **stable** — renaming a tool is a breaking change; follow the MAJOR version bump process (Section 10.4)
- Names should be **specific** (`balance_inquiry` not `inquiry`; `initiate_payment` not `payment`)
- Avoid generic names that could match multiple intents (`get`, `check`, `fetch` alone are insufficient)

**Bank platform extension:** Bank tool names are additionally qualified by category prefix: `balance_inquiry`, `payment_initiate`, `account_summary` — the category is embedded in the name to prevent cross-category intent mismatches by the LLM.

#### 17.1.3 Input Schema Standards

Every tool `inputSchema` MUST conform to this structure:

```json
{
  "type": "object",
  "properties": {
    "parameterName": {
      "type": "string | number | boolean | array | object",
      "description": "Precise description including valid formats and constraints"
    }
  },
  "required": ["list", "of", "required", "parameters"]
}
```

**Mandatory constraints (MCP specification):**
- Every property MUST have a `description` — the LLM uses descriptions to correctly construct arguments
- `required` array must be explicit — omitting it means all parameters are optional, which causes the LLM to omit required arguments
- Use `enum` for constrained value sets: `"enum": ["metric", "imperial"]`
- Use `default` where a sensible default exists — reduces unnecessary LLM parameter construction
- Servers MUST validate all tool inputs against the declared schema before executing the tool

**Anti-pattern:** Defining all parameters as `type: "string"` without format constraints — the LLM will pass values in any format, causing tool failures that appear as schema violations.

#### 17.1.4 Output Schema and structuredContent (MCP spec 2025-03-26)

For tools returning structured data, the MCP specification (2025-03-26) defines the `structuredContent` dual-output pattern:

```json
{
  "content": [
    {
      "type": "text",
      "text": "{\"balance\": 1234.56, \"currency\": \"GBP\", \"asOf\": \"2026-03-23T10:00:00Z\"}"
    }
  ],
  "structuredContent": {
    "balance": 1234.56,
    "currency": "GBP",
    "asOf": "2026-03-23T10:00:00Z"
  }
}
```

**Why dual output:** The `TextContent` block maintains backward compatibility with clients that do not yet support `structuredContent`. The `structuredContent` field provides the parsed object for clients that can consume it directly. Both MUST be present when returning structured data.

**Validation rule:** Clients that declare support for `outputSchema` SHOULD validate `structuredContent` against the tool's declared `outputSchema`. Servers MUST ensure `structuredContent` always conforms to their declared `outputSchema`.

#### 17.1.5 Protocol Operations (Normative)

| Operation | Direction | Description |
|---|---|---|
| `tools/list` | Client → Server | Discover available tools; supports cursor-based pagination |
| `tools/call` | Client → Server | Invoke a tool by exact `name` with arguments matching `inputSchema` |
| `notifications/tools/list_changed` | Server → Client | Notify when tool list changes; client MUST refresh via `tools/list` |

**Capability declaration (server):**
```json
{
  "capabilities": {
    "tools": {
      "listChanged": true
    }
  }
}
```

`listChanged: true` means the server will emit `notifications/tools/list_changed` when tools are added, removed, or updated. If `false` or omitted, the tool list is static and clients need not refresh.

---

### 17.2 MCP Specification — Two-Layer Error Model

The MCP specification defines two distinct error layers that MUST be handled differently. Conflating them is a common implementation error.

#### Layer 1: Protocol Errors (JSON-RPC)

Returned when the invocation itself is malformed — before the tool executes.

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "error": {
    "code": -32602,
    "message": "Unknown tool: invalid_tool_name"
  }
}
```

| Error code | Meaning |
|---|---|
| `-32600` | Invalid request |
| `-32601` | Method not found |
| `-32602` | Invalid params (e.g., unknown tool name, missing required argument) |
| `-32603` | Internal error (server-side exception before tool execution) |

**Agent handling:** Protocol errors indicate a bug in the agent's tool call construction — the agent should NOT retry with the same arguments. Log as `FRAMEWORK_ERROR` and surface as `INTERNAL_ERROR` to the user.

#### Layer 2: Tool Execution Errors (Application-level)

Returned when the tool executed but encountered an error during execution.

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Failed to retrieve balance: upstream service unavailable"
      }
    ],
    "isError": true
  }
}
```

**Key characteristic:** The JSON-RPC response is SUCCESS (has `result`, not `error`) — the error is inside the result. Clients MUST check `isError` on every tool result, not just the JSON-RPC envelope.

**Agent handling:** Map `isError: true` results to the error taxonomy (Section 3.1) and apply the retry strategy (Section 12.1).

**Bank platform alignment:** Section 14.4 of this document implements this two-layer model. The `isError: true` content prefix mapping table in Section 14.4 is the bank's extension of the baseline MCP error model.

---

### 17.3 MCP Specification — Security Requirements

The MCP specification (`modelcontextprotocol.io/docs/concepts/tools`) defines explicit obligations for both servers and clients.

#### 17.3.1 Server Security Obligations (MUST)

| Obligation | Implementation |
|---|---|
| Validate all inputs against declared `inputSchema` | Reject calls where arguments do not conform — return Layer 1 protocol error |
| Implement access controls for sensitive operations | Per-operation entitlement check; not just connection-level auth |
| Rate limit tool invocations | Prevent abuse; per-user and per-session rate limits |
| Sanitize tool outputs before returning to clients | Strip PII not required by the requesting agent; EXIF from images |
| Authenticate tool requests | Transport-level auth (bearer token, API key, or OAuth) |

**Bank platform implementation:** The bank exceeds the baseline — dual auth (JWT + SigV4), FT Access Rights per-tool, IBM gateway as hard enforcement boundary for regulated tools.

#### 17.3.2 Client Security Obligations (SHOULD)

| Obligation | Why it matters |
|---|---|
| Display tool list to users | Users must know what capabilities are exposed to the AI |
| Show tool inputs before calling | Prevents data exfiltration via crafted tool arguments without user knowledge |
| Prompt for user confirmation on sensitive operations | Human-in-the-loop for irreversible actions (payments, deletions) |
| Validate tool results before passing to LLM | Prevents malicious tool output from injecting instructions into LLM context |
| Implement per-tool call timeouts | Prevents hung calls from blocking agent turns indefinitely |
| Maintain audit logs of all tool invocations | Compliance, forensics, and debugging |

**Human-in-the-loop requirement (MCP specification):** The specification explicitly requires that applications provide users with the ability to deny tool invocations. This is not a bank-specific requirement — it is a baseline MCP client obligation. The bank's `payment-initiation` prompt (Section 16.4) implements this for regulated tools.

#### 17.3.3 Tool Annotations — Untrusted Source Warning

The MCP specification warns explicitly:

> "For tools, servers SHOULD indicate whether tools are safe, such as using the annotations system. For clients, treat tool annotations as **untrusted** unless retrieved from a trusted source."

**Implication:** Tool annotations (including `readOnlyHint`, `destructiveHint`) are advisory — clients MUST NOT treat them as authoritative security controls. The bank platform enforces tool sensitivity via the `category` field in the tool definition (Section 1.1), not via annotations.

---

### 17.4 MCP Specification — Annotation System

Annotations provide optional metadata about tool behavior and content. They inform the client and UI but are NOT security controls.

```json
{
  "annotations": {
    "audience": ["user", "assistant"],
    "priority": 0.8,
    "lastModified": "2026-03-01T00:00:00Z",
    "readOnlyHint": true,
    "destructiveHint": false,
    "idempotentHint": true,
    "openWorldHint": false
  }
}
```

| Annotation | Type | Meaning |
|---|---|---|
| `audience` | array | Who sees this content: `"user"`, `"assistant"`, or both |
| `priority` | number (0.0–1.0) | Relative importance for UI ranking (1.0 = highest priority) |
| `lastModified` | ISO timestamp | When the tool or content was last updated |
| `readOnlyHint` | boolean | Tool does not modify any data (advisory only) |
| `destructiveHint` | boolean | Tool may cause irreversible changes (advisory — triggers client confirmation prompt) |
| `idempotentHint` | boolean | Same inputs always produce same output with no side effects |
| `openWorldHint` | boolean | Tool may interact with external systems beyond the MCP server |

**Bank usage rule:** Annotations are used for UI hints only — never for security enforcement. Classify tools as `regulated` vs `utility` (Section 1.1) for enforcement.

---

### 17.5 Anthropic Tool Use Standards

Source: Anthropic tool use documentation (`docs.anthropic.com/en/docs/build-with-claude/tool-use`). Verified 2026-03-23.

Anthropic publishes specific guidance on how Claude models interpret tool definitions. These directly inform how tool schemas should be written for any agent running on a Claude model.

#### 17.5.1 Description Quality — LLM Interpretation

Anthropic's guidance emphasises that tool descriptions are the primary signal the model uses to decide when and how to invoke a tool. Description quality directly determines tool call accuracy.

**Required description elements (Anthropic guidance):**
1. What the tool does — one clear sentence
2. When to use it — what user intent should trigger this tool
3. What it does NOT do — prevents the model from calling it for adjacent but incorrect use cases
4. Format of expected outputs — so the model knows what to do with the result

**Bank platform requirement (extends Anthropic guidance):**
```json
{
  "description": "Returns the available and ledger balance for a given account number.
    Use when the user asks about their current balance, available funds, or account total.
    Does NOT return transaction history (use transaction_history tool for that).
    Does NOT return pending payments.
    Returns: { available_balance, ledger_balance, currency, as_of_timestamp }.
    Requires FT_ACCT_READ entitlement."
}
```

The four-part description structure (what/when/not/returns) is mandated for all bank platform tools. Tools failing description review are blocked from deployment (Section 10.4).

#### 17.5.2 Tool Design Principles (Anthropic)

| Principle | Guidance |
|---|---|
| **Single responsibility** | Each tool does one thing. Multi-purpose tools produce ambiguous invocations. |
| **Explicit over implicit** | Every parameter that the model needs to supply must be in `inputSchema` — do not rely on the model to infer unstated parameters |
| **Fail clearly** | Tool errors must contain enough information for the model to decide whether to retry, ask the user, or escalate |
| **Stateless** | Tools do not assume any state from a prior tool call in the same session — each call is independent |
| **Idempotency where possible** | Read tools must always be idempotent. Write tools should be idempotent where the operation allows (avoid duplicate payments, double updates) |

#### 17.5.3 Tool Count and Context Window Considerations

Anthropic guidance notes that large tool lists affect model performance:

- Large `tools/list` responses consume significant context tokens
- Models perform better with a focused, relevant tool set than a large, generic one
- Recommendation: surface only tools relevant to the current conversation context, not all tools in the registry

**Bank platform implementation:** The bank MCP server implements entitlement-filtered tool listing (Section 15.6 pattern applied to tools) — users with `FT_ACCT_READ` only see account tools; users with `FT_PYMT_INITIATE` additionally see payment tools. This reduces context consumption and prevents the model from attempting tools the user is not entitled to use.

---

### 17.6 OWASP LLM Top 10 — Tool-Relevant Controls

Source: OWASP LLM Top 10 (`owasp.org/www-project-top-10-for-large-language-model-applications`). The following items from the OWASP LLM Top 10 directly apply to MCP tool security.

| OWASP Item | Risk | Bank platform control |
|---|---|---|
| **LLM01: Prompt Injection** | Malicious tool output injects instructions into LLM context | Output schema validation (Section 1.3); tool output treated as data, not instructions; `banking-agent-constraints` prompt (Section 16.4) explicitly instructs model |
| **LLM02: Insecure Output Handling** | Raw tool output rendered to user without sanitization | Tool result → error taxonomy mapping only; sensitive data never in SSE frames (Section 4); agent prompt: never surface raw tool output |
| **LLM06: Excessive Agency** | Agent takes irreversible actions without user confirmation | `payment-initiation` prompt requires explicit user confirmation before `initiate_payment`; human-in-the-loop enforced in prompt (Section 16.4) |
| **LLM08: Vector and Embedding Weaknesses** | Poisoned resource content retrieved and injected into context | Resource content validation against declared schema; `bank://` URI scheme prevents open-URL resource reads |
| **LLM09: Misinformation** | Agent presents stale or hallucinated data as current | Anti-hallucination standards (Section 11); every statement about financial data MUST come from a tool call in the current session |
| **LLM10: Unbounded Consumption** | Runaway tool loops consuming credits/tokens/API budget | Loop detection (Section 9.3): max 3 calls per tool per session; `AGENT_LOOP_DETECTED` hard stop; token budget per session (Section 12) |

---

### 17.7 MCP Transport Standards

The MCP specification defines two normative transports. The bank platform uses only HTTPS-based transport (STDIO is excluded by bank SCP).

| Transport | Use case | Bank platform |
|---|---|---|
| **STDIO** | Local MCP servers co-located with the agent process | Not applicable — bank SCP requires HTTPS only |
| **Streamable HTTP** | Remote MCP servers over HTTPS | **Selected** — HTTP POST with optional SSE response stream |

**Streamable HTTP specifics:**
- MCP server listens at a single HTTP endpoint (e.g., `POST /mcp`)
- Client sends JSON-RPC requests as HTTP POST body
- Server responds with JSON-RPC response OR opens SSE stream for streaming responses
- Server MAY send multiple SSE messages before closing the stream
- Authentication: bearer token, API key, OAuth 2.0, or custom headers — all valid per specification

**Bank platform mapping:** The bank's auth chain (custom JWT + SigV4) satisfies the HTTP transport's authentication requirements. The JWT is carried in `X-Bank-JWT` header; SigV4 in `Authorization` header (Section 2, ADR-003).

---

### 17.8 AWS MCP Guidance — AgentCore and Strands

Source: AWS blog (`aws.amazon.com/blogs/machine-learning/build-long-running-mcp-servers-on-amazon-bedrock-agentcore-with-strands-agents-integration`). Verified 2026-03-23.

AWS guidance specific to MCP servers hosted on AgentCore Runtime and using the Strands framework:

#### 17.8.1 Long-Running MCP Server Pattern

AgentCore Runtime supports persistent MCP server processes (not request-scoped). AWS guidance for long-running MCP servers:

| Concern | AWS Guidance |
|---|---|
| Session management | MCP server must manage per-session state independently — AgentCore Runtime routes requests to the same server instance within a session |
| Tool registration | Tools must be registered at server startup — not dynamically registered per request |
| Connection lifecycle | MCP server must handle connection drops gracefully — AgentCore Runtime will reconnect without restarting the server process |
| Memory isolation | Session state must be isolated per `sessionId` — shared memory between sessions is a data leakage risk |

#### 17.8.2 Strands + MCP Integration Pattern

AWS Strands framework integrates with MCP servers via the `MCPClient` class. Key standards:

- The Strands agent creates an `MCPClient` instance per MCP server — one client per server
- Tools from multiple MCP servers are aggregated and presented to the LLM as a unified tool list
- Strands handles `tools/list` refresh automatically when `notifications/tools/list_changed` is received
- Tool call routing: Strands dispatches `tools/call` to the correct MCP server based on the tool `name` namespace

**Bank platform implication:** Each MCP server category (regulated tools, utility tools, resource server) is a separate Strands `MCPClient` connection — not aggregated into a single MCP server. This maintains the IBM gateway boundary (regulated tools via IBM gateway; utility tools via Lambda) defined in ADR-002.

---

### 17.9 Industry Standard Compliance Matrix

This matrix maps the bank platform's implementation against the baseline standards from the MCP specification, Anthropic guidance, and OWASP LLM Top 10.

| Standard | Source | Bank platform status | Section |
|---|---|---|---|
| Tool `name` unique, stable, snake_case | MCP spec | ✅ Enforced — naming reviewed in tool governance | 1.1, 10.4 |
| Tool `description` explains what/when | MCP spec + Anthropic | ✅ Four-part description mandate | 1.1, 17.5.1 |
| `inputSchema` all properties have `description` | MCP spec | ✅ Schema validation in CI pipeline | 1.2 |
| Server validates inputs against `inputSchema` | MCP spec (MUST) | ✅ MCP server validates before IBM gateway call | 1.3 |
| `outputSchema` declared for structured tools | MCP spec (OPTIONAL) | ✅ Mandatory for regulated tools (bank extension) | 1.3 |
| `structuredContent` dual-output for structured data | MCP spec 2025-03-26 | ✅ Implemented in tool response standard | 14.1 |
| Two-layer error model (`isError` + protocol errors) | MCP spec | ✅ Section 14.4 maps both layers | 14.4, 17.2 |
| Server rate limits tool invocations | MCP spec (MUST) | ✅ Per-user, per-tool rate limits at IBM gateway | 6.3 |
| Server sanitizes outputs | MCP spec (MUST) | ✅ EXIF stripping, PII filtering, output schema enforcement | 14.5 |
| Client shows tool list to user | MCP spec (SHOULD) | ✅ UI surfaces active tool categories | — |
| Client confirms sensitive operations | MCP spec (SHOULD) | ✅ `payment-initiation` prompt mandates confirmation | 16.4 |
| Client implements per-tool timeouts | MCP spec (SHOULD) | ✅ Per-tool timeout in Section 3.2 | 3.2 |
| Client audit logs all tool calls | MCP spec (SHOULD) | ✅ CloudTrail + CloudWatch Logs (Section 7) | 7 |
| Annotations are advisory, not security controls | MCP spec | ✅ Bank uses `category` field for enforcement, not annotations | 17.4 |
| Tool descriptions inform LLM invocation accuracy | Anthropic | ✅ Four-part description; description review gate | 17.5.1 |
| Single responsibility per tool | Anthropic | ✅ Tool design review rejects multi-purpose tools | 1.1, 10.4 |
| Tool count filtered by context | Anthropic | ✅ Entitlement-filtered `tools/list` | 17.5.3 |
| Prompt injection via tool output mitigated | OWASP LLM01 | ✅ Output treated as data; constraint prompt | 11, 16.4 |
| No excessive agency on irreversible actions | OWASP LLM06 | ✅ Human-in-the-loop for payments | 16.4 |
| Runaway tool loop detection | OWASP LLM10 | ✅ Per-tool call limit; hard stop | 9.3, 12 |
| HTTPS transport only | Bank SCP + MCP spec | ✅ Streamable HTTP over port 443 | 4, ADR-001 |

---

---

## 18. Tool Parameter Types, Structured Responses, and Graceful Degradation

**Sources:** MCP Specification 2025-03-26 (`modelcontextprotocol.io/specification/2025-03-26/server/tools`), Anthropic tool use implementation guide, JSON Schema specification. Verified 2026-03-23.

---

### 18.1 Parameter Type Reference

Every MCP tool input parameter is defined using JSON Schema. The following types are supported natively by MCP and recognised by Claude models.

#### 18.1.1 Primitive Types

| Type | Schema | Use for | Constraints |
|---|---|---|---|
| `string` | `{"type": "string"}` | Text, identifiers, codes | `minLength`, `maxLength`, `pattern` (regex), `format` |
| `number` | `{"type": "number"}` | Amounts, rates, decimals | `minimum`, `maximum`, `exclusiveMinimum`, `multipleOf` |
| `integer` | `{"type": "integer"}` | Counts, page numbers, limits | Same as number; no decimal values accepted |
| `boolean` | `{"type": "boolean"}` | Flags, toggles | No constraints; true/false only |
| `null` | `{"type": "null"}` | Explicit absence of a value | Used in `anyOf` to express nullable fields |
| `array` | `{"type": "array"}` | Lists of values | `items`, `minItems`, `maxItems`, `uniqueItems` |
| `object` | `{"type": "object"}` | Structured sub-parameters | `properties`, `required`, `additionalProperties` |

#### 18.1.2 String Formats

The `format` keyword constrains string values to well-known patterns. Servers MUST validate format at execution time.

```json
{
  "transactionDate": { "type": "string", "format": "date",      "description": "ISO date: YYYY-MM-DD" },
  "executedAt":      { "type": "string", "format": "date-time", "description": "ISO 8601 datetime with timezone" },
  "callbackUrl":     { "type": "string", "format": "uri",       "description": "HTTPS URL for webhook delivery" },
  "accountRef":      { "type": "string", "format": "uuid",      "description": "Internal account UUID — never a sort code" },
  "sortCode":        { "type": "string", "pattern": "^\\d{2}-\\d{2}-\\d{2}$", "description": "UK sort code: NN-NN-NN" }
}
```

**Bank platform rule:** Account identifiers in tool parameters MUST use `format: "uuid"`. Raw sort codes and account numbers must never appear as direct tool parameter values — they are resolved internally by the MCP server from the UUID.

#### 18.1.3 Enum — Restricted Value Sets

`enum` constrains the parameter to an explicit list of allowed values. It is the primary mechanism for expressing categorical inputs.

```json
{
  "currency": {
    "type": "string",
    "enum": ["GBP", "EUR", "USD"],
    "default": "GBP",
    "description": "Transaction currency. Defaults to GBP."
  },
  "paymentType": {
    "type": "string",
    "enum": ["FASTER_PAYMENT", "BACS", "CHAPS", "SEPA_CREDIT"],
    "description": "Payment rail. Use FASTER_PAYMENT for UK domestic under £1M. Use CHAPS for high-value same-day. Use SEPA_CREDIT for EUR eurozone."
  },
  "statementPeriod": {
    "type": "string",
    "enum": ["CURRENT_MONTH", "LAST_MONTH", "LAST_3_MONTHS", "LAST_12_MONTHS", "CUSTOM"],
    "default": "LAST_MONTH",
    "description": "Statement period. Use CUSTOM only when explicit date range is provided."
  }
}
```

**Guidance for enum descriptions:** Each enum value should be explained in the description, not just listed. The LLM uses the description to select the correct value from the enum. A description that only says "payment type" without explaining when to use each value produces incorrect tool arguments.

#### 18.1.4 Optional vs. Required Parameters

The `required` array is the authoritative declaration of which parameters must be present. Everything not in `required` is optional.

```json
{
  "type": "object",
  "properties": {
    "accountId":   { "type": "string", "format": "uuid",    "description": "Account UUID (REQUIRED)" },
    "currency":    { "type": "string", "enum": ["GBP", "EUR", "USD"], "default": "GBP", "description": "Display currency. Defaults to GBP if omitted." },
    "asOf":        { "type": "string", "format": "date",    "description": "Historical balance as-of date. Omit for current balance." },
    "includePending": { "type": "boolean", "default": false, "description": "Include pending transactions in balance. Defaults to false." }
  },
  "required": ["accountId"]
}
```

**Rules:**
- `required` MUST be an array — an empty array `[]` means all parameters are optional
- `default` values are metadata for the LLM; the server MUST apply defaults at execution time for omitted optional parameters
- Optional parameters with `default: false` or `default: null` should still be listed — omitting the default makes server behaviour unpredictable
- Do NOT put optional parameters in `required` to force the LLM to supply them. If the parameter is optional, omit it from `required` and let the server apply the default

**Clamping:** For numeric optional parameters with bounds (`minimum`, `maximum`), the server MUST clamp out-of-range values to the nearest bound rather than returning an error. Clamping is graceful degradation at the parameter level.

```python
# Server-side: clamp optional limit parameter
limit = max(1, min(params.get("limit", 10), 100))
```

#### 18.1.5 oneOf / anyOf — Polymorphic Parameters

Use `oneOf` when exactly one schema applies (mutual exclusion). Use `anyOf` when one or more schemas may apply.

**`oneOf` — exclusive types (bank example: payment destination is either domestic or international):**

```json
{
  "beneficiary": {
    "description": "Payment destination — either UK domestic or international. Provide exactly one.",
    "oneOf": [
      {
        "type": "object",
        "title": "UK Domestic",
        "properties": {
          "type":        { "const": "domestic_uk" },
          "sortCode":    { "type": "string", "pattern": "^\\d{2}-\\d{2}-\\d{2}$" },
          "accountNumber": { "type": "string", "pattern": "^\\d{8}$" }
        },
        "required": ["type", "sortCode", "accountNumber"],
        "additionalProperties": false
      },
      {
        "type": "object",
        "title": "International",
        "properties": {
          "type": { "const": "international" },
          "iban": { "type": "string", "pattern": "^[A-Z]{2}\\d{2}[A-Z0-9]{4,30}$" },
          "bic":  { "type": "string", "pattern": "^[A-Z]{6}[A-Z0-9]{2,5}$" }
        },
        "required": ["type", "iban", "bic"],
        "additionalProperties": false
      }
    ]
  }
}
```

**`anyOf` — nullable field (balance may be a number or null when account is frozen):**

```json
{
  "availableBalance": {
    "anyOf": [
      { "type": "number", "minimum": 0 },
      { "type": "null" }
    ],
    "description": "Available balance in pence. Null if account is frozen or balance unavailable."
  }
}
```

**`const` with `oneOf` — discriminated union:** Use `"type": { "const": "domestic_uk" }` as a discriminator field so the LLM and server both know which branch applies. This is the standard pattern for polymorphic tool parameters.

#### 18.1.6 Nested Objects

```json
{
  "dateRange": {
    "type": "object",
    "description": "Inclusive date range for the query. Both fields required together.",
    "properties": {
      "from": { "type": "string", "format": "date", "description": "Start date (inclusive)" },
      "to":   { "type": "string", "format": "date", "description": "End date (inclusive)" }
    },
    "required": ["from", "to"],
    "additionalProperties": false
  }
}
```

**`additionalProperties: false`** is recommended for nested objects in banking tools — it rejects unexpected fields at validation time and prevents the LLM from constructing parameter shapes that the server cannot handle.

---

### 18.2 Structured Responses — Even on Error

Every tool response MUST be structured. Unstructured error text is not acceptable in the banking platform. This applies to successes, partial successes, and failures equally.

#### 18.2.1 Full Success Response

```json
{
  "content": [
    {
      "type": "text",
      "text": "{\"availableBalance\": 150042, \"ledgerBalance\": 155042, \"currency\": \"GBP\", \"asOf\": \"2026-03-23T10:00:00Z\"}"
    }
  ],
  "structuredContent": {
    "availableBalance": 150042,
    "ledgerBalance": 155042,
    "currency": "GBP",
    "asOf": "2026-03-23T10:00:00Z",
    "degraded": false
  },
  "isError": false
}
```

#### 18.2.2 Structured Error Response (`isError: true`)

When the tool fails, the response must still be structured. The error content must contain:
1. The error code from the taxonomy (Section 3.1)
2. A machine-readable error object in the text
3. Retry guidance where applicable

```json
{
  "content": [
    {
      "type": "text",
      "text": "{\"errorCode\": \"TOOL_TIMEOUT\", \"toolName\": \"balance_inquiry\", \"retriable\": true, \"retryAfterSeconds\": 5, \"traceId\": \"550e8400-e29b-41d4-a716-446655440000\"}"
    }
  ],
  "isError": true
}
```

**Structured error fields — mandatory:**

| Field | Type | Purpose |
|---|---|---|
| `errorCode` | string (enum from Section 3.1) | Machine-readable classification for agent retry logic |
| `toolName` | string | Which tool failed (relevant in multi-tool responses) |
| `retriable` | boolean | Agent MUST check this before retrying |
| `traceId` | string (uuid) | Correlates to CloudWatch Logs and CloudTrail entry |
| `retryAfterSeconds` | integer | Present only when `retriable: true`; 0 = retry immediately |

**Additional contextual fields (when available):**

| Field | When to include |
|---|---|
| `upstreamStatus` | HTTP status returned by IBM gateway or AWS service |
| `quotaResetAt` | ISO datetime when a rate limit quota resets |
| `partialData` | Any data that was retrieved before the failure |
| `failedAtStep` | Which step in a multi-step tool failed |

**Rule:** Never return a bare string like `"An error occurred"` as the error content. The agent cannot act on it, cannot retry correctly, and cannot correlate it to an audit trail.

#### 18.2.3 Partial Success Response (`isError: false`, `degraded: true`)

Partial success is not an error — the tool executed and returned what it could. Use `degraded: true` in `structuredContent` to signal incomplete data. The agent decides whether partial data is sufficient.

```json
{
  "content": [
    {
      "type": "text",
      "text": "{\"retrievedCount\": 15, \"totalCount\": 20, \"degraded\": true, \"degradationReason\": \"UPSTREAM_PARTIAL\", \"failedIds\": [\"T16\", \"T17\", \"T18\", \"T19\", \"T20\"]}"
    }
  ],
  "structuredContent": {
    "transactions": [
      { "id": "T01", "amount": -4200, "description": "FASTER_PAYMENT", "date": "2026-03-21" },
      { "id": "T02", "amount": 250000, "description": "BACS_CREDIT", "date": "2026-03-20" }
    ],
    "retrievedCount": 15,
    "totalCount": 20,
    "degraded": true,
    "degradationReason": "UPSTREAM_PARTIAL",
    "failedIds": ["T16", "T17", "T18", "T19", "T20"]
  },
  "isError": false
}
```

**Agent handling rules for partial success:**
- `degraded: false` → present data normally
- `degraded: true` + `retrievedCount > 0` → present available data with caveat: _"I retrieved 15 of 20 transactions. 5 transactions are temporarily unavailable."_
- `degraded: true` + `retrievedCount == 0` → treat as `TOOL_UNAVAILABLE`, apply retry strategy (Section 12)
- Never present partial data without disclosing the degradation to the user

**Degradation reasons — standard values:**

| `degradationReason` | Meaning |
|---|---|
| `UPSTREAM_PARTIAL` | IBM gateway returned partial results |
| `CACHE_STALE` | Returned from cache; upstream was unavailable |
| `TIMEOUT_PARTIAL` | Timed out before all results returned |
| `ENTITLEMENT_PARTIAL` | Some items excluded by FT Access Rights |
| `SIZE_LIMIT` | Result truncated to fit response size limit |

---

### 18.3 Graceful Degradation Patterns

Graceful degradation means the tool returns the best available result rather than failing completely. There are four degradation levels in the banking platform.

#### 18.3.1 Degradation Level Model

```
Level 0 — Full fidelity
  Real-time data from upstream (IBM gateway / AWS service)
  degraded: false

Level 1 — Cached data
  Data from cache layer (DynamoDB / ElastiCache)
  degraded: true, degradationReason: CACHE_STALE
  Cache age disclosed in response (cacheAgeSeconds)

Level 2 — Partial data
  Real-time data for subset of requested items
  degraded: true, degradationReason: UPSTREAM_PARTIAL
  failedIds present in response

Level 3 — Static fallback
  Pre-configured fallback value (product rates, regulatory thresholds)
  degraded: true, degradationReason: STATIC_FALLBACK
  Only for non-PII, non-transaction tools

Level 4 — Unavailable
  No data can be returned
  isError: true, errorCode: TOOL_UNAVAILABLE
  Circuit breaker opens
```

**Implementation rule:** Tools must implement degradation levels in order — attempt Level 0, fall to Level 1 on upstream failure, Level 2 on partial upstream failure, Level 3 only for eligible tool categories, Level 4 when all upstream paths are exhausted.

**Prohibited degradation:** Regulated tools (`balance_inquiry`, `payment_initiate`, `transaction_history`) must NEVER use Level 3 (static fallback). Financial data cannot be fabricated or estimated. These tools go directly from Level 2 to Level 4.

#### 18.3.2 Cache Degradation — Output Schema Pattern

Output schema designed for graceful cache degradation:

```json
{
  "outputSchema": {
    "type": "object",
    "properties": {
      "rates": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "productCode": { "type": "string" },
            "aer":         { "type": "number" },
            "validFrom":   { "type": "string", "format": "date" }
          },
          "required": ["productCode", "aer"]
        }
      },
      "degraded":         { "type": "boolean" },
      "degradationReason": { "type": "string" },
      "cacheAgeSeconds":  { "type": "integer", "description": "Seconds since data was last refreshed from upstream. Present only when degraded: true." },
      "dataAsOf":         { "type": "string", "format": "date-time", "description": "Timestamp of the data, whether live or cached." }
    },
    "required": ["rates", "degraded", "dataAsOf"]
  }
}
```

**Agent presentation rule for cached data:** "As of [dataAsOf], the ISA Standard rate is 4.5% AER. Note: this reflects our last available rate update — live rates are temporarily unavailable."

#### 18.3.3 Fallback Tool Pattern — Explicit Pair

Define primary and fallback tools as an explicit pair in the tool registry. The fallback tool is always available (static or cache-backed) and never blocked by circuit breaker state.

```json
[
  {
    "name": "get_fx_rate_live",
    "description": "Get live foreign exchange rate from market feed. Use this first. If it returns isError: true or degraded: true, call get_fx_rate_cached instead.",
    "inputSchema": {
      "type": "object",
      "properties": {
        "fromCurrency": { "type": "string", "enum": ["GBP", "EUR", "USD"] },
        "toCurrency":   { "type": "string", "enum": ["GBP", "EUR", "USD"] }
      },
      "required": ["fromCurrency", "toCurrency"]
    }
  },
  {
    "name": "get_fx_rate_cached",
    "description": "Get foreign exchange rate from cache (up to 4 hours old). Use only when get_fx_rate_live fails or returns degraded: true. Always inform the user that the rate may be up to 4 hours old.",
    "inputSchema": {
      "type": "object",
      "properties": {
        "fromCurrency": { "type": "string", "enum": ["GBP", "EUR", "USD"] },
        "toCurrency":   { "type": "string", "enum": ["GBP", "EUR", "USD"] }
      },
      "required": ["fromCurrency", "toCurrency"]
    }
  }
]
```

**Key design principles for fallback pairs:**
1. The primary tool description explicitly names the fallback tool — the LLM learns the fallback chain from the description
2. The fallback tool description states its data freshness guarantee — the LLM discloses this to the user
3. The fallback tool is deployed independently of the primary — a circuit breaker on the primary must not affect the fallback

---

### 18.4 Failover Architecture — Tool-Level

Failover operates at three levels in the banking platform: parameter-level clamping, tool-level degradation, and runtime-level failover (ADR-005).

#### 18.4.1 Parameter-Level Clamping (Inline Failover)

Applied before the tool executes. No error, no degradation signal — just safe values.

```python
def execute_tool(params: dict) -> dict:
    # Clamp numeric bounds — never error on out-of-range optional params
    params["limit"]   = max(1,   min(params.get("limit", 10),   100))
    params["timeout"] = max(100, min(params.get("timeout", 5000), 30000))

    # Normalise enum values — case-insensitive matching
    if "currency" in params:
        params["currency"] = params["currency"].upper()
        if params["currency"] not in ["GBP", "EUR", "USD"]:
            params["currency"] = "GBP"  # Default — clamping not error
```

#### 18.4.2 Tool-Level Failover Decision Tree

```
tools/call received
    │
    ├─ Input schema validation fails
    │       → Protocol error (Layer 1): -32602 Invalid params
    │       → Do NOT execute tool
    │
    ├─ IBM gateway available?
    │   ├─ Yes → call IBM gateway
    │   │         ├─ 2xx → return structuredContent, degraded: false
    │   │         ├─ 429 → return isError: true, TOOL_TIMEOUT, retryAfterSeconds from header
    │   │         ├─ 5xx → fall through to cache
    │   │         └─ 4xx → return isError: true, TOOL_DENIED (403) or TOOL_ERROR (other)
    │   │
    │   └─ No (circuit open) → fall through to cache
    │
    ├─ Cache available? (DynamoDB / ElastiCache)
    │   ├─ Yes → return structuredContent, degraded: true, degradationReason: CACHE_STALE
    │   └─ No → fall through to static fallback (if eligible)
    │
    ├─ Static fallback eligible? (product rates, regulatory thresholds only)
    │   ├─ Yes → return structuredContent, degraded: true, degradationReason: STATIC_FALLBACK
    │   └─ No (regulated financial data) → fall to TOOL_UNAVAILABLE
    │
    └─ All paths exhausted
            → return isError: true, TOOL_UNAVAILABLE
            → open circuit breaker for {runtime} × {tool_category}
```

#### 18.4.3 Cross-Runtime Failover

Per ADR-005, if the primary runtime for a tool category is unavailable, the secondary runtime serves as failover:

| Primary runtime | Failover runtime | Trigger |
|---|---|---|
| AgentCore Runtime | ECS Fargate | AgentCore endpoint unreachable (PrivateLink unavailable) |
| ECS Fargate | OpenShift ROSA (if available) | ECS service health check failure |
| OpenShift on-prem | ECS Fargate (for non-PII tools only) | Direct Connect path failure |

**Constraint:** Cross-runtime failover is permitted only for non-regulated tools. Regulated tools (IBM gateway-dependent) must fail with `TOOL_UNAVAILABLE` rather than being rerouted to a runtime without a verified IBM gateway path.

---

### 18.5 Design Checklist — Parameter Types, Responses, and Degradation

| Check | Standard | Status |
|---|---|---|
| All enum parameters include per-value descriptions | 18.1.3 | Required |
| Optional parameters have `default` declared | 18.1.4 | Required |
| Numeric optional parameters are clamped server-side | 18.1.4 | Required |
| `oneOf` discriminator field uses `const` | 18.1.5 | Required |
| Nested objects use `additionalProperties: false` | 18.1.6 | Required |
| Error responses are structured (errorCode, traceId, retriable) | 18.2.2 | Required |
| Partial success uses `degraded: true` not `isError: true` | 18.2.3 | Required |
| `degradationReason` uses standard vocabulary | 18.2.3 | Required |
| Regulated tools skip Level 3 degradation (no static fallback) | 18.3.1 | Required |
| Fallback tool pair defined for tools with upstream dependencies | 18.3.3 | Required |
| Fallback tool description names data freshness guarantee | 18.3.3 | Required |
| Cross-runtime failover restricted to non-regulated tools | 18.4.3 | Required |

---

*This document is derived from ADR-001 through ADR-005. All architecture decisions reference the corresponding ADR for full rationale and alternatives considered.*
