

# Google Chat integration

With the Google Chat connector, you can send messages, manage spaces, and interact with chat threads from your Google Workspace account directly in AWS Quick through natural language.

Google Chat uses Custom OAuth app authentication. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="google-chat-prerequisites"></a>

Make sure that you have the following before you set up the integration.
+ An active Google Workspace account with access to the Google Chat spaces that you want to use.
+ An OAuth 2.0 client registered in the Google Cloud console for your Google Workspace project, with the Google Chat API enabled.
+ A Google Chat App configured in the Google Cloud console under the Google Chat API settings. The Chat App must be configured before you can use the Chat API to send messages and interact with spaces. For more information, see [Configure the Google Chat App](#google-chat-app-setup).
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Configuring Google Cloud
<a name="google-chat-source-setup"></a>

For Custom OAuth app authentication, create an OAuth 2.0 client in the [Google Cloud console](https://console.cloud.google.com/) on the Google Cloud website, enable the Google Chat API for your project, configure the OAuth consent screen with the Chat scopes that you need (for example, `chat.messages`, `chat.spaces`), and add the AWS Quick callback URL `https://{{{region}}}.quicksight.aws.amazon.com/sn/oauthcallback` as an authorized redirect URI. Replace {{{region}}} with your AWS Region (for example, `us-east-1`). For step-by-step instructions, see [Google Chat API](https://developers.google.com/workspace/chat) on the Google Workspace developer website. Record the Client ID and Client Secret — you need them when you configure AWS Quick.

### Configure the Google Chat App
<a name="google-chat-app-setup"></a>

Before you can use the Google Chat API, you must configure a Google Chat App in the Google Cloud console. The Chat App is the identity under which your integration interacts with Google Chat spaces and threads.

1. In the [Google Cloud console](https://console.cloud.google.com/) on the Google Cloud website, navigate to **APIs & Services** and confirm that the **Google Chat API** is enabled for your project.

1. Choose **Google Chat API**, then choose the **Configuration** tab.

1. Enter the following Chat App details:
   + **App name**. A display name for the Chat App (for example, "AWS Quick Integration").
   + **Avatar URL** (Optional). A URL to an image that represents the Chat App in Google Chat.
   + **Description**. A brief description of the Chat App's purpose.

1. Under **Interactive features**, configure the features that your integration requires. If your integration only sends messages and does not need to receive events from Google Chat, you can leave interactive features turned off.

1. Under **Visibility**, choose who can install the Chat App in your Google Workspace domain. You can make the app available to specific people or to everyone in your organization.

1. Choose **Save**.

For more information about configuring Google Chat Apps, see [Google Chat app overview](https://developers.google.com/workspace/chat/overview) on the Google Workspace developer website.

## Setting up the connector in AWS Quick
<a name="google-chat-quicksuite-setup"></a>

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **Google Chat**.

1. Enter a **Name** for your connector. Optionally, choose **\+ Add Description** to add a description.

1. For **Connection type**, choose **Public network**.

1. For **OAuth Configuration**, choose **Custom OAuth app** and configure the following fields:
   + **Base URL** – The Google Chat MCP base URL.
   + **Client ID** – The OAuth client ID from your Google Cloud OAuth 2.0 client.
   + **Public OAuth client** (Optional) – Select this option if your Google Cloud OAuth 2.0 client is configured as a public client (no client secret).
   + **Client secret** – The client secret from your Google Cloud OAuth 2.0 client.
   + **Token URL** – The Google OAuth token endpoint.
   + **Authorization URL** – The Google OAuth authorization endpoint.
   + **Redirect URL** – Pre-filled with the AWS Quick callback URL.

1. Choose **Next**.

To finish, authorize and publish the connector. For more information, see [Authorize and publish the connector](#google-chat-quicksuite-setup-publish).

## Authorize and publish the connector
<a name="google-chat-quicksuite-setup-publish"></a>

After you choose **Next**, an authorization window opens if your authentication method requires you to sign in.

1. A Google sign-in window opens. Review the requested permissions and choose **Allow**.

1. On the **Review** page, review the available actions for the connector. Choose **Next**.

1. On the **Publish** page, choose who can access the connector. You can enable access for everyone in your organization or search for specific teams or groups.

1. Choose **Publish**.

## Available actions
<a name="google-chat-actions"></a>

After you set up the connector, the actions exposed by Google Chat are available. To see the current set of actions for your connector, open the connector's **Available actions** view in the AWS Quick console.

## Managing and troubleshooting
<a name="google-chat-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

### Sign-in fails
<a name="google-chat-troubleshooting-auth"></a>

Verify that your Google Workspace account is active and that you can sign in to Google Chat directly. Confirm that the authorized redirect URI in your Google Cloud OAuth 2.0 client matches the AWS Quick callback URL.

### Invalid client credentials
<a name="google-chat-troubleshooting-auth-invalid-client-credentials"></a>

Verify that the Client ID and Client Secret match the values in your Google Cloud OAuth 2.0 client.

### Insufficient permissions
<a name="google-chat-troubleshooting-auth-insufficient-permissions"></a>

Verify that the Chat API is enabled and that your OAuth consent screen includes the required scopes for the operations you want to use.