# ADR-004: SSE Event Envelope Standard for Agent Streaming Output

**Status:** Proposed
**Date:** 2026-03-22
**Topic:** mcp-tools-standards-auth-governance-aws
**Decider:** (set by team)
**Supersedes:** D-003 (error response contract from initial scoping)
**Superseded by:** —

---

## Context

Agent streaming output reaches the UI via SSE (`Content-Type: text/event-stream`). Three agent frameworks are in scope as streaming sources: **AG-UI protocol** (used by CopilotKit), **AWS Strands** (AWS agent framework), and agent output from **OpenShift-hosted** agent services. Each framework emits different native event formats. The SSE envelope standard must define both:

1. The **external contract** between the streaming bridge (Lambda/BFF) and the UI — what the UI sees
2. The **normalisation responsibility** of the streaming bridge — translating framework-native formats to the envelope

Additionally, three agent runtimes (AgentCore, ECS Fargate, OpenShift) are in scope (ADR-005), each with different streaming output APIs.

Bank SCP: HTTPS only, port 443. All events are JSON text over SSE.

---

## Framework Streaming Protocol Reference

### AG-UI Protocol (CopilotKit)

AG-UI is an open protocol for streaming structured agent events to frontend frameworks. CopilotKit implements AG-UI as its primary streaming interface.

AG-UI native event types:
```
RUN_STARTED          — agent turn begins
TEXT_MESSAGE_START   — start of a text message chunk
TEXT_MESSAGE_CONTENT — text token content
TEXT_MESSAGE_END     — end of a text message
TOOL_CALL_START      — agent initiating a tool call
TOOL_CALL_ARGS       — tool call arguments (streamed)
TOOL_CALL_END        — tool call completed
STATE_DELTA          — agent shared state update
RUN_FINISHED         — agent turn complete
ERROR                — error event
```

AG-UI uses `application/json` newline-delimited streaming natively. The SSE bridge must wrap AG-UI events in SSE framing.

[VERIFY] AG-UI protocol version and full event schema — fetch from official AG-UI / CopilotKit documentation before implementing

### AWS Strands Agent Framework

AWS Strands is an AWS-native agent framework. Its streaming output format aligns with Bedrock streaming response conventions.

Strands native streaming events (Bedrock-aligned):
```
contentBlockDelta    — text token chunk
contentBlockStart    — start of a content block
contentBlockStop     — end of a content block
messageStart         — message begins
messageStop          — message ends (with stop reason)
internalServerException / throttlingException / etc. — error events
```

[VERIFY] AWS Strands agent framework streaming event format — fetch from official AWS Strands documentation

### OpenShift-hosted Agent

No framework-specific format assumed. OpenShift agent services emit chunks over HTTP/2 chunked transfer. The normaliser treats these as raw text fragments unless the service implements AG-UI or Strands protocol.

---

## Decision

### Part 1: External SSE Envelope (UI contract — framework-agnostic)

All SSE frames delivered to the UI (Commuda / CopilotKit) MUST conform to this envelope regardless of which agent runtime or framework produced them.

**Response headers:**
```
Content-Type: text/event-stream
Cache-Control: no-cache
X-Accel-Buffering: no
X-Correlation-ID: {traceId}
Transfer-Encoding: chunked
```

**Frame structure:**
```
event: {event_type}
data: {JSON payload}\n\n
```

### Event types and payloads

#### `token` — streamed text chunk
```json
{
  "traceId": "550e8400-e29b-41d4-a716-446655440000",
  "sessionId": "a1b2c3d4-...",
  "seq": 1,
  "content": "Based on your account",
  "runtime": "fargate"
}
```
- `runtime`: `"agentcore"` | `"fargate"` | `"openshift"` — for observability

#### `tool_call` — agent invoking a tool
```json
{
  "traceId": "550e8400-...",
  "sessionId": "a1b2c3d4-...",
  "seq": 4,
  "toolName": "balance_inquiry",
  "toolId": "call_abc123",
  "status": "invoking",
  "gateway": "ibm",
  "runtime": "fargate"
}
```
- `gateway`: `"ibm"` for regulated tools, `"lambda"` for utility tools

#### `tool_result` — tool invocation completed
```json
{
  "traceId": "550e8400-...",
  "sessionId": "a1b2c3d4-...",
  "seq": 5,
  "toolName": "balance_inquiry",
  "toolId": "call_abc123",
  "status": "ok",
  "durationMs": 142,
  "runtime": "fargate"
}
```
- Sensitive tool result data is NEVER in the SSE frame — passed internally to agent only

