

# Service-linked roles for user attributes for cost allocation

User attributes for cost allocation uses AWS Identity and Access Management (IAM) [service-linked roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html#iam-term-service-linked-role). A service-linked role is a unique type of IAM role that is linked directly to user attributes for cost allocation. Service-linked roles are predefined by user attributes for cost allocation and include all the permissions that the service requires to call other AWS services on your behalf.

User-level Budgets, a feature of AWS Budgets that sets budgets for AWS IAM Identity Center users and groups, also uses this service-linked role. On the console, it appears as **User-level attribution for AI cost dashboard and AI budgets**.

A service-linked role makes setting up user attributes for cost allocation easier because you don't have to manually add the necessary permissions. User attributes for cost allocation defines the permissions of its service-linked role, and unless defined otherwise, only user attributes for cost allocation can assume that role. The defined permissions include the trust policy and the permissions policy, and that permissions policy cannot be attached to any other IAM entity.

For information about other services that support service-linked roles, see [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) and look for the services that have **Yes** in the **Service-Linked Role** column. Choose a **Yes** with a link to view the service-linked role documentation for that service.

## Service-linked role permissions for user attributes for cost allocation
<a name="ubca-SLR-permissions"></a>

User attributes for cost allocation and User-level Budgets use the service-linked role named `AWSServiceRoleForUserAttributeCostAllocation`, which grants these features permissions to read user and group information from AWS IAM Identity Center on your behalf.

The `AWSServiceRoleForUserAttributeCostAllocation` service-linked role trusts the `user-attribute-cost-allocation-data.amazonaws.com` service to assume the role.

The service-linked role uses the following policies:
+ Inline role permissions policy for user attributes for cost allocation (`AWSUserAttributeCostAllocation`) – Contains the permissions that allow user attributes for cost allocation to access user information from your AWS IAM Identity Center instance through Identity Store APIs. This policy includes the necessary AWS Key Management Service (AWS KMS) permissions when you encrypt your Identity Center data, and is scoped to your specific account and Identity Center instance.
+ Inline role permissions policy for User-level Budgets (`AWSUserLevelBudgets`) – Contains the permissions that allow User-level Budgets to look up users and their group memberships in your AWS IAM Identity Center instance through Identity Store APIs. This policy is added to the role when you enable User-level Budgets. It includes the necessary AWS KMS permissions when you encrypt your Identity Center data, and is scoped to your specific account and Identity Center instance.
+ AWS managed policy (`AWSUserAttributeCostAllocationPolicy`) – Provides additional permissions to the service to fetch the service-linked role for internal usage.

For more information on updates to the AWSUserAttributeCostAllocationPolicy managed policy, see [AWS managed policies for AWS Billing and Cost Management](security-iam-awsmanpol.html).

You must configure permissions to allow an IAM entity (such as a user, group, or role) to create, edit, or delete a service-linked role. For more information, see [Service-linked role permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#service-linked-role-permissions) in the IAM User Guide.

## Creating the user attributes for cost allocation service-linked role
<a name="ubca-create-SLR"></a>

You don't need to manually create a service-linked role. The service automatically creates the service-linked role for you when you enable user attributes for cost allocation or User-level Budgets on the **Preferences** page of the AWS Cost Management console.

User-level Budgets requires user attributes for cost allocation. If no user attribute is turned on when you enable User-level Budgets, all four user attributes are turned on. If the role already exists, enabling a feature adds that feature's inline policy to the existing role.

If you delete this service-linked role, and then need to create it again, you can use the same process to recreate the role in your account. When you enable user attributes for cost allocation or User-level Budgets, the service creates the service-linked role for you again.

## Editing the user attributes for cost allocation service-linked role
<a name="ubca-edit-SLR"></a>

You can't edit the name or permissions of the `AWSServiceRoleForUserAttributeCostAllocation` service-linked role because various entities might reference the role. However, you can edit the description of the role using IAM. For more information, see [Editing a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#edit-service-linked-role) in the IAM User Guide.

## Deleting the user attributes for cost allocation service-linked role
<a name="ubca-delete-SLR"></a>

If you no longer need to use user attributes for cost allocation or User-level Budgets, we recommend that you delete the `AWSServiceRoleForUserAttributeCostAllocation` service-linked role. That way, you don't have an unused entity that isn't actively monitored or maintained. However, before you can manually delete the service-linked role, you must first disable each feature that you turned on.

### Cleaning up the service-linked role
<a name="ubca-cleanup-SLR"></a>

Before you can use IAM to delete the service-linked role, you must first disable each feature that you turned on, in this order:

1. Disable User-level Budgets. On the **Preferences** page, clear **Enable user-level attribution for AI cost dashboard and AI budgets**, and then save.

1. Disable user attributes for cost allocation. Turn off all user attributes, and then save.

### Manually delete the service-linked role
<a name="ubca-manual-delete-SLR"></a>

Use the IAM console, the AWS CLI, or the AWS API to delete the `AWSServiceRoleForUserAttributeCostAllocation` service-linked role. For more information, see [Deleting a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#delete-service-linked-role) in the *IAM User Guide*.

## Supported Regions for user attributes for cost allocation service-linked roles
<a name="ubca-SLR-regions"></a>

User attributes for cost allocation supports using service-linked roles in all of the AWS Regions where the service is available. For more information, see AWS service endpoints.