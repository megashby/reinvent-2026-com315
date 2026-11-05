# Endpoint policy patterns and caveats

**Design reference, not a universal copy-paste policy.** Start from an observed request inventory and validate service-specific endpoint-policy support. For full illustrative JSON and a test matrix, see [PR #6: scoped policy examples](https://github.com/megashby/reinvent-2026-com315/pull/6).

## What does the default permit?

The default `Principal: "*", Action: "*", Resource: "*"` imposes **no additional endpoint-policy restriction** on requests that traverse the endpoint. It does not grant IAM/resource permissions and does not govern requests that bypass the endpoint.

## Match policy dimensions to actual request data

| Dimension | How to identify it | Restriction | Specific failure to test |
| --- | --- | --- | --- |
| Principal | Determine **signer of the service request**, not just the compute role; `aws sts get-caller-identity` helps identify CLI credentials | `Principal`, `aws:PrincipalOrgID`, `aws:PrincipalAccount` | Anonymous request or a presigned URL can use a different signing context from the instance/task role |
| Action | Map SDK/API operation to IAM action using [service authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html) | `Action` | `aws s3api list-objects-v2` requires `s3:ListBucket`, not an action named `s3:ListObjectsV2` |
| Resource | Capture actual resource ARN, owner/account, and Region; verify service action supports resource-level authorization | `Resource`, `aws:ResourceOrgID`, `aws:ResourceAccount` where available | S3 bucket ARN `arn:aws:s3:::example-bucket` and object ARN `arn:aws:s3:::example-bucket/*` are different targets |
| Endpoint path | Inspect actual URL/SDK Region, DNS, ENIs or gateway route table | Endpoint policy only applies to traffic that traverses it | Client uses another regional hostname, a proxy, or a different endpoint |

**Don't assume a resource-organization key exists** for every action or service. Consult the [global key documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) and service-specific authorization reference. Even where an org key exists, the actual owner might be AWS or an external account.

## Conditions: absent key behavior is a design decision

Consider these conditions in an Allow statement:

```json
"Condition": {
  "StringEquals": {
    "aws:PrincipalOrgID": "o-exampleorgid"
  }
}
```

A request **without** `aws:PrincipalOrgID` does not satisfy that Allow. This can be appropriate for an org-only baseline but may reject legitimate contexts without that key.

For a Deny statement, `StringNotEquals` can match when a key is absent. `StringNotEqualsIfExists` is **not** a safe automatic exception for missing keys: when used in a Deny, the absent-key case can still result in denial. Check the exact operator semantics and test **in-org**, **out-of-org**, and **key-absent** cases.

If an explicit Deny matches, adding a separate Allow for the exception does **not** override it. Exceptions must be accounted for in the Deny logic or in a carefully structured Allow-only design.

## Concrete exception inventory before tightening

| Potential exception | What to inspect | Why a broad org restriction may fail |
| --- | --- | --- |
| Direct AWS service principal | Actual service request principal and `aws:PrincipalIsAWSService` applicability | That key identifies direct service-principal calls, not every AWS-managed workflow or role-based call |
| AWS-owned resources | Actual ARN/account, resource-org key support | Some required resources do not belong to your org |
| Approved external access | Principal account, resource account, exact actions/ARNs, business owner | Cross-org access may be intentional |
| Missing context keys | Service/action key support and request evidence | A key can be absent rather than “outside org” |
| Network path outside VPCE | Regional hostname, resolver, gateway route, proxy | VPCE policy cannot constrain requests it never sees |

Document exceptions with exact service, principal, action, resource, path, owner, and reason; avoid a blanket `Principal: "*"` exception without a specific justification.

## Deployment and verification sequence

1. Inventory the **actual** API hostnames/Regions, signing identities, actions, resources and dependencies.
2. Verify endpoint usage from the workload: interface DNS must resolve the **actual regional hostname** to the intended endpoint ENIs, or verify an explicit endpoint-specific hostname; for gateway endpoints, confirm the workload subnet's effective route table targets the S3/DynamoDB prefix list via that VPCE. See [troubleshooting](troubleshooting.md).
3. Confirm condition-key support and missing-key behavior for each request category.
4. Establish positive and negative tests with a caller otherwise authorized by IAM/resource policy; change one dimension at a time.
5. Back up the current endpoint policy and stage in nonproduction. **There is no native VPCE policy audit-only mode.**
6. Roll out with observability and rollback; verify successful *and* denied operations. A 403 alone does not identify which authorization layer denied the request.

## Related references

- [AWS IAM condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html)
- [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [VPC endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)
- [AWS service authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)
