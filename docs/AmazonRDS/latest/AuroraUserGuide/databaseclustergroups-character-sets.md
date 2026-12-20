

# Character sets and collations

**Aurora MySQL:** When you connect to the routing endpoint of a database cluster group for Aurora MySQL, your session uses the `utf8mb4` character set. The session also uses one of the nine collations that the routing endpoint supports. If your client doesn't ask for a collation, the session uses `utf8mb4_0900_ai_ci`. That collation is the MySQL default for `utf8mb4`.

**Aurora PostgreSQL:** When you connect to the routing endpoint of a database cluster group for Aurora in query routing mode, your session uses the `UTF8` client encoding. Your data uses the encoding and the collations of each member database. On a direct connection to a member cluster, every Aurora PostgreSQL client encoding works.

## Supported character sets, encodings, and collations
<a name="databaseclustergroups-character-sets-supported"></a>

**Aurora PostgreSQL:** In query routing mode, the routing endpoint accepts `client_encoding` only as `UTF8`, under any spelling that Aurora PostgreSQL accepts, such as `UTF-8` or `UNICODE`. Any other value fails with SQLSTATE `22023`, both when you connect and when you run `SET`. A session on a database with a database-level data mapping accepts any value that its member cluster accepts. The `22023` error has the following forms:
+ **SET.** The message has three lines: `invalid value for parameter "client_encoding": "<value>"`, then `Conversion between <enc> and UTF8 is not supported.`, then `This router supports UTF8, UNICODE.` If the value isn't a known encoding name, the message has only the first line.
+ **Connect.** The error is `FATAL`, with the message `invalid value for parameter "client_encoding": "<value>"`, the detail `Conversion between <enc> and UTF8 is not supported.`, and the hint `This router supports UTF8, UNICODE.` If the value isn't a known encoding name, the error has no detail and no hint.

**Aurora PostgreSQL:** The routing endpoint has no list of its own collations. Each member cluster stores and compares your data with its own collations.

**Aurora MySQL:** The routing endpoint supports `utf8mb4` and the following collations:
+ **Aurora MySQL:** `utf8mb4_0900_ai_ci` (the default)
+ **Aurora MySQL:** `utf8mb4_0900_as_ci`
+ **Aurora MySQL:** `utf8mb4_0900_as_cs`
+ **Aurora MySQL:** `utf8mb4_0900_bin`
+ **Aurora MySQL:** `utf8mb4_bin`
+ **Aurora MySQL:** `utf8mb4_general_ci`
+ **Aurora MySQL:** `utf8mb4_ja_0900_as_cs`
+ **Aurora MySQL:** `utf8mb4_ja_0900_as_cs_ks`
+ **Aurora MySQL:** `utf8mb4_unicode_ci`

## Setting the session character set or client encoding
<a name="databaseclustergroups-character-sets-connecting"></a>

**Aurora MySQL:** The routing endpoint accepts only connections that use `utf8mb4`. Set `utf8mb4` explicitly in your client or driver. Each member cluster that your queries reach uses your session collation. The following steps set the character set and collation for a session.

**Aurora PostgreSQL:** In a terminal, `psql` sets `client_encoding` from your locale. If your locale isn't UTF-8, set `UTF8` explicitly in your client or driver, or set the environment variable `PGCLIENTENCODING=UTF8`. The following steps set and check the client encoding for a session.

**To set the character set or client encoding for a session**

1. 

------
#### [ Aurora MySQL ]

   Connect to the routing endpoint with `utf8mb4`. In the following `mysql` command, replace {{routing-endpoint}} with the routing endpoint of your database cluster group for Aurora. Replace {{router-user}} with the name of a router user.

   ```bash
   mysql -h {{routing-endpoint}} -P 3306 -u {{router-user}} -p \
     --ssl-mode=REQUIRED --default-character-set=utf8mb4
   ```

------
#### [ Aurora PostgreSQL ]

   Connect to the routing endpoint with `UTF8`. In the following `psql` command, replace {{ROUTING\_ENDPOINT}} with the routing endpoint of your database cluster group for Aurora. Replace {{ROUTER\_USER}} with the name of a router user, and {{DATABASE}} with a mapped database.

   ```bash
   psql "host={{ROUTING_ENDPOINT}} port=5432 user={{ROUTER_USER}} dbname={{DATABASE}} sslmode=require client_encoding=UTF8"
   ```

