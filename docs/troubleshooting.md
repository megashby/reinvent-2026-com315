# Troubleshooting scoped VPC endpoints

**Start with one failing request, not a generic checklist.** Record its timestamp, service, exact hostname, SDK Region, API action, resource ARN/Region, caller, and error/request ID. Run network checks **inside the workload's actual DNS and network context**. A VPCE policy only evaluates traffic that uses that endpoint.

## 1. Is this the endpoint the request uses?

| What to check | Concrete procedure | What a mismatch means |
| --- | --- | --- |
| Actual API URL | Inspect SDK client configuration, endpoint override, proxy variables, and service request/debug logs | Looking up a different hostname cannot prove this request's path |
| Region | Compare SDK Region, service hostname Region, target resource Region, VPCE Region and `ServiceName` | Local private DNS does not automatically intercept another Region's standard hostname; supported cross-Region endpoint configurations need separate validation |
| Interface endpoint DNS | From workload, `getent ahostsv4 sqs.us-east-1.amazonaws.com` (substitute **actual** hostname); compare with private IPs of endpoint ENIs from EC2 API | If IPs differ, check private DNS, resolver forwarding, hostname variants, VPC, proxies, and endpoint-specific DNS |
| Interface endpoint connectivity | Check endpoint ENI SG inbound 443, client egress, NACLs; correlate VPC Flow Logs with destination ENI IPs and test time | DNS pointing to ENIs alone does not prove the request connected |
| Gateway endpoint routing | Find workload subnet's effective route table (explicit association or VPC main), check regional S3/DynamoDB prefix-list route to `vpce-...` | A route on a different subnet's table does not establish traversal |
| Request evidence | Correlate request ID, endpoint path evidence and, **where supported**, CloudTrail `vpcEndpointId` | Missing fields are not universal proof of bypass |

**SQS example:** workload in `us-east-1` uses `https://sqs.us-west-2.amazonaws.com/...`, while VPCE service is `com.amazonaws.us-east-1.sqs`. Test **both** regional DNS names from the workload. Do not assume the us-east-1 endpoint policy applies to a us-west-2 request.

For cross-Region issues, compare the actual request hostname and Region with the endpoint service name and Region, then verify DNS resolution and traffic to endpoint ENIs from the workload environment. Do not infer endpoint traversal from an endpoint's existence alone.

## 2. If it traverses the endpoint, what was evaluated?

| Question | Concrete evidence | Common trap |
| --- | --- | --- |
| WHO signs the request? | Run `aws sts get-caller-identity` **with the test client's credentials**, then confirm actual service-request signer via service/SDK evidence | The instance/task role does not automatically sign anonymous HTTP or presigned-URL requests |
| WHAT action? | Map API operation to IAM action in [service authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html) | CLI operation names and IAM action names can differ (e.g. `ListObjectsV2` uses `s3:ListBucket`) |
| WHAT resource? | Capture actual ARN, owner/account, and Region; distinguish bucket ARN from object ARN | Resource ownership may not match the account running the workload |
| Condition keys? | Inspect exact `StringEquals`, `StringNotEquals`, `IfExists`, and `Null` conditions; confirm key applicability to that request | A missing org key is not a value of “outside org”; negated operators and `IfExists` can match unexpectedly |
| Other controls? | Compare applicable IAM identity/resource policies, SCPs, RCPs, permissions boundaries, and endpoint policy | There is no universal fixed SCP→RCP→IAM→VPCE→resource evaluation order; explicit Deny wins where applicable |

### CloudTrail network activity events

Enable network activity events in the VPC endpoint owner's account to investigate supported API requests through its endpoints, including requests signed by external accounts. Unlike ordinary management or data events, these records provide endpoint-owner visibility. A recorded `VpceAccessDenied` identifies an endpoint policy rejection, rather than a generic authorization failure.

In CloudTrail, edit a trail's network activity event settings and select the relevant service. For S3 endpoint denials, an illustrative advanced event selector is:

```json
{
  "Name": "S3 endpoint denials",
  "FieldSelectors": [
    {
      "Field": "eventCategory",
      "Equals": [
        "NetworkActivity"
      ]
    },
    {
      "Field": "eventSource",
      "Equals": [
        "s3.amazonaws.com"
      ]
    },
    {
      "Field": "errorCode",
      "Equals": [
        "VpceAccessDenied"
      ]
    }
  ]
}
```

### IAM Access Troubleshooter (November 2026)

For supported access-denied responses containing an authorization ID, use IAM Access Troubleshooter to inspect the recorded authorization context and policy evaluation results, including VPC endpoint authorization checks and endpoint policies where supported. Follow the console link in the error or retrieve the details using a supported AWS CLI version:

```bash
aws iam-toolbox get-request-authorization-details \\
    --region us-east-1 \\
    --authorization-id <authorization-id>
```

Use the Region associated with the authorization ID and appropriate permissions. This complements WHO / WHAT / HOW investigation: inspect the actual principal, action, resource, evaluated context and policy results rather than assuming the workload identity or policy responsible. It does not establish DNS or routing behavior for requests that never reach authorization.

Coverage is limited by service, API, Region and request type. Anonymous requests and service-on-behalf-of requests are excluded; cross-organization visibility is restricted. Do not assume the S3, Secrets Manager, KMS FAS or API Gateway examples in this session produce usable authorization IDs. Consult the [current AWS documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied-authorization-id.html) for eligibility and supported operations. Continue using CloudTrail network activity events, DNS and network evidence where appropriate.

CloudTrail network activity events also gained caller-identity filtering in July 2026. Where supported, use the documented identity selectors to narrow logging to relevant callers; avoid filtering out unexpected external identities during initial troubleshooting. See [network activity event configuration](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-network-events-with-cloudtrail.html).

## 3. Isolate the failure safely

1. Choose a **known-good** and a **failing** request with the same network path and as few changed variables as possible.
2. Verify independent IAM/resource permissions before attributing a 403 to the VPCE policy.
3. Record which policy statement would match the actual principal/action/resource/context. A policy simulator may not reproduce endpoint-path context; do not treat simulation as proof of VPCE behavior.
4. Reproduce in nonproduction with representative identities and dependencies. Avoid broad production Deny experiments.
5. Before changing a VPCE policy, save the current policy via `aws ec2 describe-vpc-endpoints --query 'VpcEndpoints[0].PolicyDocument'`; restore with `aws ec2 modify-vpc-endpoint --policy-document file://saved.json` after validating the saved file and endpoint ID. Confirm that the saved policy belongs to the intended endpoint and that the test includes an explicit rollback procedure.
6. Check application dependencies and re-test success *and* denial paths after the change. There is **no native VPCE policy audit-only mode**.

## Capture for incident notes

| Field | Value |
|---|---|
| UTC timestamp / request ID / error | |
| Workload VPC, subnet, resolver, proxy | |
| SDK Region, actual request hostname, resource Region | |
| Endpoint ID, type, Region, service name | |
| DNS result / endpoint ENI IP or gateway prefix-list route | |
| Actual signer / principal and account | |
| IAM action / resource ARN and owner | |
| Relevant condition keys and statement IDs | |
| Other applicable policy layers | |
| Test result, rollback and owner | |

**Limitations:** Flow Logs indicate network traffic, not authorization outcomes. CloudTrail coverage and endpoint fields vary by service and event. Validate the exact service and API rather than treating missing evidence as conclusive.
