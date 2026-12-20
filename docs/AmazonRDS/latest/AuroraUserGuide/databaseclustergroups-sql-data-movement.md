

# Data movement statements

The following statements move a collocation from one member cluster of a database cluster group for Aurora to another. Run them at the routing endpoint, in a session that isn't pinned. For more information about pinning, see [Session pinning](databaseclustergroups-sessions.md#databaseclustergroups-session-pinning).


| Statement | What it does | 
| --- | --- | 
| [EXPLAIN ALTER DBCLUSTERGROUP MOVE COLLOCATION](databaseclustergroups-sql-explain-move-collocation.md) | Checks a move before you start it. Creates no job. | 
| [ALTER DBCLUSTERGROUP MOVE COLLOCATION](databaseclustergroups-sql-move-collocation.md) | Starts a job that moves one collocation. | 
| [ALTER DBCLUSTERGROUP CUTOVER JOB](databaseclustergroups-sql-cutover-job.md) | Starts the cutover of a job in the CDC Replication phase. | 
| [ALTER DBCLUSTERGROUP CANCEL JOB](databaseclustergroups-sql-cancel-job.md) | Cancels a job before its cutover starts. | 
| [Reading move status](databaseclustergroups-sql-move-info.md) | Reads a job's status from dbclustergroup\_data\_movement.move\_info. | 