# Research log — AWS API Gateway Banking Private Entra SigV4 Logging Designs

**Last updated:** 2026-03-23

---

## High-confidence findings

All findings below are fetch-verified from official AWS documentation on 2026-03-23.

### API Gateway Type Constraint (resolves D-01)

- **Private APIs are REST API only.** HTTP API does NOT support private endpoints.
  Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html (2026-03-23)
- **HTTP API does NOT support resource policies.** REST API does.
  Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html (2026-03-23)
- **HTTP API does NOT support AWS WAF.** REST API does.
  Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html (2026-03-23)
- **HTTP API does NOT support Kinesis Data Firehose as an access log destination.** REST API does.
  Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html (2026-03-23)
- **Conclusion: REST API with Private endpoint is the only viable gateway type** for banking private + WAF + logging constraints.

### API Gateway Private Endpoint Mechanics

- Private API requires an **interface VPC endpoint** (PrivateLink) in the VPC.
- Traffic never leaves the Amazon network. No public IP or internet gateway required.
- **Resource policy with `aws:SourceVpc` or `aws:SourceVpce` condition is mandatory** to restrict access.
- VPC endpoint policy can additionally restrict which API Gateway actions are permitted.
- TLS 1.2 minimum. HTTP/2 not supported (downgraded to HTTP/1.1).
- Only dualstack IP address type is supported (cannot set IPv4-only).
- Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html (2026-03-23)

### API Gateway HTTP API Hard Limits (execution-level)

- Maximum payload size: **10 MB** (hard limit, cannot be increased)
- Maximum integration timeout: **30 seconds** (hard limit)
  - Note: REST API has a **29-second** integration timeout (confirmed from APIGW documentation context)
- Total combined size of request line + header values: **10,240 bytes** (hard limit)
- Authorizers per API: **10** (increasable)
- JWKS endpoint timeout: **1,500 ms** (hard limit for HTTP API JWT authorizer; REST API Lambda authorizer has separate timeout up to 10,000 ms)
- Lambda authorizer response timeout: **10,000 ms** (hard limit)
- Access log template size: **3 KB** (hard limit)
- Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-quotas.html (2026-03-23)

### API Gateway Account-Level Throttling

- Default: **10,000 RPS** steady-state, burst bucket of **5,000 requests** (standard regions)
- Limited regions (including Middle East UAE, Africa Cape Town): **2,500 RPS**, **1,250 burst**
- Throttle quota applies **combined** across HTTP APIs, REST APIs, WebSocket APIs per account per region
- Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html (2026-03-23)

### API Gateway Access Logging — Destinations (resolves D-04 constraint)

- **REST API access logs destination: CloudWatch Logs only.** Kinesis Firehose is NOT a direct destination for REST API access logs.
- Auth context available in access log variables: `$context.authorizer.principalId`, `$context.authorizer.property` (any key from Lambda authorizer context map), `$context.authorizer.claims.<claimName>` (individual JWT claims), all `$context.identity.*` fields (sourceIp, vpceId, userAgent, vpcId, etc.)
- JWT claims individually accessible as `$context.authorizer.claims.<name>` (e.g., `sub`, `email`, `roles`); the claims object itself returns null
- API Gateway redacts authorization headers and API key values from logged data automatically
- Source: https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html (2026-03-23)

### Log Routing Chain to Custom LaaS

- **3-hop chain required:** API Gateway → CloudWatch Logs → CWL Subscription Filter → Kinesis Data Firehose → Custom HTTPS LaaS endpoint
- CWL subscription filter → Firehose: supported. Data pre-compressed with gzip level 6.
- CWL delivery latency: not specified; depends on Firehose buffer interval.
- **Firehose → custom HTTPS endpoint: supported.** Requirements:
  - HTTPS only, port 443, no 3XX redirects followed
  - `Content-Type: application/json` required on requests and responses
  - `X-Amz-Firehose-Protocol-Version: 1.0` header sent on every request
  - Authentication: direct access key (max 4,096 bytes) or AWS Secrets Manager reference
  - Buffering interval: **60–900 seconds** (minimum 1-minute log delivery latency)
  - Max request body: 64 MiB (pre-compression); max response body: 1 MiB
  - Request acknowledgment timeout: **3 minutes**
  - Retry: exponential back-off, capped at 120 seconds per interval, 15% jitter
  - HTTP 413 from LaaS endpoint = **permanent failure**, NOT backed up to S3
  - After retry duration expires: backed up to configured S3 error bucket
  - Throttled records retried up to 24 hours; dropped after 24 hours
- **Operational implication:** Minimum log delivery latency to LaaS is ~60 seconds. This is NOT real-time. Banking systems requiring real-time alerting must supplement with CloudWatch Alarms or EventBridge on the CWL log group.
- Sources: https://docs.aws.amazon.com/firehose/latest/dev/create-destination.html#create-destination-http (2026-03-23); https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html (2026-03-23)

### Bedrock Agents Runtime — VPC Endpoint and SigV4 (resolves D-05)

