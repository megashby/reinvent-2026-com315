# Verify which VPC endpoint a request actually uses

COM315 operational reference. **Do not infer endpoint usage merely because a VPCE exists, private DNS is enabled, or a request succeeds.** Run checks from the actual workload network and DNS context (container/pod/instance), not only from a laptop. This guide focuses on supported AWS-service interface and S3/DynamoDB gateway endpoints; see [endpoint types](endpoint-types.md) for other types.

## 1. Record the exact request before testing DNS

Capture these independently:

| Check | What to record | Why it matters |
| --- | --- | --- |
| API destination | Actual URL/hostname and port used by the SDK or client, including any `endpoint_url` / custom endpoint override | DNS checks against a *different* hostname prove nothing |
| Client Region | SDK `region`, `AWS_REGION` / `AWS_DEFAULT_REGION`, profile/config, and any per-client override | SDKs can choose a different regional endpoint than expected |
| Service endpoint Region | Region encoded in the hostname (when present), or endpoint-specific DNS name | The service API hostname can differ from the resource's Region |
| Target resource | ARN and Region where applicable (for SQS, the queue URL includes its Region) | Resource Region and service endpoint Region are separate facts |
| VPCE | ID, VPC, Region, service name, type, private-DNS setting, subnet ENIs / route-table associations | An endpoint in one Region is not automatically the path for calls to another |
| Workload context | VPC/subnet, effective route table, DNS resolver, proxy settings | Determines the actual path |

**SQS example:** if the queue URL is `https://sqs.us-west-2.amazonaws.com/123456789012/example`, but the workload's interface endpoint is for `com.amazonaws.us-east-1.sqs`, do not assume the request traverses that us-east-1 endpoint. Check the actual endpoint selection and whether a supported, explicitly configured cross-Region access pattern exists. Merely enabling private DNS for the us-east-1 SQS endpoint does not redirect the ordinary us-west-2 regional hostname to it.

**Regional endpoint rule of thumb:** when relying on AWS-managed private DNS for an AWS service interface endpoint, verify that the application uses the service's **standard regional hostname for the endpoint's service/Region** (for example `sqs.us-east-1.amazonaws.com` for a typical us-east-1 SQS interface endpoint), rather than a different Region's hostname, a global/legacy alias, or a custom URL. Endpoint-specific VPCE DNS names are an alternative and should be evaluated separately. Some services have special endpoint naming or cross-Region capabilities; consult their documentation instead of assuming one universal hostname pattern.

## 2. Inspect the endpoint configuration

From an operator shell with read access:

```bash
aws ec2 describe-vpc-endpoints --region us-east-1 \
  --vpc-endpoint-ids vpce-0123456789abcdef0 \
  --query 'VpcEndpoints[].{Id:VpcEndpointId,Type:VpcEndpointType,Service:ServiceName,State:State,PrivateDns:PrivateDnsEnabled,Vpc:VpcId,Subnets:SubnetIds,ENIs:NetworkInterfaceIds,Routes:RouteTableIds,DNS:DnsEntries}' \
  --output json
```

Confirm the endpoint is available, its **ServiceName** matches the service being called, and its **Region** matches the intended regional path. For interface endpoints, inspect the returned DNS entries and ENIs. For gateway endpoints, inspect associated route tables. Do not interpret `PrivateDnsEnabled: true` as proof that a specific request used the endpoint.

For interface ENI addresses:

```bash
aws ec2 describe-network-interfaces --region us-east-1 \
  --network-interface-ids eni-EXAMPLE1 eni-EXAMPLE2 \
  --query 'NetworkInterfaces[].{ENI:NetworkInterfaceId,Subnet:SubnetId,PrivateIPs:PrivateIpAddresses[].PrivateIpAddress,Groups:Groups[].GroupId}' \
  --output json
```

Replace the example IDs with the actual IDs from the previous command.

## 3. Verify DNS from the workload itself (interface endpoints)

```bash
# Execute in the actual container/pod/instance network namespace.
getent ahostsv4 sqs.us-east-1.amazonaws.com
# Or, if installed:
dig +short sqs.us-east-1.amazonaws.com
```

Compare the resolved IPs with the endpoint ENI private IPs from step 2. For the normal private-DNS path, they should correspond to the intended endpoint ENIs. If they do not, investigate:

- Is private DNS enabled for this interface endpoint, and does the service support it?
- Is the client using the **same regional hostname** you tested, or an overridden URL?
- Is the workload using the VPC resolver or a custom/on-premises resolver without the required forwarding rules?
- Is the workload in a different VPC, network namespace, or DNS context?
- Is the SDK using a FIPS, dual-stack, global, legacy, or other service-specific hostname?
- Is an HTTP(S) proxy handling the request? If so, the proxy's DNS and network path may determine endpoint usage.

