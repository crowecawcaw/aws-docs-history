

# Using service-linked roles for Amazon VPC SSE connect

Amazon VPC SSE connect uses IAM service-linked roles. A service-linked role is a unique type of IAM role that is linked directly to SSE connect. Service-linked roles are predefined by SSE connect and include all the permissions that the service requires to call other AWS services on your behalf.

A service-linked role makes setting up SSE connect easier because you don't have to manually add the necessary permissions. SSE connect defines the permissions of its service-linked roles, and unless defined otherwise, only SSE connect can assume its roles. The defined permissions include the trust policy and the permissions policy, and that permissions policy cannot be attached to any other IAM entity.

You can delete a service-linked role only after first deleting the related resources. This protects your SSE connect resources because you can't inadvertently remove permission to access them.

## Service-linked role permissions for SSE connect
<a name="sse-connect-slr-permissions"></a>

SSE connect uses the service-linked role named AWSServiceRoleForSSEConnect.

The AWSServiceRoleForSSEConnect service-linked role trusts the following service to assume the role:
+ `sseconnect.networkmanager.amazonaws.com`

This service-linked role uses the managed policy SSEConnectServiceRolePolicy, which allows SSE connect to complete the following actions:
+ Read the integration secret that your SSE provider stores in AWS Secrets Manager in your account. The provider stores this secret during account linking. SSE connect uses the secret to provision and operate your SSE connect with the provider. SSE connect can read only secrets in the same account whose names start with `sse-connect-` and contain `-key-`, and that have a `created_by` tag.
+ List secret metadata so that SSE connect can find the provider's secret by name. Listing doesn't return secret values.

The policy doesn't allow SSE connect to create, change, rotate, or delete secrets. To view the permissions for this policy, see [SSEConnectServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/SSEConnectServiceRolePolicy.html) in the *AWS Managed Policy Reference*.

## Create a service-linked role for SSE connect
<a name="sse-connect-slr-create"></a>

You don't need to manually create a service-linked role. When you create an SSE connect in the AWS Management Console, the AWS CLI, or the AWS API, SSE connect creates the service-linked role for you.

The IAM identity that creates the SSE connect must have the `iam:CreateServiceLinkedRole` permission. If it doesn't, the request to create the SSE connect fails. For more information, see [Service-linked role permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create-service-linked-role.html#service-linked-role-permissions) in the *IAM User Guide*.

If you delete this service-linked role and then need to create it again, you can use the same process to recreate the role in your account. You can also create the role yourself. The following AWS CLI command creates the service-linked role:

```bash
aws iam create-service-linked-role --aws-service-name sseconnect.networkmanager.amazonaws.com
```

## Edit a service-linked role for SSE connect
<a name="sse-connect-slr-edit"></a>

SSE connect does not allow you to edit the AWSServiceRoleForSSEConnect service-linked role. After you create a service-linked role, you cannot change the name of the role because various entities might reference the role. However, you can edit the description of the role using IAM. For more information, see [Edit a service-linked role description](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_update-service-linked-role.html#edit-service-linked-role-iam-console) in the *IAM User Guide*.

## Delete a service-linked role for SSE connect
<a name="sse-connect-slr-delete"></a>

If you no longer use SSE connect, delete the AWSServiceRoleForSSEConnect role. That way you don't have an unused entity that is not actively monitored or maintained.

You must delete all of your SSE connects before you can delete the role. If an SSE connect still exists, the deletion fails and the deletion status lists the SSE connects that use the role.

You can use the IAM console, the AWS CLI, or the IAM API to delete the role. For more information, see [Delete a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html#id_roles_manage_delete_slr) in the *IAM User Guide*.

## Supported Regions for SSE connect service-linked roles
<a name="sse-connect-slr-regions"></a>

SSE connect supports using service-linked roles in all of the Regions where the service is available.