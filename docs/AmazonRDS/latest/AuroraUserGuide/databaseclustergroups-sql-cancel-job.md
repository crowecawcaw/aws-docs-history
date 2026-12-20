

# ALTER DBCLUSTERGROUP CANCEL JOB

Cancels a data movement job in a database cluster group for Aurora before its cutover.

## Description
<a name="databaseclustergroups-sql-cancel-job-description"></a>

A canceled job leaves the collocation on its source member cluster, and the collocation's data mappings still name the source. For Aurora MySQL, the job drops exactly the objects that it created on the target, in reverse dependency order, and leaves the objects on the source untouched. A job that fails before its cutover cleans up the target in the same way. For Aurora PostgreSQL, the job drops only the objects that this move created on the target and leaves the objects on the source untouched. It also lifts the DDL block on the source and removes the replication objects of the move.

For Aurora PostgreSQL, if another object on the destination depends on a copied object, that drop stops. The destination copy then stays blocked, so reads, writes, and DDL on it fail with SQLSTATE `57014`, and the cleanup stops. The data movement log, not `move_info`, reports `Could not remove {{count}} of the objects this move created on the target: other objects depend on {{names}}.` For the log, see [Data movement log](databaseclustergroups-logging.md#databaseclustergroups-logging-data-movement).

## Syntax
<a name="databaseclustergroups-sql-cancel-job-syntax"></a>

The syntax is as follows.

```sql
ALTER DBCLUSTERGROUP CANCEL JOB '{{job_id}}';
```

## Parameters and options
<a name="databaseclustergroups-sql-cancel-job-parameters"></a>

The statement takes the following parameter.

{{job\_id}}  
The job ID from the result of `ALTER DBCLUSTERGROUP MOVE COLLOCATION` or from `move_info`, as a string literal in single quotes.

## Where it runs and required privileges
<a name="databaseclustergroups-sql-cancel-job-privileges"></a>

Run the statement at the routing endpoint, outside a transaction, in a session that isn't pinned. Inside a transaction, the statement returns error 1179. For Aurora PostgreSQL, it returns SQLSTATE `25001`. The router user needs `dbclustergroup_move_admin` or `dbclustergroup_super_admin`. For the privileges for database cluster groups for Aurora, see [Privileges](databaseclustergroups-sql-reference.md#databaseclustergroups-sql-privileges).

## Usage notes
<a name="databaseclustergroups-sql-cancel-job-usage"></a>

Keep the following in mind when you use the statement.
+ Confirm that the job hasn't begun its cutover, and then cancel it. To confirm the job's terminal state, read its row in [Reading move status](databaseclustergroups-sql-move-info.md).
+ The routing layer refuses a cancel while the cutover is in progress. After the cutover, the job has nothing to cancel.

A canceled job reads `Cancelled` in the `status` column of `move_info`. Cleanup runs after a job is canceled, which you can see in the `cleanup_status` column of `move_info`. You can change the data mappings of the collocation or run another data movement job on the collocation after the cleanup completes.

## Examples
<a name="databaseclustergroups-sql-cancel-job-examples"></a>

The following example cancels a running job.

```sql
ALTER DBCLUSTERGROUP CANCEL JOB '4a6f1c2e-7d3b-4c1a-9e2f-5b8d0c6a1f30';
```

## Errors
<a name="databaseclustergroups-sql-cancel-job-errors"></a>

The statement can return the following errors. For all data movement errors, see [Data movement errors](databaseclustergroups-errors-movement.md).


| Aurora MySQL code (SQLSTATE) | Aurora PostgreSQL SQLSTATE | Message | Meaning | 
| --- | --- | --- | --- | 
| 1227 (42000) | 42501 | Aurora MySQL: `Access denied; you need the 'DBCLUSTERGROUP_MOVE_ADMIN' privilege for this operation`<br />Aurora PostgreSQL: `permission denied: must have role "DBCLUSTERGROUP_MOVE_ADMIN"` | Your router user lacks the dbclustergroup\_move\_admin privilege. | 
| 1179 (25000) | 25001 | Aurora MySQL: `You are not allowed to execute this command in a transaction`<br />Aurora PostgreSQL: `ALTER DBCLUSTERGROUP CANCEL cannot run inside a transaction block` | The statement ran inside a transaction. Run it outside a transaction. | 
| 1221 (HY000) | 0A000 | Cannot cancel a job that has reached the cutover phase | The job is in CutoverInit or CutoverFlip, or past it. You can't cancel it. | 
| 1221 (HY000) | 0A000 | Cannot cancel a job in the {{state}} state | The job has ended. {{state}} is one of COMPLETED, ERROR or CANCELLED. | 
| 1525 (HY000) | 22P02 | Aurora MySQL: `Incorrect job ID value: '{{value}}'`<br />Aurora PostgreSQL: `invalid input syntax for type uuid: "{{job_id}}"` | The job ID isn't a valid ID. | 
| – | 0A000 | Invalid job ID: {{job\_id}} | The job ID is in a UUID spelling that the routing layer doesn't accept. Copy the ID from move\_info. | 
| 1305 (42000) | 42704 | Aurora MySQL: `MOVE JOB '{{job_id}}' does not exist`<br />Aurora PostgreSQL: `data movement job "{{job_id}}" does not exist` | This job ID does not exist in this database cluster group for Aurora. | 
| – | 40001 | a data movement request for this job is still pending. Check the job status and retry once it clears. | CANCEL JOB fails this way while a start or cutover request for the job is still pending. Check the job in move\_info, and retry. | 

## Related statements
<a name="databaseclustergroups-sql-cancel-job-related"></a>

For more information, see the following:
+ [ALTER DBCLUSTERGROUP MOVE COLLOCATION](databaseclustergroups-sql-move-collocation.md)
+ [ALTER DBCLUSTERGROUP CUTOVER JOB](databaseclustergroups-sql-cutover-job.md)
+ [Reading move status](databaseclustergroups-sql-move-info.md)