

# Actions, resources, and condition keys for AWS Marketplace Private Marketplace

AWS Marketplace Private Marketplace (service prefix: `aws-marketplace`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/marketplace/latest/buyerguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/marketplace/latest/buyerguide/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/aws-marketplace/aws-marketplace.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Marketplace Private Marketplace](#list_private-marketplace-actions-as-permissions)
+ [Permission-only actions for AWS Marketplace Private Marketplace](#list_private-marketplace-permission-only-actions)
+ [Resource types defined by AWS Marketplace Private Marketplace](#list_private-marketplace-resources-for-iam-policies)
+ [Condition keys for AWS Marketplace Private Marketplace](#list_private-marketplace-policy-keys)

## Actions defined by AWS Marketplace Private Marketplace
<a name="list_private-marketplace-actions-as-permissions"></a>

AWS Marketplace Private Marketplace has no API operations that can be used in the `Actions` element of an IAM policy statement.

## Permission-only actions for AWS Marketplace Private Marketplace
<a name="list_private-marketplace-permission-only-actions"></a>

The following actions are defined by AWS Marketplace Private Marketplace but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [AssociateProductsWithPrivateMarketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace.html)  | Grants permission to approve a request for a product to be associated with the Private Marketplace. This action can be performed by any account in an AWS Organization, provided the user has permissions to do so, and the Organization's Service Control Policies allow it |  |   | Write | 
|   [CreatePrivateMarketplaceRequests](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace.html)  | Grants permission to create a new request for a product or products to be associated with the Private Marketplace. This action can be performed by any account in an in an AWS Organization, provided the user has permissions to do so, and the Organization's Service Control Policies allow it |  |   | Write | 
|   [DescribePrivateMarketplaceRequests](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace.html)  | Grants permission to describe requests and associated products in the Private Marketplace. This action can be performed by any account in an AWS Organization, provided the user has permissions to do so, and the Organization's Service Control Policies allow it |  |   | List | 
|   [DisassociateProductsFromPrivateMarketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace.html)  | Grants permission to decline a request for a product to be associated with the Private Marketplace. This action can be performed by any account in an AWS Organization, provided the user has permissions to do so, and the Organization's Service Control Policies allow it |  |   | Write | 
|   [ListPrivateMarketplaceRequests](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace.html)  | Grants permission to get a queryable list for requests and associated products in the Private Marketplace. This action can be performed by any account in an AWS Organization, provided the user has permissions to do so, and the Organization's Service Control Policies allow it |  |   | List | 

## Resource types defined by AWS Marketplace Private Marketplace
<a name="list_private-marketplace-resources-for-iam-policies"></a>

AWS Marketplace Private Marketplace does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Marketplace Private Marketplace
<a name="list_private-marketplace-policy-keys"></a>

AWS Marketplace Private Marketplace has no service-specific condition keys that can be used in the `Condition` element of policy statements.