

# Variables, character sets, and statements the routing layer answers

The routing layer of a database cluster group for Aurora keeps one session for each client connection. It reads a few session variables of its own, holds or sends your other settings to member cluster sessions, and answers some statements from its own state. A direct connection to a member cluster behaves like a connection to a standalone Aurora DB cluster. The topics in this section apply to sessions at the routing endpoint.

**Topics**
+ [Where the routing layer answers a variable or statement](#databaseclustergroups-sysviews-session-variables)
+ [Routing layer session variables](databaseclustergroups-router-session-variables.md)
+ [Supported system variables and session parameters](databaseclustergroups-system-variables.md)
+ [Status variables and statistics views](databaseclustergroups-status-variables.md)
+ [Statements the routing layer answers itself](databaseclustergroups-router-answers.md)
+ [Character sets and collations](databaseclustergroups-character-sets.md)

## Where the routing layer answers a variable or statement
<a name="databaseclustergroups-sysviews-session-variables"></a>

For a session at the routing endpoint, the routing layer answers some reads and settings, and a member cluster answers others. A session pinned to a member cluster sends its statements to that member cluster, so reads in a pinned session return the member cluster's answers. For more information, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).

The following table shows what answers each kind of read or setting in an unpinned session at the routing endpoint.

------
#### [ Aurora MySQL ]


| Kind | Aurora MySQL | Topic | 
| --- | --- | --- | 
| Routing layer session variables, such as router\_cluster\_pin | The routing layer. They aren't member cluster parameters | [Routing layer session variables](databaseclustergroups-router-session-variables.md) | 
| Session settings that you set with SET | The routing layer buffers them and replays them on each member session | [Supported system variables and session parameters](databaseclustergroups-system-variables.md) | 
| Table-less reads of a setting | The routing layer, from the session state that it tracks: SELECT @@{{variable}} and SHOW VARIABLES | [Supported system variables and session parameters](databaseclustergroups-system-variables.md), [Statements the routing layer answers itself](databaseclustergroups-router-answers.md) | 
| Status and statistics reads | Each member cluster. At the routing endpoint, SHOW STATUS returns no rows, and other server-wide reads return an error | [Status variables and statistics views](databaseclustergroups-status-variables.md) | 
| SHOW, KILL, and catalog reads | The routing layer, for a fixed set of statements | [Statements the routing layer answers itself](databaseclustergroups-router-answers.md) | 
| Connection character set and encoding | The utf8mb4 character set family only | [Character sets and collations](databaseclustergroups-character-sets.md) | 

------
#### [ Aurora PostgreSQL ]


| Kind | Aurora PostgreSQL | Topic | 
| --- | --- | --- | 
| Routing layer session variables, such as router\_cluster\_pin and dbclustergroup\_explain\_routing\_details | The routing layer. They aren't member cluster parameters | [Routing layer session variables](databaseclustergroups-router-session-variables.md) | 
| Session parameters that you set with SET or in the startup message | The routing layer stores them and sends them to each member cluster session that it opens. It resolves object names with its own search\_path | [Supported system variables and session parameters](databaseclustergroups-system-variables.md) | 
| Table-less reads of a setting | The routing layer answers SHOW from the session state outside a transaction, for the parameters that it tracks and the parameters that the session set. SHOW of another parameter fails with SQLSTATE 0A000. It answers current\_setting() only for server\_version, server\_version\_num, and server\_encoding | [Supported system variables and session parameters](databaseclustergroups-system-variables.md), [Statements the routing layer answers itself](databaseclustergroups-router-answers.md) | 
| Status and statistics reads | Each member cluster. At the routing endpoint, the routing layer refuses the cluster-wide statistics views, such as pg\_stat\_activity, with SQLSTATE 0A000. Use pg\_catalog.router\_stat\_activity for the sessions at the routing endpoint | [Status variables and statistics views](databaseclustergroups-status-variables.md) | 
| Catalog reads, pg\_cancel\_backend, and pg\_terminate\_backend | The routing layer, by a rule for each catalog relation, and for cancel and terminate calls sent with the simple query protocol | [Statements the routing layer answers itself](databaseclustergroups-router-answers.md) | 
| Client encoding | UTF8 only. Any other value of client\_encoding fails with SQLSTATE 22023 | [Character sets and collations](databaseclustergroups-character-sets.md) | 

------