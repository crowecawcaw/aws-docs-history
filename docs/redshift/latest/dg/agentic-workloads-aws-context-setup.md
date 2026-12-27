

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Set up Amazon Redshift for AWS Context

**Important**  
Before you turn on auto-discovery, review who can read assets in AWS Glue. Anyone who can read assets in AWS Glue sees the published metadata of every cluster, workgroup, and database in the account and Region, even for objects that they can't access in Amazon Redshift.

To make your Amazon Redshift metadata available to AWS Context, turn on auto-discovery in the AWS Glue Data Catalog. Amazon Redshift then publishes the metadata of your clusters and workgroups to the catalog, where AWS Context reads it. For more information, see [Enabling auto-discovery in AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-auto-discovery.html) in the *AWS Glue Developer Guide*.

Auto-discovery covers every cluster and workgroup in the account and Region. To limit what agents see, choose which namespaces, databases, and schemas an AWS Context connection includes.

Publishing is asynchronous: a change typically appears in the AWS Glue Data Catalog within a few minutes, but the time isn't guaranteed. The first publication after you turn on auto-discovery can take longer, depending on the number of objects. Also, a paused cluster or an idle workgroup publishes only after it runs again. For more information about how publishing works and its limitations, see [Considerations and limitations for Metadata Discovery](https://docs.aws.amazon.com/redshift/latest/mgmt/metadata-discovery.html#metadata-discovery-considerations) in the *Amazon Redshift Management Guide*.

## Grant the AWS Context database user access to your schemas
<a name="agentic-workloads-aws-context-setup-grant-the-aws-context-database-user"></a>

With IAM authentication, Amazon Redshift creates a database user the first time AWS Context connects. Amazon Redshift names the database user `IAMR:` followed by the name of the IAM role that connects, and the user starts with only `PUBLIC` privileges. Agents can find your tables, but queries fail until you grant that database user access to the schemas that the Agent Context covers.

By default, AWS Context connects with the caller's own IAM role, so each agent gets its own database user, and you grant access to each of them. If you set a data access role on the connection instead, AWS Context uses that one role for every caller, so all agents share one database user. For more information about the setup steps and the grants, see [Amazon Redshift, DynamoDB, Aurora PostgreSQL, and RDS for Oracle](https://docs.aws.amazon.com/context/latest/userguide/aurora-redshift-rds-source.html) in the *AWS Context User Guide*.

## Use agentic retrieval for Amazon Redshift data
<a name="agentic-workloads-aws-context-setup-use-agentic-retrieval-for-rslong-data"></a>

With agentic retrieval, AWS Context finds the right tables, runs a read-only query on Amazon Redshift, and returns an answer with citations. `ExecuteSql` works only on AWS Glue Data Catalog tables and can't query Amazon Redshift, so leave it out of the agent's IAM permissions or approved tools. For more information, see [Agentic retrieval](https://docs.aws.amazon.com/context/latest/userguide/agentic-retrieval.html) and [Query tables with ExecuteSql](https://docs.aws.amazon.com/context/latest/userguide/query-tables-with-executesql.html) in the *AWS Context User Guide*.

## Add business context to your Amazon Redshift data
<a name="agentic-workloads-aws-context-setup-add-business-context-to-your-rslong"></a>

You can add descriptions, glossary terms, metadata forms, and reference links to your Amazon Redshift assets in AWS Glue. AWS Context brings this business context into every Agent Context that uses the connection, and it stays available to anyone who uses the catalog. You can also upload a data dictionary to AWS Context, which adds definitions to one Agent Context only. For more information, see [Adding business context](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-context.html) in the *AWS Glue Developer Guide* and [Upload data dictionaries](https://docs.aws.amazon.com/context/latest/userguide/upload-data-dictionaries.html) in the *AWS Context User Guide*.

## Update tables in place to keep their descriptions in the AWS Glue Data Catalog
<a name="agentic-workloads-aws-context-setup-update-tables-in-place-to-keep"></a>

Load new data into an existing table, refresh materialized views, and use `CREATE OR REPLACE VIEW` or `ALTER TABLE` to make changes. These operations keep the asset that Amazon Redshift publishes for the object, together with the business context that you attached to it. When you drop and recreate an object, including a view whose columns change, Amazon Redshift publishes a new asset, and the business context of the old asset doesn't carry over. If a job recreates an object, reapply its business context to the new asset in AWS Glue. For more information about how Metadata Discovery publishes assets when objects change, see [Publishing and lifecycle behavior](https://docs.aws.amazon.com/redshift/latest/mgmt/metadata-discovery.html#metadata-discovery-lifecycle) for Metadata Discovery in the *Amazon Redshift Management Guide*.