

# Reference links

A reference link captures retrieval patterns and operational knowledge that your data teams want agents to reuse. In AWS Glue Data Catalog, you relate a reference link to a table with an `amazon::RelatedTo` metadata form on the table that names the reference link. AWS Context ingests each reference link and records which tables it applies to. A target in the form that isn’t a reference link, such as an ARN, is ignored.

For more information, see [Skill assets for AI agents](https://docs.aws.amazon.com/glue/latest/dg/catalog-skill-assets.html) in the * AWS Glue User Guide*.