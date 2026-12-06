

# ServiceNow integration

Use the ServiceNow connector to work with incidents, change requests, cases, problems, and other ServiceNow records in AWS Quick. The connector uses a ServiceNow Model Context Protocol (MCP) server that you configure in the ServiceNow MCP Server Console. The tools available in AWS Quick are the tools that you add to that MCP server, such as REST API tools and Now Assist skills for incident and case summarization.

The connector uses user authentication with a custom OAuth client (authorization code flow). Each user signs in with their own ServiceNow account, and tools run with that user's ServiceNow permissions. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

**Existing ServiceNow connectors**  
ServiceNow connectors that you created earlier with the ServiceNow REST API continue to work. To create a new ServiceNow connector, use the MCP-based setup described in this topic.

Setting up the connector involves two parts. First, you configure an MCP server and an OAuth client in ServiceNow. Then, you create the connector in AWS Quick.

## Before you begin
<a name="servicenow-integration-prerequisites"></a>

Before you set up the connector, verify that you have the following:
+ A ServiceNow instance with the MCP Server plugin active and the MCP Server Console available.
+ A ServiceNow administrator account with access to the MCP Server Console and permission to create OAuth inbound integrations.
+ For subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Configuring ServiceNow
<a name="servicenow-oauth-setup"></a>

In ServiceNow, you choose or create an MCP server, add the tools that you want AWS Quick to use, and set up an OAuth client for AWS Quick. ServiceNow documents these steps, and they can change between ServiceNow releases. For instructions, see [Connect an MCP client to an MCP server](https://www.servicenow.com/docs/r/intelligent-experiences/connect-mcp-server-client.html) on the ServiceNow website.

When you set up the OAuth client, use the following settings. AWS Quick requires these settings to connect.


**Required ServiceNow OAuth client settings**  

| Setting | Value | 
| --- | --- | 
| Provider name | AWS Quick. ServiceNow then includes the AWS Quick redirect URLs for all Regions, so you don't need to add them manually. | 
| Grant type | Authorization code. Don't use client credentials. | 
| Token format | JWT. This setting is under Advanced options. | 
| Auth scopes | None. Leave the auth scopes empty. | 

**Token format and auth scopes**  
If the token format isn't JWT, or if you add auth scopes to the OAuth client, the connection or tool calls from AWS Quick fail.

After you finish the ServiceNow setup, record the following values. You need them when you create the connector in AWS Quick.
+ The server URL from the MCP server record in MCP Server Console. The URL uses the format `https://{{instance}}.service-now.com/sncapps/mcp-server/mcp/{{server-name}}`.
+ The client ID and client secret from the OAuth client record.

AWS Quick supports up to 100 tools for each connector. If your MCP server exposes more tools, remove the tools that you don't need.

## Setting up the connector in AWS Quick
<a name="servicenow-action-integration-setup"></a>

After you configure ServiceNow, create the connector in AWS Quick.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, choose **Cloud connector**, and then choose **Model Context Protocol**. If a dialog lists your existing MCP connectors, choose **No, create new**.

1. On the **Connect** step, enter the following values, and then choose **Next**:
   + **Name** – A descriptive name, such as **ServiceNow**.
   + (Optional) **Description** – The purpose of the connector. To add one, choose **\+ Add description**.
   + **MCP server endpoint** – The server URL of your ServiceNow MCP server.
   + **Connection type** – **Public network**.

1. On the **Authenticate** step, confirm that the method is user authentication with **Custom user based OAuth**, and then enter the following values:
   + **Client ID** – The client ID from your ServiceNow OAuth client.
   + **Client Secret** – The client secret from your ServiceNow OAuth client.
   + **Authorization URL** – `https://{{instance}}.service-now.com/oauth_auth.do`
   + **Token URL** – `https://{{instance}}.service-now.com/oauth_token.do`
   + **Redirect URL** – Pre-filled with the AWS Quick callback URL for your Region.

1. Continue to the next step. When ServiceNow opens, sign in and approve access. ServiceNow then returns you to AWS Quick.

1. On the **Manage Write Permissions** and **Manage Read Permissions** steps, choose the tools to turn on. On the **Publish** step, choose who can use the connector, and then choose **Publish**.

## Available actions
<a name="servicenow-integration-actions"></a>

The tools available in AWS Quick depend on the tools that you add to your ServiceNow MCP server. The following table shows examples.


**Example ServiceNow MCP tools**  

| Tool | Description | 
| --- | --- | 
| look\_up\_incident\_records | Look up incident records by using structured parameters. | 
| look\_up\_case\_records | Look up customer service case records. | 
| lookup\_change | Look up a change request by number or sys\_id. | 
| incident\_summarization | Summarize an incident by using Now Assist. | 
| create\_change\_request | Create a change request. | 
| update\_record | Update an incident or a change request. | 

Before AWS Quick creates or updates a ServiceNow record, it asks you to review and confirm the action.

For example, you can ask the following:
+ **Show me the 5 most recent open incidents.**
+ **Summarize the most recent open P1 incident and look up any related change requests.**
+ **What change requests are scheduled this week?**

## Troubleshooting
<a name="servicenow-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### ServiceNow sign-in fails or returns a redirect error
<a name="servicenow-troubleshooting-auth"></a>

Confirm that the provider name of the OAuth client is **AWS Quick** and that the grant type is authorization code. Also confirm that the authorization URL and token URL use your ServiceNow instance name, and that the client ID and client secret match the OAuth client record.

### The connection or tool calls fail after sign-in
<a name="servicenow-troubleshooting-token"></a>

Confirm that the token format of the OAuth client is JWT and that the OAuth client has no auth scopes.

### The connector can't reach the MCP server
<a name="servicenow-troubleshooting-endpoint"></a>

Verify that the MCP server endpoint matches the server URL on the MCP server record in MCP Server Console, and that the MCP server is active.

### Expected tools are missing
<a name="servicenow-troubleshooting-tools"></a>

The connector shows only the tools on your ServiceNow MCP server. Add the tools in MCP Server Console, and keep the total at 100 tools or fewer.

### Actions return permission errors
<a name="servicenow-troubleshooting-errors"></a>

Tools run with the permissions of the signed-in ServiceNow user. Verify that the user has the roles required to access the target tables (for example, the `itil` role for incident management).