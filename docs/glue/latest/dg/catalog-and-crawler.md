

# Data discovery and cataloging in AWS Glue

The AWS Glue Data Catalog is a central metadata hub for your data across AWS and external catalogs. It records technical metadata, such as the location, schema, and runtime metrics of your data sources, and connects it to business context that you define. Teams and AI agents can use this metadata to find data and understand what it means, where it comes from, and how it's used. AWS analytics services can also use this metadata to query your data and run ETL jobs.

**Key features of the Data Catalog**

**Discover and understand your data**

Cataloging, discovery, and business context  
The Data Catalog can bring metadata from participating AWS services and from external catalogs into a single place, as assets. You can enrich these assets with business context, such as glossary terms, forms, and reference links, and find them with semantic search. The Data Catalog also stores this metadata in read-only system tables that you can query with SQL.  
For more information, see [Discovery and business context](catalog-discovery-business-context.md).

Data lineage  
The Data Catalog automatically captures lineage for jobs in Amazon SageMaker AI and supported versions of Amazon EMR and AWS Glue, recording which datasets each job read and wrote and, where available, which source columns each output column came from. You can trace a table, column, or AI asset backward to its source to troubleshoot, or forward to its downstream consumers to assess the impact of a change.  
For more information, see [Data lineage](catalog-lineage-what-is.md).

Schema management  
The Data Catalog captures and manages the schema of your data sources, including schema inference, evolution, and versioning. You can update schemas and partitions by using AWS Glue ETL jobs.

**Optimize query performance**

Materialized views  
The Data Catalog supports Apache Iceberg materialized views: managed tables that store precomputed SQL query results and refresh automatically as source data changes. You can create them with Apache Spark SQL in AWS Glue 5.1 and later, Amazon EMR 7.12.0 and later, and Amazon Athena. Spark engines in these services can automatically rewrite queries to use materialized views when that's faster. Materialized views are stored as Iceberg tables in Amazon S3 Tables buckets or Amazon S3 general purpose buckets in your account.  
For more information, see [Using materialized views with AWS Glue](materialized-views.md).

Table optimization  
The Data Catalog provides managed compaction for Iceberg tables, which combines small Amazon S3 objects into larger ones to improve read performance for Amazon Athena, Amazon EMR, and AWS Glue ETL jobs. You can turn compaction on or off for individual tables in the AWS Glue console, AWS Lake Formation console, AWS CLI, or AWS API.  
For more information, see [Optimizing Iceberg tables](table-optimizers.md).

Column statistics  
You can compute column-level statistics, such as minimum and maximum values, null and distinct counts, and average length, for tables in Parquet, ORC, JSON, ION, CSV, and XML, without setting up additional data pipelines.  
For more information, see [Optimizing query performance using column statistics](column-statistics.md).

**Trust and protect your data**

Data quality monitoring  
AWS Glue Data Quality can evaluate every table in a catalog or database from a single configuration, including tables that you add later.  
For more information, see [Monitoring data quality in the AWS Glue Data Catalog](catalog-data-quality-monitoring.md).

Security and access control  
AWS Glue integrates with AWS Lake Formation for fine-grained access control of Data Catalog resources, and with AWS Key Management Service (AWS KMS) to encrypt metadata that's stored in the Data Catalog. Business context and semantic search also work on catalogs encrypted with a customer managed key.  
For more information, see [Encrypting your Data Catalog](encrypt-glue-data-catalog.md).

**Integrate with AWS services**

The Data Catalog provides a single metadata layer for AWS analytics services:
+ Amazon Athena – Query data in Amazon S3 with SQL by using table metadata in the Data Catalog.
+ AWS Lake Formation – Define and manage fine-grained access policies, and audit data access.
+ Amazon EMR – Access data sources defined in the Data Catalog for big data processing.
+ Amazon Redshift Spectrum – Query data in Amazon S3 by using table definitions in the Data Catalog.
+ Amazon SageMaker AI – Build, train, and deploy machine learning models.

**Topics**
+ [Populating the AWS Glue Data Catalog](populate-catalog-methods.md)
+ [Populating and managing transactional tables](populate-otf.md)
+ [Discovery and business context](catalog-discovery-business-context.md)
+ [Managing the Data Catalog](manage-catalog.md)
+ [Accessing the Data Catalog](access_catalog.md)
+ [AWS Glue Data Catalog best practices](best-practice-catalog.md)
+ [Monitoring Data Catalog usage metrics in Amazon CloudWatch](data-catalog-cloudwatch-metrics.md)
+ [AWS Glue Schema registry](schema-registry.md)