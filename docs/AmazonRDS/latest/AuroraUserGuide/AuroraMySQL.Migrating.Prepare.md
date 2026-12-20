

# Preparing to migrate to Aurora MySQL

Preparation optimizes the source for the migration. The changes that you make here speed up the backup and restore, or the dump and load, and make replication more efficient. 

For example, with a primary key on every table, a logical dump can split tables into parallel chunks. With `WRITESET` dependency tracking, the DB cluster can apply more of the replicated changes in parallel. A faster backup and restore or load also shortens the time to cutover, because fewer changes accumulate on the source for replication to apply.

Preparation also checks for table types, privileges, and settings that the DB cluster handles differently, so that they don't interrupt a backup, restore, or load partway through.

Preparation covers the following areas:
+ [Prechecks for all migrations](#AuroraMySQL.Migrating.Prepare.Checks) – Version, table design, privileges, and settings that every method depends on.
+ [Additional prechecks for logical migration](#AuroraMySQL.Migrating.Prepare.Logical) and [Additional prechecks for physical migration](#AuroraMySQL.Migrating.Prepare.Physical) – Checks for the method that you use.
+ [Definers and privileges](#AuroraMySQL.Migrating.Prepare.Definers) – Accounts and stored objects that rely on privileges that the master user can't grant.
+ [Preparing the source for replication](#AuroraMySQL.Migrating.Prepare.Source) – Binlog settings on the source, if you replicate after the restore or load.
+ [Preparing the target DB cluster](#AuroraMySQL.Migrating.Prepare.Target) – Parameter groups, instance size, and replication settings on the DB cluster.

Rehearse the migration at least once before you migrate. Back up and restore, or dump and load, a copy of the source into a test DB cluster, and time each phase. The times tell you how long to keep binlogs on the source and approximately how long the migration takes. The rehearsal also tests the restore or load before you rely on it. Test every change on a copy of the source first. If you can, take the real backup during a quieter period on the source.

If the source is an RDS for MySQL DB instance and you migrate with a DB snapshot or an Aurora read replica, run the prechecks for all migrations and prepare the target. To list the tables to convert, use the query in [Additional prechecks for physical migration](#AuroraMySQL.Migrating.Prepare.Physical). The other logical and physical prechecks don't apply, and an Aurora read replica sets up replication for you. For table types, see [Reducing the amount of space required to migrate data into Amazon Aurora MySQL](AuroraMySQL.Migrating.RDSMySQL.Snapshot.md#AuroraMySQL.Migrating.RDSMySQL.PreImport).

## Prechecks for all migrations
<a name="AuroraMySQL.Migrating.Prepare.Checks"></a>

Run the following checks on the source whichever migration method you use. Several checks on this page query `information_schema`, which can be slow and add load to a source with many tables. If you can, run them on a replica of the source. See [Optimizing INFORMATION\_SCHEMA Queries](https://dev.mysql.com/doc/refman/8.4/en/information-schema-optimization.html) in the *MySQL Reference Manual*.


| Check | Why | How | 
| --- | --- | --- | 
| Version | Physical migration needs the same major version as the source, and a source minor version no higher than the DB cluster's MySQL-compatible version (see [Considerations for physical migrations](AuroraMySQL.Migrating.ExtMySQL.S3.md#AuroraMySQL.Migrating.ExtMySQL.S3.Limits)). In a logical migration, the source and the DB cluster can run different MySQL versions. To replicate between them, see [Replication Compatibility Between MySQL Versions](https://dev.mysql.com/doc/refman/8.4/en/replication-compatibility.html) in the MySQL Reference Manual. | Compare `SELECT VERSION();` on the source with the MySQL-compatible version of the Aurora MySQL version you choose.<br />If the major versions differ, run the following command, replacing {{admin}} and {{source}} with your user name and host: `mysqlsh {{admin}}@{{source}} -- util check-for-server-upgrade --target-version={{mysql-compatible-version}}`, and test-load the dump on a copy first. If the major versions aren't consecutive, MySQL Shell loads the dump only with `ignoreVersion` (see [Step 2: Load the dump into the DB cluster](AuroraMySQL.Migrating.Logical.md#AuroraMySQL.Migrating.Logical.Load)).<br />For information about changes between versions, see [Upgrading MySQL](https://dev.mysql.com/doc/refman/8.4/en/upgrading.html) in the *MySQL Reference Manual*. | 
| Largest tables | The largest tables set how long the backup and restore, or the dump and load, take. Their sizes tell you how long to keep binlogs for replication, and which tables to time in a rehearsal. | Query information\_schema.tables ordered by data\_length \+ index\_length, and note the largest tables and their sizes. On MySQL 8.0 and later, run SET SESSION information\_schema\_stats\_expiry = 0; first, so that the sizes are current rather than cached. | 
| Tables without a primary key | A logical dump can't split them into parallel chunks. During replication, WRITESET dependency tracking can't track row-level dependencies for changes to them and falls back to commit order, so the DB cluster can apply fewer of those changes in parallel. | To list tables without a primary key, run the following query. The `not_null_unique_key` column names a unique key on `NOT NULL` columns if the table has one. On MySQL 8.0.30 and later, run `SET SESSION show_gipk_in_create_table_and_information_schema = ON;` first, so that tables with a generated invisible primary key don't appear.<pre>SELECT t.table_schema, t.table_name, u.index_name AS not_null_unique_key<br />  FROM information_schema.tables t<br />  LEFT JOIN (SELECT table_schema, table_name, MIN(index_name) AS index_name<br />               FROM (SELECT table_schema, table_name, index_name<br />                       FROM information_schema.statistics<br />                      WHERE non_unique = 0<br />                      GROUP BY table_schema, table_name, index_name<br />                     HAVING SUM(nullable = 'YES') = 0) k<br />              GROUP BY table_schema, table_name) u<br />    ON u.table_schema = t.table_schema AND u.table_name = t.table_name<br /> WHERE t.table_type = 'BASE TABLE'<br />   AND t.table_schema NOT IN ('mysql','sys','performance_schema','information_schema')<br />   AND NOT EXISTS (SELECT 1 FROM information_schema.statistics p<br />                    WHERE p.table_schema = t.table_schema AND p.table_name = t.table_name<br />                      AND p.index_name = 'PRIMARY')<br /> ORDER BY t.table_schema, t.table_name;</pre><br />Add a primary key on the source. It speeds up both a logical dump and replication, and the tables keep it after the migration. Adding a primary key rebuilds the table, which can take a long time and extra space on large tables, so evaluate the impact on your source first (see [Primary Key Operations](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html#online-ddl-primary-key-operations) in the *MySQL Reference Manual*). On MySQL 8.0.30 and later, you can use a generated invisible primary key (see [Generated Invisible Primary Keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-gipks.html)). A key that MySQL Shell adds during a logical load (`createInvisiblePKs`) speeds up the load and stays on the DB cluster's tables, but it doesn't help replication from the source. | 
| Engines and row formats | Aurora MySQL stores only uncompressed InnoDB tables. A physical restore converts other engines and row formats, which takes extra time and space. A logical load converts them as it loads, so this check applies only to physical migration. | You don't have to convert them before the migration. Converting them first, online on the source or on a replica, shortens the restore. See [Additional prechecks for physical migration](#AuroraMySQL.Migrating.Prepare.Physical). | 
| Definers and privileges | Objects and accounts often rely on SUPER or other privileges that the master user can't grant. A narrower privilege often does the same job. | For more information, see [Definers and privileges](#AuroraMySQL.Migrating.Prepare.Definers) and [Master user account privileges](UsingWithRDS.MasterAccounts.md). | 
| Character sets and collations | New objects on the DB cluster use its parameter group defaults. | Set the same server defaults in the DB cluster parameter group. | 
| Settings fixed at creation | Like MySQL 8.0 and later, Aurora MySQL version 3 and higher lets you set lower\_case\_table\_names only when the server is initialized, which is when the DB cluster is created. The value must match the source. | If the source uses a nondefault value, set the same value in the custom DB cluster parameter group before you create the DB cluster. See [Parameter changes for Aurora MySQL version 3](AuroraMySQL.Compare-v2-v3.md#AuroraMySQL.mysql80-parameter-changes) and [Identifier Case Sensitivity](https://dev.mysql.com/doc/refman/8.4/en/identifier-case-sensitivity.html) in the MySQL Reference Manual. | 
| Long-running queries | A consistent backup or dump takes a brief global lock that waits behind them, and the backup or dump can stall or fail. | Just before you start the backup or dump, look for long-running queries in information\_schema.processlist and for open transactions in information\_schema.innodb\_trx. Wait for them to finish, or end them, and then start. Or take the backup or dump from a replica, so that the lock doesn't affect applications on the source, and run the same check on the replica. See [Preparing the source for replication](#AuroraMySQL.Migrating.Prepare.Source). | 
| Plugins and components | A physical restore doesn't migrate plugins or components, and a logical dump doesn't include them. Applications, accounts, and settings that depend on them, such as an authentication plugin or an audit plugin, don't work on the DB cluster until you set up an equivalent. | List the plugins and components that the source uses: SELECT plugin\_name, plugin\_library FROM information\_schema.plugins WHERE plugin\_library IS NOT NULL; and, on MySQL 8.0 and later, SELECT \* FROM mysql.component;. For each one, check whether the DB cluster supports it or offers an equivalent, and plan for whatever depends on it. | 
| Local disk space | A backup or dump that you write to a local directory needs free space for the whole backup or dump on the host that writes it: the source host for Percona XtraBackup, or the client host for MySQL Shell. An uncompressed backup is approximately the size of the data. If the backup shares a disk with the source's data directory, a full disk also affects the source. | Compare the size of the data (see *Largest tables*) with the free space on that host. If the backup or dump doesn't fit, do one of the following:<br />+ Stream the backup to Amazon S3 (see [Creating a full backup with Percona XtraBackup](AuroraMySQL.Migrating.ExtMySQL.S3.md#AuroraMySQL.Migrating.ExtMySQL.S3.Backup.Full)).<br />+ Dump directly to Amazon S3 (see [Step 1: Dump the source](AuroraMySQL.Migrating.Logical.md#AuroraMySQL.Migrating.Logical.Dump)).<br />+ Attach and mount an Amazon EBS volume with enough free space on an Amazon EC2 host, and write the backup or dump to it.<br />+ Take the backup on a replica. | 

## Additional prechecks for logical migration
<a name="AuroraMySQL.Migrating.Prepare.Logical"></a>

For a logical migration with MySQL Shell, also run the following checks.


| Check | How | 
| --- | --- | 
| Secondary indexes | Index builds are usually the slowest part of a load. Decide for each large table whether to build them after the data or during the load (see [Secondary indexes: building them after or during the load](AuroraMySQL.BestPractices.BulkLoad.md#AuroraMySQL.BestPractices.BulkLoad.Indexes)), and time a load of the largest table. | 
| Client host | The CPU of the host that runs MySQL Shell limits dump and load speed. Use an Amazon EC2 instance in the DB cluster's Region with a vCPU for each thread. For the space that a local dump needs, see Local disk space in [Prechecks for all migrations](#AuroraMySQL.Migrating.Prepare.Checks). | 
| Tables in general tablespaces | The master user can't create tablespaces, so a load that includes a `TABLESPACE` clause fails with MySQL error 3510. To list these tables on MySQL 8.0 and later, run the following query:<pre>SELECT t.NAME AS table_name, s.NAME AS tablespace_name<br />  FROM information_schema.INNODB_TABLES t<br />  JOIN information_schema.INNODB_TABLESPACES s ON s.SPACE = t.SPACE<br /> WHERE s.SPACE_TYPE = 'General' AND s.NAME <> 'mysql';</pre><br />On MySQL 5.7, use `INNODB_SYS_TABLES` and `INNODB_SYS_TABLESPACES` in place of `INNODB_TABLES` and `INNODB_TABLESPACES`. If the query returns any tables, dump with `--compatibility=strip_tablespaces` (see [Logical migration to Aurora MySQL by using MySQL Shell](AuroraMySQL.Migrating.Logical.md)). | 
| Binlogs for replication | If you plan to replicate after the load, size binlog retention from the dump and load times of your rehearsal. Set it on the source before you start the dump (see [Preparing the source for replication](#AuroraMySQL.Migrating.Prepare.Source)). | 

## Additional prechecks for physical migration
<a name="AuroraMySQL.Migrating.Prepare.Physical"></a>

The source must meet the requirements in [Considerations for physical migrations](AuroraMySQL.Migrating.ExtMySQL.S3.md#AuroraMySQL.Migrating.ExtMySQL.S3.Limits). In addition, the restore converts MyISAM tables and compressed tables or pages to uncompressed InnoDB, which needs extra time and space. To list these tables, run the following query on the source:

```sql
SELECT table_schema, table_name, engine, row_format, create_options,
       ROUND((data_length + index_length) / POWER(1024, 2)) AS size_mib
  FROM information_schema.tables
 WHERE table_type = 'BASE TABLE'
   AND table_schema NOT IN ('mysql','sys','performance_schema','information_schema')
   AND (engine <> 'InnoDB' OR row_format = 'Compressed'
        OR LOWER(create_options) LIKE '%key_block_size=%'
        OR (LOWER(create_options) LIKE '%compression=%'
            AND LOWER(create_options) NOT LIKE '%compression="none"%'));
```

A table that you convert with `COMPRESSION="none"` no longer appears in this list, even if its existing pages are still compressed. After you convert it, run `OPTIMIZE TABLE` on it so that its existing pages are rewritten uncompressed.

Then choose one of the following:
+ **Convert the tables, then migrate physically.** Converting first shortens the restore, so fewer changes accumulate on the source for replication to apply. You can often convert online, on the source or on a replica. Use the following statements:
  + MyISAM tables: `ALTER TABLE {{t}} ENGINE=InnoDB`.
  + Compressed tables: `ALTER TABLE {{t}} ROW_FORMAT=DYNAMIC KEY_BLOCK_SIZE=0`. Without `KEY_BLOCK_SIZE=0`, the statement fails with error 1478 when `innodb_strict_mode` is on (the default).
  + Compressed pages: `ALTER TABLE {{t}} COMPRESSION="none"`, then `OPTIMIZE TABLE {{t}}`. The `ALTER TABLE` statement affects only pages written after it, so the pages already on disk stay compressed until `OPTIMIZE TABLE` rebuilds the table.

  For the ways to rebuild a table, see [Rebuilding or Repairing Tables or Indexes](https://dev.mysql.com/doc/refman/8.4/en/rebuilding-tables.html) in the *MySQL Reference Manual*. You can convert in one of the following ways:
  + **On the source, with `ALTER TABLE`.** This is the simplest way, but converting a large table on a busy source takes time and adds load.
  + **On the source, with an online schema change tool.** Use a tool such as `pt-online-schema-change` (see [Percona Toolkit](https://docs.percona.com/percona-toolkit/) on the Percona website), gh-ost (see [gh-ost](https://github.com/github/gh-ost) on the GitHub website), or Spirit (see [Spirit](https://github.com/block/spirit) on the GitHub website). The tool copies each table in the background while the source stays open for writes, which reduces the impact on a busy source. Check each tool's requirements before you choose one. For example, gh-ost and Spirit need row-based binary logging and don't support tables with foreign keys or triggers. Spirit also supports only MySQL 8.0 and later, and only tables with a primary key.
  + **On a replica of the source.** Convert the tables on the replica, take the backup from the replica, and after the restore, replicate from the replica. The replica must meet the same requirements as the source and the settings in [Preparing the source for replication](#AuroraMySQL.Migrating.Prepare.Source). The conversion doesn't affect the primary.
+ **Migrate physically without converting.** The restore converts the tables, so you don't change anything on the source. The conversion makes the restore take longer, so more changes accumulate on the source for replication to apply after the restore.
+ **Migrate logically.** A logical load rewrites every table and changes the engine and row format as it loads, so it doesn't need the conversion. When large tables need converting, a logical migration can be more efficient than converting them and then migrating physically.

Which is faster depends on your tables and workload. If you aren't sure, test both on a copy of the source.

## Definers and privileges
<a name="AuroraMySQL.Migrating.Prepare.Definers"></a>

When you create a DB cluster, the master user gets a fixed set of privileges (see [Master user account privileges](UsingWithRDS.MasterAccounts.md) and [Role-based privilege model](AuroraMySQL.Compare-80-v3.md#AuroraMySQL.privilege-model)), without `SUPER`, `FILE`, or `SHUTDOWN`. Before you migrate, find the accounts and stored objects on the source that need privileges the master user doesn't have.


| Check | What goes wrong | What to do | 
| --- | --- | --- | 
| Definer accounts that don't exist on the DB cluster, or that have privileges that it doesn't support | Objects import, but fail when they run if the definer account doesn't exist on the DB cluster or lacks the privileges they need. | Create the definer accounts on the DB cluster first, or change the definer to an account that exists there. In a MySQL Shell dump, strip\_definers does this for you (see [Step 1: Dump the source](AuroraMySQL.Migrating.Logical.md#AuroraMySQL.Migrating.Logical.Dump)). The master user can create objects with another account as the definer (SET\_USER\_ID on version 3, SET\_ANY\_DEFINER on version 8.4). If the definer accounts exist on the DB cluster, you don't need strip\_definers. | 
| Accounts with SUPER, FILE, SHUTDOWN, CREATE TABLESPACE, or dynamic privileges such as SYSTEM\_VARIABLES\_ADMIN | A physical import drops these privileges. In a MySQL Shell load, the GRANT fails and, by default, stops the load (see [Step 2: Load the dump into the DB cluster](AuroraMySQL.Migrating.Logical.md#AuroraMySQL.Migrating.Logical.Load)). | Recreate the accounts with supported privileges only. The supported dynamic privileges differ by version: see [Role-based privilege model](AuroraMySQL.Compare-80-v3.md#AuroraMySQL.privilege-model) for version 3 and [rds\_superuser\_role](AuroraMySQL.Compare-v84-community.md#AuroraMySQL.Compare-v84-community.rds-superuser) for version 8.4. A physical migration doesn't import dynamic privileges, so grant them after the restore. | 
| Functions and triggers created while binary logging is on | Without SUPER, CREATE FUNCTION and CREATE TRIGGER fail. | If binary logging is turned on in the DB cluster and the dump contains functions or triggers, set log\_bin\_trust\_function\_creators to 1 in the DB parameter group before a logical load. By default, binary logging is off in Aurora MySQL (binlog\_format is OFF), and you don't need this setting. When it's set to 1, accounts without SUPER can create functions whose binary logging might not be safe. After the load, decide whether to set it back. | 

### Finding the definers of stored objects
<a name="AuroraMySQL.Migrating.ExtMySQL.Prechecks.Objects"></a>

List every definer and how many objects use it, then compare the list with the accounts that you plan to create on the DB cluster:

```sql
SELECT 'routine' AS type, routine_schema AS db, definer, COUNT(*) AS objects
  FROM information_schema.routines WHERE routine_schema NOT IN ('mysql','sys') GROUP BY 1,2,3
UNION ALL SELECT 'view', table_schema, definer, COUNT(*)
  FROM information_schema.views WHERE table_schema NOT IN ('mysql','sys') GROUP BY 1,2,3
UNION ALL SELECT 'trigger', trigger_schema, definer, COUNT(*)
  FROM information_schema.triggers WHERE trigger_schema NOT IN ('mysql','sys') GROUP BY 1,2,3
UNION ALL SELECT 'event', event_schema, definer, COUNT(*)
  FROM information_schema.events WHERE event_schema NOT IN ('mysql','sys') GROUP BY 1,2,3;
```

### User accounts with unsupported privileges
<a name="AuroraMySQL.Migrating.ExtMySQL.Prechecks.Users"></a>

The following query lists accounts with static privileges that Aurora MySQL doesn't support and every dynamic privilege that accounts hold. Compare the dynamic privileges with the list for your target version: [Role-based privilege model](AuroraMySQL.Compare-80-v3.md#AuroraMySQL.privilege-model) for version 3, or [rds\_superuser\_role](AuroraMySQL.Compare-v84-community.md#AuroraMySQL.Compare-v84-community.rds-superuser) for version 8.4.

On MySQL 8.0 and later, run the following query:

```sql
SELECT user, host, 'static' AS kind FROM mysql.user
 WHERE user NOT LIKE 'mysql.%'
   AND (Super_priv = 'Y' OR File_priv = 'Y' OR Shutdown_priv = 'Y' OR Create_tablespace_priv = 'Y')
UNION ALL
SELECT user, host, priv FROM mysql.global_grants
 WHERE user NOT LIKE 'mysql.%'
 ORDER BY user, host;
```

On MySQL 5.7, which has no dynamic privileges, run the following query instead:

```sql
SELECT user, host FROM mysql.user
 WHERE user NOT LIKE 'mysql.%'
   AND (Super_priv = 'Y' OR File_priv = 'Y' OR Shutdown_priv = 'Y' OR Create_tablespace_priv = 'Y')
 ORDER BY user, host;
```

To see one account's full grants, run `SHOW GRANTS FOR '{{user}}'@'{{host}}';`.

## Preparing the source for replication
<a name="AuroraMySQL.Migrating.Prepare.Source"></a>

If you plan to replicate after the restore or load, apply the following settings on the source before you take the backup or dump.


| Setting | Why | Details | 
| --- | --- | --- | 
| Binary logging, binlog\_format=ROW | Row events replicate the same way on the target. ROW is the default in MySQL 5.7.7 and later. | [1. Turn on binary logging on the replication source](AuroraMySQL.Replication.MySQL.SettingUp.md#AuroraMySQL.Replication.MySQL.EnableBinlog)<br />For the trade-offs between formats, see [Binary Logging Formats](https://dev.mysql.com/doc/refman/8.4/en/binary-log-formats.html) in the *MySQL Reference Manual*. | 
| Binlog retention | Every binlog from the start of the backup or dump until cutover must still exist. | Size retention to cover the backup or dump, the upload, the restore or load, and the time that replication takes to catch up, plus a margin. Measure each phase in a rehearsal on a copy.<br />To set it on Amazon RDS and Aurora sources, use `mysql.rds_set_configuration('binlog retention hours', {{n}})`. For the allowed values, see [mysql.rds\_set\_configuration](mysql-stored-proc-configuring.md#mysql_rds_set_configuration). On other sources, use `binlog_expire_logs_seconds`.<br />If the backup and restore take longer than the source can keep binlogs, take the backup on a replica, or shorten the backup and restore. An Aurora read replica doesn't need this setting, because Amazon RDS keeps the binlogs that its own read replicas still need.<br />Binlogs that you keep longer use storage on the source until retention ends. Monitor the source's storage until cutover: on RDS for MySQL, the `FreeStorageSpace` and `BinLogDiskUsage` metrics; on Aurora MySQL, `SumBinaryLogSize`; on other sources, the free space on the disk that holds the binlogs. After cutover, set retention back (see [Cutting over to the DB cluster](AuroraMySQL.Migrating.Replicate.md#AuroraMySQL.Migrating.Cutover)).<br />For more information, see [2. Retain binary logs on the replication source until no longer needed](AuroraMySQL.Replication.MySQL.SettingUp.md#AuroraMySQL.Replication.MySQL.RetainBinlogs). | 
| GTIDs (optional) | Not required. Replication can also start from a binlog file and position. With GTIDs, replication can start from the GTID set of the backup or dump and restart safely. | [Using GTID-based replication](mysql-replication-gtid.md) | 
| binlog\_transaction\_dependency\_tracking=WRITESET (MySQL 8.0; the default behavior in 8.4) | Turn on this setting. With it, the DB cluster can apply independent transactions in parallel and catch up faster. Without it, the DB cluster applies in parallel only transactions that committed together on the source. | [Multithreaded binary log replication](binlog-optimization.md#binlog-optimization-multithreading) | 
| Replication user | The DB cluster connects to the source with it. | [5. Create a replication user on your replication source](AuroraMySQL.Replication.MySQL.SettingUp.md#AuroraMySQL.Replication.MySQL.CreateReplUser) | 
| Backup or dump on a replica | Keeps the I/O and CPU off the primary. | The replica needs the preceding settings and log\_replica\_updates (log\_slave\_updates on MySQL 5.7) on, so that its binlogs include the source's changes. Replicate from that replica after the restore or load. | 

## Preparing the target DB cluster
<a name="AuroraMySQL.Migrating.Prepare.Target"></a>

Prepare the DB cluster for the load and for replication as follows:
+ Create custom DB cluster and DB parameter groups before you create the DB cluster. Set the source's nondefault settings that your applications rely on, such as `sql_mode` and `time_zone`, and the settings that the checks call for: the character set defaults and, for version 3 and higher, `lower_case_table_names` (see [Prechecks for all migrations](#AuroraMySQL.Migrating.Prepare.Checks)). Some settings have different defaults on Aurora MySQL, and some are managed by Aurora and can't be changed.

  For example, on MySQL 8.0 and later, the following query lists the settings on the source that aren't at their compiled defaults. The list also includes settings such as paths and ports, which don't apply to the DB cluster.

  ```sql
  SELECT vi.VARIABLE_NAME, gv.VARIABLE_VALUE, vi.VARIABLE_SOURCE
    FROM performance_schema.variables_info vi
    JOIN performance_schema.global_variables gv USING (VARIABLE_NAME)
   WHERE vi.VARIABLE_SOURCE <> 'COMPILED'
   ORDER BY vi.VARIABLE_NAME;
  ```

  The query doesn't list settings that the source leaves at their MySQL defaults. The DB cluster's defaults can differ from MySQL's, for example for `sql_mode` and `time_zone`, so also check the defaults of the parameter groups that the DB cluster will use. For more information, see [The variables\_info Table](https://dev.mysql.com/doc/refman/8.4/en/performance-schema-variables-info-table.html) in the *MySQL Reference Manual*.
+ For a logical load and while replication catches up, size the writer and add only the reader instances that you need, as described in [Configuring the DB cluster for the load](AuroraMySQL.BestPractices.BulkLoad.md#AuroraMySQL.BestPractices.BulkLoad.Target). For a physical restore, a larger instance class might not shorten the restore; test it before you rely on it.
+ Before replication starts, set `replica_parallel_workers` above 1, keep `replica_preserve_commit_order` on, and make sure that `replica_parallel_type` is `LOGICAL_CLOCK`. Versions compatible with MySQL 8.0.26 and earlier default to `DATABASE`, which applies changes to one database serially. See [Multithreaded binary log replication](binlog-optimization.md#binlog-optimization-multithreading).