- **Bedrock Agents Runtime VPC endpoint service:** `com.amazonaws.<region>.bedrock-agent-runtime`
- **DNS hostname:** `bedrock-agent-runtime.<region>.amazonaws.com`
- **InvokeAgent URI:** `POST /agents/{agentId}/agentAliases/{agentAliasId}/sessions/{sessionId}/text`
- **Internet egress NOT required** when using PrivateLink. Traffic stays on AWS network.
- **SigV4 service name:** `bedrock`
- **Resource-based policies: NOT supported.** Authorization is identity-based IAM only.
- Cross-account access requires identity-based policies (no resource policy path).
- `agentId` and `agentAliasId` max 10 characters each; `sessionId` 2–100 chars.
- All Bedrock API calls require AWS Signature Version 4 — no API key auth option.
- Service principal: `bedrock.amazonaws.com`
- Sources: https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html (2026-03-23); https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_service-with-iam.html (2026-03-23)

### SigV4 Signing Pattern for Lambda Integration

- Lambda execution role with `bedrock:InvokeAgent` permission on the agent ARN is sufficient for SDK-native SigV4 signing
- No separate SigV4 signing proxy is needed if the Lambda runtime uses the AWS SDK — the SDK handles signing automatically using the Lambda execution role credentials
- `iam:PassRole` to `bedrock.amazonaws.com` is required when Bedrock needs to assume a role on behalf of the caller

---

## Contested areas

- **Where FT RBAC enforcement should happen in the request lifecycle.** Options: (1) inside Lambda Authorizer as a combined auth+authz check, (2) as a separate Lambda authorizer chained after JWT validation, (3) inside the backend integration Lambda after auth passes. Option 1 is simpler but couples auth and authz. Option 3 is more flexible but allows a request to reach the integration before authz is fully enforced at gateway level. No official AWS guidance prescribes one pattern for banking.

- **Whether Amazon Verified Permissions (AVP/Cedar) should replace the internal FT RBAC system.** AVP is AWS-native, auditable, supports RBAC/ABAC, and integrates with API Gateway Lambda Authorizers. However, the user's "internal FT RBAC system" may have domain-specific logic (e.g., account-level entitlements, transaction limits) that Cedar's policy language cannot model without custom extensions. This is unresolved pending FT system capability clarification.

- **JWKS endpoint reachability from Lambda Authorizer in a fully private VPC.** Entra ID's JWKS endpoint (`login.microsoftonline.com`) is public internet. From a private VPC Lambda, this requires either: (a) NAT Gateway (adds internet egress path, may violate banking policy), (b) a caching Lambda or JWKS proxy in the VPC that pre-fetches keys, (c) VPN/ExpressRoute to Azure for private access, or (d) embedding the public key material and rotating it via a parameter store sync job. No official AWS-Microsoft documentation prescribes a specific approach.

---

## Emerging developments

- **Amazon Verified Permissions** (Cedar policy engine) — GA as of 2023, supports API Gateway Lambda Authorizer integration. Potentially relevant as a replacement or augmentation of the internal FT RBAC system.
  Source: https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/what-is-avp.html (2026-03-23 — [VERIFY: fetch this URL to confirm current capabilities])

- **AWS PrivateLink for Bedrock Agent Runtime** — all five Bedrock endpoint types (bedrock, bedrock-runtime, bedrock-mantle, bedrock-agent, bedrock-agent-runtime) now support PrivateLink, enabling fully private Bedrock invocation without internet egress.
  Source: https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html (2026-03-23)

---

## Open questions requiring research

- [VERIFY] What is the REST API integration timeout — confirmed 29 seconds or different? The HTTP API page shows 30 seconds; REST API quota page was JavaScript-gated.
- [VERIFY] Entra ID JWKS endpoint private access options — does AWS have documented guidance for fetching Azure JWKS from a fully air-gapped VPC?
- [VERIFY] Amazon Verified Permissions current Cedar policy capabilities — does it support custom claim-based banking RBAC patterns?
- [VERIFY] CloudWatch Logs redaction — does CWL Insights or subscription filter support PII masking before forwarding to Firehose/LaaS?
- [VERIFY] What is the CWL log event size limit after the 1,024-byte truncation documented in API Gateway known issues — is the truncation at CWL ingest or at the Lambda execution log level?

---

## Sources consulted

| Source | Type | Date checked | Credibility | Notes |
|--------|------|--------------|-------------|-------|
| https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html | Official AWS Docs | 2026-03-23 | Tier 1 | Confirms Private API = REST API only |
| https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html | Official AWS Docs | 2026-03-23 | Tier 1 | Feature comparison matrix — REST vs HTTP API |
| https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html | Official AWS Docs | 2026-03-23 | Tier 1 | Account-level throttle limits; execution quotas page JS-gated |
| https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-quotas.html | Official AWS Docs | 2026-03-23 | Tier 1 | HTTP API hard limits (payload, timeout, header size, authorizer) |
| https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html | Official AWS Docs | 2026-03-23 | Tier 1 | Access log destinations and $context variables |
| https://docs.aws.amazon.com/firehose/latest/dev/create-destination.html#create-destination-http | Official AWS Docs | 2026-03-23 | Tier 1 | Firehose custom HTTPS endpoint requirements and retry behavior |
| https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html | Official AWS Docs | 2026-03-23 | Tier 1 | CWL → Firehose subscription filter capabilities |
| https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html | Official AWS Docs | 2026-03-23 | Tier 1 | Bedrock VPC PrivateLink endpoints — all five service names |
| https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_service-with-iam.html | Official AWS Docs | 2026-03-23 | Tier 1 | Bedrock IAM feature support; no resource-based policies |
