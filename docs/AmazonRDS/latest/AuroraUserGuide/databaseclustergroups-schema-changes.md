

# Rolling out schema changes

In a database cluster group for Aurora, each member cluster holds its own table definitions. The group holds the data mappings, routing functions, and scaleout table definitions. A schema change can touch both. The routing layer doesn't run DDL on your tables, and the group doesn't manage a schema change across its member clusters. You choose the order, and no transaction spans the two.

The usual way to reach each member cluster is a session pin. A pinned session passes statements through to its member cluster, so anything the member cluster accepts runs there, including DDL, administrative statements, and catalog reads. You can also use a direct connection.

In query routing mode, the routing endpoint refuses DDL. On Aurora MySQL, it rejects DDL with one error, Aurora MySQL error `1235` (SQLSTATE `42000`). A statement that the routing layer doesn't recognize and one that it recognizes but doesn't route return the same error, so match on the outcome, not on the text. On Aurora PostgreSQL, the refusal applies whatever table the statement names, and includes `CREATE`, `ALTER`, and `DROP` on tables, views, indexes, schemas, sequences, and functions, and `COMMENT`. The statement fails with SQLSTATE `0A000`, `This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster.` For more information, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

The following table shows where to run each kind of statement.


| Statement | Where it runs | 
| --- | --- | 
| CREATE, ALTER, DROP, RENAME, and TRUNCATE on a table, and CREATE INDEX (Aurora MySQL) | A session pin or a direct connection, with cluster names | 
| CREATE, ALTER, and DROP on a table, ALTER TABLE ... RENAME, and CREATE INDEX (Aurora PostgreSQL) | A session pin or a direct connection, with cluster names | 
| TRUNCATE of a table that a data mapping places (Aurora PostgreSQL) | The routing endpoint, when every named table is on one member cluster. TRUNCATE of a scaleout table fails with SQLSTATE 0A000, This statement type cannot be routed, so run it with a session pin or a direct connection on each member cluster. | 
| Stored procedures, functions, triggers, and events (Aurora MySQL) | A session pin or a direct connection, on each member cluster that needs them | 
| Functions, procedures, and triggers (Aurora PostgreSQL) | A session pin or a direct connection, on each member cluster that needs them | 
| Scaleout table and routing function statements | The routing endpoint, in a session that isn't pinned. A routing function has no ALTER statement. See [Changing a routing function](databaseclustergroups-changing-routing-function.md). | 
| GRANT and REVOKE for a scaleout table (Aurora MySQL) | On each member table, on each member cluster, with cluster names | 
| GRANT and REVOKE for a scaleout table (Aurora PostgreSQL) | On each member table, on each member cluster, with cluster names. At the routing endpoint, GRANT on database objects fails with SQLSTATE 0A000, GRANT on database objects is not supported; execute on a member cluster directly. | 
| LOCK TABLES on a scaleout table (Aurora MySQL) | On its member tables, through a session pin or a direct connection | 
| LOCK TABLE on a scaleout table (Aurora PostgreSQL) | On its member tables, through a session pin or a direct connection. At the routing endpoint, the statement fails with SQLSTATE 0A000. | 
| Account statements for router users, such as CREATE USER (Aurora MySQL) | The routing endpoint. Create the same-named user on each member cluster too. See [Router users and routing layer privileges](databaseclustergroups-router-users.md). | 
| Statements for router users, such as CREATE ROLE ... WITH LOGIN (Aurora PostgreSQL) | The routing endpoint. Create the same-named role on each member cluster too. See [Router users and routing layer privileges](databaseclustergroups-router-users.md). | 

Through a pin or a direct connection, use the cluster names from the `cluster_*_name` columns of `dbclustergroup_sys.data_mappings`. To change mappings and routing functions, see [Changing data mappings](databaseclustergroups-changing-mappings.md) and [Changing a routing function](databaseclustergroups-changing-routing-function.md).

## Running DDL through a session pin
<a name="databaseclustergroups-pin-ddl"></a>

