

# Informatica Data Exploration Agent integration

Use the Informatica Data Exploration Agent connector to explore dataset content and MDM entities in Informatica Intelligent Data Management Cloud (IDMC) from AWS Quick. The connector uses the Informatica Data Exploration Agent Model Context Protocol (MCP) server, which wraps the Informatica CLAIRE data exploration agent. With it, AWS Quick can query dataset contents, get column-level insights, look up MDM golden records, and ask follow-up questions in the same session, without writing queries.

You add the connector to AWS Quick as a custom MCP connector. For more information about MCP connectors, see [Model Context Protocol (MCP) integration](mcp-integration.md).

**Region availability**  
The Informatica Data Exploration Agent connector is available only in AWS Quick accounts in the US East (N. Virginia) and US West (Oregon) Regions.

With the Informatica Data Exploration Agent connector, you can do the following:
+ Sample, filter, join, and aggregate the rows and columns of cataloged datasets. You can also preview rows and get key insights and data quality metrics.
+ Find golden records for entities across Customer, Product, and other MDM domains in Informatica MDM SaaS.
+ Ask follow-up questions that keep context through a shared conversation ID.
+ Compute business metrics, such as churn rate, against live data.

The connector uses OAuth 2.1 with PKCE (authorization code flow). Informatica supports a public client (client ID only) and a confidential client (client ID and client secret). The Informatica documentation describes adding OAuth clients manually and doesn't document Dynamic Client Registration (DCR) or OAuth metadata discovery for this server. Register the OAuth client manually, as described in this topic. If you need automatic registration, contact Informatica. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Prerequisites
<a name="informatica-data-exploration-agent-integration-prerequisites"></a>

Before you set up the connector, verify that you have the following resources and access.
+ A AWS Quick account in the US East (N. Virginia) or US West (Oregon) Region, with permission to create connectors.
+ A subscription that meets the requirements described in [Set up integrations in the console](integration-console-setup-process.md).
+ An IDMC organization with the Informatica Data Exploration Agent MCP server deployed and enabled.
+ Licenses for Cloud Data Governance and Catalog (CDGC) and for MDM SaaS.
+ A running Informatica Secure Agent with an active connection to the source system. The server needs the Secure Agent to fetch live data.
+ An Informatica user with the data exploration privilege and the role-based access permissions to view the data. The agent inherits that user's permissions.
+ Administrator access to IDMC to create an OAuth client for AWS Quick.

## Configuring Informatica
<a name="informatica-data-exploration-agent-source-setup"></a>

Prepare the MCP server and the OAuth client in Informatica before you create the connector in AWS Quick. Informatica configuration steps can change between releases. Before you begin, review [Informatica Data Exploration Agent server](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/shared-mcp-servers/claire-data-exploration-agent-server.html) on the Informatica Documentation website.

When you create the OAuth client, register the AWS Quick callback URL for your Region as a redirect URI.


**AWS Quick OAuth callback URLs**  

| Region | Callback URL | 
| --- | --- | 
| US East (N. Virginia) | https://us-east-1.quicksight.aws.amazon.com/sn/oauthcallback | 
| US West (Oregon) | https://us-west-2.quicksight.aws.amazon.com/sn/oauthcallback | 

1. Sign in to Informatica IDMC as an administrator.

1. Confirm that the Informatica Data Exploration Agent MCP server is created, deployed, and enabled, and then copy the deployed MCP server URL.

   For the US data center (dm-us), the URL is `https://mcp.dm-us.informaticacloud.com/mcp-servers/public/dataexplorationagent`. If your organization uses a different cloud provider or region, use the URL shown for your deployed server.

1. Create an OAuth client for AWS Quick that uses the authorization code flow. Add the AWS Quick callback URL for your Region as a redirect URI.

1. Record the client ID. For a confidential client, also record the client secret, and store it securely.

1. Note the OAuth endpoints for your Informatica data center. For dm-us, use the following endpoints:
   + Authorization URL: `https://dm-us.informaticacloud.com/authz-service/oauth2/authorize`
   + Token URL: `https://dm-us.informaticacloud.com/authz-service/oauth2/token`

1. Make sure that the Informatica user who signs in from AWS Quick has the roles that this server requires. Tools run with that user's permissions.

## Setting up the connector in AWS Quick
<a name="informatica-data-exploration-agent-integration-setup"></a>

After you configure Informatica, create the connector in AWS Quick.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, choose **Cloud connector**, and then choose **Model Context Protocol** to start a new custom MCP connector.

1. Enter the following connector details:
   + For **Name**, enter **Informatica Data Exploration Agent**.
   + For **Description**, enter a description, such as **Enables AI agents to explore dataset content and MDM entities in Informatica IDMC**.
   + For **MCP server endpoint**, enter the MCP server URL that you copied from IDMC.

