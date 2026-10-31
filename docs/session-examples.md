# Examples from the COM315 session

These notes expand on the examples in the COM315 slides. They focus on the request context, endpoint behavior, and AWS documentation behind each scenario. The presentation is the source for the scenario setup; the linked AWS references provide further technical background.

## 1. Unexpected identities: unsigned S3 bootstrap download

**Slide scenario.** An EC2 instance in a private subnet has an instance profile belonging to the organization's AWS account. It downloads a bootstrap artifact from S3 through a gateway endpoint with an organization-scoped endpoint policy. An AWS CLI download works, but a direct `curl https://example-bucket.s3.amazonaws.com/bootstrap.sh` returns 403.

**Why the requests differ.** The AWS CLI normally obtains credentials from its provider chain and signs the request. A plain `curl` invocation does not automatically obtain the instance profile credentials or sign the request. If the URL does not itself carry authorization, the HTTP request is anonymous, so there is no organization principal context to satisfy `aws:PrincipalOrgID`. The instance's role and network location do not automatically become the request's signing identity.

**What this illustrates.** A policy evaluates the principal on the actual request, not the identity attached to the compute environment. The slide's preferred approach is to use a properly signed download rather than broadly exempt anonymous requests.

**AWS references**
- [S3 request authentication](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html)
- [AWS CLI credential provider chain](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)
- [IAM global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)

## 2. Unexpected identities: external container registry and S3 presigned URLs

**Slide scenario.** An ECS workload in a private subnet uses VPC endpoints for Amazon S3, ECR API (`ecr.api`), and ECR Docker Registry (`ecr.dkr`), with endpoint policies scoped to identities and resources belonging to the AWS Organization. Approved ECR repositories and required S3 image-layer resources are accounted for. An image pull from an external registry, such as quay.io, fails after the S3 endpoint's principal scope is tightened.

**Why the request may differ.** The slide describes an external registry that serves image content through S3 presigned URLs. The signature embedded in a presigned URL represents the credentials used to generate that URL, not automatically the ECS task execution role. If the download traverses the S3 endpoint, the endpoint policy evaluates the S3 request context associated with that signed URL. A principal restricted to the organization's identities may reject it.

**Boundary of the example.** This is a scenario-specific dependency, not a claim that every external registry uses S3 or that all external image pulls traverse the VPC's S3 endpoint. The registry's delivery path and the actual network route matter.

**AWS references**
- [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Amazon ECR VPC endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [S3 gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [IAM global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)

### How ECR pull-through cache changes the policy requirements

This example assumes a **direct pull** from the external registry, not an ECR pull-through cache. If the team instead configures an Amazon ECR pull-through cache rule for a supported upstream registry, the workload pulls from a repository URI in **its own ECR private registry**. Amazon ECR retrieves and caches the upstream image, so the workload no longer needs to make the same direct registry download request or follow that registry's S3 presigned URL. This changes the requests that traverse the workload VPC's endpoints.

For the **VPC endpoint policies**, the workload's ECR API (`ecr.api`) and Docker Registry (`ecr.dkr`) requests can be scoped to approved organizational principals and the relevant repositories in its ECR registry, subject to the actions and resource types each endpoint supports. The **S3 endpoint policy** still needs to allow the AWS-owned S3 image-layer resources used by ECR (`arn:aws:s3:::prod-<region>-starport-layer-bucket/*` (replace `<region>` with the AWS Region, for example `us-east-1`)). A blanket resource-organization condition without an appropriate exception could break ECR image-layer downloads, even though the cached ECR repository belongs to the organization. The external registry's S3 signing identity is no longer the identity involved in a direct download through the workload's S3 endpoint.

For **IAM and ECR permissions**, the pulling principal needs its ordinary ECR pull permissions plus `ecr:BatchImportUpstreamImage` to import an upstream image when needed, and `ecr:CreateRepository` if the cache repository does not yet exist. The applicable ECR endpoint policy must also not block required ECR requests that traverse it. ECR pull-through cache uses its own service-linked role for the upstream synchronization; don't assume that the workload's task execution role directly signs the upstream registry requests.

**First-pull caveat:** AWS documents that the first pull through a cache rule can require an internet route when using ECR interface VPC endpoints, even though subsequent cached pulls do not. This is a separate connectivity requirement from endpoint-policy authorization.

**AWS references**
- [Sync an upstream registry with Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html)
- [IAM permissions for pull-through cache](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache-iam.html)
- [Amazon ECR VPC endpoints and first-pull considerations](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [Using VPC endpoint policies to control Amazon ECR access](https://aws.amazon.com/blogs/containers/using-vpc-endpoint-policies-to-control-amazon-ecr-access/)

## 3. Unexpected network paths: API Gateway private DNS

**Slide scenario.** An application calls an internal private API and a partner's public Regional API Gateway API. After adding an `execute-api` interface endpoint with private DNS enabled, the internal API works but requests to the partner API's default `execute-api` hostname fail.

**Why the network path changes.** Enabling private DNS for the `execute-api` endpoint changes name resolution for the service's standard hostname within the VPC. A request intended for a public API Gateway endpoint can instead resolve to the private interface endpoint. API Gateway documents that with private DNS enabled on the VPC endpoint, you cannot access public APIs through their default `execute-api` endpoints from that VPC. The endpoint policy is not necessarily the source of the failure: DNS and endpoint routing can change which API endpoint receives the request.

**What this illustrates.** Private DNS configuration can affect unrelated consumers of the same AWS service hostname, even when the application code and target URL have not changed.

**AWS references**
- [Create a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html)
- [Invoke a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-api-test-invoke-url.html)
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)

---

These are session companion explanations, not complete policy templates. For broader documentation, see [AWS official references](aws-references.md).
