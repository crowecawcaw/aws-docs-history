

# How AWS Continuum works with IAM

Before you use IAM to manage access to AWS Continuum, learn what IAM features are available to use with AWS Continuum.






| IAM feature | AWS Continuum support | 
| --- | --- | 
| [Identity-based policies](#security_iam_service-with-iam-id-based-policies) |  Yes | 
| [Resource-based policies](#security_iam_service-with-iam-resource-based-policies) |  Yes | 
| Policy actions |  Yes | 
| [Policy resources](#security_iam_service-with-iam-id-based-policies-resources) |  Yes | 
| [Policy condition keys](#security_iam_service-with-iam-id-based-policies-conditionkeys) |  Yes | 
| ACLs |  No  | 
| ABAC (tags in policies) |  Partial | 
| [Temporary credentials](#security_iam_service-with-iam-roles-tempcreds) |  Yes | 
| [Principal permissions](#security_iam_service-with-iam-principal-permissions) |  Yes | 
| [Service roles](#security_iam_service-with-iam-roles-service) |  Yes | 
| [Service-linked roles](#security_iam_service-with-iam-roles-service-linked) |  Yes | 

To get a high-level view of how AWS Continuum and other AWS services work with most IAM features, see [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) in the *IAM User Guide*.

## Identity-based policies for AWS Continuum
<a name="security_iam_service-with-iam-id-based-policies"></a>

**Supports identity-based policies:** Yes

Identity-based policies are JSON permissions policy documents that you can attach to an identity, such as an IAM user, group of users, or role. These policies control what actions users and roles can perform, on which resources, and under what conditions. To learn how to create an identity-based policy, see [Define custom IAM permissions with customer managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create.html) in the *IAM User Guide*.

With IAM identity-based policies, you can specify allowed or denied actions and resources as well as the conditions under which actions are allowed or denied. To learn about all of the elements that you can use in a JSON policy, see [IAM JSON policy elements reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) in the *IAM User Guide*.

### Supply chain actions
<a name="security_iam_service-with-iam-id-based-policies-sc-actions"></a>

**Note**  
AWS Continuum for software supply chain is in preview release and is subject to change.

Continuum for software supply chain adds the following actions. Each action is `continuum:{{OperationName}}`, and you grant each action separately. You sign requests with Signature Version 4 (SigV4) and the signing name `continuum`. For an overview of the capability, see [Software supply chain](software-supply-chain.md).

The configuration actions manage policies, policy exceptions, and the service-managed baseline:
+ `continuum:CreateSupplyChainPolicy`
+ `continuum:GetSupplyChainPolicy`
+ `continuum:UpdateSupplyChainPolicy`
+ `continuum:DeleteSupplyChainPolicy`
+ `continuum:ListSupplyChainPolicies`
+ `continuum:GetSupplyChainManagedPolicy`
+ `continuum:CreateSupplyChainPolicyException`
+ `continuum:GetSupplyChainPolicyException`
+ `continuum:UpdateSupplyChainPolicyException`
+ `continuum:DeleteSupplyChainPolicyException`
+ `continuum:ListSupplyChainPolicyExceptions`

The decision actions evaluate packages and read decisions, evidence, and vulnerability metadata:
+ `continuum:CreatePackageDecision`
+ `continuum:GetPackageDecision`
+ `continuum:ListPackageDecisions`
+ `continuum:ListDecisionEvidence`
+ `continuum:GetVulnerability`

The tagging actions add, remove, and list tags on policies and policy exceptions:
+ `continuum:TagResource`
+ `continuum:UntagResource`
+ `continuum:ListTagsForResource`

The five decision actions support only `*` as the resource, and they return only data from the caller's account. For the resources that the configuration and tagging actions use, see [Policy resources for AWS Continuum](#security_iam_service-with-iam-id-based-policies-resources). For the full list of supply chain operations, see the [AWS Continuum API Reference](https://docs.aws.amazon.com/continuum/latest/APIReference/).

### Identity-based policy examples for AWS Continuum
<a name="security_iam_service-with-iam-id-based-policies-examples"></a>



To view examples of AWS Continuum identity-based policies, see [Identity-based policy examples for AWS Continuum](security_iam_id-based-policy-examples.md).

## Resource-based policies within AWS Continuum
<a name="security_iam_service-with-iam-resource-based-policies"></a>

**Supports resource-based policies:** Yes

Resource-based policies are JSON policy documents that you attach to a resource. Examples of resource-based policies are IAM *role trust policies* and Amazon S3 *bucket policies*. In services that support resource-based policies, service administrators can use them to control access to a specific resource. For the resource where the policy is attached, the policy defines what actions a specified principal can perform on that resource and under what conditions. You must [specify a principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html) in a resource-based policy. Principals can include accounts, users, roles, federated users, or AWS services.

To enable cross-account access, you can specify an entire account or IAM entities in another account as the principal in a resource-based policy. For more information, see [Cross account resource access in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html) in the *IAM User Guide*.

AWS Continuum supports resource-based policies for collectors. A collector resource policy controls access to the inventory that the collector gathers. You must use a resource policy to grant access to a principal outside the collector's AWS account. The resource policy does not associate the collector with an environment. Create that association separately and provide a collector data-access role.

You manage a collector resource policy with `GetResourcePolicy` and `PutResourcePolicy`. For instructions on setting up a resource policy and an example policy, see [Authorizing an environment to use collector data](cv-adding-context.md#cv-adding-context-cross-account).

Collectors are the only resource type that supports a resource policy. Policies, policy exceptions, and decisions in Continuum for software supply chain don't use resource-based policies.

## Policy resources for AWS Continuum
<a name="security_iam_service-with-iam-id-based-policies-resources"></a>

**Supports policy resources:** Yes

Administrators can use AWS JSON policies to specify who has access to what. That is, which **principal** can perform **actions** on what **resources**, and under what **conditions**.

The `Resource` JSON policy element specifies the object or objects to which the action applies. As a best practice, specify a resource using its [Amazon Resource Name (ARN)](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html). For actions that don't support resource-level permissions, use a wildcard (\*) to indicate that the statement applies to all resources.

```
"Resource": "*"
```

For information about scoping policies to a collector, an environment, and a data-access role, see [Authorizing an environment to use collector data](cv-adding-context.md#cv-adding-context-cross-account). For information about specifying resources in a policy, see [IAM JSON policy elements: Resource](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_resource.html) in the *IAM User Guide*.





To view examples of AWS Continuum identity-based policies, see [Identity-based policy examples for AWS Continuum](security_iam_id-based-policy-examples.md).

### Supply chain resources
<a name="security_iam_service-with-iam-id-based-policies-resources-sc"></a>

Continuum for software supply chain adds the following resource types. The Amazon Resource Name (ARN) format is `arn:aws:continuum:{{region}}:{{account-id}}:{{resource-type}}/{{id}}`.
+ `supply-chain-policy/{{id}}` – A deny-only policy that you own. You can add tags to this resource.
+ `supply-chain-policy-exception/{{id}}` – A policy exception that you own. You can add tags to this resource.
+ `supply-chain-managed-policy/{{id}}` – The service-managed malicious-package baseline. This resource is read-only and can't be tagged. It is a service-managed policy, not an IAM managed policy. You read it with `continuum:GetSupplyChainManagedPolicy`.

Policies and policy exceptions support tags. The service-managed baseline doesn't support tags.

The configuration actions authorize on these resources as follows:
+ The create and list actions authorize on `supply-chain-policy/*` or `supply-chain-policy-exception/*`. `ListSupplyChainPolicies` authorizes on `supply-chain-policy/*`, even though it also returns the service-managed baseline.
+ The get, update, and delete actions authorize on the ID of the policy or policy exception.

The tagging actions act on the policy or policy exception whose ARN you pass. You can't tag the service-managed baseline.

The five decision actions have no resource type. They support only `*` as the resource and return only data from the caller's account.

Continuum for software supply chain adds no AWS managed policy and no service-linked role. For the supply chain concepts behind these resources, see [AWS Continuum for software supply chain concepts](sc-concepts.md).

## Policy condition keys for AWS Continuum
<a name="security_iam_service-with-iam-id-based-policies-conditionkeys"></a>

**Supports service-specific policy condition keys:** Yes

Administrators can use AWS JSON policies to specify who has access to what. That is, which **principal** can perform **actions** on what **resources**, and under what **conditions**.

The `Condition` element specifies when statements execute based on defined criteria. You can create conditional expressions that use [condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html), such as equals or less than, to match the condition in the policy with values in the request. To see all AWS global condition keys, see [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) in the *IAM User Guide*.

For information about conditions in collector authorization policies, see [Authorizing an environment to use collector data](cv-adding-context.md#cv-adding-context-cross-account). For information about conditions in a policy, see [IAM JSON policy elements: Condition](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html) in the *IAM User Guide*.

To view examples of AWS Continuum identity-based policies, see [Identity-based policy examples for AWS Continuum](security_iam_id-based-policy-examples.md).

### Supply chain condition keys
<a name="security_iam_service-with-iam-id-based-policies-conditionkeys-sc"></a>

Continuum for software supply chain supports attribute-based access control (ABAC) on policies and policy exceptions. You can use the following AWS global condition keys:
+ `aws:ResourceTag/{{tag-key}}` – Control access to a policy or policy exception based on the tags on that resource.
+ `aws:RequestTag/{{tag-key}}` and `aws:TagKeys` – Control the tags that a caller can apply when it calls `continuum:CreateSupplyChainPolicy` or `continuum:CreateSupplyChainPolicyException`.

Tags that you pass to `CreateSupplyChainPolicy` or `CreateSupplyChainPolicyException` are authorized on the create action through `aws:RequestTag/{{tag-key}}` and `aws:TagKeys`. There is no separate `continuum:TagResource` permission check for the tags that you set when you create the resource.

Continuum for software supply chain has no service-specific condition keys. For an example policy that restricts access by tag, see [Restrict supply chain access by tag](security_iam_id-based-policy-examples.md#security_iam_id-based-policy-examples-sc-tags).

## Using temporary credentials with AWS Continuum
<a name="security_iam_service-with-iam-roles-tempcreds"></a>

**Supports temporary credentials:** Yes

Temporary credentials provide short-term access to AWS resources and are automatically created when you use federation or switch roles. AWS recommends that you dynamically generate temporary credentials instead of using long-term access keys. For more information, see [Temporary security credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html) and [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) in the *IAM User Guide*.

## Cross-service principal permissions for AWS Continuum
<a name="security_iam_service-with-iam-principal-permissions"></a>

**Supports forward access sessions (FAS):** Yes

 Forward access sessions (FAS) use the permissions of the principal calling an AWS service, combined with the requesting AWS service to make requests to downstream services. For policy details when making FAS requests, see [Forward access sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html). 

## Service roles for AWS Continuum
<a name="security_iam_service-with-iam-roles-service"></a>

**Supports service roles:** Yes

 A service role is an [IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) that a service assumes to perform actions on your behalf. An IAM administrator can create, modify, and delete a service role from within IAM. For more information, see [Create a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html) in the *IAM User Guide*. 

**Warning**  
Changing the permissions for a service role might break AWS Continuum functionality. Edit service roles only when AWS Continuum provides guidance to do so.

## Service-linked roles for AWS Continuum
<a name="security_iam_service-with-iam-roles-service-linked"></a>

**Supports service-linked roles:** Yes

 A service-linked role is a type of service role that is linked to an AWS service. The service can assume the role to perform an action on your behalf. Service-linked roles appear in your AWS account and are owned by the service. An IAM administrator can view, but not edit the permissions for service-linked roles. 

For details about creating or managing service-linked roles, see [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html).