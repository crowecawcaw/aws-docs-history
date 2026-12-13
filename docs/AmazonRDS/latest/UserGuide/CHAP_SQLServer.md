

# Amazon RDS for Microsoft SQL Server

Amazon RDS supports several versions and editions of Microsoft SQL Server. The following table shows the most recent supported minor version of each major version. For the full list of supported versions, editions, and RDS engine versions, see [Microsoft SQL Server versions on Amazon RDS](SQLServer.Concepts.General.VersionSupport.md).




| Major version | Service Pack / GDR | Cumulative Update | Minor version | Knowledge Base Article | Release Date | 
| --- | --- | --- | --- | --- | --- | 
| SQL Server 2025 | Not applicable | CU10 | 17.0.5035.5 | [KB5125471](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/cumulative-update/kb5125471-cu10) | October 22, 2026 | 
| SQL Server 2022 | GDR | CU27 GDR | 16.0.4305.5 | [KB5126934](https://support.microsoft.com/en-us/servicing/sql/sql-server-2022/cumulative-update/kb5126934-cu27-gdr-october-2026) | October 13, 2026 | 
| SQL Server 2019 | GDR | CU32 GDR | 15.0.4500.2 | [KB5128494](https://support.microsoft.com/en-us/servicing/sql/sql-server-2019/cumulative-update/kb5128494-cu32-gdr-october-2026) | October 13, 2026 | 
| SQL Server 2017 | GDR | CU31 GDR | 14.0.3560.2 | [KB5128496](https://support.microsoft.com/en-us/servicing/sql/sql-server-2017/cumulative-update/kb5128496-cu31-gdr-october-2026) | October 13, 2026 | 
| SQL Server 2016 | SP3 GDR | Not applicable | 13.0.6500.1 | [KB5102340](https://support.microsoft.com/en-us/servicing/sql/sql-server-2016/general-distribution-release/kb5102340-july) | July 14, 2026 | 

For information about licensing for SQL Server, see [Licensing Microsoft SQL Server on Amazon RDS](SQLServer.Concepts.General.Licensing.md). For information about SQL Server builds, see this Microsoft support article about [Where to find information about the latest SQL Server builds](https://support.microsoft.com/en-us/topic/kb957826-where-to-find-information-about-the-latest-sql-server-builds-43994ba5-9aed-2323-ea7c-d29fe9c4fbe8).

With Amazon RDS, you can create DB instances and DB snapshots, point-in-time restores, and automated or manual backups. DB instances running SQL Server can be used inside a VPC. You can also use Secure Sockets Layer (SSL) to connect to a DB instance running SQL Server, and you can use transparent data encryption (TDE) to encrypt data at rest. Amazon RDS currently supports Multi-AZ deployments for SQL Server using SQL Server Database Mirroring (DBM) or Always On Availability Groups (AGs) as a high-availability, failover solution. 

To deliver a managed service experience, Amazon RDS does not provide shell access to DB instances, and it restricts access to certain system procedures and tables that require advanced privileges. Amazon RDS supports access to databases on a DB instance using any standard SQL client application such as Microsoft SQL Server Management Studio. Amazon RDS does not allow direct host access to a DB instance via Telnet, Secure Shell (SSH), or Windows Remote Desktop Connection. When you create a DB instance, the master user is assigned to the *db\_owner* role for all user databases on that instance, and has all database-level permissions except for those that are used for backups. Amazon RDS manages backups for you. 

Before creating your first DB instance, you should complete the steps in the setting up section of this guide. For more information, see [Setting up your Amazon RDS environment](CHAP_SettingUp.md).

**Topics**
+ [Common management tasks for Microsoft SQL Server on Amazon RDS](#SQLServer.Concepts.General)
+ [Limitations for Microsoft SQL Server DB instances](#SQLServer.Concepts.General.FeatureSupport.Limits)
+ [DB instance class support for Microsoft SQL Server](SQLServer.Concepts.General.InstanceClasses.md)
+ [Optimize CPUs for RDS for SQL Server instances](SQLServer.Concepts.General.OptimizeCPU.md)
+ [Microsoft SQL Server security](SQLServer.Concepts.General.FeatureSupport.UnsupportedRoles.md)
+ [Compliance program support for Microsoft SQL Server DB instances](#SQLServer.Concepts.General.Compliance)
+ [Microsoft SQL Server versions on Amazon RDS](SQLServer.Concepts.General.VersionSupport.md)
+ [Version policy for Amazon RDS for Microsoft SQL Server](SQLServer.Concepts.General.VersionPolicy.md)
+ [Microsoft SQL Server features on Amazon RDS](SQLServer.Concepts.General.FeatureSupport.md)
+ [Multi-AZ deployments using Microsoft SQL Server Database Mirroring or Always On availability groups](#SQLServer.Concepts.General.Mirroring)
+ [Using Transparent Data Encryption to encrypt data at rest](#SQLServer.Concepts.General.Options)
+ [Functions and stored procedures for Amazon RDS for Microsoft SQL Server](SQLServer.Concepts.General.StoredProcedures.md)
+ [Local time zone for Microsoft SQL Server DB instances](SQLServer.Concepts.General.TimeZone.md)
+ [Licensing Microsoft SQL Server on Amazon RDS](SQLServer.Concepts.General.Licensing.md)
+ [Connecting to your Microsoft SQL Server DB instance](USER_ConnectToMicrosoftSQLServerInstance.md)
+ [Working with SQL Server Developer Edition on RDS for SQL Server](sqlserver-dev-edition.md)
+ [Bring Your Own Media (BYOM) for RDS for SQL Server](sqlserver-byom.md)
+ [Working with Active Directory with RDS for SQL Server](User.SQLServer.ActiveDirectoryWindowsAuth.md)
+ [Upgrades of the Microsoft SQL Server DB engine](USER_UpgradeDBInstance.SQLServer.md)
+ [Working with storage in RDS for SQL Server](Appendix.SQLServer.CommonDBATasks.DatabaseStorage.md)
+ [Importing and exporting SQL Server databases using native backup and restore](SQLServer.Procedural.Importing.md)
+ [Working with read replicas for Microsoft SQL Server in Amazon RDS](SQLServer.ReadReplicas.md)
+ [Multi-AZ deployments for Amazon RDS for Microsoft SQL Server](USER_SQLServerMultiAZ.md)
+ [Additional features for Microsoft SQL Server on Amazon RDS](User.SQLServer.AdditionalFeatures.md)
+ [Options for the Microsoft SQL Server database engine](Appendix.SQLServer.Options.md)
+ [Common DBA tasks for Amazon RDS for Microsoft SQL Server](Appendix.SQLServer.CommonDBATasks.md)

## Common management tasks for Microsoft SQL Server on Amazon RDS
<a name="SQLServer.Concepts.General"></a>

The following are the common management tasks you perform with an Amazon RDS for SQL Server DB instance, with links to relevant documentation for each task. 



| Task area | Description | Relevant documentation | 
| --- | --- | --- | 
| **Instance classes, storage, and PIOPS** | If you are creating a DB instance for production purposes, you should understand how instance classes, storage types, and Provisioned IOPS work in Amazon RDS.  | [DB instance class support for Microsoft SQL Server](SQLServer.Concepts.General.InstanceClasses.md)<br />[Amazon RDS storage types](CHAP_Storage.md#Concepts.Storage) | 
| **Multi-AZ deployments** | A production DB instance should use Multi-AZ deployments. Multi-AZ deployments provide increased availability, data durability, and fault tolerance for DB instances. Multi-AZ deployments for SQL Server are implemented using SQL Server's native DBM or AGs technology.  | [Configuring and managing a Multi-AZ deployment for Amazon RDS](Concepts.MultiAZ.md)<br />[Multi-AZ deployments using Microsoft SQL Server Database Mirroring or Always On availability groups](#SQLServer.Concepts.General.Mirroring) | 
| **Amazon Virtual Private Cloud (VPC)** | If your AWS account has a default VPC, then your DB instance is automatically created inside the default VPC. If your account does not have a default VPC, and you want the DB instance in a VPC, you must create the VPC and subnet groups before you create the DB instance.  | [Working with a DB instance in a VPC](USER_VPC.WorkingWithRDSInstanceinaVPC.md) | 
| **Security groups** | By default, DB instances are created with a firewall that prevents access to them. You therefore must create a security group with the correct IP addresses and network configuration to access the DB instance. | [Controlling access with security groups](Overview.RDSSecurityGroups.md) | 
| **Parameter groups** | If your DB instance is going to require specific database parameters, you should create a parameter group before you create the DB instance.  | [Parameter groups for Amazon RDS](USER_WorkingWithParamGroups.md) | 
| **Option groups** | If your DB instance is going to require specific database options, you should create an option group before you create the DB instance.  | [Options for the Microsoft SQL Server database engine](Appendix.SQLServer.Options.md) | 
| **Connecting to your DB instance** | After creating a security group and associating it to a DB instance, you can connect to the DB instance using any standard SQL client application such as Microsoft SQL Server Management Studio.  | [Connecting to your Microsoft SQL Server DB instance](USER_ConnectToMicrosoftSQLServerInstance.md) | 
| **Backup and restore** | When you create your DB instance, you can configure it to take automated backups. You can also back up and restore your databases manually by using full backup files (.bak files).  | [Introduction to backups](USER_WorkingWithAutomatedBackups.md)<br />[Importing and exporting SQL Server databases using native backup and restore](SQLServer.Procedural.Importing.md) | 
| **Monitoring** | You can monitor your SQL Server DB instance by using CloudWatch Amazon RDS metrics, events, and enhanced monitoring.  | [Viewing metrics in the Amazon RDS console](USER_Monitoring.md)<br />[Viewing Amazon RDS events](USER_ListEvents.md) | 
| **Log files** | You can access the log files for your SQL Server DB instance.  | [Monitoring Amazon RDS log files](USER_LogAccess.md)<br />[Amazon RDS for Microsoft SQL Server database log files](USER_LogAccess.Concepts.SQLServer.md) | 

There are also advanced administrative tasks for working with SQL Server DB instances. For more information, see the following documentation: 
+ [Common DBA tasks for Amazon RDS for Microsoft SQL Server](Appendix.SQLServer.CommonDBATasks.md).
+ [Working with AWS Managed Active Directory with RDS for SQL Server](USER_SQLServerWinAuth.md)
+ [Accessing the tempdb database](SQLServer.TempDB.md)

## Limitations for Microsoft SQL Server DB instances
<a name="SQLServer.Concepts.General.FeatureSupport.Limits"></a>

The Amazon RDS implementation of Microsoft SQL Server on a DB instance has some limitations that you should be aware of:
+ The maximum number of databases supported on a DB instance depends on the SQL Server edition, the instance class type, and the availability mode—Single-AZ, Multi-AZ with Database Mirroring (DBM), Multi-AZ with Always On Availability Groups (AGs), or, for Web Edition, Multi-AZ with block level replication. The Microsoft SQL Server system databases don't count toward this limit. On Multi-AZ DB instances with Always On AGs, on DB instances with read replicas, and on read replicas, the database count also depends on the number of worker threads. The number of worker threads is the `max worker threads` value in your parameter group or, if that value is `0`, a default that SQL Server calculates from the vCPU count. Amazon RDS requires three worker threads per database. See the following sections for more information.

  The following tables show the maximum number of supported databases for each edition, instance class type, and availability mode. Use these tables to help you decide if you can move from one instance class type to another, or from one availability mode to another. If your source DB instance has more databases than the target instance class type or availability mode can support, modifying the DB instance fails. You can see the status of your request in the **Events** pane. 


**Enterprise Edition and Enterprise Developer Edition**  
<a name="rds-sql-server-max-db-count-enterprise"></a>
<table>
<thead>
  <tr><th>Instance type</th><th>Single-AZ</th><th>Multi-AZ with DBM</th><th>Multi-AZ with Always On AGs</th></tr>
</thead>
<tbody>
  <tr><td>db.*.xlarge to db.*.96xlarge</td><td>500</td><td>50</td><td>500</td></tr>
</tbody>
</table>



**Standard Edition and Standard Developer Edition**  
<a name="rds-sql-server-max-db-count-standard"></a>
<table>
<thead>
  <tr><th>Instance type</th><th>Single-AZ</th><th>Multi-AZ with DBM</th><th>Multi-AZ with Always On AGs</th></tr>
</thead>
<tbody>
  <tr><td>db.*.large</td><td>30</td><td>30</td><td>30</td></tr>
  <tr><td>db.*.xlarge to db.*.16xlarge</td><td>500</td><td>50</td><td>75</td></tr>
  <tr><td>db.*.24xlarge to db.*.32xlarge</td><td>500</td><td>50</td><td>100</td></tr>
</tbody>
</table>



**Web Edition**  
<a name="rds-sql-server-max-db-count-web"></a>
<table>
<thead>
  <tr><th>Instance type</th><th>Single-AZ</th><th>Multi-AZ</th></tr>
</thead>
<tbody>
  <tr><td>db.*.small to db.*.large</td><td>30</td><td>30</td></tr>
  <tr><td>db.*.xlarge to db.*.8xlarge</td><td>500</td><td>500</td></tr>
</tbody>
</table>



**Express Edition**  
<a name="rds-sql-server-max-db-count-express"></a>
<table>
<thead>
  <tr><th>Instance type</th><th>Single-AZ</th></tr>
</thead>
<tbody>
  <tr><td>db.t3.micro to db.t3.large</td><td>30</td></tr>
  <tr><td>db.t3.xlarge</td><td>100</td></tr>
</tbody>
</table>


  \* Represents the different instance class types. 
**Note**  
For the burstable instance classes db.t3.xlarge and db.t3.2xlarge, the maximum number of databases is the following:  
Single-AZ and Web Edition Multi-AZ – 100
Multi-AZ with Always On AGs – 75
Multi-AZ with DBM – 50

  For example, using the preceding tables, suppose that your DB instance runs Standard Edition on a db.\*.16xlarge with Single-AZ and has 76 databases. You modify the DB instance to use Multi-AZ Always On AGs. This modification fails because your DB instance contains more databases than your target configuration can support. If you upgrade your instance class type to db.\*.24xlarge instead, the modification succeeds.

  If the modification fails, you see events and messages similar to the following:
  +  `Unable to modify database instance class. The instance has 76 databases, but after conversion it would only support 75.` 
  +  `Unable to convert the DB instance to Multi-AZ: The instance has 76 databases, but after conversion it would only support 75.` 

   If the point-in-time restore or snapshot restore fails, you see events and messages similar to the following:
  +  `Database instance put into incompatible-restore. The instance has 76 databases, but after conversion it would only support 75.` 

  Some DB instances also have a database limit based on the number of SQL Server worker threads. This limit applies if your DB instance uses Always On AGs for Multi-AZ, has read replicas, or is a read replica. The instance supports at most one database for every three worker threads. The lower of this limit and the value in the preceding tables applies.

  The number of worker threads is the value of the `max worker threads` parameter if you set it. Otherwise, SQL Server calculates it from the number of vCPUs on the instance. If you lower `max worker threads` or reduce the number of vCPUs on the DB instance, make sure that the instance can still support its current number of databases.

  The default parameter value for `max worker threads` is `0`, deferring the configuration to the default value calculated by SQL Server based on the logical CPU (vCPU) count. If you use Optimize CPU, the number of vCPUs is the number of CPU cores multiplied by the threads per core. For SQL Server 2016 SP2 and later, SQL Server calculates the number of worker threads as follows:
  + If the instance has up to 4 vCPUs, SQL Server uses 512 worker threads.
  + If the instance has more than 4 and up to 64 vCPUs, SQL Server uses 512 \+ ((vCPUs - 4) × 16) worker threads.
  + If the instance has more than 64 vCPUs, SQL Server uses 512 \+ ((vCPUs - 4) × 32) worker threads.

  For more information about how SQL Server calculates the number of worker threads, see [Configure the max worker threads server configuration option](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-worker-threads-server-configuration-option) on the Microsoft Learn website.

  For example, suppose that your DB instance runs Enterprise Edition on a db.r5.4xlarge with Multi-AZ Always On AGs and 16 vCPUs. The instance uses the default parameter group, where `max worker threads` is `0`, so SQL Server calculates the number of worker threads from the vCPU count. The maximum number of databases is calculated as follows:

  1. SQL Server uses 512 \+ ((16 - 4) × 16) = 704 worker threads.

  1. The database limit based on worker threads is 704 / 3 = 234 databases, rounded down.

  1. The Enterprise Edition table shows 500 databases for this configuration. The lower value applies, so the instance supports 234 databases.

  If you set `max worker threads` to 1500 on the same DB instance, the database limit based on worker threads is 1500 / 3 = 500. In this case, the instance supports 500 databases.

  Raising `max worker threads` increases memory use. Each worker thread can use up to 2 MB of memory for its stack, and this memory is outside the `max server memory (mb)` setting. Before you raise `max worker threads`, make sure that your DB instance class has enough memory for your workload. For more information, see [Stack sizes](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide#stack-sizes) in the Memory management architecture guide on the Microsoft Learn website.

  A backup needs worker threads for each database. On Single-AZ DB instances, except read replicas, if the number of worker threads is too low for the number of databases, Amazon RDS temporarily raises `max worker threads` during the backup.
+ The following ports are reserved for Amazon RDS, and you can't use them when you create a DB instance: `1234, 1434, 3260, 3343, 3389, 47001,` and `49152-49156`.
+ Client connections from IP addresses within the range 169.254.0.0/16 are not permitted. This is the Automatic Private IP Addressing Range (APIPA), which is used for local-link addressing.
+ SQL Server Standard Edition uses only a subset of the available processors if the DB instance has more processors than the software limits (24 cores, 4 sockets, and 128GB RAM). Examples of this are the db.m5.24xlarge and db.r5.24xlarge instance classes.

  For more information, see the table of scale limits under [Editions and supported features of SQL Server 2019 (15.x)](https://docs.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-version-15) in the Microsoft documentation.
+ Amazon RDS for SQL Server doesn't support importing data into the msdb database. 
+ You can't rename databases on a DB instance in a SQL Server Multi-AZ deployment.
+ Make sure that you use these guidelines when setting the following DB parameters on RDS for SQL Server:
  + `max server memory (mb)` >= 256 MB
  + `max worker threads` >= (number of logical CPUs \* 7)

  For more information on setting DB parameters, see [Parameter groups for Amazon RDS](USER_WorkingWithParamGroups.md).
+ The maximum storage size for SQL Server DB instances is the following: 
  + General Purpose (SSD) storage – 16 TiB for all editions 
  + Provisioned IOPS storage – 64 TiB for all editions 
  + Magnetic storage – 1 TiB for all editions 

  If you have a scenario that requires a larger amount of storage, you can use sharding across multiple DB instances to get around the limit. This approach requires data-dependent routing logic in applications that connect to the sharded system. You can use an existing sharding framework, or you can write custom code to enable sharding. If you use an existing framework, the framework can't install any components on the same server as the DB instance. 
+ The minimum storage size for SQL Server DB instances is the following:
  + General Purpose (SSD) storage – 20 GiB for Enterprise, Standard, Web, and Express Editions
  + Provisioned IOPS storage – 20 GiB for Enterprise, Standard, Web, and Express Editions
  + Magnetic storage – 20 GiB for Enterprise, Standard, Web, and Express Editions
+ Amazon RDS doesn't support running these services on the same server as your RDS DB instance:
  + Data Quality Services
  + Master Data Services

  To use these features, we recommend that you install SQL Server on an Amazon EC2 instance, or use an on-premises SQL Server instance. In these cases, the EC2 or SQL Server instance acts as the Master Data Services server for your SQL Server DB instance on Amazon RDS. You can install SQL Server on an Amazon EC2 instance with Amazon EBS storage, pursuant to Microsoft licensing policies.
+ Because of limitations in Microsoft SQL Server, restoring to a point in time before successfully running `DROP DATABASE` might not reflect the state of that database at that point in time. For example, the dropped database is typically restored to its state up to 5 minutes before the `DROP DATABASE` command was issued. This type of restore means that you can't restore the transactions made during those few minutes on your dropped database. To work around this, you can reissue the `DROP DATABASE` command after the restore operation is completed. Dropping a database removes the transaction logs for that database.
+ For SQL Server, you create your databases after you create your DB instance. Database names follow the usual SQL Server naming rules with the following differences:
  + Database names can't start with `rdsadmin`.
  + They can't start or end with a space or a tab.
  + They can't contain any of the characters that create a new line.
  + They can't contain a single quote (`'`).
+ SQL Server Web Edition only allows you to use the **Dev/Test** template when creating a new RDS for SQL Server DB instance.
+ SQL Server Web Edition is designed for web hosters and web VAPs to host public and internet-accessible web pages, websites, web applications, and web services. For more information, see [Licensing Microsoft SQL Server on Amazon RDS](SQLServer.Concepts.General.Licensing.md).

## Compliance program support for Microsoft SQL Server DB instances
<a name="SQLServer.Concepts.General.Compliance"></a>

AWS Services in scope have been fully assessed by a third-party auditor and result in a certification, attestation of compliance, or Authority to Operate (ATO). For more information, see [AWS services in scope by compliance program](https://aws.amazon.com/compliance/services-in-scope/).

### HIPAA support for Microsoft SQL Server DB instances
<a name="SQLServer.Concepts.General.HIPAA"></a>

You can use Amazon RDS for Microsoft SQL Server databases to build HIPAA-compliant applications. You can store healthcare-related information, including protected health information (PHI), under a Business Associate Agreement (BAA) with AWS. For more information, see [HIPAA compliance](https://aws.amazon.com/compliance/hipaa-compliance/).

Amazon RDS for SQL Server supports HIPAA for the following versions and editions:
+ SQL Server 2025 Enterprise and Standard Editions
+ SQL Server 2022 Enterprise, Standard, and Web Editions
+ SQL Server 2019 Enterprise, Standard, and Web Editions
+ SQL Server 2017 Enterprise, Standard, and Web Editions
+ SQL Server 2016 Enterprise, Standard, and Web Editions

To enable HIPAA support on your DB instance, set up the following three components.



| Component | Details | 
| --- | --- | 
| Auditing | To set up auditing, set the parameter `rds.sqlserver_audit` to the value `fedramp_hipaa`. If your DB instance is not already using a custom DB parameter group, you must create a custom parameter group and attach it to your DB instance before you can modify the `rds.sqlserver_audit` parameter. For more information, see [Parameter groups for Amazon RDS](USER_WorkingWithParamGroups.md). | 
| Transport encryption | To set up transport encryption, force all connections to your DB instance to use Secure Sockets Layer (SSL). For more information, see [Forcing connections to your DB instance to use SSL](SQLServer.Concepts.General.SSL.Using.md#SQLServer.Concepts.General.SSL.Forcing). | 
| Encryption at rest | To set up encryption at rest, you have two options:<br />1.  If you're running SQL Server 2016–2022 Enterprise Edition or 2022 Standard Edition, you can use Transparent Data Encryption (TDE) to achieve encryption at rest. For more information, see [Support for Transparent Data Encryption in SQL Server](Appendix.SQLServer.Options.TDE.md). <br />2.  You can set up encryption at rest by using AWS Key Management Service (AWS KMS) encryption keys. For more information, see [Encrypting Amazon RDS resources](Overview.Encryption.md).  | 

## Multi-AZ deployments using Microsoft SQL Server Database Mirroring or Always On availability groups
<a name="SQLServer.Concepts.General.Mirroring"></a>

Amazon RDS supports Multi-AZ deployments for DB instances running Microsoft SQL Server by using SQL Server Database Mirroring (DBM) or Always On Availability Groups (AGs). Multi-AZ deployments provide increased availability, data durability, and fault tolerance for DB instances. In the event of planned database maintenance or unplanned service disruption, Amazon RDS automatically fails over to the up-to-date secondary replica so database operations can resume quickly without manual intervention. The primary and secondary instances use the same endpoint, whose physical network address transitions to the passive secondary replica as part of the failover process. You don't have to reconfigure your application when a failover occurs. 

Amazon RDS manages failover by actively monitoring your Multi-AZ deployment and initiating a failover when a problem with your primary occurs. Failover doesn't occur unless the standby and primary are fully in sync. Amazon RDS actively maintains your Multi-AZ deployment by automatically repairing unhealthy DB instances and re-establishing synchronous replication. You don't have to manage anything. Amazon RDS handles the primary, the witness, and the standby instance for you. When you set up SQL Server Multi-AZ, RDS configures passive secondary instances for all of the databases on the instance. 

For more information, see [Multi-AZ deployments for Amazon RDS for Microsoft SQL Server](USER_SQLServerMultiAZ.md). 

## Using Transparent Data Encryption to encrypt data at rest
<a name="SQLServer.Concepts.General.Options"></a>

Amazon RDS supports Microsoft SQL Server Transparent Data Encryption (TDE), which transparently encrypts stored data. Amazon RDS uses option groups to enable and configure these features. For more information about the TDE option, see [Support for Transparent Data Encryption in SQL Server](Appendix.SQLServer.Options.TDE.md). 