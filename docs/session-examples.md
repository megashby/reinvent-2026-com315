# Examples from the COM315 session

These standalone examples explain the request context, endpoint behavior, policy JSON, troubleshooting steps, and relevant AWS documentation for selected COM315 scenarios. Some data-plane operations are not evaluated by VPC endpoint policies; the policies below apply only to requests traversing endpoints that support them. Scenario numbers follow the current presentation. This guide covers five selected scenarios from the chalk talk. Replace illustrative identifiers with your own values and validate permissions and service-specific behavior before applying any policy.

## 1. Unexpected identities and resources: external S3 bootstrap download

**Scenario.** An EC2 instance in a private subnet has an instance profile belonging to our AWS Organization. During initialization, user data downloads `bootstrap.sh` from an S3 bucket owned by an account **outside our organization**, in the same Region, through an S3 gateway endpoint. After applying an organization-scoped endpoint policy, new instances fail to bootstrap when a plain `wget` download receives `403 AccessDenied`; existing instances are unaffected.

**Why the request fails.** A plain `wget` invocation does not automatically retrieve instance profile credentials or sign the request. Without URL-based authorization, this S3 request is anonymous and has no `aws:PrincipalOrgID` context (**WHO**). The external S3 bucket also does not satisfy our organization's `aws:ResourceOrgID` requirement (**WHAT**). Because the bucket is in the same Region and the route table directs S3 traffic through the gateway endpoint, the endpoint policy evaluates the request (**HOW**).

**What this illustrates.** The endpoint policy evaluates the actual request's principal and resource, not the identity attached to the EC2 instance. An approved external bootstrap object requires an explicit exception to both organizational restrictions. Prefer a signed, least-privilege retrieval mechanism where practical, but signing as our instance role alone would not make an external bucket satisfy `aws:ResourceOrgID`.

**Example 1: S3 gateway VPC endpoint policy.** It allows organization principals to access organization resources and adds a narrowly object-scoped exception for the approved external bootstrap script.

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
      "Resource": "arn:aws:s3:::external-bootstrap-bucket/bootstrap.sh"
    }
  ]
}
```

**Technical behavior.** The first statement matches signed requests from principals in the specified AWS Organization to resources with the matching resource-organization context. The second statement allows `s3:GetObject` through this endpoint for the single approved external object without requiring either organization condition. **This exception is not anonymous-only:** any principal otherwise authorized to retrieve that object can match the endpoint statement. The external bucket owner must independently allow the download, and S3 Block Public Access and other applicable controls still apply. If the download is intentionally unsigned, the bucket must permit the relevant anonymous access. Prefer authenticated, tightly scoped retrieval when feasible. Replace `<my-org-id>` with a real `o-` organization ID and validate policy conditions before deployment.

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

## 3. Forward access sessions: Secrets Manager and KMS

EC2 applications use instance profile IAM roles to retrieve Secrets Manager secrets in the same AWS account, which belongs to the AWS Organization. The applications call Secrets Manager through a Secrets Manager interface VPC endpoint. After a security policy rollout, some applications receive `AccessDenied` when calling the Secrets Manager `GetSecretValue` API. Other applications in the same VPC continue to retrieve secrets successfully. Both the successful and failed `GetSecretValue` requests reach Secrets Manager through the same Secrets Manager interface VPC endpoint.

The differentiating factor is the KMS key used to encrypt each secret. Requests for secrets encrypted with the AWS managed KMS key `aws/secretsmanager` succeed, while requests for secrets encrypted with the affected customer managed KMS key fail. As part of the security policy rollout mentioned above, the security team added an explicit Deny to the customer managed KMS key policy to enforce an organization-owned VPC endpoint requirement for KMS decrypt requests.

**Scenario 3: KMS key policy that blocks the downstream request**

The following two Deny statements illustrate the key-policy change that causes the failure. The first denies `kms:Decrypt` for principals outside the organization, except direct AWS service principals. The second denies `kms:Decrypt` when the request does not come through a VPC endpoint owned by the organization, again excepting direct AWS service principals. `o-1234567890` is a placeholder for the AWS Organizations ID. This JSON contains only the relevant Deny statements, not a complete deployable key policy; the key also requires appropriate Allow statements.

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

The EC2 application sends `GetSecretValue` through the Secrets Manager interface VPC endpoint. To decrypt a secret encrypted with the customer managed key, Secrets Manager makes a downstream `kms:Decrypt` request to KMS on behalf of the original EC2 role using a **forward access session (FAS)**. That Secrets Manager-to-KMS request does not traverse the application's KMS interface VPC endpoint, even if one exists in the VPC. It also does not carry the VPC endpoint context from the original `GetSecretValue` request.

For the downstream `kms:Decrypt` request, `aws:VpceOrgID` is absent because the request did not arrive through an organizational VPC endpoint. In an explicit Deny statement, `StringNotEqualsIfExists` evaluates to true when the key is absent. The `aws:PrincipalIsAWSService` condition also evaluates to `false` for this FAS request: Secrets Manager is acting on behalf of the EC2 role, not calling as a direct AWS service principal. Both conditions in `DenyOutsideOrgVPCE` therefore match, and KMS denies decryption. Secrets encrypted with `aws/secretsmanager` remain accessible in this scenario because the new Deny was added only to the customer managed key's policy.

### Second attempt: restricting the endpoint Deny to organization principals

A second policy attempt changes the conditions without resolving the failure. It removes the direct AWS service-principal exception from `DenyExternalPrincipals` and replaces the endpoint Deny with `DenyOrgPrincipalsOutsideOrgVPCE`. That second statement explicitly selects principals in the organization and denies their `kms:Decrypt` requests when `aws:VpceOrgID` does not match the organization.

**Scenario 3: Revised KMS key policy that still blocks the downstream request**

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
        }
      }
    },
    {
      "Sid": "DenyOrgPrincipalsOutsideOrgVPCE",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-1234567890"
        },
        "StringNotEqualsIfExists": {
          "aws:VpceOrgID": "o-1234567890"
        }
      }
    }
  ]
}
```

