

# Actions, resources, and condition keys for AWS Greenlight

AWS Greenlight (service prefix: `greenlight`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/greenlight/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/greenlight/latest/userguide/security-iam.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/greenlight/greenlight.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Greenlight](#list_greenlight-actions-as-permissions)
+ [Resource types defined by AWS Greenlight](#list_greenlight-resources-for-iam-policies)
+ [Condition keys for AWS Greenlight](#list_greenlight-policy-keys)

## Actions defined by AWS Greenlight
<a name="list_greenlight-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [AnalyzePolicies](https://docs.aws.amazon.com/greenlight/latest/APIReference/API_AnalyzePolicies.html)  | Grants permission to analyze a policy set for redundant policies, actions that can never be called, and actions that are unrestricted |  |   | Read | 
|   [CheckAction](https://docs.aws.amazon.com/greenlight/latest/APIReference/API_CheckAction.html)  | Grants permission to check whether a call, or a class of calls, is always or sometimes permitted or denied by a policy set |  |   | Read | 
|   [SimulatePolicies](https://docs.aws.amazon.com/greenlight/latest/APIReference/API_SimulatePolicies.html)  | Grants permission to simulate a set of policies against a sequence of agent tool calls |  | [greenlight:SimulationEventSourceBucket](#list_greenlight-greenlight_SimulationEventSourceBucket)<br />[greenlight:SimulationResultsBucket](#list_greenlight-greenlight_SimulationResultsBucket) | Write | 

## Resource types defined by AWS Greenlight
<a name="list_greenlight-resources-for-iam-policies"></a>

AWS Greenlight does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Greenlight
<a name="list_greenlight-policy-keys"></a>

AWS Greenlight defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [greenlight:SimulationEventSourceBucket](https://docs.aws.amazon.com/greenlight/latest/userguide/security-iam.html)  | Filters access by the name of the Amazon S3 bucket that SimulatePolicies reads its events from, when the events are an S3 object | String | 
|   [greenlight:SimulationResultsBucket](https://docs.aws.amazon.com/greenlight/latest/userguide/security-iam.html)  | Filters access by the name of the Amazon S3 bucket that SimulatePolicies writes its results to | String | 