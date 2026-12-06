

# Aurora zero-ETL integrations

An Aurora zero-ETL integration with Amazon Redshift and Amazon SageMaker AI enables near real-time analytics and machine learning (ML) using data from Aurora. It is a fully managed solution for making transactional data available in your analytics destination after it is written to an Aurora DB cluster. *Extract, transform,* and *load* (ETL) is the process of combining data from multiple sources into a large, central data warehouse. Aurora also offers the Aurora PostgreSQL integration with Amazon S3 Tables (Preview), which replicates to an Amazon S3 Tables table bucket.

A zero-ETL integration makes the data in your Aurora DB cluster available in Amazon Redshift or an Amazon SageMaker AI lakehouse in near real-time. Once that data is in the target data warehouse or data lake, you can power your analytics, ML, and AI workloads using the built-in capabilities, such as machine learning, materialized views, data sharing, federated access to multiple data stores and data lakes, and integrations with Amazon SageMaker AI, Quick, and other AWS services.

To create a zero-ETL integration, you specify an Aurora DB cluster as the *source*, and a supported data warehouse or lakehouse as the *target*. The integration replicates data from the source database into the target data warehouse or lakehouse.

Aurora also offers the Aurora PostgreSQL integration with Amazon S3 Tables (Preview). This integration replicates data from an Aurora PostgreSQL DB cluster to Apache Iceberg tables in an Amazon S3 Tables table bucket. For more information, see [Integration with Amazon S3 Tables (Preview)](s3tables-integration.md).

Each integration monitors the health of the data pipeline and recovers from issues when possible. You can create integrations from multiple Aurora DB clusters into a single target data warehouse, lakehouse, or table bucket, enabling you to derive insights across multiple applications.

<a name="zero-etl.pricing"></a>For information about pricing, see [Amazon Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/), [Amazon Redshift pricing](https://aws.amazon.com/redshift/pricing/), and [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/).

**Topics**
+ [Supported Regions](#zero-etl.regions)
+ [Getting started with Aurora zero-ETL integrations](zero-etl.setting-up.md)
+ [Aurora zero-ETL integrations with Amazon Redshift](zero-etl.redshift.md)
+ [Aurora zero-ETL integrations with an Amazon SageMaker AI lakehouse](zero-etl.smlh.md)
+ [Integration with Amazon S3 Tables (Preview)](s3tables-integration.md)
+ [Limitations for Aurora zero-ETL integrations](zero-etl.reqs-lims.md)
+ [Quotas for Aurora zero-ETL integrations](zero-etl.quotas.md)

## Supported Regions
<a name="zero-etl.regions"></a>

Aurora zero-ETL integrations and the Aurora PostgreSQL integration with Amazon S3 Tables (Preview) are available in a subset of AWS Regions. For the supported Regions and engine versions, see [Supported Regions and Aurora DB engines for zero-ETL integrations](Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL.md).