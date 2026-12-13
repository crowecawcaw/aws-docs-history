

# Changing the owner of a SQL Server Agent job

You can change the owner of a SQL Server Agent job on your Amazon RDS for SQL Server DB instance by using the `rds_change_agent_job_owner` stored procedure. Change the owner if the login that owns the job is no longer valid. For example, you might have disabled or deleted the login, or created the job under the personal account of someone who has left your organization. You can also change the owner to meet security and compliance requirements.

If SQL Server can't validate the owner of a job, the job might fail to run.

In Microsoft SQL Server, a member of the `sysadmin` fixed server role runs the `sp_update_job` stored procedure to change the owner of a job.

On Amazon RDS for SQL Server, use the `rds_change_agent_job_owner` stored procedure in the `msdb` database instead. The procedure submits a `CHANGE_AGENT_JOB_OWNER` task, and Amazon RDS changes the owner of the job for you. The primary user can run this procedure and can grant permission to run it to other logins.

## Limitations
<a name="SQLServer.ChangeAgentJobOwner.Limitations"></a>

The following limitations apply when you change the owner of a SQL Server Agent job on Amazon RDS for SQL Server:
+ You can't change the owner of system jobs, change data capture (CDC) jobs, the SQL Server Integration Services (SSIS) Server Maintenance Job, SQL Server Reporting Services (SSRS) jobs, or jobs owned by `rdsa`.
+ You can't change the owner of jobs in the REPL, Database Maintenance, or Full-Text categories.
+ You can't change the owner of a job on a read replica.
+ You can't make an Amazon RDS-managed login, a Windows built-in or service account, a SQL Server internal certificate-based login, or a server role the owner of a job.
+ The new owner must be a SQL Server login or Windows login that you created.
+ You can submit only one task at a time for the same job. Wait for the queued or running task to finish before you submit another.

## Syntax
<a name="SQLServer.ChangeAgentJobOwner.Syntax"></a>

The following SQL command calls the `rds_change_agent_job_owner` stored procedure in the `msdb` database. Replace {{job-name}} with the name of your SQL Server Agent job, and {{new-owner}} with the name of the login to make the new owner.

```sql
USE msdb;
GO
EXEC dbo.rds_change_agent_job_owner
    @job_name  = N'{{job-name}}',
    @new_owner = N'{{new-owner}}';
GO
```

## Parameters
<a name="SQLServer.ChangeAgentJobOwner.Parameters"></a>

`@job_name`  
The name of the SQL Server Agent job.

`@new_owner`  
The name of the login to make the new job owner.

## Example – Changing the owner of a SQL Server Agent job
<a name="SQLServer.ChangeAgentJobOwner.Example"></a>

The following SQL command makes the login `Testlogin1` the owner of the SQL Server Agent job called `TestJob`.

```sql
USE msdb;
GO
EXEC dbo.rds_change_agent_job_owner
    @job_name  = N'TestJob',
    @new_owner = N'Testlogin1';
GO
```

## Checking the task status
<a name="SQLServer.ChangeAgentJobOwner.TaskStatus"></a>

To check the status of the `CHANGE_AGENT_JOB_OWNER` task, use the `rds_task_status` stored procedure. For more information about tracking task status, see [Tracking the status of tasks](SQLServer.Procedural.Importing.Native.Using.md#SQLServer.Procedural.Importing.Native.Tracking).

The following SQL command returns the status of the tasks on your DB instance.

```sql
EXEC msdb.dbo.rds_task_status;
GO
```

## Verifying the new owner
<a name="SQLServer.ChangeAgentJobOwner.Verify"></a>

When the task is complete, run the following SQL query to confirm the new owner of the job. The query returns the name and the current owner of the job.

```sql
SELECT name AS job_name,
    SUSER_SNAME(owner_sid) AS owner_name
FROM msdb.dbo.sysjobs
WHERE name = N'TestJob';
```