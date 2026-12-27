

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# How Amazon Redshift works with AWS Context

Amazon Redshift publishes the structure of your databases to the AWS Glue Data Catalog. AWS Context reads that metadata, together with the business context that you add in AWS Glue, and builds the context graph. When an agent needs data, AWS Context queries Amazon Redshift through an AWS Glue connection.

Amazon Redshift publishes only metadata to the catalog, and AWS Context queries Amazon Redshift when an answer needs data, so the answer reflects the current data.

Three separate controls govern access. AWS Glue permissions decide who can see the published metadata. IAM permissions on the Agent Context decide which agents can search it. The Amazon Redshift privileges of the database user decide which data a query can read, so your row-level security, masking, and column privileges apply. For more information, see [Metadata Discovery](https://docs.aws.amazon.com/redshift/latest/mgmt/metadata-discovery.html) in the *Amazon Redshift Management Guide* and [Amazon Redshift, DynamoDB, Aurora PostgreSQL, and RDS for Oracle](https://docs.aws.amazon.com/context/latest/userguide/aurora-redshift-rds-source.html) in the *AWS Context User Guide*.