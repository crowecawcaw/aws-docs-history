

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Get started with Amazon Redshift Serverless with express configuration

The fastest way to run your first query in Amazon Redshift is Amazon Redshift Serverless with express configuration. With express configuration, you can run SQL in about 2 seconds<sup>1</sup> on data registered in the AWS Glue Data Catalog, with no compute or networking setup.

You run queries directly against a service-managed regional endpoint, over the data that you register in the AWS Glue Data Catalog. There are no VPCs, subnets, security groups, workgroups, or namespaces to create first.

Use this topic to run a first query right away. For a complete description of the express configuration, see [Amazon Redshift Serverless with express configuration](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-express-configuration.html) in the *Amazon Redshift Management Guide*. This description includes activation, data access and permissions, private connectivity, and billing. To get started with Amazon Redshift Serverless data warehouses instead, see [Get started with Amazon Redshift Serverless data warehouses](new-user-serverless.md). To get started with Amazon Redshift provisioned data warehouses, see [Get started with Amazon Redshift provisioned data warehouses](new-user.md).

<sup>1</sup> Median time from first request to query-ready, measured across 2,727 new express configuration instances in 32 AWS Regions in production, November 2026. Medians ranged from 1.35 to 2.13 seconds by Region.