

# Bring Snowflake

Bring Snowflake assets into AWS Glue Data Catalog as a federated catalog so that you can find and use Snowflake tables in Amazon SageMaker AI Studio alongside your Amazon SageMaker AI assets. The Data Catalog supports Snowflake as an external source through federated connectors. An administrator creates the connection and the federated catalog in AWS Glue Data Catalog or Amazon SageMaker AI Studio.

For more information, see the following topics:
+ To create the connection and the federated catalog, see [Bringing your data into the AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs-snowflake.html).
+ To find and use Snowflake tables in Amazon SageMaker AI Studio from the **Catalogs** page, see [User guide](catalog-assets-user-guide.md)

## How it works
<a name="catalog-assets-snowflake-how-it-works"></a>

When you add a Snowflake catalog in Studio, Amazon SageMaker AI does the following for you:

1. Creates an AWS Glue connection of type `SNOWFLAKE` to your Snowflake account. The connection authenticates with OAuth 2.0 (authorization code grant). The client secret, access token, and refresh token are stored in Secrets Manager, and the connection keeps only the secret ARN. AWS Glue uses the refresh token to renew the access token and stores it in the same secret.

1. Registers the connection with AWS Lake Formation for federation, using the Lake Formation IAM role that you choose.

1. Creates a top-level federated catalog in the AWS Glue Data Catalog. Each Snowflake database appears as a child catalog under it.

1. Turns on sync. AWS Glue provisions a managed crawler that runs as the Glue crawler IAM role that you choose. The crawler reads metadata from Snowflake and writes it to the AWS Glue Data Catalog. If you import lineage, AWS Glue creates a second managed crawler for lineage.

To set up the same integration with the AWS CLI, see [Integrating with Snowflake Horizon Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs-snowflake.html) and [Integrating with external catalogs](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs.html).

## Prerequisites
<a name="catalog-assets-snowflake-prereqs"></a>

Before you add a Snowflake catalog, complete the following:
+ A Amazon SageMaker AI domain with Studio access, and access to the **Catalogs** page. See [Set up Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/gs-set-up.html).

Complete the following steps in Snowflake:

1. **Account host.** Note your Snowflake account host, for example `myorg-myaccount.snowflakecomputing.com`. To import lineage, use the organization and account name format (`{{orgname}}-{{accountname}}.snowflakecomputing.com`).

1. **Role and warehouse.** Create a dedicated Snowflake role for the integration and grant it `USAGE` on the warehouse that runs queries. Grant the role to the Snowflake user that authorizes the connection.

1. **Privileges.** Depending on your use case, grant the role the privileges it needs on the databases, schemas, tables, and views that you want to bring into Amazon SageMaker AI.

1. **OAuth integration.** Create a custom OAuth security integration with `OAUTH_CLIENT = CUSTOM` and `OAUTH_ISSUE_REFRESH_TOKENS = TRUE`. This requires the `ACCOUNTADMIN` role or a role with the `CREATE INTEGRATION` privilege. To get the client ID and client secret, run `SELECT SYSTEM$SHOW_OAUTH_CLIENT_SECRETS('{{integration-name}}');`.

1. **Access and refresh tokens.** Complete the OAuth authorization code flow as the Snowflake user from step 2, and include the `refresh_token` scope so that Snowflake issues a refresh token. Copy the access token and the refresh token.

1. For **Athena spill bucket**, create an Amazon S3 bucket in your own account for query data processing from Athena.

1. **(Optional) Lineage.** To import lineage, grant the role `IMPORTED PRIVILEGES` on the `SNOWFLAKE` database so that the crawler can read query and access history. For more information, see [Lineage from Snowflake](https://docs.aws.amazon.com/glue/latest/dg/catalog-lineage-snowflake.html).

## Add a Snowflake catalog
<a name="catalog-assets-snowflake-add"></a>

1. Open Amazon SageMaker AI Studio, and in the left navigation pane, choose **Catalogs**.

1. Choose the add (**\+**) button, and then choose **Snowflake**. The **Add Snowflake catalog** page opens.

1. Under **Source connection**, do the following:
   + For **Catalog connection**, choose **Create new connection**. To reuse an AWS Glue connection to Snowflake, choose **Use existing connection**, and then choose the connection.
   + For **Host**, enter your Snowflake account host without `https://`, for example `myorg-myaccount.snowflakecomputing.com`.
   + For **Port**, keep the default, `443`.
   + For **Warehouse**, enter the Snowflake warehouse that runs queries, for example `COMPUTE_WH`.
   + For **Database**, enter the Snowflake database used by Athena for queries.
   + For **Token URL**, enter `https://` followed by your host and `/oauth/token-request`, for example `https://myorg-myaccount.snowflakecomputing.com/oauth/token-request`.
   + For **Athena spill bucket**, enter the Amazon S3 bucket from the prerequisites.
   + For **Secrets Manager secret**, choose **Create new OAuth2 secret**, or choose **Use existing secret** to choose a secret that already holds your OAuth credentials.
   + For **Client ID** and **Client secret**, enter the values from your OAuth integration.
   + For **Access token** and **Refresh token**, enter the tokens from the prerequisites.
   + (Optional) Expand **Optional settings** to set additional connection properties.
   + (Optional) If your Snowflake account is reachable only through a private network, expand **Network configuration** and choose the VPC, subnets, and security groups for the connection.

1. Under **Federated catalog**, do the following:
   + For **Catalog name**, enter a unique name for the catalog in the Data Catalog. Names can contain letters, numbers, underscores, and hyphens, up to 255 characters.
   + (Optional) For **Description**, enter a description of up to 2,048 characters.
   + For **Glue Crawler IAM role**, choose the role that the managed crawler runs as.
   + For **Lake Formation IAM role**, choose the role that Lake Formation uses to vend credentials for your data.
   + For **Import scope**, the sync automatically imports your catalogs, schemas, and tables.
   + For **Automatic sync**, choose **Enabled** to sync on a schedule, and then choose a **Metadata sync schedule**.

1. (Optional) Under **Lineage**, for **Import lineage**, choose **Enabled** to import lineage. For **Lineage sync schedule**, choose **Same as metadata sync** or **Custom schedule**.

1. Choose **Create**. The federated catalog appears on the **Catalogs** page, and the first sync starts. The first sync might take several minutes to finish.

## Find and use Snowflake assets
<a name="catalog-assets-snowflake-find"></a>

Synced assets appear on the **Catalogs** page alongside your Amazon SageMaker AI assets, with their source catalog shown in results and on the detail page. You can do the following:
+ Search and filter by source catalog and metadata.
+ View the columns and tables.
+ Consume an asset from its details page, for example by choosing **Query in notebook**.
+ Add glossary terms and metadata forms.

## Considerations and limitations
<a name="catalog-assets-snowflake-considerations"></a>
+ Federated Snowflake assets are read-only from AWS. You can't write back to Snowflake.
+ Lineage doesn't support the account locator format.
+ For more considerations, see AWS Glue [Considerations and limitations](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs-considerations.html).