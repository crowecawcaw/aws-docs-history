

# Legora integration

Use the Legora connector to bring Legora legal research into AWS Quick. The connector uses the Legora Model Context Protocol (MCP) server, which answers legal questions and supports jurisdiction-scoped research where Legora research capabilities are available. AWS Quick sends your question to Legora and receives a grounded text answer with links back to Legora for citations, source review, and auditability.

The connector uses OAuth with Dynamic Client Registration (DCR). AWS Quick registers an OAuth client with Legora for you, so you don't need to create one. Each user signs in with their own Legora account. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="legora-integration-prerequisites"></a>

Make sure that each user who connects has the following:
+ An active Legora account.
+ The sign-in details that your organization requires for Legora, either single sign-on (SSO) or an email address and password. If your organization requires two-factor authentication, you also need your second factor.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Connect from Browse all
<a name="legora-integration-setup"></a>

Connect to Legora directly from **Browse all**. You don't need to configure anything in Legora first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Legora**, and then choose the add icon (**\+**).

1. Enter your work email, and then sign in with SSO or your password. If your organization requires two-factor authentication, confirm your identity with your second factor.

1. Grant the requested permissions.

## Available actions
<a name="legora-integration-actions"></a>

After you set up the connector, AWS Quick can use the `ask_legora` tool. The tool sends a legal question to Legora and returns a grounded text answer with links back to Legora for citations and source review.

Before you rely on an answer, open the cited sources in Legora and review them.

## Troubleshooting
<a name="legora-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### Legora sign-in fails
<a name="legora-troubleshoot-signin"></a>

Your organization chooses how its members sign in to Legora, and you can't change the sign-in method yourself. If you need a different sign-in method, contact your organization's Legora administrator or IT team. For more information, see [Signing in to Legora](https://support.legora.com/how-do-i-change-the-way-i-log-in-to-legora) on the Legora Support website.