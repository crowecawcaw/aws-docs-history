

# Supported system variables and session parameters

Through the routing endpoint of a database cluster group for Aurora, a session's system variables (Aurora MySQL) or session parameters (Aurora PostgreSQL) live in two places. One is the session at the routing endpoint, and the other is a member session on each member cluster that the session reaches. When you set or read a variable or parameter at the routing endpoint, the routing layer holds it, forwards it to the member sessions, or answers the read itself. For the session variables that the routing layer reads itself, see [Routing layer session variables](databaseclustergroups-router-session-variables.md).

## Session variables and parameters the routing layer holds and forwards
<a name="databaseclustergroups-sysviews-held-forwarded"></a>

------
#### [ Aurora MySQL ]

The routing layer applies your session settings to each member session before routed statements run there. The routing layer, not a member cluster, answers a table-less read of a variable from the session state that it tracks. To confirm the value that a member cluster uses, read the variable inside a routed statement, or on the member cluster directly.

Each member cluster keeps its own parameter groups, and group membership doesn't change them. Change global values in each member cluster's parameter group, as described in [Parameter groups for Amazon Aurora](USER_WorkingWithParamGroups.md), and keep them the same across the group. Through the routing endpoint, the routing layer sets `sql_mode`, `time_zone`, `autocommit`, `transaction_isolation`, `auto_increment_increment`, character set, and the session timeouts `wait_timeout`, `interactive_timeout`, and `net_write_timeout` on every member session. Member cluster parameter group values for these settings don't apply to routed sessions. The default `sql_mode` is empty, so routed writes aren't strict: an out-of-range number is stored as the column's limit, and an over-long string is cut, each with a warning. For more information, see [Auditing member cluster configuration](databaseclustergroups-auditing.md#databaseclustergroups-auditing-member-cluster-consistency).

------
#### [ Aurora PostgreSQL ]

The routing layer applies your session settings to each member session before routed statements run there. Outside a transaction, the routing layer answers `SHOW` from the session state that it tracks. To confirm the value that a member cluster uses, call `current_setting()` inside a routed statement, or read the parameter on the member cluster directly.

Each member cluster keeps its own parameter groups, and group membership doesn't change them. Change global values in each member cluster's parameter group, as described in [Parameter groups for Amazon Aurora](USER_WorkingWithParamGroups.md), and keep them the same across the group. Unless the session sets them, the routing layer sends `DateStyle`, `TimeZone`, `default_transaction_isolation`, and `client_encoding` to every member session. Member cluster values for these four parameters don't apply to routed sessions. For more information, see [Auditing member cluster configuration](databaseclustergroups-auditing.md#databaseclustergroups-auditing-member-cluster-consistency).

------

**Routing endpoint parameters and session settings**

------
#### [ Aurora MySQL ]

