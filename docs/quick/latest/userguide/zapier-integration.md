

# Zapier integration

With the Zapier connector, you can trigger workflows across thousands of applications that Zapier connects to, directly in AWS Quick through natural language. Use this connector to extend the action capabilities of AWS Quick to any application that you have already configured in your Zapier account.

AWS Quick supports multiple authentication methods for Zapier. Choose the method that best fits your organization's security requirements.
+ **Default OAuth app** – Uses an OAuth application managed by AWS. No additional credentials are needed. Users authenticate directly with their Zapier account.
+ **Custom OAuth app** – Uses a customer-managed OAuth application configured in your Zapier account. This option gives your organization full control over the OAuth configuration.
+ **Service-to-Service OAuth** – Uses client credentials for server-to-server authentication without user interaction. Suitable for automated workflows.
+ **API Key** – Uses an API key for authentication.

For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="zapier-integration-prerequisites"></a>

Make sure that you have the following before you set up the integration.
+ An active Zapier account with the actions or Zaps that you want to expose configured.
+ The AWS Quick integration requires Zapier MCP **Agentic Mode** to work correctly. Managed Mode is not supported.
+ For **Custom OAuth app** or **Service-to-Service OAuth**: OAuth credentials from your Zapier MCP configuration.
+ For **API Key**: A Zapier-issued API key.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Configuring Zapier
<a name="zapier-source-setup"></a>

If you are using **Default OAuth app** authentication, skip this section and proceed to [Setting up the connector in AWS Quick](#zapier-quicksuite-setup).

For Custom OAuth app or Service-to-Service OAuth authentication, configure your Zapier MCP settings on the [Zapier](https://mcp.zapier.com/) website and add the AWS Quick callback URL `https://{{{region}}}.quicksight.aws.amazon.com/sn/oauthcallback` as a redirect URI. Replace {{{region}}} with your AWS Region (for example, `us-east-1`). Record the Client ID and Client Secret — you need them when you configure AWS Quick. For API Key authentication, generate an API key from your Zapier account.

## Setting up the connector in AWS Quick
<a name="zapier-quicksuite-setup"></a>

### Connect from Browse all
<a name="zapier-quick-connect"></a>

If you want to use Default OAuth app authentication, you can connect directly from **Browse all** without additional configuration.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Zapier**, and then choose the add icon (**\+**).

1. Complete the Zapier sign-in flow and grant the requested permissions.

To configure a connector with one of the other authentication methods, create a cloud connector, as described in the following section.

### Create a cloud connector
<a name="zapier-full-setup"></a>

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **Zapier**.

1. Enter a **Name** for your connector. Optionally, choose **\+ Add Description** to add a description.

1. For **Connection type**, choose **Public network**.

1. For **OAuth Configuration**, choose one of the following authentication methods and configure the required fields.
   + For **Default OAuth app**:

     No additional credentials are needed. Choose **Next** to continue.
   + For **Custom OAuth app**, configure the following fields:
     + **Client ID** – The client ID from your Zapier OAuth app.
     + **Public OAuth client** (Optional) – Select this option if your Zapier OAuth app is configured as a public client (no client secret).
     + **Client secret** – The client secret from your Zapier OAuth app.
     + **Token URL** – The token endpoint. Default: `https://mcp.zapier.com/token`
     + **Authorization URL** – The authorization endpoint. Default: `https://mcp.zapier.com/authorize`
     + **Redirect URL** – Pre-filled with the AWS Quick callback URL.
   + For **Service-to-Service OAuth**, configure the following fields:
     + **Client ID** – The client ID from your Zapier OAuth app.
     + **Client secret** – The client secret from your Zapier OAuth app.
     + **Token URL** – The token endpoint. Default: `https://mcp.zapier.com/token`
   + For **API Key**, configure the following fields:
     + **API Key** – The Zapier API key.
     + **Email** (Optional) – The email address associated with the API key.

1. Choose **Next**.

To finish, authorize and publish the connector as described in the following section.

### Authorize and publish the connector
<a name="zapier-full-setup-publish"></a>

After you choose **Next**, an authorization window opens if your authentication method requires you to sign in.

1. If you chose **Default OAuth app** or **Custom OAuth app**, a Zapier authorization window opens. Review the requested permissions and choose **Allow**.

1. On the **Review** page, review the available actions for the connector. The available actions depend on the Zaps that you have configured in your Zapier account. Choose **Next**.

1. On the **Publish** page, choose who can access the connector. You can enable access for everyone in your organization or search for specific teams or groups.

1. Choose **Publish**.

## Available actions
<a name="zapier-integration-actions"></a>

After you set up the connector, the actions that you exposed in your Zapier account are available. Each Zap or action that you authorized in Zapier registers as a callable tool in AWS Quick. To see the current set of actions for your connector, go to the connector's **Available actions** view in the AWS Quick console.

## Managing and troubleshooting
<a name="zapier-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

### Sign-in fails
<a name="zapier-troubleshooting-auth"></a>

This issue applies to Default OAuth app or Custom OAuth app. Verify that your Zapier account is active and that you can sign in to Zapier directly. For Custom OAuth app, confirm that the redirect URI in your Zapier OAuth app matches the AWS Quick callback URL.

### Invalid client credentials
<a name="zapier-troubleshooting-auth-invalid-client-credentials"></a>

This issue applies to Custom OAuth app or Service-to-Service OAuth. Verify that the Client ID and Client secret match the values in your Zapier OAuth app.

### API Key authentication fails
<a name="zapier-troubleshooting-auth-api-key-authentication-fails"></a>

Verify that the API key has not been revoked.

### Expected actions are missing
<a name="zapier-troubleshooting-auth-expected-actions-are-missing"></a>

Verify that the Zaps or actions that you want to use are configured and enabled in your Zapier account.