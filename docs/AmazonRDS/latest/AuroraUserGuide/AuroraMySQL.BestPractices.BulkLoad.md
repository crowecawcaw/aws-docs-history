

# Best practices for loading data into Aurora MySQL

These practices apply to any bulk load into an Aurora MySQL DB cluster, for example a MySQL Shell `util.loadDump`, a `myloader` load, `LOAD DATA FROM S3`, or `LOAD DATA LOCAL INFILE`. They are recommendations, not guarantees. Their effect depends on your tables, so time a test load of your largest tables and compare.

A load has the following stages, and each section of this topic covers one of them:

1. [Configuring the DB cluster for the load](#AuroraMySQL.BestPractices.BulkLoad.Target)

1. [Configuring large tables for the load](#AuroraMySQL.BestPractices.BulkLoad.Tables)

1. [How indexes affect a load](#AuroraMySQL.BestPractices.BulkLoad.Concepts), then [Choosing primary keys for a load](#AuroraMySQL.BestPractices.BulkLoad.PrimaryKeys) and [Secondary indexes: building them after or during the load](#AuroraMySQL.BestPractices.BulkLoad.Indexes)

1. [Running the load](#AuroraMySQL.BestPractices.BulkLoad.Mechanics)

1. [Monitoring the load](#AuroraMySQL.BestPractices.BulkLoad.Monitor)

1. [After the load](#AuroraMySQL.BestPractices.BulkLoad.After)

## Configuring the DB cluster for the load
<a name="AuroraMySQL.BestPractices.BulkLoad.Target"></a>

Before the load, configure the DB cluster as described in the following table.


| Area | Recommendation | 
| --- | --- | 
| Writer instance class | Use a larger writer for the load. Writes to the Aurora cluster volume go over the network, and a larger instance class has more network bandwidth. It also has more vCPUs and memory for the load, and more local storage for the sorts that build secondary indexes. For the local storage of each instance class, see [Temporary storage limits for Aurora MySQL](AuroraMySQL.Managing.Performance.md#AuroraMySQL.Managing.TempStorage). To monitor network throughput during the load, see [Network throughput](aurora-mysql-troubleshooting-workload.md#ams-workload-network). Size the class for the index builds and for the data load. Scale the writer down after the load and before you cut over, because changing the instance class restarts the writer. See [Modifying an Amazon Aurora DB cluster](Aurora.Modifying.md). | 
| Reader instances | Remove reader instances that you don't need during the load, and add them after the load. The writer sends its changes to every reader over the network, so each reader adds network traffic on the writer. | 
| Loader host | Run the loader on one host in the same Availability Zone as the writer, or load directly from Amazon S3. For the Amazon S3 options, see [Running the load](#AuroraMySQL.BestPractices.BulkLoad.Mechanics). | 
| Binary logging | On Aurora MySQL, `binlog_format` is `OFF` by default. Keep it off during the load unless you need binlogs from the DB cluster, for example to replicate back to a migration source as a fallback. To turn it on later, you must reboot the DB cluster.<br />If binary logging is on, you can turn it off in each load session with `SET SESSION sql_log_bin = 0`. With MySQL Shell, use the `skipBinlog: true` option instead. Also set binlog retention, so that binlogs from the load don't keep growing the cluster volume.<br />For more information, see [1. Turn on binary logging on the replication source](AuroraMySQL.Replication.MySQL.SettingUp.md#AuroraMySQL.Replication.MySQL.EnableBinlog) and [2. Retain binary logs on the replication source until no longer needed](AuroraMySQL.Replication.MySQL.SettingUp.md#AuroraMySQL.Replication.MySQL.RetainBinlogs). | 
| Storage configuration | For an I/O-heavy load, use Aurora I/O-Optimized. See [Storage configurations for Amazon Aurora DB clusters](Aurora.Overview.StorageReliability.md#aurora-storage-type). | 
| Parameter groups | Make load-time changes in custom parameter groups, and reset them after the load. For example, innodb\_sort\_buffer\_size is an instance-level parameter that takes effect after a reboot. Turn off logging that you don't need during the load, such as the general log (general\_log), the slow query log (slow\_query\_log), and Advanced Auditing (server\_audit\_logging). Each statement that the load runs can add a log write. Turn them back on after the load. Don't change durability settings for the load. See [Amazon Aurora DB cluster and DB instance parameters](USER_WorkingWithDBClusterParamGroups.md#Aurora.Managing.ParameterGroups) and [Using Advanced Auditing with an Amazon Aurora MySQL DB cluster](AuroraMySQL.Auditing.md). | 

## Configuring large tables for the load
<a name="AuroraMySQL.BestPractices.BulkLoad.Tables"></a>

A table in its own tablespace grows in small steps by default: one page, one extent, or four extents at a time, depending on its size. During a bulk load, a large table grows many times. When many sessions insert into the same table, these frequent extensions can become a point of contention. For a large table, set the `AUTOEXTEND_SIZE` table option to grow it in larger steps during the load, for example 64 MB. Fewer, larger extensions also reduce fragmentation. The value is a multiple of 4 MB, up to 4 GB. Set it only on the large tables, because InnoDB allocates each step in advance. For more information, see [Tablespace AUTOEXTEND\_SIZE Configuration](https://dev.mysql.com/doc/refman/8.4/en/innodb-tablespace-autoextend-size.html) in the MySQL documentation.

In the following example, replace {{db\_name}} and {{table\_name}} with your database and table names.

```sql
ALTER TABLE {{db_name}}.{{table_name}} AUTOEXTEND_SIZE = 64M, ALGORITHM = INPLACE, LOCK = NONE;
```

The change doesn't rebuild the table, so it finishes quickly, and you can reset it after the load. Set it before the rows arrive. For example, with MySQL Shell, load the schema first with `loadData: false` and `loadIndexes: false`, set the option on the large tables, and then load the rows with `loadDdl: false`. Without `loadIndexes: false`, the first step builds the deferred secondary indexes on the empty tables, and the rows then load into fully indexed tables. You can also set the option in the `CREATE TABLE` statements before you load them.

```javascript
util.loadDump("{{/backup/dump1}}", {loadData: false, loadIndexes: false, deferTableIndexes: "all",
    progressFile: "{{/tmp/load-progress.json}}"})
// Run ALTER TABLE ... AUTOEXTEND_SIZE on the large tables here.
util.loadDump("{{/backup/dump1}}", {loadDdl: false, deferTableIndexes: "all",
    progressFile: "{{/tmp/load-progress.json}}"})
```

## How indexes affect a load
<a name="AuroraMySQL.BestPractices.BulkLoad.Concepts"></a>

The following table describes how each kind of index affects the speed of a load.


| Index | What happens during a load | 
| --- | --- | 
| Primary key (clustered index) | InnoDB stores rows in primary key order. InnoDB appends rows that arrive in that order to the last page, so writes are sequential, pages are full, and the working set in the buffer pool stays small. InnoDB inserts rows in random key order, such as random universally unique identifiers (UUIDs), in the middle of the tree. This splits pages, leaves them partly empty, and causes more I/O. | 
| Secondary indexes | Each secondary index is ordered by its own key columns, not by the primary key. Even a load in primary key order inserts into them in random order. When an index is larger than the buffer pool, each insert becomes a random read and write of an index page, and a unique index also checks each row for duplicates. | 
| Primary key width | Each secondary index entry stores the full primary key value as its pointer to the row. A wide primary key, such as a composite key or a UUID stored as CHAR, makes every secondary index larger: more bytes written for each row, more pages, more temporary space for a deferred build, and less of each index in the buffer pool. Keep only the keys that the application needs: a narrow primary key, a surrogate key only where the natural key is wide or random, and a UNIQUE key only where you need the database to enforce uniqueness. | 
| Page splits under concurrency | When many sessions insert into the same table, they wait on each other while an index page splits. Past a point, more sessions on one table lower its insert rate. Spread sessions across tables, and limit the sessions on any one table (see [Running the load](#AuroraMySQL.BestPractices.BulkLoad.Mechanics)). To count page splits during a test load, read the index\_page\_splits counter in information\_schema.innodb\_metrics. The counter is off by default. To turn it on, set innodb\_monitor\_enable in the DB parameter group. The parameter is dynamic, so you don't need to reboot. | 

For more information, see [Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html) and [Sorted Index Builds](https://dev.mysql.com/doc/refman/8.4/en/sorted-index-builds.html) in the MySQL documentation.

## Choosing primary keys for a load
<a name="AuroraMySQL.BestPractices.BulkLoad.PrimaryKeys"></a>

Where the schema allows, apply the following to the tables that you load:
+ **Give every table a primary key.** A loader can't split a table without one into chunks, so it loads the table in one session. To find tables without one, see [Prechecks for all migrations](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Checks).
+ **Load rows in primary key order.** MySQL Shell dumps and loads tables in primary key chunks.
+ **Use a narrow, increasing primary key**, such as `BIGINT AUTO_INCREMENT`.
+ **Keep random values out of the primary key.** If a column with random values, such as a UUID, only needs to be unique, make it a `UNIQUE` key and add a surrogate primary key: a `BIGINT AUTO_INCREMENT` column, or, on MySQL 8.0.30 and later, a generated invisible primary key (see [Generated Invisible Primary Keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-gipks.html) in the MySQL documentation). The `UNIQUE` key is one more secondary index to maintain.
+ **If a UUID must stay the primary key, store it in time order** as `BINARY(16)`. For version 1 UUIDs, use `UUID_TO_BIN({{uuid}}, 1)`, which moves the time bits into order, and read them back with `BIN_TO_UUID({{col}}, 1)`. You can also generate time-ordered UUIDs, such as version 7, in the application. See [UUID\_TO\_BIN()](https://dev.mysql.com/doc/refman/8.4/en/miscellaneous-functions.html#function_uuid-to-bin) in the MySQL documentation.

For example, a version 1 UUID starts with its fastest-changing time bits. Stored as `BINARY(16)` without `UUID_TO_BIN({{uuid}}, 1)`, its values arrive in random order. After the table grows larger than the buffer pool, inserts slow down and waits on table I/O dominate. A time-ordered key keeps a steady insert rate.

## Secondary indexes: building them after or during the load
<a name="AuroraMySQL.BestPractices.BulkLoad.Indexes"></a>

For each large table, choose an approach based on the table's size and its number of secondary indexes. If you aren't sure, time a test load of the largest tables both ways.


| Approach | Benefits | Costs | 
| --- | --- | --- | 
| Build after the load (deferred) | Rows load faster, in primary key order, with no secondary index maintenance. InnoDB then builds each index once, with a sort and a sequential, bottom-up build with full pages. | A separate phase after the data load. This phase takes longer for larger tables and for tables with more or wider secondary indexes. The sort uses the writer's local storage, which depends on the instance class (see [Temporary storage limits for Aurora MySQL](AuroraMySQL.Managing.Performance.md#AuroraMySQL.Managing.TempStorage)), so very large tables or many wide indexes can run out of space or run long. | 
| Build during the load | No phase after the load and no large sort files. | Inserts are slower, because every row updates every index, with more random I/O and buffer pool pressure. This approach can still be the better choice for a few very large tables with several secondary indexes, especially on smaller instance classes. | 
| Migrate physically instead | Indexes arrive already built, so a very large or index-heavy database avoids the rebuild. See [Choosing a migration path](AuroraMySQL.Migrating.md#AuroraMySQL.Migrating.ChoosePath). | Physical migration has source and version requirements, and the restore has its own phases. | 

If you build indexes after the load, the following settings control the build. Set the session settings in each loader session, with `sessionInitSql` for MySQL Shell or in the `[myloader_session_variables]` section for `myloader` (see [Running the load](#AuroraMySQL.BestPractices.BulkLoad.Mechanics)). `innodb_ddl_threads` and `innodb_ddl_buffer_size` exist in MySQL 8.0.27 and higher, so they need an Aurora MySQL version that is compatible with MySQL 8.0.27 or higher.


| Setting | What it does | 
| --- | --- | 
| innodb\_ddl\_threads | Threads that sort and build one index. More threads also use more CPU and more local storage at the same time. | 
| innodb\_ddl\_buffer\_size | Total sort memory for one index build, shared by its threads. When you raise the thread count, raise the buffer too, or each thread gets less. | 
| innodb\_parallel\_read\_threads | Threads that scan the clustered index for the build. | 
| innodb\_sort\_buffer\_size | Sort buffer size for each sort during an index build. This is a global, static variable (not a session setting), so set it in the DB parameter group. It takes effect after a reboot. | 

If local storage can't hold the sort for a table, even on a larger instance class, load that table with its indexes, or add them later with an online schema change tool, which needs no sort files but takes longer. For these settings, see [Configuring Parallel Threads for Online DDL Operations](https://dev.mysql.com/doc/refman/8.4/en/online-ddl-parallel-thread-configuration.html) in the MySQL documentation.

## Running the load
<a name="AuroraMySQL.BestPractices.BulkLoad.Mechanics"></a>

The following table lists recommendations that apply to any loader.


| Area | Recommendation | 
| --- | --- | 
| Parallelism | Load in parallel, up to the loader host's vCPUs, and watch the writer's CPU during a test load to see whether more sessions help. Spread sessions across tables, and limit the sessions on any one table. | 
| Transaction size | Commit in chunks, not in one large transaction per table. Smaller transactions keep undo small and make a failed chunk quicker to roll back and retry. As a rule of thumb, keep each transaction under about 512 MiB of data. See [Optimizing InnoDB Transaction Management](https://dev.mysql.com/doc/refman/8.4/en/optimizing-innodb-transaction-management.html) in the MySQL documentation. | 
| Resuming | Resume a failed load instead of starting again. MySQL Shell records the chunks that it loaded in its progress file and skips them when you run the same load again. With other loaders, keep their progress record. Don't change the partly loaded tables before you resume. | 
| Foreign key checks | If you already know that the data is consistent, you can set foreign\_key\_checks=0 in each load session. | 
| Other workloads | Avoid long-running transactions on any instance of the DB cluster during the load. The instances share one cluster volume, so a long transaction on any of them delays the cleanup of old row versions for the whole volume. | 

The following table shows these options for each loader.


| Loader | Options | 
| --- | --- | 
| MySQL Shell util.loadDump | `threads` (default 4) sets parallelism. MySQL Shell assigns chunks of large tables to more threads and has no limit per table. `deferTableIndexes` is `off` (build during the load), `fulltext` (the default; defer only full-text indexes), or `all` (defer all secondary indexes). `maxBytesPerTransaction` sets the transaction size. By default, it comes from the dump's `bytesPerChunk`. `progressFile` records progress for resuming. `sessionInitSql` runs statements, such as the index build settings, in each session. `s3BucketName` loads directly from Amazon S3. To load the largest tables separately, use `includeTables` and `excludeTables`. If binary logging is on, `skipBinlog: true` turns it off for the load sessions.<br />See [Logical migration to Aurora MySQL by using MySQL Shell](AuroraMySQL.Migrating.Logical.md). | 
| MyDumper myloader | `--threads` (default 4) sets parallelism, and `--max-threads-per-table` limits the sessions on one table. `--optimize-keys` creates each table without its secondary indexes and adds them after the data: `AFTER_IMPORT_PER_TABLE` (the default) adds them when that table is loaded, `AFTER_IMPORT_ALL_TABLES` after every table is loaded, and `SKIP` builds them during the load. `--max-threads-for-index-creation` limits concurrent index builds. Put session settings in the `[myloader_session_variables]` section of the defaults file. These options are from `myloader` 1.0; check `myloader --help` for your release.<br />See [Migrate very large databases to Amazon Aurora MySQL using MyDumper and MyLoader](https://aws.amazon.com/blogs/database/migrate-very-large-databases-to-amazon-aurora-mysql-using-mydumper-and-myloader/). | 
| LOAD DATA FROM S3, LOAD DATA LOCAL INFILE | Load different tables or files in separate sessions for parallelism, and split large files so that each statement is one chunk. To build indexes after the load, create each table with only its primary key, load it, and then add the secondary indexes with ALTER TABLE. LOAD DATA FROM S3 needs an IAM role for the DB cluster. See [Loading data into an Amazon Aurora MySQL DB cluster from text files in an Amazon S3 bucket](AuroraMySQL.Integrating.LoadFromS3.md). | 

## Monitoring the load
<a name="AuroraMySQL.BestPractices.BulkLoad.Monitor"></a>

During the load, watch the loader's output and the metrics and wait events in the following table.


| What to watch | What it tells you | 
| --- | --- | 
| The loader's progress output and log | How far the load has got, and the statement that failed if it stops. MySQL Shell reports progress as it loads and writes its log to \~/.mysqlsh/mysqlsh.log on the client host. To write the log somewhere else or log more detail, start MySQL Shell with --log-file and --log-level. | 
| Wait events in Performance Insights | Where load sessions spend their time. Many waits on synch/sxlock/innodb/index\_tree\_rw\_lock mean too many sessions are inserting into one table. | 
| CPUUtilization, NetworkThroughput, and StorageNetworkThroughput on the writer | Whether the writer instance class limits the load. | 
| FreeLocalStorage on the writer | Space left for index build sorts. Watch it during the index phase. | 
| RollbackSegmentHistoryListLength | Old row versions waiting for cleanup. If it keeps growing, look for a long-running transaction on any instance. | 

For the metrics, see [Instance-level metrics for Amazon Aurora](Aurora.AuroraMonitoring.Metrics.md#Aurora.AuroraMySQL.Monitoring.Metrics.instances). For wait events, see [Monitoring DB load with Amazon CloudWatch Database Insights on Amazon Aurora](USER_PerfInsights.md).

## After the load
<a name="AuroraMySQL.BestPractices.BulkLoad.After"></a>

After the load finishes, do the following:

1. Run `ANALYZE TABLE` on the loaded tables to update optimizer statistics.

1. Reset `AUTOEXTEND_SIZE` on the large tables, for example `ALTER TABLE {{db_name}}.{{table_name}} AUTOEXTEND_SIZE = 0, ALGORITHM = INPLACE, LOCK = NONE;`. Space that the table already allocated stays allocated.

1. Reset load-only parameters to their production values, and reboot if a static parameter changed.

1. Turn on binary logging if the DB cluster needs it, for example as a replication source, and set binlog retention.

1. Scale the writer to its production instance class for a one-time load, and then add reader instances.