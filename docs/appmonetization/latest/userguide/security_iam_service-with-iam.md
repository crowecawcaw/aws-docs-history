

# How AWS App Monetization works with IAM

Before you use IAM to manage access to AWS App Monetization, learn what IAM features are available to use with AWS App Monetization.


| IAM feature | AWS App Monetization support | 
| --- | --- | 
| [Identity-based policies](#security_iam_service-with-iam-id-based-policies) |  Yes | 
| [Resource-based policies](#security_iam_service-with-iam-resource-based-policies) |  No  | 
| [Policy actions](#security_iam_service-with-iam-id-based-policies-actions) |  Yes | 
| [Policy resources](#security_iam_service-with-iam-id-based-policies-resources) |  Yes | 
| [Policy condition keys](#security_iam_service-with-iam-id-based-policies-conditionkeys) |  No  | 
| [ACLs](#security_iam_service-with-iam-acls) |  No  | 
| [ABAC (tags in policies)](#security_iam_service-with-iam-tags) |  Partial | 
| [Temporary credentials](#security_iam_service-with-iam-roles-tempcreds) |  Yes | 
| [Principal permissions](#security_iam_service-with-iam-principal-permissions) |  No  | 
| [Service roles](#security_iam_service-with-iam-roles-service) |  Yes | 
| [Service-linked roles](#security_iam_service-with-iam-roles-service-linked) |  No  | 

To get a high-level view of how AWS App Monetization and other AWS services work with most IAM features, see [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) in the *IAM User Guide*.

## Identity-based policies for AWS App Monetization
<a name="security_iam_service-with-iam-id-based-policies"></a>

**Supports identity-based policies:** Yes

Identity-based policies are JSON permissions policy documents that you can attach to an identity, such as an IAM user, group of users, or role. These policies control what actions users and roles can perform, on which resources, and under what conditions. To learn how to create an identity-based policy, see [Define custom IAM permissions with customer managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create.html) in the *IAM User Guide*.

With IAM identity-based policies, you can specify allowed or denied actions and resources as well as the conditions under which actions are allowed or denied. To learn about all of the elements that you can use in a JSON policy, see [IAM JSON policy elements reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) in the *IAM User Guide*.

You can grant access to AWS App Monetization resources only through identity-based policies. AWS App Monetization doesn't attach policies to apps, pricing plans, billing metrics, or one-time prices. Attach your policies to the users, groups, and roles that call the AWS App Monetization API.

### Identity-based policy examples for AWS App Monetization
<a name="security_iam_service-with-iam-id-based-policies-examples"></a>

To view examples of AWS App Monetization identity-based policies, see [Identity-based policy examples for AWS App Monetization](security_iam_id-based-policy-examples.md).

## Resource-based policies within AWS App Monetization
<a name="security_iam_service-with-iam-resource-based-policies"></a>

**Supports resource-based policies:** No 

Resource-based policies are JSON policy documents that you attach to a resource. Examples of resource-based policies are IAM *role trust policies* and Amazon S3 *bucket policies*. In services that support resource-based policies, service administrators can use them to control access to a specific resource. For the resource where the policy is attached, the policy defines what actions a specified principal can perform on that resource and under what conditions. You must [specify a principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html) in a resource-based policy. Principals can include accounts, users, roles, federated users, or AWS services.

To enable cross-account access, you can specify an entire account or IAM entities in another account as the principal in a resource-based policy. For more information, see [Cross account resource access in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html) in the *IAM User Guide*.

AWS App Monetization doesn't support resource-based policies. You can't attach a policy to an app, pricing plan, billing metric, or one-time price. To allow a principal in another AWS account to access your AWS App Monetization resources, create an AWS Identity and Access Management (IAM) role in your account that the other account can assume. For more information, see [I want to allow people outside of my AWS account to access my AWS App Monetization resources](security_iam_troubleshoot.md#security_iam_troubleshoot-cross-account-access).

## Policy actions for AWS App Monetization
<a name="security_iam_service-with-iam-id-based-policies-actions"></a>

**Supports policy actions:** Yes

Administrators can use AWS JSON policies to specify who has access to what. That is, which **principal** can perform **actions** on what **resources**, and under what **conditions**.

The `Action` element of a JSON policy describes the actions that you can use to allow or deny access in a policy. Include actions in a policy to grant permissions to perform the associated operation.

To see a list of AWS App Monetization actions, see [Actions defined by AWS App Monetization](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsappmonetization.html#awsappmonetization-actions-as-permissions) in the *Service Authorization Reference*.

Policy actions in AWS App Monetization use the following prefix before the action:

```
appmonetization
```

To specify multiple actions in a single statement, separate them with commas.

```
"Action": [
      "appmonetization:{{action1}}",
      "appmonetization:{{action2}}"
         ]
```

Every AWS App Monetization API operation has an IAM action with the same name. For example, to allow a principal to call the `CreatePlan` API operation, allow the `appmonetization:CreatePlan` action. The following list groups the AWS App Monetization actions by the resources and tasks that they control. Each entry names an area, followed by the actions in that area.

App management  
`CreateApp`, `GetApp`, `ListApps`, `UpdateApp`, `DeleteApp`, `PublishDraft`, `CreateAppPaymentRegistration`, `GetAppPaymentRegistration`, `UpdateAppPaymentRegistration`

Pricing plans, billing metrics, and one-time prices  
`CreatePlan`, `GetPlan`, `ListPlans`, `UpdatePlan`, `ArchivePlan`, `GetPlanRecommendation`, `CreateMetric`, `GetMetric`, `ListMetrics`, `UpdateMetric`, `ArchiveMetric`, `CreateOneTimePrice`, `GetOneTimePrice`, `ListOneTimePrices`, `UpdateOneTimePrice`, `DeleteOneTimePrice`

Usage reporting and entitlement checks  
`PutEvent`, `PutAwsServiceEvent`, `PutCustomCharges`, `GetEntitlementDecision`  
These are the actions that your application calls at runtime. Grant them to the role that your application runs as, and scope them to the app that the application serves.

Subscriptions, checkout, and billing portal  
`GetSubscription`, `GetSubscriptionHistory`, `ListSubscriptions`, `CancelSubscription`, `CreateSubscriptionCheckoutSession`, `CreateOneTimeCheckoutSession`, `CreateBillingPortalSession`

Analytics and cost tracking  
`GetAppSubscriptionSummary`, `GetAppUsageSummary`, `GetMetricUsage`, `GetAppRevenueSummary`, `GetAppInfraCostSummary`, `PutThirdPartyCost`, `GetThirdPartyCost`, `ListThirdPartyCosts`, `DeleteThirdPartyCost`

Tagging  
`TagResource`, `UntagResource`, `ListTagsForResource`

Some actions require additional permissions:
+ A `CreateApp`, `CreatePlan`, `CreateMetric`, or `CreateOneTimePrice` request that includes tags also requires the `appmonetization:TagResource` action.
+ A `CreateApp` or `UpdateApp` request that configures cost tracking passes an IAM role to AWS App Monetization, so the caller also needs `iam:PassRole` on that role. For more information, see [Service roles for AWS App Monetization](#security_iam_service-with-iam-roles-service).

To view examples of AWS App Monetization identity-based policies, see [Identity-based policy examples for AWS App Monetization](security_iam_id-based-policy-examples.md).

## Policy resources for AWS App Monetization
<a name="security_iam_service-with-iam-id-based-policies-resources"></a>

**Supports policy resources:** Yes

Administrators can use AWS JSON policies to specify who has access to what. That is, which **principal** can perform **actions** on what **resources**, and under what **conditions**.

The `Resource` JSON policy element specifies the object or objects to which the action applies. As a best practice, specify a resource using its [Amazon Resource Name (ARN)](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html). For actions that don't support resource-level permissions, use a wildcard (\*) to indicate that the statement applies to all resources.

```
"Resource": "*"
```

To see a list of AWS App Monetization resource types and their ARNs, see [Resource types defined by AWS App Monetization](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsappmonetization.html#awsappmonetization-resources-for-iam-policies) in the *Service Authorization Reference*. To learn with which actions you can specify the ARN of each resource, see [Actions defined by AWS App Monetization](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsappmonetization.html#awsappmonetization-actions-as-permissions).

AWS App Monetization defines four resource types. Pricing plans, billing metrics, and one-time prices belong to an app, and their ARNs include the ARN of that app.


| Resource type | ARN | 
| --- | --- | 
| App | `arn:aws:appmonetization:{{region}}:{{account-id}}:apps/{{app-id}}` | 
| Pricing plan | `arn:aws:appmonetization:{{region}}:{{account-id}}:apps/{{app-id}}/plans/{{plan-id}}` | 
| Billing metric | `arn:aws:appmonetization:{{region}}:{{account-id}}:apps/{{app-id}}/metrics/{{metric-id}}` | 
| One-time price | `arn:aws:appmonetization:{{region}}:{{account-id}}:apps/{{app-id}}/one-time-price/{{one-time-price-id}}` | 

Because every plan, metric, and one-time price ARN starts with the ARN of its app, you can grant access to an app and everything under it with two resource entries: the app ARN and the app ARN followed by `/*`.

```
"Resource": [
      "arn:aws:appmonetization:us-east-2:111122223333:apps/{{app-id}}",
      "arn:aws:appmonetization:us-east-2:111122223333:apps/{{app-id}}/*"
         ]
```

The `ListApps` and `GetPlanRecommendation` actions don't operate on a resource, so they don't support resource-level permissions. For these actions, specify `"Resource": "*"`. `CreateApp` is authorized against the app it creates, so specify `apps/*` (or `"*"`) as its resource. `CreatePlan`, `CreateMetric`, and `CreateOneTimePrice` are authorized against the app and against the resource that they create, so specify both the app ARN and the app ARN followed by `/*`.

To view examples of AWS App Monetization identity-based policies, see [Identity-based policy examples for AWS App Monetization](security_iam_id-based-policy-examples.md).

## Policy condition keys for AWS App Monetization
<a name="security_iam_service-with-iam-id-based-policies-conditionkeys"></a>

**Supports service-specific policy condition keys:** No 

Administrators can use AWS JSON policies to specify who has access to what. That is, which **principal** can perform **actions** on what **resources**, and under what **conditions**.

The `Condition` element specifies when statements execute based on defined criteria. You can create conditional expressions that use [condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html), such as equals or less than, to match the condition in the policy with values in the request. To see all AWS global condition keys, see [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) in the *IAM User Guide*.

To see a list of AWS App Monetization condition keys, see [Condition keys for AWS App Monetization](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsappmonetization.html#awsappmonetization-policy-keys) in the *Service Authorization Reference*. To learn with which actions and resources you can use a condition key, see [Actions defined by AWS App Monetization](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsappmonetization.html#awsappmonetization-actions-as-permissions).

AWS App Monetization doesn't define service-specific condition keys. You can use AWS global condition keys, including the following tag-based keys:
+ `aws:ResourceTag/{{tag-key}}` – Supported for all four resource types. Use it to allow or deny an action based on the tags on the app, pricing plan, billing metric, or one-time price that the request targets. Each resource is evaluated against its own tags. A pricing plan, billing metric, or one-time price doesn't inherit the tags of its app, so a condition on the app's tags doesn't apply to actions on the plans, metrics, and one-time prices under it. To control those actions by tag, tag each resource, or scope the policy by ARN instead.
+ `aws:RequestTag/{{tag-key}}` and `aws:TagKeys` – Supported for `CreateApp`, `CreatePlan`, `CreateMetric`, `CreateOneTimePrice`, and `TagResource`. Use them to control which tags a principal can add in a create or tag request.
+ `aws:TagKeys` – Also supported for `UntagResource`, to control which tag keys a principal can remove.

For an example that uses `aws:ResourceTag`, see [Deny deleting apps tagged as production](security_iam_id-based-policy-examples.md#security_iam_id-based-policy-examples-deny-delete-production).

## ACLs in AWS App Monetization
<a name="security_iam_service-with-iam-acls"></a>

**Supports ACLs:** No 

Access control lists (ACLs) control which principals (account members, users, or roles) have permissions to access a resource. ACLs are similar to resource-based policies, although they do not use the JSON policy document format.

AWS App Monetization doesn't support ACLs.

## ABAC with AWS App Monetization
<a name="security_iam_service-with-iam-tags"></a>

**Supports ABAC (tags in policies):** Partial

Attribute-based access control (ABAC) is an authorization strategy that defines permissions based on attributes called tags. You can attach tags to IAM entities and AWS resources, then design ABAC policies to allow operations when the principal's tag matches the tag on the resource.

To control access based on tags, you provide tag information in the [condition element](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html) of a policy using the `aws:ResourceTag/{{key-name}}`, `aws:RequestTag/{{key-name}}`, or `aws:TagKeys` condition keys.

If a service supports all three condition keys for every resource type, then the value is **Yes** for the service. If a service supports all three condition keys for only some resource types, then the value is **Partial**.

For more information about ABAC, see [Define permissions with ABAC authorization](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html) in the *IAM User Guide*. To view a tutorial with steps for setting up ABAC, see [Use attribute-based access control (ABAC)](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_attribute-based-access-control.html) in the *IAM User Guide*.

AWS App Monetization partially supports ABAC. You can tag apps, pricing plans, billing metrics, and one-time prices, and all four resource types support the `aws:ResourceTag/{{tag-key}}` condition key. The `aws:RequestTag/{{tag-key}}` and `aws:TagKeys` condition keys apply only to the actions that add or remove tags, as described in [Policy condition keys for AWS App Monetization](#security_iam_service-with-iam-id-based-policies-conditionkeys).

To view an example identity-based policy that limits access to a resource based on the tags on that resource, see [Deny deleting apps tagged as production](security_iam_id-based-policy-examples.md#security_iam_id-based-policy-examples-deny-delete-production).

## Using temporary credentials with AWS App Monetization
<a name="security_iam_service-with-iam-roles-tempcreds"></a>

**Supports temporary credentials:** Yes

Temporary credentials provide short-term access to AWS resources and are automatically created when you use federation or switch roles. AWS recommends that you dynamically generate temporary credentials instead of using long-term access keys. For more information, see [Temporary security credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html) and [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) in the *IAM User Guide*.

## Cross-service principal permissions for AWS App Monetization
<a name="security_iam_service-with-iam-principal-permissions"></a>

**Supports forward access sessions (FAS):** No 

 Forward access sessions (FAS) use the permissions of the principal calling an AWS service, combined with the requesting AWS service to make requests to downstream services. For policy details when making FAS requests, see [Forward access sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_forward_access_sessions.html). 

AWS App Monetization doesn't make requests to other AWS services with your credentials.

## Service roles for AWS App Monetization
<a name="security_iam_service-with-iam-roles-service"></a>

**Supports service roles:** Yes

 A service role is an [IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) that a service assumes to perform actions on your behalf. An IAM administrator can create, modify, and delete a service role from within IAM. For more information, see [Create a role to delegate permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html) in the *IAM User Guide*. 

**Warning**  
Changing the permissions for a service role might break AWS App Monetization functionality. Edit service roles only when AWS App Monetization provides guidance to do so.

AWS App Monetization uses a service role for cost tracking. When you configure cost tracking for an app in a `CreateApp` or `UpdateApp` request, you pass the ARN of an IAM role in your account. AWS App Monetization assumes this role to create and manage the AWS Data Exports export that supplies infrastructure cost data for the app. The role must meet the following requirements:
+ The role is in your AWS account, and its name starts with `AppMonetizationCostTracking`.
+ The role's trust policy allows the `appmonetization.amazonaws.com` service principal to assume it, and uses the `aws:SourceAccount` and `aws:SourceArn` condition keys to limit the role to your account's apps. For more information, see [Cross-service confused deputy prevention](cross-service-confused-deputy-prevention.md).
+ The principal that calls `CreateApp` or `UpdateApp` has `iam:PassRole` permission for the role.

The role needs only the following permissions. AWS App Monetization creates one export per app, named `monetizationai-{{app-id}}` and tagged `monetizationai:managedBy` = `appmonetization`. The conditions limit the role to exports that carry this tag.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CreateTaggedMonetizationCurExports",
      "Effect": "Allow",
      "Action": [
        "bcm-data-exports:CreateExport",
        "bcm-data-exports:TagResource"
      ],
      "Resource": [
        "arn:aws:bcm-data-exports:us-east-1:{{account-id}}:table/COST_AND_USAGE_REPORT",
        "arn:aws:bcm-data-exports:us-east-1:{{account-id}}:export/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/monetizationai:managedBy": "appmonetization",
          "aws:ResourceTag/monetizationai:managedBy": "appmonetization"
        },
        "ForAllValues:StringEquals": {
          "aws:TagKeys": ["monetizationai:managedBy"]
        }
      }
    },
    {
      "Sid": "ManageMonetizationCurExports",
      "Effect": "Allow",
      "Action": [
        "bcm-data-exports:GetExport",
        "bcm-data-exports:DeleteExport"
      ],
      "Resource": "arn:aws:bcm-data-exports:us-east-1:{{account-id}}:export/monetizationai-*"
    },
    {
      "Sid": "FindMonetizationCurExports",
      "Effect": "Allow",
      "Action": "bcm-data-exports:ListExports",
      "Resource": "*"
    },
    {
      "Sid": "CurExportPrerequisite",
      "Effect": "Allow",
      "Action": "cur:PutReportDefinition",
      "Resource": "*"
    }
  ]
}
```

The export delivers your account's cost and usage data to an Amazon S3 bucket that AWS App Monetization owns, one bucket for each AWS account. AWS App Monetization deletes each delivered file 35 days after delivery.

Deleting the role doesn't stop the export. The export belongs to your account and keeps delivering data until you or AWS App Monetization delete it. To stop it, delete the app while the role still exists. AWS App Monetization then deletes the export through the role. You can also delete the export `monetizationai-{{app-id}}` yourself in AWS Data Exports.

## Service-linked roles for AWS App Monetization
<a name="security_iam_service-with-iam-roles-service-linked"></a>

**Supports service-linked roles:** No 

 A service-linked role is a type of service role that is linked to an AWS service. The service can assume the role to perform an action on your behalf. Service-linked roles appear in your AWS account and are owned by the service. An IAM administrator can view, but not edit the permissions for service-linked roles. 

AWS App Monetization doesn't use service-linked roles.

## AWS managed policies for AWS App Monetization
<a name="security_iam_service-with-iam-managed-policies"></a>

AWS App Monetization doesn't provide AWS managed policies. To grant access, create your own identity-based policies. For examples, see [Identity-based policy examples for AWS App Monetization](security_iam_id-based-policy-examples.md).