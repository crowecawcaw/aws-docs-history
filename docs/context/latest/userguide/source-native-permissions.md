

# Source-native permissions applied at query time

 AWS Context reaches each structured catalog through its own access controls and applies them when it returns context, so a requester receives only the data the source itself would allow:
+  * AWS Glue Data Catalog* – access follows AWS Lake Formation fine-grained access control. AWS Glue Data Catalog pushes catalog metadata into AWS Context with the connection’s ingestion role. At query time, AWS Context reads data with the connection’s data access role, or with the caller’s own credentials if the connection has no data access role. For a request that carries the user’s identity, AWS Lake Formation then evaluates the user’s permissions for real-time SQL queries over the connection’s tables. For a request without one, it evaluates the data access role, or the caller if the connection has no data access role. It doesn’t filter table and column metadata: any caller with access to the Agent Context can see table names, descriptions, and column names.
+  *Snowflake Horizon* – assets remain subject to Snowflake’s native policy enforcement. Table and column metadata is also filtered to what the user can see in Snowflake.
+  *Databricks Unity Catalog* – assets remain subject to Unity Catalog access control. Table and column metadata is also filtered to what the user can see in Unity Catalog.

For how these sources are connected and the access model for each, see [Connecting data sources](connecting-data-sources.md).