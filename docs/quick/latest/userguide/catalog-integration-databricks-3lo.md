

# Connecting to Databricks using 3LO

Quick supports three-legged OAuth (3LO) with end-user identities for Databricks. When you enable 3LO with trusted identity propagation, Quick enforces per-user data permissions based on Databricks Unity Catalog access control lists (ACLs). Each end user sees only the data that their Databricks permissions allow.

**Important**  
End-user identity enforcement requires a DirectQuery dataset. SPICE datasets do not support this per-user enforcement.

## Databricks administrator setup: Creating an app connection
<a name="catalog-integration-databricks-3lo-databricks-admin"></a>

Before a Quick administrator configures the OAuth client application, a Databricks account administrator creates an app connection in Databricks. This app connection supplies the client ID and client secret.

1. Sign in to the Databricks account console as an account administrator. Choose **Settings**, choose **App connections**, and then choose **Add connection**.

1. Enter the connection name and complete the app-connection settings. For **Redirect URLs**, register the Quick OAuth callback URL for your account's Region, which is `https://{{region}}.quicksight.aws.amazon.com/sn/oauthcallback`. For **Access scopes**, select **SQL**.

1. Configure the token-lifetime settings if needed, generate the client secret, and then save the connection.

1. Securely retain the client ID and client secret for the Quick configuration. The client secret is shown only once.

For more information, see [Enable or disable partner OAuth applications](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth) in the Databricks documentation.

## Administrator setup: Client application configuration
<a name="catalog-integration-databricks-3lo-admin"></a>

The Quick account administrator configures the OAuth client application before authors can create 3LO data sources. The Databricks app connection supplies this configuration. Complete the following steps:

1. In the Quick console, choose **Manage Account**. Under **Security**, choose **Manage OAuth Client Applications**.

1. Choose **Add OAuth client application** and provide the following information:
   + Config ID
   + OAuth client application name
   + Client ID
   + Client secret
   + Token endpoint URL: `https://{{workspace-host}}/oidc/v1/token`
   + Authorization endpoint URL: `https://{{workspace-host}}/oidc/v1/authorize`
   + OAuth scopes: `sql offline_access`. The `offline_access` scope is required, because without it Quick doesn't receive a refresh token.
   + VPC connection ARN (if applicable)
   + Data source type (select **DATABRICKS**)

1. Choose **Add** to save the client application.

## Author setup: Creating a 3LO data source
<a name="catalog-integration-databricks-3lo-author"></a>

After the administrator configures the client application, an author (builder) creates a Databricks data source that uses 3LO authentication.

1. Navigate to the **Create Data Source** page.

1. Choose **Databricks**.

1. For the authentication type, select **3LO**.

1. Enter the required connection details, and enter the email address associated with your Databricks account.

1. Select the **Trusted Identity Propagation** check box. This option enforces the permissions that are defined in Databricks for end users, including table-level access, Unity Catalog row filters, and column masks. In the UI, Unity Catalog row filters and column masks appear under the **data filters** label.
**Important**  
Select this check box to propagate end-user identities. Without trusted identity propagation (TIP), all consumers use the author's embedded Databricks permissions.

1. Choose **Create data source**.

After you create the data source, create a DirectQuery dataset from it. End-user identity enforcement requires a DirectQuery dataset. You can then use the standard Quick workflow or the agentic experience (**Explore Data**) to create topics and dashboards.

## End-user experience: Enforcing data permissions
<a name="catalog-integration-databricks-3lo-enduser"></a>

Before a consumer can view Databricks data under their own identity, they need the following in Databricks:
+ Membership in the Databricks workspace
+ `CAN USE` permission on the connected SQL warehouse
+ The relevant `USE CATALOG`, `USE SCHEMA`, and `SELECT` privileges

To enforce per-user data permissions for dashboard consumers, complete the following steps:

1. The author shares both the data source and the dashboard with the end user.

1. The end user signs in to Quick and navigates to the **Data Source** page.

1. The end user enters their own Databricks credentials (their OAuth login) and saves.

1. When the end user accesses the dashboard, they see only the data that their Databricks permissions allow.

This per-user enforcement applies across Chat, dashboards, Flows, and Apps for Databricks data sources.

**Note**  
When the Databricks refresh token expires, the user is presented with another sign-in page and enters their credentials again.

## Important considerations
<a name="catalog-integration-databricks-3lo-notes"></a>
+ End-user identity enforcement requires a DirectQuery dataset. SPICE datasets do not support this per-user enforcement.
+ Agentic catalog discovery is separate from end-user identity enforcement. The agentic catalog experience (discover, create, inherit) works with both PAT and 3LO authentication, and trusted identity propagation (TIP) is not required for it.