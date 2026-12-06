

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# How the express configuration differs

Amazon Redshift Serverless with express configuration is a different experience within Amazon Redshift Serverless. It is a service-managed regional endpoint that you submit queries against directly, with no infrastructure to set up. Amazon Redshift Serverless instead organizes compute and data using workgroups and namespaces. The default endpoint is named `express-default`.

The following tables compare the two along the dimensions that most often guide your choice.


**Setup and capacity**  

| Dimension | Amazon Redshift Serverless | Amazon Redshift Serverless with express configuration | 
| --- | --- | --- | 
| Setup and first query | You create a workgroup and namespace, including compute capacity and networking, before your first query. | No setup. Redshift becomes available to run SQL in about 2 seconds<sup>1</sup> through the regional endpoint, with nothing to provision. | 
| Unit of access | Workgroups and namespaces that you create and manage. | A single regional endpoint. The default endpoint is named `express-default`. | 
| Startup and idle | Scales capacity in seconds and pauses when idle. You pay only while it runs. | Becomes available in about 2 seconds<sup>1</sup>. You pay only while queries run. | 
| Base capacity | A configurable base capacity in Redshift Processing Units (RPUs). The default is 128 RPUs, and you can adjust it. For the allowed values, see [Compute capacity for Amazon Redshift Serverless](serverless-capacity.md). | A fixed base of 64 RPUs that the service sets and manages. You don't configure base capacity. You can optionally set a maximum capacity from 64 to 1024 RPUs, in multiples of 8, with the `UpdateExpressConfiguration` API operation. If you don't set one, capacity scales up to 512 RPUs. For more information, see [Capacity and billing](serverless-express-capacity-billing.md). | 


**Data access and querying**  

| Dimension | Amazon Redshift Serverless | Amazon Redshift Serverless with express configuration | 
| --- | --- | --- | 
| Data access | Redshift Managed Storage (RMS) plus data lake and other sources. | Amazon S3 and Amazon S3 Tables data registered in the AWS Glue Data Catalog, and RMS registered through Amazon Redshift [federated permissions](https://docs.aws.amazon.com/redshift/latest/dg/federated-permissions.html), read in place with no data movement. | 
| Querying Apache Iceberg and S3 Tables | Supported. | Supported. | 
| Data sharing as a consumer | Supported. | Supported through Amazon Redshift federated permissions only. The regional endpoint queries data registered through federated permissions as a data sharing consumer. | 
| Writes | RMS read and write, [data sharing writes](https://docs.aws.amazon.com/redshift/latest/dg/getting-started-datashare-writes.html), and [Iceberg writes](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-writes.html). | [Iceberg writes](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-writes.html) and [data sharing writes](https://docs.aws.amazon.com/redshift/latest/dg/getting-started-datashare-writes.html). | 
| COPY and streaming ingestion | Supported. | The express configuration supports COPY into temporary tables and UNLOAD to Amazon S3 with `IAM_ROLE 'SESSION'`, which uses your IAM identity. `IAM_ROLE default` and IAM role ARNs aren't supported. The session credentials aren't refreshed during a session, so if a long-running session loses access to Amazon S3, reconnect. Use Amazon Redshift Serverless or an Amazon Redshift provisioned cluster for COPY into persistent tables and for streaming ingestion. | 
| Federated queries to operational databases | Supported. | Use Amazon Redshift Serverless or an Amazon Redshift provisioned cluster for federated queries to operational databases. | 
| Temporary tables | Supported. | Supported. | 
| Stored procedures, materialized views, and UDFs | Supported. | You can create materialized views on the producer through data sharing writes, with the regional endpoint as the consumer. You can't create stored procedures or UDFs from the express configuration. | 
| Snapshots and recovery points | Supported. | Your data stays in Amazon S3, Amazon S3 Tables, and producer RMS via data sharing, so there is nothing on the endpoint to snapshot. | 


**Connectivity and security**  

| Dimension | Amazon Redshift Serverless | Amazon Redshift Serverless with express configuration | 
| --- | --- | --- | 
| Enhanced VPC Routing (EVR) | Supported. | Use Amazon Redshift Serverless for workloads that require EVR. | 
| Connection methods | query editor v2, the Data API, Amazon SageMaker Unified Studio, AWS Quick, the JDBC, ODBC, and Python drivers, and the [Redshift extension for DuckDB](duckdb-redshift-attaching.md). | query editor v2, the Data API, Amazon SageMaker Unified Studio, AWS Quick, the JDBC, ODBC, and Python drivers, and the [Redshift extension for DuckDB](duckdb-redshift-attaching.md). | 
| Authentication | Database user name and password, IAM, and SAML or OIDC federation that resolves to an IAM role. | IAM, and SAML or OIDC federation that resolves to an IAM role. | 
| Private connectivity | AWS PrivateLink. | AWS PrivateLink to the regional endpoint. | 
| Encryption | Encrypted with an AWS owned key by default. You can choose a customer managed key instead. | Always encrypted with an AWS owned key. You can't choose a customer managed key. | 
| Monitoring and audit logging | SYS monitoring views, system table integration with Amazon S3 Tables, Amazon CloudWatch metrics, and audit logs to CloudWatch. | SYS monitoring views, system table integration with Amazon S3 Tables, Amazon CloudWatch metrics, and audit logs to CloudWatch. To identify queries and users in the SYS monitoring views, use the `query_uuid` and `external_user_id` columns. | 


**Billing and management**  

| Dimension | Amazon Redshift Serverless | Amazon Redshift Serverless with express configuration | 
| --- | --- | --- | 
| Billing | Per-RPU-second with a 60-second minimum. | Per-RPU-second with a 60-second minimum. | 
| [Free tier](https://aws.amazon.com/redshift/free-trial/) | Supported. | Supported. | 
| [Reservations](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing-reserved.html) | Supported. | Supported. | 
| Tagging | Supported. | Supported. | 

Use the following guidance to choose between the express configuration and Amazon Redshift Serverless:
+ Choose the express configuration when you want Redshift available to run SQL right away with nothing to provision, you query data in Amazon S3, Amazon S3 Tables, and RMS, and you write only through Iceberg writes or data sharing writes. This configuration fits AI agent, programmatic, data lake, and incremental-consumer workloads. For more information, see [Data access and permissions](serverless-express-permissions.md).
+ Choose Amazon Redshift Serverless or an Amazon Redshift provisioned cluster when you need persistent Redshift storage, snapshots, COPY into persistent tables, streaming ingestion, federated queries to operational databases, Enhanced VPC Routing, or a configurable base capacity. Both can read the same data registered in the AWS Glue Data Catalog. For more information, see [Amazon Redshift Serverless](working-with-serverless.md). For more information about capacity and billing details of the express configuration, see [Capacity and billing](serverless-express-capacity-billing.md).

<sup>1</sup> Median time from first request to query-ready, measured across 2,727 new express configuration instances in 32 AWS Regions in production, November 2026. Medians ranged from 1.35 to 2.13 seconds by Region.