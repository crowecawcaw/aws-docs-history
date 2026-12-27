

# CREATE SCALEOUT TABLE

Use `CREATE SCALEOUT TABLE` to spread the rows of one table across member tables on several member clusters of a database cluster group for Aurora.

## Description and syntax
<a name="databaseclustergroups-sql-create-scaleout-table-syntax"></a>

Creates a scaleout table: one table name at the routing endpoint whose rows a routing key spreads across member tables on several member clusters. The routing function maps each key to a collocation, and each member table is the only member table of the scaleout table in its collocation. The statement creates nothing on a member cluster; you create and load the member tables yourself. For the concepts, see [Scaleout tables and routing functions](databaseclustergroups-scaleout-tables.md). For a worked example with loading, see [Creating and loading a scaleout table](databaseclustergroups-create-scaleout-table.md).

------
#### [ Aurora MySQL ]

```sql
CREATE SCALEOUT TABLE {{table_name}} (
  ROUTE BY KEY({{column}} POSITION({{n}}) [, {{column}} POSITION({{n}}) ...])
    { USING ROUTING FUNCTION {{function_name}} | USING ROUTING FUNCTION OF {{parent_table}} }
)
[{{table_option}} [[,] {{table_option}}] ...]
MEMBERS (
  MEMBER {{member_table}} [, MEMBER {{member_table}} ...]
);

{{table_option}} ::=
    [DEFAULT] CHARACTER SET [=] {{charset}}
  | [DEFAULT] COLLATE [=] {{collation}}
```

The table options can come in any order, with or without a comma between them.

------
#### [ Aurora PostgreSQL ]

```sql
CREATE SCALEOUT TABLE [IF NOT EXISTS] {{table_name}} (
  ROUTE BY KEY({{column}} [POSITION({{n}})] [COLLATE {{collation}}] [, {{column}} [POSITION({{n}})] [COLLATE {{collation}}] ...])
    [ USING ROUTING FUNCTION {{function_name}} | USING ROUTING FUNCTION OF {{parent_table}} ]
)
[{{table_option}} ...]
MEMBERS (
  MEMBER {{db}}.{{schema}}.{{member_table}} [, MEMBER {{db}}.{{schema}}.{{member_table}} ...]
);

{{table_option}} ::=
    CHARACTER SET {{charset}}
  | COLLATE {{collation}}
```

------

## Parameters and options
<a name="databaseclustergroups-sql-create-scaleout-table-parameters"></a>

The statement takes the following parameters.

{{table\_name}}  

------
#### [ Aurora MySQL ]
A name unique across the group, not only in its database. Scaleout tables and router table names share one namespace, so the name must differ from every router table name (the `router_table_name` of a data mapping) and from every other scaleout table.  
On Aurora MySQL, you can qualify the name with a database; in queries, the routing layer accepts and ignores the qualifier. You query the table through a database that holds its member tables.

------
#### [ Aurora PostgreSQL ]
A name unique across the group, not only in its database or schema. Scaleout tables and data mappings share one namespace. The name must differ from every `router_table_name` of a data mapping and from every other scaleout table. With `IF NOT EXISTS`, the statement returns no error when a scaleout table with the name exists.  
The routing layer stores only the last part of the name. It checks a schema or database qualifier and then ignores it, so `orders`, `app.orders`, and `db.app.orders` name the same scaleout table. To query the table, connect to the `router_db_name` of its members, and set `search_path` to their `router_schema_name` or qualify the table name with it.

------

ROUTE BY KEY({{column}} POSITION({{n}}) [, ...]) (Aurora MySQL)ROUTE BY KEY({{column}} [POSITION({{n}})] [, ...]) (Aurora PostgreSQL)  

------
#### [ Aurora MySQL ]
The routing key columns and their positions in the member tables: `POSITION(2)` is the second column. Give `POSITION` on every key column or on none. Without `POSITION`, the routing layer refuses every `INSERT ... VALUES` that has no column list (Aurora MySQL error 1235, `Routing key column '<column>' has an invalid position in metadata`). An `INSERT` with a column list doesn't need it. The key has as many columns as the routing function has parameters, in parameter order. Give every scaleout table a `ROUTE BY KEY` clause; you can't query a scaleout table that has none.

