# ADR-001: API Gateway Architecture for Banking Private API — Entra ID, FT RBAC, LaaS Logging, SigV4

**Status:** Proposed
**Date:** 2026-03-23
**Deciders:** (to be named)
**Topic:** aws-api-gateway-banking-private-entra-sigv4-logging-designs

---

## Context

The banking platform requires an API gateway that satisfies five simultaneous constraints:

1. **Private-only traffic:** All API traffic must remain on the AWS network and internal corporate network. No public internet exposure is acceptable.
2. **Entra ID authentication:** Client identity is asserted via Microsoft Entra ID (Azure AD) JWTs. The gateway must validate these tokens before passing requests to backend services.
3. **FT RBAC authorization:** An internal Fine-grained authorization system (FT RBAC) enforces resource-level entitlements. Authorization must be enforced at the gateway or immediately post-gateway, not left to individual backend services.
4. **Custom Logging-as-a-Service:** All API access events must be delivered to a bank-operated LaaS platform at `https://laas.internal.bank.com/ingest`. CloudWatch Logs as the final destination is not acceptable to the bank's observability team.
5. **SigV4 to Bedrock Agent Runtime:** Backend services invoke Amazon Bedrock Agents Runtime. All calls must use AWS Signature Version 4 and must not traverse the public internet.

Additionally, banking regulatory requirements mandate:
- Audit logs must be immutable and retained for ≥7 years
- All data must remain in the designated AWS region
- WAF protection must be applied to all API endpoints

---

## Decision

**We will use AWS API Gateway REST API with Private endpoint type.**

**We will implement authentication and authorization via a single Lambda Authorizer (Design A — Unified Authorizer).**

**We will route access logs via CloudWatch Logs → CWL Subscription Filter → Kinesis Data Firehose → LaaS HTTPS endpoint.**

**We will invoke Bedrock Agents Runtime via SDK-native SigV4 signing from a Lambda execution role, using a VPC PrivateLink endpoint.**

---

## Rationale

### Why REST API (not HTTP API)

HTTP API is eliminated by the constraints before any design decision is made:

| Constraint | HTTP API support | REST API support |
|---|---|---|
| Private endpoint (VPC-only) | **No** | Yes |
| Resource policy (VPC endpoint restriction) | **No** | Yes |
| AWS WAF | **No** | Yes |
| Kinesis Firehose as access log destination | **No** | Yes |

All four constraints that differentiate the API types favor REST API. HTTP API is not a viable option.
Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html (2026-03-23)
Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html (2026-03-23)

### Why Lambda Authorizer (not native JWT authorizer, not Cognito authorizer)

- **Native JWT authorizer** is an HTTP API-only feature. Not available on REST API.
- **Amazon Cognito native authorizer** on REST API validates Cognito User Pool tokens only. Entra ID JWTs are not issued by a Cognito User Pool. Cognito OIDC federation into a User Pool is possible but adds complexity and an additional identity federation hop.
- **Lambda Authorizer (TOKEN type)** is the standard pattern for validating external OIDC/JWT tokens on REST APIs. It allows JWKS-based signature verification, claim extraction, and FT RBAC calls in a single execution context.

### Why Design A (unified authorizer) over Design B (decoupled + AVP)

- **FT RBAC system is operational today.** Design A uses it without modification.
- **Cedar policy migration is unvalidated.** Design B requires all FT RBAC policies to be translated to Cedar (AVP). Until this migration is validated for correctness in a non-production environment, Design B cannot be trusted to enforce the same authorization semantics as the existing FT RBAC system.
- **Design A unblocks delivery.** The unified authorizer approach can be implemented, tested, and delivered to production without waiting for policy migration.
- **Design B is the target state.** Design A includes no architectural choices that prevent migrating to Design B. The Lambda Authorizer is the extension point — the FT RBAC call within it can be replaced with an AVP IsAuthorized call without changing any API Gateway configuration.

### Why CloudWatch Logs → Firehose → LaaS (not direct)

AWS API Gateway REST API access logs support only CloudWatch Logs as the destination ARN. There is no supported mechanism to stream access logs directly to Firehose or any other endpoint.
Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html (2026-03-23)

The CWL Subscription Filter → Kinesis Data Firehose → custom HTTPS endpoint chain is the AWS-documented pattern for forwarding CWL data to a custom endpoint. Firehose natively supports a custom HTTPS endpoint destination.
Source: https://docs.aws.amazon.com/firehose/latest/dev/create-destination.html#create-destination-http (2026-03-23)

Accepted constraint: minimum log delivery latency to LaaS is ~60 seconds (Firehose minimum buffer interval). This is acceptable for audit/compliance purposes but requires CloudWatch Alarms for real-time alerting.

### Why SDK-native SigV4 (not a signing proxy)

