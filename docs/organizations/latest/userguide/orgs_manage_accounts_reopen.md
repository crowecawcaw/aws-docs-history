

# Reopen a member account in an organization with AWS Organizations

You can reopen a closed member account during the 90-day post-closure period. After 90 days, AWS permanently closes the account, and you can't reopen it.

For more information, see [Closing a member account in an organization with AWS Organizations](orgs_manage_accounts_close.md).

## Reopen a member account from the management account (recommended)
<a name="orgs_manage_accounts_reopen_mgmt"></a>

We recommend that you reopen member accounts from the management account. This approach works for all closed member accounts, including accounts that the management account closed.

**To reopen a member account from the management account**

1. Sign in to the management account.

1. Open the [AWS Support Center](https://console.aws.amazon.com/support/home), and create a case. For the case type, choose **Account and billing**.

1. In the case, ask AWS Support to reopen the member account. Include the member account ID.

## Reopen a self-closed member account (self-service)
<a name="orgs_manage_accounts_reopen_self"></a>

If you closed a member account from the **Account** page, you can reopen it from the same page. For steps, see [Reopen an AWS account](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-reopening.html) in the *AWS Account Management Reference Guide*.

If the member account has a linked AWS GovCloud (US) account, the AWS GovCloud (US) account reopens when you reopen the member account. If the AWS GovCloud (US) account is in an organization whose management account is closed, it stays closed.

Before you reopen a member account, note the following:
+ If the management account closed the member account, you can't reopen it yourself. Contact your organization administrator.
+ The management account must be active. If the management account isn't active or has a billing issue, you can't reopen the member account.
+ Your organization can block reopening with a service control policy (SCP) that denies the `account:ReopenAccount` action.