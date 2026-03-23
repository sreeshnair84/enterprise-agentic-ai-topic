# ADR-003: End-to-End Auth Chain — Entra ID → FT Access Rights → Custom JWT → SigV4

**Status:** Accepted
**Date:** 2026-03-22
**Topic:** mcp-tools-standards-auth-governance-aws
**Decider:** (set by team)
**Supersedes:** D-002 (pending decision from initial scoping)
**Superseded by:** —

---

## Context

The banking agent system operates across four identity planes. The auth chain design must hold across all three MCP hosting runtimes (ADR-005). Planes 1–3 (Entra ID, FT Access Rights, custom JWT) are runtime-agnostic — they are properties of the user session, not the agent process. Plane 4 (SigV4 process identity) is **runtime-specific** — how the agent process obtains AWS credentials to sign requests differs materially between AgentCore, ECS Fargate, and OpenShift.

---

## Decision: Four-Plane Auth — Runtime-Specific Plane 4

Planes 1–3 are identical regardless of runtime. Plane 4 has three implementations.

```
┌─────────────────────────────────────────────────────────────────────────┐
│ PLANE 1: Human Identity — Microsoft Entra ID (Azure AD)                  │
│  Applies to: ALL runtimes (user identity is session-level, not runtime)  │
│                                                                           │
│  User authenticates → Entra issues:                                       │
│    id_token  : user identity (sub, name, email, groups)                  │
│    access_token : scoped to the agent API audience                        │
│  Token lifetime: 60–90 min (bank policy may tighten to 30 min)           │
│  Validation: OIDC discovery endpoint (login.microsoftonline.com)         │
└───────────────────────────┬─────────────────────────────────────────────┘
                             │ Entra access_token → Token Exchange Service
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ PLANE 2: Entitlement Identity — FT Access Rights (IBM)                   │
│  Applies to: ALL runtimes                                                 │
│                                                                           │
│  Token Exchange Service (ECS Fargate, private subnet):                   │
│    1. Validates Entra access_token (signature + audience)                │
│    2. Calls IBM FT Access Rights API with user sub/groups                │
│    3. Receives entitlement set: {FT_ACCT_READ, FT_PYMT_INITIATE, ...}  │
│    4. Mints custom JWT (Plane 3)                                         │
│                                                                           │
│  FT Access Rights are IBM-managed — NOT stored in Entra                 │
│  Injected at token exchange time, NOT at login time                      │
└───────────────────────────┬─────────────────────────────────────────────┘
                             │ Custom JWT issued
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ PLANE 3: Service Identity — Custom JWT                                    │
│  Applies to: ALL runtimes — the JWT is the universal bearer token        │
│                                                                           │
│  JWT payload:                                                             │
│    sub        : Entra user sub (immutable)                               │
│    iss        : https://token-svc.internal.bank.com                     │
│    aud        : https://agent.internal.bank.com                         │
│    iat / exp  : short TTL — 5–15 min (bank policy)                     │
│    jti        : UUID (replay prevention)                                 │
│    entra_oid  : Entra object ID (audit correlation)                     │
│    ft_rights  : ["FT_ACCT_READ","FT_PYMT_INITIATE", ...]               │
│    ft_scope   : "retail" | "private" | "corporate"                      │
│    session_id : UUID                                                     │
│    runtime    : "agentcore" | "fargate" | "openshift"  ← NEW FIELD     │
│                                                                           │
│  Signing: RS256, private key in AWS Secrets Manager                     │
│  JWKS: https://jwks.internal.bank.com/.well-known/jwks.json (VPC-only) │
│  Used as Bearer on: UI→API GW, API GW→Lambda, Agent→IBM gateway        │
│  Non-refreshable — expired JWT requires full re-exchange                │
└───────────────────────────┬─────────────────────────────────────────────┘
                             │ Process identity — runtime-specific below
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ PLANE 4: Process Identity — SigV4 (IAM)  *** RUNTIME-SPECIFIC ***       │
│                                                                           │
│  ── Runtime A: ECS Fargate ──────────────────────────────────────────── │
│  IAM Task Role: arn:aws:iam::{acct}:role/agent-fargate-task-role        │
│  Credential source: ECS task metadata endpoint (169.254.170.2)          │
│  Rotation: automatic — STS issues temporary credentials, rotated        │
│            before expiry (~every 6h for standard tasks)                  │
│  IAM policy (least privilege):                                           │
│    lambda:InvokeFunction → specific tool Lambda ARNs only               │
│    secretsmanager:GetSecretValue → agent secret ARNs only               │
│    xray:PutTraceSegments, logs:PutLogEvents                             │
│                                                                           │
│  ── Runtime B: Amazon Bedrock AgentCore Runtime ─────────────────────── │
│  IAM Role: Bedrock service role attached to AgentCore execution          │
│    arn:aws:iam::{acct}:role/agent-agentcore-execution-role              │
│  Credential source: [VERIFY] AgentCore credential injection mechanism   │
│  Rotation: [VERIFY] — expected automatic via STS if service role        │
│  IAM policy:                                                             │
│    bedrock:InvokeModel (if model calls needed)                          │
│    lambda:InvokeFunction → specific tool Lambda ARNs only               │
│    secretsmanager:GetSecretValue → agent secret ARNs only               │
│  NOTE: If AgentCore cannot expose credentials to agent code directly,   │
│        a proxy Lambda pattern is required for SigV4-signed tool calls  │
│        (see ADR-002 AgentCore connectivity note)                        │
│                                                                           │
│  ── Runtime C: OpenShift on AWS (ROSA) ──────────────────────────────── │
│  Mechanism: IRSA — IAM Roles for Service Accounts                       │
│  OpenShift ServiceAccount annotated with IAM role ARN:                  │
│    eks.amazonaws.com/role-arn: arn:aws:iam::{acct}:role/agent-rosa-role │
│  OIDC provider: ROSA cluster OIDC endpoint registered in IAM            │
│  Credential source: projected service account token → STS AssumeRole   │
│  Rotation: automatic via STS token projection                           │
│  IAM policy: same as Fargate (tool Lambda ARNs, secrets, xray, logs)   │
│                                                                           │
│  ── Runtime D: OpenShift on-prem (non-ROSA) ──────────────────────────── │
│  Mechanism: Explicit credential injection via HashiCorp Vault           │
│  Vault AWS secrets engine: generates dynamic STS credentials            │
│  Vault agent sidecar: injects credentials into pod at runtime           │
│  Rotation: Vault lease TTL — recommended 1h, auto-renewed by sidecar   │
│  IAM policy: same least-privilege as other runtimes                     │
│  RISK: Vault agent sidecar is an additional failure point — requires    │
│        HA Vault deployment and liveness probe on sidecar                │
│  ALTERNATIVE: Vault AWS auth method with k8s service account token      │
│               → Vault issues short-lived AWS credentials directly       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Dual-Auth on Regulated Tool Calls (IBM Gateway) — All Runtimes

Every regulated tool call to IBM gateway carries both identity planes simultaneously:

```
HTTP Request to IBM API Gateway:
  Authorization: Bearer {custom JWT}   ← Plane 3: user identity + FT rights
  X-Amz-Date: {timestamp}             ← Plane 4: SigV4 signature components
  X-Amz-Security-Token: {session}      ← Plane 4: STS session token
  X-Amz-Content-SHA256: {body-hash}   ← Plane 4: body integrity
  Authorization (overloaded): AWS4-HMAC-SHA256 ...  ← SigV4 replaces Bearer

  RESOLUTION: Use custom header for JWT when SigV4 occupies Authorization:
  X-Bank-JWT: Bearer {custom JWT}     ← JWT moved to custom header
  Authorization: AWS4-HMAC-SHA256 ... ← SigV4 in standard header
