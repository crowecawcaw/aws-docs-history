

# Data movement considerations

In a database cluster group for Aurora, the outcome of a data movement job depends on the configuration of the source and destination member clusters and the data mappings in the collocation. Some objects and configurations block a move. Review these considerations before you run a move.

## What a move includes
<a name="databaseclustergroups-data-movement-what-moves"></a>

What a job moves depends on the scope of the data mappings in the collocation that you move.

### What a move includes for Aurora MySQL
<a name="databaseclustergroups-data-movement-what-moves-mysql"></a>

A job moves the following:
+ For a table mapping, each table with its columns, comments, secondary indexes, constraints, and `AUTO_INCREMENT` counter.
+ For a database mapping, everything created within the database, including tables, views, stored routines, triggers, and events.

For a database mapping, the `DEFINER` account of each of these objects must already exist on the destination member cluster, or the precheck fails the move.

A job doesn't move the following:
+ Users, roles, and role memberships. The `PRESERVE_GRANTS_FOR` option copies only the direct grants of the users and roles that it names. Each account that you list must exist on both member clusters and have direct grants on the moving objects, or the move fails.
+ Table statistics. They are recomputed on the destination member cluster.
+ Writes that don't reach the source's binary log. The CDC phase reads the binary log, so a write made during the move in a session with `sql_log_bin = 0` doesn't reach the destination member cluster.

### What a move includes for Aurora PostgreSQL
<a name="databaseclustergroups-data-movement-what-moves-postgresql"></a>

A job moves the following:
+ For a table mapping, each table with its columns, indexes, and constraints, the foreign keys among the moved tables, and the sequences that it owns, such as the sequences of `serial` and identity columns, and sequences set with `OWNED BY`.
+ For a schema mapping or a database mapping, every table, sequence, view, materialized view, function, and procedure in the schema or database. A materialized view arrives empty.

The job copies each sequence's last value to the destination member cluster at cutover. If your application calls `nextval` directly to get IDs, a value that it takes during the cutover can be issued again on the destination member cluster. Plan the cutover for a quiet period, or use a manual cutover.