The AWS SDK in all Lambda runtime environments signs requests automatically using the Lambda function's IAM execution role credentials. No custom SigV4 implementation or signing proxy is required. The Bedrock Agent Runtime VPC PrivateLink endpoint (`com.amazonaws.<region>.bedrock-agent-runtime`) ensures no internet egress.
Source: https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html (2026-03-23)

---

## Alternatives Considered

### Alternative 1: HTTP API with Lambda Authorizer

**Rejected.** HTTP API does not support private endpoints, resource policies, or WAF. Fails three of the four non-negotiable constraints.

### Alternative 2: REST API + Cognito OIDC federation of Entra ID

**Not selected (may be revisited).** Cognito User Pool with OIDC external identity provider can federate Entra ID tokens. The REST API's native Cognito authorizer would then handle JWT validation without a custom Lambda. However:
- This adds an identity federation layer (Entra ID → Cognito) that doubles the identity attack surface.
- Cognito User Pool adds cost, operational overhead, and a token mapping step.
- FT RBAC integration still requires a Lambda Authorizer (Cognito authorizer cannot call FT RBAC).
- Net result: same Lambda Authorizer is needed anyway, but with an additional Cognito hop.

### Alternative 3: API Gateway + Application Load Balancer (ALB) as frontend

**Rejected.** ALB is not a private API gateway equivalent. It does not provide the same resource policy enforcement, WAF attachment at the stage level, or Lambda Authorizer integration pattern. This would require custom middleware to replicate API Gateway behavior.

### Alternative 4: Third-party API gateway (Kong, Apigee) on AWS

**Out of scope** per TOPIC.md scope definition. Non-AWS gateway solutions are excluded.

### Alternative 5: Design B (Decoupled Lambda Authorizer + Amazon Verified Permissions)

**Not selected as initial design.** Deferred as the target state pending FT RBAC to Cedar policy migration validation. See Design B documentation in [architecture-designs.md](../docs/architecture-designs.md).

---

## Consequences

### Positive consequences

- **Private-only constraint satisfied:** REST API Private endpoint with VPC endpoint resource policy enforces strict network isolation. No public traffic path exists.
- **Unified auth decision:** Lambda Authorizer provides a single, auditable control point for both authentication and authorization.
- **Audit log completeness:** JSON access log format with full auth context ($context.authorizer.*) captures all banking-required fields. Delivered to LaaS via Firehose with S3 Object Lock backup.
- **No internet egress for Bedrock:** PrivateLink endpoints for both API Gateway and Bedrock Agent Runtime. Network traffic stays on the AWS backbone.
- **SigV4 handled transparently:** Lambda execution role credentials are used by the AWS SDK. No SigV4 signing code is required in application code.

### Negative consequences and accepted risks

- **Authorizer cache = token revocation delay.** Revoked Entra ID tokens or changed FT RBAC permissions take up to the cache TTL (300 seconds recommended) to take effect. **Accepted.** TTL can be shortened to 60 seconds at the cost of increased Lambda Authorizer invocations and latency.
- **FT RBAC availability is a dependency.** Lambda Authorizer fails closed if FT RBAC is unavailable. FT RBAC must meet the API platform's availability SLA. **Action required:** confirm FT RBAC multi-AZ deployment before production.
- **Minimum 60-second log delivery latency.** LaaS does not receive real-time log events due to Firehose buffering. **Accepted.** CloudWatch Alarms provide real-time alerting; LaaS receives audit logs within 60–120 seconds.
- **REST API integration timeout of 29 seconds.** Long-running Bedrock agent calls may exceed this. **Action required:** implement async invocation pattern (202 Accepted + polling or WebSocket) for agent calls expected to exceed 20 seconds.
- **JWKS endpoint reachability.** Entra ID's JWKS endpoint is on the public internet. A scheduled JWKS refresher Lambda in a controlled egress VPC is required. **Action required:** design and implement the JWKS refresh mechanism before production.

---

## Review requirements before status changes to Accepted

- [ ] Security team review of Lambda Authorizer threat model
- [ ] Compliance team confirmation of S3 Object Lock (COMPLIANCE mode) for audit log immutability
- [ ] FT RBAC team confirmation of multi-AZ deployment and availability SLA
- [ ] LaaS team confirmation of Firehose protocol compliance (`X-Amz-Firehose-Protocol-Version: 1.0`, response schema)
- [ ] Platform team confirmation of REST API integration timeout (OI-01)
- [ ] JWKS refresh mechanism design reviewed by security team

---

## References

- Architecture designs document: `artifacts/docs/architecture-designs.md`
- Threat model: `artifacts/threat-models/threat-model-auth-chain.md`
- AWS API Gateway private APIs: https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html
- AWS API Gateway REST vs HTTP API: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html
- Kinesis Firehose HTTP endpoint destination: https://docs.aws.amazon.com/firehose/latest/dev/create-destination.html#create-destination-http
- Amazon Bedrock VPC endpoints: https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html
- Amazon Bedrock IAM reference: https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_service-with-iam.html
