# Session log — AWS API Gateway Banking Private Entra SigV4 Logging Designs

**Topic slug:** aws-api-gateway-banking-private-entra-sigv4-logging-designs
**Last active:** 2026-03-23
**Session count:** 2

## Current session

**Started:** 2026-03-23
**Active persona:** Architect
**Open questions:**
- Which API Gateway type (REST vs HTTP vs Private) is optimal for this banking context?
- How to validate Entra ID JWTs without exposing any public endpoints?
- What is the current SigV4 signing pattern for Bedrock Agent Core?
- Can API Gateway access logs be streamed directly to custom LaaS without CloudWatch?
- What are the hard limits on API Gateway in high-throughput banking scenarios?

**Decisions made:** (none yet)
**Artifacts produced:** (none yet)

## Session history

| # | Date | Focus | Artifacts | Outcome |
|---|------|-------|-----------|---------|
| 1 | 2026-03-23 | Initial scoping + key question definition | TOPIC.md, SESSION.md, RESEARCH.md, DECISIONS.md | Complete |
| 2 | 2026-03-23 | Architecture doc creation — designs, ADRs, threat model | In progress | In progress |

## Parking lot

- Consider whether Amazon Verified Permissions (Cedar policy engine) could replace or augment the internal FT RBAC system
- Investigate if AWS Network Firewall adds value over WAF alone in this private topology
- Check if Bedrock Agent Core supports VPC-native invocation (no internet path)
- Explore whether EventBridge Pipes could serve as a log forwarding bridge to custom LaaS
- Assess impact of API Gateway 29-second integration timeout on long-running agent calls
