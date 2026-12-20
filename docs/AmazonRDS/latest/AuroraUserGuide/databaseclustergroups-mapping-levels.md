

# Using database-level, schema-level, and table-level mappings

A data mapping generally maps a whole object to one member cluster of a database cluster group for Aurora. A database-level mapping maps a whole database and every object in it, and a table-level mapping maps one table of the database to one member cluster. On Aurora PostgreSQL, a schema-level mapping maps one schema of a database. A scaleout table isn't mapped as a whole: each of its member tables has its own table-level mapping, so the scaleout table's rows can span member clusters. See [Scaleout tables and routing functions](databaseclustergroups-scaleout-tables.md). For how mappings work, see [Data mappings and collocations](databaseclustergroups-data-mappings.md). For the statement grammar, see [Data mapping statements](databaseclustergroups-sql-mappings.md).

## Starting with database-level mappings
<a name="databaseclustergroups-mapping-levels-starting-point"></a>

Database-level mappings, and on Aurora PostgreSQL schema-level mappings, are the most common starting point. If your application already keeps each tenant or domain in its own database, or, on Aurora PostgreSQL, in its own schema, map each one to the member cluster that already holds it.

Both engines support database-level and table-level mappings, and Aurora PostgreSQL also supports schema-level mappings, as the following table shows.


| Level | What it places | 
| --- | --- | 
| Database | An entire database on one member cluster | 
| Schema (Aurora PostgreSQL) | One schema of a database on one member cluster | 
| Table | One table on one member cluster | 

On Aurora PostgreSQL, the level decides which columns a mapping row names:
+ A database-level row names only the database and the member cluster.
+ A schema-level row names the database and the schema, both as router names and as cluster names.
+ A table-level row names the database, the schema, and the table, both as router names and as cluster names.

