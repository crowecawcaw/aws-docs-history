

# How IAM CODA works with IAM

Before you use IAM to manage access to IAM CODA, learn what IAM features are available to use with IAM CODA.


| IAM feature | IAM CODA support | 
| --- | --- | 
| [Identity-based policies](#security_iam_service-with-iam-id-based-policies) |  Yes | 
| [Resource-based policies](#security_iam_service-with-iam-resource-based-policies) |  Partial | 
| [Policy actions](#security_iam_service-with-iam-id-based-policies-actions) |  Yes | 
| [Policy resources](#security_iam_service-with-iam-id-based-policies-resources) |  Yes | 
| [Policy condition keys](#security_iam_service-with-iam-id-based-policies-conditionkeys) |  Yes | 
| [ACLs](#security_iam_service-with-iam-acls) |  No  | 
| [ABAC (tags in policies)](#security_iam_service-with-iam-tags) |  Yes | 
| [Temporary credentials](#security_iam_service-with-iam-roles-tempcreds) |  Yes | 
| [Forward access sessions (FAS)](#security_iam_service-with-iam-principal-permissions) |  Yes | 
| [Service roles](#security_iam_service-with-iam-roles-service) |  No  | 
| [Service-linked roles](#security_iam_service-with-iam-roles-service-linked) |  Yes | 

To get a high-level view of how IAM CODA and other AWS services work with most IAM features, see [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) in the *IAM User Guide*.

## Identity-based policies for IAM CODA
<a name="security_iam_service-with-iam-id-based-policies"></a>

**Supports identity-based policies:** Yes

Identity-based policies are JSON permissions policy documents that you can attach to an identity, such as an IAM user, group of users, or role. These policies control what actions users and roles can perform, on which resources, and under what conditions. To learn how to create an identity-based policy, see [Define custom IAM permissions with customer managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create.html) in the *IAM User Guide*.

With IAM identity-based policies, you can specify allowed or denied actions and resources as well as the conditions under which actions are allowed or denied. To learn about all of the elements that you can use in a JSON policy, see [IAM JSON policy elements reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) in the *IAM User Guide*.

### Identity-based policy examples for IAM CODA
<a name="security_iam_service-with-iam-id-based-policies-examples"></a>

To view examples of IAM CODA identity-based policies, see [Identity-based policy examples for IAM CODA](security_iam_id-based-policy-examples.md).

## Resource-based policies within IAM CODA
<a name="security_iam_service-with-iam-resource-based-policies"></a>

**Supports resource-based policies:** Partial

Resource-based policies are JSON policy documents that you attach to a resource. Examples of resource-based policies are IAM *role trust policies* and Amazon S3 *bucket policies*. In services that support resource-based policies, service administrators can use them to control access to a specific resource. For the resource where the policy is attached, the policy defines what actions a specified principal can perform on that resource and under what conditions. You must [specify a principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html) in a resource-based policy. Principals can include accounts, users, roles, federated users, or AWS services.

To enable cross-account access, you can specify an entire account or IAM entities in another account as the principal in a resource-based policy. For more information, see [Cross account resource access in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html) in the *IAM User Guide*.

IAM CODA supports one type of resource-based policy, the access group resource policy. Every access group has one. The policy controls which principals in the account that owns the access group can perform `coda-access:IssueGrantContext` for the capability grants that are associated with the access group. Other IAM CODA resource types don't support resource-based policies.

An identity-based policy alone doesn't allow `coda-access:IssueGrantContext`. The resource policy of the access group must also allow the principal.

An access group resource policy doesn't enable cross-account access. Principals in other accounts can't use an access group, even if its resource policy names them.

To set the policy, use `PutAccessGroupPolicy`. For more information, see [Set the resource policy](provider-access-groups.md#provider-access-groups-policy). For an example, see [Resource-based policy examples for IAM CODA](security_iam_resource-based-policy-examples.md).

## Policy actions for IAM CODA
<a name="security_iam_service-with-iam-id-based-policies-actions"></a>

**Supports policy actions:** Yes

Administrators can use AWS JSON policies to specify who has access to what. That is, which **principal** can perform **actions** on what **resources**, and under what **conditions**.

The `Action` element of a JSON policy describes the actions that you can use to allow or deny access in a policy. Include actions in a policy to grant permissions to perform the associated operation.

Policy actions in IAM CODA use one of two prefixes. `coda-access` is the prefix for the `IssueGrantContext` action. `coda` is the prefix for all other actions. To see the list of actions, see [Actions defined by AWS IAM CODA](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda.html#list_coda-actions-as-permissions) and [Actions defined by AWS IAM CODA Access](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda-access.html#list_coda-access-actions-as-permissions) in the *Service Authorization Reference*.

To specify multiple actions in a single statement, separate them with commas.

```
"Action": [
    "coda:ListCapabilityGrants",
    "coda-access:IssueGrantContext"
]
```

Some actions require other permissions:
+ `coda:AcceptDelegation` also requires permissions for AWS CloudFormation and IAM actions. For a delegation that targets an organization or organizational units, it also requires permissions for AWS Organizations actions. For the list, see [Permissions for accepting a delegation request](customer-prerequisites.md#customer-prerequisites-accept-permissions).
+ `coda:CreateAccessGroup`, `coda:CreateCapability`, `coda:CreateDelegation`, and `coda:CreatePackage` require `coda:TagResource` when you specify tags.
+ `coda-access:IssueGrantContext` must also be allowed by the resource policy of the access group. To use the grant context, the principal also needs `sts:AssumeRole` and `sts:SetContext` on the role. For more information, see [Prerequisites for operators](operator-prerequisites.md).

To view examples of IAM CODA identity-based policies, see [Identity-based policy examples for IAM CODA](security_iam_id-based-policy-examples.md).

## Policy resources for IAM CODA
<a name="security_iam_service-with-iam-id-based-policies-resources"></a>

**Supports policy resources:** Yes

Administrators can use AWS JSON policies to specify who has access to what. That is, which **principal** can perform **actions** on what **resources**, and under what **conditions**.

The `Resource` JSON policy element specifies the object or objects to which the action applies. As a best practice, specify a resource using its [Amazon Resource Name (ARN)](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html). For actions that don't support resource-level permissions, use a wildcard (\*) to indicate that the statement applies to all resources.

```
"Resource": "*"
```

IAM CODA defines the following resource types. The ARNs don't include an AWS Region.

```
arn:${Partition}:coda::${Account}:access-group/${AccessGroupId}
arn:${Partition}:coda::${Account}:capability/${CapabilityId}
arn:${Partition}:coda::${Account}:capability-grant/${CapabilityGrantId}
arn:${Partition}:coda::${Account}:delegation/${DelegationId}
arn:${Partition}:coda::${Account}:linked-account/${LinkedAccountId}
arn:${Partition}:coda::${Account}:package/${PackageId}
```

The following rules apply when you specify IAM CODA resources in a policy:
+ Resource ARNs use the `coda` service namespace for actions with either prefix.
+ The account ID in the ARN of a delegation is the service provider's account, including in a policy that a customer writes.
+ For AWS managed capabilities, the account in the ARN is `aws`.
+ The resource of the `coda-access:IssueGrantContext` action is the capability grant, not the access group.
+ The `coda:ListAccessGroups`, `coda:ListCapabilities`, `coda:ListCapabilityGrants`, `coda:ListDelegations`, `coda:ListLinkedAccounts`, `coda:ListPackages`, `coda:GetSettings`, and `coda:UpdateSettings` actions don't support resource-level permissions. For those actions, specify `"Resource": "*"`.
+ IAM CODA authorizes the `coda:CreateAccessGroup`, `coda:CreateCapability`, `coda:CreateDelegation`, and `coda:CreatePackage` actions on all resources of the type in your account, so a policy that names one resource ID can't allow them. For those actions, specify `"Resource": "*"` or all resources of the type, for example `arn:aws:coda::111122223333:access-group/*`.

To see the IAM CODA resource types, their ARNs, and the actions that support each resource type, see [Resource types defined by AWS IAM CODA](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda.html#list_coda-resources-for-iam-policies), [Actions defined by AWS IAM CODA](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda.html#list_coda-actions-as-permissions), and [Actions defined by AWS IAM CODA Access](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda-access.html#list_coda-access-actions-as-permissions) in the *Service Authorization Reference*.

To view examples of IAM CODA identity-based policies, see [Identity-based policy examples for IAM CODA](security_iam_id-based-policy-examples.md).

## Policy condition keys for IAM CODA
<a name="security_iam_service-with-iam-id-based-policies-conditionkeys"></a>

**Supports service-specific policy condition keys:** Yes

Administrators can use AWS JSON policies to specify who has access to what. That is, which **principal** can perform **actions** on what **resources**, and under what **conditions**.

The `Condition` element specifies when statements execute based on defined criteria. You can create conditional expressions that use [condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html), such as equals or less than, to match the condition in the policy with values in the request. To see all AWS global condition keys, see [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) in the *IAM User Guide*.

IAM CODA defines condition keys for the `coda-access:IssueGrantContext` action. You can use them in identity-based policies and in access group resource policies. IAM CODA takes each value from the capability grant that the request specifies. The condition keys are as follows:
+ `coda:CapabilityArn` – The ARN of the capability that the capability grant is for.
+ `coda:DelegationArn` – The ARN of the delegation that the capability grant belongs to.
+ `coda:GrantType` – The type of the capability grant, `DELEGATION_AND_ACCESS` or `DELEGATION_ONLY`.
+ `coda:LinkedAccountId` – The ID of the customer account that the capability grant is for.

To see the IAM CODA condition keys, and the actions and resources that support each key, see [Condition keys for AWS IAM CODA](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda.html#list_coda-policy-keys) and [Condition keys for AWS IAM CODA Access](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda-access.html#list_coda-access-policy-keys) in the *Service Authorization Reference*.

You can also use the `aws:RequestTag/{{key-name}}`, `aws:TagKeys`, and `aws:ResourceTag/{{key-name}}` condition keys to control access based on tags. For more information, see [Tagging IAM CODA resources as a service provider](provider-tagging.md).

IAM CODA also adds session context keys to the request that assumes a role in a customer account. The trust policy that IAM CODA creates for the role of a service provider managed capability uses one of these keys, and all of the keys appear in the AWS CloudTrail event for the request. For the keys, see [Context keys in customer CloudTrail logs](logging-using-cloudtrail.md#logging-using-cloudtrail-context-keys).

To view examples of IAM CODA identity-based policies, see [Identity-based policy examples for IAM CODA](security_iam_id-based-policy-examples.md).

## ACLs in IAM CODA
<a name="security_iam_service-with-iam-acls"></a>

**Supports ACLs:** No 

Access control lists (ACLs) control which principals (account members, users, or roles) have permissions to access a resource. ACLs are similar to resource-based policies, although they do not use the JSON policy document format.

## ABAC with IAM CODA
<a name="security_iam_service-with-iam-tags"></a>

**Supports ABAC (tags in policies):** Yes

Attribute-based access control (ABAC) is an authorization strategy that defines permissions based on attributes called tags. You can attach tags to IAM entities and AWS resources, then design ABAC policies to allow operations when the principal's tag matches the tag on the resource.

To control access based on tags, you provide tag information in the [condition element](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html) of a policy using the `aws:ResourceTag/{{key-name}}`, `aws:RequestTag/{{key-name}}`, or `aws:TagKeys` condition keys.

If a service supports all three condition keys for every resource type, then the value is **Yes** for the service. If a service supports all three condition keys for only some resource types, then the value is **Partial**.

For more information about ABAC, see [Define permissions with ABAC authorization](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html) in the *IAM User Guide*. To view a tutorial with steps for setting up ABAC, see [Use attribute-based access control (ABAC)](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_attribute-based-access-control.html) in the *IAM User Guide*.

You can tag access groups, capabilities, capability grants, delegations, linked accounts, and packages. AWS managed capabilities have no tags. For the `coda-access:IssueGrantContext` action, `aws:ResourceTag` conditions are evaluated against the tags of the capability grant, not the tags of the access group.

For more information about tagging IAM CODA resources, see [Tagging IAM CODA resources as a service provider](provider-tagging.md).

## Using temporary credentials with IAM CODA
<a name="security_iam_service-with-iam-roles-tempcreds"></a>

**Supports temporary credentials:** Yes

Temporary credentials provide short-term access to AWS resources and are automatically created when you use federation or switch roles. AWS recommends that you dynamically generate temporary credentials instead of using long-term access keys. For more information, see [Temporary security credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html) and [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) in the *IAM User Guide*.

## Forward access sessions for IAM CODA
<a name="security_iam_service-with-iam-principal-permissions"></a>

**Supports forward access sessions (FAS):** Yes

 Forward access sessions (FAS) use the permissions of the principal calling an AWS service, combined with the requesting AWS service to make requests to downstream services. For policy details when making FAS requests, see [Forward access sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html). 

IAM CODA uses forward access sessions when a customer calls `AcceptDelegation`. It uses the customer's permissions to deploy the delegation in the target account, which includes creating the CloudFormation stack and the IAM CODA service-linked role. For the permissions that the customer needs, see [Permissions for accepting a delegation request](customer-prerequisites.md#customer-prerequisites-accept-permissions).

## Service roles for IAM CODA
<a name="security_iam_service-with-iam-roles-service"></a>

**Supports service roles:** No 

 A service role is an [IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) that a service assumes to perform actions on your behalf. An IAM administrator can create, modify, and delete a service role from within IAM. For more information, see [Create a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html) in the *IAM User Guide*. 

IAM CODA doesn't use service roles. The IAM roles that IAM CODA provisions in customer accounts for service provider managed capabilities are assumed by the service provider's principals, not by IAM CODA.

## Service-linked roles for IAM CODA
<a name="security_iam_service-with-iam-roles-service-linked"></a>

**Supports service-linked roles:** Yes

 A service-linked role is a type of service role that is linked to an AWS service. The service can assume the role to perform an action on your behalf. Service-linked roles appear in your AWS account and are owned by the service. An IAM administrator can view, but not edit the permissions for service-linked roles. 

For details about creating or managing IAM CODA service-linked roles, see [Using service-linked roles for IAM CODA](using-service-linked-roles.md).