The FAS request still carries the original EC2 role's organization context, so `aws:PrincipalOrgID` matches the organization. But the downstream Secrets Manager-to-KMS request still has no `aws:VpceOrgID`. Both conditions of `DenyOrgPrincipalsOutsideOrgVPCE` therefore match, and the explicit Deny still blocks `kms:Decrypt`. Restricting the Deny to organization principals does not distinguish direct calls through a VPC endpoint from FAS calls made on those principals' behalf.

As with the first policy, this JSON shows only the relevant Deny statements, not the Allow permissions required in a deployable KMS key policy.

### Key policy allowing forward access sessions

Compared with the initial policy, the final policy restores the direct AWS service-principal exception in `DenyExternalPrincipals` that the second attempt removed. It also adds an `aws:ViaAWSService` check to the VPC endpoint Deny so that this particular Deny applies only when the request is neither a direct AWS service-principal request nor a FAS request. Direct requests by IAM principals still need to satisfy the organizational VPC endpoint condition:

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

For a FAS request, `aws:ViaAWSService` is `true`, so the revised `DenyOutsideOrgVPCEExceptFAS` statement does not deny it. `aws:PrincipalIsAWSService` instead identifies requests made directly by AWS service principals; it does not identify FAS requests. This exception removes one explicit Deny, but does **not** grant `kms:Decrypt`: the EC2 role still needs applicable IAM permissions, and the KMS key policy must allow the operation. Where appropriate, constrain service-mediated decrypts with `kms:ViaService` and carefully scoped principals and encryption context. Confirm `aws:VpceOrgID` support for the service and request path before relying on that condition.

The following table summarizes the two explicit Deny statements for `kms:Decrypt`. It assumes the organization ID is replaced with the actual organization ID and the relevant context keys are supported. A request that is not denied still requires applicable Allow permissions.