**Important:** DNS resolving to private IPs is strong evidence of the intended destination, but is not conclusive evidence that the actual application request reached the endpoint. Check network connection/flow evidence as well. Conversely, an endpoint-specific DNS hostname can use the endpoint even when the standard service hostname does not resolve privately.

## 4. Verify the route or network path

**Interface endpoint:** Check that the workload can reach the endpoint ENI IPs on the required port (usually TCP 443), that the endpoint ENI security group allows inbound traffic from the workload, and that the workload's egress rules, NACLs, and any intervening network path permit it. Interface endpoint traffic is not selected by a special gateway-style route-table target. If possible, inspect **VPC Flow Logs** for traffic from the workload ENI to the endpoint ENI IPs/port during the test window. Flow logs support path confirmation but do not identify the IAM authorization result.

**Gateway endpoint (S3/DynamoDB):** Identify the workload subnet's effective route table and check for the relevant AWS-managed prefix-list destination with target `vpce-...`. A gateway endpoint only influences traffic routed through associated route tables; an endpoint attached to another subnet's route table is not proof for this workload.

```bash
aws ec2 describe-route-tables --region us-east-1 \
  --filters Name=vpc-id,Values=vpc-EXAMPLE \
  --query 'RouteTables[].{Id:RouteTableId,Associations:Associations,Routes:Routes}' \
  --output json
```

Check the route table explicitly associated with the workload subnet; if none, use the VPC's main route table. Verify the S3/DynamoDB prefix-list route and its VPCE target. Also verify the application is using the service hostname/Region whose IP destinations match that route. An S3 bucket being in another Region can lead to redirects or different endpoint selection; confirm the *actual API destination* rather than assuming a local gateway endpoint is used. S3 interface/gateway endpoint coexistence and DNS options can also change the path.

## 5. Corroborate with a request, not just configuration

1. Trigger **one known request** from the workload, recording timestamp, request ID, service, action, and target resource.
2. Check the actual client destination hostname/URL and the DNS resolution in that workload context.
3. For interface endpoints, compare the destination IP and VPC Flow Logs against the VPCE ENI IPs. For gateway endpoints, corroborate the subnet route table and matching service destination.
4. Where the service exposes it, inspect request context such as `vpcEndpointId` / `sourceVpce` in supported logs or CloudTrail records. **These fields are not universally present**; absence alone does not establish bypass.
5. If safe in a nonproduction test, compare a tightly scoped allowed request with a deliberately disallowed endpoint-policy request, holding the caller, resource permissions, DNS, and path constant. Do not use a broad production deny as a diagnostic.

### Decision table

| Observation | Interpretation / next check |
| --- | --- |
| SDK calls a different Region's standard hostname | Local endpoint private DNS normally does not intercept it; inspect explicit cross-Region endpoint support/configuration or another path |
| Standard regional hostname resolves to VPCE ENI IPs | DNS points to the endpoint; corroborate actual connection and policy context |
| Hostname resolves to public IPs | This DNS lookup is not using the expected private-DNS mapping; check client hostname, resolver, and overrides |
| VPCE exists, but gateway route is absent from workload subnet's effective route table | That subnet is not using the gateway endpoint via that route |
| VPCE policy changes but request behavior does not | Could be a bypass, nonmatching request, cached connection, or other authorization layer; investigate before concluding |
| CloudTrail event lacks endpoint ID | Inconclusive unless the service/event is documented to supply that field |

## 6. Then troubleshoot authorization

Once endpoint traversal is established, compare **actual** principal, API action, resource ARN, and context keys with the endpoint policy. Verify that `aws:PrincipalOrgID`, `aws:ResourceOrgID`, and related keys are available for the particular request; an absent key can change condition matching. Inspect applicable IAM identity policies, resource policies, SCPs, RCPs, and permissions boundaries as needed.

Do **not** model authorization as a literal `SCP ∩ RCP ∩ IAM ∩ endpoint policy ∩ resource policy` formula: policy types have different applicability and evaluation rules. An applicable explicit Deny wins; an endpoint-policy Allow never grants otherwise unauthorized access. Nor is there a universal fixed evaluation order.

A resource-side `aws:SourceVpce` condition, when supported, is a **different** control from an endpoint policy. Broad Deny statements using this key can block requests whose context does not include the expected endpoint, including some service-mediated operations. See [policy patterns](endpoint-policy-patterns.md) and [troubleshooting checklist](troubleshooting.md).

## Official AWS references

- [Control access using VPC endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)
- [Access AWS services through PrivateLink (interface endpoint DNS)](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)
- [Gateway endpoints for S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [Gateway endpoints for DynamoDB](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html)
- [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)

**Scope:** The commands use placeholders. Verify service-specific hostname, Region, logging, and cross-Region behavior before treating any one observation as conclusive.
