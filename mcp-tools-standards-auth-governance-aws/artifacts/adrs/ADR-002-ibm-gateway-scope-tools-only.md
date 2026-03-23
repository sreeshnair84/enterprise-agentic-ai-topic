# ADR-002: IBM API Gateway Scope — Tools Only, Not Agent Connect Path

**Status:** Accepted
**Date:** 2026-03-22
**Topic:** mcp-tools-standards-auth-governance-aws
**Decider:** (set by team)
**Supersedes:** —
**Superseded by:** —

---

## Context

The bank operates IBM API Gateway (DataPower / API Connect) as its enterprise integration layer for FT Access Rights enforcement. The IBM gateway is tools-only (not on the UI→agent streaming path — see ADR-001). With three MCP hosting runtimes in scope (ADR-005), each runtime has a distinct network topology for reaching the IBM gateway. The tool routing matrix and auth mechanism are runtime-agnostic, but the connectivity path is not.

---

## Decision

**IBM API Gateway handles tool invocations only, from any agent runtime.**

```
Agent Runtime (AgentCore / ECS Fargate / OpenShift)
    │
    ├── Regulated tool call (customer data, payments, core banking)
    │       └──► IBM API Gateway
    │               Auth: Bearer {custom JWT} + SigV4 (see ADR-003 for per-runtime SigV4)
    │               Enforcement: FT Access Rights claim validation
    │               Connectivity: runtime-dependent (see matrix below)
    │
    └── Utility tool call (config, metrics, internal state)
            └──► IAM-scoped Lambda (direct invoke)
                    Auth: SigV4 only
                    Connectivity: Bedrock VPC endpoint / VPC-internal / Direct Connect
```

---

## Tool Routing Decision Matrix (runtime-agnostic)

| Tool category | Routes via | Auth mechanism | Rationale |
|---|---|---|---|
| Customer account data | IBM API Gateway | Custom JWT + SigV4 | FT Access Rights enforcement required |
| Payment / transaction initiation | IBM API Gateway | Custom JWT + SigV4 | Regulated; IBM audit trail required |
| Core banking APIs | IBM API Gateway | Custom JWT + SigV4 | Enterprise integration contract |
| Regulatory reporting | IBM API Gateway | Custom JWT + SigV4 | Regulated output; audit trail required |
| Internal config / feature flags | IAM Lambda (direct) | SigV4 only | No FT entitlement required |
| Observability / metrics | IAM Lambda (direct) | SigV4 only | Infrastructure-level |
| Document retrieval (non-regulated) | IAM Lambda (direct) | SigV4 only | No FT Access Rights required |

---

## Per-Runtime IBM Gateway Connectivity

The tool routing rules are identical across runtimes. The network path to reach the IBM gateway differs.

### Runtime 1: ECS Fargate (AWS VPC)

```
ECS Fargate Task (private subnet, VPC)
    │
    │  Option A: IBM gateway on-prem
    │  └──► AWS Direct Connect ──► Bank private network ──► IBM DataPower
    │
    │  Option B: IBM gateway on AWS (co-hosted)
    └──► VPC PrivateLink or VPC peering ──► IBM API Connect on AWS
```

- SigV4 credentials: ECS task role via metadata endpoint (automatic rotation)
- Recommended: Direct Connect with dedicated IBM gateway connection — lowest latency, highest reliability

### Runtime 2: Amazon Bedrock AgentCore Runtime

```
AgentCore Runtime (Bedrock-managed VPC)
    │
    │  AgentCore runs in a Bedrock-managed network environment
    │  Direct Connect to bank network not available natively [VERIFY]
    │
    │  Option A: AgentCore → Lambda proxy → Direct Connect → IBM gateway
    │    AgentCore invokes a "gateway proxy" Lambda that signs and forwards tool calls
    │    Proxy Lambda sits in bank's VPC with Direct Connect access
    │
    │  Option B: AgentCore → VPC endpoint → bank VPC → Direct Connect → IBM gateway
    │    [VERIFY] AgentCore custom VPC configuration support
```

- **Key constraint:** AgentCore network isolation model must be verified — if it cannot reach bank-private endpoints directly, a proxy Lambda pattern is required
- SigV4 credentials: Bedrock service role [VERIFY credential exposure mechanism to agent code]
- [VERIFY] Whether AgentCore supports custom VPC attachment for private network access

### Runtime 3: OpenShift

