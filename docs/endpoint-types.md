# Understanding VPC endpoint types

AWS VPC endpoints are not interchangeable. This session concentrates on scoped endpoint policies for AWS service access, but AWS also offers endpoint types for network appliances, individual VPC resources, and VPC Lattice service networks.

## The five VPC endpoint types

| Type | What it connects to | Connectivity model | What to remember for COM315 |
| --- | --- | --- | --- |
| **Gateway** | Amazon S3 and DynamoDB | Route-table target | Does **not** use AWS PrivateLink; endpoint policies are supported. |
| **Interface** | Supported AWS services, AWS Marketplace/partner services, and custom endpoint services | Private endpoint network interfaces and DNS | The main PrivateLink model for AWS service API access; endpoint-policy support and condition-key behavior vary by service. |
| **Gateway Load Balancer** | Appliance services behind a Gateway Load Balancer | Route-table traffic steering | Built for transparent network inspection; not a substitute for API-level authorization controls. |
| **Resource** | Specific VPC resources exposed through resource configurations, such as IP or DNS targets | Private endpoint connectivity to a resource | Useful for direct TCP resource access; don't assume AWS API endpoint-policy examples apply. |
| **Service network** | A VPC Lattice service network and its associated services/resources | One endpoint can access multiple associated services/resources | Powered by PrivateLink, but authorization and connectivity are governed by the relevant VPC Lattice and endpoint mechanisms, not simply by copying S3 endpoint policy patterns. |

**Important distinction:** AWS describes **five** VPC endpoint types. All except **gateway endpoints** are powered by AWS PrivateLink. A *service-network endpoint* is an actual VPC endpoint type; a *VPC association* to a Lattice service network is a different connectivity mechanism.

## VPC Lattice and PrivateLink: how they fit together

Amazon VPC Lattice organizes application services and resource configurations into service networks. A consumer VPC can reach a service network through a **VPC association** or through a **service-network VPC endpoint** (the latter is powered by AWS PrivateLink). The service-network endpoint can provide access to multiple services and resources from a single endpoint, including connectivity patterns extending from on-premises over private network links.

This session does **not** attempt to teach VPC Lattice routing, service-network authorization policies, or resource configurations in depth. We include them so readers don't assume that every AWS feature with an endpoint uses the same controls as a traditional AWS service interface endpoint.

## Practical questions to ask

1. **What type of endpoint is it?** Gateway, interface, Gateway Load Balancer, resource, or service network?
2. **What is the destination?** An AWS API, an appliance, an individual resource, or a Lattice service network?
3. **Where is authorization evaluated?** Check the specific endpoint type, supported policy features, IAM/resource policies, and (where relevant) VPC Lattice authorization.
4. **How does traffic reach it?** Route tables, DNS, endpoint ENIs, VPC association, or another path?

## Official AWS documentation

- [AWS PrivateLink concepts and endpoint types](https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html) — AWS's taxonomy of endpoint types and their connectivity models.
- [VPC endpoint policy access controls](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) — endpoint-policy mechanics and applicability.
- [Access service networks through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-service-networks.html) — service-network endpoints, DNS, and connectivity.
- [Amazon VPC Lattice service networks](https://docs.aws.amazon.com/vpc-lattice/latest/ug/service-networks.html) — service networks and VPC connectivity options.
- [Manage VPC Lattice service network associations](https://docs.aws.amazon.com/vpc-lattice/latest/ug/service-network-associations.html) — distinguishes VPC associations from service-network VPC endpoints.
- [AWS PrivateLink FAQs](https://aws.amazon.com/privatelink/faqs/) — explicitly identifies the five endpoint types and which use PrivateLink.

> **Scope note:** This is a conceptual comparison, not a feature-support matrix. Before using any endpoint-policy condition key, validate support for the endpoint type, service, and request context.
