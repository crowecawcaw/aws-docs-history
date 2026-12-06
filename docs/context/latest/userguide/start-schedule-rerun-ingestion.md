

# Start, schedule, and re-run ingestion

Ingestion starts when you add a mapping to an Agent Context. After that, how AWS Context keeps the sub-graph current depends on the source type:
+  *Third-party catalogs* (Databricks and Snowflake connections) re-sync on the connection’s sync schedule, hourly or daily, which you set when you create or edit the connection. The default is daily. See [Sync schedules and manual refresh](sync-schedules.md).
+  * AWS Glue Data Catalog and Amazon Bedrock knowledge base connections* sync as the source changes. They take no schedule.

There is no action that starts an ingestion run on demand. To apply a change to a mapping’s filters or ontologies, edit the mapping (see [Edit and remove a mapping](edit-and-remove-a-mapping.md)); AWS Context then ingests it again with the new configuration.