

# Troubleshooting data moves and schema changes

Operations on a database cluster group for Aurora change several member clusters, so a problem can leave the group mixed. Read the state first, and then decide whether to finish the operation, undo it, or wait.

## A data movement job is stuck or failed
<a name="databaseclustergroups-a-move-is-stuck-or-failed"></a>

**Symptom.** A data movement job stays in one phase, ends in `Error`, or is refused when you start it, or a read or write fails during its cutover.

**Check.** At the routing endpoint, read the job's `status`, `phase`, `errors`, `warnings`, `progress_details`, and `cleanup_status`. For more information, see [move\_info](databaseclustergroups-sysviews-move-info.md) and [Reading move status](databaseclustergroups-running-a-move.md#databaseclustergroups-move-monitoring). For Aurora PostgreSQL, `errors` holds the precheck findings, and the cause of a later failure is in the data movement log. See [Data movement log for Aurora PostgreSQL](databaseclustergroups-logging.md#databaseclustergroups-logging-data-movement-postgresql). In the AWS CLI or the console, check that both member clusters are `available`, with no pending modification and no capacity change applying. The cutover needs both member clusters. Compare `updated_at` across reads to see whether the job still progresses. For Aurora MySQL, if `warnings` reads `CdcConfiguration`, the job is turning on binary logging on the source, and a long-running transaction on the source can delay the start. On the source writer (direct), read the oldest transactions in `information_schema.innodb_trx`. For Aurora PostgreSQL, in the `Precheck` phase the job creates a replication slot on the source and waits for each open transaction on the source that has written data, in any database, including prepared transactions. If it waits 1 hour for one transaction, the job fails. Commit or roll back long-running write transactions before you start a move.

```sql
-- Runs at: routing endpoint. One equality only; no ORDER BY.
SELECT * FROM dbclustergroup_data_movement.move_info WHERE job_id = '{{JOB_ID}}';
```

**Cause and fix.** Find what you see in the following table.


| You see | Cause | Fix | 
| --- | --- | --- | 
| The precheck or the job fails for a foreign key | For Aurora MySQL, a moving table has a foreign key, into or out of the move. A move with such a table is refused | Drop the constraint before the move. For the steps, see the foreign key row in the following table | 
| A move of a collocation is refused | Another data movement job is running. The group runs one data movement job at a time | Start the next move after the running job ends and cleanup\_status reads Complete | 
| The job stays in Cdc | It waits for you (MANUAL\_CUTOVER = 1), or change capture hasn't caught up | Run CUTOVER JOB when the lag in progress\_details is below your bound. A job that you started with MANUAL\_CUTOVER = 1 stays in this phase until you run it. A job that cuts over automatically starts the cutover itself when replication lag is at or below 1 second | 
| A read or write fails during the cutover with error 63927 | During the cutover, the job refuses reads and writes to the moving objects. The cutover also ends every transaction that is open on them | Retry the statement. If the cutover ended your transaction, reconnect if needed and run the whole transaction again. For the full rule, see [Moving data between member clusters](databaseclustergroups-data-movement.md) | 
| After the cutover, routed statements to the moved data fail for the application's user | The member cluster user doesn't exist on the target | Create the user and grants on the target. Next time, create them before the cutover. For Aurora PostgreSQL, create the role before you start the move, and name it in PRESERVE\_GRANTS\_FOR | 
| The job's cleanup\_status reads Blocked | The teardown on one or both member clusters is deferred because the member cluster couldn't be reached. warnings names the member clusters that the cleanup waits on. For Aurora MySQL, warnings also keeps the reason. For Aurora PostgreSQL, the data movement log reports the reason | In the AWS CLI, check that both member clusters are available. The cleanup runs again automatically once the member cluster can be reached | 
| The job's cleanup\_status stays InProgress | The teardown failed instead of being deferred | Contact AWS Support with the job ID and the whole move\_info row | 
| Other keys moved with a tenant's collocation | A collocation carries every key that its routing function maps to it, such as every key in a MOD bucket. For the routing functions, see [Routing functions](databaseclustergroups-scaleout-tables.md#databaseclustergroups-routing-function-availability). | This behavior is expected. To isolate one tenant, give it its own collocation | 

