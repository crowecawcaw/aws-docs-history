

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Run your first query with the express configuration

This procedure opens the Amazon Redshift query editor v2 from the console and runs a query against the regional endpoint. It takes about 5 minutes. Before you start, make sure that the data you want to query is registered. Register Amazon S3 and Amazon S3 Tables data in the AWS Glue Data Catalog, and register Redshift Managed Storage (RMS) data through Amazon Redshift [federated permissions](https://docs.aws.amazon.com/redshift/latest/dg/federated-permissions.html).

**To run your first query with the express configuration**

1. Open the [Amazon Redshift Serverless console](https://console.aws.amazon.com/redshiftv2/home?#serverless-dashboard).

1. In the **Serverless with express configuration** view, choose **Query your data now**. The query editor v2 opens with the express configuration selected, shown as **Redshift Serverless (SQL)**.

1. Under **Redshift Serverless (SQL)** in the tree, expand the Redshift Catalog, S3 Tables Catalog, or AWS Glue Catalog to find the data you registered.

1. In the query editor, run a query that references your data with three-part names. In the following example, replace the database and table names with your own:

   ```sql
   SELECT * FROM "awsdatacatalog"."mydatabase"."mytable";
   ```

When you finish, there's nothing to clean up. This tutorial doesn't create any resources, and the express configuration doesn't charge you while it's idle. The data that you registered stays where it is.

Amazon Redshift Serverless with express configuration makes Redshift available to run SQL in about 2 seconds<sup>1</sup>. Besides the query editor v2 used here, you can run queries on the express configuration from Amazon SageMaker Unified Studio, AWS Quick, and the Amazon Redshift Data API. You can also connect with the Amazon Redshift [JDBC](https://docs.aws.amazon.com/redshift/latest/mgmt/jdbc20-install.html), [ODBC](https://docs.aws.amazon.com/redshift/latest/mgmt/odbc20-install.html), and [Python](https://docs.aws.amazon.com/redshift/latest/mgmt/python-redshift-driver.html) drivers. You can also attach to the express configuration with the [Redshift extension for DuckDB](https://docs.aws.amazon.com/redshift/latest/mgmt/duckdb-redshift-attaching.html).

You pay for the compute that your queries use. For pricing, see [Capacity and billing for express configuration](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-express-capacity-billing.html) in the *Amazon Redshift Management Guide*.

For more information about running queries, see [Running queries](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-express-connecting.html) in the *Amazon Redshift Management Guide*. To set the IAM permissions that control who can query the regional endpoint and which data they can read, see [Data access and permissions](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-express-permissions.html) in the *Amazon Redshift Management Guide*.

<sup>1</sup> Median time from first request to query-ready, measured across 2,727 new express configuration instances in 32 AWS Regions in production, November 2026. Medians ranged from 1.35 to 2.13 seconds by Region.