1. For the authentication method, choose **OAuth**, and then enter the following values:
   + For **Client ID**, enter the client ID from your Informatica OAuth client.
   + For **Client Secret**, enter the client secret from your Informatica OAuth client. This value applies to confidential clients only.
   + For **Authorization URL** and **Token URL**, enter the OAuth endpoints for your Informatica data center.
   + For **Redirect URL**, enter the AWS Quick callback URL for your Region.

1. Choose **Create and continue**. When prompted, sign in to Informatica and approve access.

1. Review the tools, turn on the tools that you want to use, and optionally share the connector with other users.

## Available actions
<a name="informatica-data-exploration-agent-integration-actions"></a>

The Informatica Data Exploration Agent MCP server provides the following capabilities. For exact tool names and parameters, see [Informatica Data Exploration Agent server](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/shared-mcp-servers/claire-data-exploration-agent-server.html) on the Informatica Documentation website.


**Informatica Data Exploration Agent capabilities**  

| Capability | Description | 
| --- | --- | 
| Explore datasets | Explores the raw content of cataloged datasets in CDGC (sample, filter, join, and aggregate) and returns insights. Requires external\_id, name, and a prompt. Requires an active Secure Agent connection. | 
| Look up golden records | Looks up golden records in MDM SaaS, including resolved entities, merged records, duplicates, match and merge rules, and entity relationships. | 
| Get request updates | Streams the results of a running request by using the message\_id and conversation\_id from the initial response. | 

Pass the user's request to the exploration tools as a complete, unedited prompt. To keep context, reuse the returned `conversation_id` on follow-up calls. If you omit it, a new session starts. By default, results stream, which avoids timeouts on long-running requests.

## Limits and service levels
<a name="informatica-data-exploration-agent-integration-limits"></a>

The following limits and service levels apply to the Informatica Data Exploration Agent connector.
+ Informatica applies a default soft limit of 300 requests per minute to the MCP endpoint.
+ Tool calls are subject to the AWS Quick MCP operation timeout. For more information, see [Limitations](mcp-integration.md#mcp-integration-limitations).
+ For availability terms, see [Informatica service level commitment](https://www.informatica.com/content/dam/informatica-com/en/docs/legal/service-level-commitment.pdf) on the Informatica website.

## Troubleshooting
<a name="informatica-data-exploration-agent-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector. For help with Informatica, contact [Informatica Global Customer Support](https://www.informatica.com/services-and-training/customer-success-services/contact-us.html) on the Informatica website.

### OAuth sign-in fails or redirects with an error
<a name="informatica-data-exploration-agent-troubleshoot-signin"></a>

Confirm that the AWS Quick callback URL for your Region is registered on the Informatica OAuth client. Also confirm that the authorization URL and token URL match your Informatica data center.

### A registration or discovery error occurs when you create the connector
<a name="informatica-data-exploration-agent-troubleshoot-registration"></a>

Dynamic Client Registration (DCR) and metadata discovery aren't documented for this server. Enter the client ID, client secret, and URLs manually.

### The connector can't reach the server (HTTP 404 or connection error)
<a name="informatica-data-exploration-agent-troubleshoot-unreachable"></a>

Verify that the MCP server is deployed and enabled in IDMC, and that the MCP server endpoint URL matches your cloud provider and region.

### Tools return permission errors or no results
<a name="informatica-data-exploration-agent-troubleshoot-permissions"></a>

Tools run with the permissions of the signed-in Informatica user. Check that user's roles and privileges in IDMC.

### Requests are throttled (HTTP 429)
<a name="informatica-data-exploration-agent-troubleshoot-throttling"></a>

Reduce the request frequency. The default limit is 300 requests per minute.

### Results lose context between questions
<a name="informatica-data-exploration-agent-troubleshoot-context"></a>

Reuse the `conversation_id` from the first response on each follow-up call.

### Data requests fail or return no rows
<a name="informatica-data-exploration-agent-troubleshoot-no-rows"></a>

Verify that the Secure Agent is running with an active connection to the source system, and that the user has the data exploration privilege.

### Long-running requests time out
<a name="informatica-data-exploration-agent-troubleshoot-timeout"></a>

Keep deferred (streaming) mode turned on, and poll for updates on the running request. Tool calls that run longer than the AWS Quick MCP operation timeout fail. For more information, see [Limitations](mcp-integration.md#mcp-integration-limitations).

## Additional resources
<a name="informatica-data-exploration-agent-integration-resources"></a>

For more information about the Informatica Data Exploration Agent, see the following resources.
+ [Getting Started with Informatica MCP Servers](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/preface.html) on the Informatica Documentation website
+ [Informatica Data Exploration Agent server](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/shared-mcp-servers/claire-data-exploration-agent-server.html) on the Informatica Documentation website
+ [Informatica service level commitment](https://www.informatica.com/content/dam/informatica-com/en/docs/legal/service-level-commitment.pdf) on the Informatica website
+ [Informatica Global Customer Support](https://www.informatica.com/services-and-training/customer-success-services/contact-us.html) on the Informatica website