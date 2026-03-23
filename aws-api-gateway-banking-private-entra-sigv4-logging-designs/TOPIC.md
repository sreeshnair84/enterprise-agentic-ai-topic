# AWS API Gateway — Banking Ecosystem: Private APIs, Entra ID Auth, FT RBAC, Custom Logging, SigV4 for Agent Core

**Slug:** aws-api-gateway-banking-private-entra-sigv4-logging-designs
**Created:** 2026-03-23
**Status:** Active
**Owner:** (set by user)

## Goal

Design production-grade AWS API Gateway architecture for a banking ecosystem where:
- All API traffic must remain private (no public internet exposure)
- Authentication uses Microsoft Entra ID (Azure AD), federated into AWS
- A Fine-Tuned (FT) / internal authorization system enforces resource-level RBAC
- All requests must be logged to a custom Logging-as-a-Service (LaaS) platform
- SigV4 signing is required for downstream calls to Amazon Bedrock Agent Core gateway agents

Validate all design options against current AWS documentation, banking regulatory constraints, and produce ranked design alternatives.

## Scope

### In scope
- AWS API Gateway (REST API, HTTP API, Private API endpoint types)
- Microsoft Entra ID JWT federation and Custom Authorizer (Lambda) patterns
- Internal FT RBAC / fine-grained authorization integration
- Private connectivity: VPC Endpoint (Interface), VPC Link, PrivateLink
- Custom Logging-as-a-Service integration (non-CloudWatch target)
- SigV4 signing for Bedrock Agent Core / Amazon Bedrock gateway calls
- Banking regulatory constraints: data residency, audit log immutability, least-privilege
- AWS WAF, Shield, and network-layer controls for banking context
- Multi-account and hub-and-spoke network topology considerations

### Out of scope
- Non-AWS gateway solutions (Kong, Apigee, Azure APIM)
- Public-facing APIs
- Non-banking regulated industries
- Entra ID tenant configuration (assumed pre-existing)
- Bedrock Agent Core internal architecture

## Key questions

- Q1: Which API Gateway type (REST vs HTTP vs Private) best fits the private + banking constraints?
- Q2: How should Entra ID JWT tokens be validated — Lambda Authorizer vs Cognito JWT authorizer vs API Gateway native JWT?
- Q3: Where does the internal FT RBAC system fit in the request lifecycle — at the authorizer, at the integration, or both?
- Q4: What is the recommended pattern for forwarding all API Gateway access logs to a custom LaaS endpoint (non-CloudWatch)?
- Q5: How is SigV4 signing handled for Bedrock Agent Core calls — Lambda signing proxy, VPC Link with IAM role, or SDK-native?
- Q6: What network topology (VPC Endpoint policies, resource-based policies, NACLs) enforces the private-only constraint?
- Q7: What are the current AWS API Gateway hard limits that impact high-throughput banking workloads?

## Success criteria

- At least 2 validated architecture designs with tradeoff matrix
- All 12 production scorecard items addressed for each design
- SigV4 signing pattern verified against current AWS Bedrock Agent Core documentation
- Custom LaaS logging pattern validated (not relying on CloudWatch as intermediary if LaaS requires direct ingest)
- All regulatory gaps (audit log immutability, data residency, PII handling) explicitly called out
- ADR produced for the recommended design
- Threat model covering the auth chain (Entra ID → Lambda Authorizer → FT RBAC → SigV4)

## Related topics

- `topics/mcp-tools-standards-auth-governance-aws/` — MCP server auth and governance on AWS (related auth patterns)
