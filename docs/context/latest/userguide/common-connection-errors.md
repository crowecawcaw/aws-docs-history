

# Common connection errors

The following errors are common when a connection cannot be created or kept current:
+  `GLUE_CONNECTION_UNAVAILABLE` – The underlying AWS Glue Data Catalog connection is missing or unavailable. Check the connection in the AWS Glue Data Catalog console, and then recreate it.
+  *Missing encryption acknowledgement* – If you connect an Amazon Bedrock Managed Knowledge Base that is encrypted with a customer managed AWS KMS key, you must acknowledge the key when you create the connection. Without this acknowledgement, AWS Context cannot create the connection.
+  *Access denied during sync* – If AWS Context cannot read the source during a sync, the run fails and the Agent Context continues to serve the last successful run. Confirm that the connection’s access role still has permission to read the scoped source.
+  *Connection is ACTIVE but no assets appear in the Agent Context* – For an AWS Glue Data Catalog, Databricks, or Snowflake connection, check that the ingestion role allows `glue:SendMetadata` on the root catalog ARN (`arn:aws:glue:{{region}}:111122223333:catalog`). If it doesn’t, AWS Glue delivers no metadata and reports no error. After you fix the role, delete the connection and create it again so that AWS Glue sends the full catalog.