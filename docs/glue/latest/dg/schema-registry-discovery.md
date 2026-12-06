

# Discovering AWS Glue Schema Registry assets in AWS Glue Data Catalog

AWS services prepare metadata about your resources so that it is ready for use in AWS Glue Data Catalog. When you enable auto-discovery, that prepared metadata is made available as assets in AWS Glue Data Catalog for your account. Your registries, schemas, and schema versions are made available this way, so they appear in the catalog alongside your tables and databases. Teams across your organization can then find them by name or by the business context you add, such as descriptions, glossary terms, and ownership.

Auto-discovery makes three AWS Glue Schema Registry asset types available: your registries, your schemas, and your schema versions. Each registry, schema, and schema version appears as a separate asset that you can search for and enrich independently.

Metadata is event driven. When an asset is created, updated, or deleted, AWS Glue Schema Registry publishes the change to the catalog. A new schema version appears as a new asset, and the schema refreshes to reflect it. When an asset is deleted, the catalog removes it automatically. Each asset carries a last updated timestamp so you can confirm how current the information is.

For more details on discovering streaming assets, refer to [Discovering assets in AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-auto-discovery.html).