------

   **Aurora MySQL:** For more information about router users and TLS connections, see [Router users and member cluster users](databaseclustergroups-router-users.md#databaseclustergroups-managing-router-users-and-member-cluster-users) and [TLS on the routing endpoint](databaseclustergroups-tls.md#databaseclustergroups-requiring-tls-on-the-routing-endpoint).

   **Aurora PostgreSQL:** Set `client_encoding` as its own connection parameter. In query routing mode, the routing layer accepts a command-line `options` string with only `-c {{name}}={{value}}`, `-c{{name}}={{value}}`, and `--{{name}}={{value}}`.

   **Aurora PostgreSQL:** In query routing mode, the routing layer refuses any other switch with SQLSTATE `42601`. It also refuses a `client_encoding` other than `UTF8`, whether you set it as its own connection parameter or in the `options` string.

   **Aurora PostgreSQL:** A session on a database with a database-level data mapping runs in passthrough mode. It reads the `options` string the same way, and it accepts any `client_encoding` that its member cluster accepts. For more information about router users and TLS connections, see [Router users and routing layer privileges](databaseclustergroups-router-users.md) and [Connecting to the routing endpoint](databaseclustergroups-connecting.md).

1. 

------
#### [ Aurora MySQL ]

   Set the session collation. The following example sets the session collation to `utf8mb4_0900_as_cs`:

   ```sql
   SET NAMES utf8mb4 COLLATE utf8mb4_0900_as_cs;
   ```

------
#### [ Aurora PostgreSQL ]

   To set the client encoding later in the session, run the following statement:

   ```sql
   SET client_encoding = 'UTF8';
   ```

------

   **Aurora MySQL:** Run `SET NAMES` on each new connection that needs a different collation.

1. 

------
#### [ Aurora MySQL ]

   To check the session collation, run the following statement:

   ```sql
   SELECT @@collation_connection;
   ```

   The result shows the collation that you set in the previous step.

------
#### [ Aurora PostgreSQL ]

   To check the client encoding, run the following statement:

   ```sql
   SHOW client_encoding;
   ```

   The result shows `UTF8`.

------

**Aurora MySQL:** For more information about character sets, collations, and client configuration, see [Character Sets, Collations, Unicode](https://dev.mysql.com/doc/refman/8.4/en/charset.html) on the MySQL website.

**Aurora PostgreSQL:** In a pinned session, the member cluster receives `SET client_encoding` unchecked. The session can't unpin until `client_encoding` is `UTF8` again. For more information about character sets and client encodings, see [Localization](https://www.postgresql.org/docs/current/charset.html) in the PostgreSQL documentation.

## Collations and string routing keys
<a name="databaseclustergroups-character-sets-routing-keys"></a>

**Aurora MySQL:** The routing layer uses the collation of the scaleout table in the following cases:

**Aurora PostgreSQL:** The routing layer doesn't use a database collation to route string keys. It handles string routing keys in the following ways:
+ **Aurora MySQL:** When it matches string routing keys for a `COLUMN` routing function

  **Aurora PostgreSQL:** `COLUMN` and `PREFIX` compare string keys byte for byte. A `VALUES IN RANGE` over a string key fails with SQLSTATE `0A000`.
+ **Aurora MySQL:** When it matches the prefixes that it extracts for a `PREFIX` routing function
+ **Aurora MySQL:** When it hashes string routing keys with `cityhash`, `xxhash`, or `md5` in a `HASH` routing function

  **Aurora PostgreSQL:** `HASH` with `cityhash`, `xxhash`, or `md5` hashes the raw bytes of the key. The key collation doesn't affect the hash.
+ **Aurora PostgreSQL:** `HASH` with `cityhash_normalized`, `xxhash_normalized`, or `md5_normalized` removes accents, lowercases the key, and drops white space before it hashes the key, whatever the collation.

For more information about routing function syntax, see [CREATE SCALEOUT ROUTING FUNCTION](databaseclustergroups-sql-create-scaleout-routing-function.md).

**Aurora MySQL:** For the routing functions in the preceding list, `'apple'` and `'APPLE'` route the same way under the default collation, `utf8mb4_0900_ai_ci`. Under `utf8mb4_bin`, `'apple'` and `'APPLE'` might route to different member clusters. `utf8mb4_bin` also ignores trailing spaces, so `'m '` routes the same way as `'m'`.

**Aurora PostgreSQL:** With `cityhash`, `'apple'` and `'APPLE'` might route to different member clusters. With `cityhash_normalized`, they route the same way. The routing layer refuses a string key whose collation it doesn't know, for example a custom collation, or whose encoding isn't `UTF8`. Use a deterministic collation on a string key column, as described in [Scaleout tables and routing functions](databaseclustergroups-scaleout-tables.md).

**Aurora PostgreSQL:** A table that routes through the routing function of another table must have the same key collation in each key position. Otherwise the statement fails with SQLSTATE `42P21`. `COLLATE` on a routing key in a query fails with SQLSTATE `0A000`. For the syntax, see [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md).

**Note**  
**Aurora MySQL:** If you omit `DEFAULT CHARACTER SET` and `DEFAULT COLLATE` from a `CREATE SCALEOUT TABLE` statement, the scaleout table uses the `utf8mb4_0900_ai_ci` collation. The scaleout table uses this collation even if the routing key column in the member tables uses another collation. We recommend that you set `DEFAULT COLLATE` to the collation of the routing key column in the member tables. For more information about the syntax, see [CREATE SCALEOUT TABLE](databaseclustergroups-sql-create-scaleout-table.md).  
**Aurora MySQL:** If the collations differ, the routing layer and the member cluster don't compare values the same way. For example, suppose that a scaleout table uses a `COLUMN` routing function and the `utf8mb4_0900_ai_ci` collation. The routing key column in the member tables uses `utf8mb4_bin`. A query for `'APPLE'` reaches the member cluster that stores `'apple'`, but the query returns no rows.

## Listing the supported character sets (Aurora MySQL) and collations
<a name="databaseclustergroups-character-sets-listing"></a>

**Aurora MySQL:** Connect to the routing endpoint. To list the character set and collations, run `SHOW CHARACTER SET` and `SHOW COLLATION`.

**Aurora PostgreSQL:** `SHOW CHARACTER SET` and `SHOW COLLATION` aren't available on Aurora PostgreSQL. At the routing endpoint, the routing layer routes a read of `pg_collation` to the member cluster that holds each schema, so it isn't a group-wide list. To list the collations of a member cluster, connect to its cluster endpoint and run the following statement:

```sql
SELECT collname, collprovider FROM pg_collation;
```

## Matching character set, encoding, and collation settings across member clusters
<a name="databaseclustergroups-character-sets-members"></a>

Keep the following settings the same on each member cluster:
+ **Aurora MySQL:** The `character_set_server` and `collation_server` parameters. For more information about parameter groups, see [Parameter groups for Amazon Aurora](USER_WorkingWithParamGroups.md).
+ **Aurora MySQL:** The default character set and collation of each database that is on more than one member cluster.

  **Aurora PostgreSQL:** The encoding, `LC_COLLATE`, and `LC_CTYPE` of each database that is on more than one member cluster.
+ **Aurora MySQL:** The character set and collation of each string routing key column in the member tables.

  **Aurora PostgreSQL:** The collation of each string routing key column in the member tables.
+ **Aurora PostgreSQL:** The collation library versions, libc or ICU. A data movement job refuses a move when a collation that it uses differs in version on the target.

**To compare character set, encoding, and collation settings across member clusters**

1. **Aurora MySQL:** Connect to the cluster endpoint of a member cluster. To show the server, database, and column settings, run the following statements. Replace {{member-database-name}} with the name of the database on that member cluster. Replace {{routing-key-column}} with the name of a string routing key column.

   **Aurora PostgreSQL:** Connect to the cluster endpoint of a member cluster. To show the database and column settings, run the following statements. Replace {{member\_database\_name}} with the name of the database on that member cluster. Replace {{schema\_name}} with the schema of the member tables, and {{routing\_key\_column}} with the name of a string routing key column.

------
#### [ Aurora MySQL ]

   ```sql
   SELECT @@GLOBAL.character_set_server,
          @@GLOBAL.collation_server;
   
   SELECT SCHEMA_NAME,
          DEFAULT_CHARACTER_SET_NAME,
          DEFAULT_COLLATION_NAME
     FROM information_schema.SCHEMATA
    WHERE SCHEMA_NAME = '{{member-database-name}}';
   
   SELECT TABLE_NAME,
          COLUMN_NAME,
          CHARACTER_SET_NAME,
          COLLATION_NAME
     FROM information_schema.COLUMNS
    WHERE TABLE_SCHEMA = '{{member-database-name}}'
      AND COLUMN_NAME  = '{{routing-key-column}}';
   ```

------
#### [ Aurora PostgreSQL ]

   ```sql
   SELECT datname,
          pg_encoding_to_char(encoding) AS encoding,
          datcollate,
          datctype
     FROM pg_database
    WHERE datname = '{{member_database_name}}';
   
   SELECT table_name,
          column_name,
          collation_name
     FROM information_schema.columns
    WHERE table_schema = '{{schema_name}}'
      AND column_name  = '{{routing_key_column}}';
   ```

------

1. Repeat the previous step on each member cluster for each string routing key column. Then compare the results. To match each member table across member clusters, use the `TABLE_NAME` column (Aurora MySQL) or the `table_name` column (Aurora PostgreSQL) in the results.

1. **Aurora MySQL:** Connect to the routing endpoint. For each scaleout table with a string routing key, run `SHOW CREATE SCALEOUT TABLE {{database-name}}.{{table-name}}`. Replace {{database-name}} with the name of the database that contains the scaleout table. Replace {{table-name}} with the name of the scaleout table.

   **Aurora PostgreSQL:** Connect to the routing endpoint. For each scaleout table with a string routing key, replace {{table-name}} with the name of the scaleout table, without its schema. Then run the following statement to return the `CREATE SCALEOUT TABLE` statement of the table:

   ```sql
   SELECT aurora_get_scaleout_tabledef('{{table-name}}');
   ```

1. **Aurora MySQL:** In the output, check that `DEFAULT COLLATE` matches the `COLLATION_NAME` value of each string routing key column in the member tables. For more information, see [SHOW CREATE SCALEOUT TABLE and aurora\_get\_scaleout\_tabledef](databaseclustergroups-sql-show-create-scaleout-table.md).

   **Aurora PostgreSQL:** If the statement sets `COLLATE` for a routing key, check that it matches the `collation_name` value of the key column in each member table.

For more information about other settings to check, see [Auditing member cluster configuration](databaseclustergroups-auditing.md#databaseclustergroups-auditing-member-cluster-consistency).