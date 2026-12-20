

# Limitations and considerations for database cluster groups for Aurora

**Note**  
Database cluster groups for Aurora are in preview release and are subject to change. For more information, see Betas and Previews in the [AWS Service Terms](https://aws.amazon.com/service-terms/) on the AWS website.  
At preview, database cluster groups for Aurora PostgreSQL are available only for Aurora PostgreSQL version 19.0 in the Amazon RDS preview environment. For more information, see [Working with the database preview environment](working-with-the-apg-database-preview-environment.md). A DB cluster can't be a member of a database cluster group for Aurora and have Aurora data groups enabled at the same time. For more information about data groups, see [Working with Aurora data groups](aurora-data-groups.md).

Review the following limitations, unsupported features, and considerations before you add a workload to a database cluster group for Aurora. For the supported engine versions and AWS Regions, see [Availability and pricing](databaseclustergroups-what-is.md#databaseclustergroups-wi-availability-and-pricing). For quotas and fixed limits, see [Quotas for database cluster groups for Aurora](#databaseclustergroups-limitations-quotas) and [Routing metadata and naming limits](#databaseclustergroups-limitations-routing-metadata-limits). For information about the limits of drivers, object-relational mappers (ORMs), and tools on Aurora PostgreSQL, see [Driver, ORM, and tool limitations for Aurora PostgreSQL](#databaseclustergroups-limitations-tools). For a summary of the differences between Aurora MySQL and Aurora PostgreSQL, see [Differences between Aurora MySQL and Aurora PostgreSQL](#databaseclustergroups-limitations-engine-differences).

## General limitations
<a name="databaseclustergroups-limitations-general"></a>
+ A database cluster group for Aurora and all of its member clusters must be in the same AWS account and the same AWS Region. To manage clusters in several accounts or Regions, create a separate database cluster group in each account and Region.
+ An Aurora DB cluster can belong to only one database cluster group for Aurora. To manage clusters in separate groups, create one database cluster group for each set of clusters.
+ Member clusters must run Aurora MySQL or Aurora PostgreSQL. You choose the engine when you create the database cluster group for Aurora, and you can't change it afterward.
+ **Aurora MySQL:** Member clusters must run Aurora MySQL version 8.4.900, a preview version. On version 8.4.900, you can create DB instances only in a DB cluster that belongs to a database cluster group for Aurora. Version 8.4.900 has no upgrade path to generally available Aurora MySQL versions. You can't upgrade a DB cluster that runs version 8.4.900 to a generally available version of Aurora MySQL 8.4 or later. Use DB clusters on version 8.4.900 for testing and evaluation during the preview.

  **Aurora PostgreSQL:** Member clusters must run Aurora PostgreSQL version 19.0. If you add a DB cluster that runs an earlier version, the request fails with an `InvalidParameterValue` error. At preview, you can't upgrade such a cluster to version 19.0, and no earlier version lists 19.0 as an upgrade target. Version 19.0 is also the first version of major version 19, so no earlier minor version exists to restore a snapshot from. Create a DB cluster on version 19.0 instead, and load your data into it.
+ At preview, a DB cluster joins and leaves a database cluster group for Aurora only when it has no DB instances. Delete the cluster's DB instances before you add or remove it. After it joins, create them again. On Aurora PostgreSQL version 19.0, you can also create them again after it leaves. If the cluster has a DB instance, the request fails with an `InvalidDBClusterStateFault` error.
+ Member clusters can't use burstable-performance DB instance classes (`db.t2`, `db.t3`, and `db.t4g`). A member cluster can use provisioned DB instances, Aurora Serverless v2 DB instances (`db.serverless`), or both. A group can contain both provisioned and Aurora Serverless v2 member clusters. A member cluster with Aurora Serverless v2 DB instances must have a minimum capacity of at least 0.5 ACUs. A minimum capacity of 0 ACUs, which turns on automatic pause, isn't supported. For more information, see [Burstable-performance instance class types](Concepts.DBInstanceClass.Types.md#Concepts.DBInstanceClass.Types.burstable), [Using Aurora serverless](aurora-serverless-v2.md), and [Scaling to Zero ACUs with automatic pause and resume for Aurora serverless](aurora-serverless-v2-auto-pause.md).
+ You can't delete a member cluster while it belongs to a database cluster group for Aurora. Remove the cluster from the group first.
+ Your account has quotas on the number of database cluster groups for Aurora and of their manual snapshots in each AWS Region, and on the number of member clusters in each group. When a request goes past a quota, Aurora rejects the whole request and makes no change. To use more than a quota allows, ask AWS Support for a quota increase, and then send the request again. For these quotas, see [Quotas for database cluster groups for Aurora](#databaseclustergroups-limitations-quotas). Each member cluster is an Aurora DB cluster, so the Aurora quotas for DB clusters and DB instances also apply. See [Quotas and constraints for Amazon Aurora](CHAP_Limits.md).

## Routing limitations
<a name="databaseclustergroups-limitations-routing"></a>
+ A database cluster group for Aurora with routing turned on has one routing endpoint. The routing layer sends each routed statement to the writer instance of the member cluster that holds the data. To send read-only traffic to Aurora Replicas, connect directly to the reader endpoint of each member cluster.
+ Each statement and each transaction that you run through the routing endpoint must run on a single member cluster. On Aurora PostgreSQL, it must also run in one database, and a statement or transaction that spans member clusters fails with SQLSTATE `0A000`.
+ Cross-cluster queries, cross-cluster transactions, and distributed transactions aren't supported. Keep the data for one statement or transaction in one collocation, and combine results across member clusters in your application. See [Running queries and transactions through the routing layer](databaseclustergroups-queries.md).
+ The routing endpoint doesn't support the full DDL and DML surface across member clusters, including distributed transactions. Check a statement in [Statement compatibility](databaseclustergroups-compatibility.md).
+ Global unique constraints, global indexes, and foreign keys across member clusters aren't supported. Each index is local to one member cluster. For Aurora MySQL, this also covers global secondary indexes and indexes that span member clusters, so include the unique columns in the routing key, and declare foreign keys on the member tables. For Aurora PostgreSQL, include the routing key in a unique constraint.
+ A data mapping places a table on one member cluster, and routing reaches only that copy. A table replicated to every member cluster for local joins isn't supported. Keep reference data on each member cluster, or maintain it from your application, and reach each copy through a pinned session or a direct connection.
+ Scaleout tables support the `MOD`, `HASH`, `PREFIX`, and `COLUMN` routing functions. For Aurora MySQL, user-defined routing functions aren't supported. For Aurora PostgreSQL, user-defined routing functions with an SQL body aren't supported and fail with SQLSTATE `0A000`, and a `COLUMN` key can't be `text` or a date or time type. See [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions).
+ If an Availability Zone fails, some new connections might time out. For Aurora MySQL, the routing layer doesn't stop sending new connections to that zone right away. Configure your application to retry connections with a timeout.
+ **Aurora MySQL:** Advisory lock functions and customer-initiated two-phase commit aren't supported through the routing endpoint. Use a member cluster endpoint or a pinned session.

  **Aurora PostgreSQL:** Advisory locks don't span member clusters, and a table-less `SELECT` of an advisory lock function fails with SQLSTATE `0A000`. Two-phase commit (`PREPARE TRANSACTION`, `COMMIT PREPARED`, `ROLLBACK PREPARED`) isn't supported in query routing mode. Use a pinned session, passthrough mode, or a direct connection.
+ **Aurora PostgreSQL:** In query routing mode, a call that names a function with its schema, such as `SELECT public.f()`, fails with SQLSTATE `0A000`. The message is `qualified function calls are not supported for schema "public"`. A schema that has a schema-level data mapping is the exception. Otherwise, call the function without its schema in a statement that reads a mapped table, pin the session first, or use passthrough mode. Calls qualified with `pg_catalog` or `information_schema` aren't affected.
+ **Aurora MySQL:** Bulk loading into a scaleout table isn't supported through the routing endpoint. Load rows as described in [Loading data into member clusters](databaseclustergroups-loading-data.md).

  **Aurora PostgreSQL:** `COPY ... FROM STDIN` into a scaleout table and `COPY ... TO STDOUT` from a scaleout table aren't supported through the routing endpoint. Both fail with SQLSTATE `0A000`. Load rows as described in [Loading data into member clusters](databaseclustergroups-loading-data.md).
+ You can't configure connection pooling in the routing layer, because it manages its own connections. Configure your application's pool as described in [Managing connections](databaseclustergroups-connection-management.md).
+ You can't set a capacity for the routing layer. AWS manages it and it scales automatically. Size the member clusters instead. See [Routing layer and routing endpoint](databaseclustergroups-architecture.md#databaseclustergroups-architecture-router).
+ **Aurora PostgreSQL:** `CALL` isn't supported in query routing mode. It fails with SQLSTATE `0A000`. Run the procedure in a pinned session or on a direct connection.
+ **Aurora PostgreSQL:** A session in query routing mode accepts only `UTF8` for `client_encoding`. Any other value fails with SQLSTATE `22023`.
+ **Aurora PostgreSQL:** One simple query can hold up to 256 statements. A longer query fails with SQLSTATE `54000`.
+ **Aurora PostgreSQL:** `pg_cancel_backend` and `pg_terminate_backend` work only through the simple query protocol at the routing endpoint.
+ **Aurora PostgreSQL:** Don't cache object identifiers (OIDs) across connections. Look them up on the connection that uses them, or use object names. The router assigns the OIDs that the routing endpoint returns for your tables, schemas, types, router users, and databases. The router keeps a member cluster's own OID when it can. When another object already has that number, the router assigns a different one. So an OID at the routing endpoint can differ from the OID on the member cluster. An OID is valid only on the router that assigned it. After that router restarts, the OID is invalid, and you can't use it in a query. A new connection can land on another router. There, the OID fails with SQLSTATE `42704`, `object with OID {{oid}} does not exist`, or refers to a different object. Built-in PostgreSQL objects keep their usual OIDs.
+ **Aurora PostgreSQL:** Use these OIDs only in a direct comparison with an OID column, by `=`, `IN`, or `= ANY`. Other uses, such as an ordering comparison or a cast to an OID alias type such as `regclass`, can fail with SQLSTATE `0A000`. Don't use an OID from a direct connection to a member cluster at the routing endpoint.

## Driver, ORM, and tool limitations for Aurora PostgreSQL
<a name="databaseclustergroups-limitations-tools"></a>

**Aurora PostgreSQL:** Drivers, ORMs, and tools send their own SQL when they connect, read a schema, or run a migration. At preview, some of that SQL fails at the routing endpoint in a database with schema-level or table-level mappings. For the limitations, see [Limitations at preview for Aurora PostgreSQL](databaseclustergroups-drivers-orms.md#databaseclustergroups-preview-limitations). For the version and settings of each tool, see [Drivers, ORMs, and tools](databaseclustergroups-drivers-orms.md).

These limits apply in query routing mode. With a database-level mapping, the session runs in passthrough mode, and drivers, ORMs, and tools work as they do on a direct connection to the member cluster. In passthrough mode, `current_database()` and the database list show the cluster database name. For more information about passthrough mode, see [Connection options](databaseclustergroups-sessions.md#databaseclustergroups-connection-modes).

A migration tool can apply data migrations in the same run as schema changes. Run the schema changes on each member cluster. Insert a data migration's rows into a scaleout table one time, through the routing endpoint. For more information, see [Using schema-change tools](databaseclustergroups-schema-changes.md#databaseclustergroups-schema-changes-tools).

## Data movement limitations
<a name="databaseclustergroups-limitations-data-movement"></a>
+ A data movement job moves a whole collocation, and the tables in a collocation move together. You can't move an individual table out of a collocation or a subset of rows. See [Moving data between member clusters](databaseclustergroups-data-movement.md).
+ A data movement job moves objects from only one collocation. You can't merge member clusters, move several collocations in one operation, or redistribute several related tables at once.
+ A database cluster group for Aurora runs only one data movement job at a time. While a job is active, another move fails. For Aurora MySQL, the routing layer refuses it with error 1221 (HY000) (`Only 1 active data movement job is allowed`). For Aurora PostgreSQL, it fails with SQLSTATE `0A000`. A job stays active until its cleanup completes, so start the next move after `cleanup_status` reads `Complete` in `move_info`.
+ You can't undo a cutover. To roll back a move, start a new data movement job in the opposite direction.
+ A data movement job moves at most 10,000 tables and 1 TiB of table data, indexes included. For Aurora PostgreSQL, the size is measured on the source and includes the Oversized-Attribute Storage Technique (TOAST) data. Each partition counts as a table, and views, materialized views, partitioned parents, and foreign tables don't count. A move larger than either limit fails in its Precheck phase. To move more, divide the objects into several collocations, and run one move for each collocation.
+ For Aurora MySQL, a table that has a foreign key, or that is referenced by a foreign key, can't be moved. Drop the constraint before the move, and re-create it on the target member cluster after the move. For Aurora PostgreSQL, a move carries the foreign keys among the moved tables, and the prechecks refuse a move when a foreign key has one end outside the move.
+ For Aurora MySQL, a trigger on a table in a table mapping isn't supported. Triggers are supported for tables within a database mapping. For Aurora PostgreSQL, the prechecks refuse a table that has a trigger, for every mapping level. Drop the trigger for the move, and create it again after the move. For the other objects that block an Aurora PostgreSQL move, see [Precheck findings for Aurora PostgreSQL](databaseclustergroups-errors-movement.md#databaseclustergroups-precheck-findings-postgresql).
+ For Aurora MySQL, the source member cluster must have `binlog_format = OFF` or `binlog_format = ROW` in the DB cluster parameter group. The source member cluster must have binary log compression off and no binary log filters that exclude a moving database. Don't change `binlog_format` at the session level while a job runs. For Aurora PostgreSQL, the member clusters need free replication resources, such as a replication slot on the source, and some settings. For the requirements, see [Member cluster requirements for Aurora PostgreSQL](databaseclustergroups-move-considerations.md#databaseclustergroups-move-considerations-requirements-postgresql).
+ For Aurora MySQL, a move is blocked if table names collide under the target member cluster's `lower_case_table_names` setting.
+ While a job runs, schema changes (DDL) on the moving objects and changes to the data mappings of the moving collocation fail. For Aurora MySQL, the routing layer rejects them. For Aurora PostgreSQL, DDL on the moving objects fails from the precheck until the `cleanup_status` of the job reads `Complete`. Changes to the data mappings of the moving collocation fail until the job's cleanup completes.

## Backup and restore limitations
<a name="databaseclustergroups-limitations-backup"></a>
+ You can't restore a subset of member clusters from a group backup, because a group restore includes all member clusters. To restore one member cluster, use its own backup. See [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md).

## Upgrade and maintenance limitations
<a name="databaseclustergroups-limitations-upgrades"></a>
+ Automatic minor version upgrades aren't supported at the level of a database cluster group for Aurora.
+ Request a group upgrade and specify the target engine version, and the group upgrades member clusters in waves.
+ Schema changes across all member clusters in one operation aren't supported. Run each schema change on each member cluster. See [Rolling out schema changes](databaseclustergroups-schema-changes.md).

## Monitoring and event limitations
<a name="databaseclustergroups-limitations-monitoring"></a>
+ Most group operations don't emit group-level Amazon RDS events. Data movement jobs do, with source type `db-cluster-group`. Member clusters emit cluster-level events. To track a group operation, check the status of the group and of each member cluster.
+ A single logical replication stream for a whole group isn't supported. Subscribe to each member cluster.
+ Query tracing, lock analysis, and performance correlation across member clusters aren't supported. Use each member cluster's monitoring tools. See [Tracing a session or statement across the group](databaseclustergroups-trace-session.md).

## Security limitations
<a name="databaseclustergroups-limitations-security"></a>
+ Only password-based authentication is supported for router users. On Aurora PostgreSQL, router users log in using a SCRAM-SHA-256 password only. IAM database authentication isn't available for router users; use it on direct connections to member clusters. Direct connections keep the member cluster's own authentication. For more information, see [IAM database authentication](databaseclustergroups-iam.md#databaseclustergroups-iam-db-auth) and [Router users and member cluster users](databaseclustergroups-router-users.md#databaseclustergroups-managing-router-users-and-member-cluster-users).
+ **Aurora MySQL:** The routing layer doesn't filter the group's system tables per user. Design multi-tenant access so that tenants don't read the group's system tables.

  **Aurora PostgreSQL:** To read `dbclustergroup_sys.data_mappings` or `dbclustergroup_sys.member_cluster_mappings`, a router user needs `dbclustergroup_metadata_read_only`, `dbclustergroup_metadata_admin`, or `dbclustergroup_super_admin`. Every router user can read `router_stat_activity`, but without `dbclustergroup_process_admin`, the `state` and `query` columns of other users' sessions are hidden. For more information about these privileges, see [Routing layer privileges](databaseclustergroups-router-users.md#databaseclustergroups-router-users-privileges).
+ **Aurora PostgreSQL:** An MD5 password hash in `CREATE ROLE` or `ALTER ROLE` isn't supported.
+ **Aurora PostgreSQL:** The routing endpoint requires TLS and doesn't offer channel binding. See [Connecting to the routing endpoint](databaseclustergroups-connecting.md).
+ **Aurora PostgreSQL:** The routing endpoint refuses role names that start with `pg_`, `rds`, or `dbclustergroup_`, such as `rdsadmin`.
+ **Aurora PostgreSQL:** The standard AWS Secrets Manager rotation function fails for router users that you create through the routing endpoint. When a rotation fails, the current password of the router user keeps working. For instructions on changing the password of a router user, see [Rotating passwords](databaseclustergroups-maintaining-router-users.md#databaseclustergroups-router-users-rotate).
+ **Aurora PostgreSQL:** A `REVOKE` of a routing layer privilege, or of only its admin option, doesn't remove the privilege from the router users that the revoked router user already granted it to. For more information, see [Granting and revoking routing layer privileges](databaseclustergroups-router-users.md#databaseclustergroups-router-users-grant-revoke).

## Features not supported
<a name="databaseclustergroups-limitations-not-supported"></a>

A database cluster group for Aurora doesn't support the following features:
+ Member clusters in an Aurora global database.
+ Member clusters with data groups.
+ **Aurora MySQL:** Branching a member cluster.
+ Blue/green deployments for member clusters.
+ A reader endpoint for the group.
+ Changes to the subnets, security groups, or network type of the routing endpoint after routing is on.
+ Limiting a routing endpoint to a subset of member clusters.
+ **Aurora MySQL:** Protocol compression at the routing endpoint.
+ On Aurora MySQL, moving a table that has a foreign key or that a foreign key references. On Aurora PostgreSQL, moving a table that has a foreign key with one end outside the move.
+ On Aurora MySQL, moving a table that has a trigger, when a table-level data mapping places the table. When a database-level mapping places the table, the move carries the triggers of the database with it. On Aurora PostgreSQL, moving a table that has a trigger, a rewrite rule, or row-level security, at any mapping level.
+ **Aurora MySQL:** Backtrack on a member cluster.
+ Sharing or copying a group snapshot.
+ Canceling a group upgrade after it starts, or pausing between waves.
+ Coordinated global failover, or group-level failover across Regions.
+ IAM database authentication and Kerberos authentication for router users.
+ Creating router users in bulk with SQL. On Aurora PostgreSQL, each `CREATE ROLE` names one router user.

## Considerations
<a name="databaseclustergroups-limitations-considerations"></a>
+ The SQL that you can run depends on how you connect. Query routing mode supports fewer statements. For Aurora MySQL, native DDL, cursors, and XA statements run only in a pinned session or on a direct connection. For Aurora PostgreSQL, DDL other than the scaleout and router user statements, `DECLARE ... WITH HOLD`, and two-phase commit run only in a pinned session, in passthrough mode, or on a direct connection. See [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md).
+ You decide placement, and Aurora doesn't discover, rebalance, or split your data. For Aurora MySQL, a group doesn't present its member clusters as a single database, and Aurora doesn't load-balance your data. See [Designing data placement](databaseclustergroups-choosing-routing.md) and [Managing data placement](databaseclustergroups-placement.md).
+ Aurora doesn't validate a mapping against the member cluster.
+ Aurora doesn't compare the member tables of a scaleout table. Keep them identical. See [Member table definitions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-scaleout-tables-definition).
+ Changes to data mappings and scaleout tables aren't transactional.
+ A mapping change reaches the routing layer after a short delay. For Aurora MySQL, a statement on a stale mapping is refreshed and resent up to 3 times, or else returns error 1412 (SQLSTATE `HY000`). The statement didn't run, and the session and any open transaction stay open, so retry the statement. If the mappings changed after a statement of the open transaction already ran, the statement fails with error 63928 instead. Error 63928 (SQLSTATE `40001`) means the transaction was rolled back, so retry the whole transaction. For Aurora PostgreSQL, outside a transaction, the routing layer resends a simple query on a stale mapping up to 3 times. Inside a transaction, the statement fails with SQLSTATE `40001`, so roll back and retry the whole transaction.
+ Write rejections and permission errors arrive after the statement reaches a member cluster. On Aurora PostgreSQL, this applies to statements other than router user, scaleout, data mapping, and data movement statements.
+ Direct connections stay available after routing is on.
+ **Aurora MySQL:** The routing endpoint has its own DNS name and certificate, and the Amazon RDS certificate bundle doesn't verify it.
+ The routing endpoint exists only in the Availability Zones of the chosen subnets.
+ Aurora patches the routing layer on an AWS managed schedule.
+ If a member cluster stops advancing its latest restorable time, the group's restorable window stops advancing, and you're charged for accumulating backup storage until you remove that member cluster.
+ **Aurora MySQL:** During the cutover, reads and writes to the moving objects fail with error 63927 (63923 on later engine versions). A cutover can also return error 1412, 63928, 1317, 1180, or 1927. It can also close the connection, which the client reports as error 2013 or 2006. After 63927 or 1412, retry the statement. After 63928 or 1180, retry the whole transaction. After 1317, roll back and retry the whole transaction, or reconnect first if the connection closed. After 1927, 2013, or 2006, reconnect and retry the whole transaction.

  **Aurora PostgreSQL:** During the cutover of a data movement job, reads and writes of the moving tables fail with SQLSTATE `57014`. Inside a transaction, the error puts the transaction in an aborted state. The session stays open. Retry after the move completes.
+ Sequence values, and on Aurora MySQL auto-increment values, count within one member cluster and can repeat across member clusters. Generate group-unique identifiers in your application.
+ On Aurora MySQL, a collocation key keeps a dependent scaleout table with its parent. On Aurora PostgreSQL, a collocation keeps a dependent scaleout table with its parent. It isn't a foreign key.
+ The group doesn't align the parameter groups of its member clusters. For Aurora MySQL, through the routing endpoint, the routing layer sets `sql_mode`, `time_zone`, `autocommit`, `transaction_isolation`, `auto_increment_increment`, the character set, and the session timeouts `wait_timeout`, `interactive_timeout`, and `net_write_timeout` on every member session. Member cluster parameter group values for these settings don't apply to routed sessions. The default `sql_mode` is empty, so routed writes aren't strict: an out-of-range number is stored as the column's limit, and an over-long string is cut, each with a warning. To get strict mode, set the `sql_mode` routing endpoint parameter, for example to `STRICT_TRANS_TABLES`. A routed session that doesn't set `time_zone` uses the `time_zone` routing endpoint parameter, `+00:00` by default. Keep other parameters that affect how a statement is interpreted the same on every member cluster. For Aurora PostgreSQL, through the routing endpoint, the routing layer sets `DateStyle`, `TimeZone`, `default_transaction_isolation`, and `client_encoding` on each member cluster session. Each member cluster applies its own values for other parameters, such as `statement_timeout`. To create a DB cluster parameter group, see [Creating a DB cluster parameter groupin Amazon Aurora](USER_WorkingWithParamGroups.CreatingCluster.md).
+ **Aurora PostgreSQL:** In query routing mode, the routing endpoint reports a fixed `server_version` at sign-in, and upgrading member clusters doesn't change it. In passthrough mode, the session reports the member cluster's `server_version`.
+ **Aurora PostgreSQL:** The routing endpoint closes a connection 12 hours after it opened. Configure your application to reconnect.

## Quotas for database cluster groups for Aurora
<a name="databaseclustergroups-limitations-quotas"></a>

The following quotas apply to database cluster groups for Aurora in your AWS account.


| Name | Default | Adjustable | Error code | Error message | Description | 
| --- | --- | --- | --- | --- | --- | 
| Database cluster groups for Aurora per account | 5 | Yes, through AWS Support | DBClusterGroupQuotaExceeded | Aurora can't create the DB cluster group because you've reached the quota of 5 DB cluster groups for this Region. | The number of database cluster groups for Aurora that your account can have in one AWS Region, including groups that a restore creates | 
| Member clusters per database cluster group for Aurora | 20 | Yes, through AWS Support, up to 1,000 | DBClusterGroupMemberQuotaExceeded | Aurora can't add the DB cluster because this DB cluster group has reached the quota of 20 DB clusters per DB cluster group. | The number of member clusters that one database cluster group for Aurora can have | 
| Manual snapshots of database cluster groups for Aurora per account | 10 | Yes, through AWS Support | DBClusterGroupSnapshotQuotaExceeded | Aurora can't create the DB cluster group snapshot because you've reached the quota of 10 manual DB cluster group snapshots for this Region. Delete manual DB cluster group snapshots you no longer need and try again. | The number of manual snapshots of database cluster groups for Aurora that your account can have in one AWS Region | 

The error message states the limit that applies to your account.

## Routing metadata and naming limits
<a name="databaseclustergroups-limitations-routing-metadata-limits"></a>

The following routing metadata limits apply to each database cluster group for Aurora. The limits on what one group holds are totals. For Aurora MySQL, they can't be increased. For Aurora PostgreSQL, a statement that goes past a count limit fails with SQLSTATE `0A000`.


| Name | Limit | Description | 
| --- | --- | --- | 
| Data mappings that one statement adds, changes, or removes | 1,000 | The data mappings that one INSERT adds, or that one UPDATE or DELETE changes or removes. A larger INSERT, or an UPDATE or DELETE whose WHERE clause matches more than 1,000 mappings, fails and changes nothing, so split it or narrow the WHERE clause. An UPDATE that moves or renames a whole collocation isn't limited. A DELETE without a WHERE clause removes up to 1,000 mappings for each statement and returns no warning. Run it again until it removes fewer than 1,000 mappings. | 
| Data mappings in one group | 1,000,000 | The data mappings that one group can hold. | 
| Routing functions in one group | 1,000 | The routing functions that one group can hold. | 
| Scaleout tables in one group | 10,000 | The scaleout tables that one group can hold. | 
| Member tables of one scaleout table | 10,000 | The member tables that one scaleout table can have. | 
| Collocations that one routing function targets (Aurora PostgreSQL) | 10,000 | The target collocations in the IN TARGET COLLOCATION list of one routing function. | 
| Value list of one target collocation | 1,024 characters | The length of the VALUES IN list of one target collocation in a routing function. For Aurora PostgreSQL, the limit is on the stored text of the VALUES IN or VALUES IN RANGE values, and a longer list fails with SQLSTATE 22023. | 

### Naming constraints
<a name="databaseclustergroups-limitations-naming"></a>

The routing layer checks the following names. These are fixed limits, and you can't ask to change them.


| Name | Limit | 
| --- | --- | 
| Member cluster alias, maximum length | 63 characters | 
| Member cluster alias, format | Starts with a letter, contains only letters, digits, and hyphens, doesn't end with a hyphen, and has no two consecutive hyphens | 
| Member cluster alias, uniqueness | Compared without regard to case and stored in lowercase, so it must be unique in the group | 
| Router user name, maximum length (Aurora MySQL) | 32 characters | 
| Router user host, maximum length (Aurora MySQL) | 255 characters | 
| Identifier, maximum length | Aurora MySQL: 64 characters. Aurora PostgreSQL: 63 bytes for an identifier in a data mapping. | 
| Data mapping name characters | Aurora MySQL: Database and table names: any character except a period, white space, control characters, characters above U\+FFFF, and ` " ' \\ , ( /\* \*/. Collocation names: letters, digits, \_, $, and -. Aurora PostgreSQL: see [Router names and cluster names in data mappings](databaseclustergroups-data-mappings.md#databaseclustergroups-aliases-in-data-mappings). | 

The routing layer returns the following errors for these names:
+ **Aurora MySQL:** **Router user name and host:** `CREATE USER` or `RENAME USER` with a longer name or host fails with error 1396 (SQLSTATE `HY000`) and the message `String '{{name}}' is too long for user name (should be no longer than 32)` or `String '{{host}}' is too long for host name (should be no longer than 255)`. A DB cluster returns error 1470 for the same statement.
+ **Aurora MySQL:** **Member cluster alias:** an `UPDATE` of `dbclustergroup_sys.member_cluster_mappings` that breaks a member cluster alias limit fails with error 1235 (SQLSTATE `42000`) and changes nothing. The message is `Invalid db_cluster_alias '{{alias}}': must be at most 63 characters`, `Invalid db_cluster_alias '{{alias}}': must begin with a letter, contain only letters, digits and hyphens, and must not end with a hyphen or contain two consecutive hyphens`, or, for an alias that another member cluster uses in any case, `Invalid db_cluster_alias '{{alias}}': an alias '{{existing_alias}}' already exists`.

  **Aurora PostgreSQL:** **Member cluster alias:** a malformed alias fails with SQLSTATE `0A000` and a message that starts with `Invalid db_cluster_alias '<alias>':`.
+ **Aurora MySQL:** **Data mapping names:** a database, schema, or table name in a data mapping can hold any character except `.`, whitespace, control characters, characters above U\+FFFF, and the characters ``` `"` `'` `\` `,` `(` `/*` `*/`. It must not be empty or a reserved name. A write to `dbclustergroup_sys.data_mappings` with a name that contains one of those characters fails with error 1235 (SQLSTATE `42000`) and a message such as `Identifier name 'a.b' is invalid: it must not contain '.'`. A name over 64 characters fails with error 1059 (SQLSTATE `42000`) and the message `Identifier name '{{name}}' is too long`. A collocation name takes only letters, digits, `_`, `$`, and `-`.

  **Aurora PostgreSQL:** **Data mapping names:** a name that is too long or has a character that isn't allowed fails with SQLSTATE `0A000`.

## Prerequisites for database cluster groups for Aurora
<a name="databaseclustergroups-limitations-prereqs"></a>

Before you create or use a database cluster group for Aurora, make sure that you have the following:
+ An IAM identity with permission for the actions for database cluster groups for Aurora. See [IAM and API permissions](databaseclustergroups-iam.md).
+ Aurora DB clusters in the same account and Region. The DB clusters must run Aurora MySQL version 8.4.900 or Aurora PostgreSQL version 19.0.
+ To turn on routing, subnets in at least two Availability Zones of one VPC, and network access to the routing endpoint, on port 3306 for Aurora MySQL or port 5432 for Aurora PostgreSQL. See [Network access](databaseclustergroups-network.md).
+ A router user for each database user, and a member cluster user with the same name on each member cluster that the router user must reach. Router users log in with a password. On Aurora PostgreSQL, router users log in with a SCRAM-SHA-256 password.

Before Aurora adds a DB cluster to the group, it checks the following:
+ The status of the DB cluster is `available` or `creating`.
+ The engine of the DB cluster matches the engine of the group, and the DB cluster isn't a member of another group.
+ The backup retention period of the DB cluster is at least the backup retention period of the group.
+ The maintenance window of the DB cluster doesn't overlap the backup window of the group.

Joining a database cluster group for Aurora changes a few settings on a DB cluster. See [Member clusters](databaseclustergroups-architecture.md#databaseclustergroups-architecture-member-clusters). Aurora doesn't check DB parameter values, character set or encoding, or collation when you add a DB cluster. Align them yourself on every member cluster. A data movement job into an existing database on the destination member cluster fails its prechecks when the character set or encoding, or the collation or locale settings, of the two databases differ.

## Differences between Aurora MySQL and Aurora PostgreSQL
<a name="databaseclustergroups-limitations-engine-differences"></a>

The following table summarizes where database cluster groups behave differently on Aurora MySQL and Aurora PostgreSQL. Each row links to the section that describes the difference.


| Topic | Aurora MySQL | Aurora PostgreSQL | 
| --- | --- | --- | 
| [Supported engine version](databaseclustergroups-what-is.md#databaseclustergroups-wi-availability-and-pricing) | 8.4.900 | 19.0 | 
| [Major version upgrade of a member cluster](databaseclustergroups-upgrades.md#databaseclustergroups-upgrades-major) | Not available at preview | Not available at preview | 
| [Data mapping levels](databaseclustergroups-mapping-levels.md) | Database and table | Database, schema, and table | 
| [Connection modes](databaseclustergroups-sessions.md#databaseclustergroups-connection-modes) | No passthrough mode | Passthrough mode for databases with a database-level mapping | 
| [Database at sign-in](databaseclustergroups-connecting.md#databaseclustergroups-connecting-to-the-routing-endpoint) | Name a router database with USE or -D; USE at any point | Sign in to postgres\_dbclustergroup or a mapped database; a session can't change its database | 
| [Routing endpoint port](databaseclustergroups-network.md#databaseclustergroups-network-routing-endpoint) | 3306 (default) | 5432 | 
| [Router user sign-in](databaseclustergroups-router-users.md) | caching\_sha2\_password or mysql\_native\_password; user has a host part | SCRAM-SHA-256 only, no channel binding; no host part | 
| [Sign-in without TLS](databaseclustergroups-tls.md#databaseclustergroups-requiring-tls-on-the-routing-endpoint) | Error 3159 after credential checks | FATAL SQLSTATE 28000 before authentication | 
| [Client character set](databaseclustergroups-character-sets.md#databaseclustergroups-character-sets-connecting) | utf8mb4 handshake only (error 1115) | client\_encoding UTF8 only (SQLSTATE 22023) | 
| [Error codes](databaseclustergroups-error-reference.md) | MySQL error numbers (for example 1235; metadata errors 64000-64099) | SQLSTATE codes (for example 0A000) | 
| [Refused statement in a transaction](databaseclustergroups-sessions.md#databaseclustergroups-transaction-rules) | The transaction stays open | The transaction is aborted; later statements get 25P02 until ROLLBACK | 
| [Routed session settings](databaseclustergroups-routing-key.md#databaseclustergroups-routing-key-engines) | MySQL session variables, for example sql\_mode and time\_zone | DateStyle, TimeZone, default\_transaction\_isolation, client\_encoding | 
| [Pin value](databaseclustergroups-sql-set-router-cluster-pin.md#databaseclustergroups-sql-set-router-cluster-pin-syntax) | 'alias' or 'alias@database' | 'alias/database'; the database is required | 
| [Member table names](databaseclustergroups-scaleout-tables.md#databaseclustergroups-scaleout-member-table-definitions) | database.table | database.schema.table | 
| [Date and time routing keys](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions-comparing) | COLUMN accepts them | Only HASH accepts them (and uuid) | 
| [`VALUES IN RANGE`](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions-prefix) | Available for PREFIX | Not for PREFIX; MOD, integer COLUMN keys, and HASH only | 
| [String `HASH` (`cityhash`, `xxhash`, `md5`)](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-functions-hash) | Hashes under the key collation | Hashes raw bytes | 
| [Reading definitions](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-commands) | SHOW SCALEOUT and SHOW CREATE SCALEOUT statements | aurora\_scaleout\_\*() and aurora\_get\_scaleout\_\*def() functions | 
| [`scaleout_tables_preferred_member`](databaseclustergroups-sql-set-scaleout-tables-preferred-member.md) | Available | Not available (SET fails with 42704) | 
| [Identifier length in a data mapping](#databaseclustergroups-limitations-naming) | 64 characters | 63 bytes | 
| [Session list](databaseclustergroups-sysviews-router-processlist.md) | dbclustergroup\_sys.router\_processlist; end a session with KILL | pg\_catalog.router\_stat\_activity; end a session with pg\_terminate\_backend() | 
| [`EXPLAIN` routing details](databaseclustergroups-sql-explain.md#databaseclustergroups-sql-explain-usage) | Routing row in TRADITIONAL output; EXPLAIN ANALYZE of DML changes no rows | Router Details block in TEXT output; EXPLAIN ANALYZE of DML changes rows | 
| [Change data capture in a move](databaseclustergroups-data-movement.md#databaseclustergroups-data-movement-cdc) | Binary log | Logical replication slot | 
| [Foreign keys and triggers in a move](databaseclustergroups-move-considerations.md#databaseclustergroups-move-considerations-limitations) | A table with a foreign key is refused; triggers allowed in a database mapping | Foreign keys among moved tables are carried; user triggers are refused | 
| [Writes refused at cutover](databaseclustergroups-data-movement.md#databaseclustergroups-data-movement-cutover-writes) | Error 63927 (HY000) | SQLSTATE 57014 | 
| [Routing layer logs](databaseclustergroups-logging.md#databaseclustergroups-logging-routing-layer) | Error, audit, and slow query logs | One PostgreSQL log | 