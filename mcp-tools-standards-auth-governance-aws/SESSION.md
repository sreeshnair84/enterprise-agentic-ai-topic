# Session log — MCP and Tools — Standards, Exception Handling, Auth Governance, and AWS Monitoring
**Topic slug:** mcp-tools-standards-auth-governance-aws
**Last active:** 2026-03-22
**Session count:** 3

## Current session
**Started:** 2026-03-22
**Active persona:** Architect
**Open questions:** Streaming path choice (AWS API Gateway SSE vs. BFF+SSE), IBM gateway scope confirmed as tools-only
**Decisions made:** (in progress)
**Artifacts produced:** (in progress)

## Session history
| # | Date | Focus | Artifacts | Outcome |
|---|------|-------|-----------|---------|
| 1 | 2026-03-22 | Initial scoping | — | Complete |
| 2 | 2026-03-22 | Banking context: agent core runtime hosting, API Gateway integration, Entra ID + FT Access Rights + custom JWT, SigV4 agent-to-MCP auth, IBM Gateway / IAM Lambda tools | — | Complete |
| 3 | 2026-03-22 | UI/Commuda → AWS API Gateway communication design; SSE streaming limitations under bank SCP (HTTPS only, HTTP blocked) | — | In progress |

## Parking lot
- Consider whether to include MCP gateway patterns (MintMCP, Docker MCP) as part of the auth governance model
- Evaluate AWS EventBridge vs. CloudWatch as the primary event routing layer for tool audit logs
- Determine whether circuit breaker patterns should be standardized at the MCP gateway or agent orchestration layer
