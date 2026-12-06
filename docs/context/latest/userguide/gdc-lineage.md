

# Data lineage

 AWS Context receives the data lineage that AWS Glue records, for AWS Glue tables, Amazon SageMaker AI assets, Snowflake, and Databricks. Lineage includes jobs and the datasets that they produce. Agents can use lineage to answer questions about where data comes from.

For Snowflake and Databricks connections, AWS Context turns on lineage synchronization in AWS Glue when it creates the connection. By default, AWS Glue synchronizes lineage once a day. A connection’s `ACTIVE` status doesn’t mean that lineage has arrived.

For more information, see [What is data lineage in the AWS Glue Data Catalog?](https://docs.aws.amazon.com/glue/latest/dg/catalog-lineage-what-is.html) in the * AWS Glue User Guide*.