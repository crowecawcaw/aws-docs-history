

# ALTER DBCLUSTERGROUP CUTOVER JOB

Starts the cutover, the final step of a move, for a data movement job in a database cluster group for Aurora. Use it to cut over a job that you started with `MANUAL_CUTOVER = 1`, or to cut over an automatic job earlier.

## Description
<a name="databaseclustergroups-sql-cutover-job-description"></a>

At the cutover, the job fences the moving objects on the source and ends every transaction that is open on them. Each such transaction rolls back, and the session receives an error or loses its connection, so retry it. For Aurora PostgreSQL, the job doesn't end open transactions, and the session stays open: the next read or write of a moving table, or the `COMMIT` of a transaction that wrote one, fails with SQLSTATE `57014`. The last changes then apply, and the job updates the collocation's data mappings to name the target member cluster. The job then drops the source copy. Use this statement to choose when the cutover happens. A job accepts it while the job is in the CDC Replication phase and replication lag is below the bound that you set. For the error codes, see [Cutover](databaseclustergroups-data-movement.md#databaseclustergroups-data-movement-cutover-writes).

A data movement job that you started with `MANUAL_CUTOVER = 1` will not cut over until you run this command. You can also run this statement on a job that cuts over automatically if you want to cut over with replication lag greater than 1 second.

## Syntax
<a name="databaseclustergroups-sql-cutover-job-syntax"></a>

The syntax is as follows.

```sql
ALTER DBCLUSTERGROUP CUTOVER JOB '{{job_id}}' [MAX_REPLICATION_LAG_SECONDS = {{seconds}}];
```

## Parameters and options
<a name="databaseclustergroups-sql-cutover-job-parameters"></a>

The statement takes the following parameters.

{{job\_id}}  
The job ID from the move result or from `move_info`, as a string literal in single quotes.

MAX\_REPLICATION\_LAG\_SECONDS = {{seconds}}  
Optional. The cutover starts only when replication lag is below this bound. The range is 1 to 300 seconds, and the default is 10 seconds.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-cutover-job-privileges"></a>

Run the statement at the routing endpoint, outside a transaction, in a session that isn't pinned. Inside a transaction, the statement returns error 1179. For Aurora PostgreSQL, it returns SQLSTATE `25001`. The router user needs `dbclustergroup_move_admin` or `dbclustergroup_super_admin`. For the privileges for database cluster groups for Aurora, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-cutover-job-usage"></a>

Keep the following in mind when you use the statement.
+ Before you start the cutover, read the job's replication lag in [Reading move status](databaseclustergroups-sql-move-info.md). The cutover starts only while replication lag is below the bound, so the job refuses a statement that you send while lag is higher. Read the lag again, and send the statement when it is lower. For the job events, see [Reading move status](databaseclustergroups-running-a-move.md#databaseclustergroups-move-monitoring). For the steps, see [To cut over manually](databaseclustergroups-running-a-move.md#databaseclustergroups-move-switch-manual).
+ The job accepts the statement only in the CDC Replication phase (`Cdc` in the `phase` column of `move_info`), after the Seeding phase completes.
+ During the cutover, the job refuses reads and writes to the moving objects and doesn't hold them, so your application must retry the query. For the error codes, see [Moving data between member clusters](databaseclustergroups-data-movement.md).

**Important**  
A large `MAX_REPLICATION_LAG_SECONDS` value can lengthen the time that reads and writes to the moving objects are rejected.

## Examples
<a name="databaseclustergroups-sql-cutover-job-examples"></a>

The following example starts the cutover of a job when replication lag is below 30 seconds.

```sql
ALTER DBCLUSTERGROUP CUTOVER JOB '4a6f1c2e-7d3b-4c1a-9e2f-5b8d0c6a1f30' MAX_REPLICATION_LAG_SECONDS = 30;
```

The following example cuts over a job that you started without `MANUAL_CUTOVER = 1`, when replication lag is below 5 seconds:

```sql
ALTER DBCLUSTERGROUP CUTOVER JOB '4a6f1c2e-7d3b-4c1a-9e2f-5b8d0c6a1f30' MAX_REPLICATION_LAG_SECONDS = 5;
```

## Errors
<a name="databaseclustergroups-sql-cutover-job-errors"></a>

The statement can return the following errors. For all data movement errors, see [Data movement errors](databaseclustergroups-errors-movement.md).


| Aurora MySQL code (SQLSTATE) | Aurora PostgreSQL SQLSTATE | Message | Meaning | 
| --- | --- | --- | --- | 
| 1227 (42000) | 42501 | Aurora MySQL: `Access denied; you need the 'DBCLUSTERGROUP_MOVE_ADMIN' privilege for this operation`<br />Aurora PostgreSQL: `permission denied: must have role "DBCLUSTERGROUP_MOVE_ADMIN"` | Your router user lacks the dbclustergroup\_move\_admin privilege. | 
| 1179 (25000) | 25001 | Aurora MySQL: `You are not allowed to execute this command in a transaction`<br />Aurora PostgreSQL: `ALTER DBCLUSTERGROUP CUTOVER cannot run inside a transaction block` | The statement ran inside a transaction. Run it outside a transaction. | 
| 1221 (HY000) | 0A000 | Cannot cut over a job in the {{phase}} phase. The job must be in the CDC phase to perform cutover | The job isn't in the CDC Replication phase yet. {{phase}} is in capitals, for example SEEDING. | 
| 1221 (HY000) | 0A000 | Aurora MySQL: `Replication lag ({{n}} seconds) is not below the maximum replication lag threshold ({{n}} seconds)`<br />Aurora PostgreSQL: `Replication lag ({{n}} seconds) is not below the maximum replication lag threshold ({{m}} seconds)` | Replication lag is at or above the bound. Read the lag in move\_info, and run the statement again when it is lower. | 
| 1221 (HY000) | 0A000 | Replication lag has not been reported for this job yet; retry once replication progress is available | The job hasn't reported any lag yet. | 
| – | 0A000 | Replication lag is unknown: data movement cannot estimate it yet; retry later | The job can't estimate the lag yet. Retry later. | 
| 1525 (HY000) | 22023 | Aurora MySQL: `Incorrect MAX_REPLICATION_LAG_SECONDS value: '{{value}}'; it must be between 1 and 300 seconds`<br />Aurora PostgreSQL: `{{n}} is outside the valid range for parameter "MAX_REPLICATION_LAG_SECONDS" (1 .. 300)` | The bound is outside 1 to 300. | 
| 1221 (HY000) | 0A000 | Cannot cut over a job in the {{state}} state | The job has ended. {{state}} is in capitals, for example COMPLETED. | 
| 1221 (HY000) | 0A000 | Cannot cut over a job with a cancel in progress | Someone canceled the job. | 
| 1525 (HY000) | 22P02 | Aurora MySQL: `Incorrect job ID value: '{{value}}'`<br />Aurora PostgreSQL: `invalid input syntax for type uuid: "{{job_id}}"` | The job ID isn't a valid ID. | 
| – | 0A000 | Invalid job ID: {{job\_id}} | The job ID is in a UUID spelling that the routing layer doesn't accept. Copy the ID from move\_info. | 
| 1305 (42000) | 42704 | Aurora MySQL: `MOVE JOB '{{job_id}}' does not exist`<br />Aurora PostgreSQL: `data movement job "{{job_id}}" does not exist` | No job has this ID. | 
| – | 40001 | a data movement request for this job is still pending. Check the job status and retry once it clears. | Another request for the job, such as a cancel, isn't complete yet. Check the job in move\_info, and retry. | 

## Related statements
<a name="databaseclustergroups-sql-cutover-job-related"></a>

For more information, see the following:
+ [ALTER DBCLUSTERGROUP MOVE COLLOCATION](databaseclustergroups-sql-move-collocation.md)
+ [ALTER DBCLUSTERGROUP CANCEL JOB](databaseclustergroups-sql-cancel-job.md)
+ [Reading move status](databaseclustergroups-sql-move-info.md)