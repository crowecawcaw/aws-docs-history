

# Account verification and recovery with Account Resolution Center

Account Resolution Center is a guided experience in the AWS Support Center. It helps you resolve certain restrictions on your AWS account by completing the steps that AWS requests.

## What is Account Resolution Center?
<a name="arc-what-is"></a>

Account Resolution Center guides you through two supported workflows: identity verification and account recovery after unauthorized access. When your account requires one of these workflows, AWS shows it in Account Resolution Center. Complete the requested steps to work toward restoring access.

Account Resolution Center offers these guided workflows:
+ **Identity verification**. Confirm your account identity or business identity when AWS needs additional information to verify your account.
+ **Recover your account after unauthorized access**. Review and remove unauthorized resources after unauthorized activity on your account or after an API key is exposed on the public internet. In some cases, you must reactivate your account before continuing with account recovery. Account Resolution Center guides you through this prerequisite.

The workflow and steps you see depend on your account restriction. Not every step applies to every account. Account Resolution Center shows only the workflow and steps that you need to complete.

## Navigate to Account Resolution Center
<a name="arc-navigate"></a>

When AWS requires you to complete a workflow, AWS sends an email to the root user email address for your account. Follow the link in the email to open Account Resolution Center.

You can also open Account Resolution Center from AWS Support Center. Sign in as the root user of the affected account.

## When to use Account Resolution Center
<a name="arc-when-to-use"></a>

If a workflow is required, AWS sends a notice about your account status to the email address associated with your AWS account. The notice includes a link to Account Resolution Center, where you can view and complete the required workflow.

AWS never asks for your password, multi-factor authentication code, or root user credentials by email or phone.

Account Resolution Center is the place to:
+ Verify your account identity or business identity when AWS requests it.
+ Recover your account after unauthorized access by reviewing and removing affected resources.
+ Track the support cases and documents related to these workflows.

## Who can access Account Resolution Center
<a name="arc-who-can-access"></a>

Only the root user of the account can use Account Resolution Center. Sign in as the root user with the email address and password for the account. For more information, see [AWS account root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html) in the *IAM User Guide*.

If you sign in as an AWS Identity and Access Management (IAM) user or an IAM role, Account Resolution Center shows an error and you cannot continue. Switch to the root user to proceed.

## Open Account Resolution Center
<a name="arc-open"></a>

Use these steps to open Account Resolution Center from AWS Support Center instead of using the link in an AWS email.

**To open Account Resolution Center**

1. Sign in to the [AWS Support Center](https://console.aws.amazon.com/support) as the root user of the affected account.

1. Open Account Resolution Center.

1. On the Account Resolution Center home page, review the available workflows and their status.

## Understand the Account Resolution Center home page
<a name="arc-home-page"></a>

The Account Resolution Center home page is your starting point. It shows the workflows that AWS has created for your account, along with two tabs that help you track related work.

The Account Resolution Center home page includes:
+ **Action cards**. Each card represents a workflow, such as identity verification or account recovery. The card shows the current status and the next step that you can take. A card can also appear as blocked and explain why the workflow is not yet available.
+ **Account review cases**. This tab lists the support cases related to your Account Resolution Center workflows. Choose a case ID to open the case in AWS Support Center.
+ **Uploaded documents**. This tab lists the names and upload dates of documents related to your workflows.

When no workflow needs your attention, the page shows **No actions required**. If all listed workflows are resolved, it also shows the account status as **Active**.

The following image shows the Account Resolution Center home page when no workflows need your attention:

![Account Resolution Center home page for account 1111-2222-3333 showing the No actions required status.](https://docs.aws.amazon.com/awssupport/latest/user/images/arc-home-page.png)


If your account must be reactivated first, the Account Resolution Center home page shows a **Reactivate account** action. Complete reactivation before you start account recovery. For more information about reactivating your account, see [Reactivate your account](arc-reactivate-account.md).

**Topics**
+ [What is Account Resolution Center?](#arc-what-is)
+ [Navigate to Account Resolution Center](#arc-navigate)
+ [When to use Account Resolution Center](#arc-when-to-use)
+ [Who can access Account Resolution Center](#arc-who-can-access)
+ [Open Account Resolution Center](#arc-open)
+ [Understand the Account Resolution Center home page](#arc-home-page)
+ [Verify your identity](arc-verify-identity.md)
+ [Request a second review](arc-request-second-review.md)
+ [Recover your account after unauthorized access](arc-recover-account.md)
+ [Reactivate your account](arc-reactivate-account.md)
+ [Get help in Account Resolution Center](arc-get-help.md)
+ [Troubleshooting Account Resolution Center](arc-troubleshooting.md)