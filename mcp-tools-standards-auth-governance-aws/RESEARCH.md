# Research log — MCP and Tools — Standards, Exception Handling, Auth Governance, and AWS Monitoring
**Last updated:** 2026-03-22

## High-confidence findings

### API Gateway Streaming (verified 2026-03-22)
- **HTTP API (v2) does NOT support response streaming.** Explicitly listed as unsupported in the AWS feature comparison table.
  Source: `docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html`
- **REST API (v1) supports response streaming** via `InvokeWithResponseStream` proxy integration. Integration URI format: `arn:aws:apigateway:{region}:lambda:path/2021-11-15/functions/{arn}/response-streaming-invocations`. Requires JSON metadata block + 8-null-byte delimiter within first 16 KB.
  Source: `docs.aws.amazon.com/apigateway/latest/developerguide/response-transfer-mode-lambda.html`
- **REST API integration timeout extended to 15 minutes** (previously 29 seconds). GA November 19, 2025. Covers Lambda, HTTP proxy, and private integrations. Works in all regions including GovCloud.
  Source: `aws.amazon.com/about-aws/whats-new/2025/11/api-gateway-response-streaming-rest-apis/`
- **Lambda Function URLs do not support response streaming in VPC.** VPC streaming requires `InvokeWithResponseStream` API or REST API proxy.
  Source: `docs.aws.amazon.com/lambda/latest/dg/configuration-response-streaming.html`

### Amazon Bedrock AgentCore Runtime (verified 2026-03-22)
- **GA date:** October 13, 2025.
  Source: `aws.amazon.com/about-aws/whats-new/2025/10/amazon-bedrock-agentcore-available/`
- **AG-UI protocol native support** in AgentCore Runtime — GA March 2026.
  Source: `aws.amazon.com/about-aws/whats-new/2026/03/amazon-bedrock-agentcore-runtime-ag-ui-protocol/`
- **MCP native protocol support** in AgentCore Runtime — confirmed in developer guide and blog post.
  Source: `aws.amazon.com/blogs/machine-learning/build-long-running-mcp-servers-on-amazon-bedrock-agentcore-with-strands-agents-integration/`
- **AgentCore is a 6-component platform:** Runtime, Gateway, Memory, Identity, Policy, Observability.
- **AgentCore Gateway** converts OpenAPI/Smithy/Lambda into MCP-compatible tool endpoints. Gateway control plane does NOT support PrivateLink — outbound gateway-to-MCP-tool traffic requires internet connectivity.
  Source: `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html`
- **AgentCore Runtime VPC PrivateLink endpoint:** `com.amazonaws.{region}.bedrock-agentcore`. Requires minimum 2 private subnets across different AZs. No internet access by default in VPC mode.
  Source: `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html`
- **AgentCore Runtime service quotas (verified):**
  - Streaming max duration: 60 minutes
  - Synchronous request timeout: 15 minutes
  - Invocations/second per endpoint: 25 TPS (adjustable)
  - Active session workloads: 1,000 (US East/West), 500 (other regions)
  - Max payload: 100 MB
  Source: `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-limits.html`
- **AgentCore IAM auth:** SigV4 supported for inbound calls. Action: `bedrock-agentcore:InvokeAgentRuntime` on runtime ARN. OAuth/JWT also supported but VPC endpoint policies cannot restrict OAuth callers by principal.
  Source: `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/security_iam_service-with-iam.html`

### Bedrock InvokeAgent (verified 2026-03-22)
- **Auth: SigV4** — standard for all Bedrock API operations. Endpoint: `bedrock-agent-runtime.{region}.amazonaws.com`.
- **Required IAM:** `bedrock:InvokeAgent` on `arn:aws:bedrock:{region}:{acct}:agent-alias/{agentId}/{aliasId}`.
- **For streaming:** add `bedrock:InvokeModelWithResponseStream`.
- Set `streamingConfigurations.streamFinalResponse: true` in request body for token-by-token streaming.
  Source: `docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_InvokeAgent.html`

### Bank SCP Constraints (confirmed in session)
- HTTPS only (port 443). HTTP blocked.
- AWS Cognito not whitelisted.
- AgentCore Gateway not whitelisted.
- All transactions must be private (no public internet for internal service calls).

## Contested areas

### AgentCore Runtime — CONFLICTING VERIFICATION RESULTS (2026-03-22)

Two independent documentation fetches returned contradictory findings. This is a high-risk conflict that must be resolved by a human reviewer before any ADR referencing AgentCore Runtime is approved.

**Agent 1 findings (fetched `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/`):**
- Found specific documentation pages for AgentCore Runtime, Gateway, VPC endpoints, and service quotas
- Reported GA date October 13, 2025; AG-UI support March 2026
- Found detailed quota table (60-min streaming, 25 TPS, PrivateLink endpoint names)
- Found `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html`

**Agent 2 findings (fetched `docs.aws.amazon.com/bedrock/latest/userguide/doc-history.html`):**
- "AgentCore" does not appear anywhere in the Bedrock User Guide doc history through February 27, 2026
- No `bedrock-agentcore` endpoint family listed in the Bedrock general quotas page
- All AgentCore-specific URLs returned 404 or JavaScript redirects
- Assessed as: "likely hallucinated or pre-announcement"

