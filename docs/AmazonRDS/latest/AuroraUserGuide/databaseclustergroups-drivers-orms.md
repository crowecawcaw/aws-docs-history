

# Drivers, ORMs, and tools

**Note**  
We recommend that you use the latest version of each driver, ORM, and tool.

------
#### [ Aurora MySQL ]

In a database cluster group for Aurora with routing enabled, applications connect to the routing endpoint with standard MySQL drivers, connection pools, object-relational mappers (ORMs), and tools. The following tables give a suggested version for each one. They also list any settings that each one needs in addition to the character set, collation, and TLS settings. For instructions on connecting, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md).

The *Suggested additional settings* column lists the settings that each driver, ORM, or tool needs. These settings are in addition to the character set, collation, and TLS settings that every connection requires. For information about those settings, see [Supported character sets, encodings, and collations](databaseclustergroups-character-sets.md#databaseclustergroups-character-sets-supported) and [TLS on the routing endpoint](databaseclustergroups-tls.md#databaseclustergroups-requiring-tls-on-the-routing-endpoint). A dash (–) means that, other than the character set, collation, and TLS settings, you can use the default settings.

------
#### [ Aurora PostgreSQL ]

In a database cluster group for Aurora with routing enabled, applications connect to the routing endpoint with standard drivers, connection pools, object-relational mappers (ORMs), and tools for Aurora PostgreSQL. The following tables give a suggested version for each one. They also list any settings that each one needs in addition to the client encoding and TLS settings. For instructions on connecting, see [Connecting to the routing endpoint](databaseclustergroups-connecting.md).

At preview, we recommend that you keep each database whole on one member cluster, with a database-level data mapping. For the limitations in a database with schema-level or table-level mappings, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

The *Suggested additional settings* column lists the settings that each driver, connection pool, or tool needs. These settings are in addition to the settings that every connection requires: the `UTF8` client encoding and TLS, for example `sslmode=require`. For information about those settings, see [Character sets and collations](databaseclustergroups-character-sets.md) and [TLS on the routing endpoint](databaseclustergroups-tls.md#databaseclustergroups-requiring-tls-on-the-routing-endpoint). A dash (–) means that, other than the client encoding and TLS settings, you can use the default settings.

Each ORM and tool section has a table of the tool's main tasks through the routing endpoint. *Supported* means that the task works through the routing endpoint. *Limited at preview* means that the task works through the routing endpoint at preview, with the limitations in the notes. *Not available at preview* means that the task doesn't work through the routing endpoint at preview. *Limited at preview* and *Not available at preview* describe the preview only. *Not supported in query routing* means that, in a routed session, the routing layer refuses the task and runs nothing. Run such a task on a direct connection or in a pinned session, on each member cluster that holds the object.

------

These settings apply when you connect and run queries. Some features of a driver, ORM, or tool behave differently through the routing endpoint. For information about how the routing endpoint handles statements, see [Statement compatibility](databaseclustergroups-compatibility.md). For information about the features and limits of the routing endpoint, see [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md).

## Drivers and connection pools
<a name="databaseclustergroups-compatibility-drivers"></a>

------
#### [ Aurora MySQL ]

The following table lists drivers and connection pools.


| Language, runtime, or API | Driver or connection pool | Suggested version | Suggested additional settings | 
| --- | --- | --- | --- | 
| Java | MySQL Connector/J | 26.10.0 or later | – | 
| Java | MariaDB Connector/J | 3.5.3 or later | – | 
| Java | HikariCP | 7.1.0 or later | – | 
| Python | PyMySQL | 1.2.3 or later | – | 
| Python | mysqlclient | 2.3.0 or later | – | 
| Python | MySQL Connector/Python (mysql-connector-python) | 26.10.0 or later |  + Cursor: `cursor(prepared=False)`  | 
| Node.js | mysql2 | 3.24.6 or later | – | 
| Go | go-sql-driver/mysql | 1.10.1 or later | – | 
| Ruby | mysql2 | 0.5.7 or later | – | 
| PHP | PDO\_MYSQL | PHP 8.5 or later | – | 
| PHP | mysqli | PHP 8.5 or later | – | 
| .NET | MySqlConnector | 2.6.2 or later | – | 
| Open Database Connectivity (ODBC) | MySQL Connector/ODBC | 26.10 or later |  + Driver: the Connector/ODBC Unicode driver  | 

------
#### [ Aurora PostgreSQL ]

The routing endpoint refuses a sign-in without TLS. Turn on TLS in the settings of the following clients, which turn it off by default: node-postgres and the ORMs on it (Knex, Kysely, MikroORM, TypeORM, Prisma, and Drizzle), postgres.js, Postgrex, and R2DBC.

The following table lists drivers and connection pools.


| Language, runtime, or API | Driver or connection pool | Suggested version | Suggested additional settings | 
| --- | --- | --- | --- | 
| Java | pgJDBC (org.postgresql) | 42.7.14 |  + Channel binding: keep `channelBinding` at its default, `prefer`. With `channelBinding=require`, sign-in fails.<br />+ Query mode: keep the default mode for application work. Use `preferQueryMode=simple` only on a separate connection for session pins, `pg_cancel_backend`, and `pg_terminate_backend`. In simple mode, pgJDBC puts each bound value in parentheses, so a jOOQ query with `limit()` fails with SQLSTATE `42601`.<br />+ Version: use 42.7.14 in a database with schema-level or table-level mappings. With 42.7.15, `ResultSetMetaData` calls fail with SQLSTATE `42601`, and `getColumns`, `getPrimaryKeys`, `getImportedKeys`, and `getIndexInfo` fail with SQLSTATE `0A000`.  | 
| Python | psycopg 3 | 3.1.18 or later |  + Session settings and pins: run `SET` and `RESET` of `search_path`, `client_encoding`, `DateStyle`, `TimeZone`, `IntervalStyle`, `standard_conforming_strings`, and `extra_float_digits`, `RESET ALL`, and `SET router_cluster_pin` with `autocommit=True`. With autocommit off, psycopg 3 opens a transaction before the first statement. The routing layer refuses these statements in a transaction block with SQLSTATE `25001`. The routing layer refuses a change of `extra_float_digits` only when the change alters the text form of float values. With autocommit off, a `SET` or `RESET` that the routing layer can't check, such as `SET work_mem`, makes the `COMMIT` fail with SQLSTATE `0A000` if no routed statement ran in the transaction. `SET LOCAL search_path` works in a transaction.<br />+ Server-side cursors: in query routing mode, use client-side cursors. A named cursor, such as one from `conn.cursor(name=...)`, fails with SQLSTATE `34000`, `portal "{{name}}" does not exist`. In a database with a database-level mapping, named cursors work.  | 
| Node.js | node-postgres (pg) | 8.23.1 or later | – | 
| Ruby | ruby-pg (the pg gem) | 1.5.4 or later | – | 
| C | libpq | – | – | 
| Java | HikariCP | – |  + Refused statements: when the routing layer refuses a statement with SQLSTATE `0A000`, HikariCP treats the error as a broken connection and closes the connection. The next statement on that connection fails with `Connection is closed`<br />+ Eviction: borrow a new connection after such a refusal. Or set `exceptionOverrideClassName` to a class that implements `com.zaxxer.hikari.SQLExceptionOverride` and returns `Override.DO_NOT_EVICT` for SQLSTATE `0A000`<br />+ Other pools: check how your pool treats SQLSTATE `0A000`. Each pool keeps its own list of fatal SQLSTATEs. Apache DBCP2, for example, doesn't treat `0A000` as fatal  | 
| Go | pgx | 5.11.0 or later |  + Query mode: use the exec or simple protocol mode  | 
| .NET | Npgsql and Entity Framework Core | Npgsql 10.0.3 or later |  + Connection pooling: set `No Reset On Close=true` if your application prepares statements, or turn pooling off with `Pooling=false`. The routing layer refuses the reset that Npgsql sends after a prepared statement. So without one of these settings, the next use of a pooled connection that prepared a statement fails with SQLSTATE `0A000`<br />+ Session state: with `No Reset On Close=true`, session state carries over from one use of a pooled connection to the next  | 

------

## AWS drivers and wrappers
<a name="databaseclustergroups-compatibility-aws-drivers"></a>

------
#### [ Aurora MySQL ]

The following table lists AWS drivers and wrappers.


| Language, runtime, or API | Driver or wrapper | Suggested version | Suggested additional settings | 
| --- | --- | --- | --- | 
| Java | AWS JDBC Driver | 4.7.0 or later |  + Driver: MySQL Connector/J  | 
| Python | AWS Python Driver | 3.1.0 or later |  + Driver: MySQL Connector/Python<br />+ Cursor: `cursor(prepared=False)`  | 
| Node.js | AWS Advanced NodeJS Wrapper | 3.0.1 or later |  + Driver: `mysql2`<br />+ Plugins: `plugins: 'initialConnection,auroraConnectionTracker,failover2'`  | 
| Go | AWS Advanced Go Wrapper | 2.1.1 or later |  + Driver: `go-sql-driver/mysql`, through the `mysql-driver` module 1.2.1 or later  | 
| Ruby | AWS Advanced Ruby Driver Wrapper | 1.1.0 or later |  + Driver: `mysql2`  | 
| .NET | AWS Advanced .NET Data Provider Wrapper | 3.0.0 or later |  + Driver: MySqlConnector  | 

------
#### [ Aurora PostgreSQL ]

With the AWS JDBC Driver, set `wrapperDialect=pg` and turn off its failover plugin. You can also connect with pgJDBC. For the wrapper's limitations at preview, see [AWS JDBC Driver](#databaseclustergroups-preview-limitations-jdbc-wrapper). A wrapper connects through the community driver that it wraps, so use the settings for that driver in [Drivers and connection pools](#databaseclustergroups-compatibility-drivers).

------

## ORMs
<a name="databaseclustergroups-compatibility-orms"></a>

------
#### [ Aurora MySQL ]

The following table lists ORMs.


| Language or runtime | ORM | Suggested version | Suggested additional settings | 
| --- | --- | --- | --- | 
| Java | Hibernate | 7.4.17 or later | – | 
| Java | jOOQ | 3.21.10 or later | – | 
| Java | MyBatis | 3.6.0 or later | – | 
| Java | Spring Data JPA | 4.2.0 or later | – | 
| Kotlin | Exposed | 1.6.1 or later |  + Autocommit: keep the default (off) inside `transaction {}`  | 
| Python | SQLAlchemy | 2.1.9 or later | – | 
| Python | Django | 6.1.3 or later |  + Driver: `ENGINE: django.db.backends.mysql` with `mysqlclient`  | 
| Python | Peewee | 4.5.3 or later |  + Driver: PyMySQL  | 
| Python | SQLModel | 0.0.50 or later | – | 
| Python | Tortoise ORM | 1.1.9 or later |  + Driver: `tortoise-orm[asyncmy]` package, `engine: 'tortoise.backends.mysql'`  | 
| Node.js | TypeORM | 1.1.3 or later |  + Driver: `type: 'mysql'`  | 
| Node.js | Prisma | 7.10.1 or later |  + Adapter: `@prisma/adapter-mariadb`  | 
| Node.js | Drizzle ORM | 0.45.4 or later |  + Adapter: `drizzle-orm/mysql2`  | 
| Node.js | MikroORM | 7.2.11 or later |  + Driver: `@mikro-orm/mysql`  | 
| Go | GORM | 1.31.2 or later | – | 
| Go | Ent | 0.14.6 or later | – | 
| Ruby | Active Record | Rails 8.1.4 or later |  + Adapter: `adapter: 'mysql2'`  | 
| Ruby | Sequel | 5.110.0 or later |  + Adapter: `adapter: 'mysql2'`  | 
| PHP | Eloquent | Laravel 13.40 or later |  + Driver: `driver => 'mysql'`  | 
| PHP | Doctrine ORM | 3.8.0 or later |  + Driver: `driver => 'pdo_mysql'`  | 
| .NET | Dapper | 2.1.100 or later | – | 

------
#### [ Aurora PostgreSQL ]

An ORM connects through its driver, so use the settings for that driver in the preceding table. The routing layer refuses ordinary DDL in query routing, with SQLSTATE `0A000`. Run schema migrations on a direct connection to each member cluster. Use a pinned session only for objects that live on that one member cluster. For schema changes, see [Rolling out schema changes](databaseclustergroups-schema-changes.md).

The following table lists ORMs. Each name links to a section with the ORM's main tasks through the routing endpoint.


| Language or runtime | ORM | Suggested version | Suggested additional settings | 
| --- | --- | --- | --- | 
| Java | [Hibernate ORM](#databaseclustergroups-compatibility-orms-hibernate) | 7.4.12.Final or later |  + Driver: pgJDBC (`org.postgresql`)<br />+ Connection pool: for HikariCP, use the settings in the HikariCP row of [Drivers and connection pools](#databaseclustergroups-compatibility-drivers)<br />+ Query mode: the pgJDBC default, `preferQueryMode=extended`  | 
| Python | [SQLAlchemy](#databaseclustergroups-compatibility-orms-sqlalchemy) | 2.0.41 or later |  + Driver: psycopg 3<br />+ Engine, when the database has the `hstore` extension: `create_engine(url, use_native_hstore=False)`  | 
| Python | [Django](#databaseclustergroups-compatibility-orms-django) | 5.2.10 or later |  + Driver: `ENGINE: django.db.backends.postgresql` with psycopg 3  | 
| Node.js | [Prisma ORM](#databaseclustergroups-compatibility-orms-prisma) | 7.10.1 or later |  + Adapter: `@prisma/adapter-pg`  | 
| Node.js | [TypeORM](#databaseclustergroups-compatibility-orms-typeorm) | 1.1.2 or later |  + Driver: `type: 'postgres'` with node-postgres (`pg`)  | 
| Node.js | [Sequelize](#databaseclustergroups-compatibility-orms-sequelize) | 6.37.8 or later |  + Driver: node-postgres (`pg`)<br />+ Time zone, on Aurora PostgreSQL version 19.0: `timezone: 'UTC'`. With the default, `'+00:00'`, a connection to a new database can fail with SQLSTATE `XX000`, for example `invalid string enlargement request size: -35`. This happens in a database with a database-level mapping, and on a direct connection to the member cluster.  | 
| Node.js | [Drizzle ORM](#databaseclustergroups-compatibility-orms-drizzle) | 0.45.4 or later |  + Driver: node-postgres (`pg`)  | 
| Go | [GORM](#databaseclustergroups-compatibility-orms-gorm) | 1.31.2 or later |  + Driver: pgx  | 
| Ruby | [Active Record](#databaseclustergroups-compatibility-orms-active-record) | Rails 7.2.3 or later |  + Driver: the `pg` gem (ruby-pg)  | 
| .NET | [Entity Framework Core](#databaseclustergroups-compatibility-orms-ef-core) | 10.0.14 or later |  + Driver: Npgsql, through the `Npgsql.EntityFrameworkCore.PostgreSQL` provider<br />+ Connection pooling, if your application prepares statements: `No Reset On Close=true`, or `Pooling=false`. Without one of these settings, the next use of a pooled connection that prepared a statement fails with SQLSTATE `0A000`. With `No Reset On Close=true`, session state carries over from one use of a pooled connection to the next.  | 

------

### Hibernate ORM for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-hibernate"></a>

Suggested version: Hibernate ORM 7.4.12.Final or later, with pgJDBC 42.7.14.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Schema validation: hibernate.hbm2ddl.auto=validate | Not available at preview | Run it on a direct connection to each member cluster. See [ORMs and frameworks](#databaseclustergroups-preview-limitations-orms). | 
| Schema generation: hibernate.hbm2ddl.auto=create, create-drop, and update | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

For limitations at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### SQLAlchemy for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-sqlalchemy"></a>

Suggested version: SQLAlchemy 2.0.41 or later, with psycopg 3.1.18 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Sequence.next\_value() | Not supported in query routing | Use an identity or serial column, or for a scaleout table, keys that your application generates. | 
| Column reflection: get\_columns(), Table(..., autoload\_with=engine), and MetaData.reflect() | Not available at preview | Reflect columns on a direct connection to each member cluster. See [ORMs and frameworks](#databaseclustergroups-preview-limitations-orms). | 
| Schema changes: MetaData.create\_all() and migrations | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

At preview, SQLAlchemy has the following limitations:
+ Alembic `revision --autogenerate` fails with SQLSTATE `0A000`.

For more limitations at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### Django for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-django"></a>

Suggested version: Django 5.2.10 or later, with psycopg 3.1.18 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Schema introspection: inspectdb | Not available at preview | Run it on a direct connection to each member cluster. See [ORMs and frameworks](#databaseclustergroups-preview-limitations-orms). | 
| Schema changes: migrate | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

At preview, Django has the following limitations:
+ For a scaleout table, the routing layer refuses a `bulk_create()` of two or more objects, with SQLSTATE `0A000`. Django sends it as `INSERT ... SELECT * FROM UNNEST(...)`. With `batch_size=1`, Django sends one `INSERT` per object inside one transaction. So `batch_size=1` works only when every object's routing key is on the same member cluster. To insert objects whose keys are on more than one member cluster, call `save()` or `create()` for each object outside a transaction.

For more limitations at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### Prisma ORM for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-prisma"></a>

Suggested version: Prisma ORM 7.10.1 or later, with the `@prisma/adapter-pg` driver adapter and node-postgres (`pg`) 8.23.1 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Introspection: prisma db pull | Not available at preview | Run it on a direct connection to each member cluster. See [ORMs and frameworks](#databaseclustergroups-preview-limitations-orms). | 
| Schema changes: prisma migrate and prisma db push | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

At preview, Prisma ORM has the following limitations:
+ Prisma merges `findUnique()` calls made at the same time into one statement. When their keys are on two member clusters, the routing layer refuses it, and every call in the batch fails. Await such lookups one at a time.

For more limitations at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### TypeORM for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-typeorm"></a>

Suggested version: TypeORM 1.1.2 or later, with node-postgres (`pg`) 8.23.1 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Schema synchronization: synchronize | Not available at preview | See [ORMs and frameworks](#databaseclustergroups-preview-limitations-orms). | 
| Migrations | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

For limitations at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### Sequelize for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-sequelize"></a>

Suggested version: Sequelize 6.37.8 or later, with node-postgres (`pg`) 8.23.1 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Schema changes: sequelize.sync() and migrations | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

For the limitations that apply to all ORMs at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### Drizzle ORM for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-drizzle"></a>

Suggested version: drizzle-orm 0.45.4 or later, with node-postgres (`pg`) 8.23.1 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| drizzle-kit introspect | Not available at preview | Run it on a direct connection to each member cluster. See the following list. | 
| Schema changes: migrate() and drizzle-kit push | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

At preview, Drizzle ORM has the following limitations:
+ `drizzle-kit introspect` fails with SQLSTATE `0A000`. Run it on a direct connection to each member cluster.
+ With scaleout tables, a query that you build with `db.$with()` fails with SQLSTATE `0A000`, even when it gives the routing key. Write the query without `WITH`.

For more limitations at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### GORM for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-gorm"></a>

Suggested version: GORM 1.31.2 or later, with pgx 5.11.0 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Schema changes: AutoMigrate() and migrations | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

For the limitations that apply to all ORMs at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### Active Record for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-active-record"></a>

Suggested version: Rails 7.2.3 or later, with the `pg` gem (ruby-pg) 1.5.4 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Schema reflection: connection.indexes | Not available at preview | See [ORMs and frameworks](#databaseclustergroups-preview-limitations-orms). | 
| Schema changes: rails db:migrate | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

At preview, Active Record has the following limitations:
+ At startup, use each model once outside a transaction, for example call `Model.primary_key` for each model. Otherwise, when a model is first used inside a `transaction` block, its first statement fails with SQLSTATE `0A000`.
+ `upsert_all` can fail with SQLSTATE `0A000` on its read of the table's indexes. Use single-row `create!` or `save` instead.

For more limitations at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

### Entity Framework Core for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-orms-ef-core"></a>

Suggested version: Entity Framework Core 10.0.14 or later, with Npgsql 10.0.3 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| dotnet ef dbcontext scaffold | Not available at preview | See [ORMs and frameworks](#databaseclustergroups-preview-limitations-orms). | 
| Schema changes: migrations | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

At preview, Entity Framework Core has the following limitations:
+ Roll back the transaction when `SaveChanges()` fails. A `SaveChanges()` that writes to a second member cluster fails with `DbUpdateException` and SQLSTATE `0A000`. Entity Framework Core then rolls back only to its own automatic savepoint, so a transaction that you began with `BeginTransaction()` stays open. A later `Commit()` saves the writes already made on the first member cluster.

For more limitations at preview, see [Limitations at preview for Aurora PostgreSQL](#databaseclustergroups-preview-limitations).

## Clients and GUI tools
<a name="databaseclustergroups-compatibility-tools"></a>

------
#### [ Aurora MySQL ]

The following table lists clients and GUI tools.


| Type | Tool | Suggested version | Suggested additional settings | 
| --- | --- | --- | --- | 
| Command-line client | MySQL mysql client | 26.10.0 or later | – | 
| Command-line client | MySQL Shell | 26.10.0 or later |  + Protocol: `--mysql`  | 
| Command-line client | MariaDB mariadb client | 11.8.10 or later | – | 
| GUI tool | MySQL Workbench | 26.10.0 or later | – | 
| GUI tool | DBeaver Community | 26.2.5.2 or later |  + TLS: set `sslMode` on the **Driver properties** tab<br />+ **SSL** tab: keep **Use SSL** cleared  | 
| GUI tool | HeidiSQL | 12.22 or later |  + Connection: **Network type** set to MariaDB or MySQL (TCP/IP), and **Library** set to the MySQL 8.4 client library  | 

------
#### [ Aurora PostgreSQL ]

At preview, use the routing endpoint for application work. To browse and manage objects, connect pgAdmin or DBeaver to a member cluster's own endpoint. A direct connection reaches one member cluster, so it shows cluster names and only that member cluster's member tables. For the limitations of these tools at preview, see [Client tools](#databaseclustergroups-preview-limitations-clients).

The following table lists clients and GUI tools. Each name links to a section with the tool's main tasks through the routing endpoint.


| Type | Tool | Suggested version | Suggested additional settings | 
| --- | --- | --- | --- | 
| Command-line client | [`psql`](#databaseclustergroups-compatibility-tools-psql) | 19 or later | – | 
| GUI tool | [pgAdmin 4](#databaseclustergroups-compatibility-tools-pgadmin) | 9.18 or later | – | 

------

### `psql` for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-tools-psql"></a>

Suggested version: `psql` 19 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Command strings: psql -c | Supported | – | 
| Meta-commands: the \\d family | Limited at preview | \\dT fails. \\dt, \\d, \\di, and \\dn work. \\l works in a mapped database. See [Client tools](#databaseclustergroups-preview-limitations-clients). | 
| Schema changes | Not supported in query routing | Run it on a direct connection to each member cluster that holds the object, with cluster names. | 

For the limitations of `psql` at preview, see [Client tools](#databaseclustergroups-preview-limitations-clients).

### pgAdmin 4 for Aurora PostgreSQL
<a name="databaseclustergroups-compatibility-tools-pgadmin"></a>

Suggested version: pgAdmin 4 version 9.18 or later.


| Capability | Status | Notes | 
| --- | --- | --- | 
| Register the routing endpoint and connect | Supported | Connect with a router user. | 
| Object Explorer | Limited at preview | The tree shows schemas, tables, and columns. See [Client tools](#databaseclustergroups-preview-limitations-clients). | 
| Query Tool | Supported | – | 
| Dashboard | Not available at preview | See [Client tools](#databaseclustergroups-preview-limitations-clients). | 
| Schema change dialogs and the Grant Wizard | Not supported in query routing | Run them on a direct connection to each member cluster that holds the object, with cluster names. | 

At preview, to browse and manage objects, you can register a member cluster's own endpoint as a separate server. For the limitations of pgAdmin at preview, see [Client tools](#databaseclustergroups-preview-limitations-clients).

## Limitations at preview for Aurora PostgreSQL
<a name="databaseclustergroups-preview-limitations"></a>

At preview, we recommend that you keep each database whole on one member cluster, with a database-level data mapping. Sessions on such a database run in passthrough mode. ORMs and tools work there as they do on a direct connection to the member cluster. In a database with schema-level or table-level mappings, the following limitations apply.

### ORMs and frameworks
<a name="databaseclustergroups-preview-limitations-orms"></a>

At preview, ORMs and frameworks have the following limitations:
+ Ecto can't connect to a database with schema-level or table-level mappings. Its driver, Postgrex, fails on the repeated built-in types in `pg_type`. For more information, see [the item on repeated types](#databaseclustergroups-preview-limitations-types). Connect Ecto to a database with a database-level mapping.
+ Hibernate can't insert an entity that uses a sequence ID generator, the default for `@GeneratedValue`. The routing layer refuses the `nextval()` call that Hibernate sends before the first insert, with SQLSTATE `0A000`. Give such entities an ID that your application assigns, such as a UUID.
+ Hibernate schema validation, `hibernate.hbm2ddl.auto=validate`, fails with SQLSTATE `0A000`. Run it on a direct connection to each member cluster.
+ With SQLAlchemy or SQLModel, set `use_native_hstore=False` in `create_engine()` if the database has the `hstore` extension. Without it, psycopg 3 can't connect, and psycopg2 returns `hstore` values in different forms from different member clusters.
+ SQLAlchemy column reflection, such as `get_columns()` and `Table(..., autoload_with=engine)`, fails with SQLSTATE `0A000`. Reflect on a direct connection to each member cluster.
+ With Sequel, add `.returning(:id)` to each insert. Without it, the insert fails on Sequel's lookup of the table's primary key.
+ Prisma `db pull` fails. Run it on a direct connection to each member cluster. Each run sees only that member cluster's tables.
+ TypeORM's table and column reads and Entity Framework Core scaffolding fail with SQLSTATE `0A000` when the database's tables are on more than one member cluster. Django `inspectdb` can write no models for such a database, with no error. Run these on a direct connection to each member cluster.
+ Keep mapped tables in the member cluster's `public` schema. A table-level mapping can place a table in a cluster schema that isn't on the default `search_path`, such as `public.orders` mapped to `sales.orders_v2`. Then a lookup of that table can fail to find it, with no error. For example, SQLAlchemy's `has_table()` on psycopg2 returns `False`.
+ With schema-level mappings to different member clusters, an unqualified table name resolves only in the first mapped schema of `search_path`. A table in a later schema fails with SQLSTATE `42P01`. Qualify such table names with their schema.
+ <a name="databaseclustergroups-preview-limitations-types"></a>In a database whose tables are on more than one member cluster, `pg_type` can list a type once for each member cluster. A built-in type can appear once for each member cluster, with the same OID. A type that you create with the same name on several member clusters, such as an enum, appears once for each member cluster, with a different OID each time. Drivers that load types when they connect can fail on these rows. With Npgsql, a column of such a type can be read only from one member cluster's tables. Cast such columns to `text` in SQL, or keep the database whole on one member cluster.
+ A driver's lookup of an enum, composite, or extension type fails with SQLSTATE `0A000` when the database's tables are on more than one member cluster. Examples are psycopg's `EnumInfo.fetch()` and pgvector's `register_vector()`. Cast such columns to `text` in SQL.
+ asyncpg can't read or write enum, composite, `citext`, `hstore`, or `vector` columns. This also applies to SQLAlchemy on asyncpg and to Tortoise ORM. Cast such columns to `text` in SQL.
+ Entity Framework Core can't pin a session. Run its migrations on a direct connection to each member cluster.
+ To read a setting, use `SHOW`. To change one, use `SET`. In a statement that names no table, the routing layer refuses `set_config()`, `current_schemas()`, and `quote_ident()` with SQLSTATE `0A000`. In such a statement, it also refuses `current_setting()` of any parameter other than `server_version`, `server_version_num`, and `server_encoding`. It also refuses an untyped string constant, such as `SELECT 'connected'`. For the `SHOW` rules at the routing endpoint, see [Statement compatibility](databaseclustergroups-compatibility.md).
+ If a data mapping renames a schema or table, tools show cluster names in definitions, column defaults, and index details. For the functions that return them, see [SHOW, KILL, session functions, and catalog reads](databaseclustergroups-router-answers.md#databaseclustergroups-sysviews-catalog).

### Scaleout tables
<a name="databaseclustergroups-preview-limitations-scaleout"></a>

At preview, drivers and ORMs have the following limitations with scaleout tables:
+ On a scaleout table, a lookup by a list of keys fails with SQLSTATE `0A000` when the keys are on more than one member cluster. The typed array `= ANY($1)` also fails in these cases, even when every key is on one member cluster:
  + On a `char(n)` routing key, with pgJDBC or Npgsql, and so Entity Framework Core `Contains()`.
  + On a `date`, `time`, or `timestamp` routing key, with pgJDBC, psycopg 3, or Npgsql.

  On such keys, use `IN ($1, $2)` in your own SQL, and look up one key at a time with an ORM.
+ With node-postgres, bind a `date` routing key as a string such as `'2024-01-05'`, not as a JavaScript `Date`. The routing layer refuses the `Date` form with SQLSTATE `0A000`.
+ With pgJDBC, bind a `date` routing key with `setObject()` and a `LocalDate`, not with `setDate()`. The routing layer refuses the `setDate()` form with SQLSTATE `0A000`.
+ Don't cast a routing key that you bind with its type, as in `WHERE k = ?::date`. The routing layer refuses that form with SQLSTATE `0A000` on `date`, `time`, `timestamp`, and `timestamptz` keys.
+ Insert into scaleout tables on a pgJDBC connection in the default query mode. With `preferQueryMode=simple`, pgJDBC puts each bound value in parentheses. The routing layer refuses an `INSERT` into a scaleout table whose key value is in parentheses, with SQLSTATE `0A000`. So inserts from Hibernate and Spring Boot into scaleout tables fail on such a connection.
+ For a scaleout table, `pg_class.reltuples`, the row estimate that GUI tools show as a row count, holds one member table's estimate, with no error. Read sizes and row counts on each member cluster.
+ For a scaleout table, reads of `pg_class` also list its member tables, with no error. They also list its primary key index twice. For example, `WHERE oid = 'orders'::regclass` returns 2 rows with the same OID, a member table and `orders`. Read the tables and indexes on each member cluster.

### Client tools
<a name="databaseclustergroups-preview-limitations-clients"></a>

At preview, client tools have the following limitations:
+ In a database with schema-level or table-level mappings, `psql` `\dT` fails with SQLSTATE `0A000`. So does `\df` with schema-level mappings. When table-level mappings split a schema over two or more member clusters, `\dn` lists that schema once for each member cluster. To list types and functions, connect to a member cluster's own endpoint.
+ In the reserved login database `postgres_dbclustergroup`, catalog reads fail with SQLSTATE `0A000`, `querying the catalog on database "postgres_dbclustergroup" is not supported`. So psql meta-commands such as `\l` and `\dt`, and GUI tools such as pgAdmin and DBeaver, can't browse that database. To see the routing metadata, such as which member cluster holds each schema and table, query `dbclustergroup_sys.data_mappings` with psql from a session on `postgres_dbclustergroup`. To browse a database's own objects, connect to that mapped database.
+ Pass `aurora_get_scaleout_tabledef()` the table name with no schema, such as `'orders'`. A name with its schema, such as `'public.orders'`, returns an internal error.
+ To unpin, run `SET SESSION router_cluster_pin = DEFAULT`. `RESET router_cluster_pin` and `RESET ALL` don't unpin. In a pinned session, `RESET router_cluster_pin` reaches the member cluster, which answers SQLSTATE `42704`.
+ In a database with schema-level or table-level mappings, the pgAdmin column properties dialog and dashboard fail with SQLSTATE `0A000`. The routing layer refuses the dialog's read, and the dashboard's reads of `pg_stat_activity` and `pg_stat_database`. When table-level mappings split a schema over two or more member clusters, the tree lists that schema once for each member cluster. It also lists each of the schema's type names once for each member cluster. To use the column properties dialog and the dashboard, connect pgAdmin to a database with a database-level mapping, or to a member cluster's own endpoint.
+ DBeaver isn't supported through the routing endpoint at preview. You can't connect it to a database with schema-level or table-level mappings. The connection fails with SQLSTATE `0A000`. Connect it to a database with a database-level mapping, or to a member cluster's own endpoint.

### AWS JDBC Driver
<a name="databaseclustergroups-preview-limitations-jdbc-wrapper"></a>

With the AWS JDBC Driver, set `wrapperDialect=pg`, and turn off its failover plugin. On its default settings, version 4.7.0 takes about 10 seconds to connect and keeps opening new connections to the routing endpoint. Its topology and read/write splitting features don't work through the routing endpoint. You can also connect with pgJDBC.