------
#### [ Aurora PostgreSQL ]
The routing key columns and their positions in the member tables: `POSITION(2)` is the second column. `POSITION` is optional. Give it for all key columns or for none. Each position is non-zero and unique. Otherwise, the statement fails with SQLSTATE `42601`. Without `POSITION` on each key column, the routing layer refuses an `INSERT ... VALUES` that has no column list, with SQLSTATE `0A000`, `Routing key column '<column>' has an invalid position in metadata`. An `INSERT` with a column list works either way. The key has as many columns as the routing function has parameters, in parameter order. On a character key column, you can add `COLLATE` after `POSITION`, for example `ROUTE BY KEY (k POSITION(1) COLLATE "C")`. Write the collation name in double quotes, because an unquoted name folds to lower case. The routing layer checks and stores the collation, but it compares and hashes a character key by its bytes under every collation.

------

USING ROUTING FUNCTION {{function\_name}}  
The routing function that places the rows. A scaleout table uses one routing function. See [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md).  
The clause is optional. To bind a function later, run `ALTER SCALEOUT TABLE … ADD ROUTING FUNCTION`. See [ALTER SCALEOUT TABLE](databaseclustergroups-sql-alter-scaleout-table.md).

USING ROUTING FUNCTION OF {{parent\_table}}  

------
#### [ Aurora MySQL ]
Follows the routing function of a parent scaleout table, and switches when the parent switches. The parent has its own function, not one taken with `OF`. The child table carries the routing key column itself.

------
#### [ Aurora PostgreSQL ]
Follows the routing function of a parent scaleout table. The parent must have its own routing function. Each routing key column must have the same collation as the parent key column in the same position.

------

[DEFAULT] CHARACTER SET {{charset}}, [DEFAULT] COLLATE {{collation}} (Aurora MySQL)CHARACTER SET {{charset}}, COLLATE {{collation}} (Aurora PostgreSQL)  

------
#### [ Aurora MySQL ]
The table default character set and collation. The routing layer stores them, and `SHOW CREATE SCALEOUT TABLE` shows them. A character routing key that doesn't name its own `COLLATE` takes these settings, and the routing layer compares its values under that collation. A character routing key needs the same collation on every member cluster.

------
#### [ Aurora PostgreSQL ]
The table character set and collation. The routing layer checks them against Aurora PostgreSQL encoding and collation names and stores them. An unknown name fails with SQLSTATE `42704`. The routing layer supports only the `UTF8` encoding. Another encoding, or a collation that the routing layer can't route on, fails with SQLSTATE `0A000`, for example `Character set 'LATIN1' is not supported for scaleout tables`. Give each option once. A repeated option fails with SQLSTATE `42601`.

------

MEMBER {{member\_table}} (Aurora MySQL)MEMBER {{db}}.{{schema}}.{{member\_table}} (Aurora PostgreSQL)  

------
#### [ Aurora MySQL ]
The router table name of one member table, from its table-level data mapping, fully qualified. List one for each collocation that the function targets.  
On Aurora MySQL, write {{db}}.{{member\_table}}, such as `db.orders_s1`.

------
#### [ Aurora PostgreSQL ]
One member table, named by the `router_db_name`, `router_schema_name`, and `router_table_name` of its table-level data mapping, such as `db.app.orders_s1`. Another form fails with SQLSTATE `42602`. List one member for each collocation that the function targets. The `MEMBERS` clause is required and lists at least one member. For data mappings, see [Data mapping statements](databaseclustergroups-sql-mappings.md).

------

## Where it runs and required privileges
<a name="databaseclustergroups-sql-create-scaleout-table-privileges"></a>

Run the statement at the routing endpoint, in a session that isn't pinned, outside a transaction. On Aurora MySQL, inside a transaction the routing layer refuses the statement with error 1179. For the details, see [Where these statements run](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-where-statements-run).

The router user needs `dbclustergroup_metadata_admin` or `dbclustergroup_super_admin`. For all privileges for database cluster groups for Aurora, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-create-scaleout-table-usage"></a>

