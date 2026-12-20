

# Using service-linked roles for IAM CODA

AWS IAM Cross Organization Delegation and Access (IAM CODA) uses AWS Identity and Access Management (IAM) [service-linked roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#iam-term-service-linked-role). A service-linked role is a unique type of IAM role that is linked directly to IAM CODA. Service-linked roles are predefined by IAM CODA and include all the permissions that the service requires to call other AWS services on your behalf.

A service-linked role makes setting up IAM CODA easier because you don't have to manually add the necessary permissions. IAM CODA defines the permissions of its service-linked roles, and unless defined otherwise, only IAM CODA can assume its roles. The defined permissions include the trust policy and the permissions policy, and that permissions policy cannot be attached to any other IAM entity.

## Service-linked role permissions for IAM CODA
<a name="service-linked-role-permissions"></a>

IAM CODA uses the service-linked role named `AWSServiceRoleForCODA`. IAM CODA uses this role to monitor the deployment of delegations in your account. To view the latest updates, see [IAM CODA updates to AWS managed policies](security-iam-awsmanpol.md#security-iam-awsmanpol-updates).

The `AWSServiceRoleForCODA` service-linked role trusts the following service to assume the role:
+ `coda.amazonaws.com`

The role permissions policy named `AWSCODAServiceRolePolicy` allows IAM CODA to complete the following actions:
+ Read-only permissions for the AWS CloudFormation stacks and StackSets that IAM CODA creates for delegations
+ Read-only permissions for the organization, organizational units, and accounts in AWS Organizations

To view the managed policy for `AWSServiceRoleForCODA`, see [AWS managed policy: AWSCODAServiceRolePolicy](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSCODAServiceRolePolicy). For the policy document, see [AWSCODAServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSCODAServiceRolePolicy.html) in the *AWS Managed Policy Reference*.

You must configure permissions to allow your users, groups, or roles to create, edit, or delete a service-linked role. For more information, see [Service-linked role permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create-service-linked-role.html#service-linked-role-permissions) in the *IAM User Guide*.

## Creating a service-linked role for IAM CODA
<a name="create-service-linked-role"></a>

You don't need to create the `AWSServiceRoleForCODA` service-linked role. When you accept a delegation request, IAM CODA creates the role in the delegation's target account if the account doesn't have it. For a delegation that targets an organization or organizational units, the target account is the organization's management account. If you delete the role, IAM CODA creates it again the next time that you accept a delegation request in the account.

IAM CODA uses your permissions to create the role, so you need the `iam:CreateServiceLinkedRole` permission. For more information, see [Permissions for accepting a delegation request](customer-prerequisites.md#customer-prerequisites-accept-permissions).

## Editing a service-linked role for IAM CODA
<a name="edit-service-linked-role"></a>

You can use IAM to edit the description for the `AWSServiceRoleForCODA` service-linked role. For more information, see [Update a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_update-service-linked-role.html) in the *IAM User Guide*.

## Deleting a service-linked role for IAM CODA
<a name="delete-service-linked-role"></a>

You can delete the `AWSServiceRoleForCODA` role when no delegation that targets the account has the status `ACCEPTED` or `SUSPENDED`. First revoke those delegations, or wait until they end. If you try to delete the role earlier, the deletion fails, and IAM reports that the role is in use by IAM CODA. You can delete the role through the IAM console, IAM API, or AWS CLI. For more information, see [Deleting a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html#id_roles_manage_delete_slr) in the *IAM User Guide*.

## Supported Regions for IAM CODA service-linked roles
<a name="slr-regions"></a>

IAM CODA uses the `AWSServiceRoleForCODA` role in the US East (N. Virginia) Region, which is where the IAM CODA API operates and where IAM CODA creates the stacks for delegations.