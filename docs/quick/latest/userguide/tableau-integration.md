

# Tableau integration

Use the Tableau connector to work with your Tableau Cloud content in AWS Quick through natural language. The connector uses hosted Tableau MCP, the Tableau Model Context Protocol (MCP) server that Tableau runs as a managed service for Tableau Cloud. You can ask questions of your published data sources, find insights in your workbooks and views, and discover and analyze Pulse metrics.

The connector makes Tableau API calls as the signed-in user, so existing Tableau permissions and access controls apply. The hosted service doesn't store your Tableau data.

The connector uses OAuth with Client ID Metadata Documents (CIMD). AWS Quick identifies itself to Tableau with a client ID metadata document, so you don't need to register an OAuth client or enter credentials. Each user signs in with their own Tableau Cloud account. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="tableau-integration-prerequisites"></a>

Make sure that each user who connects has the following:
+ A Tableau Cloud account with access to the content that they want to use. Hosted Tableau MCP is available for Tableau Cloud on any edition. It isn't available for Tableau Server.
+ For some tools, additional Tableau entitlements. For example, Pulse Insight Briefs and Tableau Knowledge require Tableau\+, and the full Metadata API requires Data Management.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Connect from Browse all
<a name="tableau-integration-setup"></a>

Connect to Tableau directly from **Browse all**. You don't need to configure anything in Tableau first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Tableau**, and then choose the add icon (**\+**).

1. Sign in to Tableau Cloud.

1. On the Tableau Cloud consent page, confirm the site and username. If either is wrong, choose **Switch site** or **Switch username**. Then approve access.

The connection stays on the Tableau Cloud site that you approve at sign-in. To use a different site, connect again and choose that site on the consent page.

## Available actions
<a name="tableau-integration-actions"></a>

After you set up the connector, you can use Tableau tools in the following areas. The tools available to you depend on your Tableau Cloud entitlements and your permissions on the site.


**Tableau capability areas**  

| Area | Description | 
| --- | --- | 
| Data Q&A | List published data sources, get data source metadata, and answer questions from your curated data models. | 
| Content exploration | Search workbooks, views, data sources, and other content on your Tableau site. | 
| Workbooks and views | Query published workbooks, and get data, images, and custom views. | 
| Pulse | Discover and analyze Pulse metrics and insights. | 
| Administration | For site administrators, query Admin Insights and manage the content lifecycle, including deleting and archiving content. | 

For example, you can ask the following:
+ **For the Superstore data source, what are the top 5 states with the most sales in 2025?**
+ **Find the most viewed workbook within the last year.**
+ **Show me the Economy view in the Finances project.**

For more information, see [Hosted Tableau MCP](https://tableau.github.io/tableau-mcp/docs/hosted-tableau-mcp) on the Tableau MCP website.

## Troubleshooting
<a name="tableau-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### The connector uses the wrong Tableau Cloud site
<a name="tableau-troubleshoot-site"></a>

The connection uses the site that you approved at sign-in. Connect again, and on the Tableau Cloud consent page, choose **Switch site** or **Switch username** before you approve access.

### A tool returns an entitlement error
<a name="tableau-troubleshoot-entitlement"></a>

Some tools require additional Tableau entitlements, such as Tableau\+ or Data Management. Tools that require an entitlement that you don't have return an error when called. Contact your Tableau administrator about your entitlements.

### Tool calls fail for your Tableau site
<a name="tableau-troubleshoot-excluded"></a>

Tableau Cloud site administrators can prevent hosted Tableau MCP from making tool calls against a site by excluding tool groups in the site settings. Ask your Tableau site administrator whether tools are excluded for your site.

### Sign-in fails for Tableau Server
<a name="tableau-troubleshoot-server"></a>

Hosted Tableau MCP supports only Tableau Cloud. It isn't available for Tableau Server.