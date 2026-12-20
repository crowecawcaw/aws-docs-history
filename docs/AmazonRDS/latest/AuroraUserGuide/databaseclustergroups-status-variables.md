

# Status variables and statistics views

**Aurora MySQL:** In a database cluster group for Aurora, each member cluster keeps its own status counters, as a standalone Aurora DB cluster does. Read status counters on each member cluster, through a direct connection or a pinned session, and combine the results in your client. A session pinned to a member cluster passes status reads through, and the member cluster answers with its own counters.

**Aurora PostgreSQL:** In a database cluster group for Aurora, each member cluster keeps its own cumulative statistics, as a standalone Aurora PostgreSQL DB cluster does. Read the statistics views on each member cluster, through a direct connection or a pinned session, and combine the results in your client. A session pinned to a member cluster sends statistics reads to that member cluster, which answers with its own statistics.

A member cluster's counters (Aurora MySQL) or statistics (Aurora PostgreSQL) include the sessions and statements that reach it through the routing layer, and its direct connections. For how to compare member clusters, see [Monitoring member clusters side by side](databaseclustergroups-monitoring.md#databaseclustergroups-monitoring-member-clusters-side-by-side). To connect to a member cluster, see [Connecting to a member cluster directly](databaseclustergroups-connecting.md#databaseclustergroups-connecting-direct).

## Status and statistics reads
<a name="databaseclustergroups-status-variables-where"></a>

**Aurora MySQL:** The following table shows what each status read returns at the routing endpoint and on a member cluster.

**Aurora MySQL:** In a session that isn't pinned, `SHOW STATUS`, `SHOW GLOBAL STATUS`, and `SHOW SESSION STATUS` return their two columns with no rows. A monitoring agent at the routing endpoint gets no counters, so point it at each member cluster endpoint. The routing layer doesn't answer other server-wide reads in a session that isn't pinned. `SHOW ENGINE INNODB STATUS` returns an error. Run it on each member cluster, or in a session pinned to it. The following table shows what each read returns.

**Aurora PostgreSQL:** In a session that isn't pinned, the routing layer refuses reads of the cluster-wide statistics views with SQLSTATE `0A000`. The refusal is an error, not an empty result, so point a monitoring agent at each member cluster endpoint. Outside a transaction, the session stays usable after the error. The following table shows what each read returns.

------
#### [ Aurora MySQL ]


| Read | At the routing endpoint, unpinned | On a member cluster | 
| --- | --- | --- | 
| SHOW STATUS, SHOW GLOBAL STATUS, and SHOW SESSION STATUS | The column names, with no rows | The member cluster's counters, for the instance that you're connected to | 
| SHOW ENGINE INNODB STATUS | An error. Pin the session to a member cluster, or connect to the member cluster directly | The member cluster's state, for the instance that you're connected to | 
| Any of the preceding reads in a session pinned to a member cluster | Passed through to the pinned member cluster, which answers with its own counters | Not applicable | 
| LAST\_INSERT\_ID(), ROW\_COUNT(), FOUND\_ROWS() | Routed to the member cluster that served the statement they report on, so a follow-up read returns that member cluster's value | The member session's values | 

------
#### [ Aurora PostgreSQL ]


| Read | At the routing endpoint, unpinned | On a member cluster | 
| --- | --- | --- | 
| pg\_stat\_activity, pg\_stat\_database, pg\_stat\_user\_tables, and the other cluster-wide statistics views | An error with SQLSTATE 0A000. Pin the session to a member cluster, or connect to the member cluster directly | The member cluster's statistics, for the instance that you're connected to | 
| pg\_locks, pg\_stats | An error with SQLSTATE 0A000 | The member cluster's locks and planner statistics, for the instance that you're connected to | 
| Any of the preceding reads in a session pinned to a member cluster | Sent to the pinned member cluster, which answers with its own statistics | Not applicable | 
| Sessions at the routing endpoint | [router\_stat\_activity](databaseclustergroups-sysviews-router-processlist.md), whose timing and wait columns are always NULL | pg\_stat\_activity shows the backends that serve routed sessions, and direct connections. A routed session between transactions can hold no backend | 

------

**Aurora MySQL:** `SHOW STATUS` returns no rows at the routing endpoint with or without a `LIKE` or `WHERE` filter. The routing layer exposes no status counters of its own through SQL, including `Ssl_cipher` and `Ssl_version`; read the negotiated TLS version from the client.

**Reading counters and statistics on member clusters**

**Aurora MySQL:** A member cluster's counters behave as they do on a standalone Aurora MySQL DB cluster. For the counters, see [Aurora MySQL global status variables](AuroraMySQL.Reference.GlobalStatusVars.md).

**Aurora PostgreSQL:** A member cluster's statistics views behave as they do on a standalone Aurora PostgreSQL DB cluster, except for the backends that serve routed sessions. Such a backend returns to a pool between transactions and then serves other routed sessions. In `pg_stat_activity`, it shows the user of the routed session that it serves, and an internal role while it waits in the pool.

The following read runs on a member cluster, over a direct connection to one of its instances.

------
#### [ Aurora MySQL ]

```sql
SHOW GLOBAL STATUS WHERE Variable_name IN ('Threads_connected', 'Threads_running', 'Questions');
```

The following statements read the same counters through the routing endpoint, in a session pinned to member cluster `member-b`, then unpin.

```sql
SET SESSION router_cluster_pin = 'member-b';
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SET SESSION router_cluster_pin = DEFAULT;
```

------
#### [ Aurora PostgreSQL ]

```sql
SELECT pid, usename, state, wait_event_type, wait_event, now() - query_start AS runtime
  FROM pg_stat_activity
 WHERE datname = 'app_db';
```

The following statements read the database statistics of member cluster `member-b` through the routing endpoint, in a pinned session, then unpin.

```sql
SET SESSION router_cluster_pin = 'member-b/app_db';
SELECT numbackends, xact_commit, xact_rollback FROM pg_stat_database WHERE datname = 'app_db';
SET SESSION router_cluster_pin = DEFAULT;
```

------