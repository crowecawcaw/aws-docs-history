

# Docusign integration

Use the Docusign connector to work with your Docusign agreements in AWS Quick through natural language. The connector uses the Docusign Model Context Protocol (MCP) server. You can send envelopes for signature, check who has signed, send reminders, and find agreements and their details. If your organization uses Docusign Intelligent Agreement Management (IAM) or Docusign CLM, you can also run and manage agreement workflows.

The connector uses managed OAuth. AWS Quick manages the OAuth app for you, so you don't need to create an integration key or enter credentials. Each user signs in with their own Docusign account, and tools run with that user's Docusign permissions. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="docusign-integration-prerequisites"></a>

Make sure that you have the following:
+ An active Docusign account.
+ MCP access turned on for your Docusign account. Your Docusign administrator turns MCP access on or off for the account.
+ To use Workflow Builder and Agreement Manager tools, a Docusign IAM subscription. To use CLM tools, Docusign CLM.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Connect from Browse all
<a name="docusign-integration-setup"></a>

Connect to Docusign directly from **Browse all**. You don't need to configure anything in Docusign first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Docusign**, and then choose the add icon (**\+**).

1. Complete the Docusign sign-in flow and grant the requested permissions.

## Available actions
<a name="docusign-integration-actions"></a>

After you set up the connector, you can use Docusign tools in the following areas. For the full tool reference, see [Docusign MCP Server Tools](https://developers.docusign.com/platform/mcp-server/mcp-tools) on the Docusign Developer Center website.


**Docusign capability areas**  

| Area | Description | 
| --- | --- | 
| eSignature | Create and send envelopes, check envelope status and recipients, search envelopes, send reminders, update or void envelopes, and list templates. | 
| Agreement Manager | Find agreements and retrieve agreement details. Requires a Docusign IAM subscription. | 
| Workflow Builder | List workflows and their instances, and trigger, pause, resume, or cancel workflows. Requires a Docusign IAM subscription. | 
| CLM | Retrieve CLM workflow definitions, and start or stop CLM workflows. Requires Docusign CLM. | 

**Review actions before you approve them**  
Docusign tools can send envelopes to recipients, void envelopes, and start or cancel workflows. Review the details of each action, such as the recipients and documents, before you approve it.

For example, you can ask: **List the envelopes that I've sent that have been waiting on a signer for more than three days, with each recipient's name and the date sent.**

## Limitations
<a name="docusign-integration-limitations"></a>

The Docusign MCP server has the following limitations:
+ Envelope search doesn't support fuzzy or semantic search. Use precise search terms, and narrow the request with filters such as a date range, envelope status, email subject, or recipient email address.
+ Agreement Manager results are paginated, so a single request can't process a large set of agreements at once. Scope the request with filters such as customer, date range, status, or agreement type.
+ You can't upload custom documents when you send an envelope from a template.
+ Docusign administrators can only turn MCP access on or off for the account. They can't restrict specific tools or user groups.
+ Docusign doesn't provide MCP-specific audit logs. Docusign records operations performed through MCP in the existing eSignature API audit logs.

For more information, see [Limitations and Workarounds](https://developers.docusign.com/platform/mcp-server/limitations-workarounds) on the Docusign Developer Center website.

## Troubleshooting
<a name="docusign-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### Sign-in fails or tool calls are denied
<a name="docusign-troubleshoot-access"></a>

Confirm that your Docusign administrator turned on MCP access for your Docusign account, and that your Docusign account is active.

### A tool response asks you to upgrade your Docusign plan
<a name="docusign-troubleshoot-upgrade"></a>

Workflow Builder and Agreement Manager tools require a Docusign IAM subscription. Without one, these tools don't return the expected results. Contact your Docusign account representative about an IAM subscription.

### Envelope searches return incomplete results
<a name="docusign-troubleshoot-search"></a>

Envelope search doesn't support fuzzy or semantic search. Use precise search terms, and add filters such as a date range, envelope status, or recipient email address.