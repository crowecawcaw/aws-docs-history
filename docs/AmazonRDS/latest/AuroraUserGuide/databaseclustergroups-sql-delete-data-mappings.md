

# DELETE FROM dbclustergroup\_sys.data\_mappings

Use `DELETE FROM dbclustergroup_sys.data_mappings` to remove the router name of a database or a table in a database cluster group for Aurora. On Aurora PostgreSQL, you can also remove the router name of a schema.

## Description
<a name="databaseclustergroups-sql-delete-data-mappings-description"></a>

Removes data mappings. The delete doesn't change the object on the member cluster. After the delete reaches the routing layer, the routing layer no longer knows the router name, and a statement that names it returns a not-found error. On Aurora PostgreSQL, a data statement that names a table under the removed schema or table mapping fails with SQLSTATE `42P01`, `relation "<schema>.<table>" does not exist`. On Aurora PostgreSQL, after you delete the database-level mapping of a database, a new sign-in to that database fails with SQLSTATE `3D000`.

For the task, see [Changing data mappings](databaseclustergroups-changing-mappings.md).

## Syntax
<a name="databaseclustergroups-sql-delete-data-mappings-syntax"></a>

```sql
DELETE FROM dbclustergroup_sys.data_mappings
 [WHERE { {{column}} = '{{value}}' | ({{column}}, {{column}} [, ...]) = ('{{value}}', '{{value}}' [, ...]) }];
```

## Parameters and options
<a name="databaseclustergroups-sql-delete-data-mappings-parameters"></a>

The statement takes the following parameters.

WHERE  
Optional. One equality, or one tuple equality, on the router name columns or a shared value. On Aurora PostgreSQL, you can also filter on the cluster name columns, but never on `db_cluster_identifier`. A database-level row has an empty string, not `NULL`, in its schema and table columns. On Aurora MySQL, an empty table name selects only that row: `(router_db_name, router_table_name) = ('{{db}}', '')` selects the database-level mapping. On Aurora PostgreSQL, an empty schema name selects only that row: `(router_db_name, router_schema_name) = ('{{db}}', '')` selects it.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-delete-data-mappings-privileges"></a>