| Request context | Identity Deny | Network Deny | Result |
| --- | --- | --- | --- |
| In-org IAM role via in-org VPCE | No | No | Not denied |
| In-org IAM role via public endpoint | No | Yes | Denied |
| In-org IAM role via external VPCE | No | Yes | Denied |
| External IAM role via in-org VPCE | Yes | No | Denied |
| In-org IAM role via Secrets Manager FAS | No | No | Not denied |
| External IAM role via Secrets Manager FAS | Yes | No | Denied |
| Direct AWS service principal | No | No | Not denied |

The FAS exception is not specific to Secrets Manager: it excludes any FAS request from the network Deny, but the identity Deny still applies to the original IAM principal. For this example, the downstream request has `aws:PrincipalOrgID` set to the original role's organization, `aws:PrincipalIsAWSService` set to `false`, `aws:ViaAWSService` set to `true`, and no `aws:VpceOrgID`. Direct AWS service-principal exceptions may also require confused deputy protections where applicable. These statements constrain only `kms:Decrypt`, not every KMS operation.

### Narrowing the network exception to Secrets Manager

The preceding policy illustrates the generic FAS mechanism. If Secrets Manager is the only intended service-mediated dependency, replace the generic FAS exception with the KMS-specific `kms:ViaService` condition. For example, assuming us-east-1:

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
      "Sid": "DenyOutsideOrgVPCEExceptSecretsManager",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:VpceOrgID": "o-1234567890",
          "kms:ViaService": "secretsmanager.us-east-1.amazonaws.com"
        },
        "BoolIfExists": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

The two negated string conditions in the network Deny are ANDed. A direct IAM request outside an approved endpoint has no `kms:ViaService` and remains denied. A Secrets Manager FAS request in us-east-1 matches the approved service, so the network Deny does not apply; other FAS requests without approved endpoint context remain denied. The identity Deny is unchanged, as is the separate direct AWS service-principal exception. This is not a Secrets Manager-only key: direct IAM requests through approved endpoints can still be authorized. These are Deny statements for `kms:Decrypt` only, not a complete key policy. Substitute the actual organization ID and service Region, and retain appropriate Allow permissions. See [kms:ViaService](https://docs.aws.amazon.com/kms/latest/developerguide/conditions-kms.html#conditions-kms-via-service) and [Secrets Manager encryption](https://docs.aws.amazon.com/secretsmanager/latest/userguide/security-encryption.html).

| Request context | Generic FAS exception | Secrets Manager-specific exception |
| --- | --- | --- |
| In-org role through in-org VPCE | Not denied | Not denied |
| In-org role through public endpoint | Denied | Denied |
| In-org role via Secrets Manager FAS in us-east-1 | Not denied | Not denied |
| In-org role via other FAS without approved VPCE context | Not denied | Denied |
| External role via Secrets Manager FAS | Denied | Denied |
| Direct AWS service principal | Not denied | Not denied |

**AWS references**
- [Forward access sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html)
- [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [KMS condition keys](https://docs.aws.amazon.com/kms/latest/developerguide/conditions-kms.html)
- [Secrets Manager encryption and decryption](https://docs.aws.amazon.com/secretsmanager/latest/userguide/security-encryption.html)


---

These examples reproduce the relevant illustrative policy JSON, but some examples contain only Deny statements and are not complete deployable authorization policies. Other scenarios may require additional permissions, policies, and environment-specific statements. For broader documentation, see [AWS official references](aws-references.md).
## 4. Unexpected network paths: API Gateway private DNS

An EC2 orders application in a private subnet in **US East (N. Virginia), `us-east-1`**, calls two REST APIs: our organization's **private** API Gateway order-processing API and an independent partner's **public Regional** API Gateway fulfillment API. A second EC2 deployment in **Asia Pacific (Sydney), `ap-southeast-2`**, calls only the same partner API.

To improve our security posture, we introduce a `com.amazonaws.us-east-1.execute-api` interface VPC endpoint in the US application VPC with the VPC endpoint policy below to enforce our AWS Organization security perimeter. We enable private DNS for the endpoint. This change is intended to tighten access controls, but it also changes how `execute-api` hostnames resolve inside the VPC.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrgPrincipalsToOrgResources",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-1234567890",
          "aws:ResourceOrgID": "o-1234567890"
        }
      }
    }
  ]
}
```

The internal order-processing API works, but the partner API call from us-east-1 EC2 fails. APAC continues to call the partner successfully.

### Example inventory

| Component | Region | Identifier / hostname |
| --- | --- | --- |
| US orders EC2 application | `us-east-1` | Private subnet in US application VPC |
| Internal private REST API | `us-east-1` | API ID `a1b2c3d4e5`, stage `prod` |
| US interface VPC endpoint | `us-east-1` | `vpce-0abc123def4567890`, service `com.amazonaws.us-east-1.execute-api` |
| Partner public Regional REST API | `us-east-1` | API ID `p9q8r7s6t5`, stage `prod` |
| APAC EC2 application | `ap-southeast-2` | Calls the US-hosted partner API; no APAC private API Gateway |

**Original application requests:**

```bash
# us-east-1 EC2 -> our internal private order-processing API (works before the fix)
curl "https://a1b2c3d4e5.execute-api.us-east-1.amazonaws.com/prod/orders"