On Aurora PostgreSQL, a database-level row stores an empty string, not `NULL`, in its schema and table columns. For the columns, see [Columns and example queries](databaseclustergroups-sysviews-data-mappings.md#databaseclustergroups-sysviews-data-mappings-columns). For example statements that place a schema, a whole database, or a table, see [Data placement options](databaseclustergroups-data-mappings.md#databaseclustergroups-data-mappings-placement).

## Choosing the mapping level
<a name="databaseclustergroups-cr-database-level-and-table-level-mappings"></a>

A database-level mapping gives you the following:
+ **No routing key to choose or carry.** The routing layer directs every query on a mapped name to the member cluster that stores it. For queries on mapped names, the change to the application is the connection string.
+ **The wider SQL surface.** On Aurora MySQL, a routed session on mapped databases supports the SQL that applications send, including joins, subqueries, common table expressions, transactions, savepoints, and prepared statements. It rejects DDL, which runs through a pinned session or a direct connection. `CALL` and stored function calls run on the member cluster that the database's data mapping names, and each member cluster generates `AUTO_INCREMENT` values for its own tables.

  On Aurora PostgreSQL, a session on a database that has a database-level mapping runs in passthrough mode. The routing layer relays the whole session to the member cluster without parsing its statements. The full SQL surface of that member cluster applies, including DDL, `CALL`, and sequences.

  On Aurora PostgreSQL, a session on schema-level or table-level mappings runs in query routing mode instead. That mode supports joins, subqueries, common table expressions, transactions, savepoints, and prepared statements on one member cluster. It refuses DDL with SQLSTATE `0A000`. The message is `This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster.` It also refuses `CALL` with SQLSTATE `0A000`. When a schema-level mapping places the procedure's schema, the message is the same as for DDL. When no schema-level mapping places that schema, the message is `no member cluster could be resolved for this query`.

  On Aurora PostgreSQL, in query routing mode, a call that names a function with its schema, such as `SELECT public.f()`, fails with SQLSTATE `0A000`. The message is `qualified function calls are not supported for schema "public"`. A schema that has a schema-level data mapping is the exception. Otherwise, call the function without its schema in a statement that reads a mapped table, pin the session first, or use passthrough mode. Calls qualified with `pg_catalog` or `information_schema` aren't affected.
+ **Whole-database moves.** A database in its own collocation moves in one operation. On Aurora PostgreSQL, a schema in its own collocation also moves in one operation.
+ **Child tables follow their parents.** With a database for each tenant or domain, or on Aurora PostgreSQL a schema, every table of it is on one member cluster, so joins between those tables resolve to that member cluster.

Use a table-level mapping when tables of one database, or on Aurora PostgreSQL one schema, must sit on different member clusters or move on their own. Table-level mappings also place the member tables of a scaleout table.

To choose a placement for each object, work through these questions in order:

1. **Does the whole object fit on one member cluster?** Map it with a data mapping. This covers a database for each tenant, or on Aurora PostgreSQL a schema, and any table that you keep whole.

1. **Must the rows of one table span member clusters?** Use a scaleout table, the only construct that spreads the rows of one table. See [Choosing a routing key and routing function](databaseclustergroups-routing-key.md).

1. **Must this object move on its own, or stay with related objects?** Give an object that moves alone its own collocation, and give related objects one shared collocation. See [Planning collocations and headroom](databaseclustergroups-collocation-planning.md).

1. **Which level?** Map at the coarsest level that expresses your intent. A database-level mapping collocates everything in that database. On Aurora PostgreSQL, a schema-level mapping collocates everything in that schema.

If you plan to move an object by itself, for example one database for each tenant, or on Aurora PostgreSQL a schema, give it its own collocation when you create its mapping. To move one mapping to its own collocation later, set `router_collocation_group` and `member_cluster_alias` together in one `UPDATE`. Use the current alias to keep the data where it is. Don't delete and insert the mapping again, because the object doesn't route between the two statements. On Aurora MySQL, if the mapping is a member table of a scaleout table, the `UPDATE` fails with error 64066 when it would leave a collocation that the routing function targets without a member. On Aurora PostgreSQL, an `UPDATE` that sets only `member_cluster_alias` on one mapping of a collocation fails with SQLSTATE `2BP01`, `member_cluster_alias cannot be changed on one data mapping because "<mapping>" belongs to collocation group "<collocation>"`.

## Rules and limits of each level
<a name="databaseclustergroups-mapping-levels-rules"></a>

Each level has the following rules and limits:
+ **One database, one level.** A database-level mapping can't coexist with a table-level mapping for one database, or on Aurora PostgreSQL with a schema-level mapping. While the database-level mapping exists, the routing layer rejects the other mapping. On Aurora MySQL, the statement fails with error 64060 (SQLSTATE `42000`). On Aurora PostgreSQL, it fails with SQLSTATE `42P17`, `database "<database>" is already mapped at a different level`. The reverse order is refused with the same error, and no row is written.
+ **In one schema, one level.** On Aurora PostgreSQL, a schema-level mapping and table-level mappings exclude each other in one schema. The statement fails with SQLSTATE `42P17`, `schema "<database>.<schema>" is already mapped at a different level`. Different schemas of one database can use different levels.
+ **Map every table or none.** In a database with table-level mappings, or on Aurora PostgreSQL a schema, a table that you leave unmapped isn't reachable through the routing endpoint. On Aurora PostgreSQL, a statement on it fails with SQLSTATE `42P01`, `relation "<schema>.<table>" does not exist`.
+ **One database must fit one member cluster.** To grow the database, scale that member cluster up. A database moves whole, so you can't spread one large tenant database. On Aurora PostgreSQL, a schema also must fit one member cluster and moves whole.
+ **Cross-database work is local only on one member cluster.** On Aurora MySQL, the routing layer refuses joins and transactions across databases on different member clusters. Put databases that your application joins or writes together in one collocation.

  **A session works in one database.** On Aurora PostgreSQL, there are no statements across databases. A session stays in one database for its whole life, so open one connection for each database. Put schemas that your application joins or writes together in one collocation.
+ **A database that holds a scaleout table can't also be database-level.** The member tables of a scaleout table use table-level mappings. In a group that mixes both, keep the scaleout table in its own database.
+ **A table can become a scaleout table later.** Convert a table when it outgrows its member cluster. Data movement moves whole tables, so you load the member tables of the new scaleout table yourself.
+ **Names match in exact letter case.** On Aurora MySQL, `lower_case_table_names` is fixed at 0, so the routing layer matches database and table names in exact letter case, quoted or not.

  **Unquoted names fold to lower case.** On Aurora PostgreSQL, the routing layer folds an unquoted name to lower case before it looks up the mapping. If a stored router name has upper-case letters, quote the name in your statements.

## Changing from database-level to table-level mappings
<a name="databaseclustergroups-changing-from-database-level-to-table-level-mappings"></a>

Changing a database from database-level to table-level placement is a replacement, not an edit. You delete one database-level row and insert one table-level row for each table, in that order, which is the only order that the routing layer accepts. A mapping change reaches the routing layer within a short time. For what an open session or transaction sees in that time, see [Applying data mapping changes](databaseclustergroups-data-mappings.md#databaseclustergroups-when-a-data-mapping-change-takes-effect).

On Aurora PostgreSQL, after the change, sessions on that database run in query routing mode instead of passthrough mode. Query routing mode accepts a narrower set of statements. Before you change the mappings, compare the statements that your application runs with the list in [Running queries and transactions through the routing layer](databaseclustergroups-queries.md).

**Important**  
**The database is unreachable during the change**  
On Aurora MySQL, from the delete until the table-level mappings reach the routing layer, the tables of that database aren't reachable through the routing endpoint. The following procedure shows the error that a client gets. Stop application traffic to that database before you start, and run the insert directly after the delete.  
On Aurora PostgreSQL, between the delete and the insert, a new sign-in to the database fails with SQLSTATE `3D000`, `database "app_db" does not exist`. Stop application traffic to the database and close its open sessions before you start. Run the `INSERT` immediately after the `DELETE`.

Before you change the mappings, export them, as [Exporting the mappings](databaseclustergroups-changing-mappings.md#databaseclustergroups-export-mappings) describes. Run every statement in the following procedure at the routing endpoint, in query routing mode, as a router user that has `dbclustergroup_metadata_admin`. Run each mapping statement outside a transaction. One multi-row `INSERT` applies all of its rows or none, so put every table of the database in one statement. The routing layer rejects `ORDER BY` on `dbclustergroup_sys.data_mappings`, so sort the rows that you read on the client.

One statement can add, change, or remove at most 1,000 data mappings, so a database with more tables needs several statements. Its tables stay partly mapped until the last statement runs. For more information about the limit, see [Routing metadata and naming limits](databaseclustergroups-limitations.md#databaseclustergroups-limitations-routing-metadata-limits).

On Aurora MySQL, during the change, a connection to the database succeeds, but a statement on one of its tables fails with error 1146 (SQLSTATE `42S02`): `Table '<database>.<table>' doesn't exist`.

**To change from database-level to table-level mappings**

1. In your application, stop traffic to the database, `app_db` in this example.

   On Aurora PostgreSQL, connect to the routing endpoint with the reserved login database `postgres_dbclustergroup`, not with `app_db`. The following command connects with `psql`, with TLS required.

   ```bash
   psql "host={{ROUTING_ENDPOINT}} port=5432 user={{ROUTER_USER}} dbname=postgres_dbclustergroup sslmode=require"
   ```

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, read the database-level row, and note its `member_cluster_alias` and `router_collocation_group`. The delete in the next step removes the only record of both values. A database-level row has an empty string, not NULL, in its table column, so an empty `router_table_name` selects only that row.

   ```sql
   SELECT * FROM dbclustergroup_sys.data_mappings WHERE (router_db_name, router_table_name) = ('app_db', '');
   ```

------
#### [ Aurora PostgreSQL ]

   At the routing endpoint, read the database-level row, and note its `member_cluster_alias` and `router_collocation_group`. The delete in the next step removes the only record of both values. An empty `router_schema_name` selects only the database-level row.

   ```sql
   SELECT * FROM dbclustergroup_sys.data_mappings WHERE (router_db_name, router_schema_name) = ('app_db', '');
   ```

------

1. At the routing endpoint, delete the database-level mapping.

------
#### [ Aurora MySQL ]

   ```sql
   DELETE FROM dbclustergroup_sys.data_mappings WHERE (router_db_name, router_table_name) = ('app_db', '');
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   DELETE FROM dbclustergroup_sys.data_mappings WHERE (router_db_name, router_schema_name) = ('app_db', '');
   ```

------

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, insert the table-level mappings for every table of that database in one multi-row `INSERT`. In every row, use the `member_cluster_alias` and the `router_collocation_group` that you noted. A row that names no collocation gets the default collocation. The following example maps the two tables `orders` and `customers` of `app_db`.

   ```sql
   INSERT INTO dbclustergroup_sys.data_mappings
     (cluster_db_name, cluster_table_name, router_db_name, router_table_name, member_cluster_alias, router_collocation_group)
   VALUES ('app_db', 'orders', 'app_db', 'orders', '{{MEMBER_CLUSTER_ALIAS}}', '{{COLLOCATION}}'),
          ('app_db', 'customers', 'app_db', 'customers', '{{MEMBER_CLUSTER_ALIAS}}', '{{COLLOCATION}}');
   ```

------
#### [ Aurora PostgreSQL ]

   At the routing endpoint, insert the table-level mappings for every table of the database in one multi-row `INSERT`. In every row, use the values that you noted. The following example maps the tables `orders` and `customers` of the schema `public`.

   ```sql
   INSERT INTO dbclustergroup_sys.data_mappings
     (router_db_name, router_schema_name, router_table_name,
      cluster_db_name, cluster_schema_name, cluster_table_name,
      member_cluster_alias, router_collocation_group)
   VALUES
     ('app_db', 'public', 'orders', 'app_db', 'public', 'orders', '{{MEMBER_CLUSTER_ALIAS}}', '{{COLLOCATION}}'),
     ('app_db', 'public', 'customers', 'app_db', 'public', 'customers', '{{MEMBER_CLUSTER_ALIAS}}', '{{COLLOCATION}}');
   ```

------

1. At the routing endpoint, read the mappings back, and compare them with your export.

   ```sql
   SELECT * FROM dbclustergroup_sys.data_mappings WHERE router_db_name = 'app_db';
   ```

   On Aurora PostgreSQL, connect to the database `app_db` at the routing endpoint, and run one routed read on each table.

   ```sql
   SELECT * FROM public.orders LIMIT 1;
   SELECT * FROM public.customers LIMIT 1;
   ```

1. On Aurora MySQL, at the routing endpoint, run one routed read on each table. Then, in your application, restart traffic to the database.

   On Aurora PostgreSQL, in your application, restart traffic to the database.

After the change, the database's tables can move to other member clusters on their own, as their collocations allow. To add, repoint, or remove mappings after you load data, see [Changing data mappings](databaseclustergroups-changing-mappings.md).

## Example: placing a table on one member cluster
<a name="databaseclustergroups-example-placing-a-table-on-one-member-cluster"></a>

The following example places one whole table on one member cluster with a table-level mapping. A new group has no data mappings, so no object is reachable through the routing endpoint until you add a mapping.

Your router user needs a member cluster user of the same name that has privileges on the table. The routing layer reaches the member cluster as that user. On Aurora MySQL, without one, the router user can't reach that member cluster or pin to it. For more information, see [Router users and routing layer privileges](databaseclustergroups-router-users.md).

Create the table on the member cluster over a direct connection or a pinned session. A pinned session passes the DDL through to the member cluster unchanged, and it names objects by their cluster names. The routing layer doesn't check a mapping against the member cluster, so create the table before you map it. Then add the mapping at the routing endpoint, in a session that isn't pinned. A pinned session sends a mapping statement to the member cluster, not to the routing layer. For pinning, see [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md).

Before you start, create the database `retail_db` on the member cluster where you place the table. On Aurora PostgreSQL, the pin value names this database.

**To create the table on the member cluster**

1. On Aurora MySQL, at the routing endpoint, in query routing mode, copy the alias of the member cluster where you place the table.

   On Aurora PostgreSQL, at the routing endpoint, in a session on `postgres_dbclustergroup`, copy the alias of the member cluster where you place the table.

   ```sql
   SELECT member_cluster_alias, db_cluster_identifier FROM dbclustergroup_sys.member_cluster_mappings;
   ```

1. On Aurora MySQL, connect to that member cluster directly through its cluster endpoint, or pin a session to it at the routing endpoint with `SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}';`.

   On Aurora PostgreSQL, connect to that member cluster directly through its cluster endpoint, or pin the session to it at the routing endpoint with `SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}/retail_db';`. Send the pin from `psql`, which uses the simple query protocol. The routing layer refuses a pin sent with the extended query protocol.

1. 

------
#### [ Aurora MySQL ]

   On the member cluster (direct or pinned session), create the table.

   ```sql
   CREATE TABLE retail_db.customer (customer_id INT NOT NULL PRIMARY KEY, name VARCHAR(100));
   ```

------
#### [ Aurora PostgreSQL ]

   On the member cluster (direct or pinned session), create the schema and the table.

   ```sql
   CREATE SCHEMA sales;
   CREATE TABLE sales.customer (customer_id bigint NOT NULL PRIMARY KEY, name varchar(100));
   ```

------

1. If you used a pinned session, at the routing endpoint, return it to query routing mode with `SET SESSION router_cluster_pin = DEFAULT;`.

**To map and query the table**

1. Connect to the routing endpoint as a router user that has `dbclustergroup_metadata_admin`. On Aurora PostgreSQL, connect with the database `postgres_dbclustergroup`. You can keep the session from the previous procedure if its user has that privilege.

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, insert the mapping outside a transaction. If your driver opens a transaction by default, turn on autocommit for this session. This row places the table `retail_db.customer` under the router table name `customer_s1`, in a collocation of its own, so that the table can move by itself later.

   ```sql
   INSERT INTO dbclustergroup_sys.data_mappings
     (cluster_db_name, cluster_table_name, router_db_name, router_table_name, member_cluster_alias, router_collocation_group)
   VALUES ('retail_db', 'customer', 'retail_db', 'customer_s1', '{{MEMBER_CLUSTER_ALIAS}}', 'cg_customer');
   ```

------
#### [ Aurora PostgreSQL ]

   At the routing endpoint, insert the mapping outside a transaction block. `psql` turns on autocommit by default. This row places the table `sales.customer` of `retail_db` under the router table name `customer_s1`. The row puts the table in a collocation of its own, so that the table can move by itself later.

   ```sql
   INSERT INTO dbclustergroup_sys.data_mappings
     (cluster_db_name, cluster_schema_name, cluster_table_name, router_db_name, router_schema_name, router_table_name, member_cluster_alias, router_collocation_group)
   VALUES ('retail_db', 'sales', 'customer', 'retail_db', 'sales', 'customer_s1', '{{MEMBER_CLUSTER_ALIAS}}', 'cg_customer');
   ```

------

1. At the routing endpoint, read the row back to check the member cluster alias and the cluster names.

   ```sql
   SELECT * FROM dbclustergroup_sys.data_mappings WHERE router_db_name = 'retail_db';
   ```

1. 

------
#### [ Aurora MySQL ]

   At the routing endpoint, query the router name. After the mapping reaches the routing layer, the routing layer sends the statement to the member cluster that the mapping names.

   ```sql
   SELECT * FROM retail_db.customer_s1;
   ```

------
#### [ Aurora PostgreSQL ]

   Connect to the routing endpoint with the database `retail_db`, and query the router name. The routing layer sends the statement to the member cluster that the mapping names.

   ```sql
   SELECT * FROM sales.customer_s1;
   ```

------

## Packaged applications
<a name="databaseclustergroups-mapping-levels-packaged-applications"></a>

A packaged or third-party application is one that you install and run but don't change. Its schema and SQL come from its vendor. You add its clusters to a group as they are and, if you route it, use database-level mappings. The group then scales the number of instances that you run, not one instance beyond a member cluster.

Scaleout tables don't apply. They need a routing key on every owned table and nearly every statement. You can't add a column to a schema that you don't own or change the queries that its persistence layer generates. On Aurora MySQL, with a database-level mapping, every table of an instance's database lives on one member cluster, so the application's joins, transactions, sequence tables, and lookups by ID work as they do on one cluster. On Aurora PostgreSQL, with a database-level mapping, the session runs in passthrough mode, so the product's SQL runs on its member cluster without parsing by the routing layer, and its joins, transactions, sequences, and lookups by ID work as they do on one cluster.

Plan the placement as follows:
+ **One instance, one collocation.** On Aurora MySQL, if an instance uses several databases, map them into the same collocation, because the routing layer refuses statements across databases on different member clusters.

  **One database, one collocation.** On Aurora PostgreSQL, if an instance uses several databases, it already opens one connection for each database. Give each database its own collocation. A data movement job can't move a collocation whose objects are in more than one database, so move the instance one collocation at a time.
+ **Rebalance by moving instances.** To move load off a busy member cluster, move whole instances off it by moving their collocations with data movement. The application keeps the same endpoint and database names. For more information, see [Moving data between member clusters](databaseclustergroups-data-movement.md).
+ **Put new instances where there is headroom.** Create the new instance's database on its target member cluster, then map it.
+ **Scale one instance vertically.** Raise its member cluster's capacity. When the member cluster can't grow further, move the other instances off it.

In the compatibility pass, exercise every feature that you rely on, including the installer, upgrades, background jobs, and reports. Run the application's own schema creation and upgrades on the member cluster, directly or through a pinned session. On Aurora PostgreSQL, send the pin from a client that uses the simple query protocol. If the installer can't set a session pin, or on Aurora PostgreSQL its driver sends the pin with the extended query protocol, point the installer at the member cluster's endpoint. Check the driver that the product ships. If a check fails and the product has no setting for it, keep that instance on its cluster endpoint. For the compatibility pass, see Testing an existing application before you route it.

Then map each instance's databases where they are, and verify each instance with a routed read for each mapping and a smoke test of the product's main screens and jobs. Point instances at the routing endpoint one at a time. To go back, point the instance at its cluster endpoint again.

## Related pages
<a name="databaseclustergroups-mapping-levels-related"></a>

The following pages cover related tasks and concepts.
+ [Data mappings and collocations](databaseclustergroups-data-mappings.md)
+ [Data mapping statements](databaseclustergroups-sql-mappings.md)
+ [Changing data mappings](databaseclustergroups-changing-mappings.md)
+ [Planning collocations and headroom](databaseclustergroups-collocation-planning.md)
+ [Sessions, transactions, and session pinning](databaseclustergroups-sessions.md)