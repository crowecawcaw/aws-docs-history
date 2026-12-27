

# ALTER SCALEOUT TABLE

Use `ALTER SCALEOUT TABLE` to switch a scaleout table to another routing function, add and remove member tables, or rename scaleout tables in a database cluster group for Aurora.

## Description and syntax
<a name="databaseclustergroups-sql-alter-scaleout-table-syntax"></a>

Changes the routing information of one scaleout table: its routing key and routing function, or its member tables. The statement moves no rows and changes no member table. Each statement takes one action. Switching a table to a new routing function is how you change a routing function, because a routing function has no `ALTER` statement.

------
#### [ Aurora MySQL ]

```sql
ALTER SCALEOUT TABLE {{table_name}}
  ROUTE BY KEY({{column}} POSITION({{n}}) [, ...]) [USING ROUTING FUNCTION {{function_name}}];

ALTER SCALEOUT TABLE {{table_name}} ADD MEMBER {{member_table}};

ALTER SCALEOUT TABLE {{table_name}} DROP MEMBER {{member_table}};

ALTER SCALEOUT TABLE {{table_name}} DROP ROUTING;

ALTER SCALEOUT TABLE {{table_name}} ADD ROUTING FUNCTION {{function_name}};
```

------
#### [ Aurora PostgreSQL ]

```sql
ALTER SCALEOUT TABLE {{table_name}}
  ROUTE BY KEY({{column}} [POSITION({{n}})] [, ...]) [USING ROUTING FUNCTION { {{function_name}} | OF {{parent_table}} }];

ALTER SCALEOUT TABLE {{table_name}} ADD MEMBER {{db}}.{{schema}}.{{member_table}};

ALTER SCALEOUT TABLE {{table_name}} DROP MEMBER {{db}}.{{schema}}.{{member_table}};

ALTER SCALEOUT TABLE {{table_name}} DROP ROUTING;

ALTER SCALEOUT TABLE {{table_name}} DROP ROUTING FUNCTION;

ALTER SCALEOUT TABLE {{table_name}} ADD ROUTING FUNCTION {{function_name}};

ALTER SCALEOUT TABLE {{table_name}} RENAME TO {{new_name}} [, {{table_name}} RENAME TO {{new_name}} ...];
```

------

## Parameters and options
<a name="databaseclustergroups-sql-alter-scaleout-table-parameters"></a>

The statement takes the following parameters.

{{table\_name}}  
The scaleout table to change.

ROUTE BY KEY({{column}} POSITION({{n}}) [, ...]) [USING ROUTING FUNCTION {{function\_name}}] (Aurora MySQL)ROUTE BY KEY({{column}} [POSITION({{n}})] [, ...]) [USING ROUTING FUNCTION { {{function\_name}} \| OF {{parent\_table}} }] (Aurora PostgreSQL)  

------
#### [ Aurora MySQL ]
The routing key, and optionally a new routing function. Without `USING`, the table keeps its current function. The new function also applies to tables created `OF` this one, so each of those tables also needs a member table in every collocation of the new function. Tables that name the old function directly keep it.

------
#### [ Aurora PostgreSQL ]
The routing key, and optionally a new routing function. Without `USING`, the statement replaces the key columns, and the table keeps its current function. The new function also applies to tables created `OF` this one. Each of those tables must still route with the new function.

------

ADD MEMBER {{member\_table}} (Aurora MySQL)ADD MEMBER {{db}}.{{schema}}.{{member\_table}} (Aurora PostgreSQL)  

------
#### [ Aurora MySQL ]
Adds one member table, mapped in a collocation that the table doesn't use, without changing routing. The routing layer accepts a member table whose collocation isn't in the current routing function. It receives rows after a switch to a function that targets its collocation.  
On Aurora MySQL, write {{db}}.{{member\_table}}.

------
#### [ Aurora PostgreSQL ]
Adds one member table, mapped at table level in a collocation that the table doesn't use, without changing routing. Name it by the `router_db_name`, `router_schema_name`, and `router_table_name` of its data mapping.

------