# us-east-1 EC2 -> partner's public fulfillment API (fails because private DNS routes the request through the organization-scoped VPCE)
curl "https://p9q8r7s6t5.execute-api.us-east-1.amazonaws.com/prod/shipments"

# APAC EC2 -> same US-hosted partner public API (works)
curl "https://p9q8r7s6t5.execute-api.us-east-1.amazonaws.com/prod/shipments"
```

The examples omit application authentication headers and assume the requests otherwise have valid API authorization. All API IDs and VPCE IDs are fictional.

### Why US fails while APAC works

With private DNS enabled for the US `execute-api` VPCE, the default `*.execute-api.us-east-1.amazonaws.com` API Gateway hostnames resolve to the **private IP addresses of the US VPCE** from that VPC. This affects the partner's default hostname as well as our internal API hostname. The US partner request is directed to the VPCE instead of the public Regional API endpoint. A public Regional API cannot be invoked through this private API Gateway endpoint path; an endpoint policy change alone does not fix the DNS routing problem.

The APAC application resolves the partner's `us-east-1` hostname publicly and reaches it through its configured outbound internet path. An `execute-api` endpoint's private DNS is regional: an endpoint in `ap-southeast-2` does not automatically override `execute-api.us-east-1.amazonaws.com`.

**Troubleshoot from the actual workload environment:** confirm the exact URL, DNS resolver, VPC, and outbound path before attributing a failure to endpoint policy.

```bash
# Run on us-east-1 EC2 and APAC EC2; compare the returned addresses.
getent ahostsv4 p9q8r7s6t5.execute-api.us-east-1.amazonaws.com

# On us-east-1 EC2, also inspect our internal API hostname.
getent ahostsv4 a1b2c3d4e5.execute-api.us-east-1.amazonaws.com

# Inspect the US endpoint's actual DNS entries, private-DNS setting, and ENIs.
aws ec2 describe-vpc-endpoints --region us-east-1 \
  --vpc-endpoint-ids vpce-0abc123def4567890 \
  --query 'VpcEndpoints[0].{PrivateDnsEnabled:PrivateDnsEnabled,DnsEntries:DnsEntries,NetworkInterfaceIds:NetworkInterfaceIds,PolicyDocument:PolicyDocument}'
```

Compare DNS results with the VPCE ENIs' private IP addresses. DNS results are evidence of resolution, not by themselves proof of a completed connection. Check the endpoint ENI security group, application egress, proxy configuration, flow logs, and relevant API Gateway response details as needed.

### Resolution: disable broad private DNS and explicitly invoke our private API

**1. Disable private DNS on the US `execute-api` endpoint.** Keep the interface VPCE, its endpoint policy, and the private API's resource policy. In the VPC console, modify `vpce-0abc123def4567890` and turn off **Enable private DNS names**. The equivalent CLI operation is:

```bash
aws ec2 modify-vpc-endpoint \
  --region us-east-1 \
  --vpc-endpoint-id vpce-0abc123def4567890 \
  --no-private-dns-enabled
