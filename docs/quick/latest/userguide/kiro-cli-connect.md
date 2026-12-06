

# Connecting to AWS Quick from Kiro CLI (preview)

You can add AWS Quick to Kiro CLI as a Model Context Protocol (MCP) server. Kiro can then read and update your Quick documents and spaces from the terminal. Kiro uses your Quick permissions, so it can access only what you can access in Quick.

Connecting to Quick from Kiro CLI is in preview and is subject to change.

**Before you begin**
+ Get your account's Quick MCP server URL from your administrator.
+ Install Kiro CLI.

**To connect Kiro CLI to AWS Quick**

1. Add Quick as an MCP server:

   ```bash
   kiro-cli mcp add --name AWS-Quick --url "<your AWS Quick MCP server URL>" --scope global
   ```

1. Start Kiro CLI with `kiro-cli chat`.

1. Run `/mcp`. The list shows that `AWS-Quick` needs you to sign in.

1. Copy the sign-in link, open it in your browser, and sign in to Quick.

1. Run `/mcp` again, and confirm that `AWS-Quick` shows as connected.

If `/mcp` doesn't list `AWS-Quick`, turn on **MCP support** in your Kiro settings.

To test the connection, ask Kiro, "List the documents in my Quick spaces."

This connection is separate from using your Quick sign-in with Kiro in the Quick desktop application. Here, Kiro calls Quick, so you sign in to Quick once in your browser.