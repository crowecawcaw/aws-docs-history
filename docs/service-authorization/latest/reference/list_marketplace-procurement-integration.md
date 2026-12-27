

# Actions, resources, and condition keys for AWS Marketplace Procurement System Integration

AWS Marketplace Procurement System Integration (service prefix: `aws-marketplace`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/marketplace/latest/buyerguide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/marketplace/latest/buyerguide/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/marketplace/latest/buyerguide/procurement-system-integration.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/aws-marketplace/aws-marketplace.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Marketplace Procurement System Integration](#list_marketplace-procurement-integration-actions-as-permissions)
+ [Permission-only actions for AWS Marketplace Procurement System Integration](#list_marketplace-procurement-integration-permission-only-actions)
+ [Resource types defined by AWS Marketplace Procurement System Integration](#list_marketplace-procurement-integration-resources-for-iam-policies)
+ [Condition keys for AWS Marketplace Procurement System Integration](#list_marketplace-procurement-integration-policy-keys)

## Actions defined by AWS Marketplace Procurement System Integration
<a name="list_marketplace-procurement-integration-actions-as-permissions"></a>

AWS Marketplace Procurement System Integration has no API operations that can be used in the `Actions` element of an IAM policy statement.

## Permission-only actions for AWS Marketplace Procurement System Integration
<a name="list_marketplace-procurement-integration-permission-only-actions"></a>

The following actions are defined by AWS Marketplace Procurement System Integration but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [DescribeProcurementSystemConfiguration](https://docs.aws.amazon.com/marketplace/latest/buyerguide/procurement-system-integration.html)  | Grants permission to describe the Procurement System integration configuration (e.g. Coupa) for the individual account, or for the entire AWS Organization if one exists. This action can only be performed by the master account if using an AWS Organization |  |   | Read | 
|   [PreparePunchoutOrder](https://docs.aws.amazon.com/marketplace/latest/buyerguide/procurement-system-prerequisites.html#procurement-system-prerequisites-permissions)  | Grants permission to prepare a punchout order that sends an approved agreement request to a procurement system |  |   | Write | 
|   [PutProcurementSystemConfiguration](https://docs.aws.amazon.com/marketplace/latest/buyerguide/procurement-system-integration.html)  | Grants permission to create or update the Procurement System integration configuration (e.g. Coupa) for the individual account, or for the entire AWS Organization if one exists. This action can only be performed by the master account if using an AWS Organization |  |   | Write | 
|   [ResolvePunchoutConnection](https://docs.aws.amazon.com/marketplace/latest/buyerguide/procurement-system-prerequisites.html#procurement-system-prerequisites-permissions)  | Grants permission to resolve the procurement system connections that an agreement request can be submitted to through punchout |  |   | Write | 

## Resource types defined by AWS Marketplace Procurement System Integration
<a name="list_marketplace-procurement-integration-resources-for-iam-policies"></a>

AWS Marketplace Procurement System Integration does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Marketplace Procurement System Integration
<a name="list_marketplace-procurement-integration-policy-keys"></a>

AWS Marketplace Procurement System Integration has no service-specific condition keys that can be used in the `Condition` element of policy statements.