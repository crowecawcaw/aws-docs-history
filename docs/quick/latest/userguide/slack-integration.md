

# Slack integration

With the Slack connector, you can access the Slack platform directly in AWS Quick through natural language. You can send messages, manage channels, search content, and interact with users and user groups without leaving AWS Quick.

AWS Quick supports multiple authentication methods for Slack. Choose the method that best fits your organization's security requirements.
+ **Default OAuth app** – Uses an OAuth application managed by AWS. No additional credentials are needed. You authenticate directly with your Slack workspace.
+ **Custom OAuth app** – Uses a customer-managed Slack app. This option gives your organization full control over the OAuth configuration.
+ **Bearer Token** – Uses a Slack bot token for authentication. This method is suitable for bot-level access to a workspace.

For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="slack-integration-prerequisites"></a>

Make sure that you have the following before you set up the integration.
+ A Slack workspace with access to the channels and data that you want to use.
+ For **Custom OAuth app**: Access to the [Slack API dashboard](https://api.slack.com/apps) on the Slack website to create an app.
+ For **Bearer Token**: A bot token (starts with `xoxb-`) from a Slack app. For more information, see [Quickstart app settings](https://docs.slack.dev/app-management/quickstart-app-settings) on the Slack website.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Configuring Slack
<a name="slack-source-setup"></a>

If you are using **Default OAuth app** authentication, skip this section and proceed to [Setting up the connector in AWS Quick](#slack-quicksuite-setup).

For Custom OAuth app or Bearer Token authentication, complete the applicable steps in Slack before you configure AWS Quick.

### Create a Slack app for Custom OAuth app or Bearer Token
<a name="slack-register-oauth"></a>

Create a Slack app to get the client credentials or bot token that you need for AWS Quick.

1. Open the [Slack API dashboard](https://api.slack.com/apps) on the Slack website, and then choose **Create New App**.

1. Choose **From scratch**.

1. Enter an **App Name** and select your Slack workspace. Choose **Create App**.

1. In the left sidebar, choose **OAuth & Permissions**.

1. Under **Redirect URLs**, choose **Add New Redirect URL** and enter the AWS Quick callback URL: `https://{{{region}}}.quicksight.aws.amazon.com/sn/oauthcallback`

   Choose **Add**, then choose **Save URLs**.

1. Under **Scopes**, add the Bot Token Scopes that your integration requires. For the recommended scopes, see [Recommended scopes](#slack-oauth-scopes).

1. In the left sidebar, choose **Basic Information**. Under **App Credentials**, record the following values:
   + **Client ID**
   + **Client secret**

1. For **Bearer Token**: Install the app to your workspace from the **OAuth & Permissions** page. After installation, copy the **Bot User OAuth Token** (starts with `xoxb-`).

### Recommended scopes
<a name="slack-oauth-scopes"></a>

The following scopes are requested when you connect to Slack. When you create a custom Slack app, add these scopes on the **OAuth & Permissions** page. For Custom OAuth app, add them as **User Token Scopes**. For Bearer Token, add them as **Bot Token Scopes**.


**Slack recommended scopes**  

| Scope | Description | 
| --- | --- | 
| calls:read | Reads call information. | 
| calls:write | Creates and manages calls. | 
| channels:history | Reads message history in public channels. | 
| channels:read | Reads information about public channels. | 
| channels:write | Manages public channels. | 
| chat:write | Sends messages to channels and conversations. | 
| dnd:read | Reads Do Not Disturb settings. | 
| dnd:write | Updates Do Not Disturb settings. | 
| emoji:read | Reads custom emoji. | 
| files:read | Reads files shared in channels. | 
| files:write | Uploads and manages files. | 
| groups:history | Reads message history in private channels. | 
| groups:read | Reads information about private channels. | 
| groups:write | Manages private channels. | 
| im:history | Reads message history in direct messages. | 
| im:read | Reads information about direct messages. | 
| im:write | Starts direct messages. | 
| links:read | Reads link previews. | 
| links:write | Manages link previews. | 
| mpim:history | Reads message history in group direct messages. | 
| mpim:read | Reads information about group direct messages. | 
| mpim:write | Starts group direct messages. | 
| pins:read | Reads pinned messages. | 
| pins:write | Pins and unpins messages. | 
| reactions:read | Reads emoji reactions on messages. | 
| reactions:write | Adds and removes emoji reactions. | 
| reminders:read | Reads reminders. | 
| reminders:write | Creates reminders. | 
| remote\_files:read | Reads remote files. | 
| remote\_files:share | Shares remote files. | 
| search:read | Searches messages and files. | 
| stars:read | Reads starred items. | 
| stars:write | Stars and unstars items. | 
| team:read | Reads workspace information. | 
| usergroups:read | Reads user group information. | 
| usergroups:write | Manages user groups. | 
| users:read | Reads user information. | 
| users:read.email | Reads user email addresses. | 
| users:write | Updates user information. | 
| users.profile:read | Reads user profile information. | 
| users.profile:write | Updates user profile information. | 

**Note**  
Not all scopes are available for both User Token Scopes and Bot Token Scopes. Some scopes, such as `search:read` and `stars:read`, are available only as User Token Scopes. When you configure scopes for Bearer Token authentication, verify scope availability in the [Slack API scopes reference](https://api.slack.com/scopes) on the Slack website.

## Setting up the connector in AWS Quick
<a name="slack-quicksuite-setup"></a>

### Connect from Browse all
<a name="slack-quick-connect"></a>

If you want to use Default OAuth app authentication, you can connect directly from **Browse all** without additional configuration.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Slack**, and then choose the add icon (**\+**).

1. Complete the Slack sign-in flow and grant the requested permissions.

To configure a connector with Custom OAuth app or Bearer Token instead, create a cloud connector, as described in the following section.

### Create a cloud connector
<a name="slack-full-setup"></a>

After you complete any required Slack configuration, create the connector in AWS Quick.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **Slack**.
**Note**  
If a Slack connector already exists, a dialog appears with your existing connectors. To use an existing connector, choose it. To create a new one, choose **No, create new**.

1. Enter a **Name** for your connector. Optionally, choose **\+ Add Description** to add a description.

1. For **Connection type**, choose **Public network**.

1. For **OAuth Configuration**, choose one of the following authentication methods and configure the required fields.
   + For **Default OAuth app**:

     No additional credentials are needed. Choose **Next** to continue.
   + For **Custom OAuth app**, configure the following fields:
     + **Base URL** (Optional) – The Slack API base URL. Example: `https://slack.com/api`
     + **Client ID** – The client ID from your Slack app.
     + **Client secret** – The client secret from your Slack app.
     + **Token URL** – The token endpoint. Example: `https://slack.com/api/oauth.v2.access`
     + **Authorization URL** – The authorization endpoint. Example: `https://slack.com/oauth/v2/authorize`
     + **Redirect URL** – Pre-filled with the AWS Quick callback URL.
   + For **Bearer Token**, configure the following fields:
     + **Base URL** (Optional) – The Slack API base URL. Example: `https://slack.com/api`
     + **Bot token** – Your Slack bot token (starts with `xoxb-`).

1. Choose **Next**.

To finish, authorize and publish the connector as described in the following section.

### Authorize and publish the connector
<a name="slack-full-setup-publish"></a>

After you choose **Next**, an authorization window opens if your authentication method requires you to sign in.

1. If you chose **Default OAuth app** or **Custom OAuth app**, a Slack authorization window opens. Review the requested permissions, select your workspace, and choose **Allow**.

1. On the **Review** page, review the available actions for the connector. Choose **Next**.

1. On the **Publish** page, choose who can access the connector. You can enable access for everyone in your organization or search for specific teams or groups.

1. Choose **Publish**.

## Available actions
<a name="slack-integration-actions"></a>

After you set up the connector, the following actions are available.


**Slack available actions**  

| Category | Action | Description | 
| --- | --- | --- | 
| Messages | Chat Post Message | Posts a message to a channel, direct message, or private group. | 
| Messages | Send Me Message | Sends a third-person action message to a channel. | 
| Messages | Get Message Permalink | Retrieves a permalink URL for a specific message. | 
| Channels | Conversations Create | Creates a public or private channel. | 
| Channels | Conversations History | Retrieves message history from a channel. Returns main timeline messages only, not threaded replies. | 
| Channels | Conversations Replies | Retrieves threaded replies to a specific parent message. | 
| Channels | Conversations Invite | Invites users to an existing channel. | 
| Channels | Conversations Join | Joins an existing channel. | 
| Channels | Conversations Kick | Removes a user from a channel. | 
| Channels | Conversations Leave | Leaves a channel. | 
| Channels | Conversations Members | Lists member IDs for a channel. | 
| Channels | Conversations Open | Opens or resumes a direct message or multi-person direct message. | 
| Channels | Conversations Set Topic | Sets or updates the topic for a channel. | 
| Channels | Get Conversation | Retrieves metadata for a channel by ID. | 
| Channels | List Channels | Lists channels available to the user. | 
| Channels | List Conversations For User | Lists channels and direct messages accessible to a user. | 
| Reactions | Create Reaction | Adds an emoji reaction to a message. | 
| Reactions | Delete Reaction | Removes an emoji reaction from a message. | 
| Reactions | List Reactions | Lists reactions on a message, file, or file comment. | 
| Files | Upload Or Create File | Uploads files or media to channels or threads. | 
| Files | Upload To URL External | Adds a reference to an external file for sharing in Slack. | 
| Files | Download File | Downloads a file shared in Slack. | 
| Files | Files Info | Retrieves metadata and comments for a file. | 
| Files | Files List | Lists files in a workspace with optional filters. | 
| Search | Search All | Searches messages and files across the workspace. | 
| Search | Search Messages | Searches messages with date ranges and filters. | 
| Search | Search Channels | Searches channels by name, topic, or purpose. | 
| Search | Search Users | Searches users by email, name, or display name. | 
| Search | Search Context | Searches across messages, files, channels, and users. Supports semantic search on workspaces with Slack AI. | 
| Search | Get Search Configuration | Checks whether semantic search is available on the workspace. | 
| Users | Get User Details | Retrieves information for a user by ID. | 
| Users | Get User Profile | Retrieves profile information for a user. | 
| Users | Users Profile Set | Updates a user's profile fields. | 
| Users | Users List | Lists all users in the workspace. | 
| User groups | User Groups Create | Creates a new user group. | 
| User groups | User Groups List | Lists user groups in the workspace. | 
| User groups | User Groups Users Update | Replaces all members of a user group. | 
| Reminders | Reminders Add | Creates a reminder with specified text and time. | 
| Workspace | Get Team | Retrieves metadata about the Slack workspace. | 

**Note**  
The actions that you can use depend on the scopes configured for your Slack app and the channels accessible to the authenticated user.

## Managing and troubleshooting
<a name="slack-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

### Sign-in fails
<a name="slack-troubleshooting-auth"></a>

For Default OAuth app or Custom OAuth app, verify that your Slack workspace is active and that you can sign in directly to the [Slack](https://slack.com) website. For Custom OAuth app, confirm that the redirect URL in your Slack app matches the AWS Quick callback URL.

### Invalid client credentials
<a name="slack-troubleshooting-credentials"></a>

For Custom OAuth app, verify that the Client ID and Client secret match the values in the Basic Information section of your Slack app.

### Bearer token rejected
<a name="slack-troubleshooting-bearer"></a>

Verify that your bot token is active and starts with `xoxb-`. Check the Slack API dashboard to confirm that the token hasn't been revoked.

### Insufficient permissions
<a name="slack-troubleshooting-permissions"></a>

Verify that the scopes configured for your Slack app include the permissions required for the actions that you want to use. For more information, see [Recommended scopes](#slack-oauth-scopes).

### Channel not found, or the bot isn't in the channel
<a name="slack-troubleshooting-channel"></a>

Verify that the bot has been added to the channel. Invite the bot to the channel before you post messages or read history.