DROP MEMBER {{member\_table}} (Aurora MySQL)DROP MEMBER {{db}}.{{schema}}.{{member\_table}} (Aurora PostgreSQL)  

------
#### [ Aurora MySQL ]
Removes one member table whose collocation the function no longer targets. Then delete its data mapping; the routing layer refuses to delete the mapping of a member table that a scaleout table still names. The member table name takes the same form as in `ADD MEMBER`.

------
#### [ Aurora PostgreSQL ]
Removes one member table from the scaleout table, after a switch to a function that no longer targets its collocation. Then delete its data mapping. The routing layer refuses to delete the mapping of a member table that a scaleout table still names, with SQLSTATE `0A000`, `cannot remove data mapping '<member>': referenced by a scaleout table`.

------

DROP ROUTING, ADD ROUTING FUNCTION {{function\_name}} (Aurora MySQL)DROP ROUTING, DROP ROUTING FUNCTION, ADD ROUTING FUNCTION {{function\_name}} (Aurora PostgreSQL)  

------
#### [ Aurora MySQL ]
`DROP ROUTING` removes the routing key and the routing function, so you can't query the table. `ADD ROUTING FUNCTION` binds a function to a table that already has routing key columns. You can't clear the routing of a parent that other tables use with `OF`.

------
#### [ Aurora PostgreSQL ]
`DROP ROUTING` removes the routing key and the routing function. `DROP ROUTING FUNCTION` removes the routing function and keeps the routing key. `ADD ROUTING FUNCTION` binds a function to a table that already has routing key columns. Both change only metadata. The routing layer doesn't read the rows in the member tables, so rows that the new function places elsewhere stay where they are. You can't clear the routing, or drop the routing function, of a parent that other tables use with `OF`. The statement fails with SQLSTATE `0A000`.

------

## Where it runs and required privileges
<a name="databaseclustergroups-sql-alter-scaleout-table-privileges"></a>

Run the statement at the routing endpoint, in a session that isn't pinned, outside a transaction. On Aurora MySQL, inside a transaction the routing layer refuses the statement with error 1179. For the details, see [Where these statements run](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-where-statements-run).

The router user needs `dbclustergroup_metadata_admin` or `dbclustergroup_super_admin`. For all privileges for database cluster groups for Aurora, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-alter-scaleout-table-usage"></a>

