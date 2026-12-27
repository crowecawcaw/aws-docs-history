

# Limitations for Amazon RDS zero-ETL integrations

The following limitations apply to RDS zero-ETL integrations.

**Topics**
+ [General limitations](#zero-etl.reqs-lims-general)
+ [RDS for MySQL limitations](#zero-etl.reqs-lims-mysql)
+ [RDS for PostgreSQL limitations](#zero-etl.reqs-lims-rds-postgres)
+ [RDS for Oracle limitations](#zero-etl.reqs-lims-oracle)
+ [Amazon Redshift limitations](#zero-etl.reqs-lims-redshift)
+ [Amazon SageMaker AI lakehouse limitations](#zero-etl.reqs-lims-sagemaker-)

## General limitations
<a name="zero-etl.reqs-lims-general"></a>
+ The source database must be in the same Region as the integration target (for example, the Amazon Redshift data warehouse or the lakehouse catalog).
+ You cannot rename a database if it has existing integrations.
+ You cannot create multiple integrations between the same source and target databases.
+ You cannot delete a database that has existing integrations. You must delete all associated integrations first.
+ If you stop the source database, the last few transactions might not be replicated to the target until you resume the database.
+ You can’t delete an integration if the source database is stopped.
+ If your database is the source of a blue/green deployment, the blue and green environments cannot have existing zero-ETL integrations during switchover. You must delete the integration first and switch over, then recreate it.
+ You cannot create an integration for a source database that has another integration being actively created.
+ When you initially create an integration, or when a table is being resynchronized, data seeding from the source to the target can take 20-25 minutes or more depending on the size of the source database. This delay can lead to increased replica lag.
+ Some data types are not supported. For more information, see [Data type differences between RDS and Amazon Redshift databases](zero-etl.querying.md#zero-etl.data-type-mapping).
+ System tables, temporary tables, and views are not replicated to target warehouses.

## RDS for MySQL limitations
<a name="zero-etl.reqs-lims-mysql"></a>
+ Your source database must be running a supported version of RDS for MySQL. For a list of supported versions, see [Supported Regions and DB engines for Amazon RDS zero-ETL integrations](Concepts.RDS_Fea_Regions_DB-eng.Feature.ZeroETL.md).
+ Zero-ETL integrations are not supported on both the primary instance and a read replica instance in the same AWS Region.
+ Zero-ETL integrations rely on MySQL binary logging (binlog) to capture ongoing data changes. Do not use binlog-based data filtering, as it can cause data inconsistencies between the source and target databases.
+ Zero-ETL integrations are supported only for databases configured to use the InnoDB storage engine.
+ Foreign key references with predefined table updates are not supported. Specifically, `ON DELETE` and `ON UPDATE` rules are not supported with `CASCADE`, `SET NULL`, and `SET DEFAULT` actions. Attempting to create or update a table with such references to another table will put the table into a failed state.
+ You cannot create an integration for a source database that uses magnetic storage.

## RDS for PostgreSQL limitations
<a name="zero-etl.reqs-lims-rds-postgres"></a>
+ The source database must be an RDS for PostgreSQL instance running version 15.11\+, 16.7\+, or 17.3\+. Earlier versions are not supported.
+ RDS for PostgreSQL zero-ETL integrations do not support Multi-AZ DB clusters as source databases.
+ You cannot create a zero-ETL integration from an RDS for PostgreSQL read replica instance.
+ PostgreSQL unlogged tables and materialized views are not replicated to Amazon Redshift.
+ Replication of certain PostgreSQL data types, such as [geometry data types](https://www.postgresql.org/docs/current/datatype-geometric.html) and data greater than 64KB, is not supported due to limitations in Amazon Redshift. For more information about data type differences between RDS for PostgreSQL and Amazon Redshift, see [RDS for PostgreSQL](zero-etl.querying.md#zero-etl.data-type-mapping-postgres) in the **Data type differences** section.
+ You cannot perform a [major version upgrade](USER_UpgradeDBInstance.PostgreSQL.md) on the source RDS for PostgreSQL instance while it has an active zero-ETL integration. To upgrade the source instance, you must first delete all existing zero-ETL integrations. After the major version upgrade is complete, you can recreate the zero-ETL integrations.
+ If you perform [declarative partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html#DDL-PARTITIONING-DECLARATIVE) transactions on the source DB instance, all affected tables enter a failed state and are no longer accessible.
+ If `max_slot_wal_keep_size` is set to a finite value on the source RDS for PostgreSQL instance, the logical replication slot used by the integration can be invalidated when WAL retention exceeds that size. An invalidated slot stops replication and the integration cannot recover without recreation. We recommend leaving `max_slot_wal_keep_size` at its PostgreSQL default of `-1` (unlimited), or setting it large enough to accommodate WAL generated during integration bootstrap and transient lag.
+ Foreign key references with predefined table updates are not supported. Specifically, `ON DELETE` and `ON UPDATE` rules are not supported with `CASCADE`, `SET NULL`, and `SET DEFAULT` actions. A table with such a reference enters a failed state and is not replicated to Amazon Redshift.

## RDS for Oracle limitations
<a name="zero-etl.reqs-lims-oracle"></a>
+ The source database must be an RDS for Oracle instance running version 19c Enterprise Edition or Standard Edition 2, July 2019 Release Update or later. Earlier versions are not supported.
+ You cannot create a zero-ETL integration from an RDS for Oracle read replica instance.
+ You cannot rename a [tenant database](Oracle.Concepts.CDBs.md) when there is a zero-ETL integration on that tenant database.
+ A tenant database can have only one zero-ETL integration.
+ RDS for Oracle and Amazon Redshift have some data type differences. For more information, see [RDS for Oracle](zero-etl.querying.md#zero-etl.data-type-mapping-oracle) in the **Data type differences** section.

## Amazon Redshift limitations
<a name="zero-etl.reqs-lims-redshift"></a>

The following limitations apply to zero-ETL integrations with Amazon Redshift.
+ Performing DDL commands (for example `ALTER TABLE`) on a source table can trigger a table resynchronization, making the table unavailable for querying while it is resynchronizing. For more information, see [One or more of my Amazon Redshift tables requires a resync](zero-etl.troubleshooting.md#zero-etl.troubleshooting.resync).

For more Amazon Redshift limitations related to zero-ETL integrations, see [Considerations when using zero-ETL integrations with Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/zero-etl.reqs-lims.html) in the *Amazon Redshift Management Guide*.

## Amazon SageMaker AI lakehouse limitations
<a name="zero-etl.reqs-lims-sagemaker-"></a>

Following is a limitation for Amazon SageMaker AI lakehouse zero-ETL integrations.
+ Catalog names are limited to 19 characters in length.