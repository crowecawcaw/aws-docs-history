

# Harvey AI integration

Use the Harvey AI connector to bring Harvey legal AI capabilities into AWS Quick. The connector uses the Harvey Model Context Protocol (MCP) server, which provides legal question answering, Vault document analysis, and research knowledge sources as tools.

**Harvey region support**  
The Harvey AI connector supports only Harvey accounts in the US region. Harvey accounts in other regions can't sign in to the connector.

With the Harvey AI connector, you can do the following:
+ Ask general legal questions and get answers from Harvey's legal knowledge, without referencing specific documents.
+ Ask questions about documents in your Harvey Vault projects, with source citations.
+ List your Vault projects and available knowledge sources to find the right context for your questions.
+ Query specialized legal research knowledge sources, such as UK tax law.

The connector can access only the data that the signed-in user has permission to view in Harvey. Vault queries are limited to the projects that the user can access, and knowledge source queries are limited to the sources enabled for the user's account.

The connector uses managed OAuth. AWS Quick manages the OAuth app for you, so you don't need to create one or enter credentials. Each user signs in with their own Harvey account in the US region. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="harvey-integration-prerequisites"></a>

Make sure that each user who connects has the following:
+ An active Harvey account in the US region.
+ Access to the Harvey hosted MCP server. Your Harvey administrator or Harvey representative enrolls users in this feature.
+ To ask questions about Vault documents, the `VAULT` permission in Harvey.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Connect from Browse all
<a name="harvey-integration-setup"></a>

Connect to Harvey directly from **Browse all**. You don't need to configure anything in Harvey first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Harvey AI**, and then choose the add icon (**\+**).

1. Sign in with your Harvey account and grant the requested permissions.

## Available actions
<a name="harvey-integration-actions"></a>

After you set up the connector, AWS Quick can use the following Harvey tools.


**Harvey AI tools**  

| Tool | Description | Example prompt | 
| --- | --- | --- | 
| ask\_harvey | Ask a general legal question by using Harvey's legal knowledge. | What are the elements of a breach of contract claim? | 
| ask\_with\_knowledge\_source | Ask a question by using a specific research knowledge source. | What is the HMRC guidance on capital gains for non-residents? | 
| list\_knowledge\_sources | List the research knowledge sources available to you. | What research databases can I search? | 
| list\_vault\_projects | List the Vault projects that you can access. | What Vault projects do I have access to? | 
| ask\_about\_vault | Ask a question about the documents in a specific Vault project. | Summarize the indemnification clauses in this project. | 

Each tool call is independent. The Harvey MCP server doesn't keep conversation history between requests.

For more information, see [Harvey MCP](https://developers.harvey.ai/guides/harvey_mcp) on the Harvey Developer website.

## Troubleshooting
<a name="harvey-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### Sign-in fails for an account outside the US region
<a name="harvey-troubleshoot-region"></a>

The connector supports only Harvey accounts in the US region. Harvey accounts in other regions can't use the connector.

### Hosted MCP server is not enabled for this user
<a name="harvey-troubleshoot-not-enabled"></a>

Ask your Harvey administrator or Harvey representative to enroll you in the hosted MCP server feature.

### Authentication fails or the token is rejected
<a name="harvey-troubleshoot-auth"></a>

Verify that your Harvey account is active and that you have access to the MCP feature. Then sign in to the connector again.

### You do not have permission to use this tool
<a name="harvey-troubleshoot-permission"></a>

Your Harvey account doesn't have the permission that the tool requires. For example, `ask_about_vault` requires the `VAULT` permission. Contact your Harvey workspace administrator to check your permissions.

### Invalid `vault_project_id` format
<a name="harvey-troubleshoot-vault-id"></a>

The Vault project ID must be a valid UUID. Ask AWS Quick to list your Vault projects first, and then use a project from that list.

### Unknown knowledge source type
<a name="harvey-troubleshoot-knowledge-source"></a>

The knowledge source doesn't match any source available to your account. Ask AWS Quick to list the available knowledge sources, and then use one of them.