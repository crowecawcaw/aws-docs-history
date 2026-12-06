

# Informatica Catalog Discovery integration

Use the Informatica Catalog Discovery connector to search and explore the governed enterprise data assets in Informatica Cloud Data Governance and Catalog (CDGC) from AWS Quick. You can search with natural language or keywords, retrieve asset metadata and relationships, and trace lineage, so that responses are grounded in governed data.

The connector uses the Informatica Catalog Discovery Model Context Protocol (MCP) server. You add it to AWS Quick as a custom MCP connector. For more information about MCP connectors, see [Model Context Protocol (MCP) integration](mcp-integration.md).

**Region availability**  
The Informatica Catalog Discovery connector is available only in AWS Quick accounts in the US East (N. Virginia) and US West (Oregon) Regions.

With the Informatica Catalog Discovery connector, you can do the following:
+ Search the catalog with natural language, structured queries, or keywords, and refine the results with filters, aggregations, and sorting.
+ Retrieve the full metadata for an asset, including stakeholders, classifications, glossary terms, hierarchy, and neighborhood relationships.
+ Trace the lineage of an asset upstream, downstream, or in both directions, up to three hops.

Common uses include data discovery, governance reporting by classification or certification, grounding responses in governed data, and exploring relationships between assets.

The connector uses OAuth 2.1 with PKCE (authorization code flow). Informatica supports a public client (client ID only) and a confidential client (client ID and client secret). For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Prerequisites
<a name="informatica-catalog-discovery-integration-prerequisites"></a>

Before you set up the connector, verify that you have the following resources and access.
+ A AWS Quick account in the US East (N. Virginia) or US West (Oregon) Region, with permission to create connectors.
+ A subscription that meets the requirements described in [Set up integrations in the console](integration-console-setup-process.md).
+ An Informatica Intelligent Data Management Cloud (IDMC) organization with the Informatica Catalog Discovery MCP server deployed and enabled.
+ CDGC with cataloged assets, and an Informatica user with the CDGC User role, or an equivalent role, to view them.
+ Administrator access to IDMC to create an OAuth client for AWS Quick.

## Configuring Informatica
<a name="informatica-catalog-discovery-source-setup"></a>

Prepare the MCP server and the OAuth client in Informatica before you create the connector in AWS Quick. Informatica configuration steps can change between releases. Before you begin, review [Informatica Catalog Discovery server](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/shared-mcp-servers/catalog-discovery-server.html) on the Informatica Documentation website.

When you create the OAuth client, register the AWS Quick callback URL for your Region as a redirect URI.


**AWS Quick OAuth callback URLs**  

| Region | Callback URL | 
| --- | --- | 
| US East (N. Virginia) | https://us-east-1.quicksight.aws.amazon.com/sn/oauthcallback | 
| US West (Oregon) | https://us-west-2.quicksight.aws.amazon.com/sn/oauthcallback | 

1. Sign in to Informatica IDMC as an administrator.

1. Confirm that the Informatica Catalog Discovery MCP server is created, deployed, and enabled, and then copy the deployed MCP server URL.

   For the US data center (dm-us), the URL is `https://mcp.dm-us.informaticacloud.com/mcp-servers/public/cdgccatalogdiscovery`. If your organization uses a different cloud provider or region, use the URL shown for your deployed server.

1. Create an OAuth client for AWS Quick that uses the authorization code flow. Add the AWS Quick callback URL for your Region as a redirect URI.

1. Record the client ID. For a confidential client, also record the client secret, and store it securely.

1. Note the OAuth endpoints for your Informatica data center. For dm-us, use the following endpoints:
   + Authorization URL: `https://dm-us.informaticacloud.com/authz-service/oauth2/authorize`
   + Token URL: `https://dm-us.informaticacloud.com/authz-service/oauth2/token`

1. Make sure that the Informatica user who signs in from AWS Quick has the roles that this server requires. Tools run with that user's permissions.

## Setting up the connector in AWS Quick
<a name="informatica-catalog-discovery-integration-setup"></a>

After you configure Informatica, create the connector in AWS Quick.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, choose **Cloud connector**, and then choose **Model Context Protocol** to start a new custom MCP connector.

1. Enter the following connector details:
   + For **Name**, enter **Informatica Catalog Discovery**.
   + For **Description**, enter a description, such as **Enables AI agents to find and explore data assets in Cloud Data Governance and Catalog (CDGC)**.
   + For **MCP server endpoint**, enter the MCP server URL that you copied from IDMC.

