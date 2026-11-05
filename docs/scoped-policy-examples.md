# Scoped endpoint policy examples (reference only)

These are **illustrative policy fragments**, not complete production-ready guardrails. Every example includes a concrete test approach below; test from a workload that demonstrably uses the endpoint. They support the COM315 discussion without putting JSON walkthroughs in the main presentation. Verify endpoint-policy support, resource-level permissions, request context, and ARN formats for your service. See [policy patterns and caveats](endpoint-policy-patterns.md) for the underlying design considerations.

## 1. Limit an S3 endpoint to named buckets

Example endpoint policy for an S3 endpoint. The bucket ARN covers bucket-level actions; the `/*` ARN covers object-level actions.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ApprovedBucketRead",
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:ListBucket", "s3:GetObject"],
    "Resource": [
      "arn:aws:s3:::example-approved-bucket",
      "arn:aws:s3:::example-approved-bucket/*"
    ]
  }]
}
```

**Meaning:** this endpoint policy permits only the listed actions on the listed bucket and objects, subject to all other applicable authorization. `Principal: "*"` is not a grant to all identities.

## 2. Allow requests by principals in one organization

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ApprovedOrganizationPrincipals",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "*",
    "Resource": "*",
    "Condition": {
      "StringEquals": {
        "aws:PrincipalOrgID": "o-exampleorgid"
      }
    }
  }]
}
```

**Meaning:** only requests with the matching principal-organization context satisfy this endpoint-policy statement. It does **not** restrict destination resources to the organization. Requests without that context do not match the Allow.

## 3. Illustrate the resource-side control: S3 bucket policy

**This is a bucket-policy statement, not a VPC endpoint policy.** It illustrates a complementary control at the destination resource.

```json
{
  "Sid": "DenyOutsideApprovedEndpoint",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": [
    "arn:aws:s3:::example-approved-bucket",
    "arn:aws:s3:::example-approved-bucket/*"
  ],
  "Condition": {
    "StringNotEquals": {
      "aws:SourceVpce": "vpce-example123"
    }
  }
}
```

**Warning:** this illustrative explicit Deny can also block console access and AWS service-mediated operations that do not carry the expected network-origin context. Do not deploy unchanged. Evaluate exceptions, supported keys, access paths, and recovery before enforcement.

## Why there is no generic “deny everyone except my org and AWS services” snippet

A generic Deny using `aws:PrincipalOrgID`, `aws:PrincipalIsAWSService`, and `IfExists` is easy to copy incorrectly. The key's presence and the identity used by service-to-service calls vary by context; `aws:PrincipalIsAWSService` does not automatically cover every AWS-managed workflow. An explicit Deny cannot be repaired by adding a separate Allow. For that reason this reference deliberately **does not** present a universal exception policy.

## How to apply and verify these examples

