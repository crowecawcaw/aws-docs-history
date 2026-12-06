

# Structured ingestion: schema ingested directly, no extraction

Structured sources, such as data catalogs, are ingested directly as database, table, and column nodes. AWS Context reads the source’s schema and represents it in the sub-graph as is, under the names your data teams already use in the catalog. The structure is already in the schema, so no extraction runs. In the curation queue, a change from a structured sync shows **Ingestion** as its origin.

Structured sources include AWS Glue Data Catalog, the AWS databases it can front, and third-party catalogs such as Databricks Unity Catalog and Snowflake Horizon. For the full list of structured sources and how to connect them, see [Connecting data sources](connecting-data-sources.md).