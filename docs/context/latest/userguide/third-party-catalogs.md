

# Third-party catalogs

 AWS Context supports Databricks Unity Catalog and Snowflake as third-party sources. AWS Context connects to them through AWS Glue connections that you create. For these sources, AWS Context receives catalogs (in Snowflake, databases), schemas, tables and views, and their columns. In agentic retrieval, AWS Context can also query the tables. The query runs in the source through the AWS Glue connection. This section has one topic for each source: [Databricks Unity Catalog](databricks-unity-catalog.md) and [Snowflake](snowflake-horizon.md).

In the AWS Context console, the Agent Context’s **Graph explorer view** hides nodes from Databricks and Snowflake. Search and queries return Databricks and Snowflake data, subject to each user’s access in Databricks or Snowflake.

**Topics**
+ [Databricks Unity Catalog](databricks-unity-catalog.md)
+ [Snowflake](snowflake-horizon.md)