```

**2. Update only the US application's internal API invocation.** Find the **actual Regional VPCE-specific DNS name** under the endpoint's DNS entries. For illustration, suppose AWS returns:

```text
vpce-0abc123def4567890-abc12345.execute-api.us-east-1.vpce.amazonaws.com
```

The VPCE-specific hostname identifies **which endpoint** receives the HTTPS request. It does not, on its own, identify **which private REST API** to invoke. Supply our internal API ID in the `x-apigw-api-id` request header:

```bash
curl \
  "https://vpce-0abc123def4567890-abc12345.execute-api.us-east-1.vpce.amazonaws.com/prod/orders" \
  -H "x-apigw-api-id: a1b2c3d4e5"
```

Here, `vpce-0abc123def4567890` is the **interface endpoint ID**, `abc12345` is an **illustrative AWS-generated DNS suffix** (copy the real hostname from AWS), and `a1b2c3d4e5` is the **private API Gateway REST API ID**. The `/prod/orders` path selects the API stage and resource. Use normal authentication/authorization for the private API in addition to this routing header.

**3. Leave the partner invocation unchanged.** With US VPCE private DNS disabled, the partner's original hostname resolves publicly again:

```bash
curl "https://p9q8r7s6t5.execute-api.us-east-1.amazonaws.com/prod/shipments"
```

us-east-1 EC2 still needs a working outbound path to the public API, for example NAT from its private subnet. The partner does **not** change its API, hostname, or configuration. APAC requires **no change**.

### Before and after

| Request from | Before | After |
| --- | --- | --- |
| US -> private orders API | Original API hostname resolves to US VPCE; works | VPCE-specific hostname **plus `x-apigw-api-id`**; works |
| US -> public partner API | Partner hostname resolves to US VPCE; fails | Original partner hostname resolves publicly; uses NAT/internet egress |
| APAC -> public partner API | Public resolution; works | Unchanged; works |

**Security boundary:** This DNS fix does not relax authorization. The US VPCE policy must still allow the intended private API invocation, and the private REST API resource policy should continue restricting access to the approved VPCE (for example with `aws:SourceVpce`). The caller must also satisfy the API's configured authorization. VPCE policies govern requests that actually traverse the VPCE; they do not control the partner request once it uses the public path.

**Operating at scale:** Multiple authorized private REST APIs in the same Region can use the same `execute-api` VPCE-specific hostname, with each request identifying its intended API. This avoids per-API private DNS mappings, but application configuration, endpoint policy scope, and API resource policies still need lifecycle management.

**Validation:** After the change, verify from us-east-1 EC2 that (a) the internal request using the VPCE hostname and API ID succeeds, (b) the partner hostname no longer resolves to the US endpoint ENI addresses, and (c) the unchanged partner request succeeds through the expected public egress path. Verify APAC partner calls remain successful. Use actual AWS-generated DNS names and replace all illustrative identifiers.

**AWS references**
- [Create a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html)
- [Invoke a private API in API Gateway (VPCE-specific DNS and API ID header)](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-api-test-invoke-url.html)
- [API Gateway resource policies for private APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-resource-policies-aws-condition-keys.html)
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)

## 5. Centralized interface endpoints: Secrets Manager and DNS

An EC2 application in a workload VPC accesses Secrets Manager through an interface endpoint hosted in a shared services VPC. The application has the required IAM permissions, but `GetSecretValue` returns `AccessDenied` after the secret's resource policy is restricted to the centralized endpoint.

**Scenario 5: Secrets Manager resource policy**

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
| `secretsmanager.us-east-1.amazonaws.com` (zone apex) | A (Alias) | Regional DNS name of the centralized Secrets Manager interface endpoint, using that endpoint DNS name's Route 53 hosted zone ID as the alias target zone ID |

Create a Route 53 **A alias** record targeting the centralized interface endpoint's actual Regional DNS name and its corresponding hosted zone ID (available in the endpoint's `DnsEntries` from `describe-vpc-endpoints`). Route 53 does **not** permit a CNAME at a hosted zone apex. Do not hardcode endpoint ENI IP addresses. Use the appropriate endpoint DNS entry rather than inventing a DNS name or hosted zone ID.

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


