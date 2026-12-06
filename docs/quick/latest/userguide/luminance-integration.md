

# Luminance integration

Find agreements, ask questions about contract terms, and summarize or compare contracts held in Luminance directly from AWS Quick by using natural language. With the Luminance connector, legal and business teams can retrieve key contract information and request supporting passages without leaving AWS Quick.

The connector uses the Luminance Model Context Protocol (MCP) server, which exposes Luminance capabilities as tools that AWS Quick can call. Results reflect the repository content that each user is permitted to access.

This connector supports user authentication (OAuth). Each user signs in with their own Luminance credentials, and tool calls run with that user's Luminance permissions. For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

For example, you can ask the following:
+ **Find supplier agreements with Company X that contain price increase rights, and show the relevant clauses.**
+ **Summarize the NDA with Company Y, including the parties, governing law, confidentiality period, and termination provisions.**
+ **Compare the termination provisions in these three agreements and highlight the main differences.**
+ **What renewal and notice provisions are in the services agreement with Company Z? Include supporting passages.**

## Prerequisites
<a name="luminance-integration-prerequisites"></a>

Before you set up the connector, verify that you have the following resources and access.
+ A AWS Quick subscription that meets the requirements described in [Set up integrations in the console](integration-console-setup-process.md).
+ A Luminance subscription with MCP access enabled for your organization.
+ An administrator or IT contact who can authorize MCP enablement and configure the AWS Quick connection by using the instructions that Luminance supplies.
+ A Luminance user account for each person who will use the connector.

## Configuring Luminance
<a name="luminance-source-setup"></a>

A Luminance administrator registers an OAuth application for AWS Quick and collects the values that you need to create the connector.

1. Contact your Luminance account manager to have the AWS Quick connector enabled within your Luminance system.

1. Wait for the Luminance team to send you the credentials and connection details that you need to set up the integration. These include the MCP server endpoint, client ID, client secret, authorization URL, and token URL.

## Setting up the integration in AWS Quick
<a name="luminance-integration-setup"></a>

After you receive the connection details from Luminance, create the connector in AWS Quick.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, choose **Cloud connector**, and then choose **Model Context Protocol**. If a dialog lists your existing MCP connectors, choose **No, create new**.

1. For **Name**, enter a descriptive name, such as **Luminance**. For **MCP server endpoint**, enter your Luminance MCP endpoint. For **Connection type** and **Auth server connection type**, choose **Public network**. Then choose **Next**.

1. For the authentication method, choose **User authentication**. Enter the client ID, client secret, authorization URL, and token URL from your Luminance OAuth application. When prompted, sign in with your Luminance account and authorize the connection.

1. On the **Manage Write Permissions** and **Manage Read Permissions** pages, review the available actions and choose whether users are asked for approval before each action runs. We recommend requiring approval for actions that create or change matters. Choose **Next**.

1. On the **Publish** page, specify who can access the connector, and then choose **Publish**. Each user signs in with their own Luminance credentials the first time they use the connector.

## Using available actions
<a name="luminance-integration-actions"></a>

After you set up the connector, you can use the following actions.


**Luminance available actions**  

| Action | Description | 
| --- | --- | 
| Ask a question | Submit a natural-language question about repository content that the signed-in user can access. Returns a task token for retrieving the result asynchronously. | 
| Check a request | Check the status of a request by using its task token, and retrieve the result when it completes. | 

To see the current set of actions for your connector, open the connector's **Available actions** view in the AWS Quick console. When Luminance releases new actions, sync the connector to make them available. For more information, see [MCP Sync](mcp-integration.md#mcp-integration-sync).

## Troubleshooting
<a name="luminance-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

The following issues can occur when you set up or use the connector.

### You can't connect or sign in
<a name="luminance-troubleshoot-signin"></a>

Confirm with your Luminance contact that MCP access is enabled for the intended environment and that your AWS Quick configuration uses the connection details that Luminance supplied. Verify that you can sign in to Luminance directly. If authentication fails, record the error message and contact your administrator or Luminance support.

### Sign-in succeeds but actions are missing
<a name="luminance-troubleshoot-actions"></a>

Check the connector's **Available actions** view, and sync the connector. Confirm that the required actions are turned on in AWS Quick and that MCP access is enabled for the intended Luminance environment. If actions are still unavailable, contact your Luminance contact.

### Results are missing or unexpected
<a name="luminance-troubleshoot-results"></a>

Check that you're connected to the intended Luminance environment and that you can access the relevant documents directly in Luminance. Use a specific document or counterparty name, and ask for supporting passages. Empty results don't necessarily mean that no matching agreements exist.

### A query takes a long time or returns an incomplete answer
<a name="luminance-troubleshoot-slow"></a>

Repository analysis can take longer than a general chat response. The connector must retrieve the completed asynchronous task result before it presents the answer. For broad requests, try a smaller set of named agreements or a narrower question. Don't assume that a returned sample is an exhaustive list.

### The answer doesn't include supporting evidence
<a name="luminance-troubleshoot-evidence"></a>

Ask for supporting quotations, clause references, or document links, and check important conclusions against the source agreements in Luminance.

### Authorization expired
<a name="luminance-troubleshoot-expired"></a>

Sign out of the connector, and then sign in again with your Luminance credentials.