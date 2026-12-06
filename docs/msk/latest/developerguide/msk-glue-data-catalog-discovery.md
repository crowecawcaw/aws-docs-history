

# Discover resources in Glue Data Catalog

AWS services prepare metadata about your resources so that it is ready for use in the Glue Data Catalog. When you turn on auto-discovery, that prepared metadata is made available as assets in the Glue Data Catalog for your account. Your Amazon MSK resources are made available this way, so they appear in the catalog alongside your tables and databases. Teams across your organization can then find them by name or by the business context you add, such as descriptions, glossary terms, and ownership.

Auto-discovery makes two Amazon MSK asset types available: your Amazon MSK clusters and the Amazon MSK topics within them. Each cluster and each topic appears as a separate asset that you can search for and enrich independently.

Metadata is event driven. When an asset is created, updated, or deleted, Amazon MSK publishes the change to the catalog. When an asset is deleted, the catalog removes it automatically. Each asset carries a last updated timestamp so you can confirm how current the information is.

For more details on discovering streaming assets, see [Discovering assets in AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-auto-discovery.html).