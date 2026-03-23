# ADR-001: UI-to-Agent Streaming Path

**Status:** Proposed — pending AgentCore Runtime documentation verification (see Open Verification Items)
**Date:** 2026-03-22
**Topic:** mcp-tools-standards-auth-governance-aws
**Decider:** (set by team)
**Supersedes:** —
**Superseded by:** —

---

## Context

The UI (Commuda / CopilotKit) must receive streamed agent output in real time — token-by-token responses, tool call lifecycle events, and completion signals. The following constraints apply:

- **Bank SCP:** HTTPS (port 443) only. HTTP blocked.
- **AWS Cognito:** Not whitelisted — Cognito User Pool authorizer on API Gateway is unavailable.
- **AgentCore Gateway:** Not whitelisted — AgentCore Runtime remains available; Gateway component is excluded.
- **Agent runtimes in scope:** Amazon Bedrock AgentCore Runtime, ECS Fargate, OpenShift (ADR-005).
- **Agent frameworks in scope:** AWS Strands, AG-UI / CopilotKit.

AWS API Gateway REST API now supports response streaming with an integration timeout of up to **15 minutes** (GA: November 2025). HTTP API (v2) does not support streaming and is excluded.

AgentCore Runtime natively supports the **AG-UI protocol** for real-time agent-to-UI streaming (GA: March 2026) and MCP as a native communication protocol.

---

## Decision

Two streaming paths are defined. The choice is driven by agent turn duration and runtime.

| Condition | Path |
|---|---|
| Agent turns bounded under 15 minutes — transactional use cases (balance inquiry, single tool call, account lookup) | **Path A** — API Gateway REST API + Lambda InvokeWithResponseStream |
| Agent turns potentially exceed 15 minutes, or OpenShift on-prem runtime — advisory, multi-step Strands workflows | **Path B** — ALB + BFF (ECS Fargate) + SSE |

**Default for initial deployment: Path B.** Banking agent turns involving multiple IBM gateway tool calls frequently approach or exceed 15 minutes. Path B is the more robust default; Path A is reserved for explicitly bounded short-turn flows.

---

## Path A: API Gateway REST API + Lambda Response Streaming

```
UI / Commuda / CopilotKit
    │  HTTPS POST /chat  (port 443)
    │  Authorization: Bearer {custom JWT}
    │  Accept: text/event-stream
    ▼
API Gateway REST API (v1)
    │
    │  Lambda Authorizer — REQUEST type
    │    Extracts Bearer JWT from Authorization header
    │    Fetches JWKS from https://jwks.internal.bank.com/.well-known/jwks.json
    │    Verifies RS256 signature, expiry, iss, aud
    │    Validates ft_rights claims against route policy
    │    Returns IAM Allow + context map:
    │      { sub, ft_rights, session_id, trace_id, runtime }
    │    Deny → 401 before any streaming begins
    │
    ▼
Lambda (InvokeWithResponseStream proxy integration)
    │
    │  Integration URI:
    │  arn:aws:apigateway:{region}:lambda:path/
    │  2021-11-15/functions/{lambda-arn}/response-streaming-invocations
    │
    │  Lambda output format — strict:
    │  [JSON metadata block: statusCode, headers (Content-Type: text/event-stream,
    │   Cache-Control: no-cache, X-Accel-Buffering: no)]
    │  [8 null bytes — mandatory delimiter, within first 16 KB]
    │  [SSE payload stream: event:token\ndata:{...}\n\n ...]
    │
    │  Maximum integration timeout: 15 minutes (extended Nov 2025)
    │
    │  Internal channel to agent runtime (SigV4-signed):
    │
    ├─ AgentCore Runtime ─────────────────────────────────────────────────
    │   POST bedrock-agentcore.{region}.amazonaws.com/runtimes/{id}/invoke
    │   Protocol: AG-UI (native) or MCP
    │   IAM: bedrock-agentcore:InvokeAgentRuntime on runtime ARN
    │   VPC: com.amazonaws.{region}.bedrock-agentcore PrivateLink endpoint
    │   AgentCore Gateway: NOT USED (not whitelisted)
    │   Tool connectivity from Runtime: direct to IBM gateway / Lambda tools
    │
    ├─ ECS Fargate ───────────────────────────────────────────────────────
    │   SQS message + DynamoDB polling, or HTTP/2 POST to Fargate ALB
    │   VPC-internal — no signing required
    │
    └─ OpenShift ROSA ────────────────────────────────────────────────────
        HTTPS POST to OpenShift Route via PrivateLink
        mTLS or JWT bearer for service-to-service auth
    ▼
UI receives SSE stream
```

**Path A is not suitable for:** OpenShift on-prem (Direct Connect latency and 15-min ceiling), multi-step Strands workflows with uncertain duration, or any flow where the agent may call more than 3 sequential IBM gateway tools.

---

## Path B: Application Load Balancer + BFF (ECS Fargate) + SSE

