# Examples from the COM315 session

These notes expand on the examples in the COM315 slides. They focus on the request context, endpoint behavior, and AWS documentation behind each scenario. The presentation is the source for the scenario setup; the linked AWS references provide further technical background.

## 1. Unexpected identities: unsigned S3 bootstrap download

**Slide scenario.** An EC2 instance in a private subnet has an instance profile belonging to the organization's AWS account. It downloads a bootstrap artifact from S3 through a gateway endpoint with an organization-scoped endpoint policy. An AWS CLI download works, but a direct `curl https://example-bucket.s3.amazonaws.com/bootstrap.sh` returns 403.

**Why the requests differ.** The AWS CLI normally obtains credentials from its provider chain and signs the request. A plain `curl` invocation does not automatically obtain the instance profile credentials or sign the request. If the URL does not itself carry authorization, the HTTP request is anonymous, so there is no organization principal context to satisfy `aws:PrincipalOrgID`. The instance's role and network location do not automatically become the request's signing identity.

**What this illustrates.** A policy evaluates the principal on the actual request, not the identity attached to the compute environment. The slide's preferred approach is to use a properly signed download rather than broadly exempt anonymous requests.

**Example 1: S3 gateway VPC endpoint policy.** It allows organization principals to access organization resources and includes a separate, object-scoped exception for requests without organization-principal context.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrgIdentitiesToOrgResources",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "<my-org-id>",
          "aws:ResourceOrgID": "<my-org-id>"
        }
      }
    },
    {
      "Sid": "AllowBootstrapWithoutOrgContext",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-bucket/bootstrap.sh",
      "Condition": {
        "Null": {
          "aws:PrincipalOrgID": "true"
        }
      }
    }
  ]
}
```

**Technical behavior.** The first statement matches signed requests from principals in the specified AWS Organization to resources with the matching resource-organization context. The second statement matches `s3:GetObject` for the specified object when `aws:PrincipalOrgID` is absent. That includes unsigned requests and authenticated principals lacking this context key; it is **not anonymous-only**. The VPC endpoint policy does not independently grant S3 object access: bucket/object permissions and applicable S3 Block Public Access controls still apply. The safer operational fix for the bootstrap case is a signed CLI/SDK request. Replace `<my-org-id>` with a real organization ID and validate condition-key availability before deployment.

**AWS references**
- [S3 request authentication](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html)
- [AWS CLI credential provider chain](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)
- [IAM global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)

## 2. Unexpected identities: external container registry and S3 presigned URLs

An ECS task in a private subnet uses an S3 gateway endpoint and ECR API/Docker Registry interface endpoints. Its endpoint policies allow approved resources and scope principals to the AWS Organization. ECR image pulls work, but a direct pull from an external registry such as quay.io fails.

In this scenario, the registry redirects the image-layer download to an S3 presigned URL for a bucket in the same Region as the workload's S3 gateway endpoint. The request traverses that endpoint. The S3 request is signed by the external registry's AWS principal, not the ECS task execution role, so it does not satisfy `aws:PrincipalOrgID`.

**Example 2: S3 gateway VPC endpoint policy**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrgIdentitiesToOrgResources",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "<my-org-id>",
          "aws:ResourceOrgID": "<my-org-id>"
        }
      }
    },
    {
      "Sid": "AllowApprovedExternalRegistryDownloads",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<approved-registry-bucket>/*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalAccount": "<registry-signer-account-id>"
        }
      }
    }
  ]
}
```

The second statement permits `s3:GetObject` for the approved bucket when the presigned URL's signing account matches `aws:PrincipalAccount`. Confirm the bucket and signing account from the actual request. The endpoint policy does not override S3 authorization. ECR's AWS-owned starport bucket is a separate resource and may require an additional exception if the policy restricts `aws:ResourceOrgID`.

**AWS references**
- [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [S3 gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [IAM global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)

### How ECR pull-through cache changes the policy requirements

This example assumes a **direct pull** from the external registry, not an ECR pull-through cache. If the team instead configures an Amazon ECR pull-through cache rule for a supported upstream registry, the workload pulls from a repository URI in **its own ECR private registry**. Amazon ECR retrieves and caches the upstream image, so the workload no longer needs to make the same direct registry download request or follow that registry's S3 presigned URL. This changes the requests that traverse the workload VPC's endpoints.

For the **VPC endpoint policies**, the workload's ECR API (`ecr.api`) and Docker Registry (`ecr.dkr`) requests can be scoped to approved organizational principals and the relevant repositories in its ECR registry, subject to the actions and resource types each endpoint supports. The **S3 endpoint policy** still needs to allow the AWS-owned S3 image-layer resources used by ECR (`arn:aws:s3:::prod-<region>-starport-layer-bucket/*` (replace `<region>` with the AWS Region, for example `us-east-1`)). A blanket resource-organization condition without an appropriate exception could break ECR image-layer downloads, even though the cached ECR repository belongs to the organization. The external registry's S3 signing identity is no longer the identity involved in a direct download through the workload's S3 endpoint.

**AWS references**
- [Sync an upstream registry with Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html)
- [Amazon ECR VPC endpoints and first-pull considerations](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [Using VPC endpoint policies to control Amazon ECR access](https://aws.amazon.com/blogs/containers/using-vpc-endpoint-policies-to-control-amazon-ecr-access/)

## 3. Unexpected network paths: API Gateway private DNS

An application on EC2 in a private subnet calls an internal order-processing API and a partner's public Regional API Gateway fulfillment API. After an organization-scoped `execute-api` interface endpoint is introduced with private DNS enabled, the internal API works, but calls to the partner API fail in the US deployment. The APAC deployment still succeeds.

**Example 3: API Gateway private DNS**

Enabling private DNS for an `execute-api` interface endpoint changes resolution of the default `execute-api` service hostname for the endpoint's Region inside the VPC. A request to a public Regional API using that hostname can resolve to the private endpoint instead of the public API Gateway endpoint. The endpoint policy cannot make a public API reachable through the wrong network path.

To diagnose the difference between deployments, compare the exact partner API hostname and Region with the `execute-api` endpoint Region, then resolve that hostname from each workload VPC. Private DNS for an endpoint in one Region does not automatically override default `execute-api` hostnames in other Regions.

The slide establishes that the US request fails and APAC succeeds; it does not identify the partner API hostname and Region in both deployments. The Regional DNS explanation should therefore be verified against those hostnames rather than assumed.

**AWS references**
- [Create a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html)
- [Invoke a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-api-test-invoke-url.html)
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)

---

These examples include complete JSON for the specific endpoint-policy examples documented above; other scenarios may still require additional policies or environment-specific statements. For broader documentation, see [AWS official references](aws-references.md).
