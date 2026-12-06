

# HubSpot integration

Access your HubSpot CRM data directly from AWS Quick using natural language. With the HubSpot connector, you can retrieve and list contacts, companies, deals, and tickets without leaving AWS Quick.

HubSpot is available as a built-in connector in AWS Quick.

AWS Quick supports the following authentication methods for HubSpot:
+ Managed OAuth – Uses an OAuth app that AWS Quick manages for you. No additional credentials are needed. Users sign in with their HubSpot account. To use this method, connect from **Browse all**.
+ Custom OAuth app – Uses an MCP Auth app that you create in HubSpot. This option gives your organization full control over the OAuth configuration. To use this method, create a cloud connector.

For information about the authentication methods that AWS Quick supports, see [Authentication methods](quick-action-auth.md).

## Prerequisites
<a name="hubspot-integration-prerequisites"></a>

Before you set up the integration, verify that you have the following resources and access.
+ An active HubSpot account with an admin role.
+ Permissions to access CRM data including contacts, companies, deals, and tickets in your HubSpot account.
+ A subscription that meets the requirements described in [Set up integrations in the console](integration-console-setup-process.md).

## Verifying your HubSpot account
<a name="hubspot-account-setup"></a>

Before you configure AWS Quick, verify that your HubSpot account meets the following requirements.
+ Your HubSpot account is active and you can sign in to the [HubSpot sign-in page](https://app.hubspot.com/login) on the HubSpot website.
+ The CRM data that you want to access, including contacts, companies, deals, and tickets, is accessible to your account.

## Configuring your HubSpot account
<a name="hubspot-configure-account"></a>

If you use managed OAuth, skip this section and proceed to [Connect from Browse all](#hubspot-quick-connect).

The Custom OAuth app authentication method in AWS Quick requires a Model Context Protocol (MCP) Auth app configured in your HubSpot developer settings.

### To configure a MCP Auth App
<a name="hubspot-configure-oauth"></a>

1. Sign in to your HubSpot account.

1. Navigate to **Development**, and then **MCP Auth Apps**.

1. Choose **Create MCP auth app**.

1. On the **Create MCP Auth App** window, complete the following fields:
   + **Name** – Enter a name for your app.
   + **Description** – Enter a short description.
   + **Redirect URL** – Enter `https://{{region}}.quicksight.aws.amazon.com/sn/oauthcallback`. Replace {{region}} with your AWS Region, for example, `us-east-1`.

1. Choose **Create**. HubSpot creates the app and generates a client ID and client secret.
**Note**  
Record the client secret and client ID.

The client ID and client secret serve as the Client ID and Client Secret when you configure the connector in AWS Quick with the Custom OAuth app authentication method.

For more information, see [HubSpot MCP server](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server) on the HubSpot website.

## Connect from Browse all
<a name="hubspot-quick-connect"></a>

To use managed OAuth, connect directly from **Browse all**. You don't need to create an app in HubSpot first.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Browse all**.

1. Find **HubSpot**, and then choose the add icon (**\+**).

1. Complete the HubSpot sign-in flow and grant the requested permissions.

To use a custom OAuth app instead, create a cloud connector, as described in [Create a cloud connector](#hubspot-integration-setup).

## Create a cloud connector
<a name="hubspot-integration-setup"></a>

To use a custom OAuth app, create a cloud connector after you configure your HubSpot MCP Auth app.

1. In the AWS Quick console, choose **Customize**, and then choose the **Connectors** tab.

1. Choose **Create**, and then choose **Cloud connector**.

1. Choose **HubSpot** from the options available. 

1. In the **HubSpot** dialog, enter the following fields:
   + **Name** – A descriptive name for your HubSpot connector.
   + **Description (Optional)** – Choose **\+ Add Description** to add notes about how this connector will be used.
   + **Connection type** – Choose **Public network**.

1. For the **Custom OAuth app** authentication method, enter the following fields:
   + **Base URL** – This field is auto-populated as `https://mcp.hubspot.com`.
   + **Client ID** – Enter the client ID from your HubSpot MCP Auth app.
   + **Client Secret** – Enter the client secret from your HubSpot MCP Auth app.
   + **Token URL** – This field is auto-populated as `https://api.hubapi.com/oauth/v1/token`.
   + **Authorization URL** – This field is auto-populated as `https://app.hubspot.com/oauth/authorize`.
   + **Redirect URL** – This field is auto-populated as `https://us-east-1.quicksight.aws.amazon.com/sn/oauthcallback`.

1. Choose **Next**, review the actions for HubSpot, and then choose **Next** again.

1. Specify who can access the connector:
   + To share with a team, enter a team name or group email.
   + To keep it private, leave the field blank.
   + To share with all users, toggle **Everyone in your organization**.

   Choose **Publish**.

The connector appears on the **Connectors** tab with a status of **Connected**.

## Using available actions
<a name="hubspot-integration-actions"></a>

After you set up the connector, you can use the following read-only actions to access your HubSpot CRM data.


**HubSpot available actions**  

| Action | Description | 
| --- | --- | 
| Get CRM Objects | Fetches multiple CRM objects of the same object type in a single request. | 
| Get properties | Fetches properties for the CRM objects. | 
| Get user details | Fetches user details. | 
| Search CRM Objects | Searches across CRM objects. | 
| Search Owners | Searches across owners. | 
| Search properties | Searches across properties. | 

**Note**  
This connector supports read-only actions. The actions that you can use depend on your HubSpot permissions and, for a custom OAuth app, the scopes configured in your HubSpot app.

## Troubleshooting
<a name="hubspot-integration-troubleshooting"></a>

To edit, share, or delete your connector, see [Managing existing integrations](integration-workflows.md#managing-existing-integrations).

### Sign-in fails
<a name="hubspot-troubleshooting-auth"></a>

Verify that your HubSpot account is active and that you can sign in to the [HubSpot sign-in page](https://app.hubspot.com/login) on the HubSpot website. If your organization uses single sign-on (SSO), confirm that your identity provider is configured correctly.

### Access denied
<a name="hubspot-troubleshooting-auth-access-denied"></a>

Confirm that your HubSpot user has an admin role with permissions to access CRM data. If you use a custom OAuth app, also verify that the client ID and client secret from your app are correct and that the required read scopes are configured.