

# Identity-based policy examples for IAM CODA

By default, users and roles don't have permission to create or modify IAM CODA resources. To grant users permission to perform actions on the resources that they need, an IAM administrator can create IAM policies.

To learn how to create an IAM identity-based policy by using these example JSON policy documents, see [Create IAM policies (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html) in the *IAM User Guide*.

For details about actions and resource types defined by IAM CODA, including the format of the ARNs for each of the resource types, see [Actions, resources, and condition keys for AWS IAM CODA](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda.html) and [Actions, resources, and condition keys for AWS IAM CODA Access](https://docs.aws.amazon.com/service-authorization/latest/reference/list_coda-access.html) in the *Service Authorization Reference*.

This section has an example for operators. For the policies that each party needs, see [Prerequisites for service providers](provider-prerequisites.md), [Prerequisites for operators](operator-prerequisites.md), and [Prerequisites for customers](customer-prerequisites.md).

**Topics**
+ [Policy best practices](#security_iam_service-with-iam-policy-best-practices)
+ [Using IAM CODA in the IAM console](#security_iam_id-based-policy-examples-console)
+ [Allow users to view their own permissions](#security_iam_id-based-policy-examples-view-own-permissions)
+ [Allow an operator to access one customer account](#security_iam_id-based-policy-examples-operator)

## Policy best practices
<a name="security_iam_service-with-iam-policy-best-practices"></a>

Identity-based policies determine whether someone can create, access, or delete IAM CODA resources in your account. These actions can incur costs for your AWS account. When you create or edit identity-based policies, follow these guidelines and recommendations:
+ **Get started with AWS managed policies and move toward least-privilege permissions** – To get started granting permissions to your users and workloads, use the *AWS managed policies* that grant permissions for many common use cases. They are available in your AWS account. We recommend that you reduce permissions further by defining AWS customer managed policies that are specific to your use cases. For more information, see [AWS managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies) or [AWS managed policies for job functions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html) in the *IAM User Guide*.
+ **Apply least-privilege permissions** – When you set permissions with IAM policies, grant only the permissions required to perform a task. You do this by defining the actions that can be taken on specific resources under specific conditions, also known as *least-privilege permissions*. For more information about using IAM to apply permissions, see [ Policies and permissions in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html) in the *IAM User Guide*.
+ **Use conditions in IAM policies to further restrict access** – You can add a condition to your policies to limit access to actions and resources. For example, you can write a policy condition to specify that all requests must be sent using SSL. You can also use conditions to grant access to service actions if they are used through a specific AWS service, such as CloudFormation. For more information, see [ IAM JSON policy elements: Condition](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html) in the *IAM User Guide*.
+ **Use IAM Access Analyzer to validate your IAM policies to ensure secure and functional permissions** – IAM Access Analyzer validates new and existing policies so that the policies adhere to the IAM policy language (JSON) and IAM best practices. IAM Access Analyzer provides more than 100 policy checks and actionable recommendations to help you author secure and functional policies. For more information, see [Validate policies with IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html) in the *IAM User Guide*.
+ **Require multi-factor authentication (MFA)** – If you have a scenario that requires IAM users or a root user in your AWS account, turn on MFA for additional security. To require MFA when API operations are called, add MFA conditions to your policies. For more information, see [ Secure API access with MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_configure-api-require.html) in the *IAM User Guide*.

For more information about best practices in IAM, see [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) in the *IAM User Guide*.

## Using IAM CODA in the IAM console
<a name="security_iam_id-based-policy-examples-console"></a>

To access the IAM CODA pages in the IAM console, you must have a minimum set of permissions. These permissions must allow you to list and view details about the IAM CODA resources in your AWS account. If you create an identity-based policy that is more restrictive than the minimum required permissions, the console won't function as intended for entities (users or roles) with that policy.

You don't need to allow minimum console permissions for users that are making calls only to the AWS CLI or the AWS API. Instead, allow access to only the actions that match the API operation that they're trying to perform.

For the permissions that each task needs, see [Prerequisites for service providers](provider-prerequisites.md), [Prerequisites for operators](operator-prerequisites.md), and [Prerequisites for customers](customer-prerequisites.md).

## Allow users to view their own permissions
<a name="security_iam_id-based-policy-examples-view-own-permissions"></a>

This example shows how you might create a policy that allows IAM users to view the inline and managed policies that are attached to their user identity. This policy includes permissions to complete this action on the console or programmatically using the AWS CLI or AWS API.

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "ViewOwnUserInfo",
            "Effect": "Allow",
            "Action": [
                "iam:GetUserPolicy",
                "iam:ListGroupsForUser",
                "iam:ListAttachedUserPolicies",
                "iam:ListUserPolicies",
                "iam:GetUser"
            ],
            "Resource": ["arn:aws:iam::*:user/${aws:username}"]
        },
        {
            "Sid": "NavigateInConsole",
            "Effect": "Allow",
            "Action": [
                "iam:GetGroupPolicy",
                "iam:GetPolicyVersion",
                "iam:GetPolicy",
                "iam:ListAttachedGroupPolicies",
                "iam:ListGroupPolicies",
                "iam:ListPolicyVersions",
                "iam:ListPolicies",
                "iam:ListUsers"
            ],
            "Resource": "*"
        }
    ]
}
```

## Allow an operator to access one customer account
<a name="security_iam_id-based-policy-examples-operator"></a>

The following policy is for an operator in service provider account `111122223333` who works in customer account `444455556666`. This policy doesn't include the permissions to find access groups and capability grants. For the policy that includes them, see [Prerequisites for operators](operator-prerequisites.md).

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "GetGrantContextForOneCustomerAccount",
            "Effect": "Allow",
            "Action": "coda-access:IssueGrantContext",
            "Resource": "arn:aws:coda::111122223333:capability-grant/*",
            "Condition": {
                "StringEquals": {
                    "coda:LinkedAccountId": "444455556666"
                }
            }
        },
        {
            "Sid": "AssumeRolesInOneCustomerAccount",
            "Effect": "Allow",
            "Action": [
                "sts:AssumeRole",
                "sts:SetContext"
            ],
            "Resource": "arn:aws:iam::444455556666:role/*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "sts:RequestContextProviders": "arn:aws:iam::aws:contextProvider/CODA"
                }
            }
        }
    ]
}
```

The statements have the following purposes:
+ `GetGrantContextForOneCustomerAccount` – Allows the operator to get a grant context for the capability grants for that customer account. The resource policy of the access group that the operator specifies must also allow the operator.
+ `AssumeRolesInOneCustomerAccount` – Allows the operator to assume roles in that customer account and in no other account, and only in a request that includes a grant context from IAM CODA. The trust policy of each role still decides whether the operator can assume it.