Some objects block a move, for example a trigger on a moved table. For the list, see [Precheck findings for Aurora PostgreSQL](databaseclustergroups-errors-movement.md#databaseclustergroups-precheck-findings-postgresql).

A job doesn't move the following:
+ Roles, role memberships, and default privileges. For the roles that must exist on the destination member cluster and the grants that a move carries, see [Preserving grants for Aurora PostgreSQL](databaseclustergroups-running-a-move.md#databaseclustergroups-running-preserving-grants-postgresql).
+ For a table mapping, the extended statistics (`CREATE STATISTICS`) of the moved tables. A schema mapping or a database mapping carries them. After the cutover, create them again on the destination member cluster with `CREATE STATISTICS`, and then run `ANALYZE`.
+ Table statistics. The job doesn't run `ANALYZE` on the destination member cluster. Run `ANALYZE` on the moved tables after the cutover.
+ The data of a materialized view. The job doesn't refresh it. A query on it fails until you run `REFRESH MATERIALIZED VIEW` on the destination member cluster after the cutover.

## Member cluster requirements
<a name="databaseclustergroups-move-considerations-requirements"></a>

The source and destination member clusters must meet the following requirements. Otherwise, the precheck refuses the move.

### Member cluster requirements for Aurora MySQL
<a name="databaseclustergroups-move-considerations-requirements-mysql"></a>

A move is blocked if binary logging is on and any of the following is true on the source:
+ `binlog_format` isn't `ROW`.
+ `binlog_row_image` isn't `FULL`.
+ `binlog_row_value_options` includes `PARTIAL_JSON`.
+ `binlog_error_action` isn't `ABORT_SERVER`.
+ Binary log transaction compression is on.
+ A binary log filter drops a database that the move carries.
+ The source replicates from another server with `log_replica_updates` off.

If binary logging is off on the source, the job turns it on for the move. Don't change `binlog_format` at the session level while a job is running.

### Member cluster requirements for Aurora PostgreSQL
<a name="databaseclustergroups-move-considerations-requirements-postgresql"></a>

The source member cluster needs the following:
+ A free WAL sender (`max_wal_senders`) and a free replication slot (`max_replication_slots`).
+ `idle_replication_slot_timeout` set to `0`.
+ No moved table in a publication or subscription of yours.

The destination member cluster needs the following:
+ A free logical replication worker (`max_logical_replication_workers`) and a free replication origin (`max_active_replication_origins`).

Both member clusters need `aurora.enhanced_logical_replication` turned off.

If the source invalidates the move's replication slot because of `max_slot_wal_keep_size`, the move fails. Raise or turn off that setting, and then start a new move.

For a table mapping, create the database and the schema that contain the table on the destination member cluster, under the same names. The table owner must have `USAGE` and `CREATE` on the destination schema, and `USAGE` on the source schema. Otherwise, the precheck refuses the move. For a schema mapping, create only the database on the destination. The schema must not exist there, and this includes the `public` schema. The schema owner needs `CREATE` on the destination database. For a database mapping, the database must not exist on the destination, because the job creates it. The database owner needs `CREATEDB` on the destination member cluster.

The job precheck refuses the move if a table that it moves, the schema of a schema mapping, or the database of a database mapping already exists on the destination member cluster. It also refuses a table or schema mapping whose database doesn't exist on the destination.

For more information about the roles that must exist on the destination member cluster, see [Preserving grants for Aurora PostgreSQL](databaseclustergroups-running-a-move.md#databaseclustergroups-running-preserving-grants-postgresql).

## Prechecks
<a name="databaseclustergroups-move-considerations-prechecks"></a>

Before any row moves, the job runs prechecks. A precheck confirms that the objects exist on the source, that no conflicting object exists on the destination member cluster, and that the objects are eligible to be moved. For the reasons that an object might not be eligible, see [Limitations](#databaseclustergroups-move-considerations-limitations). For Aurora MySQL, when one precheck fails, the job still runs the other prechecks, so you receive every failure at once.

`EXPLAIN` runs every precheck that the routing layer can run and reports each failure without starting a job. The job runs its prechecks again on the member clusters after it starts, so a move that passes `EXPLAIN` can still fail if something changes in between.

## Limitations
<a name="databaseclustergroups-move-considerations-limitations"></a>

The following limitations apply to a move:
+ A job moves one collocation. You can't move objects from more than one collocation in one operation. To move objects from several collocations, run one move for each collocation.
+ A job moves a whole collocation. You can't move an individual table out of a collocation. To move objects separately, give them their own collocation first.
+ A database cluster group for Aurora runs one data movement job at a time. While a job is active, the routing layer rejects the `MOVE` statement for another move. The next move can start after the active job ends and its `cleanup_status` reads `Complete`.
+ Schema changes (DDL) on the source objects are blocked while a job runs.
+ Changes to the data mappings of the moving collocation are rejected while a job runs, and until its cleanup completes. Wait until `cleanup_status` reads `Complete` in `move_info`.
+ One job can move at most 10,000 tables and 1 TiB of table data, as described in [Data movement limitations](databaseclustergroups-limitations.md#databaseclustergroups-limitations-data-movement). To move more, divide the objects into several collocations, and run one move for each collocation.

### Limitations for Aurora MySQL
<a name="databaseclustergroups-move-considerations-limitations-mysql"></a>
+ A table that has a foreign key, or that is referenced by a foreign key, can't be moved. The precheck fails the move in this case. You can drop the constraint before the move and re-create it on the destination member cluster afterward, but the table has no foreign key enforcement in between.
+ A trigger on a table in a table mapping is not supported. The precheck fails the move in this case. Triggers are supported for tables within a database mapping.
+ A move is blocked if table names collide under the destination member cluster's `lower_case_table_names` setting.

### Limitations for Aurora PostgreSQL
<a name="databaseclustergroups-move-considerations-limitations-postgresql"></a>
+ All objects of one move must be in one database. A move of a collocation whose objects are in more than one database is refused when the job starts. A collocation that holds both a schema mapping and table mappings can't move either.
+ A move into an existing database is blocked if the destination database's encoding or locale settings differ from the source's. A move is also blocked if a collation that the moved objects use is missing on the destination or has a different library version.
+ Moving extensions isn't supported. A move is blocked if the moved objects use an extension, or a moved schema or database holds one.
+ A moved table with `REPLICA IDENTITY FULL` and a column whose type has no equality operator, such as `json`, can make the job fail when an `UPDATE` or `DELETE` on that table is replicated. Give such a table a primary key or `REPLICA IDENTITY USING INDEX` before the move.
+ A prepared transaction on the source stops a cutover from starting. Commit or roll back each prepared transaction on the source before the cutover.
+ A SQL function outside the move whose body is in SQL-standard form (`BEGIN ATOMIC` or `RETURN`) and reads a moved table stops the cleanup of the source copy. Drop or replace each such function before you start the move, and don't create one until `cleanup_status` reads `Complete`.

For more information about the other objects that block a move, see [Precheck findings for Aurora PostgreSQL](databaseclustergroups-errors-movement.md#databaseclustergroups-precheck-findings-postgresql).

## Backup and restore
<a name="databaseclustergroups-move-considerations-backup-restore"></a>

Restoring a database cluster group for Aurora doesn't resume a data movement job. If you restore a group while a data movement job is in flight, the job behaves differently in the restored group and in the source group:
+ In the restored group, a job that hasn't switched routing to the destination is canceled, and Aurora removes the objects that the job created. A job that has switched routing is completed, and Aurora removes the source copy.
+ In the source group, the original job continues to run. The restore doesn't cancel it or change its progress.
+ In the restored group, Aurora also finishes any cleanup that a completed, failed, or canceled job didn't finish. This cleanup starts only after both of the following are true:
  + The member clusters that the job moved data between each have an available writer DB instance.
  + The routing layer is created.

To check the state of a job, query `dbclustergroup_data_movement.move_info` at the restored group's routing endpoint.

For more information about backups, see [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md).