# Authorization and network-path reference

This is a companion reference for COM315, not an additional segment of the 15-minute introduction. For the endpoint-type taxonomy, see [endpoint types](endpoint-types.md); for incident questions, see [troubleshooting](troubleshooting.md).

## First determine whether the endpoint policy applies

A VPC endpoint policy constrains **requests that actually traverse that endpoint**. Deploying an endpoint does not force all requests to the service through it.

- **Interface endpoints:** clients connect to endpoint network-interface IP addresses. With private DNS enabled for a supported service, the usual service hostname can resolve to those private addresses inside the relevant DNS context. Endpoint-specific DNS names can also be used. Verify the actual hostname, resolver view, DNS answer, and network path; do not assume private DNS applies to every client or endpoint.
- **Gateway endpoints:** supported S3/DynamoDB traffic uses route-table entries associated with the endpoint. Verify the effective route table and the actual service destination.
- **Security groups:** for interface endpoints, endpoint ENI security groups control network reachability, not IAM authorization.
- **Alternative paths:** an application might use a public endpoint, another VPC endpoint, a proxy, or a different service hostname. A policy on one endpoint does not govern requests that bypass it.

## Authorization controls are not a five-way literal AND formula

| Control | Question to ask | Important qualification |
| --- | --- | --- |
| IAM identity policy | What permissions are granted to the calling identity? | Resource-based policies can grant permissions under specific circumstances; identity-policy Allow is not universally required in every authorization path. |
| Permissions boundary | What is the maximum identity-based permission scope? | Interactions with resource-based grants depend on the principal type and grant target. |
| SCP | Does an AWS Organizations guardrail limit this principal's permissions? | SCPs do not grant permissions; applicability depends on account/principal context. |
| RCP | Does an Organizations resource-side guardrail limit access? | RCPs do not grant permissions; applicability depends on resource/account/service support. |
| Resource-based policy | Does the resource allow or deny the request? | Some services require or support resource policies; cross-account access has additional requirements. |
| VPC endpoint policy | Does this endpoint permit the traversing request? | It never independently grants access and is irrelevant when the request does not use that endpoint. |

An **applicable explicit Deny** takes precedence. An endpoint-policy Allow does not override a denial elsewhere. But it is inaccurate to say every successful request needs a separate Allow in each of SCP, RCP, IAM, endpoint policy, and resource policy. There is also no universal debugging evaluation order of “SCP → RCP → IAM → endpoint → resource.”

## Complementary network-origin restrictions

A resource policy can use supported keys such as `aws:SourceVpce` to constrain requests **at the resource side** to an approved endpoint. This is distinct from attaching an endpoint policy. Check whether the key is present in the relevant request context and account for service-mediated access before applying broad explicit denies.

## Practical verification

1. Identify the actual service API action, resource ARN, and signing principal.
2. Verify whether the request reached the intended endpoint (DNS, routes, endpoint type).
3. Review the endpoint policy's Principal, Action, Resource, and Condition matching.
4. Inspect other **applicable** authorization controls; do not assume all listed controls apply.
5. Use service logs and CloudTrail where available; absence of a record does not by itself prove a particular path or policy decision.

## AWS references

- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Policy evaluation for requests within a single account](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html)
- [VPC endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)
- [AWS global condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [AWS PrivateLink access to AWS services](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)

Review service-specific behavior before applying any pattern in production.