Keep the following in mind when you use the statement.
+ Each member table needs a table-level data mapping first, in a collocation that no other member table of the same scaleout table uses. Create the objects in the order shown in [Order of creation](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-order-of-creation).
+ The routing layer doesn't check the member tables when you create the scaleout table, add a member, or change a member table later; it checks only its metadata. On Aurora PostgreSQL, it doesn't check that a member table or its key column exists on the member cluster. Keep every member table identical: the same columns, in the same order, with the same data types. On Aurora MySQL, otherwise a statement can fail on some member clusters, or an `INSERT` without a column list can write values into the wrong columns. See [Member table definitions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-scaleout-tables-definition).
+ **Aurora MySQL:** The routing layer uses `POSITION` for an `INSERT ... VALUES` with no column list.
+ To keep related rows together, give each related table the same routing key and routing function, or point it at the parent with `OF`. A join on the key then runs on one member cluster.
+ The routing layer refuses a statement without the routing key; on Aurora PostgreSQL, with SQLSTATE `0A000`. Write the key as an equality or `IN` predicate on a literal. On Aurora PostgreSQL, the routing layer doesn't evaluate arithmetic or operators on a key value, but it evaluates `CAST`, `::`, `concat`, `concat_ws`, `gen_random_uuid`, and `uuid_generate_v4` when every argument is a literal. It computes `gen_random_uuid()` or `uuid_generate_v4()` in a key value only in a simple query: it computes the UUID one time, routes by it, and sends that value to the member cluster. A prepared statement, or any statement sent with the extended query protocol, that computes a UUID key fails with SQLSTATE `0A000`. Most drivers use that protocol, so generate the UUID in your application and send it as a literal or a bound parameter. For the key forms that route, and the functions that the routing layer evaluates in a key value, see [Statement compatibility](databaseclustergroups-compatibility.md).
+ **Aurora PostgreSQL:** One statement must target one collocation. An `IN` list whose keys span member clusters fails with SQLSTATE `0A000`, `Statements across member clusters are not supported. Ensure the statement targets a single member cluster.` Keys in two collocations on one member cluster fail with SQLSTATE `0A000`, `no member cluster could be resolved for this query`.
+ You can't update a routing key column. On Aurora PostgreSQL, such an `UPDATE` fails with SQLSTATE `0A000`, `UPDATE of routing key column '<column>' is not allowed`. Each member cluster enforces a unique constraint on its own member table only, so a unique constraint holds across the scaleout table only when it includes every routing key column. An `AUTO_INCREMENT` column on Aurora MySQL, or an identity or serial column on Aurora PostgreSQL, which draws from a sequence, counts within its own member cluster, so its values can repeat across member clusters. Generate values that must be unique across the group in your application.
+ A multi-row `INSERT` must send every row to one member cluster, or on Aurora PostgreSQL to one collocation. Group the rows in your application, by member cluster on Aurora MySQL and by collocation on Aurora PostgreSQL, and send one `INSERT` for each. For a `HASH` routing function, insert one row in each statement, because your application can't compute where a row goes.
+ Prepared statements work on a scaleout table. On Aurora MySQL, both text and binary-protocol prepared statements work, and the routing layer prepares the statement on a new member cluster first. On Aurora PostgreSQL, they work over the extended query protocol and with `PREPARE`, in a session that isn't pinned. The routing layer routes each execute, or Bind, by the routing key value bound for it.
+ In query routing mode, the routing layer refuses `INSERT ... SELECT` into a scaleout table, even when every row goes to one member cluster, with Aurora MySQL error 1235 or Aurora PostgreSQL SQLSTATE `0A000`, and the message `INSERT with a non-VALUES source is not supported for scaleout routing`. An `INSERT` with no `VALUES` clause fails with the same error and the message `INSERT without a VALUES clause is not supported for scaleout routing`: on Aurora MySQL, `INSERT ... SET`, and on Aurora PostgreSQL, `INSERT ... DEFAULT VALUES`. On Aurora PostgreSQL, an `INSERT` whose column list omits a key column also fails with SQLSTATE `0A000`. Use `INSERT ... VALUES` with the key.
+ **Aurora PostgreSQL:** `COPY ... FROM STDIN` into a scaleout table and a whole-table `COPY ... TO STDOUT` aren't supported. Both fail with SQLSTATE `0A000`, `This statement type cannot be routed`.
+ A pinned session can't reach a scaleout table. It reaches the member tables by their names on the member cluster, so keep each row you write there in the member table that its key maps to.
+ **Aurora PostgreSQL:** A statement can't name a scaleout table and a table placed by a data mapping. It fails with SQLSTATE `0A000`. The message starts with `Queries referencing both Scaleout Tables and Router Tables in the same statement are not supported.`, where Router Tables are tables that data mappings place, and then lists the tables of each kind.
+ Keep your own record of the statement. You read a definition back only with [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) on Aurora MySQL, or with `SELECT aurora_get_scaleout_tabledef('{{table_name}}');` on Aurora PostgreSQL.
+ `EXPLAIN CREATE SCALEOUT TABLE` isn't supported. On Aurora MySQL, the routing layer refuses it with error 1235, `EXPLAIN for SCALEOUT TABLE DDL is not supported yet`. On Aurora PostgreSQL, it refuses it with SQLSTATE `0A000` and the same message.

## Examples
<a name="databaseclustergroups-sql-create-scaleout-table-examples"></a>

The following example creates `orders`, routed by `customer_id` through the routing function `orders_mod_fn`, with one member table in each of its two collocations.

