

# Copying data and running backfills

In a database cluster group for Aurora, you use a data movement job to move whole collocations. For other changes, copy or rewrite the rows yourself. A mapping write or a routing function switch changes only where the routing layer looks, and moves no rows. Copy the rows first, and then change the mapping.

Use this page for the following tasks:
+ Take one database or table out of its collocation and place it on another member cluster. On Aurora PostgreSQL, you can also take one schema out of its collocation.
+ Fill a new column, change stored values, or give rows a new routing key, in small batches through the routing endpoint.

To move a whole collocation, we recommend using data movement, as described in [Moving data between member clusters](databaseclustergroups-data-movement.md). You can't move one key range of a scaleout table. A routing function switch moves no rows, so switch it only on an empty scaleout table, and data movement moves whole objects. To spread a table's keys differently, build a new scaleout table, as described in [Changing the key or splitting a busy collocation](databaseclustergroups-changing-routing-function.md#databaseclustergroups-changing-routing-function-new-table).

## Moving data yourself
<a name="databaseclustergroups-moving-data-yourself"></a>

To place one object on another member cluster, copy it with your own tools. Each copy follows the same pattern: copy the rows while writes continue, stop writes for a short pause, bring the target up to date, change the mapping, and check. The tools and statements for each engine follow the procedure.

Before you begin, do the following:
+ Export the mappings and every scaleout definition that you change, as described in [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings). You use the export to undo the change.
+ Check that no data movement job that affects the object's collocation is running.
+ Create the target objects with their whole definition, including foreign keys and triggers. For Aurora MySQL, also include routines and key counters. For Aurora PostgreSQL, also include functions and sequences.
+ Create the application's users or roles and grants on the target. A missing grant appears only after the mapping change, as a permission error.
+ On Aurora MySQL, a move refuses any table that has a foreign key or is referenced by one, even when the related tables move together. Drop the foreign keys before you move the tables.
+ End sessions pinned to the source member cluster. A pinned session keeps writing the source copy after the mapping change. For Aurora PostgreSQL, also close the open sessions of a database that has a database-level mapping. Such a session keeps writing the old copy, with no error, until it reconnects. For more information, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md).

**To move data yourself**

1. From a host that reaches both member cluster endpoints, copy the definitions, and then copy the rows from a consistent snapshot.

1. Stop writes to the moving objects. Pause the application, or stop writes on the source writer (direct). For Aurora MySQL, set the source database read-only. For Aurora PostgreSQL, revoke write privileges. Writes then fail, and the application retries them.

1. Over direct connections, re-copy what changed since step 1, including deleted rows. Compare counts and checksums on the source and the target, and continue only if they match.

1. At the routing endpoint, change the mapping, one statement at a time in autocommit.

   For when the change reaches the routing layer, and what an open transaction that used the object sees, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect). Make the application retry on the error that page lists.

1. At the routing endpoint, from a new connection, run a routed read of each moved name and of a name that didn't move.

1. Resume writes, or allow writes again on the source writer (direct). For Aurora MySQL, make the source database writable again. For Aurora PostgreSQL, grant the write privileges again.

1. After your rollback window closes, clean up the source copy over a direct connection, not through the routing endpoint.

------
#### [ Aurora MySQL ]

`CREATE TABLE ... LIKE` copies no foreign keys or triggers, so re-create them and carry over the `AUTO_INCREMENT` counter yourself before you begin. A missing grant appears as error `1142`, and an insert into a child table without its parent fails with `1452`.

Step 1, copy the definitions and then the rows with a logical copy tool, such as `mysqldump` with `--single-transaction` for the rows.

Step 2, set the source database read-only. Writes then fail with `3989`.

```sql
ALTER SCHEMA {{CLUSTER_DB}} READ ONLY = 1;
```

Step 4, change the mapping:

```sql
-- Set the target and a collocation of its own in one UPDATE, whether or not other objects
-- share the current collocation. Don't delete and insert the mapping again; the object doesn't route between the two statements.
UPDATE dbclustergroup_sys.data_mappings
   SET member_cluster_alias = '{{TARGET_ALIAS}}', router_collocation_group = '{{NEW_COLLOCATION_GROUP}}'
 WHERE (router_db_name, router_table_name) = ('{{ROUTER_DB}}', '');
```

Step 6, make the source database writable again:

```sql
ALTER SCHEMA {{CLUSTER_DB}} READ ONLY = 0;
```

The schema setting covers the whole database on the member cluster, including tables that stay. If it fails with `1205`, a transaction is open on the database. Let the transaction finish, and then run the statement again.

------
#### [ Aurora PostgreSQL ]

`CREATE TABLE ... (LIKE ... INCLUDING ALL)` copies no foreign keys or triggers. Re-create them yourself before you begin. After the final copy, set each sequence on the target with `setval` to the source value. An insert into a child table without its parent fails with SQLSTATE `23503`.