```

IBM DataPower policy: extract JWT from `X-Bank-JWT`, verify against JWKS, validate `ft_rights`. Then verify SigV4 in `Authorization` against the expected IAM principal ARN for the runtime. Reject if either fails.

---

## Token Exchange Service — Runtime-Agnostic (all runtimes share one service)

| Property | Requirement |
|---|---|
| Hosting | ECS Fargate, private subnet, multi-AZ ALB |
| Signing key | RS256, AWS Secrets Manager — never env vars |
| Key rotation | Secrets Manager rotation; JWKS publishes current + prior `kid` |
| JWT `runtime` claim | Token Exchange must know which runtime is requesting — passed as a verified parameter, not user-supplied |
| Entra validation | Verify `aud` matches registered app ID |
| FT Rights call | Synchronous, no caching |
| Audit | Every issuance: sub, jti, ft_rights, runtime, timestamp, source IP |
| Rate limiting | Per-user, per-runtime |

---

## Token Expiry Handling Mid-Session

Short JWT TTL (5–15 min) creates a mid-session expiry risk for long agent turns, regardless of runtime.

```
Agent runtime (any) — proactive re-exchange:
  Every tool call:
    if (jwt.exp - now) < 120s:
        call Token Exchange Service with current Entra access_token
        if Entra access_token also expired:
            emit SSE error: AUTH_EXPIRED, retriable: true
            → UI triggers re-authentication flow
        else:
            receive new custom JWT
            continue with new JWT