**Reconciliation hypothesis:** AgentCore may have its own documentation site (`bedrock-agentcore` domain, separate from the `bedrock` user guide). Agent 2 was looking in the Bedrock User Guide; Agent 1 fetched from a different domain root. This is plausible given AWS launches often create separate guide sites for major new platforms. However, this cannot be resolved by automated fetches alone.

**Resolution required:** Human browser access to `https://aws.amazon.com/bedrock/agentcore/` and `https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/` before any ADR referencing AgentCore Runtime is changed from Proposed to Accepted.

### Lambda streaming through API Gateway HTTP API v2
- Agent 1 found feature comparison table explicitly listing HTTP API v2 as "No" for response streaming
- Agent 2 confirmed Lambda docs say "API Gateway proxy integration" supports streaming but do not specify HTTP API v2 vs REST API
- Both agents confirm: streaming is NOT available via HTTP API v2; REST API is the correct path
- **Consensus: HTTP API v2 is excluded. REST API v1 with InvokeWithResponseStream is the confirmed path.**

### AWS Strands framework streaming format
- Neither agent could access `strandsagents.com` or `github.com/awslabs/strands-agents`
- No official AWS documentation page found confirming streaming event format
- All Strands-specific claims in ADR-004 remain [VERIFY] pending human verification

### AG-UI protocol
- Neither agent could confirm from accessible pages
- All AG-UI claims in ADR-004 remain [VERIFY] pending human review of `ag-ui.com`

## Confirmed facts — no conflict
- ECS Fargate task role credential TTL: **6 hours, auto-rotated** by ECS container agent. Endpoint: `169.254.170.2$AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`. AWS SDK refreshes automatically.
  Source: `docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html` — 2026-03-22
- Lambda Function URL streaming: **NOT supported in VPC**. VPC streaming requires `InvokeWithResponseStream` API or REST API proxy.
- Lambda streaming max response size: **200 MB** (RESPONSE_STREAM mode). First 6 MB uncapped; beyond 6 MB capped at 2 MBps.
- Lambda streaming native runtime: **Node.js managed runtimes only**. Python requires custom runtime or Lambda Web Adapter.
- REST API integration timeout: **15 minutes** (extended Nov 2025, previously 29s).
  Source: `aws.amazon.com/about-aws/whats-new/2025/11/api-gateway-response-streaming-rest-apis/`

## Emerging developments
- AG-UI protocol — open protocol for agent-to-UI streaming, now natively supported by AgentCore Runtime (March 2026). Maintained by the CopilotKit / AG-UI open source project.
- AWS Strands — AWS agent framework. Streaming uses Bedrock event stream format (`contentBlockDelta`, `messageStop`). Official documentation URL to be confirmed.

## Open questions requiring research
- What is the current MCP spec version and its official tool schema definition format? [VERIFY]
- Does AWS Security Hub have native integrations for MCP/agent tool audit events? [VERIFY]
- What are the current AWS Lambda rate limit defaults relevant to MCP tool hosting? [VERIFY]
- Is there an official OWASP guidance document specific to MCP or agentic tool security? [VERIFY]
- What AWS X-Ray sampling strategies are recommended for high-throughput agent workloads? [VERIFY]
- Can AgentCore Runtime (VPC mode) reach IBM API Gateway directly without AgentCore Gateway? [VERIFY]
- What is the official AWS Strands streaming event format documentation URL? [VERIFY]
- Does CopilotKit require strict AG-UI format or accept a custom SSE envelope? [VERIFY]

## Sources consulted
| Source | Type | Date checked | Credibility | Notes |
|--------|------|--------------|-------------|-------|
| `docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html` | AWS Official | 2026-03-22 | Tier 1 | HTTP API streaming: not supported |
| `aws.amazon.com/about-aws/whats-new/2025/11/api-gateway-response-streaming-rest-apis/` | AWS Official | 2026-03-22 | Tier 1 | REST API streaming GA Nov 2025; 15-min timeout |
| `docs.aws.amazon.com/lambda/latest/dg/configuration-response-streaming.html` | AWS Official | 2026-03-22 | Tier 1 | Lambda streaming; VPC Function URL limitation |
| `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-limits.html` | AWS Official | 2026-03-22 | Tier 1 | AgentCore quotas |
| `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html` | AWS Official | 2026-03-22 | Tier 1 | AgentCore VPC PrivateLink endpoints |
| `docs.aws.amazon.com/bedrock-agentcore/latest/devguide/security_iam_service-with-iam.html` | AWS Official | 2026-03-22 | Tier 1 | AgentCore IAM and auth model |
| `docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_InvokeAgent.html` | AWS Official | 2026-03-22 | Tier 1 | InvokeAgent SigV4 auth and streaming |
| `aws.amazon.com/about-aws/whats-new/2025/10/amazon-bedrock-agentcore-available/` | AWS Official | 2026-03-22 | Tier 1 | AgentCore GA Oct 2025 |
| `aws.amazon.com/about-aws/whats-new/2026/03/amazon-bedrock-agentcore-runtime-ag-ui-protocol/` | AWS Official | 2026-03-22 | Tier 1 | AgentCore AG-UI native support Mar 2026 |
