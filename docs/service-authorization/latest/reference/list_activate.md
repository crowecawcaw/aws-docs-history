

# Actions, resources, and condition keys for AWS Activate

AWS Activate (service prefix: `activate`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://aws.amazon.com/activate/faq/#AWS_Activate_Console).
+ View a list of the [API operations available for this service](https://aws.amazon.com/activate/faq/#AWS_Activate_Console).
+ Learn how to secure this service and its resources by [using IAM](https://aws.amazon.com/activate/faq/#AWS_Activate_Console) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/activate/activate.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Activate](#list_activate-actions-as-permissions)
+ [Resource types defined by AWS Activate](#list_activate-resources-for-iam-policies)
+ [Condition keys for AWS Activate](#list_activate-policy-keys)

## Actions defined by AWS Activate
<a name="list_activate-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [CreateForm](https://docs.aws.amazon.com/)  | Grants permission to submit an Activate application form |  |   | Write | 
|   [GetAccountContact](https://docs.aws.amazon.com/)  | Grants permission to get the AWS account contact information |  |   | Read | 
|   [GetContentInfo](https://docs.aws.amazon.com/)  | Grants permission to get Activate tech posts and offer information |  |   | Read | 
|   [GetCosts](https://docs.aws.amazon.com/)  | Grants permission to get the AWS cost information |  |   | Read | 
|   [GetCredits](https://docs.aws.amazon.com/)  | Grants permission to get the AWS credit information |  |   | Read | 
|   [GetMemberInfo](https://docs.aws.amazon.com/)  | Grants permission to get the Activate member information |  |   | Read | 
|   [GetProgram](https://docs.aws.amazon.com/)  | Grants permission to get an Activate program |  |   | Read | 
|   [PutMemberInfo](https://docs.aws.amazon.com/)  | Grants permission to create or update the Activate member information |  |   | Write | 

## Resource types defined by AWS Activate
<a name="list_activate-resources-for-iam-policies"></a>

AWS Activate does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Activate
<a name="list_activate-policy-keys"></a>

AWS Activate has no service-specific condition keys that can be used in the `Condition` element of policy statements.