Use a **nonproduction** endpoint and a known test principal. The following commands target an S3 gateway endpoint in `us-east-1`; replace every placeholder, including the bucket, account, and VPCE IDs. Run the request from an instance/container in a subnet whose effective route table actually uses that endpoint (see [path verification](authorization-and-network-reference.md) after PR #5 is merged).

### Check the policy currently attached

```bash
aws ec2 describe-vpc-endpoints --region us-east-1 \
  --vpc-endpoint-ids vpce-0123456789abcdef0 \
  --query 'VpcEndpoints[0].{Service:ServiceName,Type:VpcEndpointType,State:State,Policy:PolicyDocument,RouteTables:RouteTableIds}' \
  --output json
```

Save the original policy before changing it:

```bash
aws ec2 describe-vpc-endpoints --region us-east-1 \
  --vpc-endpoint-ids vpce-0123456789abcdef0 \
  --query 'VpcEndpoints[0].PolicyDocument' --output text > endpoint-policy-before.json
```

Confirm the saved file contains valid JSON. The saved document is your rollback input; keep it in a secure operator location.

### Apply a *reviewed* endpoint policy

Save one of the **endpoint policy** examples (not the S3 bucket policy) as `endpoint-policy-reviewed.json` after adapting it. Applying it changes live authorization for traffic using this endpoint:

```bash
aws ec2 modify-vpc-endpoint --region us-east-1 \
  --vpc-endpoint-id vpce-0123456789abcdef0 \
  --policy-document file://endpoint-policy-reviewed.json
```

To restore the previous policy:

```bash
aws ec2 modify-vpc-endpoint --region us-east-1 \
  --vpc-endpoint-id vpce-0123456789abcdef0 \
  --policy-document file://endpoint-policy-before.json
```

Do not use this command for the **bucket-policy** example: S3 bucket policies are managed separately using S3 APIs. Confirm your account and endpoint before any change, and test rollback in a safe environment.

### Concrete positive/negative test matrix

For example 1, use a test principal with independently verified IAM permissions to both test buckets. Otherwise an IAM denial will make an endpoint-policy test inconclusive.

| Test from the endpoint-using workload | Expected with example 1 | Interpretation |
| --- | --- | --- |
| `aws s3api list-objects-v2 --bucket example-approved-bucket --max-items 1 --region us-east-1` | Success if IAM/bucket permissions also allow | Exercises `s3:ListBucket` on approved bucket |
| `aws s3api get-object --bucket example-approved-bucket --key known-test-object /tmp/com315-test-object --region us-east-1` | Success if object exists and other permissions allow | Exercises `s3:GetObject` |
| `aws s3api list-objects-v2 --bucket example-other-bucket --max-items 1 --region us-east-1` | AccessDenied when traversing this endpoint | Tests resource restriction; bucket must exist and caller otherwise be authorized |
| `aws s3api put-object --bucket example-approved-bucket --key test-write --body /tmp/com315-test-payload --region us-east-1` | AccessDenied when traversing this endpoint | Tests action restriction; use only a disposable object and an IAM principal otherwise allowed to write |

**Do not interpret a success as proof of endpoint-policy enforcement.** First confirm the gateway route or interface DNS/path. A request using another network path is not governed by this policy.

For example 2, test a principal from the approved organization and a separately authorized principal outside it, each against a resource they otherwise can access through the same endpoint. `aws sts get-caller-identity` identifies the credentials used in the shell, but it **does not prove which identity signs a later AWS-managed request**. Missing `aws:PrincipalOrgID` context means the sample Allow statement does not match; it is not equivalent to a negative organization ID.

For example 3, test both a permitted workload path and an administrative/console path **before** considering enforcement. `aws:SourceVpce` is a request-context key; console and some service-mediated calls may not carry it. The sample deny therefore risks locking out legitimate access even when the bucket is healthy.

### Validate what the endpoint policy actually evaluates

- **WHO:** check the test principal with `aws sts get-caller-identity`, then confirm whether the *actual service request* is signed by that principal.
- **WHAT action:** `ListObjectsV2` maps to `s3:ListBucket`; `GetObject` maps to `s3:GetObject`. Do not infer IAM action names solely from CLI operation names.
- **WHAT resource:** bucket operations use `arn:aws:s3:::bucket-name`; object operations use `arn:aws:s3:::bucket-name/key`.
- **WHERE:** S3 gateway endpoints are regional; verify bucket Region with `aws s3api get-bucket-location --bucket example-approved-bucket` (subject to permissions) and compare it with the endpoint Region. Cross-Region bucket access can take another path.
- **CONDITIONS:** verify condition-key availability for the service/action; organization keys are not guaranteed in every request context.
- **OBSERVABILITY:** use CloudTrail/service logs where supported and correlate request IDs. A missing endpoint field in a log is not universally proof of bypass.

## Validation checklist

- Confirm that the endpoint and service support the policy and the selected actions/resources.
- Verify which organization/account condition keys exist for the actual requests.
- Test expected successful and denied requests, including dependencies and external integrations.
- Review resource-side restrictions independently of endpoint-side restrictions.
- Have a rollback path; VPC endpoint policies do not provide a native audit-only mode.

## AWS references

- [VPC endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)
- [S3 VPC endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [AWS global condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [AWS data perimeter policy examples](https://github.com/aws-samples/data-perimeter-policy-examples)
