

# Reopen an AWS account

If you closed your AWS account and do not have an outstanding balance, you can reopen it yourself during the [post-closure period](manage-acct-closing.md#post-closure-period).

How you reopen your account depends on your account type. For standalone, member, and management accounts, you sign in as the root user and reopen the account from the **Account** page. If you signed up with Sign up for AWS (new), you reopen projects and management accounts in AWS Settings instead.

## What you need to know before reopening your account
<a name="reopen-account-considerations"></a>

Before you reopen your AWS account, note the following:
+ **Projects and accounts in AWS Settings**: If you signed up with Sign up for AWS (new), you manage your projects and management account in AWS Settings, and the steps on this page don't apply. For details, see the **New AWS experience** tab.
+ **Self-service requirements**: You can use this self-service process only if you closed the account yourself and your account had no outstanding balance at the time of account closure. You must sign in as the root user of the closed account; you can't reopen an account while signed in as an IAM user or role. You must submit your reopen request within 90 days of closing the account, during the post-closure period.
+ **Accounts closed by AWS**: If AWS closed your account, you can't reopen it yourself. Pay any outstanding balance within 30 days of the date your account was closed, and then contact [AWS Support](https://console.aws.amazon.com/support/home) to reopen your account.
+ **Payments and charges**: Your account must have a valid, unexpired payment method. Because your previous month's bill is finalized at the beginning of the following month, you might have an outstanding balance for usage before closure even if your account had no balance at closure. To review or pay a balance, see [Making payments](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-making-a-payment.html). When you reopen your account, charges resume for any services still running in it. If you didn't stop these services before closing the account, you might have incurred charges during the post-closure period as well.

## How to reopen your account
<a name="reopen-account-procedure"></a>

You can reopen your AWS account by using the following steps, depending on your account type. The steps differ for standalone, member, and management accounts, and for projects and management accounts in the new AWS experience. If you experience any issues while reopening your account, see [Troubleshooting issues with reopening an AWS account](troubleshooting_reopen-account.md).

------
#### [ Standalone account ]

A standalone account is an individually managed account that isn't part of AWS Organizations.

<a name="reopen-standalone-proc"></a>

**To reopen a standalone account from the Account page**

1. [Sign in to the AWS Management Console as the root user](https://docs.aws.amazon.com/signin/latest/userguide/introduction-to-root-user-sign-in-tutorial.html) of the closed AWS account that you want to reopen. You can't reopen an account while signed in as an IAM user or role.

1. In the closed-account banner, choose **Reopen account**.

1. Enter your account ID (displayed at the top of the reopen dialog box) to confirm that you have read and understood the account reopen process.

1. Choose **Reopen account** to submit your request. A message confirms that account reopening has been initiated.

1. Wait for the reopen to complete. When your account is active again, a message confirms that the account has been successfully reopened and that your AWS services and billing have been restored.

**Note**  
This task isn't supported in the AWS CLI or by an API operation from one of the AWS SDKs. You can perform this task only by using the AWS Management Console.

If the account has a linked AWS GovCloud (US) account, the AWS GovCloud (US) account reopens when you reopen the account.

------
#### [ Member account ]

A member account is an AWS account that is part of an organization in AWS Organizations. You can reopen a closed member account in one of two ways.

**Option 1: Reopen a member account from the management account (recommended)**

Your organization administrator can reopen any closed member account, including accounts that the management account closed, by contacting AWS Support from the management account. For steps, see [Reopen a member account in an organization with AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_reopen.html) in the *AWS Organizations User Guide*.

**Option 2: Reopen a self-closed member account (self-service)**

If you closed the member account as the root user from the **Account** page, you can reopen it from the same page.

Before you begin, note the following considerations:
+ A service control policy (SCP) in your organization can prevent you from reopening the account. If this happens, contact your organization administrator.
+ If the management account closed your member account, you can't reopen it yourself. Use option 1.
+ The management account must be active. If the management account isn't active or has a billing issue, you can't reopen the member account.

<a name="reopen-member-proc"></a>

**To reopen a member account from the Account page**

1. [Sign in to the AWS Management Console as the root user](https://docs.aws.amazon.com/signin/latest/userguide/introduction-to-root-user-sign-in-tutorial.html) of the closed member account that you want to reopen. You can't reopen an account while signed in as an IAM user or role.

1. In the closed-account banner, choose **Reopen account**.

1. Enter your account ID (displayed at the top of the reopen dialog box) to confirm that you have read and understood the account reopen process.

1. Choose **Reopen account** to submit your request. A message confirms that account reopening has been initiated.

1. Wait for the reopen to complete. When your account is active again, a message confirms that the account has been successfully reopened and that your AWS services and billing have been restored.

**Note**  
This task isn't supported in the AWS CLI or by an API operation from one of the AWS SDKs. You can perform this task only by using the AWS Management Console.

If the member account has a linked AWS GovCloud (US) account, the AWS GovCloud (US) account reopens when you reopen the member account. If the AWS GovCloud (US) account is in an organization whose management account is closed, it stays closed.

------
#### [ Management account ]

A management account is the AWS account that creates and pays for an organization in AWS Organizations.

<a name="reopen-management-proc"></a>

**To reopen a management account from the Account page**

1. [Sign in to the AWS Management Console as the root user](https://docs.aws.amazon.com/signin/latest/userguide/introduction-to-root-user-sign-in-tutorial.html) of the closed management account that you want to reopen. You can't reopen an account while signed in as an IAM user or role.

1. In the closed-account banner, choose **Reopen account**.

1. Enter your account ID (displayed at the top of the reopen dialog box) to confirm that you have read and understood the account reopen process.

1. Choose **Reopen account** to submit your request. A message confirms that account reopening has been initiated.

1. Wait for the reopen to complete. When your account is active again, a message confirms that the account has been successfully reopened and that your AWS services and billing have been restored.

**Note**  
This task isn't supported in the AWS CLI or by an API operation from one of the AWS SDKs. You can perform this task only by using the AWS Management Console.

If the management account has a linked AWS GovCloud (US) account, the AWS GovCloud (US) account reopens when you reopen the management account.

------
#### [ New AWS experience ]

A new AWS experience account is a project or management account that you created with Sign up for AWS (new) and manage in AWS Settings. You can't reopen these accounts from the **Account** page because they don't have a root user. For information about reopening a closed project or management account, see [Reopening your project](close-project.md#close-project-reopen) in [Close a project in AWS Settings](close-project.md).

------

## What to expect after you reopen your account
<a name="what-to-expect-after-reopening"></a>

After you submit a reopen request, the following occurs:
+ To check the status, refresh the **Account** page. When reopening is complete, the account shows as active and the closed-account banner no longer appears.
+ After the account is active, AWS restores access to its services and resources, and billing resumes.

## Prepare your account for use after reopening
<a name="prepare-account-after-reopening"></a>

Some resources and subscriptions are not restored to a running state automatically. After your account is reopened, you might need to do the following before you can resume normal operations:
+ Start any Amazon EC2 instances that were stopped at account closure. For more information, see [Start an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html#start-ec2-instance) in the *Amazon EC2 User Guide*.
+ Restore Amazon RDS databases from the snapshots created at account closure.
+ Cancel and re-subscribe to any AWS Marketplace subscriptions. Subscriptions aren't automatically restored on account reopening.

## Region availability
<a name="reopen-region-availability"></a>

Self-service account reopening is available in all commercial Regions.