Keep the following in mind when you use the statement.
+ Switch the routing function only of an empty scaleout table. The switch moves no rows, and the routing layer accepts it on a table that holds rows. On Aurora MySQL, after the switch you can't read a row by its routing key if the new function sends that key to another collocation. On Aurora PostgreSQL, after the switch a query for an existing key can go to another member cluster and return no rows. For the procedure, see [Changing a routing function](databaseclustergroups-changing-routing-function.md).
+ On Aurora MySQL, the routing layer can't count the rows of a scaleout table, because the count carries no routing key. On Aurora PostgreSQL, the routing layer refuses a statement on a scaleout table without the routing key, so you can't count the rows of the whole table through the routing endpoint. To check that a table is empty, count the rows of each member table on its member cluster, through a pinned session or a direct connection.
+ On Aurora MySQL, the routing layer checks a switch against this table only: the table needs one member table in each collocation that the new function targets. It doesn't compare the new function with the functions of other scaleout tables in the same collocations, and it accepts a state in which they differ. On Aurora PostgreSQL, the routing layer checks a switch against this table and every table that routes through it with `USING ROUTING FUNCTION OF`. It refuses the switch if any of these tables can't route with the new function. Switch each table that names the old function directly. Don't query those tables between the switches. On Aurora MySQL, they route the same key to different collocations until every switch is done. On Aurora PostgreSQL, they also route the same key to different collocations until every switch is done.
+ On Aurora MySQL, a routing function change reaches the routing layer within a short time. A statement routed on the earlier definition returns Aurora MySQL error 1412; the session stays open, and a retry routes on the new definition. Inside a transaction, a statement that needs a definition changed after the transaction's first routed statement fails with error 63928, and the routing layer rolls back the transaction. On Aurora PostgreSQL, a statement routed on the earlier definition fails with SQLSTATE `40001`, and the message says that the routing mappings of the transaction changed and that you must retry the transaction. Outside a transaction block, the routing layer re-sends a simple-query request of up to 1 MiB up to 3 times first, but it doesn't re-send extended-protocol requests. Inside a block, roll back and retry the whole transaction. For the retry rule, see [Transaction errors and retries](databaseclustergroups-sessions.md#databaseclustergroups-when-a-mapping-change-reaches-an-open-transaction). For more information, see [Data mappings and collocations](databaseclustergroups-data-mappings.md).
+ The routing layer doesn't check that a member table you add with `ADD MEMBER` matches the other member tables. Create it with the same columns, in the same order, with the same data types. See [Member table definitions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-scaleout-tables-definition).
+ Include a single action in each statement, for example a single `ADD MEMBER`. On Aurora PostgreSQL, a second action after a comma fails with SQLSTATE `42601`.
+ To rename a scaleout table, run `ALTER SCALEOUT TABLE {{table_name}} RENAME TO {{new_name}}` at the routing endpoint. The new name must not be in use in the group. On Aurora PostgreSQL, the statement renames the table in the routing metadata only, and the member tables keep their names. One statement can rename several tables, as a comma-separated list of `RENAME TO` pairs.

## Examples
<a name="databaseclustergroups-sql-alter-scaleout-table-examples"></a>

The following example adds a member table mapped in the new collocation `coll_2`, switches `orders` to the routing function `orders_mod_fn_v2`, and then removes a member table that the new function no longer targets.

------
#### [ Aurora MySQL ]

```sql
ALTER SCALEOUT TABLE orders ADD MEMBER db.orders_s3;

ALTER SCALEOUT TABLE orders
  ROUTE BY KEY(customer_id POSITION(1)) USING ROUTING FUNCTION orders_mod_fn_v2;

ALTER SCALEOUT TABLE orders DROP MEMBER db.orders_s1;
```

------
#### [ Aurora PostgreSQL ]

```sql
ALTER SCALEOUT TABLE orders ADD MEMBER db.app.orders_s3;

ALTER SCALEOUT TABLE orders
  ROUTE BY KEY(customer_id POSITION(1)) USING ROUTING FUNCTION orders_mod_fn_v2;

ALTER SCALEOUT TABLE orders DROP MEMBER db.app.orders_s1;
```

The following example renames `orders` to `customer_orders`.

```sql
ALTER SCALEOUT TABLE orders RENAME TO customer_orders;
```

------

## Errors
<a name="databaseclustergroups-sql-alter-scaleout-table-errors"></a>

The statement can return the following errors. On Aurora PostgreSQL, each row gives the Aurora PostgreSQL SQLSTATE. For all errors from the routing layer, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [64024](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Scaleout table '<table>' already has a member in collocation group '<collocation>' (42000) | ADD MEMBER of a second member table in one collocation. Map the new member table in a new collocation. | 
| [64066](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Scaleout table '<table>' has no member in collocation group '<collocation>', which its routing function targets (42000) With more than one group, the message reads collocation groups '<a>', '<b>'. | A switch to a function that targets a collocation with no member table, or DROP MEMBER of a targeted collocation. | 
| [64040](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Member '<member>' already belongs to a scaleout table (42000) | The member table belongs to another scaleout table. | 
| [64000](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Member '<member>' has no data mapping. Create a data mapping for it. (42000) | ADD MEMBER of a member table that has no table-level data mapping, that only a database-level mapping covers, or that the statement names by its cluster name instead of its router table name. The scaleout table's member tables stay unchanged. Map the member table at table level with INSERT INTO dbclustergroup\_sys.data\_mappings, and then run the statement again. | 
| [1235](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) cannot clear routing on scaleout table '<name>': other scaleout tables inherit its routing function (42000) | DROP ROUTING or DROP ROUTING FUNCTION on a parent that other tables use with OF. | 
| [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Syntax error: a form outside the grammar, such as two actions in one statement. | 
| [1227](databaseclustergroups-errors-connection.md) Access denied; you need the '<PRIVILEGE>' privilege for this operation | The router user lacks the privilege for database cluster groups for Aurora. | 
| [1412](databaseclustergroups-errors-routing.md) | The routing layer routed a statement on the definition from before the change. On Aurora MySQL, the routing layer resends a text-protocol statement up to 3 times first; the session stays open. Retry the statement. | 
| [63928](databaseclustergroups-errors-routing.md) | Inside a transaction, a statement needed a definition that changed after the transaction's first routed statement, and the routing layer rolled the whole transaction back. Retry the whole transaction from its first statement. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Message | Meaning | 
| --- | --- | --- | 
| [42710](databaseclustergroups-errors-scaleout.md) | scaleout table "<table>" already has a member in collocation group "<collocation>" | ADD MEMBER of a second member table in one collocation. Map the new member table in a new collocation. | 
| [42P17](databaseclustergroups-errors-scaleout.md) | scaleout table "<table>" has no member in collocation group "<group>", which its routing function targets (or collocation groups "<group1>", "<group2>" for several) | A switch to a function that targets a collocation with no member table, or DROP MEMBER of the only member table in a targeted collocation. | 
| [2BP01](databaseclustergroups-errors-scaleout.md) | – | The member table belongs to another scaleout table. | 
| [42704](databaseclustergroups-errors-scaleout.md) | member "<db.schema.table>" has no data mapping | ADD MEMBER of a member table that has no table-level data mapping. The scaleout table's member tables stay unchanged. Map the member table with INSERT INTO dbclustergroup\_sys.data\_mappings, and then run the statement again. | 
| [42601](databaseclustergroups-errors-routing.md) | syntax error | Syntax error: a form outside the grammar, such as two actions in one statement. | 
| [42501](databaseclustergroups-errors-connection.md) | permission denied: must have role "DBCLUSTERGROUP\_METADATA\_ADMIN" | The router user lacks the privilege for database cluster groups for Aurora. | 
| [40001](databaseclustergroups-errors-routing.md) | A message that the routing mappings of the transaction changed and that you must retry the transaction | Outside a transaction block: the routing layer routed a statement on the definition from before the change, after its re-sends. The session stays open. Retry the statement. | 
| [40001](databaseclustergroups-errors-routing.md) | A message that the routing mappings of the transaction changed and that you must retry the transaction | Inside a transaction block: a statement needed a definition newer than the transaction's snapshot. Roll back, and retry the whole transaction from its first statement. | 
| [25001](databaseclustergroups-errors-scaleout.md) | ALTER SCALEOUT TABLE cannot run inside a transaction block | The statement ran inside a transaction block, or with autocommit turned off. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | scaleout table '<table>' would have <n> members; the limit is <max> | The table would have more than 10,000 members. | 
| [42710](databaseclustergroups-errors-scaleout.md) | scaleout table "<name>" already exists | RENAME TO names a scaleout table that exists. A name that a data mapping uses fails with data mapping "<name>" already exists. | 
| [42P07](databaseclustergroups-errors-scaleout.md) | RENAME list must not contain duplicate target names | Two renames use the same new name. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | RENAME list must not rename a table to its own name | A rename gives a table its current name. A list that renames one table twice also fails with 0A000. | 
| [42P21](databaseclustergroups-errors-scaleout.md) | – | The collation of a key column differs from the collation of the parent key in the same position. | 
| [42P17](databaseclustergroups-errors-scaleout.md) | – | Values in the new function are equal or overlap under the key collation. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | – | The new function uses VALUES IN RANGE on a string routing key, which isn't supported. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | cannot clear routing on scaleout table '<name>': other scaleout tables inherit its routing function | DROP ROUTING or DROP ROUTING FUNCTION on a parent that other tables use with OF. | 

------

## Related statements
<a name="databaseclustergroups-sql-alter-scaleout-table-related"></a>

For more information, see the following:
+ [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md)
+ [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md)
+ [DROP SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-drop-scaleout-routing-function.md)
+ [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora MySQL) or [aurora\_get\_scaleout\_tabledef](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora PostgreSQL)
+ [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md)
+ [DELETE FROM dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-delete-data-mappings.md)