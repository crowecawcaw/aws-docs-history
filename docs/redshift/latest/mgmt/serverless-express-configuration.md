

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Amazon Redshift Serverless with express configuration

Amazon Redshift Serverless with express configuration makes Redshift available to run SQL on your data in about 2 seconds<sup>1</sup>, with no compute or networking setup. The express configuration is a new experience within Amazon Redshift Serverless, delivered through a service-managed regional endpoint. Other than a one-time activation in each AWS Region, you don't need a setup step before querying your data, and you pay only while your queries run.

The express configuration uses the same Amazon Redshift query engine and the same SQL dialect as Amazon Redshift provisioned clusters and Redshift Serverless workgroups. It queries your data in place, with no data movement. This gives you a single SQL surface over your data.

The surface spans Amazon S3 and Amazon S3 Tables data in open formats such as Apache Iceberg, Parquet, CSV, and JSON that you register in the AWS Glue Data Catalog, and Redshift Managed Storage (RMS) data that you register through Amazon Redshift [federated permissions](https://docs.aws.amazon.com/redshift/latest/dg/federated-permissions.html).

**Note**  
The express configuration is a new, service-managed regional endpoint. It isn't a setting that you apply to an existing Amazon Redshift Serverless or Amazon Redshift provisioned cluster. For a comparison with Amazon Redshift Serverless, see [How the express configuration differs](serverless-express-differences.md).

With the express configuration, there are no VPCs, subnets, IP address ranges, or security groups to configure. There is nothing to patch or scale, and the express configuration runs on the Current track release version. For more information about tracks, see [Tracks for Amazon Redshift provisioned clusters and serverless workgroups](tracks.md). The default endpoint is named `express-default`.

The express configuration supports the following write paths:
+ You can perform [Iceberg writes](https://docs.aws.amazon.com/redshift/latest/dg/iceberg-writes.html) to Apache Iceberg tables in your Amazon S3 data lake.
+ You can perform [data sharing writes](https://docs.aws.amazon.com/redshift/latest/dg/getting-started-datashare-writes.html) to Redshift Managed Storage (RMS). The regional endpoint acts as a data sharing consumer, and your Amazon Redshift provisioned cluster or Redshift Serverless workgroup acts as the producer.

To write to a table in the AWS Glue Data Catalog, use an Apache Iceberg table.

The express configuration fits workloads that need Redshift on demand across warehouse and lake data, available to run SQL right away and with no infrastructure to manage. Common use cases include the following:
+ **AI agents** – An agent runs queries against the regional endpoint on your data across Amazon S3, Amazon S3 Tables, Iceberg, and RMS, with nothing to set up and Redshift available to run SQL right away.
+ **Programmatic workloads** – Applications and automated pipelines, such as those on Lambda, Step Functions, or Apache Airflow, call the Amazon Redshift Data API to run SQL on demand. The endpoint scales with your workload and bills only for the time queries run.
+ **Data lake workloads on Amazon S3 and Amazon S3 Tables** – Point Redshift directly at your Iceberg, Parquet, and Amazon S3 Tables data in the AWS Glue Data Catalog and run SQL transformations that write back to Iceberg, with no data loading and no infrastructure to set up.
+ **Incremental consumers in multi-warehouse architectures** – Teams that want access to their data without managing infrastructure can use the express configuration instead of setting up their own Amazon Redshift provisioned cluster or Redshift Serverless workgroup. An administrator registers Amazon S3 data and Amazon S3 Tables in the AWS Glue Data Catalog, registers RMS data through federated permissions, and sets permissions. The team can then query across them in one SQL statement.

Whichever way you connect, first register the data you want to query. Register Amazon S3 and Amazon S3 Tables data in the AWS Glue Data Catalog, and register RMS data through Amazon Redshift federated permissions. Then set the IAM permissions that grant your users or applications access to that data. For more information, see [Data access and permissions](serverless-express-permissions.md).

<sup>1</sup> Median time from first request to query-ready, measured across 2,727 new express configuration instances in 32 AWS Regions in production, November 2026. Medians ranged from 1.35 to 2.13 seconds by Region.