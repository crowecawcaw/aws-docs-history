

# NetDocuments integration

Use the NetDocuments connector to work with your firm's documents in AWS Quick without downloading or uploading files. The connector uses MCP via ndConnect, the NetDocuments Model Context Protocol (MCP) server. When you ask a question, AWS Quick searches NetDocuments, reads the text of the documents that it needs, and answers with citations back to the source documents.

With the NetDocuments connector, you can do the following:
+ Find a clause or provision, such as the late payment penalty in a lease agreement.
+ Summarize a document, such as an engagement letter.
+ Compare clauses across documents, such as the indemnification clauses in an acquisition.
+ Save work from AWS Quick to NetDocuments as a new document, in the location that you choose.

The connector runs as the signed-in user. It finds only the documents that the user can already open in NetDocuments. Your firm's ethical walls and data loss prevention rules still apply, and documents that your firm marks as off limits to AI assistants never appear in results. Documents stay in NetDocuments. AWS Quick receives only the document text that it needs to answer your question.

The connector uses managed OAuth. AWS Quick manages the OAuth app for you, so you don't need to create one or enter credentials. Each user signs in with their own NetDocuments credentials. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="netdocuments-integration-prerequisites"></a>

Make sure that you have the following:
+ An ndMAX Enterprise subscription.
+ Access to MCP via ndConnect. MCP via ndConnect is in public preview, and access is by request. To request access, see [MCP via ndConnect](https://support.netdocuments.com/s/article/MCP-via-ndConnect#EnablingMCP) on the NetDocuments Support website.
+ MCP turned on for your NetDocuments repository. Your NetDocuments administrator turns on MCP.
+ A default cabinet in the MCP-enabled repository for each user who connects. For more information, see [Check your default cabinet](#netdocuments-check-cabinet).
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Connect from Browse all
<a name="netdocuments-integration-setup"></a>

Before you connect, confirm your default cabinet in NetDocuments. Then connect to NetDocuments directly from **Browse all**.

### Check your default cabinet
<a name="netdocuments-check-cabinet"></a>

1. In NetDocuments, choose your name in the upper-right corner, and then choose **Settings**.

1. Choose **Account Information**, and confirm that your default cabinet is in the MCP-enabled repository. If you change your default cabinet, sign out of NetDocuments and sign in again.

### Add the connector
<a name="netdocuments-quick-connect"></a>

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **NetDocuments**, and then choose the add icon (**\+**).

1. Sign in with your NetDocuments credentials, and grant the requested permissions.

## Using the connector
<a name="netdocuments-integration-actions"></a>

Ask a specific question about a document that you know exists, and include a name, a date, or a document type. For example: **What is the penalty for a late payment in the {{client-name}} lease agreement?**

The connector can create new documents in NetDocuments, but it can't edit, move, or delete existing documents.

**Review answers against the source**  
The language model in AWS Quick writes the answers, not NetDocuments. Review each answer like any draft, and open the cited documents in NetDocuments to confirm the answer against the source.

## Troubleshooting
<a name="netdocuments-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### NetDocuments doesn't appear or sign-in fails
<a name="netdocuments-troubleshoot-not-available"></a>

Confirm that your firm has an ndMAX Enterprise subscription, that your firm has access to the MCP via ndConnect preview, and that your NetDocuments administrator turned on MCP for your repository.

### Searches don't return documents that you expect
<a name="netdocuments-troubleshoot-no-results"></a>

Confirm that your default cabinet is in the MCP-enabled repository. If you change it, sign out of NetDocuments and sign in again. The connector also returns only documents that you can open in NetDocuments, and it excludes documents that your firm marks as off limits to AI assistants.