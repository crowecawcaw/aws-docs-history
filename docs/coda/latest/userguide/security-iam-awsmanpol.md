

# AWS managed policies for IAM CODA

An AWS managed policy is a standalone policy that is created and administered by AWS. AWS managed policies are designed to provide permissions for many common use cases so that you can start assigning permissions to users, groups, and roles.

Keep in mind that AWS managed policies might not grant least-privilege permissions for your specific use cases because they're available for all AWS customers to use. We recommend that you reduce permissions further by defining [ customer managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#customer-managed-policies) that are specific to your use cases.

You cannot change the permissions defined in AWS managed policies. If AWS updates the permissions defined in an AWS managed policy, the update affects all principal identities (users, groups, and roles) that the policy is attached to. AWS is most likely to update an AWS managed policy when a new AWS service is launched or new API operations become available for existing services.

For more information, see [AWS managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies) in the *IAM User Guide*.

AWS IAM Cross Organization Delegation and Access (IAM CODA) has the following AWS managed policies.

## AWS managed policy: AWSCODAServiceRolePolicy
<a name="security-iam-awsmanpol-AWSCODAServiceRolePolicy"></a>

IAM CODA uses the `AWSCODAServiceRolePolicy` AWS managed policy. This managed policy is attached to the `AWSServiceRoleForCODA` service-linked role. The policy allows the service-linked role to complete actions for you. You can't attach this policy to your IAM entities. For more information, see [Using service-linked roles for IAM CODA](using-service-linked-roles.md).

This policy grants permissions that allow IAM CODA to monitor the deployment of delegations on your behalf.

**Permissions details**

This policy includes the following permissions.
+ `cloudformation` – Allows IAM CODA to describe AWS CloudFormation stacks, StackSets, StackSet operations, and stack instances, and to list StackSet operations and stack instances.
+ `organizations` – Allows IAM CODA to describe accounts, organizational units, and the organization in AWS Organizations, and to list accounts, roots, and the parents and children of organizational units.

To view the permissions for this policy, see [AWSCODAServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSCODAServiceRolePolicy.html) in the *AWS Managed Policy Reference*.

For a list of changes to the policy, see [IAM CODA updates to AWS managed policies](#security-iam-awsmanpol-updates).

## AWS managed policy: AWSCODAPermissionsBoundary
<a name="security-iam-awsmanpol-AWSCODAPermissionsBoundary"></a>

IAM CODA uses the `AWSCODAPermissionsBoundary` AWS managed policy. For each capability that provisions an IAM role, IAM CODA uses this policy as the role's permissions boundary. For more information about permissions boundaries, see [Permissions boundaries for IAM entities](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html) in the *IAM User Guide*.

You can also attach `AWSCODAPermissionsBoundary` to your users, groups, and roles. Use it only as the permissions boundary of a user or a role. If you attach it as a permissions policy, it allows almost all actions on all resources.

**Permissions details**

A permissions boundary sets the maximum permissions that a role can have. It doesn't grant permissions. As a permissions boundary, this policy has the following effect.
+ It doesn't limit actions, except `iam:CreateRole`, `iam:CreateUser`, `iam:PutRolePermissionsBoundary`, `iam:DeleteRolePermissionsBoundary`, and `sts:AssumeRoot`.
+ It limits `iam:CreateRole`, `iam:CreateUser`, and `iam:PutRolePermissionsBoundary` to roles and users that use `AWSCODAPermissionsBoundary` as their permissions boundary, and it never allows `iam:DeleteRolePermissionsBoundary` or `sts:AssumeRoot`.

To view the permissions for this policy, see [AWSCODAPermissionsBoundary](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSCODAPermissionsBoundary.html) in the *AWS Managed Policy Reference*.

For a list of changes to the policy, see [IAM CODA updates to AWS managed policies](#security-iam-awsmanpol-updates).

## IAM CODA updates to AWS managed policies
<a name="security-iam-awsmanpol-updates"></a>

View details about updates to AWS managed policies for IAM CODA since this service began tracking these changes. For automatic alerts about changes to this page, subscribe to the RSS feed on the IAM CODA [Document history](doc-history.md) page.


| Change | Description | Date | 
| --- | --- | --- | 
| [AWSCODAServiceRolePolicy](#security-iam-awsmanpol-AWSCODAServiceRolePolicy) – New policy | IAM CODA added a new policy that allows IAM CODA to monitor the deployment of delegations on your behalf. | December 16, 2026 | 
| [AWSCODAPermissionsBoundary](#security-iam-awsmanpol-AWSCODAPermissionsBoundary) – New policy | IAM CODA added a new policy that it uses as the permissions boundary of the IAM roles that it provisions. | December 16, 2026 | 
| IAM CODA started tracking changes | IAM CODA started tracking changes for its AWS managed policies. | December 16, 2026 | 