```
UI / Commuda / CopilotKit
    │  HTTPS GET /stream/{sessionId}
    │  Authorization: Bearer {custom JWT}
    │  Accept: text/event-stream
    ▼
Application Load Balancer
    │  HTTPS listener — port 443, ACM certificate
    │  Idle timeout: 300 seconds (configurable up to 4,000 seconds)
    │  Target group: BFF ECS Fargate service
    │  No auth at ALB layer (Cognito not whitelisted)
    ▼
BFF Service — ECS Fargate (Node.js / Python FastAPI)
    │
    │  On connection:
    │    1. Extract JWT from Authorization header
    │    2. Fetch JWKS (cached 5 min TTL)
    │    3. Verify RS256 signature, expiry, iss, aud, ft_rights
    │    4. Reject with HTTP 401 if invalid — no SSE begins
    │    5. Open SSE response: Content-Type: text/event-stream
    │    6. Emit heartbeat every 15 seconds during silent phases
    │       → prevents ALB idle timeout during tool-call wait
    │
    │  SSE connection held open for full agent turn duration
    │
    │  Internal channel to agent runtime (SigV4-signed via ECS task role):
    │
    ├─ AgentCore Runtime ─────────────────────────────────────────────────
    │   POST bedrock-agentcore.{region}.amazonaws.com/runtimes/{id}/invoke
    │   AG-UI protocol (native — no normalisation needed)
    │   IAM: bedrock-agentcore:InvokeAgentRuntime (ECS task role)
    │   PrivateLink: com.amazonaws.{region}.bedrock-agentcore
    │   Streaming max duration: 60 minutes
    │
    ├─ ECS Fargate agent ─────────────────────────────────────────────────
    │   HTTP/2 to agent ECS service (VPC-internal)
    │   Strands framework — normalise to SSE envelope (ADR-004)
    │
    └─ OpenShift on-prem ─────────────────────────────────────────────────
        HTTPS to OpenShift Route via Direct Connect
        No duration ceiling — correct path for on-prem long-horizon agents
    ▼
UI receives SSE stream — no timeout constraint
```

---

## AgentCore Runtime — Constraints and Configuration

AgentCore Gateway is excluded (not whitelisted). AgentCore **Runtime** is available subject to the following:

| Property | Value | Source |
|---|---|---|
| Streaming max duration | 60 minutes | AgentCore service quotas |
| Synchronous request timeout | 15 minutes | AgentCore service quotas |
| Invocations per second per endpoint | 25 TPS (adjustable) | AgentCore service quotas |
| AG-UI protocol support | Native (GA March 2026) | AWS What's New 2026-03 |
| MCP protocol support | Native | AgentCore developer guide |
| VPC PrivateLink endpoint | `com.amazonaws.{region}.bedrock-agentcore` | AgentCore VPC docs |
| VPC mode: min subnets | 2 private subnets, different AZs | AgentCore VPC docs |
| Internet access in VPC mode | None by default — requires NAT Gateway for internet egress | AgentCore VPC docs |

**Without AgentCore Gateway**, the Runtime must connect directly to tools:
- Regulated tools (IBM gateway): via PrivateLink or Direct Connect from Runtime VPC
- Lambda utility tools: via `com.amazonaws.{region}.lambda` VPC endpoint
- AgentCore Identity component can still be used for credential injection to tools (PrivateLink supported for data plane)

---

## API Gateway Authorizer — Cognito Excluded

| Authorizer type | Available | Notes |
|---|---|---|
| Cognito User Pool authorizer | No | Cognito not whitelisted at bank |
| Lambda Authorizer — REQUEST type | Yes | Selected — full request context, JWT validation |
| Lambda Authorizer — TOKEN type | Yes | Bearer token only — less context than REQUEST type |
| IAM auth (AWS_IAM) | Yes | Service-to-service only — not for user-facing endpoint |
| No auth | No | Bank security requirement |

**Selected: Lambda Authorizer (REQUEST type).** Receives full request headers, validates the custom JWT (RS256, JWKS), extracts `ft_rights` claims, returns IAM policy with principal context forwarded to the streaming Lambda via `$context.authorizer.*`.

```json
{
  "principalId": "{entra_sub}",
  "policyDocument": {
    "Version": "2012-10-17",
    "Statement": [{
      "Action": "execute-api:Invoke",
      "Effect": "Allow",
      "Resource": "arn:aws:execute-api:{region}:{account}:{api-id}/*"
    }]
  },
  "context": {
    "sub": "{entra_sub}",
    "ft_rights": "FT_ACCT_READ,FT_PYMT_INITIATE",
    "session_id": "{uuid}",
    "trace_id": "{uuid}",
    "runtime": "agentcore"
  }
}
```

For Path B (ALB + BFF): JWT validation is performed in BFF application code. No ALB authentication integration is used.

---

## SigV4 for Agent Invocation — Confirmed

The streaming Lambda (Path A) and BFF ECS task role (Path B) invoke AgentCore Runtime using SigV4:

```
POST bedrock-agentcore.{region}.amazonaws.com/runtimes/{runtimeId}/invoke

Required IAM on caller role:
  bedrock-agentcore:InvokeAgentRuntime
  Resource: arn:aws:bedrock-agentcore:{region}:{acct}:agent-runtime/{runtimeId}

AWS SDK handles SigV4 signing automatically from ECS task role credentials.
No explicit credential management needed.
```