#### `state_delta` — shared agent state update (AG-UI / CopilotKit)
```json
{
  "traceId": "550e8400-...",
  "sessionId": "a1b2c3d4-...",
  "seq": 6,
  "delta": { "key": "value" },
  "runtime": "fargate"
}
```
- Maps to AG-UI `STATE_DELTA` event — enables CopilotKit shared state sync
- Empty `delta` is valid (state cleared)

#### `done` — agent turn complete
```json
{
  "traceId": "550e8400-...",
  "sessionId": "a1b2c3d4-...",
  "seq": 12,
  "totalTokens": 312,
  "inputTokens": 84,
  "outputTokens": 228,
  "durationMs": 3820,
  "toolCallCount": 1,
  "runtime": "fargate",
  "framework": "strands"
}
```
- `framework`: `"agui"` | `"strands"` | `"custom"` — for observability and cost attribution

#### `error` — failure during streaming
```json
{
  "traceId": "550e8400-...",
  "sessionId": "a1b2c3d4-...",
  "seq": 7,
  "code": "TOOL_TIMEOUT",
  "message": "balance_inquiry did not respond within 10s",
  "toolId": "call_abc123",
  "retriable": true,
  "httpStatus": 504,
  "runtime": "fargate"
}
```

#### `heartbeat` — keep-alive
```json
{
  "traceId": "550e8400-...",
  "sessionId": "a1b2c3d4-...",
  "seq": 3,
  "type": "heartbeat"
}
```
- Every 15s of inactivity — prevents bank SCP idle connection drops

---

### Part 2: Normalisation Map — Framework to Envelope

The streaming bridge (Lambda Path A or BFF Path B) translates framework-native events to the envelope.

#### AG-UI → SSE Envelope

| AG-UI event | SSE envelope event | Notes |
|---|---|---|
| `RUN_STARTED` | _(no SSE frame — internal)_ | Session setup only |
| `TEXT_MESSAGE_CONTENT` | `token` | `content` = AG-UI `delta` |
| `TOOL_CALL_START` | `tool_call` (status: invoking) | `toolName` from AG-UI args |
| `TOOL_CALL_END` | `tool_result` | `status` = ok/error |
| `STATE_DELTA` | `state_delta` | Direct passthrough |
| `RUN_FINISHED` | `done` | Aggregate token counts |
| `ERROR` | `error` | Map AG-UI error to taxonomy code |

#### Strands (Bedrock) → SSE Envelope

| Strands event | SSE envelope event | Notes |
|---|---|---|
| `contentBlockDelta` | `token` | `content` = `delta.text` |
| `contentBlockStart` | _(no SSE frame)_ | Internal marker |
| `messageStop` | `done` | `stopReason` logged internally |
| `internalServerException` | `error` (INTERNAL_ERROR) | |
| `throttlingException` | `error` (TOKEN_BUDGET_EXCEEDED) | `retriable: true` |
| Tool invocations (inline) | `tool_call` / `tool_result` | Strands tool events [VERIFY format] |

#### OpenShift (custom) → SSE Envelope

OpenShift agent services are expected to either:
1. Implement AG-UI protocol natively (preferred) — normalised as AG-UI above
2. Emit raw text chunks — normalised as `token` frames, no tool visibility

---

## Error Taxonomy

| Code | Class | HTTP equiv | Retriable | Meaning |
|---|---|---|---|---|
| `TOOL_TIMEOUT` | Tool | 504 | true | Tool invocation exceeded threshold |
| `TOOL_DENIED` | Auth | 403 | false | FT Access Rights check rejected |
| `TOOL_UNAVAILABLE` | Infra | 503 | true | IBM gateway / Lambda unreachable (circuit open) |
| `TOOL_ERROR` | Tool | 500 | false | Tool returned 5xx |
| `TOOL_INVALID_RESPONSE` | Contract | 502 | false | Tool response did not match schema |
| `AUTH_EXPIRED` | Auth | 401 | true | Custom JWT expired mid-session |
| `AUTH_FORBIDDEN` | Auth | 403 | false | JWT valid but FT rights insufficient |
| `AGENT_LOOP_DETECTED` | Safety | 429 | false | Runaway tool loop — hard stop |
| `TOKEN_BUDGET_EXCEEDED` | Cost | 429 | false | Per-session token budget consumed |
| `SESSION_TIMEOUT` | Session | 408 | false | Agent session idle timeout |
| `STREAM_INTERRUPTED` | Infra | 503 | true | Streaming connection dropped |
| `RUNTIME_UNAVAILABLE` | Infra | 503 | true | AgentCore / Fargate / OpenShift unreachable |
| `FRAMEWORK_ERROR` | Framework | 500 | false | AG-UI or Strands framework-level error |
| `INTERNAL_ERROR` | System | 500 | false | Unclassified — trace ID for support |

