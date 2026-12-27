

# Bring Databricks Unity Catalog

Bring your Databricks Unity Catalog metadata into AWS Glue Data Catalog as a federated catalog. You can then find and use Unity Catalog tables, volumes, and registered models in Amazon SageMaker AI Studio, next to your Amazon SageMaker AI assets. An administrator creates the connection and the federated catalog in AWS Glue Data Catalog or in Amazon SageMaker AI Studio.

For more information, see the following topics:
+ To create the connection and the federated catalog, see [Bringing your data into the AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs-databricks.html).
+ To find and use Unity Catalog tables in Amazon SageMaker AI Studio from the **Catalogs** page, see [User guide](catalog-assets-user-guide.md)

## How it works
<a name="catalog-assets-unity-catalog-how-it-works"></a>

When you add a Databricks catalog in Studio, Amazon SageMaker AI does the following for you:

1. Creates an AWS Glue connection of type `DATABRICKS` to your workspace. The connection authenticates with OAuth 2.0 (client credentials grant). The client secret is stored in Secrets Manager, and the connection keeps only the secret ARN.

1. Registers the connection with AWS Lake Formation for federation, using the Lake Formation IAM role that you choose.

1. Creates a top-level federated catalog in the AWS Glue Data Catalog. Each catalog in Unity Catalog appears as a child catalog under it.

1. Turns on sync. AWS Glue provisions a managed crawler that runs as the Glue crawler IAM role that you choose. The crawler reads metadata from Unity Catalog and writes it to the AWS Glue Data Catalog. If you import lineage, AWS Glue creates a second managed crawler for lineage.

To set up the same integration with the AWS CLI, see [Integrating with Databricks Unity Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs-databricks.html) and [Integrating with external catalogs](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs.html).

## Prerequisites
<a name="catalog-assets-unity-catalog-prereqs"></a>

Before you add a Databricks catalog, complete the following:
+ A Amazon SageMaker AI domain with Studio access, and access to the **Catalogs** page. See [Set up Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/gs-set-up.html).

Complete the following steps in Databricks:

1. **Workspace.** Have a workspace with Unity Catalog enabled, and note its workspace URL, for example `https://dbc-a1b2345c-d6e7.cloud.databricks.com`.

1. **External data access.** A metastore admin must turn on external data access for the metastore. In the workspace, choose **Catalog**, choose the gear icon, and then choose **Metastore**. On the **Details** tab, turn on **External data access**.

1. **Service principal and OAuth secret.** Create a service principal. Then choose your username, choose **Settings**, **Identity and access**, and next to **Service principals**, choose **Manage**. Choose the service principal, choose the **Secrets** tab, and then choose **Generate secret**. Copy the secret and the client ID. Databricks shows the secret only once.

1. **SQL warehouse.** Grant the service principal `CAN USE` on a SQL warehouse. In the sidebar, choose **SQL Warehouses**, choose the warehouse, and open the **Connection details** tab. The warehouse ID is the last segment of the **HTTP path** (`/sql/1.0/warehouses/{{warehouse-id}}`).

1. **Unity Catalog privileges.** Depending on your use case, grant the service principal the Unity Catalog privileges it needs on the catalogs, schemas, tables, volumes, and models that you want to bring into Amazon SageMaker AI.

1. **(Optional) Lineage.** If you import lineage, add the service principal to the account-level `databricks_pii_access` group, and grant it `USE CATALOG` on the `system` catalog and `SELECT` on `system.access.table_lineage`, `system.access.column_lineage`, `system.query.history`, and `system.information_schema.columns`. For more information, see [Lineage from Databricks Unity Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-lineage-databricks.html).

## Add a Databricks catalog
<a name="catalog-assets-unity-catalog-add"></a>

1. Open Amazon SageMaker AI Studio, and in the left navigation pane, choose **Catalogs**.

1. Choose the add (**\+**) button, and then choose **Databricks**. The **Add Databricks catalog** page opens.

1. Under **Source connection**, do the following:
   + For **Catalog connection**, choose **Create new connection**. To reuse an AWS Glue connection to Databricks, choose **Use existing connection**, and then choose the connection.
   + For **Workspace URL**, enter the URL that you use to sign in to your Databricks workspace.
   + For **SQL warehouse ID**, enter the ID of the SQL warehouse from the prerequisites.
   + For **Token URL**, enter your workspace URL followed by `/oidc/v1/token`, for example `https://dbc-a1b2345c-d6e7.cloud.databricks.com/oidc/v1/token`.
   + For **Secrets Manager secret**, choose **Create new secret**, or choose **Use existing secret** to choose a secret that already holds the client secret. See [What is Secrets Manager?](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
   + For **Client ID**, enter the client ID (application ID) of the service principal.
   + For **Client secret**, enter the OAuth secret of the service principal.
   + (Optional) Expand **Optional settings** to set additional connection properties.
   + (Optional) If your workspace is reachable only through a private network, expand **Network configuration** and choose the VPC, subnets, and security groups for the connection.

1. Under **Federated catalog**, do the following:
   + For **Catalog name**, enter a unique name for the catalog in the Data Catalog. Names can contain letters, numbers, underscores, and hyphens, up to 255 characters.
   + (Optional) For **Description**, enter a description of up to 2,048 characters.
   + For **Glue Crawler IAM role**, choose the role that the managed crawler runs as.
   + For **Lake Formation IAM role**, choose the role that Lake Formation uses to vend credentials for your data.
   + For **Import scope**, the sync automatically imports your catalogs, schemas, tables, volumes, and models.
   + For **Automatic sync**, choose **Enabled** to sync on a schedule, and then choose a **Metadata sync schedule**.

1. (Optional) Under **Lineage**, for **Import lineage**, choose **Enabled** to import table and column lineage. For **Lineage sync schedule**, choose **Same as metadata sync** or **Custom schedule**.

1. Choose **Create**. The federated catalog appears on the **Catalogs** page, and the first sync starts. The first sync might take several minutes to finish.

## Find and use Databricks assets
<a name="catalog-assets-unity-catalog-find"></a>

Synced assets appear on the **Catalogs** page alongside your Amazon SageMaker AI assets, with their source catalog shown in results and on the detail page. You can do the following:
+ Search and filter by source catalog and metadata.
+ View table columns, file inventory of a volume, and the versions of a model.
+ Consume an asset from its details page, for example by choosing **Query in notebook**.
+ Add glossary terms and metadata forms.

## Considerations and limitations
<a name="catalog-assets-unity-catalog-considerations"></a>
+ Federated Databricks catalog assets are read-only from AWS. You can't write back to Databricks.
+ For more considerations, see AWS Glue [Considerations and limitations](https://docs.aws.amazon.com/glue/latest/dg/catalog-external-catalogs-considerations.html).