------
#### [ Aurora MySQL ]

```sql
CREATE SCALEOUT TABLE orders (
  ROUTE BY KEY(customer_id POSITION(1)) USING ROUTING FUNCTION orders_mod_fn
)
MEMBERS (
  MEMBER db.orders_s1,
  MEMBER db.orders_s2
);
```

------
#### [ Aurora PostgreSQL ]

```sql
CREATE SCALEOUT TABLE orders (
  ROUTE BY KEY(customer_id POSITION(1)) USING ROUTING FUNCTION orders_mod_fn
)
MEMBERS (
  MEMBER db.app.orders_s1,
  MEMBER db.app.orders_s2
);
```

------

To keep `items` with `orders`, create `items` on the same key with `USING ROUTING FUNCTION OF orders`. On Aurora MySQL, you can also use `USING ROUTING FUNCTION orders_mod_fn`. On Aurora PostgreSQL, you can also name the function, with `USING ROUTING FUNCTION orders_mod_fn`. A table that names the function keeps it when `orders` switches to another routing function. Map its member tables in the same collocations as the `orders` member tables.

------
#### [ Aurora MySQL ]

```sql
CREATE SCALEOUT TABLE items (
  ROUTE BY KEY(customer_id POSITION(1)) USING ROUTING FUNCTION OF orders
)
MEMBERS (
  MEMBER {{items_member_1}},
  MEMBER {{items_member_2}}
);
```

------
#### [ Aurora PostgreSQL ]

```sql
CREATE SCALEOUT TABLE items (
  ROUTE BY KEY(customer_id POSITION(1)) USING ROUTING FUNCTION OF orders
)
MEMBERS (
  MEMBER db.app.items_s1,
  MEMBER db.app.items_s2
);
```

------

## Errors
<a name="databaseclustergroups-sql-create-scaleout-table-errors"></a>

A refused statement leaves nothing behind. The statement can return the following errors; on Aurora PostgreSQL, each row gives the Aurora PostgreSQL SQLSTATE. For all errors from the routing layer, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

------
#### [ Aurora MySQL ]


