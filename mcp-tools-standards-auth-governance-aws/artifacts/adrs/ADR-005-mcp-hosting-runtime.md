# ADR-005: MCP Server Hosting Runtime — AgentCore vs. ECS Fargate vs. OpenShift

**Status:** Proposed — BLOCKED on AgentCore Runtime documentation conflict (see Review notes)
**Date:** 2026-03-22
**Topic:** mcp-tools-standards-auth-governance-aws
**Decider:** (set by team)
**Supersedes:** D-006 (pending decision from session 2)
**Superseded by:** —

---

## Context

MCP servers must be hosted on one or more of three runtimes: Amazon Bedrock AgentCore Runtime, ECS Fargate, and OpenShift. These are not mutually exclusive — different MCP server categories may be deployed on different runtimes based on their security, latency, and operational requirements.

Key constraints:
- Bank SCP: HTTPS only, all transactions private
- Auth chain: Entra ID → custom JWT → SigV4 (ADR-003)
- IBM gateway: tool invocations only (ADR-002)
- Streaming: AG-UI/CopilotKit + Strands (ADR-004)

**NOTE: Several capabilities of Amazon Bedrock AgentCore Runtime are marked [VERIFY] throughout this ADR. This ADR should not be approved until AWS documentation verification is complete (see Review notes).**

---

## Decision (Proposed — subject to verification)

All three runtimes are viable for different MCP server categories. The decision is not a single choice but a **deployment matrix** based on tool sensitivity, network requirements, and operational model.

### MCP Server Deployment Matrix

| MCP server category | Recommended runtime | Rationale |
|---|---|---|
| AWS-native tool servers (Bedrock, S3, DynamoDB, CloudWatch) | AgentCore Runtime | Native AWS service access; IAM role direct; no VPC hop |
| Regulated banking tool servers (FT-gated, IBM gateway) | ECS Fargate | Private VPC, Direct Connect to IBM gateway; full IAM task role support |
| On-prem / hybrid tool servers (core banking on-prem APIs) | OpenShift on-prem | Direct internal network to core banking; no cloud egress for sensitive data |
| Internal AWS microservice tool servers | ECS Fargate | VPC-native; simple Direct Connect integration |
| Multi-cloud / hybrid tool servers | OpenShift ROSA | AWS + on-prem connectivity via ROSA; IRSA for AWS credentials |

---

## Runtime Profiles

### Runtime A: Amazon Bedrock AgentCore Runtime

**What it is:** A managed AWS service for hosting agent runtimes with built-in Bedrock model integration.

**Strengths:**
- Native integration with Bedrock models (no extra hop for model invocation)
- Managed scaling — no ECS cluster to operate
- IAM service role provides AWS credential access for agent code

**Gaps / risks requiring verification:**
- [VERIFY] Custom VPC networking — can AgentCore connect to bank private network (Direct Connect)?
- [VERIFY] SigV4 credential exposure — can agent code access STS credentials from the execution role?
- [VERIFY] Egress path to IBM API Gateway — is a proxy Lambda required?
- [VERIFY] MCP server protocol support — does AgentCore support hosting MCP servers natively, or only Bedrock agent protocol?
- [VERIFY] Region availability — confirm AgentCore is available in the bank's deployment region

**Suitable for:** AWS-native tools where all dependencies are reachable via AWS service endpoints (VPC endpoints for Bedrock, Lambda, Secrets Manager). NOT recommended for IBM gateway-dependent tools until VPC connectivity is verified.

---

### Runtime B: ECS Fargate

**What it is:** Serverless container runtime on AWS, fully within the bank's VPC.

**Strengths:**
- Full VPC control — private subnets, security groups, Direct Connect
- ECS task role = native SigV4 credential source (automatic STS rotation)
- Proven path to IBM API Gateway via Direct Connect
- Container-native — MCP server packaged as Docker image, standard deployment
- ECS Service Connect for internal service mesh

**Gaps / risks:**
- Requires cluster management (ECS service definitions, capacity providers, scaling policies)
- Cold start for new tasks (mitigated with minimum capacity = 1 per service)
- Cost model: always-on task minimum cost even at zero load

**Suitable for:** All MCP server categories, especially regulated-tool servers requiring IBM gateway access. The **default runtime** for MCP servers without strong reasons to use another.

---

### Runtime C: OpenShift

