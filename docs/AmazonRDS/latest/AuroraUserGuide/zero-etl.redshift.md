

# Aurora zero-ETL integrations with Amazon Redshift

The following diagram illustrates a zero-ETL integration with Amazon Redshift:

![A zero-ETL integration.](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/zero-etl-integrations.png)


## Benefits
<a name="zero-etl.redshift.benefits"></a>

Aurora zero-ETL integrations have the following benefits:
+ Help you derive holistic insights from multiple data sources.
+ Eliminate the need to build and maintain complex data pipelines that perform extract, transform, and load (ETL) operations. Zero-ETL integrations remove the challenges that come with building and managing pipelines by provisioning and managing them for you.
+ Reduce operational burden and cost, and let you focus on improving your applications.
+ Let you leverage the target destination's analytics and ML capabilities to derive insights from transactional and other data, to respond effectively to critical, time-sensitive events.

## Key concepts
<a name="zero-etl.redshift.concepts"></a>

As you get started with zero-ETL integrations, consider the following concepts:

**Integration**  
A fully managed data pipeline that automatically replicates transactional data and schemas from an Aurora DB cluster to a data warehouse or catalog.

**Source DB cluster**  
The Aurora DB cluster where data is replicated from. You can specify a DB cluster that uses provisioned DB instances or Aurora serverless DB instances as the source.

**Target**  
The data warehouse or lakehouse where the data is replicated to. There are two types of data warehouse: a [provisioned cluster](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-clusters.html) data warehouse and a [serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-workgroup-namespace.html) data warehouse. A provisioned cluster data warehouse is a collection of computing resources called nodes, which are organized into a group called a *cluster*. A serverless data warehouse is comprised of a workgroup that stores compute resources, and a namespace that houses the database objects and users. Both data warehouses run an analytics engine and contain one or more databases.  
A target lakehouse consists of catalogs, databases, tables, and views. For more information about lakehouse architecture, see [SageMaker Lakehouse components](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/lakehouse-components.html) in the * Amazon SageMaker AI Unified Studio User Guide*.  
Multiple source DB clusters can write to the same target.  
For more information, see [Data warehouse system architecture](https://docs.aws.amazon.com/redshift/latest/dg/c_high_level_system_architecture.html) in the *Amazon Redshift Developer Guide*.

**Topics**
+ [Benefits](#zero-etl.redshift.benefits)
+ [Key concepts](#zero-etl.redshift.concepts)
+ [Creating Aurora zero-ETL integrations with Amazon Redshift](zero-etl.creating.md)
+ [Data filtering for Aurora zero-ETL integrations](zero-etl.filtering.md)
+ [Adding data to a source Aurora DB cluster and querying it](zero-etl.querying.md)
+ [Viewing and monitoring Aurora zero-ETL integrations](zero-etl.describingmonitoring.md)
+ [Modifying Aurora zero-ETL integrations](zero-etl.modifying.md)
+ [Deleting Aurora zero-ETL integrations](zero-etl.deleting.md)
+ [Troubleshooting Aurora zero-ETL integrations](zero-etl.troubleshooting.md)