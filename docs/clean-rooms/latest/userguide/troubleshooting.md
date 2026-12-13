

# Troubleshooting AWS Clean Rooms

If you encounter issues while using AWS Clean Rooms, you can use the AWS MCP Server to automatically diagnose problems, or refer to the common issues listed in the following topics for manual resolution.

## Using AWS MCP Server to troubleshoot AWS Clean Rooms issues
<a name="troubleshoot-mcp-clean-rooms"></a>

You can use the [AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/mcp-server.html) with any MCP-compatible client to automatically diagnose and resolve common AWS Clean Rooms issues. The aws-cleanrooms skill can help with the following:
+ **Permission errors** – Access denied errors when running protected queries, writing results, accessing configured tables, or performing cross-account operations. The skill systematically checks IAM role policies, Amazon S3 bucket policies, KMS key policies, Lake Formation permissions, and cross-account trust configuration.
+ **Missing CloudWatch logs for custom ML model jobs** – CloudWatch logs not appearing for custom model training or inference jobs. The skill checks privacy configuration, ML Configuration setup, role permissions, and log group existence.

To get started, install and configure the AWS MCP Server. For setup instructions, see the [AWS MCP Server Setup](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html) guide.

## Common AWS Clean Rooms issues
<a name="troubleshoot-common-issues"></a>

This section describes some common issues that might arise when using AWS Clean Rooms and how to fix them.

**Topics**
+ [Tables not accessible by the service role](#table-not-accessible)
+ [One of the underlying datasets has an unsupported file format.](#dataset-has-unsupported-file-format)
+ [Query results are not as expected when using Cryptographic Computing for Clean Rooms.](#troubleshoot-query-results-c3r)
+ [Missing partition data in AWS Clean Rooms Spark SQL](#troubleshoot-missing-partition-data)

### Tables not accessible by the service role
<a name="table-not-accessible"></a>
+ Verify that the permissions for the service role are set up as required. For more information, see [Setting up AWS Clean Rooms](setting-up.md). ​ ​ 

### One of the underlying datasets has an unsupported file format.
<a name="dataset-has-unsupported-file-format"></a>
+ Ensure that your dataset is in one of the supported file formats:
  + Parquet 
  + RCFile
  + TextFile
  + SequenceFile
  + RegexSerde
  + OpenCSV
  + AVRO
  + JSON

  For more information, see [Data formats for AWS Clean Rooms](data-formats.md).

### Query results are not as expected when using Cryptographic Computing for Clean Rooms.
<a name="troubleshoot-query-results-c3r"></a>

If you are using Cryptographic Computing for Clean Rooms (C3R), verify that your query uses encrypted columns correctly: 
+ The sealed columns are only used in SELECT clauses.
+ The fingerprint columns are only used in JOIN clauses (and GROUP BY clauses under certain conditions).
+ That you are only JOINing fingerprint columns with the same name if the collaboration settings require it.

For more information, see [Cryptographic Computing for Clean Rooms](crypto-computing.md) and [Column types in Cryptographic Computing for Clean Rooms](crypto-computing-column-types.md).

### Missing partition data in AWS Clean Rooms Spark SQL
<a name="troubleshoot-missing-partition-data"></a>

All partitions in the AWS Glue Data Catalog must also have data in Amazon S3. The engine uses the Spark setting `spark.sql.files.ignoreMissingFiles=False`.

For more information, see [Ignore missing files](https://spark.apache.org/docs/latest/sql-data-sources-generic-options.html#ignore-missing-files) in the Apache Spark documentation.

If you encounter this error, you will get the following error message: `Missing partition data: One of the configured tables is partitioned and one or more of the partitions does not have data`.

Compare your data present in Amazon S3 with the partitions listed in the AWS Glue Data Catalog for the table. Delete partitions that don't have corresponding data in Amazon S3.