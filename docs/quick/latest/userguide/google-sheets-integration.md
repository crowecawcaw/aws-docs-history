

# Google Sheets integration

With the Google Sheets connector, you can access Google Sheets directly in AWS Quick through natural language. You can create and edit spreadsheets, read and write cell ranges, format cells, and search for data without leaving AWS Quick.

AWS Quick supports multiple authentication methods for Google Sheets. Choose the method that best fits your organization's security requirements.
+ **Default OAuth app** – Uses an OAuth application managed by AWS. No additional credentials are needed. You authenticate directly with your Google account.
+ **Custom OAuth app** – Uses a customer-managed OAuth client created in the Google Cloud Console. This option gives your organization full control over the OAuth configuration.

For more information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Before you begin
<a name="google-sheets-integration-prerequisites"></a>

Make sure that you have the following before you set up the integration.
+ A Google account with access to Google Sheets.
+ For **Custom OAuth app**: Access to the [Google Cloud Console](https://console.cloud.google.com/) on the Google website with permissions to create OAuth clients.
+ For AWS Quick subscription requirements, see [Set up integrations in the console](integration-console-setup-process.md).

## Configuring Google Cloud
<a name="google-sheets-source-setup"></a>

If you use **Default OAuth app** authentication, skip this section and see [Setting up the connector in AWS Quick](#google-sheets-quicksuite-setup).

For Custom OAuth app authentication, complete the following steps in the Google Cloud Console before you configure AWS Quick. When you enable the API in step 3, search for and enable the **Google Sheets API**.

### Create an OAuth client in Google Cloud Console
<a name="w2aac47c25c30d145c13b7"></a>

Create an OAuth client in the Google Cloud Console to get the client credentials that you need for AWS Quick. For more information, see [Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2) on the Google website.

1. Sign in to the [Google Cloud Console](https://console.cloud.google.com/) on the Google website.

1. Create a new project or select an existing project.

1. In the left navigation pane, choose **APIs & Services**, then choose **Library**. Search for the API that your integration requires and choose **Enable**.

1. Choose **OAuth consent screen** and choose **Get Started**.

1. Configure the consent screen:
   + Enter an **App Name** and select a **User support email**.
   + For **Audience**, choose **Internal** (your organization only) or **External** (any Google user).
   + Add developer contact details and choose **Create**.

1. Choose **Create OAuth client**.

1. Configure the client:
   + For **Application type**, choose **Web application**.
   + Enter a **Name** for your client.
   + Under **Authorized redirect URIs**, add the AWS Quick callback URL: `https://{{{region}}}.quicksight.aws.amazon.com/sn/oauthcallback`

1. Choose **Create**.

1. Record the following values. You need them when you configure AWS Quick.
   + **Client ID**
   + **Client secret**

### Recommended scopes
<a name="google-sheets-oauth-scopes"></a>

The following scopes are requested when you connect to Google Sheets.


**Google Sheets recommended scopes**  

| Scope | Description | 
| --- | --- | 
| https://www.googleapis.com/auth/spreadsheets | Reads and writes Google Sheets spreadsheets. | 
| https://www.googleapis.com/auth/drive | Reads and writes files in Google Drive. | 
| https://www.googleapis.com/auth/drive.readonly | Reads files in Google Drive. | 
| openid | Authenticates the user's identity. | 
| email | Reads the user's email address. | 

**Note**  
The `openid` and `email` scopes are automatically included in the OAuth consent flow for user authentication. They are not required for Service-to-Service OAuth.

## Setting up the connector in AWS Quick
<a name="google-sheets-quicksuite-setup"></a>

### Connect from Browse all
<a name="google-sheets-quick-connect"></a>

If you want to use Default OAuth app authentication, you can connect directly from **Browse all** without additional configuration.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **Google Sheets**, and then choose the add icon (**\+**).

1. Complete the Google sign-in flow and grant the requested permissions.

To configure a connector with Custom OAuth app instead, create a cloud connector, as described in the following section.

### Create a cloud connector
<a name="google-sheets-full-setup"></a>

After you complete any required Google Cloud configuration, create the connector in AWS Quick.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Find and choose **Google Sheets**.
**Note**  
If a Google Sheets connector already exists, a dialog appears with your existing connectors. To use an existing connector, choose it. To create a new one, choose **No, create new**.

1. Enter a **Name** for your connector. Optionally, choose **\+ Add Description** to add a description.

1. For **Connection type**, choose **Public network**.

1. For **OAuth Configuration**, choose one of the following authentication methods and configure the required fields.
   + For **Default OAuth app**:

     No additional credentials are needed. Choose **Next** to continue.
   + For **Custom OAuth app**, configure the following fields:
     + **Base URL** (Optional) – The Google Sheets API base URL. For example: `https://sheets.googleapis.com`
     + **Client ID** – The client ID from your Google Cloud OAuth client.
     + **Client secret** – The client secret from your Google Cloud OAuth client.
     + **Token URL** – The token endpoint. For example: `https://oauth2.googleapis.com/token`
     + **Authorization URL** – The authorization endpoint. For example: `https://accounts.google.com/o/oauth2/v2/auth`
     + **Redirect URL** – Pre-filled with the AWS Quick callback URL.

1. Choose **Next**.

To finish, authorize and publish the connector as described in the following section.

### Authorize and publish the connector
<a name="google-sheets-full-setup-publish"></a>

After you choose **Next**, an authorization window opens if your authentication method requires you to sign in.

1. If you chose **Default OAuth app** or **Custom OAuth app**, a Google authorization window opens. Review the requested permissions and choose **Allow**.

1. On the **Review** page, review the available actions for the connector. Choose **Next**.

1. On the **Publish** page, choose who can access the connector. You can enable access for everyone in your organization or search for specific teams or groups.

1. Choose **Publish**.

## Available actions
<a name="google-sheets-integration-actions"></a>

After you set up the connector, the following actions are available.


**Google Sheets available actions**  

| Category | Action | Description | 
| --- | --- | --- | 
| Values | Get values | Reads values from a cell range. | 
| Values | Batch get value | Reads values from multiple cell ranges in a single request. | 
| Values | Get values by filter | Reads values using a data filter. | 
| Values | Update values | Writes values to a cell range. | 
| Values | Batch update value | Writes values to multiple cell ranges in a single request. | 
| Values | Append values | Appends values after the last row of data in a range. | 
| Values | Delete values | Clears values from a cell range. | 
| Values | Update text | Finds and replaces text across a spreadsheet. | 
| Rows | Create row | Creates a new row in a spreadsheet. | 
| Rows | Put rows | Upserts rows in a spreadsheet. | 
| Rows | Get spreadsheet row | Looks up a row by matching criteria. | 
| Spreadsheets | Create spreadsheet | Creates a new spreadsheet. | 
| Spreadsheets | Get spreadsheet info | Retrieves metadata for a spreadsheet. | 
| Spreadsheets | Search spreadsheets | Searches for spreadsheets. | 
| Sheets | Create sheet | Adds a new sheet to a spreadsheet. | 
| Sheets | List sheet names | Lists sheet names in a spreadsheet. | 
| Sheets | Update sheet properties | Updates sheet properties such as name or visibility. | 
| Formatting | Update cell format | Formats cells in a range. | 
| Formatting | Update conditional format rules | Creates or updates conditional formatting rules. | 

**Note**  
The actions that you can use depend on the spreadsheets accessible to the authenticated user.

## Managing and troubleshooting
<a name="google-sheets-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

### Common Google authentication issues
<a name="w2aac47c25c30d145c19b5"></a>
+ **Sign-in fails (Default OAuth app or Custom OAuth app)** – Verify that your Google account is active and that you can sign in to [the Google website](https://accounts.google.com) directly. For Custom OAuth app, confirm that the redirect URI in your Google Cloud OAuth client matches the AWS Quick callback URL.
+ **App blocked by administrator** – If your Google Workspace administrator restricts third-party app access, you might see an error when you attempt to sign in. Contact your Google Workspace administrator to allow the AWS Quick app.
+ **Invalid client credentials (Custom OAuth app)** – Verify that the Client ID and Client secret match the values in your Google Cloud OAuth client.
+ **Authentication popup fails** – Verify that your browser allows popups from the AWS Quick console domain. Try using a different browser or clearing your browser cache.
+ **Permissions revoked** – If you previously revoked AWS Quick access from your Google Account permissions settings, you need to re-authenticate by editing the connector and signing in again.
+ **Google API rate limiting** – Google might limit requests during high usage periods. If actions fail, retry after a few minutes.

### Google Sheets API isn't enabled
<a name="google-sheets-troubleshooting-service"></a>

If actions fail, verify that the Google Sheets API is enabled in your Google Cloud project under **APIs & Services**, **Library**.