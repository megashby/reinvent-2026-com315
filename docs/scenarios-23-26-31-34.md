# COM315 scenario reference: slides 23–26 and 31–34

Companion technical notes for the draft slide deck (reviewed 2026-11-08). These are illustrative examples, **not production-ready policies**. Replace placeholders, confirm service support, and test in the target environment.

## Slides 23–24 — Unsigned S3 bootstrap download

**Setup:** EC2 instance profile in the organization; S3 gateway endpoint; endpoint policy scopes access to organization principals and resources. `aws s3 cp s3://example-bucket/bootstrap.sh .` signs with resolved AWS credentials, whereas plain `curl https://example-bucket.s3.amazonaws.com/bootstrap.sh` does not automatically sign with the instance profile. The latter is an unsigned request and cannot satisfy `aws:PrincipalOrgID`.

**Policy shown on slide 24:** The exception statement is named `AllowBootstrapWithoutOrgContext` (formerly `AllowAnonymousBootstrapDownload`). The narrow second Allow uses `Null: {"aws:PrincipalOrgID":"true"}` for a single object. **Important:** this does *not* mean “anonymous only”: it also matches authenticated principals for whom the organization key is absent (including external principals). The slide's speaker notes should explicitly say this exception is not limited to anonymous callers. An endpoint-policy Allow alone cannot make a private object publicly readable; S3 bucket/object authorization and Block Public Access still matter. Prefer signed bootstrap requests; if an exception is necessary, assess exposure and explicitly authorize only the intended object and caller pattern.

**Verify:** the S3 bucket's Region matches the gateway endpoint's Region; the relevant route table is associated; the S3 request actually traverses the endpoint; the CLI command has permissions and the unsigned request does not.

## Slides 25–26 — Third-party registry and S3 presigned URLs

An image pull from a third-party registry may involve a redirect to an S3 presigned URL. The effective S3 signing identity is the principal that created the presigned URL, not automatically the ECS task execution role. A restrictive S3 endpoint policy can therefore deny an otherwise approved download. Slide 26's narrowly scoped `aws:PrincipalAccount` exception illustrates the idea.

**Critical prerequisite:** an arbitrary third-party registry's S3 URL does *not* necessarily traverse the customer's S3 gateway endpoint. Gateway endpoints are regional, use destination-specific routing, and apply only when the request actually takes that path. For the demo, explicitly establish that the registry redirects to an S3 bucket in the relevant Region and that the task's S3 request traverses the gateway endpoint. Otherwise, investigate NAT/internet egress, DNS, registry connectivity, and bucket authorization instead. Do not conflate a direct third-party registry pull with ECR pull-through cache or normal ECR layer downloads (which have distinct ECR and S3 dependencies).

**Policy caveat:** a bucket ARN plus `aws:PrincipalAccount` constrains the exception, but the URL's actual signer account and target bucket must be confirmed from the integration; never assume them. Verify any `aws:ResourceOrgID` conditions are supported and present for the relevant request.

## Slides 31–32 — Centralized Secrets Manager interface endpoint

**Setup:** workload in an application VPC; interface endpoint in a shared-services VPC; private routing, security groups, and DNS must all work. A Secrets Manager secret resource policy denies `GetSecretValue` if `aws:SourceVpce` is not the approved endpoint ID. If the workload resolves the standard Secrets Manager hostname to a non-endpoint address and can reach the public service endpoint through an alternate path, the request lacks the approved `aws:SourceVpce` and the resource-policy Deny applies. The endpoint policy is not evaluated if the request bypasses the endpoint.

**Important prerequisites:** the application VPC does not automatically inherit another VPC's interface endpoint private DNS. Establish the cross-VPC DNS resolution mechanism (for example Route 53 Resolver/private hosted zone), connectivity, and a working public egress path for the failure demonstration. A DNS misconfiguration with *no* alternate network path normally produces a connectivity failure, not Secrets Manager `AccessDenied`. The slide 32 `StringNotEquals` Deny is consistent with denying a missing or different `aws:SourceVpce` value. Confirm the secret policy has a separate valid Allow and other required authorization.

## Slides 33–34 — Secrets Manager to KMS via FAS

**Setup:** EC2 role in the organization calls Secrets Manager through its interface endpoint. Secrets encrypted under the AWS managed key `aws/secretsmanager` continue working; those under a customer-managed KMS key fail after a new explicit Deny in the CMK key policy. Secrets Manager's downstream KMS call uses a forward access session (FAS), not the customer's KMS interface endpoint. The original IAM principal's organization context is available, but the original VPC endpoint's network context is not forwarded. In FAS, `aws:PrincipalIsAWSService` is false and `aws:ViaAWSService` is true. A Deny using `StringNotEqualsIfExists` on `aws:VpceOrgID` matches when that key is absent.

**Slide 33 has two alternative broken policies.** They are alternatives, not cumulative key-policy statements: one exempts direct service principals using `aws:PrincipalIsAWSService`; the other explicitly scopes its VPCE Deny to `aws:PrincipalOrgID`. Both also include a separate external-principal Deny and both can deny the org principal's downstream FAS request. The second variant's external-principal Deny (without a direct-service exception) also denies direct AWS service principals lacking org context, potentially breaking unrelated integrations.

**Slide 34 selects the fix using `aws:ViaAWSService`:**
- Keep the external-principal Deny (`StringNotEqualsIfExists aws:PrincipalOrgID`, plus `aws:PrincipalIsAWSService=false`) to enforce the identity perimeter.
- In the VPCE Deny, retain `StringNotEqualsIfExists aws:VpceOrgID` and `aws:PrincipalIsAWSService=false`, and add `BoolIfExists: {"aws:ViaAWSService":"false"}`. Thus a downstream FAS request does not match this network Deny.
- This **removes a Deny**, not grants `kms:Decrypt`. Key policy, IAM authorization, and any other restrictions must still permit access. Consider a narrower `kms:ViaService` constraint where applicable, and validate the relevant KMS request context in CloudTrail.
- `o-1234` on slides is a **shortened teaching placeholder**, not a valid full AWS Organizations ID.

**Expected outcomes (assuming other permissions):** internal direct request through org-owned VPCE: not denied; internal direct request outside: denied; external IAM principal: denied; org principal's FAS request: denied before fix, not denied by these statements after fix. Direct service principals need their own deliberately reviewed authorization path.

## Teaching pattern and validation

Across scenarios, investigate **WHO signs**, **WHAT action/resource is targeted**, and **ENDPOINT PATH**. Separate *an endpoint policy denying a request that traverses the endpoint* from *a resource policy denying a request that bypasses it*. An explicit Deny always wins over Allow; a condition key absent from the request may change evaluation, especially with negated operators and `IfExists`.

Before publishing: validate policies using real AWS Organizations IDs, service/action condition-key support, CloudTrail request details, and tests covering internal, external, service principal, FAS, signed, unsigned, correct-path and bypass-path requests.
