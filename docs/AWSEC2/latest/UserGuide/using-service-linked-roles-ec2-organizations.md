

# Using service-linked roles for Amazon EC2 Organizations integration

Amazon Elastic Compute Cloud uses AWS Identity and Access Management (IAM) [service-linked roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html#iam-term-service-linked-role). A service-linked role is a unique type of IAM role that is linked directly to Amazon EC2. Service-linked roles are predefined by Amazon EC2 and include all the permissions that the service requires to call other AWS services on your behalf. 

A service-linked role makes setting up Amazon EC2 Organizations integration easier because you don't have to manually add the necessary permissions. Amazon EC2 defines the permissions of its service-linked roles, and unless defined otherwise, only Amazon EC2 can assume its roles. The defined permissions include the trust policy and the permissions policy, and that permissions policy cannot be attached to any other IAM entity.

You can delete a service-linked role only after first deleting their related resources. This protects your Amazon EC2 resources because you can't inadvertently remove permission to access the resources.

For information about other services that support service-linked roles, see [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) and look for the services that have **Yes** in the **Service-linked roles** column. Choose a **Yes** with a link to view the service-linked role documentation for that service.

## Service-linked role permissions for Amazon EC2 Organizations integration
<a name="slr-permissions-ec2-organizations"></a>

Amazon EC2 uses the service-linked role named **AWSServiceRoleForEC2Organizations** to access AWS Organizations on your behalf and read the structure of your organization so that you can configure Amazon EC2 Organizations features.

The AWSServiceRoleForEC2Organizations service-linked role trusts the following services to assume the role:
+ `organizations.ec2.amazonaws.com`

The role permissions policy named AWSEC2OrganizationsServiceRolePolicy allows Amazon EC2 to complete the following actions on the specified resources:
+ Action: `organizations:DescribeAccount` on `*`
+ Action: `organizations:DescribeOrganization` on `*`
+ Action: `organizations:DescribeOrganizationalUnit` on `*`
+ Action: `organizations:ListAccounts` on `*`
+ Action: `organizations:ListChildren` on `*`
+ Action: `organizations:ListDelegatedAdministrators` on `*`
+ Action: `organizations:ListRoots` on `*`
+ Action: `account:GetRegionOptStatus` on your AWS account and the accounts in your organization

To view the permissions for this policy, see [AWSEC2OrganizationsServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSEC2OrganizationsServiceRolePolicy.html) in the *AWS Managed Policy Reference*. For more information about this policy and updates to it, see [AWS managed policy: AWSEC2OrganizationsServiceRolePolicy](security-iam-awsmanpol.md#security-iam-awsmanpol-AWSEC2OrganizationsServiceRolePolicy).

You must configure permissions to allow your users, groups, or roles to create, edit, or delete a service-linked role. For more information, see [Service-linked role permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#service-linked-role-permissions) in the *IAM User Guide*.

## Creating a service-linked role for Amazon EC2 Organizations integration
<a name="create-slr-ec2-organizations"></a>

You don't need to manually create a service-linked role. When you call `EnableAwsOrganizationsManagement` from the management account in the AWS Management Console, the AWS CLI, or the AWS API, Amazon EC2 creates the service-linked role for you. 

If you delete this service-linked role, and need to create it again, you can call `EnableAwsOrganizationsManagement` from the management account, and Amazon EC2 creates the service-linked role for you again.

You can also use the IAM console to create a service-linked role with the **EC2 - Organizations** use case. In the AWS CLI or the AWS API, create a service-linked role with the `organizations.ec2.amazonaws.com` service name. For more information, see [Creating a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#create-service-linked-role) in the *IAM User Guide*.

## Editing a service-linked role for Amazon EC2 Organizations integration
<a name="edit-slr-ec2-organizations"></a>

Amazon EC2 does not allow you to edit the AWSServiceRoleForEC2Organizations service-linked role. After you create a service-linked role, you cannot change the name of the role because various entities might reference the role. However, you can edit the description of the role using IAM. For more information, see [Editing a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#edit-service-linked-role) in the *IAM User Guide*.

## Deleting a service-linked role for Amazon EC2 Organizations integration
<a name="delete-slr-ec2-organizations"></a>

If you no longer need to use the Organizations integration feature, we recommend that you delete the AWSServiceRoleForEC2Organizations role. That way you don't have an unused entity that is not actively monitored or maintained. However, you must clean up the resources for your service-linked role before you can manually delete it.

**Note**  
If the Amazon EC2 service is using the role when you try to delete the resources, then the deletion might fail. If that happens, wait for a few minutes and try the operation again.

**To delete the AWSServiceRoleForEC2Organizations service-linked role**

1. Disable EC2 Organizations trusted access by calling `DisableAwsOrganizationsManagement` from the management account in all of the Regions where you enabled it. This cleans up the Amazon EC2 resources that use the service-linked role.

1. Use the IAM console, the AWS CLI, or the AWS API to delete the AWSServiceRoleForEC2Organizations service-linked role. For more information, see [Deleting a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html#delete-service-linked-role) in the *IAM User Guide*.

## Supported Regions for Amazon EC2 Organizations service-linked roles
<a name="slr-regions-ec2-organizations"></a>

Amazon EC2 supports using service-linked roles in all of the Regions where Amazon EC2 is available. For more information, see [AWS Regions and endpoints](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html).