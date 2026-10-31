# Troubleshooting scoped VPC endpoints

Use this checklist when an endpoint-scoping change unexpectedly breaks a workload.

1. **Confirm the path.** Did the request actually traverse the intended VPC endpoint? Check DNS resolution, routes, and endpoint type.
2. **Confirm the caller.** Is the request signed? Which principal is actually used? Could it be anonymous or signed with another account's credentials?
3. **Confirm the resource.** Is the target resource in your account, your organization, AWS-owned, or third-party owned?
4. **Inspect policy layers.** Check the endpoint policy alongside applicable IAM identity policies, resource policies, SCPs, and other controls.
5. **Check condition-key availability.** Not every request includes every organization or account context key.
6. **Identify service dependencies.** Look for AWS-managed documents, parameters, artifact downloads, and third-party resources.
7. **Compare known-good and failing requests.** Record service, action, principal, resource, endpoint, DNS answer, and response.
8. **Revert safely if needed.** Use a tested rollback and avoid replacing narrow restrictions with permanent broad access.

## Capture for incident notes

| Field | Value |
|---|---|
| Service / action | |
| Endpoint ID and type | |
| Request identity | |
| Resource ARN / owner | |
| DNS resolution / path | |
| Relevant policy statements | |
| Error / request ID | |
| Remediation and owner | |
