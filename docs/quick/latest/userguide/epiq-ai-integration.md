

# Epiq AI integration

Use the Epiq AI connector to accelerate fact research by surfacing Epiq AI project and matter information directly in AWS Quick. The connector uses the Epiq AI Model Context Protocol (MCP) server. You can use natural language to discover and analyze key documents, with direct links to the source documents. You can also research specific people, organizations, and other entities, and generate reports on your document collections and accounts.

The connector keeps your existing Epiq AI permissions and access controls in place. It returns only the information that the signed-in user can access in Epiq AI, and your data isn't duplicated or moved out of Epiq.

The connector uses managed OAuth. AWS Quick manages the OAuth app for you, so you don't need to create one or enter credentials. Each user signs in with their own Epiq AI account. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="epiq-ai-integration-prerequisites"></a>

Make sure that you have the following:
+ An active Epiq AI account with access to the projects and matters that you want to research.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Connect from Browse all
<a name="epiq-ai-integration-setup"></a>

Connect to Epiq AI directly from **Browse all**. You don't need to configure anything in Epiq AI first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Epiq AI**, and then choose the add icon (**\+**).

1. Complete the Epiq AI sign-in flow and grant the requested permissions.

## Using the connector
<a name="epiq-ai-integration-actions"></a>

Ask questions in natural language, and include the project that you want to research. For example, you can ask the following:
+ **In project ID 2, identify instances of potential misconduct.**
+ **In project ID 2, identify the subsidiaries of company X.**
+ **Generate a report of all document collections under project Y.**

Answers include links to the source documents in Epiq AI. Before you rely on an answer, open the linked documents and review them.

For more information about Epiq MCP, see [Epiq MCP](https://www.epiqglobal.com/en-us/technologies/epiq-mcp) on the Epiq website.

## Troubleshooting
<a name="epiq-ai-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### Epiq AI sign-in fails
<a name="epiq-ai-troubleshoot-signin"></a>

Verify that your Epiq AI account is active and that you can sign in to Epiq AI directly. If you still can't sign in, contact your Epiq administrator.

### Answers don't include an expected project or document
<a name="epiq-ai-troubleshoot-no-results"></a>

The connector uses your existing Epiq AI permissions, so it returns only the projects and documents that you can access in Epiq AI. Verify your access to the project in Epiq AI, and include the project in your request.