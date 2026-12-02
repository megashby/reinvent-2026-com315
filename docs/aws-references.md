# AWS official references

Curated AWS documentation and examples for COM315. Endpoint policy support and condition-key availability depend on the endpoint, service, action, and request context.

## VPC endpoints and PrivateLink

- [Understanding the five VPC endpoint types, including VPC Lattice](endpoint-types.md): Comparison of gateway, interface, Gateway Load Balancer, resource, and service-network endpoints, including which support the endpoint policy patterns discussed in this session.
- [Control access to VPC endpoints using endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html): Policy fundamentals, default access, and considerations when restricting access through an endpoint.
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html): Interface endpoints for AWS services and their connectivity model.
- [Share your services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html): Provider-side context for custom endpoint services, which differ from AWS service API endpoints.

## IAM and policy condition keys

- [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html): Reference for keys such as `aws:PrincipalOrgID`, `aws:PrincipalAccount`, `aws:ResourceOrgID`, `aws:ResourceAccount`, `aws:SourceVpc`, `aws:SourceVpce`, and `aws:PrincipalIsAWSService`. Check the documented availability and applicability of each key.
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html): How applicable identity-based, resource-based, and other policy types interact, including explicit denies.
- [IAM policy condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html): String matching, negation, and `IfExists` behavior, which matter when request context keys are absent.
- [IAM policy elements: Principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html): Principal types and representations used in resource-based policies.

## AWS data perimeters

- [AWS data perimeter guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html): Identity, resource, and network perimeter concepts and the policy controls used to implement them.
- [AWS sample data perimeter policies](https://github.com/aws-samples/data-perimeter-policy-examples): AWS-maintained sample policies and supporting guidance.
- [VPC endpoint policy examples](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/vpc_endpoint_policies): Examples to review alongside the service-specific support requirements for endpoint policies.

## Service-specific behavior and dependencies

- [Amazon S3 endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html): Gateway and interface endpoint considerations for S3, including access policies and network paths.
- [DynamoDB gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html): DynamoDB gateway endpoint behavior and policy configuration.
- [Systems Manager VPC endpoints](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html): Systems Manager private connectivity and the service endpoints involved.
- [Amazon ECR interface endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html): ECR API, Docker registry, and related image-pull dependencies.
- [AWS service authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html): Service actions, resource types, and condition keys; use it to check what a service exposes rather than assuming all IAM keys apply.

## Endpoint troubleshooting and observability

- [CloudTrail network activity events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-network-events-with-cloudtrail.html): Configure endpoint-owner logging for supported services and filter endpoint policy rejections with `VpceAccessDenied`.
- [CloudTrail event examples](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-events.html): Network activity event records, including cross-account caller and endpoint-owner context.

- [IAM Access Troubleshooter launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/11/iam-access-troubleshooter/): November 2026 introduction of request authorization diagnostics.
- [Troubleshoot access denied errors using authorization IDs](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied-authorization-id.html): Authorization details, permissions, supported operations and limitations; consult current coverage before relying on endpoint policy diagnostics.

## DNS and private connectivity

- [Amazon API Gateway private APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html): Private API connectivity through interface endpoints and private DNS considerations.
- [VPC interface endpoint DNS names](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html): Endpoint-specific and private DNS behavior for AWS service endpoints.

For example policy approaches related to the session, see [Endpoint policy patterns](endpoint-policy-patterns.md).
