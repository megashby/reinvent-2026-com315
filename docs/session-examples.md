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

**Slide scenario.** An application in the US and an equivalent deployment in an APAC Region both call an internal private API owned by the organization and a partner's public Regional API Gateway fulfillment API. Both environments have recently introduced scoped `execute-api` interface VPC endpoints with private DNS enabled. The internal API works, and the APAC deployment can still reach its partner API, but the US deployment's requests to the partner API's default `execute-api` hostname fail.

**Why the regional difference matters.** API Gateway's default Regional hostnames include the API's Region, for example `{api-id}.execute-api.us-east-1.amazonaws.com` versus `{api-id}.execute-api.ap-southeast-2.amazonaws.com`. An `execute-api` interface endpoint with private DNS enabled changes how the standard service hostname for **that endpoint's Region** resolves inside the VPC. It does not automatically override every `execute-api` hostname in every AWS Region.

In the slide's example, the failure is consistent with the US application calling a public API in the same Region as its private-DNS-enabled `execute-api` endpoint. The hostname resolves to the private endpoint, so the request follows a path intended for private APIs instead of reaching the partner's public API. If the APAC application calls a public API in a **different Region** from its local `execute-api` endpoint, that public hostname may continue resolving normally. This explains how apparently identical VPC endpoint configurations can produce different outcomes depending on **which Regional API hostname each deployment calls**.

**Important distinction.** The slide notes establish that APAC works and the US deployment fails, but do not yet specify the partner API's exact Region or hostname in each environment. The same-Region versus cross-Region explanation is a plausible mechanism to validate against those hostnames, not a confirmed fact from the slides. If both deployments call public APIs in the same Region as their respective endpoints using default hostnames, this difference alone would not explain the outcome.

**What this illustrates.** Endpoint private DNS is Regional, and the destination API's hostname matters. Before attributing a failure to an endpoint policy, establish which Regional hostname was requested and whether it resolved to the local private endpoint.

**AWS references**
- [Create a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html)
- [Invoke a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-api-test-invoke-url.html)
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)

## 4. Centralized interface endpoints: Secrets Manager and DNS

An EC2 application in a workload VPC accesses Secrets Manager through an interface endpoint hosted in a shared services VPC. The application has the required IAM permissions, but `GetSecretValue` returns `AccessDenied` after the secret's resource policy is restricted to the centralized endpoint.

**Example 4: Secrets Manager resource policy**

The following Secrets Manager resource policy denies `GetSecretValue` when the request does not carry the approved endpoint ID in `aws:SourceVpce`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyGetSecretOutsideApprovedVPCE",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "vpce-0123456789abcdef0"
        }
      }
    }
  ]
}
```

If the request uses the public Secrets Manager endpoint instead of the approved interface endpoint, `aws:SourceVpce` is absent and the explicit Deny matches. The application can have valid IAM permissions while the request still fails. The centralized endpoint policy is not evaluated for traffic that bypasses the endpoint.

### Route 53 records for workload VPCs

For a centralized endpoint in `us-east-1`, configure a Route 53 private hosted zone named `secretsmanager.us-east-1.amazonaws.com`, associated with **each workload VPC** that should use the shared endpoint. Create the following record in that zone:

| Record name | Type | Value |
| --- | --- | --- |
| `secretsmanager.us-east-1.amazonaws.com` (zone apex) | CNAME | `vpce-0123456789abcdef0-<endpoint-dns-id>.secretsmanager.us-east-1.vpce.amazonaws.com` |

Use the **actual Regional DNS name** returned by `describe-vpc-endpoints` for the centralized Secrets Manager interface endpoint; the value above is illustrative. The record is a standard CNAME to the endpoint-specific DNS name, not an alias to a guessed IP address. Alternatively, an appropriately configured Route 53 alias A record to the interface endpoint can be used where supported. Do not hardcode endpoint ENI IP addresses.

Associate the private hosted zone with every consuming workload VPC, including cross-account associations where required. Ensure the VPCs have DNS resolution and DNS hostnames enabled and that their resolver path uses the associated private hosted zone. For this explicit shared-zone pattern, avoid a conflicting local private-DNS configuration for the same service name. The endpoint's own private DNS setting does not automatically extend to other VPCs.

**Inter-VPC routing is required.** Configure connectivity between each workload (EC2) VPC and the shared services VPC using either AWS Transit Gateway or VPC peering. Ensure the route tables provide a working forward path to the centralized endpoint ENI private IPs and a return path to the workload subnets. The endpoint security group must allow TCP 443 from the workload sources, and network ACLs must permit the traffic. Route 53 records alone do not establish connectivity.

Verify from an EC2 instance in **each workload VPC**:

```bash
getent ahostsv4 secretsmanager.us-east-1.amazonaws.com
aws secretsmanager get-secret-value --secret-id <secret-arn> --region us-east-1
```

The resolved addresses should correspond to the centralized endpoint ENIs. Check the request path and relevant service logs before attributing an `AccessDenied` response to the endpoint policy.

**AWS references**
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)
- [Route 53 private hosted zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-private.html)
- [Associate a private hosted zone with another VPC](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-associate-vpcs-different-accounts.html)
- [Secrets Manager resource-based policies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_resource-policies.html)
- [IAM global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)


---

These examples include complete JSON for the specific endpoint-policy examples documented above; other scenarios may still require additional policies or environment-specific statements. For broader documentation, see [AWS official references](aws-references.md).
