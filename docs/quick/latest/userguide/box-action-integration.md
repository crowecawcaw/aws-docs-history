

# Box action integration

With the Box connector, you can access Box AI features, manage files and folders, and organize content in hubs directly in AWS Quick through natural language.

AWS Quick supports the following authentication methods for Box Agent.
+ **Default OAuth app** – Uses an OAuth application managed by AWS. No additional credentials are needed. You authenticate directly with your Box account.
+ **Custom OAuth app** – Uses a customer-managed OAuth 2.0 application registered in the Box Developer Console. This option gives your organization full control over the OAuth configuration.

For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="box-action-prerequisites"></a>

Make sure that you have the following before you set up the integration.
+ A Box account with access to files and folders.
+ For **Custom OAuth app**: Access to the Box Developer Console to create a custom app. For more information, see [OAuth 2.0 setup](https://developer.box.com/guides/authentication/oauth2/oauth2-setup) on the Box website.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Setting up the connector in AWS Quick
<a name="box-action-quicksuite-setup"></a>

### Connect from Browse all
<a name="box-action-quick-connect"></a>

If you want to use Default OAuth app authentication, you can connect directly from **Browse all** without additional configuration.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Box Agent**, and then choose the add icon (**\+**).

1. Complete the Box sign-in flow and grant the requested permissions.

To configure a connector with Custom OAuth app instead, create a cloud connector, as described in the following section.

### Create a cloud connector
<a name="box-action-full-setup"></a>

If you use Custom OAuth app authentication, create a custom app in the Box Developer Console before configuring AWS Quick. For setup instructions, see [OAuth 2.0 setup](https://developer.box.com/guides/authentication/oauth2/oauth2-setup) on the Box website.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **Box Agent**.
**Note**  
If a Box Agent connector already exists, a dialog appears with your existing connectors. To use an existing connector, choose it. To create a new one, choose **No, create new**.

1. Enter a **Name** for your connector. Optionally, choose **\+ Add Description** to add a description.

1. For **Connection type**, choose **Public network**.

1. For **OAuth Configuration**, choose one of the following:
   + For **Default OAuth app**:

     No additional credentials are needed. Choose **Next** to continue.
   + For **Custom OAuth app**, configure the following fields:
     + **Base URL** (Optional) – The Box API base URL. Example: `https://mcp.box.com`
     + **Client ID** – The client ID from your Box app.
     + **Client secret** – The client secret from your Box app.

1. Choose **Next**.

To finish, authorize and publish the connector as described in the following section.

### Authorize and publish the connector
<a name="box-action-full-setup-publish"></a>

After you choose **Next**, an authorization window opens if your authentication method requires you to sign in.

1. A Box authorization window opens. Review the requested permissions and choose **Grant access to Box**.

1. On the **Review** page, review the available actions for the connector. Choose **Next**.

1. On the **Publish** page, choose who can access the connector. You can enable access for everyone in your organization or search for specific teams or groups.

1. Choose **Publish**.

## Available actions
<a name="box-action-available-actions"></a>

After you set up the connector, the following actions are available.


**Box Agent available actions**  

| Category | Action | Description | 
| --- | --- | --- | 
| AI | AI Q&A (Hub) | Ask a question to a Box Hub using Box AI. | 
| AI | AI Q&A (Single File) | Ask a question to a single file using Box AI. | 
| AI | AI Q&A (Multiple Files) | Ask a question to multiple files using Box AI. | 
| AI | AI Extract (Freeform) | Extract metadata from files using Box AI in freeform format. | 
| AI | AI Extract (Structured) | Extract structured metadata from files using Box AI based on custom fields or a metadata template. | 
| Files | Get File Content | Extract and return file content in text format for files under 50 MB. | 
| Files | Get File Details | Get comprehensive file information including metadata, permissions, and version details. | 
| Files | Update File Properties | Update file metadata including name, description, tags, and collections. | 
| Files | Upload File | Upload a new file to Box. | 
| Files | Upload File Version | Upload a new version of an existing file. | 
| Files | Search Files | Search for files using keywords with support for metadata filters and file extension filtering. | 
| Folders | Create Folder | Create a new folder in Box. | 
| Folders | Get Folder Details | Retrieve comprehensive folder information including metadata and collaboration settings. | 
| Folders | List Folder Content | List files, folders, and web links in a folder. | 
| Folders | Update Folder Properties | Update folder metadata including name, description, tags, and collections. | 
| Folders | Search Folders | Search for folders by name using keyword matching. | 
| Hubs | Create Hub | Create a new hub for organizing content. | 
| Hubs | Get Hub Details | Retrieve information about a specific hub. | 
| Hubs | Get Hub Items | Retrieve items within a hub including files, folders, and web links. | 
| Hubs | List Hubs | List all hubs accessible to the current user. | 
| Hubs | Update Hub | Update the title or description of a hub. | 
| Hubs | Add Items to Hub | Add files, folders, or web links to a hub. | 
| Comments and tasks | Create File Comment | Create a new comment on a file. | 
| Comments and tasks | List File Comments | List all comments on a file. | 
| Comments and tasks | List Tasks | List all tasks associated with a file. | 
| Users | Who Am I | Return information about the currently authenticated user. | 

## Manage and troubleshoot
<a name="box-action-troubleshooting"></a>

For instructions on editing, sharing, or deleting your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

### Authentication popup fails
<a name="box-action-troubleshooting-auth-popup"></a>

Verify that your browser allows popups from the AWS Quick console domain.

### Invalid client credentials (Custom OAuth app)
<a name="box-action-troubleshooting-invalid-credentials"></a>

Verify that the Client ID and Client secret match the values in your Box Developer Console app.

### Insufficient permissions
<a name="box-action-troubleshooting-insufficient-permissions"></a>

Verify that your Box account has access to the files, folders, or hubs you are trying to access.