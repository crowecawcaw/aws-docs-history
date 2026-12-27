

# Actions, resources, and condition keys for AWS Marketplace Management Portal

AWS Marketplace Management Portal (service prefix: `aws-marketplace-management`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/marketplace/latest/userguide/marketplace-management-portal-user-access.html).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/marketplace/latest/userguide/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/marketplace/latest/userguide/marketplace-management-portal-user-access.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/aws-marketplace-management/aws-marketplace-management.json) to retrieve structured authorization metadata.

**Topics**
+ [Actions defined by AWS Marketplace Management Portal](#list_aws-marketplace-management-actions-as-permissions)
+ [Permission-only actions for AWS Marketplace Management Portal](#list_aws-marketplace-management-permission-only-actions)
+ [Resource types defined by AWS Marketplace Management Portal](#list_aws-marketplace-management-resources-for-iam-policies)
+ [Condition keys for AWS Marketplace Management Portal](#list_aws-marketplace-management-policy-keys)

## Actions defined by AWS Marketplace Management Portal
<a name="list_aws-marketplace-management-actions-as-permissions"></a>

AWS Marketplace Management Portal has no API operations that can be used in the `Actions` element of an IAM policy statement.

## Permission-only actions for AWS Marketplace Management Portal
<a name="list_aws-marketplace-management-permission-only-actions"></a>

The following actions are defined by AWS Marketplace Management Portal but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.



| Actions | Description | Resource types (\*required) | Condition keys | Access level | 
| --- | --- | --- | --- | --- | 
|   [GetAdditionalSellerNotificationRecipients](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Grants permission to view additional seller notification recipients |  |   | Read | 
|   [GetBankAccountVerificationDetails](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Grants permission to view bank account verification status |  |   | Read | 
|   [GetSecondaryUserVerificationDetails](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Grants permission to view secondary user account verification status |  |   | Read | 
|   [GetSellerVerificationDetails](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Grants permission to view account verification status |  |   | Read | 
|   [PutAdditionalSellerNotificationRecipients](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Grants permission to update additional seller notification recipients |  |   | Write | 
|   [PutBankAccountVerificationDetails](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Grants permission to update bank account verification status |  |   | Write | 
|   [PutSecondaryUserVerificationDetails](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Grants permission to update secondary user account verification status |  |   | Write | 
|   [PutSellerVerificationDetails](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Grants permission to update account verification status |  |   | Write | 
|   [uploadFiles](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Allows access to the File Upload page inside the AWS Marketplace Management Portal |  |   | Write | 
|   [viewMarketing](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Allows access to the Marketing page inside the AWS Marketplace Management Portal |  |   | List | 
|   [viewReports](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Allows access to the Reports page inside the AWS Marketplace Management Portal |  |   | List | 
|   [viewSettings](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Allows access to the Settings page inside the AWS Marketplace Management Portal |  |   | List | 
|   [viewSupport](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html#seller-ammp-permissions)  | Allows access to the Customer Support Eligibility page inside the AWS Marketplace Management Portal |  |   | List | 

## Resource types defined by AWS Marketplace Management Portal
<a name="list_aws-marketplace-management-resources-for-iam-policies"></a>

AWS Marketplace Management Portal does not support specifying a resource ARN in the `Resource` element of an IAM policy statement.

## Condition keys for AWS Marketplace Management Portal
<a name="list_aws-marketplace-management-policy-keys"></a>

AWS Marketplace Management Portal has no service-specific condition keys that can be used in the `Condition` element of policy statements.