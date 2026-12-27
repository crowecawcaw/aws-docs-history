

# Troubleshooting issues with reopening an AWS account

This information helps you resolve common issues with reopening an AWS account. It applies if you signed up with Sign up for AWS (advanced) or activated advanced features. To compare sign-up options, see [Compare sign-up options](sign-up-for-aws.md).

Use the following information to diagnose and fix common issues with reopening your account. For general information about reopening, see [Reopen an AWS account](manage-acct-reopening.md).

**Topics**
+ [I don't see the Reopen account button](#reopen-no-reopen-button)
+ [I can't sign in to my closed member account to reopen it](#reopen-cant-sign-in-member)
+ [I can't reopen my member account](#reopen-cant-reopen-member)
+ [My account was closed more than 90 days ago](#reopen-more-than-90-days)
+ [AWS closed my account](#reopen-aws-closed-account)
+ [I reopened my account, but my resources aren't running](#reopen-resources-not-running)

## I don't see the Reopen account button
<a name="reopen-no-reopen-button"></a>

The **Reopen account** button doesn't appear in the following cases.

### You signed in as an IAM user or role
<a name="reopen-signed-in-as-iam"></a>

Sign in as the root user of the closed account. If you sign in as an AWS Identity and Access Management (IAM) user or role, the **Reopen account** button doesn't appear. If you can't sign in as the root user, see Troubleshooting issues with the root user in the IAM User Guide.

### You closed a project in AWS Settings
<a name="reopen-closed-project"></a>

If you signed up with Sign up for AWS (new), you close and reopen projects in AWS Settings, not on the **Account** page. Projects don't have a root user. To reopen a closed project or management account, see [Reopening your project](close-project.md#close-project-reopen) in [Close a project in AWS Settings](close-project.md).

## I can't sign in to my closed member account to reopen it
<a name="reopen-cant-sign-in-member"></a>

If you can't sign in to your closed member account, contact your organization administrator. The organization administrator can reopen the account from the management account. For steps, see [Reopen a member account in an organization with AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_reopen.html).

## I can't reopen my member account
<a name="reopen-cant-reopen-member"></a>

You might see a message that your member account can't be reopened. This happens for one of these reasons.

### Your organization closed the account
<a name="reopen-org-closed-account"></a>

If your organization closed the member account, you can't reopen it yourself. Ask your organization administrator to reopen it from the management account. For steps, see [Reopen a member account in an organization with AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_reopen.html).

### The management account isn't active
<a name="reopen-management-not-active"></a>

If the management account isn't active or has a billing issue, you can't reopen the member account. Ask your organization administrator for help.

### An SCP blocks reopening
<a name="reopen-scp-blocks"></a>

Your organization can use a service control policy (SCP) to deny the `account:ReopenAccount` action. If so, ask your organization administrator for help.

## My account was closed more than 90 days ago
<a name="reopen-more-than-90-days"></a>

After the 90-day post-closure period, AWS permanently closes your account. You can't reopen a permanently closed account, and AWS deletes its content.

## AWS closed my account
<a name="reopen-aws-closed-account"></a>

If AWS closed your account, you can't reopen it yourself. Contact AWS Support.

## I reopened my account, but my resources aren't running
<a name="reopen-resources-not-running"></a>

Some resources don't restart automatically. Start any Amazon Elastic Compute Cloud (Amazon EC2) instances that stopped at closure. Restore Amazon Relational Database Service (Amazon RDS) databases from the snapshots taken at closure. Re-subscribe to any AWS Marketplace subscriptions. For more information, see [Prepare your account for use after reopening](manage-acct-reopening.md#prepare-account-after-reopening).