Step 1, over direct connections, copy the definitions and then the rows with a logical copy tool. For example, run `pg_dump --schema-only` and then `pg_dump --data-only`, or use `COPY`.

Step 2, stop writes with standard Aurora PostgreSQL statements. No statement of the group blocks writes on the source for you. Revoke write privileges from the application roles, or hold `LOCK TABLE ... IN EXCLUSIVE MODE` in the copying session.

```sql
REVOKE INSERT, UPDATE, DELETE ON {{CLUSTER_SCHEMA}}.{{CLUSTER_TABLE}} FROM {{APP_ROLE}};
```

Step 4, change the mapping. Set the target and a collocation of its own in one `UPDATE`. An `UPDATE` that sets `member_cluster_alias` alone on one mapping of a shared collocation fails with SQLSTATE `2BP01`. Don't delete and insert the mapping again, because the object doesn't route between the two statements.

```sql
UPDATE dbclustergroup_sys.data_mappings
   SET member_cluster_alias = '{{TARGET_ALIAS}}', router_collocation_group = '{{NEW_COLLOCATION_GROUP}}'
 WHERE (router_db_name, router_schema_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_SCHEMA}}', '{{ROUTER_TABLE}}');
```

Step 6, grant the write privileges again, or end the transaction that holds the lock.

```sql
GRANT INSERT, UPDATE, DELETE ON {{CLUSTER_SCHEMA}}.{{CLUSTER_TABLE}} TO {{APP_ROLE}};
```

------

If routed reads miss rows after the mapping change, write the mapping back from your export. Copy back to the source any rows written on the target since the mapping change, and resolve key clashes in that copy. For Aurora MySQL, these are key counter clashes. For Aurora PostgreSQL, these are sequence clashes.

## Running a keyed backfill
<a name="databaseclustergroups-running-a-keyed-backfill"></a>

A keyed backfill runs a large write as many small batches, one routing key value at a time, each checked before the next. Through the routing endpoint, every statement resolves to one member cluster. Use a keyed backfill to fill a new routing key column, change stored type values, or give rows a new key.

Before you begin, do the following:
+ Take a backup and export the mappings.
+ Check that no data movement job of the collocations that the batches reach is running. A move's cutover phase rejects writes, as described in [Cutover](databaseclustergroups-data-movement.md#databaseclustergroups-data-movement-cutover-writes).
+ Write a scaleout table only through the routing endpoint. A direct write to a member table bypasses the routing function. Run direct batches on a member cluster only for a database with a database-level mapping.
+ Size the backfill: the rows per key and per member cluster, and the indexes that each batch rewrites. Run large backfills in a quiet period.
+ List the routing key values to process, and keep a list of finished keys so that you can resume after a stop.

**To run a keyed backfill**

1. Make the change that comes before the batches. For example, add the new column as nullable on each member cluster, as described in [Rolling out schema changes](databaseclustergroups-schema-changes.md). Then have the application write it on new rows.

1. At the routing endpoint, run one batch for each key, with the key sent as its native type.

------
#### [ Aurora MySQL ]

   ```sql
   UPDATE {{ROUTER_DB}}.{{TABLE}} SET {{COLUMN}} = {{VALUE}}
    WHERE {{KEY_COLUMN}} = {{KEY}} AND {{PK}} >= {{LO}} AND {{PK}} < {{HI}};
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   UPDATE {{ROUTER_SCHEMA}}.{{TABLE}} SET {{COLUMN_NAME}} = {{VALUE}}
    WHERE {{KEY_COLUMN}} = {{KEY}} AND {{PK}} >= {{LO}} AND {{PK}} < {{HI}};
   ```

------

   Group keys by member cluster, so that one member cluster's batches finish before the next one's start. Bound each batch with a statement time limit.

1. At the routing endpoint, after each batch, compare the rows that it was meant to change with the rows that it changed, for that key. Stop on any difference.

1. In your batch log, record the finished key. Pause when a member cluster's load rises, and stop if its routed reads slow down or fail.

1. After you record every key as finished, complete the change. For example, make the new column `NOT NULL` on each member cluster.

The routing layer refuses an `UPDATE` of a routing key value, an `UPDATE` with no key, and a multi-row statement whose keys span member clusters. To give a row a new key, insert it under the new key, read it back, and then delete the old row. Run the insert and the delete in one transaction only when both keys route to the same member cluster.

To change stored type values, first have the application read both the old and the new value and write only the new one. Then rewrite the old value in keyed batches, and stop reading it after no row carries it.

When the backfill is done, check that your list records every key as finished, with matching counts. Run one routed read for each collocation, and compare the schemas across member clusters as described in [Auditing access and member cluster configuration](databaseclustergroups-auditing.md).

## Related pages
<a name="databaseclustergroups-backfill-related"></a>

For related tasks and concepts, see the following pages:
+ [Moving data between member clusters](databaseclustergroups-data-movement.md)
+ [Changing data mappings](databaseclustergroups-changing-mappings.md)
+ [Changing a routing function](databaseclustergroups-changing-routing-function.md)