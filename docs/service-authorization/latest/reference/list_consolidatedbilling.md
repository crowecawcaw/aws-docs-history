

# Actions, resources, and condition keys for AWS Consolidated Billing

AWS Consolidated Billing (service prefix: `consolidatedbilling`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-permissions-ref.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/consolidatedbilling/consolidatedbilling.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Consolidated Billing](#list_consolidatedbilling-actions-as-permissions)
+ [Permission-only actions for AWS Consolidated Billing](#list_consolidatedbilling-permission-only-actions)
+ [Resource types defined by AWS Consolidated Billing](#list_consolidatedbilling-resources-for-iam-policies)
+ [Condition keys for AWS Consolidated Billing](#list_consolidatedbilling-policy-keys)

## Actions defined by AWS Consolidated Billing
<a name="list_consolidatedbilling-actions-as-permissions"></a>

AWS Consolidated Billing has no API operations that can be used in the `Actions` element of an IAM policy statement.

## Permission-only actions for AWS Consolidated Billing
<a name="list_consolidatedbilling-permission-only-actions"></a>

The following actions are defined by AWS Consolidated Billing but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [GetAccountBillingRole](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-permissions-ref.html)  | Grants permission to get account role (Payer, Linked, Regular) |  |   | Read | 
|   [ListLinkedAccounts](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-permissions-ref.html)  | Grants permission to get list of member/linked accounts |  |   | List | 

## Resource types defined by AWS Consolidated Billing
<a name="list_consolidatedbilling-resources-for-iam-policies"></a>

AWS Consolidated Billing does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Consolidated Billing
<a name="list_consolidatedbilling-policy-keys"></a>

AWS Consolidated Billing has no service-specific condition keys that can be used in the `Condition` element of policy statements.