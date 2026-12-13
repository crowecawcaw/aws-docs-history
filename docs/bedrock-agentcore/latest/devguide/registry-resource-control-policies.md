

# Resource control policies for AWS Agent Registry

Resource control policies (RCPs) are an AWS Organizations policy type that sets the maximum permissions available for resources in your organization. You attach an RCP to the organization root, an organizational unit (OU), or an account. Use one RCP to limit access to the AWS Agent Registry registries and records in every member account below it. You do not need to change each registry or each RAM resource share.

Use RCPs to apply the same guardrails to every registry, including registries that you share with other accounts through AWS Resource Access Manager (RAM). For example, you can deny principals outside your organization access to your registries, even if someone shares a registry with an account outside your organization. For more information, see [Resource control policies (RCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) in the * AWS Organizations User Guide*.

RCPs for AWS Agent Registry use the `agent-registry` service prefix. For the RCPs that apply to Amazon Bedrock AgentCore resources, which use the `bedrock-agentcore` prefix, see [Resource control policies for Amazon Bedrock AgentCore](resource-control-policies.md).

**Topics**
+ [Compare RCPs with other policy types](#registry-rcp-compare)
+ [Considerations](#registry-rcp-considerations)
+ [Example RCPs for AWS Agent Registry](#registry-rcp-examples)

## Compare RCPs with other policy types
<a name="registry-rcp-compare"></a>

Choose a policy type based on what you want to control. The following table compares RCPs with the other policy types that control access to AWS Agent Registry resources.


| Policy type | What it applies to | Use it to | 
| --- | --- | --- | 
| Resource control policy (RCP) | Requests to registries and records in your member accounts, including requests from principals in other accounts that use a RAM share. | Set organization-wide limits on access to your registries, whatever your RAM shares allow. | 
| Service control policy (SCP) | Requests that IAM principals in your member accounts make. | Set organization-wide limits on what your IAM principals can do. See [Service control policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) in the * AWS Organizations User Guide*. | 
| Resource-based policy | Requests to one registry from principals in the accounts that the registry is shared with. | Grant other accounts access to one registry. AWS Agent Registry supports resource-based policies only through RAM: RAM creates and manages the policy from the managed permission that you choose. See [Sharing a registry across accounts with AWS RAM](registry-cross-account-sharing.md). | 

## Considerations
<a name="registry-rcp-considerations"></a>

Before you attach an RCP, review how RCPs work with AWS Agent Registry.
+ RCPs do not grant permissions. They only set the maximum permissions available. You still need identity-based policies, and a RAM share for access from other accounts.
+ An RCP limits what a RAM share grants. When a principal in another account uses a shared registry, AWS Agent Registry evaluates the RCPs of the registry owner’s account. A deny in those RCPs applies even if the managed permission of the share allows the action.
+ An RCP affects the registries in the member accounts under the root, OU, or account where you attach it. For more information, see [RCP effects on permissions](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html#rcp-effects-on-permissions) in the * AWS Organizations User Guide*.
+ An RCP never affects registries in the management account, even when you attach it to the organization root. This includes an organization-scoped registry that you create in the management account. For more information about organization-scoped registries, see [Using AWS Agent Registry with AWS Organizations](registry-organizations.md).
+ RCPs apply to both control plane actions, such as `GetRegistry` and `CreateRegistryRecord`, and data plane actions, such as `SearchDiscoverableRegistryRecords`.
+ Registry and record actions apply to a registry ARN or a record ARN. For example, `CreateRegistryRecord`, `ListRegistryRecords`, `ListDiscoverableRegistryRecords`, and `SearchDiscoverableRegistryRecords` apply to the registry ARN. `GetRegistryRecord` applies to the record ARN. To cover a registry and all of its records in one statement, list both `arn:aws:agent-registry:{{region}}:{{account-id}}:registry/{{registry-id}} ` and `arn:aws:agent-registry:{{region}}:{{account-id}}:registry/{{registry-id}}/record/*`, or use `"Resource": "*"`. `ListRegistries` doesn’t apply to a resource, so only `"Resource": "*"` covers it. The examples on this page use `"Resource": "*"` so that they cover every resource. For the resource types of each action, see [Actions defined by AWS Agent Registry](https://docs.aws.amazon.com/service-authorization/latest/reference/list_agent-registry.html#list_agent-registry-actions-as-permissions) in the *Service Authorization Reference*.
+ Every RCP statement uses a wildcard principal, `"Principal": "*"`. AWS Organizations does not accept any other principal in an RCP. Use conditions to choose which requests a statement applies to.
+ A condition key that is absent from the request changes how a condition evaluates. Negated operators such as `StringNotEquals`, and operators with the `IfExists` suffix, evaluate to true when the key is absent. To limit a statement to requests that include a key, add a `Null` condition for that key. For more information, see [IAM JSON policy elements: Condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html) in the *IAM User Guide*.
+ To keep AWS services that act as service principals from being denied, add `"BoolIfExists": {"aws:PrincipalIsAWSService": "false"}` to statements that deny by account or organization.
+ For a registry that uses `CUSTOM_JWT` authorization, RCPs don’t control bearer-token requests that arrive through the public endpoint. AWS Agent Registry validates the token instead of evaluating IAM policies. To control these requests, use the registry’s JWT authorizer configuration.
+  AWS Agent Registry evaluates a bearer-token request that arrives through an interface VPC endpoint as an anonymous principal. If RCPs apply to these requests, the first example on this page denies them and the second example denies their record reads, even for bearer-token clients that run in the registry owner’s account. Test your RCPs with these callers before you attach them.
+ RCPs for AWS Agent Registry don’t apply to public search, which uses the `agent-discovery` service prefix (`agent-discovery:SearchPublicRecords`). Records that you promote to public discovery stay in public search. For more information, see [Public discovery](registry-public-discovery.md).
+ When an RCP denies a request, the `AccessDeniedException` message usually names the RCP, for example `with an explicit deny in a resource control policy: arn:aws:organizations::111122223333:policy/o-exampleorgid/resource_control_policy/p-examplepolicyid`. Some operations, such as `BatchGetDiscoverableRegistryRecord`, return a message that doesn’t name the policy.
+ Test an RCP on a test account or organizational unit before you attach it to the organization root. To find requests that an RCP denies, review AWS CloudTrail logs for access denied errors. Data plane actions such as `SearchDiscoverableRegistryRecords`, `ListDiscoverableRegistryRecords`, `BatchGetDiscoverableRegistryRecord`, and `InvokeRegistryMcp` are data events, which CloudTrail doesn’t log by default. To find their denials, enable data events on a trail. For more information, see [Data events](registry-cloudtrail-integration.md#registry-cloudtrail-data-events).

## Example RCPs for AWS Agent Registry
<a name="registry-rcp-examples"></a>

The following examples show common RCPs for AWS Agent Registry.

**Important**  
Each example uses `"Principal": "*"` because RCPs require a wildcard principal. Each statement only denies access, and its conditions select the requests that it denies. An RCP never grants access to any caller.

### Example: Block principals outside your organization
<a name="registry-rcp-example-identity-perimeter"></a>

The following RCP keeps principals outside your organization from using your AWS Agent Registry resources, such as registries, records, and Publishers.

It denies AWS Agent Registry requests from principals outside your organization, including principals in accounts that you share a registry or Publisher with through RAM. Principals in your organization keep the access that their policies and RAM shares grant. The `BoolIfExists` condition exempts requests that AWS services make as service principals.

Replace {{o-exampleorgid}} with your organization ID. Use the following JSON RCP:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EnforceRegistryIdentityPerimeter",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "agent-registry:*",
            "Resource": "*",
            "Condition": {
                "StringNotEqualsIfExists": {
                    "aws:PrincipalOrgID": "o-exampleorgid"
                },
                "BoolIfExists": {
                    "aws:PrincipalIsAWSService": "false"
                }
            }
        }
    ]
}
```

### Example: Block record reads from other accounts
<a name="registry-rcp-example-owner-only-reads"></a>

The following RCP keeps other accounts from listing, searching, or getting the records in your registries.

It denies the discovery actions, `ListRegistryRecords`, and `GetRegistryRecord` for principals in any account other than the account that owns the registry. Denying `GetDiscoverableRegistryRecord` also denies `BatchGetDiscoverableRegistryRecord`. Each search, list, and batch get tool on the registry’s MCP endpoint needs the permission for the matching action, so the RCP also denies these tools. The RCP doesn’t cover record tags (`ListTagsForResource`), bearer-token requests through the public endpoint, or public search. Other accounts that you share a registry with can still call the other actions that their RAM share allows, such as `GetRegistry`. If the share allows record changes, the `UpdateRegistryRecord` response still returns the record. To block these changes too, use the next example. The `${aws:ResourceAccount}` policy variable resolves to the account that owns the registry, so one statement covers every registry in every member account.

Use the following JSON RCP:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "OwnerAccountOnlyRecordReads",
            "Effect": "Deny",
            "Principal": "*",
            "Action": [
                "agent-registry:ListDiscoverableRegistryRecords",
                "agent-registry:SearchDiscoverableRegistryRecords",
                "agent-registry:GetDiscoverableRegistryRecord",
                "agent-registry:ListRegistryRecords",
                "agent-registry:GetRegistryRecord"
            ],
            "Resource": "*",
            "Condition": {
                "StringNotEqualsIfExists": {
                    "aws:PrincipalAccount": "${aws:ResourceAccount}"
                },
                "BoolIfExists": {
                    "aws:PrincipalIsAWSService": "false"
                }
            }
        }
    ]
}
```

### Example: Block record changes from other accounts
<a name="registry-rcp-example-block-cross-account-writes"></a>

The following RCP prevents other accounts from creating, updating, submitting, changing the status of, or deleting records in your registries.

It denies these actions for principals in any account other than the account that owns the registry, whatever managed permission the RAM share grants. Principals in the owner account can still make these changes. The RCP doesn’t cover Publisher associations, such as `AssociatePublisher`.

Use the following JSON RCP:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "BlockCrossAccountRecordWrites",
            "Effect": "Deny",
            "Principal": "*",
            "Action": [
                "agent-registry:CreateRegistryRecord",
                "agent-registry:UpdateRegistryRecord",
                "agent-registry:DeleteRegistryRecord",
                "agent-registry:SubmitRegistryRecordForApproval",
                "agent-registry:UpdateRegistryRecordStatus"
            ],
            "Resource": "*",
            "Condition": {
                "StringNotEqualsIfExists": {
                    "aws:PrincipalAccount": "${aws:ResourceAccount}"
                },
                "BoolIfExists": {
                    "aws:PrincipalIsAWSService": "false"
                }
            }
        }
    ]
}
```

### Example: Block a principal
<a name="registry-rcp-example-block-principal"></a>

The following RCP blocks one IAM role from using your AWS Agent Registry resources.

It denies AWS Agent Registry requests from a specific role, for example a role whose credentials were exposed. The role loses access to AWS Agent Registry resources in every member account that the RCP applies to, including registries and Publishers that you share with the role’s account through RAM.

Replace {{arn:aws:iam::444455556666:role/Admin}} with the ARN of the role to block. Use the following JSON RCP:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "BlockRegistryPrincipal",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "agent-registry:*",
            "Resource": "*",
            "Condition": {
                "ArnLike": {
                    "aws:PrincipalArn": "arn:aws:iam::444455556666:role/Admin"
                }
            }
        }
    ]
}
```

For record-level access control within a shared registry, see [Condition keys for fine-grained record access](registry-cross-account-sharing.md#registry-cross-account-condition-keys).