The group's routing endpoint parameters, which you set with the Amazon RDS API, have one value for the whole group and no value for each user or session. They don't change member cluster parameters. On Aurora MySQL, the routing endpoint parameters `sql_mode`, `autocommit`, `time_zone`, and `transaction_isolation` set the starting value of these variables for every new session, and the routing layer applies them to each member session. A `SET` in the session overrides them. To give a session its own values, send `SET` statements after you connect, or in the connection initialization command of your connection pool. For the parameters, see [Configuring the routing endpoint](databaseclustergroups-group-lifecycle.md#databaseclustergroups-router-endpoint-config).

------
#### [ Aurora PostgreSQL ]

You set the group's routing endpoint parameters with the Amazon RDS API. They have one value for the whole group and no value for each user or session. They don't change member cluster parameters. The routing endpoint's session defaults set the starting values of `DateStyle`, `TimeZone`, and `default_transaction_isolation` for every new session. A `SET` in the session overrides them. To give a session its own values, send `SET` statements after you connect, or in the connection initialization command of your connection pool. For the parameters, see [Configuring the routing endpoint](databaseclustergroups-group-lifecycle.md#databaseclustergroups-router-endpoint-config).

------

**Aurora MySQL:** The routing layer applies your session settings to each member session, and answers some reads itself.

**Aurora PostgreSQL:** The routing layer stores your session `SET` statements and replays them on each member session before the next routed statement there. The following table shows how each kind of parameter behaves.

**Aurora MySQL:** The routing layer buffers your session `SET` statements and replays them on each member session. The routing layer answers a table-less read, such as `SELECT @@max_allowed_packet`, and `SHOW VARIABLES` from the session state that it tracks. The following table shows how each kind of variable behaves.

------
#### [ Aurora MySQL ]


| Kind | Variables | Table-less read at the routing endpoint | 
| --- | --- | --- | 
| Buffered by the routing layer and replayed on each member session | Every session variable that the session sets, such as SET NAMES with a utf8mb4 character set, autocommit, sql\_mode, time\_zone, transaction\_isolation, wait\_timeout, innodb\_lock\_wait\_timeout, and optimizer\_switch, and user variables | The session value that the routing layer tracks. SHOW SESSION VARIABLES lists it | 
| The routing layer's own value | version, version\_comment, max\_connections, lower\_case\_table\_names, performance\_schema, and the other variables listed after this table | The routing layer's value, which can differ from the member clusters' | 
| Not set by the session | Any other variable that the session doesn't set. Each member cluster's own value applies to routed statements | NULL. Read the variable inside a routed statement. | 

------
#### [ Aurora PostgreSQL ]


| Kind | Parameters | `SHOW` at the routing endpoint, outside a transaction | 
| --- | --- | --- | 
| Stored by the routing layer and replayed on each member session | Every parameter that the session sets, such as DateStyle, TimeZone, work\_mem, statement\_timeout, lock\_timeout, and custom parameters with a dotted name | The session value that the routing layer tracks | 
| Held by the routing layer | search\_path. The routing layer resolves unqualified names with it | The routing layer's value, also inside a transaction | 
| The routing layer's own value | server\_version, server\_version\_num, and server\_encoding | The routing layer's fixed value, which can differ from the member clusters' | 
| Not set by the session | Any other parameter that the session doesn't set and that the routing layer doesn't enforce. Each member cluster's own value applies to routed statements | The routing layer's default, for a parameter that the routing layer tracks. SHOW of another parameter fails with SQLSTATE 0A000. Call current\_setting() inside a routed statement to read the member cluster's value | 

------

**Aurora PostgreSQL:** Inside a transaction, after its first routed statement, `SHOW` of a parameter goes to the member cluster that runs the transaction, except `search_path` and the parameters that the routing layer always answers. Before the first routed statement, `SHOW` of a parameter that the routing layer doesn't track fails with the message `SHOW can only be used after a member cluster is bound for this transaction` (SQLSTATE `0A000`), unless the transaction or the session set it. The error aborts the transaction. `SHOW ALL` works only inside a transaction, after its first routed statement. Otherwise, it fails with the same error. Outside a transaction, after the session's first routed statement, `SHOW` can return a value converted to the parameter's base unit, without the unit, for example `5000` for a `statement_timeout` that the session set to 5 seconds.

On Aurora MySQL, a new session at the routing endpoint starts with the values in the following table. The member clusters' own values for these variables don't apply to routed statements.

**Aurora PostgreSQL:** A new session at the routing endpoint starts with the values in the following table.

------
#### [ Aurora MySQL ]


| Variable | Starting value | Set by a routing endpoint parameter | 
| --- | --- | --- | 
| autocommit | 1 | Yes | 
| transaction\_isolation | REPEATABLE-READ | Yes | 
| sql\_mode | '' (empty) | Yes | 
| time\_zone | \+00:00 | Yes | 
| auto\_increment\_increment | 1 | No | 
| sql\_auto\_is\_null | 0 | No | 
| completion\_type | NO\_CHAIN | No | 
| wait\_timeout | 28800 | No | 
| interactive\_timeout | 28800 | No | 
| net\_write\_timeout | 60 | No | 

------
#### [ Aurora PostgreSQL ]


| Parameter | Starting value | Set by a routing endpoint parameter | 
| --- | --- | --- | 
| DateStyle | ISO, MDY | Yes | 
| TimeZone | UTC | Yes | 
| default\_transaction\_isolation | read committed | Yes | 
| client\_encoding | UTF8 | No | 

------

**Aurora MySQL:** When you set the routing endpoint parameter for `autocommit`, `transaction_isolation`, `sql_mode`, or `time_zone`, a new session starts with that value instead. A change to those parameters applies to new connections. Connections that are already open keep their values. A direct connection to a member cluster uses that member cluster's values, so set the member clusters to match if routed and direct connections must agree. If your application needs other values, set them with `SET SESSION` on each connection, for example in your driver's session initialization. The routing layer replays the session timeouts that you set, such as `wait_timeout` and `net_write_timeout`, on the member sessions, and each member cluster enforces them.

**Aurora PostgreSQL:** When the routing endpoint configures other session defaults, a new session starts with those values instead. A change applies only to connections opened after it. Connections that are already open keep their values. A direct connection to a member cluster uses that member cluster's values. If routed and direct connections must agree, set the member clusters to match. The routing layer sets no timeout parameters on member sessions. It replays the timeouts that you set, such as `statement_timeout` and `idle_in_transaction_session_timeout`, and each member cluster enforces them.

**Aurora PostgreSQL:** A transaction block that runs no routed statement reaches no member cluster, and the routing layer answers its `COMMIT` itself. The routing layer keeps the session `SET` statements of such a block only if it can check all of them. Otherwise, the `COMMIT` fails with SQLSTATE `0A000`, `SET and RESET are not supported in a transaction without a prior statement executed against a cluster; run them outside an explicit transaction`, and none of the settings is kept.

On Aurora MySQL, the routing layer learns about a variable change from the member cluster's reply to a successful statement. If a statement, such as a `CALL` of a stored procedure, changes a session variable or a user variable and then fails with an error, the routing layer doesn't record that change, so a later read of the variable at the routing endpoint can return the earlier value. After such a failure, set the variables again, or reconnect.

**Aurora MySQL:** The routing layer replays every session variable that the session sets, not only the ones in the preceding tables. For example, `innodb_lock_wait_timeout`, `optimizer_switch`, `lock_wait_timeout`, and `max_execution_time` reach each member session that the session uses, and each member cluster enforces them.

On Aurora MySQL, a read of the following variables at the routing endpoint, with `@@` or `@@GLOBAL.`, returns the routing layer's own value, not a member cluster's. To read a member cluster's value, read the variable inside a routed statement, in a pinned session, or on the member cluster directly.

**Aurora PostgreSQL:** The routing layer answers the following reads itself, with fixed values. They don't follow the member clusters' engine version. To read a member cluster's version, read its `EngineVersion` from `describe-db-clusters`, or connect to it directly.
+ **Aurora MySQL:** `version` and `innodb_version` return the MySQL version part of the group's minimum engine version. For more information, see [Limitations and considerations for database cluster groups for Aurora](databaseclustergroups-limitations.md).

  **Aurora PostgreSQL:** `SELECT version()` returns the version string of the routing layer, not of a member cluster. For the value, see [Table-less SELECT statements](databaseclustergroups-router-answers.md#databaseclustergroups-sysviews-fromless-select).

  **Aurora PostgreSQL:** A `current_setting()` call of any other parameter stays in the statement, and runs on the member cluster that the statement routes to.
+ **Aurora PostgreSQL:** `SHOW server_version` and `current_setting('server_version')` return `19.0`, and `server_version_num` returns `190000`. The `server_version` that the client gets at sign-in is also `19.0`.
+ **Aurora PostgreSQL:** `SHOW server_encoding` and `current_setting('server_encoding')` return the routing layer's value.
+ **Aurora MySQL:** `max_connections` returns a fixed value of `35000`, which isn't the connection limit of your group or of a member cluster.
+ **Aurora MySQL:** `lower_case_table_names`, `performance_schema`, `read_only`, and `innodb_read_only` return `0`, whatever the member clusters' parameter groups set.
+ **Aurora MySQL:** `version_comment`, `system_time_zone`, `init_connect`, `license`, `socket`, `character_set_system`, `hostname`, and `port` return the routing layer's values.

**Aurora MySQL:** A `SELECT @@GLOBAL.{{variable}}` of `autocommit`, `sql_mode`, `time_zone`, or `transaction_isolation` returns the value that the session started with. A table-less `SELECT @@GLOBAL.{{variable}}` of a variable that is neither one of these four nor in the preceding list returns error 1235. Read such a variable on the member cluster.

The following table gives a short usage note for the variables or parameters that drivers and applications commonly set or read.

------
#### [ Aurora MySQL ]


| Variable or statement | At the routing endpoint | Usage note | 
| --- | --- | --- | 
| autocommit | Tracked by the routing layer | With autocommit = 0, the first statement starts a transaction. | 
| SET NAMES, character\_set\_\*, collation\_\* | Buffered and replayed | The utf8mb4 character set family only. See [Character sets and collations](databaseclustergroups-character-sets.md). | 
| sql\_mode | Buffered and replayed | If the session doesn't set sql\_mode, the group's sql\_mode routing endpoint parameter applies; its default is an empty value, not the member cluster's sql\_mode parameter. Set sql\_mode in the routing endpoint parameters or in each session, for example to STRICT\_TRANS\_TABLES. | 
| time\_zone | Buffered and replayed | Set time\_zone in each session or in the connection string, so routed and direct connections convert date and time values alike. | 
| SET TRANSACTION ISOLATION LEVEL | Applies to the next transaction | A transaction through the routing layer runs on one member cluster and offers every isolation level of the engine. Set the level for each transaction with SET TRANSACTION ISOLATION LEVEL before BEGIN. After BEGIN, the statement returns error 1568. | 
| max\_execution\_time | Member cluster enforces it | Set it at the start of the session, and the member cluster stops a statement that runs longer. | 
| version | Routing layer's own value | Returns the MySQL version part of the group's minimum engine version, not each member cluster's. Read each member cluster's EngineVersion from describe-db-clusters. | 
| lower\_case\_table\_names | Routing layer's own value | Returns 0. The routing layer matches router names in exact letter case and rewrites them to cluster names without changing their case. | 
| max\_allowed\_packet | Routing layer's session state | Returns 16777216, the routing layer's value, not the member clusters'. A driver that reads it at connection time gets this answer. As on MySQL, SET SESSION max\_allowed\_packet returns error 1621. | 
| router\_cluster\_pin, scaleout\_tables\_preferred\_member | Routing layer | See [Routing layer session variables](databaseclustergroups-router-session-variables.md). | 

------
#### [ Aurora PostgreSQL ]


| Parameter or statement | At the routing endpoint | Usage note | 
| --- | --- | --- | 
| search\_path | Held by the routing layer | The routing layer resolves unqualified names with it. With schema-level data mappings, the routing layer resolves an unqualified table name only in the first schema of search\_path that has a mapping. A table in a later schema fails with SQLSTATE 42P01. Qualify such table names with their schema. A session-level SET or RESET inside a transaction block fails with the message this parameter can only be set at session level (SQLSTATE 25001). SET LOCAL works. When a session pins, the routing layer translates it to the member cluster's schema names. | 
| client\_encoding | Checked by the routing layer | UTF8 only, also spelled UTF-8 or UNICODE, at sign-in and with SET. Another value fails with SQLSTATE 22023, invalid value for parameter "client\_encoding": "<value>". At sign-in, the message also lists the supported encodings. See [Character sets and collations](databaseclustergroups-character-sets.md). | 
| DateStyle, TimeZone | Checked, stored, and replayed | Set them in each session or in the connection string, so routed and direct connections format date and time values alike. | 
| default\_transaction\_isolation, SET SESSION CHARACTERISTICS AS TRANSACTION | Stored and replayed | SET SESSION CHARACTERISTICS AS TRANSACTION sets the session's default\_transaction\_isolation and the other default\_transaction\_\* parameters. Turning on DEFERRABLE fails with SQLSTATE 0A000, DEFERRABLE is not supported in routing mode. | 
| SET TRANSACTION ISOLATION LEVEL | Applies to the current transaction | A transaction through the routing layer runs on one member cluster and offers the isolation levels of the engine. Run it after BEGIN, before the first routed statement. | 
| statement\_timeout, lock\_timeout, idle\_in\_transaction\_session\_timeout | Member cluster enforces it | The routing layer doesn't check the value. It stores the SET as written and replays it before the next routed statement. | 
| server\_version | Routing layer's own value | Returns 19.0, not each member cluster's version. Read each member cluster's EngineVersion from describe-db-clusters. | 
| router\_cluster\_pin, dbclustergroup\_explain\_routing\_details | Routing layer | See [Routing layer session variables](databaseclustergroups-router-session-variables.md). | 

------

**Aurora MySQL:** When the session doesn't set `time_zone`, routed statements use `+00:00`, or the group's `time_zone` routing endpoint parameter when you set one. `SET SESSION TRANSACTION ISOLATION LEVEL` sets `transaction_isolation` for the session, and the routing layer replays it on every member session that the session reaches.

**Statements that change variables or parameters**

The following cases describe what happens when a statement changes a variable (Aurora MySQL) or a parameter (Aurora PostgreSQL).
+ **Aurora PostgreSQL:** **Startup values.** The routing layer passes each startup parameter that it doesn't manage to every member session that it opens. A value that the member cluster refuses doesn't fail the sign-in. It fails the first routed statement with the member cluster's error, and then the connection closes. To give a client its own session values, send the `SET` statements in its connection initialization command.
+ **Aurora MySQL:** **Per-user defaults.** A per-user default isn't available. To give a client its own session values, send the `SET` statements in its connection initialization command.
+ **Aurora MySQL:** **Global values.** The routing layer refuses `SET GLOBAL` of an engine variable, and assignments to `@@GLOBAL.`, `@@PERSIST.`, and `@@PERSIST_ONLY.` variables, with error 1235. `SET PERSIST` and `SET PERSIST_ONLY` return syntax error 1064. Each member cluster keeps its own parameter groups. Change global values on each member cluster, and keep them the same across the group.

  **Aurora PostgreSQL:** **Global values.** `ALTER SYSTEM` fails with SQLSTATE `0A000`, `This operation is not supported in query routing mode. Use the cluster endpoint directly or pin the session to a member cluster.` `GRANT SET ON PARAMETER` fails with SQLSTATE `0A000`, `GRANT on database objects is not supported; execute on a member cluster directly`. Change global values in each member cluster's parameter group, and keep them the same across the group.
+ **Aurora PostgreSQL:** **Session resets.** Outside a transaction, `DISCARD ALL` resets the session at the routing layer and on each member session that it holds. Inside a transaction block, it fails with SQLSTATE `25001`, `DISCARD cannot run inside a transaction block`. `RESET ALL` inside a transaction block fails with SQLSTATE `25001`.
+ **Aurora MySQL:** **`SET NAMES` with other assignments.** You can combine `SET NAMES` or `SET CHARACTER SET` with other assignments in one `SET` statement.
+ **Aurora MySQL:** **Roles.** The routing endpoint doesn't support `SET ROLE`, which returns `ERROR 1235 (42000): This statement type is not supported`, or `SET DEFAULT ROLE`, which returns syntax error 1064.

  **Aurora PostgreSQL:** **Roles.** The routing layer accepts `SET ROLE` and `SET SESSION AUTHORIZATION` and tracks them as session settings. A new session authorization also resets the role. The routing layer refuses `set_config()` of `role` or `session_authorization`. A `role` startup parameter fails at sign-in with the message `parameter "role" cannot be set at connection start` (SQLSTATE `0A000`) and the hint `Run SET ROLE after connecting.` If no member cluster has the role, `SET ROLE` returns `SET`, and every later routed statement fails with SQLSTATE `22023`, `session context application failed: role "<role>" does not exist`. `RESET ROLE` and `SET ROLE NONE` don't clear it. Run `DISCARD ALL` or reconnect. A role default that you set with `ALTER ROLE … SET` on a member cluster applies to routed statements on that member cluster only for a parameter that neither the session nor the routing layer sets. A `search_path` role default doesn't change how the routing layer resolves table names, so set `search_path` in the session.
+ **Aurora MySQL:** **Values that a member cluster rejects.** For `autocommit`, `sql_mode`, `time_zone`, the character set variables, and the other variables in the starting values table, the routing layer checks the value itself. An invalid value returns the engine's error on the `SET`. For other variables, the routing layer accepts the `SET` without sending it, and sends it to the member cluster with the next routed statement. This also applies inside a transaction until its first routed statement. If the member cluster rejects it, for example for an unknown variable name or a value of the wrong type, that statement and every later routed statement return the member cluster's error until you reset the connection (`COM_RESET_CONNECTION`) or reconnect. In a transaction that already runs on a member cluster, under `LOCK TABLES`, or in a pinned session, the routing layer sends the `SET` right away, and the error comes back on the `SET`. Check a new `SET` with a routed read, such as a `SELECT` on one of your tables, before you rely on it.

  **Aurora PostgreSQL:** **How session parameter settings are handled**
  + The routing layer checks the value of the following parameters at the `SET`, and an invalid value fails there: `DateStyle`, `TimeZone`, `client_encoding`, `IntervalStyle`, `extra_float_digits`, `bytea_output`, `backslash_quote`, `scram_iterations`, `standard_conforming_strings`, `array_nulls`, `transform_null_equals`, `escape_string_warning`, `default_transaction_isolation`, `default_transaction_read_only`, `transaction_read_only`, `default_transaction_deferrable`, and `transaction_deferrable`.
  + Outside a transaction, the routing layer accepts a `SET` of any other parameter as written. It applies the setting on each member cluster session before the next routed statement there, and the member cluster checks it at that point. If the member cluster rejects the setting, that routed statement and every later routed statement fail with the member cluster's error.
  + `RESET`, `RESET ALL`, and `SET … TO DEFAULT` work the same way. They apply with the next routed statement, and they don't clear a setting that a member cluster rejected.
  + To recover from a rejected setting, run `DISCARD ALL` or reconnect, and then apply your session settings again.
  + Inside a transaction, a rejected setting fails at the `SET` if the transaction has already run a routed statement. Otherwise, it fails the next routed statement. The error aborts the transaction, and `ROLLBACK` discards the setting. Inside a transaction block, a `SET`, `SET LOCAL`, or `RESET` of `client_encoding`, `standard_conforming_strings`, `DateStyle`, `TimeZone`, or `IntervalStyle` fails with SQLSTATE `25001`, even with a valid value. So does a `SET LOCAL` of `extra_float_digits`, and a `SET` of it that changes float output.
  + In a pinned session, an invalid setting fails at the `SET`.
+ **Aurora PostgreSQL:** **Calls to set\_config() and current\_setting().** In a statement that names no table, `set_config()` and `current_setting()` fail with SQLSTATE `0A000`. The exceptions are `set_config()` of `search_path`, `TimeZone`, or `bytea_output` with `false`, sent alone with the simple query protocol outside a transaction, and `current_setting()` of `server_version`, `server_version_num`, or `server_encoding`. Inside a routed statement, `set_config()` of another parameter works. With `is_local` set to `false`, the routing layer keeps the value for the rest of the session; with `true`, the value lasts until the transaction ends. A routed `set_config()` of `role` or `session_authorization` fails with SQLSTATE `0A000`, and of `search_path` with `0A000`, or `25001` inside a transaction block. Inside a transaction block, a routed `set_config()` of `TimeZone`, `DateStyle`, `IntervalStyle`, `client_encoding`, or `extra_float_digits` fails with `25001`, and of `transaction_read_only` with `0A000`.

**Examples**

------
#### [ Aurora MySQL ]

The following table-less read returns the routing layer's answer, not the member cluster's.

```sql
SELECT @@max_allowed_packet;
```

------
#### [ Aurora PostgreSQL ]

The following read returns the routing layer's answer, not the member cluster's.

```sql
SHOW search_path;
```

------

The routing layer routes the following read to the member cluster that holds `app.orders`, so the member cluster evaluates the variable or parameter.

------
#### [ Aurora MySQL ]

```sql
SELECT @@sql_mode, id FROM app.orders WHERE id = 1;
```

The following statements set the time zone for the session, and the isolation level for the next transaction.

```sql
SET time_zone = '+00:00';
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT current_setting('work_mem'), id FROM app.orders WHERE id = 1;
```

The following statements set the time zone and the default isolation level for the session.

```sql
SET TimeZone = 'UTC';
SET default_transaction_isolation = 'repeatable read';
```

------