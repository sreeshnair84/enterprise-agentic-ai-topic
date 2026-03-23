# Decision log — AWS API Gateway Banking Private Entra SigV4 Logging Designs

**Last updated:** 2026-03-23

## Decisions made

| ID | Date | Decision | Rationale | ADR |
|----|------|----------|-----------|-----|

## Decisions pending

| ID | Question | Options considered | Blocking on |
|----|----------|-------------------|-------------|
| D-01 | Which API Gateway type: REST API vs HTTP API vs Private API? | REST API (full feature set), HTTP API (lower latency/cost), Private API (VPC-only) | AWS doc verification of HTTP API resource policy support |
| D-02 | Entra ID JWT validation strategy | Lambda Authorizer (JWKS fetch), Cognito User Pool (OIDC federation), API GW native JWT authorizer | Security review of each option's attack surface |
| D-03 | FT RBAC integration point | Post-auth Lambda, separate authorizer layer, integration-side enforcement | Clarification on FT system capabilities |
| D-04 | Custom LaaS log routing mechanism | Kinesis Firehose → custom endpoint, Lambda log forwarder, CloudWatch subscription filter | Verify if Firehose supports direct HTTPS custom destination |
| D-05 | SigV4 signing pattern for Bedrock Agent Core | Lambda signing proxy, IAM execution role (SDK-native), API Gateway AWS integration type | Verify Bedrock Agent Core VPC endpoint availability |

## Superseded decisions

| ID | Original decision | Superseded by | Reason |
|----|------------------|---------------|--------|
