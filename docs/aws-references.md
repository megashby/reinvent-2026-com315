# AWS official references

Curated starting points for COM315. Confirm service-specific support and current behavior in the linked documentation before implementing controls.

## VPC endpoints and PrivateLink
- [Understanding the five VPC endpoint types, including VPC Lattice](endpoint-types.md) — gateway, interface, Gateway Load Balancer, resource, and service-network endpoints; how PrivateLink fits in.
- [Control access to VPC endpoints using endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)
- [Share your services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html)

## IAM and policy condition keys
- [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

## Data perimeter examples
- [AWS sample data perimeter policies](https://github.com/aws-samples/data-perimeter-policy-examples)
- [VPC endpoint policy examples](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/vpc_endpoint_policies)

## Topics to expand before publishing
- Service-specific endpoint policy support and limitations
- AWS-owned Systems Manager documents and parameters
- S3 request signing and presigned URLs
- Private DNS behavior for API Gateway interface endpoints
- CloudTrail and endpoint-policy troubleshooting references
