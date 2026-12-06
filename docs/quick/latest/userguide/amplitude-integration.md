

# Amplitude integration

Amplitude is a digital analytics platform for behavioral events, funnels, and experiments. The Amplitude connector uses the Amplitude Model Context Protocol (MCP) server to bring your Amplitude analytics, taxonomy, and content into AWS Quick. You can ask questions in natural language to query funnels, retention, and segmentation, analyze experiment results, and work with charts, dashboards, cohorts, and events without writing queries.

The connector acts as the Amplitude user who signs in. It can read and change only the projects that the user can already access, with the same role in each project.

The connector uses managed OAuth. AWS Quick registers an OAuth client with Amplitude for you by using Dynamic Client Registration (DCR), so you don't need to create an OAuth client or enter credentials. Users sign in with their Amplitude account.

For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="amplitude-integration-prerequisites"></a>

Make sure that you have the following before you set up the connector:
+ An active Amplitude account with access to the projects that you want to use.
+ Amplitude MCP access for your organization. Amplitude turns on MCP access by default. Amplitude administrators can block it on the **Model Context Protocol (MCP)** tab of **Settings**, **Content Access**.
+ An Amplitude role that includes the **Use MCP (read)** action. To create or change Amplitude content, the role must also include the **Use MCP (write)** action.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Setting up the connector in AWS Quick
<a name="amplitude-quicksuite-setup"></a>

Connect to Amplitude from **Browse all**. You don't need to configure anything in Amplitude first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Amplitude**, and then choose the add icon (**\+**).

1. Complete the Amplitude sign-in flow and grant the requested permissions. Sign in to only one Amplitude organization during this flow.

For more information about the Amplitude MCP server, see [Amplitude MCP Server](https://amplitude.com/docs/amplitude-ai/amplitude-mcp) on the Amplitude website.

## Available actions
<a name="amplitude-integration-actions"></a>

After you set up the connector, you can use Amplitude tools in the following capability areas. The tools available to you depend on your Amplitude data region, connected Amplitude products, and permissions. For the full tool reference, see [Amplitude MCP Tools](https://amplitude.com/docs/amplitude-ai/amplitude-mcp/tools) on the Amplitude website.


**Amplitude capability areas**  

| Capability area | Description | 
| --- | --- | 
| Context and discovery | Identify your organization, user, and accessible projects, read AI Context, and find saved charts, dashboards, notebooks, experiments, cohorts, and metrics. | 
| Analytics and charts | Run ad hoc analytics, including segmentation, funnels, and retention. Read and display saved charts, and manage chart monitors and alerts. | 
| Dashboards, notebooks, and collaboration | Read, create, and edit dashboards and notebooks. Read and add comments, and manage sharing and shared spaces. | 
| Users, cohorts, and metrics | Read user profiles and activity timelines, read and create cohorts, and manage metric definitions and goals. | 
| Experiments and feature flags | Read, analyze, create, and update experiments, and manage flags, variants, and deployments. | 
| Taxonomy and tracking plans | Find and manage events and properties, transformations, and tracking-plan branches. | 
| Session Replay and customer feedback | Find recordings and inspect their interactions, and explore feedback themes and comments. | 
| Data warehouse and connections | Read warehouse and cloud storage connections, and review import and export job history. | 

**Changes to Amplitude content**  
Amplitude tools can create, update, and delete content such as charts, dashboards, cohorts, metrics, events, and properties. Some taxonomy changes, such as event merges and property value mappings, apply to the whole project immediately, including historical data. Write operations require the **Use MCP (write)** action in your Amplitude role.

The connector doesn't send event data to Amplitude. To send events, use an Amplitude SDK or the Amplitude HTTP V2 API.

## Troubleshooting
<a name="amplitude-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### Amplitude sign-in fails
<a name="amplitude-troubleshooting-auth"></a>

Sign in to only one Amplitude organization during the sign-in flow. Being signed in to several organizations can cause the flow to fail. Also verify that your Amplitude account is active.

### Projects or data are missing
<a name="amplitude-troubleshooting-no-data"></a>

The connector can access only the projects that the signed-in user can access. Verify that the user has access to the project and that the data exists in Amplitude. Also confirm that your Amplitude administrator hasn't blocked MCP access for your organization.

### Create or update actions fail
<a name="amplitude-troubleshooting-write"></a>

Write operations require the **Use MCP (write)** action for the project, plus any permissions that the underlying Amplitude product requires. This requirement applies to administrators too. Ask your Amplitude administrator to check your role in **Org Settings**, **Role Management**.

### Chart results are incomplete or requests time out
<a name="amplitude-troubleshooting-large-results"></a>

Very large chart results can be truncated, and complex requests can time out. Break the request into smaller, more focused questions, and ask for the specific breakdown that you need.