`RUNTIME_UNAVAILABLE` is new — covers the case where the streaming bridge cannot reach the agent runtime (e.g., AgentCore endpoint unreachable, OpenShift Direct Connect down).

---

## Sequence Numbering and Gap Detection

```
if (event.seq !== lastSeq + 1):
    record gap in session state
    emit UI indicator: "Response may be incomplete"
    continue rendering — do not halt
    on `done`: if gap recorded, flag response as potentially incomplete
```

Gap detection is informational. Reconnection triggered only on `STREAM_INTERRUPTED` or connection close without `done`.

---

## CopilotKit Integration Notes

CopilotKit consumes AG-UI events natively. Two integration options:

**Option 1: CopilotKit consumes the normalised SSE envelope directly**
- CopilotKit configured with custom `EventSource` parser that maps SSE envelope events to its internal AG-UI event types
- No change to SSE envelope — CopilotKit adapts to it

**Option 2: Streaming bridge emits AG-UI protocol natively for CopilotKit routes**
- Separate API route: `POST /chat/copilotkit` returns AG-UI format directly
- Standard route: `POST /chat` returns SSE envelope
- Adds route complexity but zero CopilotKit integration work

[VERIFY] CopilotKit — confirm whether it accepts custom SSE envelope or requires strict AG-UI protocol format. Check CopilotKit documentation for `useCoAgent` / `useChat` hook streaming source configuration.

---

## Alternatives Considered

### Pass-through native framework format to UI (rejected)
- UI would need to parse three different formats (AG-UI, Strands, custom) depending on which runtime is active
- Runtime changes would break the UI
- No unified error taxonomy possible

### GraphQL subscriptions (rejected)
- Overkill for token streaming; not natively supported by API Gateway Lambda streaming

### Binary framing — protobuf (rejected)
- SSE `data` is text; base64 overhead (~33%); complicates browser `EventSource`

---

## Consequences

### Positive
- UI has a single envelope contract regardless of which of three runtimes or two frameworks produced the output
- AG-UI `STATE_DELTA` support enables CopilotKit shared state sync without custom UI code
- `runtime` and `framework` fields in `done` event enable per-runtime, per-framework cost and latency attribution in CloudWatch
- New `RUNTIME_UNAVAILABLE` error code enables UI-level circuit breaker awareness

### Negative / risks
- Normalisation layer must be kept in sync with AG-UI and Strands protocol changes — a framework version update may change event names or payloads, breaking normalisation silently
- [VERIFY] AG-UI protocol stability — if AG-UI is pre-1.0, breaking changes are possible
- CopilotKit may require AG-UI format strictly — Option 2 (separate routes) may be forced, adding operational complexity
- `state_delta` events carry application state that may be sensitive — must verify no PII in delta payloads before forwarding to UI

### Scorecard gaps addressed
- ✅ Item 5 (Observability): `runtime` + `framework` in every `done` frame; trace correlation across all runtimes
- ✅ Item 10 (Cost): `TOKEN_BUDGET_EXCEEDED` from Strands throttling mapped; `done` token counts per runtime
- ✅ Item 9 (Failover): `RUNTIME_UNAVAILABLE` for runtime-level failures; `STREAM_INTERRUPTED` for bridge-level
- ✅ Item 1 (Auth): `AUTH_EXPIRED` triggers re-exchange regardless of which runtime the session is on

---

## Review notes
- [VERIFY] AG-UI protocol — fetch official AG-UI specification and event schema (CopilotKit docs / AG-UI GitHub)
- [VERIFY] AWS Strands — fetch official streaming event format from AWS documentation
- [VERIFY] CopilotKit `useCoAgent` — does it require strict AG-UI or accept custom SSE?
- [VERIFY] AWS API Gateway HTTP API — confirm custom response headers forwarded unmodified from streaming Lambda
- `X-Accel-Buffering: no` must be verified at every proxy hop — bank network proxy may strip it
