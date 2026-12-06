

# Amazon RDS zero-ETL integrations

An Amazon RDS zero-ETL integration with Amazon Redshift and Amazon SageMaker AI enables near real-time analytics and machine learning (ML) using data from RDS. It is a fully managed solution for making transactional data available in your analytics destination after it is written to an RDS database. *Extract, transform,* and *load* (ETL) is the process of combining data from multiple sources into a large, central data warehouse.

A zero-ETL integration makes the data in your RDS database available in Amazon Redshift or an Amazon SageMaker AI lakehouse in near real-time. Once that data is in the target data warehouse or data lake, you can power your analytics, ML, and AI workloads using the built-in capabilities, such as machine learning, materialized views, data sharing, federated access to multiple data stores and data lakes, and integrations with Amazon SageMaker AI, Quick, and other AWS services.

To create a zero-ETL integration, you specify an RDS database as the *source*, and a supported data warehouse or lakehouse as the *target*. The integration replicates data from the source database into the target data warehouse or lakehouse.

Each integration monitors the health of the data pipeline and recovers from issues when possible. You can create integrations from multiple RDS databases into a single target data warehouse or lakehouse, enabling you to derive insights across multiple applications.

**Topics**
+ [Supported Regions](#zero-etl.regions)
+ [Getting started with Amazon RDS zero-ETL integrations](zero-etl.setting-up.md)
+ [Amazon RDS zero-ETL integrations with Amazon Redshift](zero-etl.redshift.md)
+ [Amazon RDS zero-ETL integrations with an Amazon SageMaker AI lakehouse](zero-etl.smlh.md)
+ [Limitations for Amazon RDS zero-ETL integrations](zero-etl.reqs-lims.md)
+ [Quotas for Amazon RDS zero-ETL integrations](zero-etl.quotas.md)

## Supported Regions
<a name="zero-etl.regions"></a>

RDS zero-ETL integrations are available in a subset of AWS Regions. For a list of supported Regions, see [Supported Regions and DB engines for Amazon RDS zero-ETL integrations](Concepts.RDS_Fea_Regions_DB-eng.Feature.ZeroETL.md).