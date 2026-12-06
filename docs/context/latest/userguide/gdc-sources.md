

# Business context from AWS Glue Data Catalog

In addition to databases, tables, and columns, an AWS Glue Data Catalog connection brings business context from AWS Glue into an Agent Context, such as business glossaries, metadata forms, data lineage, and reference links. Agents use this context to understand what your data means and where it comes from.

For more information about business context in AWS Glue, see [Adding business context](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-context.html) in the * AWS Glue User Guide*.

Business context arrives through the same AWS Glue Data Catalog connection as your tables. You don’t create a separate connection for it. The prerequisites are the same as for [AWS Glue tables and S3 tables](glue-data-catalog-source.md): turn on auto-discovery in AWS Glue, and give the connection an ingestion role that allows `glue:SendMetadata` on your Data Catalog. For the ingestion role policy, see [Ingestion role](glue-data-catalog-source.md#glue-ingestion-role-permissions).

**Topics**
+ [Business glossaries](gdc-glossaries.md)
+ [Metadata forms](gdc-metadata-forms.md)
+ [Data lineage](gdc-lineage.md)
+ [Reference links](gdc-reference-links.md)