A session pin binds your routing endpoint session to one member cluster and passes every statement through, so any DDL that the member cluster accepts runs there. You can roll out DDL to each member cluster in turn from one connection. For more information, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning). Keep the following in mind:
+ A pin applies to your session only, so use a dedicated session, not a pooled connection. You can't set or clear a pin inside a transaction. On Aurora PostgreSQL, a pin or unpin inside a transaction block fails with SQLSTATE `25001`, `not allowed to pin in a transaction block` or `not allowed to unpin in a transaction block`.
+ On Aurora PostgreSQL, send the pin and the unpin with the simple query protocol. For the pin rules, see [Usage notes](databaseclustergroups-sql-set-router-cluster-pin.md#databaseclustergroups-sql-set-router-cluster-pin-usage).
+ A pinned session uses cluster names and passes `dbclustergroup_sys` reads and `SCALEOUT` statements to the member cluster, where they fail. Change these definitions in an unpinned session.
+ A write to a member table through a pin bypasses routing. Keep each row on the member cluster that its key maps to.
+ On Aurora MySQL, a pin keeps the session's current database and doesn't convert it, so a router database name doesn't resolve on the member cluster. Name the cluster database name in the pin.

  On Aurora PostgreSQL, the pin names its database: `'{{MEMBER_CLUSTER_ALIAS}}/{{CLUSTER_DB}}'`. A value without `/` fails with SQLSTATE `22023`. An unknown alias fails with SQLSTATE `42704`. A member cluster that isn't accepting new sessions fails the pin with SQLSTATE `HV014`, `the member cluster is not accepting new sessions`.
+ On Aurora PostgreSQL, when you pin, each SQL-level prepared statement is prepared again on the member cluster. A prepared statement for another member cluster then fails at `EXECUTE` with SQLSTATE `22P02`.
+ On Aurora PostgreSQL, unpinning ends the member cluster session that the pin used, so its temporary tables are dropped. The session at the routing endpoint stays open. For more information, see [Usage notes](databaseclustergroups-sql-set-router-cluster-pin.md#databaseclustergroups-sql-set-router-cluster-pin-usage).

**To roll out DDL through a session pin**

1. Connect to the routing endpoint as a router user whose same-named member cluster user, or on Aurora PostgreSQL role, has DDL privileges on each member cluster that holds the object. Read the aliases from `dbclustergroup_sys.member_cluster_mappings`.

1. At the routing endpoint, outside a transaction, pin the session to the first member cluster, and confirm which one you reached.

1. In the pinned session, run the DDL with cluster names.

1. In the same session, clear the pin.

1. Repeat steps 2 through 4 for each member cluster that holds the object.

If the routing layer can't reach a member cluster, use a direct connection. The statements are as follows.

On Aurora MySQL, to pin with a database, use `'{{MEMBER_CLUSTER_ALIAS}}@{{CLUSTER_DB}}'`. For the variable, see [router\_cluster\_pin](databaseclustergroups-router-session-variables.md#databaseclustergroups-sysviews-router-cluster-pin).

Step 2, pin and confirm. On Aurora PostgreSQL, `SHOW router_cluster_pin` doesn't confirm a pin, so run a function on the member cluster instead, for example `aurora_db_instance_identifier()`.

------
#### [ Aurora MySQL ]

```sql
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}';
SELECT @@hostname, @@aurora_server_id;
```

------
#### [ Aurora PostgreSQL ]

```sql
SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}/{{CLUSTER_DB}}';
SELECT aurora_db_instance_identifier();
```

------

On Aurora MySQL, if the routing layer refuses the pin with error `1231`, use a quoted alias from `member_cluster_mappings`. For the error text, see [Error codes for database cluster groups for Aurora](databaseclustergroups-error-reference.md).

Step 3, run the DDL:

------
#### [ Aurora MySQL ]

```sql
ALTER TABLE {{CLUSTER_DB}}.{{TABLE}} ADD COLUMN {{COLUMN}} {{COLUMN_TYPE}} NULL;
```

------
#### [ Aurora PostgreSQL ]

```sql
ALTER TABLE {{CLUSTER_SCHEMA}}.{{TABLE}} ADD COLUMN {{COLUMN_NAME}} {{COLUMN_TYPE}} NULL;
```

------

Step 4, clear the pin. On Aurora MySQL, temporary objects on the member cluster don't block the return to routing.

```sql
SET SESSION router_cluster_pin = DEFAULT;
```

## Running DDL over a direct connection
<a name="databaseclustergroups-running-ddl-over-a-direct-connection"></a>

Use a direct connection, from a host in the group's VPC, for schema tools and for long or large-table changes.

**To run DDL over a direct connection**

1. At the routing endpoint, read the member cluster's DB cluster identifier from `dbclustergroup_sys.member_cluster_mappings`. Then, in the AWS CLI or the console, read its cluster endpoint, as described in [Connecting to an Amazon Aurora DB cluster](Aurora.Connecting.md).

1. On the member cluster (direct), run the DDL with cluster names. The connection follows the member cluster's own TLS settings. For TLS on the routing endpoint, see [Encryption in transit (TLS) and at rest](databaseclustergroups-tls.md).

1. Repeat for each member cluster that holds the object.

## Rolling out a schema change
<a name="databaseclustergroups-rolling-out-a-schema-change"></a>

Apply the change to every member cluster that holds the object, and then confirm that the member clusters and the routing layer agree.

Before you begin, do the following:
+ From the mapping rows, find each member cluster that holds the object and, for a scaleout table, each member table's cluster name.
+ Classify the change. An **expand** (add an object or column) runs member DDL first and the definitions last. A **contract** (remove one) does the reverse. A rename is both. A change to a routing key column is a routing change. See [Changing a routing function](databaseclustergroups-changing-routing-function.md).
+ Plan for the period when only some member clusters have the new schema. See [Keeping member clusters consistent](#databaseclustergroups-schema-changes-consistency).
+ Check that no move of the object's collocation is running, because a move blocks DDL on the objects that it carries until the job ends. On Aurora PostgreSQL, the move refuses DDL on those objects with SQLSTATE `57014` until its cleanup completes, when `cleanup_status` reads `Complete`. Check that no long transaction holds a lock on the table. Before you add a unique key, check each member cluster for duplicates. Otherwise, the DDL fails on some member clusters and succeeds on others.

**To roll out a schema change**

1. Take a drift baseline: table signatures on each member cluster (direct), and the mapping export at the routing endpoint. If they already differ, stop. See [Auditing access and member cluster configuration](databaseclustergroups-auditing.md).

1. For a contract, wait until the application stops using the object. Then remove its definitions at the routing endpoint, one statement per object: inheriting scaleout tables, parent scaleout tables, routing functions, then mapping rows.

1. Through a session pin or a direct connection, apply the DDL to one member cluster first, such as the least busy. Read its signatures again, and confirm that only the affected table changed.

1. Apply the DDL to the other member clusters, one at a time for a group in use. Meanwhile, at the routing endpoint, run a one-row routed read of the changed table on each. If one slows down or fails, stop.

1. For an expand, when every member cluster matches, apply the definitions at the routing endpoint: mappings, routing functions, then scaleout tables (parents, then children that use `USING ROUTING FUNCTION OF`). The client stops at the first error. Before a rerun, read the current rows and run only what's missing.

1. In your pipeline, deploy the application code that uses the change, and refresh schema caches.

The statements for steps 2 and 5 are as follows.

Step 2, remove the definitions of a contract:

------
#### [ Aurora MySQL ]

```sql
DROP SCALEOUT TABLE {{ROUTER_DB}}.{{TABLE}};
DELETE FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_TABLE}}');
```

------
#### [ Aurora PostgreSQL ]

```sql
DROP SCALEOUT TABLE {{SCALEOUT_TABLE}};
DELETE FROM dbclustergroup_sys.data_mappings
 WHERE (router_db_name, router_schema_name, router_table_name) = ('{{ROUTER_DB}}', '{{ROUTER_SCHEMA}}', '{{ROUTER_TABLE}}');
```

------

Step 5, apply the definitions of an expand from a script. On Aurora PostgreSQL, `psql` runs in autocommit mode by default, which scaleout table and routing function statements need. With autocommit off, they fail with SQLSTATE `25001`.

------
#### [ Aurora MySQL ]

```bash
mysql --defaults-extra-file={{OPTION_FILE}} -h {{ROUTING_ENDPOINT}} -P 3306 --ssl-mode=REQUIRED \
  < {{MAPPING_SCRIPT}}
```

------
#### [ Aurora PostgreSQL ]

```bash
psql "host={{ROUTING_ENDPOINT}} port=5432 user={{ROUTER_USER}} dbname=postgres_dbclustergroup sslmode=require" \
    -v ON_ERROR_STOP=1 \
    -f {{MAPPING_SCRIPT}}
```

------

The rollout is complete when the signatures match everywhere and a routed statement that uses the new schema succeeds. If the DDL fails on one member cluster, make them match before you continue. For Aurora PostgreSQL, DDL is transactional on each member cluster, so a failed DDL statement leaves that member cluster unchanged. The exception is `CREATE INDEX CONCURRENTLY` or `REINDEX CONCURRENTLY`, which can leave an invalid index that you drop before you retry. See [Troubleshooting data moves and schema changes](databaseclustergroups-ts-operations.md). To rename a mapped table, see [Renaming an object and keeping its mappings](databaseclustergroups-changing-mappings.md#databaseclustergroups-renaming-an-object-and-keeping-its-mappings).

## Changing scaleout tables
<a name="databaseclustergroups-schema-changes-scaleout-ddl"></a>

At the routing endpoint, `CREATE`, `ALTER`, and `DROP SCALEOUT TABLE` and the routing function statements change only these definitions. You change member tables with standard DDL on each member cluster. Because the routing layer doesn't check that member tables match, apply identical DDL to each, check for drift after each change, and do the following:
+ Keep a copy of each scaleout table and routing function definition, or read it back. On Aurora MySQL, use `SHOW CREATE SCALEOUT TABLE` and `SHOW CREATE SCALEOUT ROUTING FUNCTION`. On Aurora PostgreSQL, use `SELECT aurora_get_scaleout_tabledef('{{SCALEOUT_TABLE}}');` and `SELECT aurora_get_scaleout_routing_functiondef('{{ROUTING_FUNCTION}}');`.
+ Before any member table change, read the key column. On Aurora MySQL, use `SHOW CREATE SCALEOUT TABLE`; on Aurora PostgreSQL, use `aurora_get_scaleout_tabledef`. The routing layer doesn't detect a member cluster change that alters, renames, or drops the key column, and keyed reads on that member cluster then fail. To change the key column, see [Changing a routing function](databaseclustergroups-changing-routing-function.md).
+ To rename a scaleout table, run `ALTER SCALEOUT TABLE {{old_name}} RENAME TO {{new_name}}` at the routing endpoint. The new name must not be in use in the group. On Aurora PostgreSQL, one statement can rename several tables, the rename changes only the routing metadata, and the member tables keep their names. On Aurora PostgreSQL, a name that another scaleout table already holds fails with SQLSTATE `42710`.

## Keeping member clusters consistent
<a name="databaseclustergroups-schema-changes-consistency"></a>

Member tables of one scaleout table can have different schemas until you finish the last member cluster. Each member cluster applies its change on its own, and the routing layer doesn't compare them. Make every intermediate state valid for both old and new application code. The following table shows what a routed statement returns in common mixed states.


| During the rollout | A routed statement returns | 
| --- | --- | 
| A table created on a member cluster, before its mapping exists | An unknown-table error | 
| A column added on some member clusters only | An unknown-column error for statements that name the column, on the member clusters without it | 
| A column dropped from one member table of a scaleout table | An unknown-column error for that member cluster's keys only | 
| A column's collation changed on one member cluster | Results that differ by member cluster, with no error | 

Add a nullable column first, and drop an old column in a later release, after the application stops using it. If no order keeps every step valid, split the change across two releases. Keep privileges and parameter groups the same on every member cluster, as well as definers on Aurora MySQL or owners on Aurora PostgreSQL (see [Parameter groups for Amazon Aurora](USER_WorkingWithParamGroups.md)). A move blocks DDL on the objects that it carries until the job ends. To compare member clusters, see [Auditing member cluster configuration](databaseclustergroups-auditing.md#databaseclustergroups-auditing-member-cluster-consistency).

On Aurora MySQL, the unknown-table error is `1146` and the unknown-column error is `1054`. For DDL that creates functions or triggers, also keep `log_bin_trust_function_creators` the same on every member cluster. On Aurora PostgreSQL, the routing layer returns the unknown-table error itself, with SQLSTATE `42P01`, `relation "<schema>.<table>" does not exist`, and the member cluster returns the unknown-column error, with SQLSTATE `42703`.

## Using schema-change tools
<a name="databaseclustergroups-schema-changes-tools"></a>

Use the same schema-change tools that you use on a standalone Aurora cluster. Run them over a direct connection to each member cluster's writer endpoint, one run per member cluster, not through query routing. On Aurora MySQL, you can also run them through a session pin. Give each tool its own account on each member cluster, or a role on Aurora PostgreSQL. Run one pipeline per group at a time, because a tool's lock covers only its own member cluster. Check for drift before and after every release. Keep the tools' shadow tables out of data mappings and routed reads.

On Aurora MySQL, query routing doesn't support trigger-based tools such as pt-online-schema-change or binary-log-based tools such as gh-ost. Run them on each member cluster.

On Aurora MySQL, the routing layer doesn't implement the advisory lock functions, such as `GET_LOCK`. On Aurora PostgreSQL, a table-less `SELECT` of an advisory lock function, such as `pg_advisory_lock()`, fails at the routing endpoint with SQLSTATE `0A000`, because the statement resolves to no member cluster. A tool that takes an advisory lock to coordinate concurrent deploys, such as Flyway, must apply its changes over a direct connection. On Aurora MySQL, it can also use a session pin. That lock then covers only the member cluster that the tool reaches. For each tool's requirements, see the tool's own documentation.

A migration tool can apply data migrations in the same run as schema changes. Run the schema changes on each member cluster. Insert a data migration's rows into a scaleout table one time, through the routing endpoint. Keep the rows of each `INSERT` in one collocation, and keep each transaction on one member cluster. The simplest way is one row in each transaction. Then mark that data migration as applied on each member cluster without running it there. On Aurora PostgreSQL, a direct connection or a pinned session writes each row to the member cluster that it reaches, whatever the row's routing key, so don't run such a data migration on each member cluster. For example, with Django, mark it as applied with `migrate --fake`.

## Deploying mapping and routing changes from a pipeline
<a name="databaseclustergroups-schema-changes-pipeline"></a>

No API restores these definitions on their own, so keep their desired state in source control, one object per statement. In the pipeline that runs the member DDL, add a stage that does the following:

1. Exports the definitions at the routing endpoint and compares them with source control.

1. Applies the member DDL and passes the drift check.

1. Applies the scripts at the routing endpoint with a command-line client in autocommit mode, and stops at the first error.

1. Exports the definitions again and compares them.

Require human approval of these scripts, because a wrong mapping doesn't fail but sends reads and writes to another member cluster.

## Related pages
<a name="databaseclustergroups-schema-changes-related"></a>

For related tasks and concepts, see the following pages:
+ [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning)
+ [Auditing access and member cluster configuration](databaseclustergroups-auditing.md)
+ [Changing data mappings](databaseclustergroups-changing-mappings.md)
+ [Changing a routing function](databaseclustergroups-changing-routing-function.md)