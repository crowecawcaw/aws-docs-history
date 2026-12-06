

# Sync schedules and manual refresh

How a source re-syncs depends on its type:
+ For third-party catalogs, such as Databricks Unity Catalog and Snowflake, AWS Context re-syncs once a day (`DAILY`), which is the default and the only supported schedule.
+ Connections to AWS Glue Data Catalog and Amazon Bedrock Managed Knowledge Bases are event-driven: AWS Context syncs them as the source changes, and they do not take a schedule.