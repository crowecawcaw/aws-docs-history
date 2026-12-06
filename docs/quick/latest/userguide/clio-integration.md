

# Clio integration

Use the Clio connector to call on Clio Work for the legal part of a larger task in AWS Quick. Clio Work researches the question, reviews documents, or drafts content by using the matter context and legal sources in your Clio account. It returns the result, the research trail, and the sources to your conversation, so you don't need to move information between apps.

With the Clio connector, you can use Clio Work to do the following:
+ Use matter context from documents, correspondence, deadlines, and history.
+ Research legal questions, with links to the underlying authority.
+ Analyze strengths, weaknesses, risks, and counterarguments.
+ Draft memos, letters, clauses, motions, and other legal documents.
+ Work with Clio Manage and Clio Grow records, if your firm subscribes to those products.
+ Look up court filings and procedural history for US matters.

Firm records stay in Clio. AWS Quick receives only the information that Clio Work returns for each task. Clio Work applies the same access checks to each signed-in user as it does in the Clio Work web app.

The connector uses OAuth with Dynamic Client Registration (DCR). AWS Quick registers an OAuth client with Clio for you, so you don't need to create one. Each user connects with their own Clio Identity login. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="clio-integration-prerequisites"></a>

Make sure that each user who connects has the following:
+ A Clio Identity login linked to a Clio Work user account. Clio Work accounts that sign in only through vLex single sign-on (SSO) aren't supported.
+ A Clio Work license. Your firm's Clio administrator assigns licenses.
+ Access to the email inbox for the Clio account. The first connection might require you to accept an account setup email.
+ To use Clio Grow records, Clio Grow connected to Clio Manage.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Connect from Browse all
<a name="clio-integration-setup"></a>

Connect to Clio directly from **Browse all**. You don't need to configure anything in Clio first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Clio**, and then choose the add icon (**\+**).

1. Sign in with your Clio Identity login. On the **Install Clio Work App: Clio MCP** page, review the requested read and write access, and then choose **Authorize access**.

If your Clio Identity login isn't linked to a Clio Work user yet, a **Check your email** page opens after you sign in. Open the account setup email sent to your Clio account email address, accept the invitation, and then connect again.

## Using Clio Work
<a name="clio-integration-actions"></a>

To use Clio Work, ask AWS Quick to use Clio Work for the legal part of the task. Include the matter or legal question, the result that you need, and what to do with the result afterward. For example: **Use Clio Work to identify the obligations, risks, and deadlines in these agreements, and then create a schedule for the client's implementation plan.**

**Review changes and sources**  
Some Clio Work tools create, update, or delete records in Clio. Review each change before you approve it, and review the returned sources before you rely on the results.

## Troubleshooting
<a name="clio-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

Most setup issues come from licensing or account linking.

### A request returns a Clio Work license error
<a name="clio-troubleshoot-license"></a>

Your Clio user account doesn't have a Clio Work license. Ask your firm's Clio administrator to assign you a Clio Work license, and then connect again.

### No Clio Work user is linked to your Clio account
<a name="clio-troubleshoot-linking"></a>

Complete account linking by accepting the account setup email, and then connect again. Clio limits connection attempts that send a setup email to five per hour. If you reach the limit, wait one hour, and then connect again.