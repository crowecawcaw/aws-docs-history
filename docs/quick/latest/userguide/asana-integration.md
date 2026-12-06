

# Asana integration

Connect AWS Quick to your Asana workspace to manage projects, tasks, and team collaboration. The Asana connector uses the Asana V2 Model Context Protocol (MCP) server. You can create, update, and manage Asana content without leaving your AWS Quick environment. Every action runs as the authenticated user, and the connector limits access to what that user can do in Asana. For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Supported authentication methods
<a name="asana-integration-authentication"></a>

The Asana connector supports the following authentication methods. Both use user-based Open Authorization (OAuth) to connect to the Asana V2 MCP server.
+ Managed OAuth – Uses an OAuth app that AWS Quick manages for you. No additional credentials are needed. Users sign in with their Asana account. To use this method, connect from **Browse all**.
+ Custom OAuth app – Uses an OAuth MCP app that you create in the Asana developer console. This option gives your organization full control over the app and its workspace distribution. To use this method, create a cloud connector.

If you use a custom OAuth app, note the following behavior when you authenticate with the Asana MCP server:
+ The Asana MCP server does not support Dynamic Client Registration. You must pre-register an OAuth app in the Asana developer console before you set up the connector.
+ MCP apps do not use scopes. Remove the scope parameter entirely from your authorization URL.
+ Tokens issued for MCP apps work only with the MCP server, not with the standard Asana API.

With either method, access tokens expire after 1 hour. The connector uses refresh tokens to maintain access.

## Before you begin
<a name="asana-integration-prerequisites"></a>

Before you set up the Asana connector, make sure you have the following:
+ An Asana account with access to the workspaces that you want to connect.
+ For a custom OAuth app, access to the Asana developer console and permission to create and distribute apps in the Asana workspaces that you want to connect.
+ A AWS Quick subscription that meets the integration requirements. For more information, see [Set up integrations in the console](integration-console-setup-process.md).

## Configuring the Asana OAuth MCP app
<a name="asana-integration-setup"></a>

If you use managed OAuth, skip this section and proceed to [Connect from Browse all](#asana-quick-connect).

For a custom OAuth app, create an OAuth MCP app in the Asana developer console, configure its OAuth settings, and configure workspace access before you set up the connector in AWS Quick.

### Create an OAuth MCP app
<a name="asana-create-mcp-app"></a>

1. Go to the Asana developer console and sign in.

1. Choose **Create new app**.

1. Enter the app name.

1. For app type, choose **MCP app**.

1. Choose **Create app**.

1. Record the **Client ID** and **Client Secret**. You enter these values when you set up the connector in AWS Quick.

### Configure OAuth settings
<a name="asana-configure-oauth"></a>

1. In the sidebar, choose **OAuth**.

1. Add the AWS Quick callback URL as the redirect URL. You can copy this value from the connector setup page in AWS Quick.

### Configure workspace access
<a name="asana-configure-workspace-access"></a>

1. In the sidebar, choose **Manage distribution**.

1. Choose how the app can be used:  
**Specific workspaces**  
Choose the individual workspaces where the app can be used.  
**Any workspace**  
Allow the app to be used in any workspace.

**Important**  
If you choose **Specific workspaces** but do not choose any workspaces, users receive an error when they try to authenticate.

## Connect from Browse all
<a name="asana-quick-connect"></a>

To use managed OAuth, connect directly from **Browse all**. You don't need to create an app in the Asana developer console first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Asana**, and then choose the add icon (**\+**).

1. Complete the Asana sign-in flow and grant the requested permissions.

To use a custom OAuth app instead, create a cloud connector, as described in [Create a cloud connector](#asana-integration-connector-setup).

## Create a cloud connector
<a name="asana-integration-connector-setup"></a>

To use a custom OAuth app, create a cloud connector after you configure your Asana OAuth MCP app.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **Asana**.

1. Fill in the following details:
   + **Name** - Enter a descriptive name for your Asana integration.
   + **Description** - Describe the purpose of this integration.

1. Choose the connection type and configure the network type settings.

1. Configure the authentication settings. Use the values from your Asana OAuth MCP app.  
**Auth Type**  
Choose **Custom OAuth app**.  
**Client ID**  
Enter the client ID from the Asana developer console.  
**Client Secret**  
Enter the client secret from the Asana developer console.  
**Authorization URL**  
Enter `https://app.asana.com/-/oauth_authorize`. Do not include a scope parameter.  
**Token URL**  
Enter `https://app.asana.com/-/oauth_token`.  
**Redirect URL**  
This field is pre-filled with the AWS Quick callback URL. Use this value as the redirect URL in your Asana OAuth app.

1. Choose **Create and continue**. Add users to share the integration with, and then choose **Next**.

## Managing and troubleshooting
<a name="asana-integration-management"></a>

You can edit, share, and delete your Asana integrations after you create them. For more information, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

If you run into problems with your Asana integration, use the following guidance to resolve common issues.

### This app is not available to your workspace
<a name="asana-troubleshoot-app-unavailable"></a>

If you use a custom OAuth app, the user's workspace might not be included in the app's distribution settings. In the Asana developer console, choose **Manage distribution** and add the workspace, or choose **Any workspace**.

### Invalid scopes requested
<a name="asana-troubleshoot-invalid-scopes"></a>

If you use a custom OAuth app, remove the scope parameter from the authorization URL. MCP apps do not use scopes.

### Authentication failures
<a name="asana-troubleshoot-auth-failures"></a>

Verify that your Asana account has access to the workspace. If you use a custom OAuth app, also verify that the redirect URL matches the AWS Quick callback URL, that the client ID and client secret are correct, and that the app is properly configured in **Manage distribution**.

### Connection issues
<a name="asana-troubleshoot-connection-issues"></a>

Verify that the access token is included in your requests and has not expired. Access tokens have a 1-hour lifetime. If the token has expired, the connector uses refresh tokens to obtain a new one automatically.