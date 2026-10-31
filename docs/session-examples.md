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

**Slide scenario.** An ECS workload in a private subnet uses scoped ECR and S3 endpoints. Approved ECR repositories and required S3 image-layer resources are accounted for. An image pull from an external registry, such as quay.io, fails after the S3 endpoint's principal scope is tightened.

**Why the request may differ.** The slide describes an external registry that serves image content through S3 presigned URLs. The signature embedded in a presigned URL represents the credentials used to generate that URL, not automatically the ECS task execution role. If the download traverses the S3 endpoint, the endpoint policy evaluates the S3 request context associated with that signed URL. A principal restricted to the organization's identities may reject it.

**Boundary of the example.** This is a scenario-specific dependency, not a claim that every external registry uses S3 or that all external image pulls traverse the VPC's S3 endpoint. The registry's delivery path and the actual network route matter.

**AWS references**
- [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Amazon ECR VPC endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [S3 gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [IAM global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)

## 3. Unexpected network paths: API Gateway private DNS

**Slide scenario.** An application calls an internal private API and a partner's public Regional API Gateway API. After adding an `execute-api` interface endpoint with private DNS enabled, the internal API works but requests to the partner API's default `execute-api` hostname fail.

**Why the network path changes.** Enabling private DNS for the `execute-api` endpoint changes name resolution for the service's standard hostname within the VPC. A request intended for a public API Gateway endpoint can instead resolve to the private interface endpoint. API Gateway documents that with private DNS enabled on the VPC endpoint, you cannot access public APIs through their default `execute-api` endpoints from that VPC. The endpoint policy is not necessarily the source of the failure: DNS and endpoint routing can change which API endpoint receives the request.

**What this illustrates.** Private DNS configuration can affect unrelated consumers of the same AWS service hostname, even when the application code and target URL have not changed.

**AWS references**
- [Create a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html)
- [Invoke a private API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-api-test-invoke-url.html)
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)

## 4. Custom PrivateLink integrations: resource endpoints and VPC Lattice

**Slide scenario (draft).** The architecture contrasts a client VPC accessing resources such as RDS, IP targets, or DNS targets through a resource endpoint and resource gateway, with a service-network design using VPC Lattice and a VPC association.

**Key distinction.** Resource endpoints and service-network endpoints are different VPC endpoint types from the AWS service API interface endpoints discussed in the endpoint-policy examples. Do not assume that an AWS API endpoint policy is the access-control mechanism for these connectivity patterns. The slide calls out resource gateway configuration, security groups, and VPC Lattice authorization as relevant controls. A VPC association to a service network is also distinct from creating a service-network VPC endpoint.

**Status.** The deck currently contains an architecture comparison but not a complete request/failure narrative. This section should be refined once the whiteboarding example is finalized.

**AWS references**
- [VPC endpoint types](https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html)
- [VPC Lattice service networks](https://docs.aws.amazon.com/vpc-lattice/latest/ug/service-networks.html)
- [Access service networks through PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-service-networks.html)
- [Endpoint types comparison](endpoint-types.md)

## 5. Shared environments

**Slide status: outline only.** The deck names a multitenant/shared VPC example, with Kenneth identified on the slide, but does not yet provide the request flow, policy example, or outcome. This section is reserved for the agreed scenario rather than presenting an invented implementation.

**Relevant starting points**
- [VPC sharing](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html)
- [IAM global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [VPC endpoint policy controls](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)

---

These are session companion explanations, not complete policy templates. For broader documentation, see [AWS official references](aws-references.md).
