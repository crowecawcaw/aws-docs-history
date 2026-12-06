

# Considerations and limitations

This topic covers the considerations and limitations that apply to all external catalog integrations. It describes what you set up and what you can do with a federated catalog. Internal request routing is out of scope.

## General considerations
<a name="catalog-external-catalogs-considerations-general"></a>

Consider the following when you integrate with an external catalog:
+ Sync is available for Databricks Unity Catalog and Snowflake Horizon Catalog only.
+ Metadata refreshes on a 24-hour interval, which is a `RefreshIntervalMinutes` value of `1440`, or a 7-day interval, which is a value of `10080`. The first crawl runs automatically after the managed crawler is provisioned. The start time of a run isn't guaranteed.
+ A managed crawler retrieves only the objects that the connection credential can access.
+ Managed crawlers don't support encrypted catalogs.

## Engine considerations by source
<a name="catalog-external-catalogs-considerations-by-source"></a>

Each source has its own considerations for the engines that query synced assets. For the considerations that apply to a source, see the following topics:
+ [Integrating with Databricks Unity Catalog](catalog-external-catalogs-databricks.md)
+ [Integrating with Snowflake Horizon Catalog](catalog-external-catalogs-snowflake.md)