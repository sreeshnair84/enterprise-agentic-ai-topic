# Decision log — MCP and Tools — Standards, Exception Handling, Auth Governance, and AWS Monitoring
**Last updated:** 2026-03-22

## Decisions made
| ID | Date | Decision | Rationale | ADR |
|----|------|----------|-----------|-----|
| D-001 | 2026-03-22 | API Gateway HTTP API + Lambda streaming (Path A) for transactional turns; BFF+SSE (Path B) for long-horizon turns | Lambda 15-min limit acceptable for banking transactional use cases; BFF available for escalation | [ADR-001](artifacts/adrs/ADR-001-agent-connect-streaming-path.md) |
| D-002 | 2026-03-22 | IBM API Gateway scope: tools only — not on UI→agent connect path | IBM DataPower not designed for long-lived SSE connections; clean separation of streaming vs. entitlement enforcement | [ADR-002](artifacts/adrs/ADR-002-ibm-gateway-scope-tools-only.md) |
| D-003 | 2026-03-22 | SSE event envelope: typed JSON frames with traceId, seq, error taxonomy | Enables UI typed error handling, observability correlation, dropped frame detection | [ADR-004](artifacts/adrs/ADR-004-sse-event-envelope-standard.md) |
| D-005 | 2026-03-22 | Auth chain: Entra ID → Token Exchange → Custom JWT (FT Access Rights) → SigV4 (agent IAM role) | Four-plane identity separation; short-lived JWT limits blast radius; SigV4 provides request integrity and CloudTrail attribution | [ADR-003](artifacts/adrs/ADR-003-auth-chain-entra-ft-jwt-sigv4.md) |

## Decisions pending
| ID | Question | Options considered | Blocking on |
|----|----------|-------------------|-------------|
| D-004 | Monitoring anchor service: CloudWatch Logs Insights vs. OpenSearch vs. third-party (Datadog)? | CloudWatch, OpenSearch, Datadog | AWS monitoring architecture session |
| D-006 | MCP server hosting: Amazon Bedrock AgentCore Runtime vs. ECS Fargate vs. OpenShift | All three confirmed as target options | MCP hosting ADR (to be created) |

## Superseded decisions
| ID | Original decision | Superseded by | Reason |
|----|------------------|---------------|--------|
