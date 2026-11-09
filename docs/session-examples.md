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

In this scenario, the US request fails while APAC succeeds. To determine whether Regional private DNS explains the difference, verify the partner API hostname and Region in both deployments.

**AWS references**
- [Create a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html)
- [Invoke a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-api-test-invoke-url.html)
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)

## 6. Centralized interface endpoints: Secrets Manager and DNS

An EC2 application in a workload VPC accesses Secrets Manager through an interface endpoint hosted in a shared services VPC. The application has the required IAM permissions, but `GetSecretValue` returns `AccessDenied` after the secret's resource policy is restricted to the centralized endpoint.

**Example 6: Secrets Manager resource policy**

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


## 7. Forward access sessions: Secrets Manager and KMS

EC2 applications use IAM instance profile roles to retrieve secrets stored in AWS Secrets Manager in the same account. Both the IAM principals and the Secrets Manager resources belong to an account in the same AWS Organization, and the applications access Secrets Manager through an interface VPC endpoint. After a security policy rollout, some `GetSecretValue` calls return `AccessDenied`, although other applications in the same VPC can still successfully send requests to Secrets Manager through the same interface VPC endpoint.

The difference is the encryption key. Secrets encrypted with the AWS managed key `aws/secretsmanager` still work, while secrets encrypted with a customer managed KMS key fail. The customer managed key has a new resource-side network perimeter in its key policy.

**Example 7: KMS key policy that blocks the downstream request**

The following Deny statements illustrate the problematic policy. Replace `o-1234567890` with the actual AWS Organizations ID. These statements are excerpts to incorporate into an otherwise valid KMS key policy with the required Allow permissions; they do not grant access.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyExternalPrincipals",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:PrincipalOrgID": "o-1234567890"
        },
        "Bool": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    },
    {
      "Sid": "DenyOutsideOrgVPCE",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:VpceOrgID": "o-1234567890"
        },
        "Bool": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

The EC2 application reaches Secrets Manager through its endpoint, but Secrets Manager then calls KMS on the caller's behalf using a **forward access session (FAS)**. That downstream service-to-service KMS request does not traverse the workload's KMS interface endpoint and does not inherit the original request's VPC endpoint context.

In the downstream request, `aws:VpceOrgID` is absent. The `StringNotEqualsIfExists` condition matches absent keys in a Deny. The `aws:PrincipalIsAWSService` exception does not help because FAS uses the original principal's authorization context rather than a direct AWS service principal. The resulting explicit Deny prevents decryption. The AWS managed key is unaffected because this customer managed key policy is not attached to it.

### Key policy allowing forward access sessions

The revised Deny statements preserve the organization and endpoint perimeter for the illustrated direct requests while exempting requests made using FAS from the endpoint-origin Deny:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyExternalPrincipals",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:PrincipalOrgID": "o-1234567890"
        },
        "Bool": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    },
    {
      "Sid": "DenyOutsideOrgVPCEExceptFAS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:VpceOrgID": "o-1234567890"
        },
        "BoolIfExists": {
          "aws:PrincipalIsAWSService": "false",
          "aws:ViaAWSService": "false"
        }
      }
    }
  ]
}
```

`aws:ViaAWSService` distinguishes service-to-service calls on behalf of a principal from direct AWS service-principal calls. A FAS exemption is not a blanket authorization: the principal still needs the applicable KMS permissions and the key policy must permit access. Consider using `kms:ViaService` and appropriately scoped principals, resources, and encryption context to constrain permitted service-mediated decrypt operations. Validate service support for `aws:VpceOrgID` before relying on it.

**AWS references**
- [Forward access sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html)
- [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [KMS condition keys](https://docs.aws.amazon.com/kms/latest/developerguide/conditions-kms.html)
- [Secrets Manager encryption and decryption](https://docs.aws.amazon.com/secretsmanager/latest/userguide/security-encryption.html)


---

These examples include complete JSON for the specific endpoint-policy examples documented above; other scenarios may still require additional policies or environment-specific statements. For broader documentation, see [AWS official references](aws-references.md).
