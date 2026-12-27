

# Actions, resources, and condition keys for AWS Marketplace Image Building Service

AWS Marketplace Image Building Service (service prefix: `aws-marketplace`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-image-build.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-image-build.html).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/marketplace/latest/buyerguide/completing-prerequisite-steps.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/aws-marketplace/aws-marketplace.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Marketplace Image Building Service](#list_marketplace-image-build-actions-as-permissions)
+ [Permission-only actions for AWS Marketplace Image Building Service](#list_marketplace-image-build-permission-only-actions)
+ [Resource types defined by AWS Marketplace Image Building Service](#list_marketplace-image-build-resources-for-iam-policies)
+ [Condition keys for AWS Marketplace Image Building Service](#list_marketplace-image-build-policy-keys)

## Actions defined by AWS Marketplace Image Building Service
<a name="list_marketplace-image-build-actions-as-permissions"></a>

AWS Marketplace Image Building Service has no API operations that can be used in the `Actions` element of an IAM policy statement.

## Permission-only actions for AWS Marketplace Image Building Service
<a name="list_marketplace-image-build-permission-only-actions"></a>

The following actions are defined by AWS Marketplace Image Building Service but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [DescribeBuilds](https://docs.aws.amazon.com/marketplace/latest/buyerguide/api-reference.html)  | Describes Image Builds identified by a build Id |  |   | Read | 
|   [ListBuilds](https://docs.aws.amazon.com/marketplace/latest/buyerguide/api-reference.html)  | Lists Image Builds. |  |   | Read | 
|   [StartBuild](https://docs.aws.amazon.com/marketplace/latest/buyerguide/api-reference.html)  | Starts an Image Build |  |   | Write | 

## Resource types defined by AWS Marketplace Image Building Service
<a name="list_marketplace-image-build-resources-for-iam-policies"></a>

AWS Marketplace Image Building Service does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Marketplace Image Building Service
<a name="list_marketplace-image-build-policy-keys"></a>

AWS Marketplace Image Building Service has no service-specific condition keys that can be used in the `Condition` element of policy statements.