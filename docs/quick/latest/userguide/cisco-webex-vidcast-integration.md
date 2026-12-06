

# Cisco Webex Video Messaging integration

With the Cisco Webex Video Messaging connector, you can manage video updates, retrieve transcripts, and access video metadata from Cisco Webex (formerly known as Vidcast) directly in AWS Quick through natural language.

AWS Quick supports multiple authentication methods for Cisco Webex Video Messaging. Choose the method that best fits your organization's security requirements.
+ **Custom OAuth app** – Uses a customer-managed application registered in the Webex Developer portal. This option gives your organization full control over the OAuth configuration.
+ **Service-to-Service OAuth** – Uses client credentials for server-to-server authentication without user interaction. Suitable for automated workflows.
+ **API Key** – Uses an API key for authentication.

For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="cisco-webex-vidcast-prerequisites"></a>

Make sure that you have the following before you set up the integration.
+ An active Cisco Webex account with access to Webex Video Messaging (Vidcast).
+ For **Custom OAuth app** or **Service-to-Service OAuth**: Access to the [Webex Developer portal](https://developer.webex.com/) on the Cisco website to create an integration and obtain client credentials.
+ For **API Key**: A Webex personal access token or API key with the required scopes.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Configuring Cisco Webex
<a name="cisco-webex-vidcast-source-setup"></a>

For Custom OAuth app or Service-to-Service OAuth authentication, create an integration in the [Webex Developer portal](https://developer.webex.com/) on the Cisco website and add the AWS Quick callback URL `https://{{{region}}}.quicksight.aws.amazon.com/sn/oauthcallback` as a redirect URI. Replace {{{region}}} with your AWS Region (for example, `us-east-1`). For step-by-step instructions, see [Vidcast MCP Server](https://developer.webex.com/mcp/docs/vidcast-mcp-server) on the Webex developer website. Record the Client ID and Client Secret — you need them when you configure AWS Quick. For API Key authentication, generate a Webex personal access token or API key with the required scopes.

## Setting up the connector in AWS Quick
<a name="cisco-webex-vidcast-quicksuite-setup"></a>

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **Cisco Webex Video Messaging**.

1. Enter a **Name** for your connector. Optionally, choose **\+ Add Description** to add a description.

1. For **Connection type**, choose **Public network**.

1. For **OAuth Configuration**, choose one of the following authentication methods and configure the required fields.
   + For **Custom OAuth app**, configure the following fields:
     + **Base URL** – The Webex Video Messaging MCP base URL. Default: `https://mcp.webexapis.com/mcp/vidcast`
     + **Client ID** – The client ID from your Webex Developer portal integration.
     + **Public OAuth client** (Optional) – Select this option if your Webex integration is configured as a public client (no client secret).
     + **Client secret** – The client secret from your Webex Developer portal integration.
     + **Token URL** – The token endpoint. Default: `https://webexapis.com/v1/access_token`
     + **Authorization URL** – The authorization endpoint. Default: `https://webexapis.com/v1/authorize`
     + **Redirect URL** – Pre-filled with the AWS Quick callback URL.
   + For **Service-to-Service OAuth**, configure the following fields:
     + **Base URL** – The Webex Video Messaging MCP base URL. Default: `https://mcp.webexapis.com/mcp/vidcast`
     + **Client ID** – The client ID from your Webex Service App.
     + **Client secret** – The client secret from your Webex Service App.
     + **Token URL** – The token endpoint. Default: `https://webexapis.com/v1/access_token`
   + For **API Key**, configure the following fields:
     + **Base URL** – The Webex Video Messaging MCP base URL. Default: `https://mcp.webexapis.com/mcp/vidcast`
     + **API Key** – The Webex API key or personal access token.
     + **Email** (Optional) – The email address associated with the API key.

1. Choose **Next**.

To finish, authorize and publish the connector as described in the following section.

## Authorize and publish the connector
<a name="cisco-webex-vidcast-quicksuite-setup-publish"></a>

After you choose **Next**, an authorization window opens if your authentication method requires you to sign in.

1. If you chose **Custom OAuth app**, a Webex authorization window opens. Review the requested permissions and choose **Accept**.

1. On the **Review** page, review the available actions for the connector. Choose **Next**.

1. On the **Publish** page, choose who can access the connector. You can enable access for everyone in your organization or search for specific teams or groups.

1. Choose **Publish**.

## Available actions
<a name="cisco-webex-vidcast-actions"></a>

After you set up the connector, the actions exposed by Cisco Webex Video Messaging are available. To see the current set of actions for your connector, go to the connector's **Available actions** view in the AWS Quick console.

## Managing and troubleshooting
<a name="cisco-webex-vidcast-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

### Sign-in fails
<a name="cisco-webex-vidcast-troubleshooting-auth"></a>

This issue applies to Custom OAuth app. Verify that your Cisco Webex account is active and that you can sign in to Webex directly. Confirm that the redirect URI in your Webex Developer portal integration matches the AWS Quick callback URL.

### Invalid client credentials
<a name="cisco-webex-vidcast-troubleshooting-auth-invalid-client-credentials"></a>

Verify that the Client ID and Client secret match the values in your Webex Developer portal integration or Service App.

### API Key authentication fails
<a name="cisco-webex-vidcast-troubleshooting-auth-api-key-authentication-fails"></a>

Verify that the API key has not been revoked and that it has the required scopes for Webex Video Messaging operations.