```

For OpenShift on-prem: the proactive re-exchange call to Token Exchange Service uses the agent's internal service identity (Vault-injected credentials), not the user JWT — the re-exchange is authenticated separately from the JWT being exchanged.

---

## Alternatives Considered (unchanged from v1, additions noted)

### IRSA for on-prem OpenShift (rejected)
IRSA requires an AWS OIDC provider registration — on-prem Kubernetes clusters are not AWS-managed and cannot register with IAM directly without significant federation work. Vault injection is the established pattern for on-prem Kubernetes + AWS SigV4.

### Static IAM access keys for OpenShift (rejected)
Long-lived static keys violate least-privilege — rotation is manual and high-risk. Vault dynamic credentials are strictly superior.

### Single IAM role for all runtimes (rejected)
Prevents per-runtime audit attribution. CloudTrail would show one role for all agent calls — loss of runtime-level blast radius control.

---

## Consequences

### Positive
- Planes 1–3 are identical across runtimes — Token Exchange Service, JWKS endpoint, and JWT validation logic are shared
- Per-runtime IAM roles give fine-grained CloudTrail audit attribution: calls from Fargate are distinguishable from AgentCore or OpenShift
- IRSA for ROSA is AWS-native, zero-operational-overhead credential management
- Vault injection for on-prem OpenShift is the industry-standard pattern for hybrid AWS + on-prem Kubernetes

### Negative / risks
- Four SigV4 credential mechanisms (Fargate task role, AgentCore role, IRSA, Vault) — IBM DataPower must accept all in its SigV4 verification policy
- AgentCore credential exposure is unverified — proxy Lambda may be required, adding latency and operational complexity
- Vault HA is a hard dependency for on-prem OpenShift — Vault downtime = no agent tool calls from on-prem runtime
- `runtime` claim in JWT must be validated server-side — the Token Exchange Service must verify which runtime is actually making the request, not trust a self-asserted claim

### Scorecard gaps addressed
- ✅ Item 1 (Auth/AuthZ): four-plane auth, per-runtime least-privilege IAM
- ✅ Item 2 (Secrets): JWT signing key in Secrets Manager; SigV4 via STS short-lived creds across all runtimes
- ✅ Item 7 (Audit): per-runtime IAM role → per-runtime CloudTrail audit stream
- ✅ Item 3 (Prompt injection): FT rights enforced at IBM gateway regardless of which runtime sent the request

---

## Review notes
- [VERIFY] AgentCore: credential injection mechanism — can agent code access STS credentials from Bedrock execution role?
- [VERIFY] AgentCore: whether proxy Lambda pattern is required for SigV4-signed calls
- ECS Fargate task role STS credential TTL: confirmed 6 hours, auto-rotated by ECS container agent. AWS SDK refreshes automatically. Source: docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html
- IBM DataPower team: confirm SigV4 verification policy can match on role ARN suffix pattern (to cover all three runtime role ARNs without enumerating each)
- Vault team: confirm Vault AWS secrets engine lease TTL and renewal configuration for on-prem OpenShift
