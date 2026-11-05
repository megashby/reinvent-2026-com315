# Scoped endpoint policy examples (reference only)

These are **illustrative policy fragments**, not complete production-ready guardrails. They support the COM315 discussion without putting JSON walkthroughs in the main presentation. Verify endpoint-policy support, resource-level permissions, request context, and ARN formats for your service. See [policy patterns and caveats](endpoint-policy-patterns.md) for the underlying design considerations.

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