**What it is:** Kubernetes-based container platform. Two variants in scope:
- OpenShift on-prem (bank's own data centre)
- ROSA (Red Hat OpenShift Service on AWS)

**Strengths (on-prem):**
- Direct internal network access to IBM gateway and on-prem core banking — zero cloud egress for regulated data
- Full control over runtime environment
- Existing bank investment in OpenShift platform

**Strengths (ROSA):**
- AWS-managed OpenShift with native AWS integrations
- IRSA for SigV4 — no Vault dependency
- Direct Connect back to on-prem network

**Gaps / risks:**
- On-prem: SigV4 requires Vault-injected credentials (Vault HA dependency)
- On-prem: MCP servers in on-prem OpenShift are outside the AWS VPC — Bedrock model calls require internet egress OR Direct Connect path to Bedrock VPC endpoint [VERIFY Bedrock Direct Connect support]
- ROSA: additional Red Hat licensing cost
- Operational complexity: OpenShift platform team required

**Suitable for:** MCP servers where the tool backend is on-prem (core banking systems, IBM mainframe interfaces) and data must not leave the bank's internal network. On-prem OpenShift is the right choice when data sovereignty and network isolation are the primary requirements.

---

## Network Architecture per Runtime

```
Bank Private Network
    │
    ├── AWS Region (VPC)
    │   │
    │   ├── ECS Fargate (private subnet)
    │   │   ├── MCP server containers
    │   │   ├── → IBM gateway: Direct Connect
    │   │   ├── → AWS services: VPC endpoints (PrivateLink)
    │   │   └── → Bedrock: VPC endpoint
    │   │
    │   ├── AgentCore Runtime (Bedrock-managed VPC)
    │   │   ├── MCP agent execution
    │   │   ├── → AWS services: native (within Bedrock VPC)
    │   │   ├── → IBM gateway: [VERIFY] proxy Lambda or VPC attachment
    │   │   └── → ECS tool Lambdas: VPC endpoint for Lambda
    │   │
    │   └── ROSA cluster (VPC, AWS-managed OpenShift)
    │       ├── MCP server pods
    │       ├── → IBM gateway: Direct Connect
    │       ├── → AWS services: IRSA + VPC endpoints
    │       └── → On-prem systems: Direct Connect
    │
    └── On-prem Data Centre
        ├── IBM DataPower / API Connect (IBM gateway)
        ├── OpenShift on-prem cluster
        │   ├── MCP server pods
        │   ├── → IBM gateway: internal network (direct)
        │   ├── → AWS services: Direct Connect + SigV4 (Vault creds)
        │   └── → Bedrock: Direct Connect to Bedrock VPC endpoint [VERIFY]
        └── Core banking systems
```

---

## Auth Chain per Runtime (Plane 4 summary — full detail in ADR-003)

| Runtime | SigV4 credential source | Rotation | Vault dependency |
|---|---|---|---|
| ECS Fargate | ECS task metadata endpoint | Automatic (STS) | None |
| AgentCore | Bedrock service role [VERIFY] | [VERIFY] | None (if native) |
| OpenShift ROSA | IRSA projected service account | Automatic (STS) | None |
| OpenShift on-prem | Vault AWS secrets engine | Vault lease TTL (1h, auto-renew) | Yes — HA Vault required |

---

## Scaling and Timeout Considerations

### ECS Fargate
- **Scaling:** ECS Service Auto Scaling — target tracking on CPU/memory or custom CloudWatch metrics
- **Timeout:** No hard Lambda timeout — MCP server handles connection lifecycle
- **Min capacity:** 1 task per MCP server (eliminates cold start for regulated tool calls)
- **Scale-in protection:** Enable for tasks handling active tool calls

### AgentCore Runtime
- **Scaling:** Managed by Bedrock — [VERIFY] scaling behaviour and limits
- **Timeout:** [VERIFY] AgentCore execution timeout per invocation
- **Concurrency:** [VERIFY] AgentCore concurrent invocation limits

### OpenShift (on-prem and ROSA)
- **Scaling:** HorizontalPodAutoscaler (HPA) — CPU/memory or custom metrics via KEDA
- **Timeout:** No hard timeout — pod lifecycle managed by k8s
- **Min replicas:** 2 per MCP server (HA, pod anti-affinity across nodes)
- **OpenShift-specific:** Pod Disruption Budget required to prevent all replicas being evicted simultaneously during node maintenance

---

## Alternatives Considered

### Single runtime for all MCP servers (rejected)
- AgentCore alone: IBM gateway connectivity unverified; on-prem tool servers would require cloud egress
- ECS Fargate alone: loses Bedrock-native efficiency for AWS-tool servers; on-prem tools still need Direct Connect
- OpenShift alone: operational complexity for pure AWS-native tools; no advantage over Fargate

### AWS Lambda for MCP servers (rejected)
- Lambda 15-min timeout is unsuitable for persistent MCP server connections
- No persistent state across invocations
- Cold start latency for regulated tool calls unacceptable in banking UX

---

## Consequences

### Positive
- Right runtime for right tool category — minimises unnecessary network hops
- On-prem OpenShift for on-prem tools means sensitive banking data never leaves the bank's network
- ECS Fargate is the lowest-risk default — proven, full VPC support, direct IBM gateway path
- AgentCore, if VPC connectivity is confirmed, eliminates cluster management for AWS-native tools

### Negative / risks
- Three runtimes = three deployment pipelines, three monitoring stacks, three SigV4 mechanisms — significant operational complexity
- AgentCore feasibility for regulated tools is gated on [VERIFY] items — these must be resolved before committing to AgentCore for any IBM-gateway-dependent MCP server
- On-prem OpenShift Vault dependency is a hard availability constraint — Vault outage disables all on-prem MCP tool calls

### Scorecard gaps addressed
- ✅ Item 1 (Auth/AuthZ): per-runtime IAM roles with least privilege
- ✅ Item 4 (Tool sandboxing): each runtime isolated at network level; IBM gateway as hard tool boundary
- ✅ Item 8 (Data residency): on-prem OpenShift keeps regulated data within bank network
- ⚠️ Item 9 (Failover): multi-runtime adds resilience but also adds failure modes — cross-runtime failover design required

---

## Review notes — MUST VERIFY BEFORE APPROVAL

1. [VERIFY] **AgentCore VPC networking** — does Bedrock AgentCore Runtime support custom VPC attachment or private network egress? Source: AWS Bedrock documentation, AgentCore service page
2. [VERIFY] **AgentCore SigV4 credentials** — can agent code within AgentCore access STS credentials from the execution role (similar to ECS task metadata endpoint)?
3. [VERIFY] **AgentCore MCP support** — does AgentCore natively host MCP servers, or does it only support Bedrock agent protocol? Is there an MCP-to-Bedrock bridge?
4. [VERIFY] **AgentCore timeout and concurrency limits** — maximum execution duration, concurrent session limits
5. [VERIFY] **Bedrock VPC endpoint via Direct Connect** — can on-prem OpenShift reach the Bedrock VPC endpoint over Direct Connect for model invocations?
6. [VERIFY] **AgentCore region availability** — confirm the service is GA in the bank's target AWS region
