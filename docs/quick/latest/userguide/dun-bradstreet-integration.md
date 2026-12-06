

# Dun & Bradstreet integration

With the Dun & Bradstreet connector, you can look up company profiles, credit risk data, and business intelligence directly in AWS Quick through natural language.

AWS Quick supports multiple authentication methods for Dun & Bradstreet. Choose the method that best fits your organization's security requirements.
+ The Custom OAuth app method uses a customer-managed OAuth application registered in the Dun & Bradstreet developer portal. This option gives your organization full control over the OAuth configuration.
+ The Service-to-Service OAuth method uses client credentials for server-to-server authentication without user interaction. It is suitable for automated workflows.

For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="dnb-integration-prerequisites"></a>

Make sure that you have the following before you set up the integration.
+ An active Dun & Bradstreet D&B Direct\+ account with access to the data products you want to query.
+ For **Custom OAuth app** or **Service-to-Service OAuth**: OAuth credentials from your Dun & Bradstreet developer portal.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Configuring Dun & Bradstreet
<a name="dnb-source-setup"></a>

For Custom OAuth app or Service-to-Service OAuth authentication, register an OAuth app in the Dun & Bradstreet developer portal and add the AWS Quick callback URL `https://{{{region}}}.quicksight.aws.amazon.com/sn/oauthcallback` as a redirect URI. Replace {{{region}}} with your AWS Region (for example, `us-east-1`). For authentication details, see [Authentication](https://directplus.documentation.dnb.com/html/pages/Authentication.html) on the [D&B Direct\+ documentation website](https://directplus.documentation.dnb.com/). Record the Client ID and Client Secret — you need them when you configure AWS Quick.

## Setting up the connector in AWS Quick
<a name="dnb-quicksuite-setup"></a>

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **Dun & Bradstreet**.

1. Enter a **Name** for your connector. Optionally, choose **\+ Add Description** to add a description.

1. For **Connection type**, choose **Public network**.

1. For **OAuth Configuration**, choose one of the following authentication methods and configure the required fields.
   + For **Custom OAuth app**, configure the following fields:
     + **Base URL** – The Dun & Bradstreet MCP base URL. Default: `https://plus.dnb.com/v2/mcp`
     + **Client ID** – The client ID from your Dun & Bradstreet OAuth app.
     + **Public OAuth client** (Optional) – Select this option if your Dun & Bradstreet OAuth app is configured as a public client (no client secret).
     + **Client secret** – The client secret from your Dun & Bradstreet OAuth app.
     + **Token URL** – The token endpoint. Default: `https://plus.dnb.com/v2/mcp/token`
     + **Authorization URL** – The authorization endpoint. Default: `https://plus.dnb.com/v2/mcp/authorize`
     + **Redirect URL** – Pre-filled with the AWS Quick callback URL.
   + For **Service-to-Service OAuth**, configure the following fields:
     + **Base URL** – The Dun & Bradstreet MCP base URL. Default: `https://plus.dnb.com/v2/mcp`
     + **Client ID** – The client ID from your Dun & Bradstreet OAuth app.
     + **Client secret** – The client secret from your Dun & Bradstreet OAuth app.
     + **Token URL** – The token endpoint. Default: `https://plus.dnb.com/v2/mcp/token`

1. Choose **Next**.

To finish, authorize and publish the connector as described in the following section.

## Authorize and publish the connector
<a name="dnb-quicksuite-setup-publish"></a>

After you choose **Next**, an authorization window opens if your authentication method requires you to sign in.

1. If you chose **Custom OAuth app**, a Dun & Bradstreet authorization window opens. Review the requested permissions and choose **Allow**.

1. On the **Review** page, review the available actions for the connector. Choose **Next**.

1. On the **Publish** page, choose who can access the connector. You can enable access for everyone in your organization or search for specific teams or groups.

1. Choose **Publish**.

## Available actions
<a name="dnb-integration-actions"></a>

After you set up the connector, the actions exposed by Dun & Bradstreet are available. To see the current set of actions for your connector, go to the connector's **Available actions** view in the AWS Quick console.

## Managing and troubleshooting
<a name="dnb-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

### Sign-in fails
<a name="dnb-troubleshooting-auth"></a>

This issue applies to Custom OAuth app. Verify that your Dun & Bradstreet account is active. Confirm that the redirect URI in your Dun & Bradstreet OAuth app matches the AWS Quick callback URL.

### Invalid client credentials
<a name="dnb-troubleshooting-auth-invalid-client-credentials"></a>

Verify that the Client ID and Client secret match the values in your Dun & Bradstreet OAuth app.