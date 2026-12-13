

# ServiceNow MCP integration

The ServiceNow connector connects AWS Quick to Model Context Protocol (MCP) servers on your ServiceNow instance. ServiceNow makes its workflows, data, and AI agents available to MCP clients through [Action Fabric](https://www.servicenow.com/platform/action-fabric.html). Your administrator publishes and governs MCP servers in MCP Server Console, and you can connect AWS Quick to the following types of server:
+ Prebuilt MCP servers – Servers that ServiceNow builds for specific products, such as IT Service Management (ITSM), IT Operations Management (ITOM), Configuration Management Database (CMDB), HR Service Delivery (HRSD), Strategic Portfolio Management (SPM), and Customer Service Management (CSM). The servers available to you depend on the ServiceNow products and SKUs that your organization licenses.
+ Quickstart Server – A preconfigured server that ships with MCP Server Console. Its tools depend on the Now Assist apps installed on your instance.
+ Custom MCP servers – Servers that your administrator builds from Now Assist skills, Knowledge Graph queries, scripted REST APIs, and Flow Designer subflows and actions.

Every request runs as the signed-in ServiceNow user. ServiceNow roles, access controls (ACLs), and business rules apply to every tool call, and changes appear in the record's activity stream under that user's name.

This topic uses the ITSM MCP Server as the example. The steps are the same for other MCP servers. Only the server URL, the ServiceNow setup, and the available tools differ.

For more information, see [MCP Server Console](https://www.servicenow.com/docs/r/intelligent-experiences/mcp-platform-manager-landing.html) on the ServiceNow website. Also see [Action Fabric: MCP Server, MCP Client, and A2A explained](https://www.servicenow.com/community/servicenow-otto-articles/action-fabric-mcp-server-mcp-client-and-a2a-explained/ta-p/3557794) and [Understanding MCP: How ServiceNow connects, discovers, and governs](https://www.servicenow.com/community/workflow-data-fabric-articles/understanding-mcp-how-servicenow-connects-discovers-and-governs/ta-p/3567272) on the ServiceNow Community website.

**Region availability**  
The ServiceNow connector is available in the following AWS Regions: US East (N. Virginia), US West (Oregon), Europe (Ireland), Europe (London), Europe (Frankfurt), Asia Pacific (Sydney), and Asia Pacific (Tokyo).

**Existing ServiceNow connectors**  
ServiceNow connectors that you created earlier with the ServiceNow REST API continue to work. To create a new ServiceNow connector, use the MCP-based setup described in this topic.

The ServiceNow connector uses Custom OAuth app authentication. The connector uses an OAuth app that your organization creates in your ServiceNow instance. Your ServiceNow administrator controls the app, including its redirect URL, auth scopes, and token settings. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="servicenow-integration-prerequisites"></a>

Make sure that you have the following before you set up the integration:
+ A ServiceNow instance with MCP Server Console and the MCP server that you want to connect, and an entitlement for that server. Personal Developer Instances (PDIs) aren't supported. For release and licensing requirements, see the overview page for your MCP server, such as [ITSM MCP Server overview](https://www.servicenow.com/docs/r/it-service-management/itsm-mcp-server-overview.html), and [AI native SKU overview](https://www.servicenow.com/docs/r/intelligent-experiences/ai-native-sku-overview.html) on the ServiceNow website, or contact your ServiceNow account team.
+ A ServiceNow administrator to activate the MCP server and [create an OAuth inbound integration](https://www.servicenow.com/docs/r/intelligent-experiences/create-oauth-inbound-integration-mcp-client.html) for AWS Quick.
+ ServiceNow users who have the roles that the server's tools need.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

The following table shows examples of the ServiceNow roles involved. Role names and requirements vary by MCP server and release, so use the ServiceNow documentation for your server to confirm them.


**Example ServiceNow roles**  

| Who | What they do | Example roles | Learn more | 
| --- | --- | --- | --- | 
| ServiceNow administrator | Activates the MCP server and its tools in MCP Server Console, and creates the OAuth app in Machine Identity Console. | sn\_mcp\_server.admin and oauth\_admin, or admin | [MCP Server Console](https://www.servicenow.com/docs/r/intelligent-experiences/mcp-platform-manager-landing.html) | 
| AWS Quick user | Signs in to ServiceNow from AWS Quick and uses the server's tools. Tools are role-aware, so users can see and do only what their ServiceNow roles allow. | sn\_mcp\_server.viewer for every MCP server, plus the roles that each tool needs. For example, on the ITSM MCP Server, users with the itil role can view full incident records and update any incident. Users without it can view and comment only on their own tickets. | [ITSM MCP Server tools reference](https://www.servicenow.com/docs/r/it-service-management/itsm-mcp-server-tools-reference.html) | 

For more information about setting up MCP servers, see [MCP Server Console](https://www.servicenow.com/docs/r/intelligent-experiences/mcp-platform-manager-landing.html) on the ServiceNow website and [MCP Server Console FAQ](https://www.servicenow.com/community/servicenow-otto-articles/mcp-server-console-faq/ta-p/3550125) on the ServiceNow Community website.

## Configuring ServiceNow
<a name="servicenow-oauth-setup"></a>

Your ServiceNow administrator activates the MCP server in MCP Server Console and creates an OAuth app for AWS Quick by following [Create an OAuth inbound integration for an MCP client](https://www.servicenow.com/docs/r/intelligent-experiences/create-oauth-inbound-integration-mcp-client.html) on the ServiceNow website. Your organization decides how to configure the OAuth app, including its auth scopes and access restrictions, based on its own security requirements.

AWS Quick requires the following settings.


**Required ServiceNow OAuth app settings**  

| Setting | Value for AWS Quick | 
| --- | --- | 
| Grant type | OAuth - Authorization code grant. Each user signs in with their own ServiceNow account. | 
| Redirect URL | The AWS Quick callback URL for your Region, for example https://us-east-1.quicksight.aws.amazon.com/sn/oauthcallback. Copy the exact URL from the connector setup page in AWS Quick. | 
| Client type | Confidential. Clear This is a public client, because AWS Quick uses a client secret. | 
| Token format | JWT | 
| Refresh token lifespan | Greater than 0, so that AWS Quick can keep users signed in. | 

When the OAuth app is ready, record the client ID and client secret, and the MCP server's server URL from MCP Server Console, for example `https://{{instance}}.service-now.com/sncapps/mcp-server/mcp/sn_itsm_mcp_server_itsm_default`. You need these values to create the connector in AWS Quick.

For guidance on auth scopes and securing MCP servers, see [Limit the access granted to an OAuth client by using REST API authentication scopes](https://www.servicenow.com/community/developer-articles/limit-the-access-granted-to-an-oauth-client-by-using-rest-api/ta-p/3173651) and [Security and configuration best practices for Model Context Protocol](https://www.servicenow.com/community/servicenow-ai-platform-forum/security-and-configuration-best-practices-for-model-context/m-p/3389999) on the ServiceNow Community website.

### Tools that call AI agents
<a name="servicenow-oauth-ai-agents"></a>

Some tools call a ServiceNow AI agent, such as the Create Incident or Request tool on the ITSM MCP Server. Before AWS Quick can use these tools, your administrator must make the agent available to MCP clients. For steps, see [Configure the Create incident AI agent as an MCP tool](https://www.servicenow.com/docs/r/it-service-management/configure-ai-agent-as-mcp-tool.html) on the ServiceNow website.

## Setting up the connector in AWS Quick
<a name="servicenow-action-integration-setup"></a>

Create a connector for your team with Custom OAuth app authentication, and then authorize and publish it.

### Create a connector for your team
<a name="servicenow-full-setup"></a>

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **ServiceNow**.

1. For **Name**, enter a name for your connector. Optionally, choose **\+ Add Description**, and then enter a description. For **Connection type**, choose **Public network**.

1. For **Auth configuration**, choose **Custom OAuth app**, and then configure the following fields:
   + **Base URL** – The server URL of the MCP server that you recorded earlier.
   + **Client ID** – The client ID from your ServiceNow OAuth app.
   + **Public OAuth client** – Clear this option.
   + **Client secret** – The client secret from your ServiceNow OAuth app.
   + **Token URL** – The token endpoint for your instance: `https://{{instance}}.service-now.com/oauth_token.do`
   + **Authorization URL** – The authorization endpoint for your instance: `https://{{instance}}.service-now.com/oauth_auth.do`
   + **Redirect URL** – Prefilled with the AWS Quick callback URL. Make sure that this exact URL is in the redirect URLs of your ServiceNow OAuth app. If it's missing or differs, for example in the Region, ServiceNow rejects the sign-in.

1. Choose **Continue**.

To finish, authorize and publish the connector, as described in [Authorize and publish the connector](#servicenow-full-setup-publish).

### Authorize and publish the connector
<a name="servicenow-full-setup-publish"></a>

After you choose **Continue**, the connector setup moves to the sign-in step.

1. Choose **Sign in**. In the ServiceNow window, sign in with your ServiceNow account, review the requested access, and then choose **Allow**.

1. On the **Permissions** step, review the available tools. By default, write tools ask for your approval every time they run.

1. (Optional) On the **Share** step, choose who can access the connector. You can enable access for everyone in your organization, or search for specific teams or groups.

1. Complete the setup.

## Available actions
<a name="servicenow-integration-actions"></a>

The tools available in AWS Quick depend on the MCP server that you connect and the tools that your administrator activates on it. ServiceNow updates the tool sets with new releases, so the exact list in your connector can differ.

### Prebuilt MCP servers
<a name="servicenow-prebuilt-servers"></a>

ServiceNow offers the following prebuilt MCP servers. Availability, licensing, and tools vary by server and release, so check the ServiceNow documentation for each server before you set it up.


**ServiceNow prebuilt MCP servers**  

| Server | What you can do | Learn more | 
| --- | --- | --- | 
| ITSM | Work with incidents, changes, knowledge, requests, and on-call schedules. For example, find similar incidents, assess change risk and conflicts, and update records. Includes incident creation through the Create Incident AI agent. | [ITSM MCP Server overview](https://www.servicenow.com/docs/r/it-service-management/itsm-mcp-server-overview.html) | 
| ITOM | Analyze alerts, find related incidents and affected services, and check service reliability. | [Use the ITOM MCP Server](https://www.servicenow.com/docs/r/it-operations-management/use-itom-mcp-server.html) | 
| CMDB | Find configuration items (CIs) and services, and follow their relationships to understand topology and impact. | [CMDB MCP Server](https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-mcp-server.html) | 
| SPM | Review goals, portfolio plans, projects, milestones, and delivery health, and generate project status reports. | [MCP for SPM](https://www.servicenow.com/community/spm-articles/introducing-mcp-for-spm/ta-p/3612786) | 
| HRSD | Search HR knowledge and work with HR service delivery content. | [HRSD MCP Server](https://www.servicenow.com/docs/r/employee-service-management/now-assist-for-hrsd/hrsd-mcp-server.html) | 
| CSM | Look up and summarize customer service cases and case tasks, draft resolution notes and responses, and check case sentiment. | [CSM MCP Server](https://www.servicenow.com/community/csm-articles/action-fabric-in-servicenow-otto-for-csm-csm-mcp-server/ta-p/3620165) | 
| Quickstart Server | Look up and summarize incident and case records, depending on the Now Assist apps installed on your instance. | [MCP Server Console FAQ](https://www.servicenow.com/community/servicenow-otto-articles/mcp-server-console-faq/ta-p/3550125) | 

For an overview of the prebuilt servers, see [ServiceNow launches out-of-the-box MCP servers](https://www.servicenow.com/community/itsm-blog/servicenow-launches-out-of-the-box-mcp-servers-for-claude/ba-p/3596376) on the ServiceNow Community website. For the full list of ITSM tools, see [ITSM MCP Server tools reference](https://www.servicenow.com/docs/r/it-service-management/itsm-mcp-server-tools-reference.html) on the ServiceNow website.

### Connecting more than one MCP server
<a name="servicenow-multiple-servers"></a>

Each MCP server has its own server URL, OAuth integration, and auth scopes. To use more than one server, create a connector in AWS Quick for each server, and add the AWS Quick callback URL to the OAuth app of each server.

Setup steps, required plugins, auth scopes, and roles differ by server. Follow the ServiceNow documentation for each server, starting with [MCP Server Console](https://www.servicenow.com/docs/r/intelligent-experiences/mcp-platform-manager-landing.html) on the ServiceNow website.

**ServiceNow Assists consumption**  
Tool calls from external MCP clients, such as AWS Quick, consume ServiceNow Assists. For details, contact your ServiceNow account team.

### Custom MCP servers
<a name="servicenow-custom-servers"></a>

Your administrator can build a custom MCP server in MCP Server Console from the following types of tool.


**Tool types for custom ServiceNow MCP servers**  

| Tool type | What it provides | 
| --- | --- | 
| Now Assist skills | Prebuilt and custom generative AI skills, such as incident summarization, case summarization, and knowledge generation. | 
| Knowledge Graph | Natural language queries across people, assets, services, and processes, with ACLs enforced on every result. | 
| Scripted REST APIs | Any scripted REST endpoint on your instance, including read and write operations. | 
| Subflows and actions | Synchronous Flow Designer subflows and actions that have an AI access control. | 

For more information, see [Designing your first custom ServiceNow MCP server](https://www.servicenow.com/community/servicenow-otto-articles/designing-your-first-custom-servicenow-mcp-server-with-mcp/ta-p/3566757) on the ServiceNow Community website.

### Approvals and governance
<a name="servicenow-approvals"></a>

The connector can change records in your ServiceNow instance. Before AWS Quick runs a write action, such as updating an incident or approving a change, it asks for your permission. Read-only actions, such as viewing incident details, run without asking. Every change runs with your ServiceNow roles and appears in the record's activity stream under your name.

For guidance on securing MCP servers on your instance, see [Security and configuration best practices for Model Context Protocol](https://www.servicenow.com/community/servicenow-ai-platform-forum/security-and-configuration-best-practices-for-model-context/m-p/3389999) on the ServiceNow Community website.

## Managing and troubleshooting
<a name="servicenow-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector. For ServiceNow-side troubleshooting, see [MCP Server Console FAQ](https://www.servicenow.com/community/servicenow-otto-articles/mcp-server-console-faq/ta-p/3550125) on the ServiceNow Community website.

### Sign-in fails with a redirect URI error
<a name="servicenow-troubleshooting-auth"></a>

Verify that the redirect URLs in your ServiceNow OAuth app include the exact redirect URL that the AWS Quick connector shows, including the Region.

### Sign-in doesn't complete
<a name="servicenow-troubleshooting-signin-incomplete"></a>

In your ServiceNow OAuth app, verify that **This is a public client** is cleared, the app is active, the token format is JWT, and the refresh token lifespan is greater than 0. Then disconnect and sign in again.

### Invalid client credentials
<a name="servicenow-troubleshooting-credentials"></a>

Verify that the client ID and client secret in the connector match the values in your ServiceNow OAuth app.

### Missing required api access scope
<a name="servicenow-troubleshooting-missing-scope"></a>

The tool calls a ServiceNow API that's restricted to an auth scope that your OAuth app doesn't include. Ask your ServiceNow administrator to review the auth scopes of the OAuth app, and then disconnect and sign in again. For more information, see [Limit the access granted to an OAuth client by using REST API authentication scopes](https://www.servicenow.com/community/developer-articles/limit-the-access-granted-to-an-oauth-client-by-using-rest-api/ta-p/3173651) on the ServiceNow Community website.

### Access to unscoped api is not allowed
<a name="servicenow-troubleshooting-unscoped-api"></a>

The OAuth app allows access only to APIs in its auth scopes, and the tool calls an API that isn't in any scope. For example, the **Caller** field can stay empty on new incidents. Ask your ServiceNow administrator to review the scope settings of the OAuth app. For more information, see [Limit the access granted to an OAuth client by using REST API authentication scopes](https://www.servicenow.com/community/developer-articles/limit-the-access-granted-to-an-oauth-client-by-using-rest-api/ta-p/3173651) on the ServiceNow Community website.

### Agent not found when you create an incident
<a name="servicenow-troubleshooting-agent-not-found"></a>

The tool calls an AI agent that isn't available to MCP clients. Ask your ServiceNow administrator to follow [Configure the Create incident AI agent as an MCP tool](https://www.servicenow.com/docs/r/it-service-management/configure-ai-agent-as-mcp-tool.html) on the ServiceNow website.

### Creating an incident times out
<a name="servicenow-troubleshooting-incident-timeout"></a>

The Create Incident AI agent runs several steps. If you include every detail in one message, the agent can take longer than the request timeout. Start with a short description of the issue, and then answer each question that the agent asks.

### A user can't be found by name
<a name="servicenow-troubleshooting-user-name"></a>

Verify that the user's first name and last name are set in ServiceNow, and that only one active account uses that name or email address.

### A tool is missing
<a name="servicenow-troubleshooting-tools"></a>

Verify that the tool is active on the MCP server in MCP Server Console, and that the signed-in user has the roles that the tool needs. To see newly added tools, disconnect and sign in again. On a custom server, a tool from a scoped application is excluded unless the server is in the same application scope.

### No tools appear after you connect
<a name="servicenow-troubleshooting-no-tools"></a>

Verify that the MCP server is active and that the server URL in the connector matches the server. In ServiceNow, check the connection and credential records for the OAuth integration, and confirm that a token was issued and hasn't expired. If tools still don't appear, open a case with ServiceNow Support. For more information, see [MCP Server Console FAQ](https://www.servicenow.com/community/servicenow-otto-articles/mcp-server-console-faq/ta-p/3550125) on the ServiceNow Community website.