The job's `errors` column or the refused statement can also show the following. For an error that comes with a code, see [Data movement error codes](databaseclustergroups-errors-movement.md#databaseclustergroups-data-movement-errors).


| You see | Cause | Fix | 
| --- | --- | --- | 
| The job is in Error in the Initializing phase, and errors reads Source cluster is not active. Current status: <STATUS>, or Destination cluster is not active. Current status: <STATUS> | A member cluster wasn't available when the job started, for example because it was stopped, starting, rebooting, or failing over | In the AWS CLI, wait until both member clusters are available. Then run the move again at the routing endpoint. Nothing was moved | 
| The job stays in the Initializing phase, and updated\_at doesn't change | The move hasn't started copying | In the AWS CLI, check that both member clusters are available with nothing pending. Don't start another move while the job waits, because the group refuses a second move until this job ends. If both member clusters are available with nothing pending, and updated\_at and errors don't change across several reads, cancel the job with ALTER DBCLUSTERGROUP CANCEL JOB '{{JOB\_ID}}'; at the routing endpoint. If the cancel fails because a data movement request for this job is still pending (error 1297, or SQLSTATE 40001 on Aurora PostgreSQL), a request for the job, such as its start, hasn't reached the control plane yet, so run the cancel again after a short wait. Then contact AWS Support with the job ID and the whole move\_info row before you start the move again | 
| The job is in Error in the Precheck phase for a definer | For Aurora MySQL, a moving view, stored routine, trigger, or event runs as an account that doesn't exist on the target | On the target member cluster (direct), create the account, or change the definer on the source. Then run the move again. List every definer in the moving databases first, because each failure can name one object | 
| The job is in Error in the Precheck phase for an object outside the move | For Aurora MySQL, a moving view or stored routine reads a database that isn't part of the move | Change or drop the view or routine, or put what it reads in the same move. Then run the move again | 
| The move preview lists a foreign key under Errors, or the job is in Error in the Precheck phase for one | For Aurora MySQL, a moving table has a foreign key, or a foreign key links the collocation with another collocation on the same member cluster | On the source member cluster (direct), save each constraint's definition with SHOW CREATE TABLE, and drop it. Preview the move again. After the move, create the constraint again on the target | 
| The job is in Error in the Precheck phase because a database is missing on the target | For Aurora MySQL, for a collocation mapped table by table, the table's database doesn't exist on the target | On the target member cluster (direct), create the database. Then run the move again | 
| The job is in Error in the Precheck phase, and errors lists findings in the form {{CheckName}}: {{message}} | For Aurora PostgreSQL, the prechecks found objects or settings that block the move | Find each check in [Precheck findings for Aurora PostgreSQL](databaseclustergroups-errors-movement.md#databaseclustergroups-precheck-findings-postgresql), and fix every finding. Then run the move again | 
| The job is in Error, and errors names no cause that you can fix | The cause is on the side that AWS manages | Contact AWS Support with the job ID and the whole move\_info row. For Aurora PostgreSQL, also give the job's lines from the data movement log. Don't retry the move | 
| A move is refused with error 1221 (SQLSTATE 0A000 on Aurora PostgreSQL) and Only 1 active data movement job is allowed | Another data movement job is running in the database cluster group for Aurora, or the cleanup of a job that ended hasn't completed. The group runs one move job at a time | Wait until the running job ends and cleanup\_status reads Complete in move\_info, then start the next move | 
| A mapping write is refused with 1205 (SQLSTATE 55P03 on Aurora PostgreSQL) and Metadata for collocation group '<NAME>' is being changed by another operation | The collocation's mapping rows are locked while a data movement job moves it, until the job's cleanup completes | Change the mapping after cleanup\_status reads Complete in move\_info | 
| A cutover is refused with 1297 (SQLSTATE 40001 on Aurora PostgreSQL) and A data movement request for this job is still pending. Check the job status and retry once it clears. | Another cutover or cancel for the job is still being processed | Read move\_info. Send the cutover again only if the job is still in Cdc | 

To cancel a job before the cutover, or to start the cutover of a job in the CDC Replication phase, run the following statements at the routing endpoint.

```sql
-- Runs at: routing endpoint.
ALTER DBCLUSTERGROUP CANCEL JOB '{{JOB_ID}}';
ALTER DBCLUSTERGROUP CUTOVER JOB '{{JOB_ID}}' MAX_REPLICATION_LAG_SECONDS = {{SECONDS}};
```

`MAX_REPLICATION_LAG_SECONDS` is optional, and its default is 10 seconds. A job that cuts over automatically starts the cutover when replication lag is at or below 1 second. If you want to start the cutover with a larger replication lag, use the `CUTOVER JOB` statement to start the cutover manually.

After the cutover starts, the routing layer refuses a cancel, and you can't cancel a completed move. To undo a completed move, move the collocation back. For more information, see [Moving data between member clusters](databaseclustergroups-data-movement.md). For the error codes, see [Data movement errors](databaseclustergroups-errors-movement.md).

## A schema change is half done
<a name="databaseclustergroups-a-schema-change-is-half-done"></a>

**Aurora MySQL:** **Symptom.** A schema change reached some member clusters and not others. Depending on the key, the application sees a missing table or column, or a different result shape. A matched row or a stored value can also depend on which member cluster the key routes to, with no error. Or a drift check shows a difference between member clusters.

**Aurora PostgreSQL:** **Symptom.** A schema change reached some member clusters and not others. Depending on the key, the application sees `42P01` (a missing table) or `42703` (a missing column), or a different result shape. A matched row or a stored value can also depend on which member cluster the key routes to, with no error.

**Aurora MySQL:** **Check.** Compare the table definitions on every member cluster (direct), the mapping rows, and each scaleout table's definition at the routing endpoint. For the drift check, see [Detecting schema drift](databaseclustergroups-auditing.md#databaseclustergroups-auditing-drift).

**Aurora PostgreSQL:** **Check.** Compare the table definitions on every member cluster (direct), the mapping rows, and each scaleout table's definition at the routing endpoint. For the drift check, see [Detecting schema drift](databaseclustergroups-auditing.md#databaseclustergroups-auditing-drift).

**Aurora MySQL:** The application sees `1146` or `1054` for some keys. Run `SHOW CREATE TABLE` on each member cluster endpoint, and `SHOW CREATE SCALEOUT TABLE {{ROUTER_DB}}.{{TABLE}}` at the routing endpoint.

**Aurora PostgreSQL:** Read the table's columns from `information_schema.columns` on each member cluster endpoint (direct), and the scaleout table's definition with `aurora_get_scaleout_tabledef` at the routing endpoint.

```sql
-- Runs at: each member cluster endpoint (direct).
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = '{{CLUSTER_SCHEMA}}' AND table_name = '{{CLUSTER_TABLE}}'
ORDER BY ordinal_position;

-- Runs at: routing endpoint, in a session without a pin.
SELECT aurora_get_scaleout_tabledef('{{TABLE}}');
```

**Cause.** The rollout stopped partway. The routing layer doesn't compare member cluster schemas, so the group stays mixed until you make the definitions match.

**Fix.** Roll the change forward or back with the following procedure.

**To finish or undo a half-done schema change**

1. In your rollout tooling, stop the rollout. While member clusters differ, don't change data mappings, routing functions, or scaleout table definitions at the routing endpoint.

1. In your rollout records, note which member clusters have which schema, so that the application can handle both until the group converges.

1. Decide whether to roll forward on the remaining member clusters, or roll back, in reverse order, on the member clusters where it ran.

1. **Aurora MySQL:** On each member cluster that differs, one member cluster at a time, run the DDL until the definitions match. Run it on the member cluster (direct) or through a session pin at the routing endpoint. For more information, see [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl).

   **Aurora PostgreSQL:** On each member cluster that differs, one member cluster at a time, run the DDL until the definitions match. Run it on the member cluster (direct) or through a session pin that names the database, as in `SET SESSION router_cluster_pin = '{{MEMBER_CLUSTER_ALIAS}}/{{CLUSTER_DB}}';`. A pinned session changes only that member cluster's objects, and doesn't handle scaleout table or routing function statements. For more information, see [Running DDL through a session pin](databaseclustergroups-schema-changes.md#databaseclustergroups-pin-ddl).

   If statements for data mappings, routing functions, or scaleout tables also stopped partway, read the current rows and definitions at the routing endpoint first. Then run one statement for each object that differs, so that a failure leaves a clear state.

1. On each member cluster (direct) and at the routing endpoint, confirm that the definitions match, every mapping points at an existing table, and one routed read per mapping succeeds. Repeat the previous step until the drift check shows no difference.

1. In the application, refresh schema caches only after every member cluster has the change.

**Aurora MySQL:** On Aurora MySQL, a routed read for each mapping looks like the following. For a scaleout table, read one known key from each collocation, sent bare.

**Aurora PostgreSQL:** A routed read for each mapping looks like the following. For a scaleout table, read one known key from each collocation.

------
#### [ Aurora MySQL ]

```sql
-- Runs at: routing endpoint, from a new connection. A database-level or table-level mapping.
SELECT 1 FROM {{ROUTER_DB}}.{{ROUTER_TABLE}} LIMIT 1;

-- Runs at: routing endpoint. A scaleout table: one key for each collocation.
SELECT 1 FROM {{ROUTER_DB}}.{{ROUTER_TABLE}} WHERE {{ROUTING_KEY}} = {{KEY_VALUE}} LIMIT 1;
```

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: routing endpoint, from a new connection. A schema-level or table-level mapping.
SELECT 1 FROM {{ROUTER_SCHEMA}}.{{ROUTER_TABLE}} LIMIT 1;

-- Runs at: routing endpoint. A scaleout table: one key for each collocation.
SELECT 1 FROM {{ROUTER_SCHEMA}}.{{ROUTER_TABLE}} WHERE {{ROUTING_KEY}} = {{KEY_VALUE}} LIMIT 1;
```

------

To plan a rollout that doesn't stop halfway, see [Rolling out schema changes](databaseclustergroups-schema-changes.md).

## An upgrade or restore problem
<a name="databaseclustergroups-an-upgrade-or-restore-problem"></a>

**Symptom.** An engine upgrade or a group restore is refused or stops, or a restore doesn't return what you expect.

**Check.** With the AWS CLI, follow an upgrade through the status of the group and of each member cluster, not only after the last wave. Read `MinEngineVersion` and `MaxEngineVersion` from `describe-db-cluster-groups`, and each member cluster's status, engine version, and upgrade wave from `describe-db-clusters`. The group emits Amazon RDS events when an upgrade starts and finishes, and for each wave. For Aurora MySQL, the member clusters also emit Amazon RDS events when an upgrade starts and completes. At the routing endpoint, check a pin to each member cluster and one routed read per mapping.

**Aurora MySQL:** On each member cluster (direct), compare `@@aurora_version` with the other member clusters.

------
#### [ Aurora PostgreSQL ]

```sql
-- Runs at: each member cluster endpoint (direct).
SELECT aurora_version();
```

------

**Aurora PostgreSQL:** On each member cluster (direct), compare the version with the other member clusters.

**Cause and fix.** The following table lists upgrade problems. For how a wave upgrade works, see [Upgrading a database cluster group for Aurora in waves](databaseclustergroups-upgrades.md).


| You see | Cause and fix | 
| --- | --- | 
| A group upgrade request is rejected | A member cluster isn't in the active state, the member clusters run different major versions, the target version is below the highest version that a member cluster runs, or a member cluster holds a staged cluster-level upgrade of the same type. Fix the condition, for example apply the staged cluster-level upgrade, and request the group upgrade again. For Aurora MySQL, upgrade major versions on each member cluster. For Aurora PostgreSQL, major version upgrades of member clusters aren't supported in preview | 
| The upgrade stops before any member cluster upgrades (Aurora MySQL) | Aurora runs pre-upgrade checks on every member cluster and stops the upgrade if any check fails. Fix the member cluster that failed its check, and request the group upgrade again | 
| The upgrade stops before any member cluster upgrades (Aurora PostgreSQL) | For an engine upgrade, Aurora runs pre-upgrade checks on every member cluster and stops the upgrade if any check fails. Fix the member cluster that failed its check, and request the group upgrade again | 
| An upgrade wave value is refused | Waves run from 1 to 10. Set each member cluster's wave (DBClusterGroupUpgradeWave, --db-cluster-group-upgrade-wave) in that range | 
| Every member cluster upgraded in the same wave | A member cluster that you don't assign to a wave is in the first wave. Assign waves before you request the upgrade, and read each member cluster's wave with describe-db-clusters | 
| You want to pause or stop an upgrade between waves | A group upgrade doesn't pause between waves, and no API cancels it after it starts | 
| The upgrade runs past the end of the maintenance window (Aurora MySQL) | An upgrade that runs past the end of the window continues to completion. Assign waves so that the upgrade can complete inside your window | 
| The upgrade runs past the end of the maintenance window (Aurora PostgreSQL) | Assign waves so that the upgrade can complete inside your window | 
| Routed sessions drop while a wave runs | An upgrade of a member cluster in its wave drops that member cluster's routed sessions and can roll back in-flight transactions. The other member clusters keep routing. Reconnect and retry the transaction | 

The following upgrade problems are specific to Aurora PostgreSQL:

**Aurora PostgreSQL:** A member cluster must run Aurora PostgreSQL version 19.0. Adding a cluster with a lower version fails with an `InvalidParameterValue` error.

**Aurora PostgreSQL:** An upgrade wave outside 1 to 10 fails with `InvalidParameterValue`. Setting a wave on a cluster that isn't a member fails with `InvalidParameterCombination`.

The following table lists restore problems. For how group backups and restores work, see [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md).


| You see | Cause and fix | 
| --- | --- | 
| You need one member cluster's data back, not the whole group (Aurora MySQL) | A restore from a group backup returns the whole group. Restore the member cluster from its own cluster-level backup. The restored copy is a standalone cluster and can't rejoin the group. To use restored clusters as a group, create a new group from them | 
| You need one member cluster's data back, not the whole group (Aurora PostgreSQL) | A restore from a group backup returns the whole group. Restore the member cluster from its own cluster-level backup. The restored copy is a standalone cluster. To use it in the group, add it with AddDBClusterToDBClusterGroup. To use restored clusters as a group, create a new group from them | 
| The restored group has more or fewer member clusters than the group has now | A point-in-time restore reproduces the group's membership at the target time. Before you restore, read the members for the target time with describe-db-cluster-group-automated-backup-members | 
| A restore failed | When the restore of one member cluster fails, including when IAM denies it, the restore stops. The new group goes to the incompatible-restore state, and Aurora removes the routing resources that it created. Member clusters already restored stay. Delete the new group, fix the cause in the Amazon RDS events, for example by granting the per-member permissions that your policy needs, and restore again. For the permissions, see [IAM and API permissions](databaseclustergroups-iam.md). On Aurora PostgreSQL at preview, a restore might also fail at another step, for example when it can't create the group's routing resources. Then the new group might stay in the creating state, with no reason in the Amazon RDS events. If it stays in creating, contact AWS Support | 
| The restored group is in an incompatible-restore state | A restored member cluster's backup retention period is shorter than the group's. The restore itself finished and the data is intact, but the group is in the incompatible-restore state and you can't add a member cluster to it. Delete the group, or restore again with a group retention period that every member cluster covers. For the retention periods, see [Backing up and restoring a database cluster group for Aurora](databaseclustergroups-backups.md) | 
| A member snapshot inside a group snapshot isn't listed, can't be restored into another group, or a group snapshot can't be shared or copied | The cluster APIs can't address the member snapshots inside a group snapshot, and a member cluster's snapshot belongs to the group that took it. You can't share or copy a group snapshot. To get one member cluster's data into another account, use that member cluster's own snapshot | 

Keep the source group serving until the restored group is `AVAILABLE`, a pin to each restored alias answers, and its mappings match your export.