Run the statement where you run every mapping write: at the routing endpoint, in an unpinned session, outside a transaction. On Aurora PostgreSQL, a session on one of your databases deletes only rows of that database. For the rules, see [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md#databaseclustergroups-sql-insert-data-mappings-privileges).

The router user needs `dbclustergroup_metadata_admin` or `dbclustergroup_super_admin`. For all privileges for database cluster groups for Aurora, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-delete-data-mappings-usage"></a>

Keep the following in mind when you use the statement.
+ A mapping change reaches the routing layer within a short time. On Aurora MySQL, a statement routed on an older mapping returns a retryable error. On Aurora PostgreSQL, such a statement returns SQLSTATE `40001`. See [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).
+ **Aurora MySQL:** Match exactly the rows that you mean, and check the number of affected rows. A `WHERE` on `router_collocation_group` or `member_cluster_alias` deletes every row with that value. A `DELETE` whose `WHERE` clause matches more than 1,000 rows fails with error 1235 and removes nothing. A `DELETE` without a `WHERE` clause removes every mapping that no scaleout table uses, up to 1,000 rows for each statement, table-level mappings first, and returns no warning. Each repeat removes the next rows, so run it again until it removes fewer than 1,000 rows. It keeps the mappings that scaleout tables use, and when only those are left, it fails with error 1235. For more information about the limit, see [Routing metadata and naming limits](databaseclustergroups-limitations.md#databaseclustergroups-limitations-routing-metadata-limits). The routing layer also refuses `LIKE` in the `WHERE` clause. Export the mappings first. For more information about exporting, see [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings).

  **Aurora PostgreSQL:** Match exactly the rows that you mean, and check the number of affected rows. A `WHERE` on `router_collocation_group` or `member_cluster_alias` deletes every row with that value. A `DELETE` whose `WHERE` clause matches more than 1,000 rows fails with SQLSTATE `0A000` and removes nothing. A `DELETE` without a `WHERE` clause removes up to 1,000 rows for each statement and returns no warning, so run it again until it removes fewer than 1,000 rows. The objects that those mappings placed become unreachable through the routing endpoint. From a session on `postgres_dbclustergroup`, a `DELETE` without a `WHERE` clause matches every mapping of the group, table-level mappings first. It keeps the mappings that a scaleout table uses, and when only those are left, it fails with SQLSTATE `0A000`. From a session on one of your databases, it matches only that database's rows. It fails and removes nothing if it matches more than 1,000 rows or a scaleout table uses one of them. Export the mappings first. See [Exporting the mappings before and after a change](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings).
+ The routing layer refuses the delete of a mapping that a scaleout table still names as a member. If the scaleout table's routing function doesn't target the mapping's collocation, first remove the mapping's member table with [ALTER SCALEOUT TABLE](databaseclustergroups-sql-alter-scaleout-table.md) `... DROP MEMBER`. Otherwise, drop the scaleout table first. See [DROP SCALEOUT TABLE](databaseclustergroups-sql-drop-scaleout-table.md).
+ On Aurora MySQL, to change a database from database-level to table-level mappings, delete the database-level row and insert the table-level rows directly after it. On Aurora PostgreSQL, to change the mapping level of a database or a schema, delete its rows and insert the rows of the new level directly after. The affected objects are unreachable through the routing endpoint between the two steps. See [Using database-level and table-level mappings](databaseclustergroups-mapping-levels.md).

**Note**  
You can't delete a mapping that a data movement job holds a lock on. The statement removes nothing. It fails with Aurora MySQL error 1205 (HY000), `Metadata for … is being changed by another operation`, or Aurora PostgreSQL SQLSTATE `55P03`, `metadata for <object> "<name>" is being changed by another operation`. A `DELETE` without a `WHERE` clause fails the same way when any data movement job holds a lock. On Aurora PostgreSQL, this applies to a `DELETE` without a `WHERE` clause from a session on `postgres_dbclustergroup`. Wait until `cleanup_status` reads `Complete` in `move_info`, and then run the statement again.

**Note**  
The delete needs an available writer instance on each member cluster that holds a mapping that it deletes. If a member cluster has no available writer, the delete fails and removes nothing. On Aurora PostgreSQL, the delete fails with SQLSTATE `57P03`. On Aurora PostgreSQL, a member cluster that has already left the group isn't checked, and to delete the mappings of a stopped member cluster, remove the member cluster from the group first. The routing layer reaches member clusters directly, not through the routing endpoint.

## Examples
<a name="databaseclustergroups-sql-delete-data-mappings-examples"></a>

------
#### [ Aurora MySQL ]

The following example deletes the database-level mapping of `app_db`.

```sql
DELETE FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_table_name) = ('app_db', '');
```

------
#### [ Aurora PostgreSQL ]

The following examples delete the database-level mapping of `db`, and the schema-level mapping of the schema `app` in the database `app_db`.

```sql
DELETE FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name) = ('db', '');

DELETE FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name) = ('app_db', 'app');
```

------

## Errors
<a name="databaseclustergroups-sql-delete-data-mappings-errors"></a>

The statement can return the following errors. For the error texts and all errors from the routing layer, see [Routing and data mapping errors](databaseclustergroups-errors-routing.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [1227](databaseclustergroups-errors-routing.md) (42000) | The router user lacks dbclustergroup\_metadata\_admin. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | The write is inside a transaction. Commit or roll back, and send it again outside a transaction. | 
| [1235](databaseclustergroups-errors-scaleout.md) (42000) | cannot remove data mapping '<db>.<table>': referenced by a scaleout table: the mapping backs a scaleout table. If the scaleout table's routing function doesn't target the mapping's collocation, first remove the mapping's member table with ALTER SCALEOUT TABLE ... DROP MEMBER. Otherwise, drop the scaleout table first. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | cannot remove all data mappings: <n> rows are still referenced by scaleout tables: a DELETE without a WHERE clause found only mappings that scaleout tables use, so it removed nothing. To remove those mappings, drop your scaleout tables first. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | Remove of <n> rows exceeds the per-request limit of 1000; narrow the filter or split the write into smaller requests: your WHERE clause matches more than 1,000 rows, so the statement removes nothing. Narrow the WHERE clause. | 
| [1205](databaseclustergroups-errors-routing.md) (HY000) | Metadata for … is being changed by another operation: a data movement job holds a lock on the mapping, or on any mapping for a DELETE without a WHERE clause, so the statement removes nothing. Run it again after the job's cleanup completes. | 
| [1235](databaseclustergroups-errors-routing.md) (42000) | AND/OR are not supported in the WHERE clause on this table: the WHERE clause has more than one condition. Use one equality or the tuple form. | 
| [1412](databaseclustergroups-errors-routing.md) (HY000) | After a mapping change, a statement that the routing layer routed on the older mapping returns this error. On Aurora MySQL, the routing layer resends a text-protocol statement up to 3 times first, then returns 1412 with the session and any open transaction intact, so retry the statement. | 
| [63928](databaseclustergroups-errors-routing.md) (40001) | Inside a transaction, a statement needed a mapping that changed after the transaction's first routed statement, and the routing layer rolled the whole transaction back. Retry the whole transaction from its first statement; don't send COMMIT. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Meaning | 
| --- | --- | 
| [42501](databaseclustergroups-errors-routing.md) | The router user lacks dbclustergroup\_metadata\_admin. | 
| [0A000](databaseclustergroups-errors-routing.md) | The write is inside a transaction block. Commit or roll back, and send it again outside a transaction block. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | cannot remove data mapping '<db.schema.table>': referenced by a scaleout table: the mapping backs a scaleout table. If the scaleout table's routing function doesn't target the mapping's collocation, first remove the mapping's member table with ALTER SCALEOUT TABLE ... DROP MEMBER. Otherwise, drop the scaleout table first. | 
| [0A000](databaseclustergroups-errors-routing.md) | cannot remove all data mappings: <n> rows are still referenced by scaleout tables: a DELETE without a WHERE clause, from a session on postgres\_dbclustergroup, found only mappings that scaleout tables use, so it removed nothing. To remove those mappings, drop your scaleout tables first. | 
| [0A000](databaseclustergroups-errors-routing.md) | remove of <n> rows exceeds the per-request limit of 1000; narrow the filter or split the write into smaller requests: your WHERE clause matches more than 1,000 rows, or, from a session on one of your databases, a DELETE without a WHERE clause matches more than 1,000 rows. The statement removes nothing. Add a WHERE clause or narrow it. | 
| [55P03](databaseclustergroups-errors-routing.md) | metadata for <object> "<name>" is being changed by another operation: a data movement job holds a lock on the mapping, so the statement removes nothing. Run it again after the job's cleanup completes. | 
| [0A000](databaseclustergroups-errors-routing.md) | AND/OR are not supported in the WHERE clause on this table: the WHERE clause has more than one condition. Use one equality or the tuple form. | 
| [57P03](databaseclustergroups-errors-routing.md) | the database cluster group metadata is temporarily unavailable: the metadata is unavailable, or a member cluster that holds a deleted mapping has no available writer instance. | 
| [40001](databaseclustergroups-errors-routing.md) | A message that the routing mappings of the transaction changed and that you must retry the transaction: a statement was routed on an older mapping. For the retry rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction). | 

------

## Related statements
<a name="databaseclustergroups-sql-delete-data-mappings-related"></a>

For more information, see the following:
+ [SELECT FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-select-data-mappings.md)
+ [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md)
+ [UPDATE dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-update-data-mappings.md)
+ [ALTER SCALEOUT TABLE](databaseclustergroups-sql-alter-scaleout-table.md)
+ [DROP SCALEOUT TABLE](databaseclustergroups-sql-drop-scaleout-table.md)