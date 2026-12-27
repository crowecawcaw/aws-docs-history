

# Actions, resources, and condition keys for AWS Account Resolution Center

AWS Account Resolution Center (service prefix: `account-resolution-center`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html#arc-who-can-access) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/account-resolution-center/account-resolution-center.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Account Resolution Center](#list_account-resolution-center-actions-as-permissions)
+ [Permission-only actions for AWS Account Resolution Center](#list_account-resolution-center-permission-only-actions)
+ [Resource types defined by AWS Account Resolution Center](#list_account-resolution-center-resources-for-iam-policies)
+ [Condition keys for AWS Account Resolution Center](#list_account-resolution-center-policy-keys)

## Actions defined by AWS Account Resolution Center
<a name="list_account-resolution-center-actions-as-permissions"></a>

AWS Account Resolution Center has no API operations that can be used in the `Actions` element of an IAM policy statement.

## Permission-only actions for AWS Account Resolution Center
<a name="list_account-resolution-center-permission-only-actions"></a>

The following actions are defined by AWS Account Resolution Center but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [BatchUpdateResourceDecision](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to choose whether to keep or delete resources identified for review |  |   | Write | 
|   [CreateCase](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to create a support case to request a review |  |   | Write | 
|   [GetAction](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to get the details and steps of a required action |  |   | Read | 
|   [GetResourceDeletion](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to get the progress and results of a resource deletion |  |   | Read | 
|   [GetResourceDiscovery](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to get the progress and counts of a resource discovery |  |   | Read | 
|   [ListActions](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to list the actions required to resolve restrictions on an account |  |   | List | 
|   [ListAffectedResources](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to list the resources that deleting the resources marked for deletion would also delete, such as the resources in a CloudFormation stack or the instances in an Auto Scaling group |  |   | List | 
|   [ListCases](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to list the account resolution support cases for an account |  |   | List | 
|   [ListDocuments](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to list the documents submitted for account resolution |  |   | List | 
|   [ListResources](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to list the resources identified for review in an account |  |   | List | 
|   [StartAccountResolution](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to start resolving a required action |  |   | Write | 
|   [StartResourceDeletion](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to start deleting the resources chosen for deletion |  |   | Write | 
|   [StartResourceDiscovery](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to start identifying resources in an account that need review |  |   | Write | 
|   [UpdateResolution](https://docs.aws.amazon.com/awssupport/latest/user/account-resolution-center.html)  | Grants permission to verify a step of a required action that is completed outside the account resolution flow |  |   | Write | 

## Resource types defined by AWS Account Resolution Center
<a name="list_account-resolution-center-resources-for-iam-policies"></a>

AWS Account Resolution Center does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Account Resolution Center
<a name="list_account-resolution-center-policy-keys"></a>

AWS Account Resolution Center has no service-specific condition keys that can be used in the `Condition` element of policy statements.