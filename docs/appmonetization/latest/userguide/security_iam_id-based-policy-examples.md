

# Identity-based policy examples for AWS App Monetization

By default, users and roles don't have permission to create or modify AWS App Monetization resources. To grant users permission to perform actions on the resources that they need, an IAM administrator can create IAM policies.

To learn how to create an IAM identity-based policy by using these example JSON policy documents, see [Create IAM policies (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html) in the *IAM User Guide*.

For details about actions and resource types defined by AWS App Monetization, including the format of the ARNs for each of the resource types, see [Actions, resources, and condition keys for AWS App Monetization](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsappmonetization.html) in the *Service Authorization Reference*.

AWS App Monetization doesn't provide AWS managed policies. Use the examples in this section as a starting point for your own customer managed policies. In each example, replace the Region, account ID, and resource IDs with your own values.

**Topics**
+ [Policy best practices](#security_iam_service-with-iam-policy-best-practices)
+ [Using the AWS App Monetization console](#security_iam_id-based-policy-examples-console)
+ [Allow users to view their own permissions](#security_iam_id-based-policy-examples-view-own-permissions)
+ [Allow full control of one app](#security_iam_id-based-policy-examples-app-admin)
+ [Allow read-only access to all apps](#security_iam_id-based-policy-examples-read-only)
+ [Allow an application to report usage for one app](#security_iam_id-based-policy-examples-usage-reporting)
+ [Deny deleting apps tagged as production](#security_iam_id-based-policy-examples-deny-delete-production)

## Policy best practices
<a name="security_iam_service-with-iam-policy-best-practices"></a>

Identity-based policies determine whether someone can create, access, or delete AWS App Monetization resources in your account. These actions can incur costs for your AWS account. When you create or edit identity-based policies, follow these guidelines and recommendations:
+ **Get started with AWS managed policies and move toward least-privilege permissions** – To get started granting permissions to your users and workloads, use the *AWS managed policies* that grant permissions for many common use cases. They are available in your AWS account. We recommend that you reduce permissions further by defining AWS customer managed policies that are specific to your use cases. For more information, see [AWS managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies) or [AWS managed policies for job functions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html) in the *IAM User Guide*.
+ **Apply least-privilege permissions** – When you set permissions with IAM policies, grant only the permissions required to perform a task. You do this by defining the actions that can be taken on specific resources under specific conditions, also known as *least-privilege permissions*. For more information about using IAM to apply permissions, see [ Policies and permissions in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html) in the *IAM User Guide*.
+ **Use conditions in IAM policies to further restrict access** – You can add a condition to your policies to limit access to actions and resources. For example, you can write a policy condition to specify that all requests must be sent using SSL. You can also use conditions to grant access to service actions if they are used through a specific AWS service, such as CloudFormation. For more information, see [ IAM JSON policy elements: Condition](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html) in the *IAM User Guide*.
+ **Use IAM Access Analyzer to validate your IAM policies to ensure secure and functional permissions** – IAM Access Analyzer validates new and existing policies so that the policies adhere to the IAM policy language (JSON) and IAM best practices. IAM Access Analyzer provides more than 100 policy checks and actionable recommendations to help you author secure and functional policies. For more information, see [Validate policies with IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html) in the *IAM User Guide*.
+ **Require multi-factor authentication (MFA)** – If you have a scenario that requires IAM users or a root user in your AWS account, turn on MFA for additional security. To require MFA when API operations are called, add MFA conditions to your policies. For more information, see [ Secure API access with MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_configure-api-require.html) in the *IAM User Guide*.

For more information about best practices in IAM, see [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) in the *IAM User Guide*.

## Using the AWS App Monetization console
<a name="security_iam_id-based-policy-examples-console"></a>

To access the AWS App Monetization console, you must have a minimum set of permissions. These permissions must allow you to list and view details about the AWS App Monetization resources in your AWS account. If you create an identity-based policy that is more restrictive than the minimum required permissions, the console won't function as intended for entities (users or roles) with that policy.

You don't need to allow minimum console permissions for users that are making calls only to the AWS CLI or the AWS API. Instead, allow access to only the actions that match the API operation that they're trying to perform.

For an example policy that lets a user view AWS App Monetization resources without changing them, see [Allow read-only access to all apps](#security_iam_id-based-policy-examples-read-only).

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

## Allow full control of one app
<a name="security_iam_id-based-policy-examples-app-admin"></a>

With the following policy, you can manage a single app and every pricing plan, billing metric, and one-time price under it. The first statement allows all AWS App Monetization actions on the app ARN and on every ARN beneath it. With the second statement, you can call `ListApps`, which doesn't support resource-level permissions, to find the app.

This policy doesn't allow `CreateApp`, so you can't create additional apps. If you configure cost tracking for the app, also grant `iam:PassRole` on the cost-tracking role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageOneAppAndItsResources",
      "Effect": "Allow",
      "Action": "appmonetization:*",
      "Resource": [
        "arn:aws:appmonetization:us-east-2:111122223333:apps/my-app-id",
        "arn:aws:appmonetization:us-east-2:111122223333:apps/my-app-id/*"
      ]
    },
    {
      "Sid": "ListApps",
      "Effect": "Allow",
      "Action": "appmonetization:ListApps",
      "Resource": "*"
    }
  ]
}
```

## Allow read-only access to all apps
<a name="security_iam_id-based-policy-examples-read-only"></a>

With the following policy, you can view every AWS App Monetization resource in the account without changing anything. You can call all actions whose names begin with `Get` or `List`, which includes the analytics actions such as `GetAppRevenueSummary`. The second statement denies `GetEntitlementDecision`: on an end user's first check, that action can create a subscription to the app's default plan, so it isn't read-only.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyAccessToAllApps",
      "Effect": "Allow",
      "Action": [
        "appmonetization:Get*",
        "appmonetization:List*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyEntitlementChecks",
      "Effect": "Deny",
      "Action": "appmonetization:GetEntitlementDecision",
      "Resource": "*"
    }
  ]
}
```

## Allow an application to report usage for one app
<a name="security_iam_id-based-policy-examples-usage-reporting"></a>

Attach the following policy to the IAM role that your application runs as. With this policy, your application can perform only the runtime actions that it needs: reporting usage events, reporting usage of other AWS services, and checking whether an end user is entitled to a feature. It scopes those actions to a single app, so the role can't report usage for any other app and can't change the app's configuration.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReportUsageForOneApp",
      "Effect": "Allow",
      "Action": [
        "appmonetization:PutEvent",
        "appmonetization:PutAwsServiceEvent",
        "appmonetization:GetEntitlementDecision"
      ],
      "Resource": "arn:aws:appmonetization:us-east-2:111122223333:apps/my-app-id"
    }
  ]
}
```

## Deny deleting apps tagged as production
<a name="security_iam_id-based-policy-examples-deny-delete-production"></a>

The following policy uses the `aws:ResourceTag` condition key to deny the `DeleteApp` action on any app that carries the tag `environment=production`. Because an explicit deny overrides any allow, you can attach this policy alongside a broader policy, such as the full-control example, to protect production apps from deletion.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyDeleteProductionApps",
      "Effect": "Deny",
      "Action": "appmonetization:DeleteApp",
      "Resource": "arn:aws:appmonetization:*:*:apps/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/environment": "production"
        }
      }
    }
  ]
}
```

Tag keys in an `aws:ResourceTag` condition aren't case-sensitive, so this policy matches both `environment` and `Environment` tag keys. Tag values are case-sensitive. For more information, see [IAM JSON policy elements: Condition](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html) in the *IAM User Guide*.