| Aurora MySQL | Meaning | 
| --- | --- | 
| [64025](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Data mapping '<name>' already exists (42000) | A router table name uses the name. | 
| [64000](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Member '<member>' has no data mapping. Create a data mapping for it. (42000) | A member table isn't mapped at table level, or the statement names its cluster name. Map it first, and name its router table name. | 
| [64040](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Member '<member>' already belongs to a scaleout table (42000) | A member table belongs to one scaleout table only. | 
| [64065](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Members '<member>' and '<member>' are in collocation group '<collocation>'. A scaleout table can have only one member per collocation group. (42000) | Two member tables share a collocation. | 
| [64066](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Scaleout table '<table>' has no member in collocation group '<collocation>', which its routing function targets (42000) With more than one group, the message reads collocation groups '<a>', '<b>'. | No listed member table is in a targeted collocation. | 
| [64020](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Scaleout table '<name>' already exists (42000) | A scaleout table with the name already exists. With IF NOT EXISTS, the statement succeeds and leaves the existing definition unchanged. | 
| [64001](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Scaleout table '<parent>' doesn't exist (42000) | USING ROUTING FUNCTION OF names a parent that doesn't exist. The parent must have its own routing function. | 
| [64061](databaseclustergroups-errors-scaleout.md#databaseclustergroups-data-mapping-and-scaleout-ddl-errors) Scaleout table '<name>' can't inherit its routing function from '<parent>'. '<parent>' must define its own routing function. (42000) | The OF parent itself uses OF, or has no routing function of its own. | 
| [1064](databaseclustergroups-errors-routing.md#databaseclustergroups-routing-and-statement-errors) | Syntax error: a form outside the grammar. | 
| 1179 CREATE SCALEOUT TABLE is not allowed inside a transaction (opened by BEGIN/START TRANSACTION or SET autocommit=0) (25000) | The statement ran inside a transaction. | 
| [1227](databaseclustergroups-errors-connection.md) Access denied; you need the '<PRIVILEGE>' privilege for this operation | The router user lacks the privilege for database cluster groups for Aurora. | 

------
#### [ Aurora PostgreSQL ]


| SQLSTATE | Message | Meaning | 
| --- | --- | --- | 
| [42710](databaseclustergroups-errors-scaleout.md) | data mapping "<name>" already exists | A data mapping uses the name as its router\_table\_name. | 
| [42704](databaseclustergroups-errors-scaleout.md) | member "<db.schema.table>" has no data mapping | A member table isn't mapped at table level. Map it first, and name it by the router names of its mapping. | 
| [2BP01](databaseclustergroups-errors-scaleout.md) | – | A member table already belongs to a scaleout table. A member table belongs to one scaleout table only. | 
| [42P17](databaseclustergroups-errors-scaleout.md) | members "<a>" and "<b>" are in collocation group "<collocation>" | Two member tables share a collocation. The hint is A scaleout table can have only one member per collocation group. | 
| [42P17](databaseclustergroups-errors-scaleout.md) | scaleout table "<table>" has no member in collocation group "<group>", which its routing function targets (or collocation groups "<group1>", "<group2>" for several) | No listed member table is in a targeted collocation. | 
| [42710](databaseclustergroups-errors-scaleout.md) | scaleout table "<name>" already exists | A scaleout table with the name already exists. With IF NOT EXISTS, the statement returns no error. | 
| [42704](databaseclustergroups-errors-scaleout.md) | – | The routing function or the OF parent table doesn't exist. | 
| [42P17](databaseclustergroups-errors-scaleout.md) | scaleout table "<name>" cannot inherit its routing function from "<parent>" | The OF parent itself uses OF, or has no routing function of its own. The hint is "<parent>" must define its own routing function. | 
| [42P21](databaseclustergroups-errors-scaleout.md) | – | A routing key column has a collation that differs from the parent key column in the same position. | 
| [42601](databaseclustergroups-errors-routing.md) | syntax error | Syntax error: a form outside the grammar. | 
| [42601](databaseclustergroups-errors-scaleout.md) | – | Some key columns have POSITION and others don't. | 
| [42601](databaseclustergroups-errors-scaleout.md) | Table name is required for this action | The table name is empty (""). | 
| [42602](databaseclustergroups-errors-scaleout.md) | "<member>" is not a valid member name | A member name isn't in the form db.schema.table. The hint is Use "db.schema.table". | 
| [42704](databaseclustergroups-errors-scaleout.md) | <name> is not a valid encoding name | The CHARACTER SET option names an unknown encoding. An unknown collation also fails with 42704. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | Scaleout table must have at least one member | The MEMBERS clause lists no member. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | scaleout table '<table>' would have <n> members; the limit is <max> | The table would have more than 10,000 members. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | – | The number of key columns differs from the number of routing function parameters. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | Character set '<name>' is not supported for scaleout tables | The CHARACTER SET option names an encoding other than UTF8. A collation that the routing layer can't route on also fails with 0A000. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | – | The routing function uses VALUES IN RANGE on a string routing key, which isn't supported. | 
| [0A000](databaseclustergroups-errors-scaleout.md) | – | The routing layer doesn't support a table, schema, or column name, or the name is longer than 63 bytes. | 
| [25001](databaseclustergroups-errors-scaleout.md) | CREATE SCALEOUT TABLE cannot run inside a transaction block | The statement ran inside a transaction block, or with autocommit turned off. | 
| [42501](databaseclustergroups-errors-connection.md) | permission denied: must have role "DBCLUSTERGROUP\_METADATA\_ADMIN" | The router user lacks the privilege for database cluster groups for Aurora. | 

------

A member table or routing key column that is missing on its member cluster causes no error when you create the scaleout table. The routing layer doesn't check the member clusters, so the statement succeeds. The member cluster returns its own error when a later statement reaches the missing table or column, for example SQLSTATE `42P01` on Aurora PostgreSQL for a missing table.

## Related statements
<a name="databaseclustergroups-sql-create-scaleout-table-related"></a>

For more information, see the following:
+ [ALTER SCALEOUT TABLE](databaseclustergroups-sql-alter-scaleout-table.md)
+ [DROP SCALEOUT TABLE](databaseclustergroups-sql-drop-scaleout-table.md)
+ [SHOW CREATE SCALEOUT TABLE](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora MySQL) or [aurora\_get\_scaleout\_tabledef](databaseclustergroups-sql-show-create-scaleout-table.md) (Aurora PostgreSQL)
+ [SHOW SCALEOUT TABLES](databaseclustergroups-sql-show-scaleout.md) (Aurora MySQL) or [aurora\_scaleout\_tables](databaseclustergroups-sql-show-scaleout.md) (Aurora PostgreSQL)
+ [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md)
+ [INSERT INTO dbclustergroup\_sys.data\_mappings](databaseclustergroups-sql-insert-data-mappings.md)
+ **Aurora MySQL:** [SET scaleout\_tables\_preferred\_member](databaseclustergroups-sql-set-scaleout-tables-preferred-member.md)