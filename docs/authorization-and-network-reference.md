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

## Worked diagnostic: SQS workload in us-east-1, queue in us-west-2

**Given:** workload runs in `us-east-1`, an SQS interface endpoint for `com.amazonaws.us-east-1.sqs` exists, and the application calls a queue URL in `us-west-2`.

1. **Check the actual queue URL and SDK Region.** For a queue URL containing `sqs.us-west-2.amazonaws.com`, confirm whether the SDK is configured for `us-west-2` or uses a custom endpoint. Do not assume the `us-east-1` interface endpoint captures this call.
2. **Inspect the endpoint's service and DNS entries** with the `describe-vpc-endpoints` command below. Its `ServiceName` must match the intended service, and the private-DNS mapping must cover the hostname the client actually uses.
3. **Resolve both hostnames from inside the workload**:

```bash
getent ahostsv4 sqs.us-east-1.amazonaws.com
getent ahostsv4 sqs.us-west-2.amazonaws.com
```

4. **Compare addresses** with the endpoint ENI private IPs. It is possible for the first hostname to resolve to the local VPCE ENIs while the second does not. That distinction matters more than the endpoint's existence.
5. **Inspect the actual connection destination**, including any proxy. A successful SQS API call alone does not prove it used the local VPCE.
6. **Interpret:** if the request used a different path, a denial or Allow in the `us-east-1` endpoint policy does not govern it. If an explicit supported cross-Region endpoint configuration is involved, inspect its service Region, DNS names, and request path separately.

### Concrete ways to find the client's endpoint choice

For AWS CLI/botocore-based diagnostics, run a **read-only** request with `--debug` from the same runtime and credentials, and inspect the request URL in the debug output:

```bash
aws sqs get-queue-attributes --region us-west-2 \
  --queue-url https://sqs.us-west-2.amazonaws.com/123456789012/example \
  --attribute-names QueueArn --debug 2> /tmp/sqs-debug.log
```

**Warning:** debug logs may contain sensitive request metadata, headers, or signed request details. Store securely and redact before sharing. A CLI diagnostic is only representative if it uses the application's **same Region, endpoint override, proxy, and DNS context**; otherwise inspect the actual application's SDK configuration or connection telemetry.

For Python/boto3, a simple diagnostic of the configured endpoint (not proof of network traversal) is:

```python
import boto3
client = boto3.client("sqs", region_name="us-west-2")
print("SDK region:", client.meta.region_name)
print("SDK endpoint:", client.meta.endpoint_url)
```

If the application uses a custom `endpoint_url`, pass that same override when reproducing. Do not log credentials or signed headers.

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

### Inspect interface endpoint security groups

First obtain the ENI security-group IDs with `describe-network-interfaces` (step 2). Then:

```bash
aws ec2 describe-security-groups --region us-east-1 \
  --group-ids sg-EXAMPLE \
  --query 'SecurityGroups[].{Id:GroupId,Inbound:IpPermissions,Outbound:IpPermissionsEgress}' \
  --output json
```

Check inbound TCP 443 from the workload's source CIDR or security group, plus workload egress and NACLs. A permitted security-group rule proves reachability is *possible*, not that a particular request traversed the endpoint.

### Check gateway prefix-list association explicitly

After identifying the effective route table for the workload subnet, look for a route whose `DestinationPrefixListId` corresponds to the regional S3 or DynamoDB managed prefix list and whose `VpcEndpointId` is the expected endpoint. To inspect available managed prefix lists:

```bash
aws ec2 describe-managed-prefix-lists --region us-east-1 \
  --filters Name=prefix-list-name,Values=com.amazonaws.us-east-1.s3 \
  --query 'PrefixLists[].{Id:PrefixListId,Name:PrefixListName}' \
  --output json
```

A prefix-list route in **another subnet's** route table is insufficient. A gateway endpoint is regional; do not assume traffic to an S3 bucket in another Region uses this route without checking the actual destination and S3 endpoint behavior.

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