1. For the authentication method, choose **OAuth**, and then enter the following values:
   + For **Client ID**, enter the client ID from your Informatica OAuth client.
   + For **Client Secret**, enter the client secret from your Informatica OAuth client. This value applies to confidential clients only.
   + For **Authorization URL** and **Token URL**, enter the OAuth endpoints for your Informatica data center.
   + For **Redirect URL**, enter the AWS Quick callback URL for your Region.

1. Choose **Create and continue**. When prompted, sign in to Informatica and approve access.

1. Review the tools, turn on the tools that you want to use, and optionally share the connector with other users.

## Available actions
<a name="informatica-catalog-discovery-integration-actions"></a>

The Informatica Catalog Discovery MCP server provides tools for the following capabilities. For exact tool names and parameters, see [Informatica Catalog Discovery server](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/shared-mcp-servers/catalog-discovery-server.html) on the Informatica Documentation website.


**Informatica Catalog Discovery capabilities**  

| Capability | Description | 
| --- | --- | 
| Search assets | Search across the catalog in natural language (NL) or keyword mode. Keyword mode supports typed filters, aggregations (up to 20 buckets), sorting (up to 2 entries), and pagination. Use \* to search the whole catalog. | 
| Get asset details | Retrieve asset metadata by internal (UUID) or external identity. Available segments are summary, selfAttributes, stakeholdership, dataClassification, glossary, hierarchy, and neighborhood. | 
| Trace lineage | Trace lineage upstream, downstream, or in both directions for 1 to 3 hops (default 3), using the asset's internal identity. | 

## Limits and service levels
<a name="informatica-catalog-discovery-integration-limits"></a>

The following limits and service levels apply to the Informatica Catalog Discovery connector.
+ Informatica applies a default soft limit of 300 requests per minute to the MCP endpoint.
+ Tool calls are subject to the AWS Quick MCP operation timeout. For more information, see [Limitations](mcp-integration.md#mcp-integration-limitations).
+ For availability terms, see [Informatica service level commitment](https://www.informatica.com/content/dam/informatica-com/en/docs/legal/service-level-commitment.pdf) on the Informatica website.

## Troubleshooting
<a name="informatica-catalog-discovery-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector. For help with Informatica, contact [Informatica Global Customer Support](https://www.informatica.com/services-and-training/customer-success-services/contact-us.html) on the Informatica website.

### OAuth sign-in fails or redirects with an error
<a name="informatica-catalog-discovery-troubleshoot-signin"></a>

Confirm that the AWS Quick callback URL for your Region is registered on the Informatica OAuth client. Also confirm that the authorization URL and token URL match your Informatica data center.

### A registration or discovery error occurs when you create the connector
<a name="informatica-catalog-discovery-troubleshoot-registration"></a>

Dynamic Client Registration (DCR) and metadata discovery aren't documented for this server. Enter the client ID, client secret, and URLs manually.

### The connector can't reach the server (HTTP 404 or connection error)
<a name="informatica-catalog-discovery-troubleshoot-unreachable"></a>

Verify that the MCP server is deployed and enabled in IDMC, and that the MCP server endpoint URL matches your cloud provider and region.

### Tools return permission errors or no results
<a name="informatica-catalog-discovery-troubleshoot-permissions"></a>

Tools run with the permissions of the signed-in Informatica user. Check that user's roles and privileges in IDMC.

### Requests are throttled (HTTP 429)
<a name="informatica-catalog-discovery-troubleshoot-throttling"></a>

Reduce the request frequency. The default limit is 300 requests per minute.

### Keyword search returns no results
<a name="informatica-catalog-discovery-troubleshoot-keyword"></a>

Retry the query in natural language mode, or use a broader keyword.

## Additional resources
<a name="informatica-catalog-discovery-integration-resources"></a>

For more information about Informatica Catalog Discovery, see the following resources.
+ [Getting Started with Informatica MCP Servers](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/preface.html) on the Informatica Documentation website
+ [Informatica Catalog Discovery server](https://docs.informatica.com/informatica-headless/getting-started-with-informatica-mcp-servers/current-version/getting-started-with-informatica-mcp-servers/shared-mcp-servers/catalog-discovery-server.html) on the Informatica Documentation website
+ [Informatica service level commitment](https://www.informatica.com/content/dam/informatica-com/en/docs/legal/service-level-commitment.pdf) on the Informatica website
+ [Informatica Global Customer Support](https://www.informatica.com/services-and-training/customer-success-services/contact-us.html) on the Informatica website