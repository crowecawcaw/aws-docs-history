

# Limitations for Aurora zero-ETL integrations

The following limitations apply to Aurora zero-ETL integrations.

**Topics**
+ [General limitations](#zero-etl.reqs-lims-general)
+ [Aurora MySQL limitations](#zero-etl.reqs-lims-mysql)
+ [Aurora PostgreSQL limitations](#zero-etl.reqs-lims-apg)
+ [Amazon Redshift limitations](#zero-etl.reqs-lims-redshift)
+ [Amazon SageMaker AI lakehouse limitations](#zero-etl.reqs-lims-sagemaker-)
+ [Limitations for integrations with Amazon S3 Tables](#s3tables-integration.limitations)

## General limitations
<a name="zero-etl.reqs-lims-general"></a>
+ The source DB cluster must be in the same Region as the integration target (for example, the Amazon Redshift data warehouse, the lakehouse catalog, or the Amazon S3 Tables table bucket).
+ You cannot rename a DB cluster or any of its instances if it has existing integrations.
+ You cannot create multiple integrations between the same source and target databases.
+ You cannot delete a DB cluster that has existing integrations. You must delete all associated integrations first.
+ If you stop the source DB cluster, the last few transactions might not be replicated to the target until you resume the cluster.
+ If your cluster is the source of a blue/green deployment, the blue and green environments cannot have existing zero-ETL integrations during switchover. You must delete the integration first and switch over, then recreate it.
+ A DB cluster must contain at least one DB instance in order to be the source of an integration.
+ You cannot create an integration for a source DB cluster that is a cross-account clone, such as those shared using AWS Resource Access Manager (AWS RAM).
+ If your source cluster is the primary DB cluster in an Aurora global database and it fails over to one of its secondary clusters, the integration becomes inactive. You must delete and recreate the integration.
+ You cannot create an integration for a source database that has another integration being actively created.
+ When you initially create an integration, or when a table is being resynchronized, data seeding from the source to the target can take 20-25 minutes or more depending on the size of the source database. This delay can lead to increased replica lag.
+ Some data types are not supported. For more information, see [Data type differences between Aurora and Amazon Redshift databases](zero-etl.querying.md#zero-etl.data-type-mapping). For integrations with Amazon S3 Tables, see [Data type mapping for integrations with Amazon S3 Tables](s3tables-integration.data-type-mapping.md).
+ System tables, temporary tables, and views are not replicated to target warehouses.

## Aurora MySQL limitations
<a name="zero-etl.reqs-lims-mysql"></a>
+ Your source DB cluster must be running a supported version of Aurora MySQL. For a list of supported versions, see [Supported Regions and Aurora DB engines for zero-ETL integrations](Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL.md).
+ Zero-ETL integrations rely on MySQL binary logging (binlog) to capture ongoing data changes. Do not use binlog-based data filtering, as it can cause data inconsistencies between the source and target databases.
+ Zero-ETL integrations are supported only for databases configured to use the InnoDB storage engine.
+ Foreign key references with predefined table updates are not supported. Specifically, `ON DELETE` and `ON UPDATE` rules are not supported with `CASCADE`, `SET NULL`, and `SET DEFAULT` actions. Attempting to create or update a table with such references to another table will put the table into a failed state.
+ [XA transactions](https://dev.mysql.com/doc/refman/8.0/en/xa.html) performed on the source DB cluster cause the integration to enter a state of `Syncing`.

## Aurora PostgreSQL limitations
<a name="zero-etl.reqs-lims-apg"></a>
+ Your source DB cluster must be running a supported version of Aurora PostgreSQL. For a list of supported versions, see [Supported Regions and Aurora DB engines for zero-ETL integrations](Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL.md).
+ If you select an Aurora PostgreSQL source DB cluster, you must specify at least one data filter pattern. At minimum, the pattern must include a single database (`{{database-name}}.*.*`) for replication to the target warehouse. For more information, see [Data filtering for Aurora zero-ETL integrations](zero-etl.filtering.md).
+ All databases created within the source Aurora PostgreSQL DB cluster must use UTF-8 encoding.
+ For integrations with Amazon Redshift or Amazon SageMaker AI lakehouse, when you use declarative partitioning, the table partitions are replicated, but the partitioned table itself is not.
+ [Two-phase transactions](https://www.postgresql.org/docs/current/two-phase.html) are not supported.
+ If you delete all DB instances from a DB cluster that is the source of an integration and then re-add a DB instance, replication breaks between the source and the target clusters.
+ The source DB cluster cannot use Aurora Limitless Database.
+ Primary keys are required on all tables present in the data filter. Any tables without a primary key will be put into the failed state.

## Amazon Redshift limitations
<a name="zero-etl.reqs-lims-redshift"></a>

The following limitations apply to zero-ETL integrations with Amazon Redshift.
+ Performing DDL commands (for example `ALTER TABLE`) on a source table can trigger a table resynchronization, making the table unavailable for querying while it is resynchronizing. For more information, see [One or more of my Amazon Redshift tables requires a resync](zero-etl.troubleshooting.md#zero-etl.troubleshooting.resync).

For more Amazon Redshift limitations related to zero-ETL integrations, see [Considerations when using zero-ETL integrations with Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/zero-etl.reqs-lims.html) in the *Amazon Redshift Management Guide*.

## Amazon SageMaker AI lakehouse limitations
<a name="zero-etl.reqs-lims-sagemaker-"></a>

Following is a limitation for Amazon SageMaker AI lakehouse zero-ETL integrations.
+ Catalog names are limited to 19 characters in length.

## Limitations for integrations with Amazon S3 Tables
<a name="s3tables-integration.limitations"></a>

**Important**  
This is preview documentation for the Aurora PostgreSQL integration with Amazon S3 Tables. Before using this capability, review the Betas and Previews terms in the [AWS Service Terms](https://aws.amazon.com/service-terms/).

The following limitations and quotas apply to the Aurora PostgreSQL integration with Amazon S3 Tables.

**Topics**
+ [General limitations](#s3tables-integration.limitations.general)
+ [Aurora PostgreSQL table limitations](#s3tables-integration.limitations.tables)
+ [Aurora operations that affect an integration](#s3tables-integration.limitations.operations)
+ [Amazon S3 Tables limitations](#s3tables-integration.limitations.s3tables)
+ [Supported Regions and engine versions](#s3tables-integration.limitations.regions)

### General limitations
<a name="s3tables-integration.limitations.general"></a>
+ An integration replicates one Aurora DB cluster to one Amazon S3 Tables table bucket.
+ The source must be an Aurora DB cluster running a supported engine version. For supported AWS Regions and engine versions, see [Aurora PostgreSQL zero-ETL integrations](Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL.md#Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL-Postgres).
+ Aurora Limitless Database is not supported.
+ You can choose the data to replicate at the database, schema, table, and column level, but not at the row level. For more information, see [Data rules for integrations with Amazon S3 Tables](s3tables-integration.data-rules.md).
+ Some of the general limitations of zero-ETL integrations also apply to the integration with Amazon S3 Tables, such as the same-Region requirement. For more information, see [General limitations](#zero-etl.reqs-lims-general).
+ The integration writes updates and deletes to Amazon S3 Tables as Apache Iceberg v2 equality delete files. Some query engines cannot read tables that contain equality delete files. AWS analytics services such as Amazon Athena, Amazon EMR, and Amazon Redshift support equality deletes. Before you query replicated tables from another engine, check that engine's documentation to confirm that it supports Iceberg v2 equality deletes.
+ Some DDL changes on a source table, such as an incompatible column type change or adding a column with a default value, trigger an automatic resync of that table. During the resync, the existing data in the target table stays available to query but is not updated until the resync completes. For the changes that cause a resync, see [Schema changes for integrations with Amazon S3 Tables](s3tables-integration.schema-changes.md). For more information, see [Resyncing integrations with Amazon S3 Tables](s3tables-integration.resyncing.md).

### Aurora PostgreSQL table limitations
<a name="s3tables-integration.limitations.tables"></a>
+ A source table must have a primary key to replicate. The leading column of the primary key (the first column in the `PRIMARY KEY` definition) cannot be `REAL`, `DOUBLE PRECISION`, or `BOOLEAN`. No primary key column can be `BIT VARYING`, an unlimited `BIT`, an array of a type that cannot be a key, or a column that a data rule excludes. For the array types that cannot be a primary key, see [Text, binary, JSON, and array types](s3tables-integration.data-type-mapping.md#s3tables-integration.data-type-mapping.text-binary-json-array).
+ A table without a primary key enters the `FAILED` state with the reason `SOURCE_TABLE_MISSING_PRIMARY_KEY`. If a data rule excludes a primary key column, the reason is `SOURCE_PK_FILTERED`. For what to do about each reason, see [Per-table status](s3tables-integration.monitoring.md#s3tables-integration.monitoring.per-table-status).
+ Partitioned tables are not replicated. A partitioned table enters the `FAILED` state with the reason `SOURCE_UNSUPPORTED_TABLE_TYPE`.
+ Unlogged tables are not replicated. An unlogged table enters the `FAILED` state with the reason `SOURCE_UNSUPPORTED_TABLE_TYPE`.
+ If a table has a column of an unsupported data type, the table is not replicated and enters the `FAILED` state. To avoid this, use a data rule to exclude the unsupported column. For more information, see [Data type mapping for integrations with Amazon S3 Tables](s3tables-integration.data-type-mapping.md).
+ Table and column names must follow the naming rules in [Data organization for integrations with Amazon S3 Tables](s3tables-integration.data-organization.md).

### Aurora operations that affect an integration
<a name="s3tables-integration.limitations.operations"></a>

After any of the following operations, the integration cannot continue replicating, or the new or restored DB cluster has no integration. Each item says what to do.
+ **Major version upgrade:** An integration does not continue after a major version upgrade of the source DB cluster. Delete the integration before you upgrade, and create a new integration after the upgrade completes.
+ **Restored, cloned, or copied DB clusters:** A DB cluster that you create by snapshot restore, point-in-time restore, cloning, or from a copied snapshot does not inherit the integration. To replicate its data, create a new integration.

### Amazon S3 Tables limitations
<a name="s3tables-integration.limitations.s3tables"></a>
+ Amazon S3 Tables does not support renaming a namespace. When a source change requires a different namespace name, the integration creates a new namespace and leaves the existing one in place.
+ Amazon S3 Tables supports up to 100,000 tables per table bucket. Other Amazon S3 Tables quotas, such as the number of namespaces in a table bucket, also limit what an integration can create. The integration creates one namespace for each source database and one table for each source table. For the quotas, see [S3 Tables quotas](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-regions-quotas.html#s3-tables-quotas) in the *Amazon Simple Storage Service User Guide*.

### Supported Regions and engine versions
<a name="s3tables-integration.limitations.regions"></a>

The integration with Amazon S3 Tables is available in a subset of AWS Regions and Aurora PostgreSQL engine versions. For the current list, see [Aurora PostgreSQL zero-ETL integrations](Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL.md#Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL-Postgres).