---

## SSE Normalisation per Runtime

The BFF and streaming Lambda normalise runtime-native formats to the standard SSE envelope (ADR-004):

| Runtime | Native protocol | Normalisation required |
|---|---|---|
| AgentCore Runtime | AG-UI (native) | None — AG-UI maps directly to SSE envelope |
| ECS Fargate (Strands) | Bedrock event stream | Strands `contentBlockDelta` → `token` SSE frame |
| OpenShift (on-prem) | HTTP/2 chunked (custom or AG-UI) | Custom: raw chunk → `token`; AG-UI: direct map |

---

## Alternatives Considered

### HTTP API (v2) as streaming endpoint
Rejected. AWS documentation explicitly lists response streaming as unsupported for HTTP API. The feature comparison table (`http-api-vs-rest.html`) confirms REST API only.

### Lambda Function URLs for streaming
Rejected for VPC context. Lambda Function URLs do not support response streaming when the function is deployed in a VPC. VPC-internal streaming requires the REST API proxy integration (`InvokeWithResponseStream`) or ALB.

### WebSocket API Gateway
Rejected. Agent-to-UI channel is unidirectional (server push). WebSocket adds bidirectional protocol complexity without benefit. Bank network proxies may also block WebSocket upgrade on port 443.

### AgentCore Gateway as routing layer
Rejected. AgentCore Gateway is not whitelisted at the bank. Tool routing proceeds directly from agent runtime to IBM API Gateway (regulated tools) or IAM-scoped Lambda (utility tools) per ADR-002.

---

## Consequences

### Positive
- API Gateway REST API 15-minute timeout (Nov 2025) removes the primary constraint on Path A for transactional flows
- AgentCore Runtime AG-UI native support eliminates normalisation overhead for the most common runtime
- ALB + BFF (Path B) supports unlimited duration — correct for on-prem OpenShift and long-horizon Strands workflows
- Lambda Authorizer (REQUEST type) provides full JWT + FT Access Rights enforcement at the API Gateway layer before any streaming bytes are sent
- SigV4 for InvokeAgentRuntime is native AWS SDK — no credential plumbing required

### Negative / Risks
- REST API streaming requires the 8-null-byte delimiter within the first 16 KB — implementation must be exact; incorrect delimiter produces a 500 with no diagnostic message
- BFF Path B: JWT validation is in application code; there is no infrastructure-level enforcement at the ALB. BFF code must have no bypass path.
- Heartbeat every 15 seconds is mandatory in Path B — omission causes ALB idle timeout mid-stream with no error event delivered to the UI
- AgentCore without Gateway: direct tool connectivity (IBM gateway, Lambda) must be configured per ADR-002 connectivity matrix — no automatic tool discovery
- OpenShift on-prem via Direct Connect: network team must confirm bandwidth allocation and latency budget for streaming workloads

### Scorecard gaps addressed
- ✅ Item 1 (Auth/AuthZ): Lambda Authorizer (REQUEST type) as sole authorizer; Cognito exclusion addressed
- ✅ Item 5 (Observability): SigV4 attribution for InvokeAgentRuntime in CloudTrail; `traceId` in all SSE frames
- ✅ Item 9 (Failover): 15-min REST API timeout handled; Path B ALB for long-duration; heartbeat prevents silent drops
- ✅ Item 10 (Cost): `bedrock-agentcore:InvokeAgentRuntime` scoped to specific runtime ARN; `done` event token counts feed cost attribution

---

## Open Verification Items

The following items must be resolved by human review before this ADR moves from Proposed to Accepted.

| Item | Risk | Action required |
|---|---|---|
| AgentCore Runtime documentation — two independent fetches returned conflicting results (one found detailed docs; one found nothing in Bedrock User Guide) | HIGH — do not build on AgentCore assumptions until confirmed | Human browser: `aws.amazon.com/bedrock/agentcore/` and `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/` |
| AgentCore direct tool connectivity without Gateway — can Runtime reach IBM gateway via PrivateLink/Direct Connect? | HIGH — proxy Lambda may be required if not | Confirm from AgentCore VPC networking docs once main docs are verified |
| Lambda streaming on Python — native streaming is Node.js only. Python requires Lambda Web Adapter or custom runtime | MEDIUM — streaming Lambda in ADR must use Node.js or add Web Adapter | Confirm runtime language choice with development team |
| Lambda Authorizer compatibility with REST API streaming integration | MEDIUM — not documented in retrieved pages | Test in non-production before production deployment |
| ALB idle timeout vs bank SCP TCP timeout policy | MEDIUM — ALB timeout set to 300s; bank proxy may enforce lower | Network team confirmation required |
| REST API streaming 8-null-byte delimiter — exact implementation | LOW (implementation risk) | Integration test required before production |
| AG-UI protocol — existence, version, maintainer | HIGH if AgentCore AG-UI claim is unverified | Human browser: `ag-ui.com`, `github.com/ag-ui-protocol/ag-ui` |
| AWS Strands streaming event format | HIGH — ADR-004 normalisation map depends on this | Human browser: `strandsagents.com`, `github.com/awslabs/strands-agents` |
