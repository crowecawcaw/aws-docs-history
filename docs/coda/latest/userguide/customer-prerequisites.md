

# Prerequisites for customers

Before you manage delegations in AWS IAM Cross Organization Delegation and Access (IAM CODA), make sure that you use the correct account and that you have the required permissions.

## Account
<a name="customer-prerequisites-account"></a>

You respond to delegation requests and renewals, and revoke delegations, in the delegation's target account:
+ If the delegation targets an organization in AWS Organizations or its organizational units, the target account is the organization's management account. A delegated administrator account can't respond for the organization. The organization must have all features enabled.
+ If the delegation targets a single account, the target account is that account.

Unlike a service provider's account, your account doesn't need an AWS Support plan.

## Permissions
<a name="customer-prerequisites-permissions"></a>

Your AWS Identity and Access Management (IAM) principal in the target account needs permission for the following IAM CODA actions:
+ To view delegation requests and delegations: `coda:ListDelegations` and `coda:GetDelegation`.
+ To view the capability grants of a delegation: `coda:ListCapabilityGrants`.
+ To accept a delegation request: `coda:AcceptDelegation`, and the permissions in [Permissions for accepting a delegation request](#customer-prerequisites-accept-permissions).
+ To reject a delegation request: `coda:RejectDelegation`.
+ To accept or reject a delegation renewal: `coda:AcceptDelegationRenewal` and `coda:RejectDelegationRenewal`.
+ To revoke a delegation: `coda:RevokeDelegation`.

To remove the deployed resources after a delegation ends, you need permissions to delete the AWS CloudFormation stack and the resources in it. For instructions, see [Remove the resources for a delegation that has ended](customer-remove-resources.md).

When you accept a delegation request, IAM CODA uses your permissions to create a CloudFormation stack and the IAM CODA service-linked role in the target account. If a capability provisions a role, the stack creates the IAM roles. For an organization or organizational units, IAM CODA also uses StackSets and Organizations, and activates trusted access for StackSets if it isn't already active. For more information, see [How IAM CODA deploys roles in your accounts](customer-role-deployment.md).

Before you accept, review the request and its policies as described in [Accept or reject a delegation request](customer-delegation-request.md).

### Permissions for accepting a delegation request
<a name="customer-prerequisites-accept-permissions"></a>

In the following policies, every statement except `ReviewAndAcceptDelegation` has a condition on the `aws:CalledVia` condition key. The condition limits the statement to requests that IAM CODA makes on your behalf when you accept a delegation request. A principal can't use these permissions to call other AWS services directly.

The following policy includes the permissions that you need to review and accept a delegation request that targets a single account. If no capability in the package provisions a role, the `CreateRolesForDelegation` statement isn't needed.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReviewAndAcceptDelegation",
            "Effect": "Allow",
            "Action": [
                "coda:AcceptDelegation",
                "coda:GetDelegation",
                "coda:ListDelegations"
            ],
            "Resource": "*"
        },
        {
            "Sid": "CreateStackForDelegation",
            "Effect": "Allow",
            "Action": [
                "cloudformation:CreateStack",
                "cloudformation:DescribeStacks",
                "cloudformation:GetTemplate",
                "cloudformation:TagResource"
            ],
            "Resource": "*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": [
                        "coda.amazonaws.com"
                    ]
                }
            }
        },
        {
            "Sid": "CreateRolesForDelegation",
            "Effect": "Allow",
            "Action": [
                "iam:AttachRolePolicy",
                "iam:CreateRole",
                "iam:GetRole",
                "iam:GetRolePolicy",
                "iam:PutRolePolicy",
                "iam:TagRole",
                "iam:UntagRole"
            ],
            "Resource": "*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": [
                        "coda.amazonaws.com"
                    ]
                }
            }
        },
        {
            "Sid": "CreateCodaServiceLinkedRole",
            "Effect": "Allow",
            "Action": "iam:CreateServiceLinkedRole",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:AWSServiceName": "coda.amazonaws.com"
                },
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": [
                        "coda.amazonaws.com"
                    ]
                }
            }
        }
    ]
}
```

The statements have the following purposes:
+ `ReviewAndAcceptDelegation` – Required to view the delegation request and to accept it.
+ `CreateStackForDelegation` – Required to create the CloudFormation stack for the delegation.
+ `CreateRolesForDelegation` – Required for the stack to create the IAM roles.
+ `CreateCodaServiceLinkedRole` – Required to create the IAM CODA service-linked role in the target account.

The following policy includes the permissions that you need to review and accept a delegation request that targets an organization or organizational units. If the delegation targets organizational units, or no capability in the package provisions a role, the `iam` role actions in the `DeployStackAndRoles` statement, except `iam:GetRole`, aren't needed. CloudFormation uses `iam:GetRole` when it activates trusted access.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReviewAndAcceptDelegation",
            "Effect": "Allow",
            "Action": [
                "coda:AcceptDelegation",
                "coda:GetDelegation",
                "coda:ListDelegations"
            ],
            "Resource": "*"
        },
        {
            "Sid": "DeployStackAndRoles",
            "Effect": "Allow",
            "Action": [
                "cloudformation:ActivateOrganizationsAccess",
                "cloudformation:CreateStack",
                "cloudformation:CreateStackInstances",
                "cloudformation:CreateStackSet",
                "cloudformation:DescribeOrganizationsAccess",
                "cloudformation:DescribeStackSetOperation",
                "cloudformation:DescribeStacks",
                "cloudformation:GetTemplate",
                "cloudformation:GetTemplateSummary",
                "cloudformation:ListStackSetOperationResults",
                "cloudformation:TagResource",
                "iam:AttachRolePolicy",
                "iam:CreateRole",
                "iam:GetRole",
                "iam:GetRolePolicy",
                "iam:PutRolePolicy",
                "iam:TagRole",
                "iam:UntagRole",
                "organizations:ListAccountsForParent",
                "organizations:ListRoots"
            ],
            "Resource": "*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": [
                        "coda.amazonaws.com"
                    ]
                }
            }
        },
        {
            "Sid": "CreateCodaServiceLinkedRole",
            "Effect": "Allow",
            "Action": "iam:CreateServiceLinkedRole",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:AWSServiceName": "coda.amazonaws.com"
                },
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": [
                        "coda.amazonaws.com"
                    ]
                }
            }
        },
        {
            "Sid": "ActivateTrustedAccessForStackSets",
            "Effect": "Allow",
            "Action": "organizations:EnableAWSServiceAccess",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "organizations:ServicePrincipal": "member.org.stacksets.cloudformation.amazonaws.com"
                },
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": [
                        "coda.amazonaws.com"
                    ]
                }
            }
        },
        {
            "Sid": "CreateStackSetsServiceLinkedRole",
            "Effect": "Allow",
            "Action": "iam:CreateServiceLinkedRole",
            "Resource": "arn:aws:iam::*:role/aws-service-role/stacksets.cloudformation.amazonaws.com/AWSServiceRoleForCloudFormationStackSetsOrgAdmin",
            "Condition": {
                "StringEquals": {
                    "iam:AWSServiceName": "stacksets.cloudformation.amazonaws.com"
                },
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": [
                        "coda.amazonaws.com"
                    ]
                }
            }
        }
    ]
}
```

The statements have the following purposes:
+ `ReviewAndAcceptDelegation` – Required to view the delegation request and to accept it.
+ `DeployStackAndRoles` – Required to read the organization's root and organizational units, to check and activate trusted access for StackSets, to create the CloudFormation stack and the StackSet, and to create the IAM roles in the management account.
+ `CreateCodaServiceLinkedRole` – Required to create the IAM CODA service-linked role in the target account.
+ `ActivateTrustedAccessForStackSets` – Required to activate trusted access for StackSets if it isn't already active.
+ `CreateStackSetsServiceLinkedRole` – Required for CloudFormation to create the service-linked role that StackSets uses in the management account when trusted access is activated.