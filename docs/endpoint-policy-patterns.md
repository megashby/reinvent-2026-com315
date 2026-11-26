# Endpoint policy patterns and caveats

> **Usage guidance:** These patterns are illustrative, not complete production policies. Adapt them to your environment and validate service support, request context, permissions, and legitimate dependencies before deployment.

## Start with the default

A permissive endpoint policy may use `Principal: "*"`, `Action: "*"`, and `Resource: "*"`. This does **not** grant universal access: other applicable IAM and resource policies still participate in authorization.

## Add identity and resource boundaries

Depending on the service and request context, condition keys such as these can help establish an organizational perimeter:

- `aws:PrincipalOrgID` / `aws:PrincipalAccount`, scope request identities
- `aws:ResourceOrgID` / `aws:ResourceAccount`, scope targeted resources where supported

The JSON `Principal` and `Resource` fields may still contain `"*"`; the conditions enforce the effective scope.

## Plan for legitimate exceptions

- **AWS service principals:** `aws:PrincipalIsAWSService` is relevant to direct service-principal requests, not every AWS-managed workflow.
- **AWS-owned resources:** some legitimate operations refer to resources outside your organization, including AWS-owned Systems Manager documents or parameters.
- **Approved external identities/resources:** cross-account integrations may require carefully targeted allowances.
- **Different authorization paths:** not every action is evaluated by a VPC endpoint policy. Do not copy network-perimeter SCP exception lists into endpoint policies without validating applicability.

**Important:** An explicit `Deny` cannot be overridden by a separate `Allow`. Model exceptions in the deny conditions or structure the allow logic correctly.

## Before deploying

1. Inventory actual callers, resources, and service dependencies.
2. Verify which condition keys are present for the relevant service and action.
3. Test representative success and failure paths.
4. Roll out with observability and a rollback plan.
5. Document each exception with an owner and rationale.