```
OpenShift (on-prem deployment)
    │
    │  OpenShift is ON the bank's internal network
    └──► Internal network ──► IBM DataPower/API Connect
         No AWS VPC boundary — direct internal routing
         IBM gateway is a native neighbour on the bank network

OpenShift (ROSA — on AWS)
    │
    │  ROSA cluster in VPC
    └──► Direct Connect ──► Bank private network ──► IBM DataPower
         OR VPC peering if IBM gateway is AWS-hosted
```

- **On-prem OpenShift advantage:** IBM gateway reachability is simplest — no cloud egress. Direct internal network routing.
- SigV4 credentials: IRSA (IAM Roles for Service Accounts) for ROSA; explicit credential injection via Vault for on-prem (see ADR-003)

---

## Connectivity Summary Matrix

| Runtime | IBM gateway on-prem | IBM gateway on AWS | SigV4 source |
|---|---|---|---|
| ECS Fargate | Direct Connect | PrivateLink / VPC peering | ECS task role (auto) |
| AgentCore | Lambda proxy via DC [VERIFY] | [VERIFY] | Bedrock service role [VERIFY] |
| OpenShift on-prem | Direct internal network | Not applicable | Vault-injected credentials |
| OpenShift ROSA | Direct Connect | PrivateLink | IRSA service account |

---

## Circuit Breaker — IBM Gateway Unavailability

Required for all runtimes. IBM gateway is a regulated tool dependency — its unavailability must not cascade to agent session failure.

```
Agent tool call → IBM gateway
    │
    ├── Response within SLA (< 3s) → proceed
    ├── Timeout (> 3s) → retry once (exponential backoff, 1s)
    ├── Second timeout → OPEN circuit for this tool category (60s)
    │     → emit SSE error: TOOL_UNAVAILABLE, retriable: true
    │     → log: circuit_open event with tool_category, runtime, timestamp
    └── Circuit open → fast-fail with TOOL_UNAVAILABLE (no IBM call)
        → Circuit half-open after 60s → single probe call
        → If probe succeeds: CLOSE circuit, resume normal routing
```

Circuit state is maintained per: `{runtime} × {tool_category}`. A circuit open on AgentCore-regulated-tools does not affect Fargate-regulated-tools.

---

## Alternatives Considered (unchanged from v1)

### IBM gateway on UI connect path — rejected
IBM DataPower not designed for SSE/long-lived streaming. Adds IBM failure modes to user-facing path.

### AWS API Gateway for all tools — rejected
No native FT Access Rights enforcement. Duplicates IBM gateway logic. Compliance gap.

### Direct agent-to-microservice — rejected
No centralised auth enforcement, no audit trail, unconstrained blast radius.

---

## Consequences

### Positive
- Tool routing rules are runtime-agnostic — the same IBM gateway policy applies regardless of whether the call originates from Fargate, AgentCore, or OpenShift
- On-prem OpenShift has the simplest IBM gateway connectivity (direct internal network)
- Circuit breaker per runtime × tool-category prevents one runtime's IBM gateway issue from affecting others

### Negative / risks
- AgentCore IBM gateway connectivity is the most uncertain — proxy Lambda pattern adds latency and an additional failure point [VERIFY AgentCore VPC options]
- Three different SigV4 credential mechanisms across runtimes — IBM DataPower must accept all three IAM principal types in its SigV4 verification policy
- On-prem OpenShift credential injection (Vault sync) requires rotation automation — manual rotation is a security risk
- SIEM must correlate IBM gateway audit logs with three different runtime identities (ECS task role ARN, Bedrock role ARN, OpenShift service account)

### Scorecard gaps addressed
- ✅ Item 1 (Auth/AuthZ): FT Access Rights enforced at IBM gateway for all runtimes
- ✅ Item 4 (Tool sandboxing): IBM gateway as hard boundary for regulated tools from any runtime
- ✅ Item 7 (Audit logging): IBM gateway audit log covers all runtimes; SIEM correlation required
- ✅ Item 9 (Failover): circuit breaker per runtime × tool-category

---

## Review notes
- [VERIFY] AgentCore Runtime: VPC attachment / private networking capability
- [VERIFY] AgentCore: mechanism for agent code to obtain SigV4 credentials (is IAM role accessible from agent code?)
- [VERIFY] IBM DataPower: SigV4 verification policy — can it validate signatures from ECS task role, Bedrock role, AND IRSA service account in the same policy?
- On-prem OpenShift Vault sync agent must be deployed before any regulated tool calls from that runtime
