

# Best practices before a planned failover on Amazon RDS for SQL Server Multi-AZ

This topic provides best practices to follow before a planned failover on Amazon RDS for SQL Server Multi-AZ.

A failover from the primary to the standby in an Amazon RDS for SQL Server Multi-AZ DB instance can happen for several reasons. The following are examples of planned failovers, where RDS switches to the standby on purpose and not because of a failure:
+ You reboot your DB instance with failover. For more information about rebooting, see [Rebooting a DB instance](USER_RebootInstance.md).
+ You modify your DB instance. For more information about which changes cause downtime, see [Settings for DB instances](USER_ModifyInstance.Settings.md).
+ You upgrade the SQL Server engine version. RDS upgrades the standby first. When all databases on the standby are synchronized, RDS fails over from the primary to the upgraded standby. For instances that use Always On availability groups (AGs), this fails over the AG. RDS then upgrades the old primary. For more information about upgrades, see [Multi-AZ considerations](USER_UpgradeDBInstance.SQLServer.Considerations.md#USER_UpgradeDBInstance.SQLServer.MAZ).
+ Your DB instance receives an operating system update during your maintenance window. For more information about maintenance, see [Maintaining a DB instance](USER_UpgradeDBInstance.Maintenance.md).

For all failover reasons, see [Failing over a Multi-AZ DB instance for Amazon RDS](Concepts.MultiAZ.Failover.md).

After a successful failover, RDS updates the DNS record for the DB instance endpoint so that it points to the new primary.

The following are some pre-checks that you can run to reduce the failover duration. If you plan to fail over several DB instances at the same time, run the pre-checks on every instance first. Run the queries with the master login that you created with the DB instance.

Run the checks shortly before the failover, because the results change with your workload. For a failover during the maintenance window, run the checks before the window starts. The synchronization and redo checks apply only to instances that use Always On availability groups. The other checks apply to all Multi-AZ configurations.

To check which Multi-AZ configuration your instance uses, run `EXEC msdb.dbo.rds_get_high_availability_option;`. For more information about the return values, see [Return values](USER_SQLServerMultiAZ.md#USER_SQLServerMultiAZ.ha_return_values).

## Check the Always On synchronization state
<a name="USER_SQLServerMultiAZ.FailoverBestPractices.SyncState"></a>

Confirm that every database is synchronized before you fail over. RDS fails over only when the standby and the primary are fully in sync. This check applies only to instances that use Always On availability groups. To check the state, run the following query on the primary:

```sql
SELECT DB_NAME(database_id) AS database_name,
       is_local,
       synchronization_state_desc,
       synchronization_health_desc
FROM sys.dm_hadr_database_replica_states;
```

Each database must show `SYNCHRONIZED` and `HEALTHY`. If a database shows another state, wait until it shows `SYNCHRONIZED` before you fail over. If the query returns no rows, check which Multi-AZ configuration your instance uses, as described at the start of this section.

## Check the redo latency on the standby
<a name="USER_SQLServerMultiAZ.FailoverBestPractices.Redo"></a>

The standby must apply all pending log records, called the redo queue, for the failover to succeed and for the database to accept writes again. A large redo queue makes the failover take longer. This check applies only to instances that use Always On availability groups. To check the redo queue, run the following query on the primary:

```sql
SELECT DB_NAME(database_id) AS database_name,
       redo_queue_size AS redo_queue_kb,
       redo_rate AS redo_kb_per_sec
FROM sys.dm_hadr_database_replica_states
WHERE is_local = 0;
```

A large or growing `redo_queue_kb` can come from recent heavy write activity or from slow I/O on the standby. Wait until it decreases before you fail over.

To estimate how many seconds the standby needs to catch up, divide `redo_queue_kb` by `redo_kb_per_sec`. The result is only an estimate. If `redo_kb_per_sec` is 0 or `NULL` while `redo_queue_kb` is above 0, you can't calculate the estimate. Run the query again. If `redo_queue_kb` doesn't decrease, don't fail over.

## Check for large or long-running write transactions
<a name="USER_SQLServerMultiAZ.FailoverBestPractices.OpenTran"></a>

If long-running write transactions are open when the failover starts, the database must undo that work, which can make the failover take longer. The more transaction log an open transaction has written, the more work the database must undo.

On instances that use Always On availability groups, a database can stay in the `REVERTING` state for an extended time if SQL Server has to revert a large or long-running write transaction. In this state, a standby database undoes changes it already applied so that it can resynchronize with the primary.

To find the oldest active transaction in a database, run the following query in each of your databases. Replace {{database-name}} with the name of the database.

```sql
DBCC OPENTRAN ('{{database-name}}');
```

To list the sessions that have open transactions, run the following query:

```sql
SELECT session_id, login_name, host_name, program_name, open_transaction_count
FROM sys.dm_exec_sessions
WHERE is_user_process = 1
  AND open_transaction_count > 0;
```

Some open transactions are expected. For example, AWS Database Migration Service (AWS DMS) can keep an open transaction on a source database to prevent log truncation. Before you end a session, check its login name. If the login belongs to AWS DMS, check the status of the AWS DMS task first. For more information about AWS DMS, see [Using a Microsoft SQL Server database as a source for AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.SQLServer.html) in the *AWS Database Migration Service User Guide*.

To list open write transactions by the amount of transaction log they use, run the following query:

```sql
SELECT st.session_id,
       DB_NAME(dt.database_id) AS database_name,
       dt.database_transaction_begin_time,
       dt.database_transaction_log_bytes_used / 1048576.0 AS log_mb_used
FROM sys.dm_tran_database_transactions AS dt
JOIN sys.dm_tran_session_transactions AS st
    ON st.transaction_id = dt.transaction_id
WHERE dt.database_transaction_state = 4
  AND dt.database_id <> 2
ORDER BY dt.database_transaction_log_bytes_used DESC;
```

A `database_transaction_state` value of 4 means that the transaction has written log records. The query lists only transactions that modified data. It leaves out `tempdb`, because SQL Server re-creates `tempdb` when it starts.

Accelerated database recovery (ADR) can shorten rollback and database recovery. ADR is available in SQL Server 2019 and later. ADR adds processing and storage overhead, so it isn't suitable for all workloads. AWS DMS can't replicate from a database that has ADR turned on. Review these limits before you turn on ADR. For more information about ADR on RDS, see [Microsoft SQL Server features on Amazon RDS](SQLServer.Concepts.General.FeatureSupport.md).

## Check the transaction log size and virtual log files
<a name="USER_SQLServerMultiAZ.FailoverBestPractices.LogSize"></a>

The amount of transaction log in use and a large number of virtual log files (VLFs) can make database recovery take longer. Failover time depends on how long recovery takes. To see the log size and the percentage used for each database, run the following statement:

```sql
DBCC SQLPERF(LOGSPACE);
```

To see the number of VLFs for each database, run the following query:

```sql
SELECT db.name AS database_name,
       COUNT(li.database_id) AS vlf_count
FROM sys.databases AS db
CROSS APPLY sys.dm_db_log_info(db.database_id) AS li
GROUP BY db.name
ORDER BY vlf_count DESC;
```

If a database has a large number of VLFs, reduce them well before the failover and outside busy hours. To reduce them, shrink the transaction log file. A shrink can free only log space that is no longer in use. If the log doesn't shrink, wait up to 5 minutes for the next log backup, and then run the shrink again. For more information about log growth and shrinking, see [How do I troubleshoot the SQL Server transaction log growth and "Log file full" error in Amazon RDS for SQL Server?](https://repost.aws/knowledge-center/rds-sql-server-log-growth) on the AWS re:Post website.

## Check for blocking
<a name="USER_SQLServerMultiAZ.FailoverBestPractices.Blocking"></a>

A blocked session can keep a transaction open longer. To find blocked sessions, run the following query:

```sql
SELECT session_id, blocking_session_id, wait_type, wait_time
FROM sys.dm_exec_requests
WHERE blocking_session_id <> 0;
```

If the query returns no rows, no session is blocked. If a blocking session holds an open write transaction, handle it like the other large or long-running write transactions in the following steps.

## Prepare for the failover
<a name="USER_SQLServerMultiAZ.FailoverBestPractices.Steps"></a>

After you complete the checks, do the following to prepare for the failover:

1. Reduce write activity on the DB instance as much as possible, including applications, scheduled jobs, and ad hoc queries. To find the activity, use the sessions from the check for large or long-running write transactions.

1. Pause scheduled jobs that make large changes, such as index maintenance or data loads, until after the failover. The checks show only the transactions that were open when you ran them.

1. If you find a large or long-running write transaction, decide whether it can finish before you fail over. To decide, use the start time and the log use from the checks.

1. If you must end a large or long-running write transaction, end it well before you fail over. A rollback begins when the transaction ends. Its length depends on how long the transaction ran and how much work it did. To end a session, run the following statement. Replace {{session-id}} with the ID of the session to end.

   ```sql
   KILL {{session-id}};
   ```

   After a rollback starts, you can't stop it. To keep the data consistent, wait for the rollback to finish.

1. Confirm that no rollback is active before you continue. If the following query returns no rows, no rollback is active.

   ```sql
   SELECT session_id,
          command,
          percent_complete
   FROM sys.dm_exec_requests
   WHERE command IN ('KILLED/ROLLBACK', 'ROLLBACK');
   ```

1. Verify that your DB instance is healthy. Confirm that the DB instance status is `available`, and check your recent RDS events. RDS-EVENT-0052 and RDS-EVENT-0053 show the start and end of Multi-AZ recovery. RDS-EVENT-0361 and RDS-EVENT-0362 show the start and end of a standby rebuild. If a recovery or a rebuild started and didn't end, wait for it to finish. Then fail over. For more information about events, see [Amazon RDS event categories and event messages ](USER_Events.Messages.md). To check the status and recent events, run the following AWS CLI commands. The example returns the events from the last 24 hours (1,440 minutes). You can set `--duration` up to 14 days (20,160 minutes). Replace {{my-db-instance}} with the identifier of your DB instance.

   ```
   aws rds describe-db-instances --db-instance-identifier {{my-db-instance}} --query "DBInstances[0].DBInstanceStatus"
   
   aws rds describe-events --source-type db-instance --source-identifier {{my-db-instance}} --duration 1440
   ```

1. Review the SQL Server error log, RDS events, and Amazon CloudWatch metrics for existing errors or resource problems. To read the current error log, run the following statement. For more information about logs, see [Amazon RDS for Microsoft SQL Server database log files](USER_LogAccess.Concepts.SQLServer.md).

   ```sql
   EXEC sp_readerrorlog 0, 1;
   ```

1. If you use Extended Events, plan to start your sessions on the new primary after the failover. RDS stops nondefault sessions on the standby. A session that you created after you set up Multi-AZ doesn't exist on the standby. Create it again on the new primary. To list the sessions and their state, and to start a stopped session, run the following statements. For more information about Extended Events, see [Considerations for Multi-AZ deployments](SQLServer.ExtendedEvents.md#SQLServer.ExtendedEvents.MAZ).

   ```sql
   SELECT s.name,
          CASE WHEN r.name IS NULL THEN 'stopped' ELSE 'running' END AS state
   FROM sys.server_event_sessions AS s
   LEFT JOIN sys.dm_xe_sessions AS r
       ON r.name = s.name;
   
   ALTER EVENT SESSION {{session-name}} ON SERVER STATE = START;
   ```