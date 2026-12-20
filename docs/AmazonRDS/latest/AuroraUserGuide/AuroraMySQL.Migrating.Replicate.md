

# Replicating and cutting over to Aurora MySQL

After the restore or load, make the DB cluster a replica of the source. Start from the binlog position or global transaction identifier (GTID) set recorded with the backup or dump. Prepare the source first, as described in [Preparing the source for replication](AuroraMySQL.Migrating.Prepare.md#AuroraMySQL.Migrating.Prepare.Source). The following table shows where to find the starting point for each backup and restore method.


**Where to find the replication starting point**  

| Backup and restore method | Starting point | 
| --- | --- | 
| Restore from Amazon S3 | The DB cluster's Recovered from Binary log filename event, on the console under Events or with aws rds describe-events. | 
| Aurora read replica of RDS for MySQL | Amazon RDS sets up replication for you. For more information, see [Migrating data from an RDS for MySQL DB instance to an Amazon Aurora MySQL DB cluster by using an Aurora read replica](AuroraMySQL.Migrating.RDSMySQL.Replica.md). | 
| MySQL Shell | binlogFile and binlogPosition in the dump's @.json file. The same file records the dump's GTID set as gtidExecuted. To replicate with GTID auto-position, set this GTID set on the DB cluster with [mysql.rds\_gtid\_purged (Aurora MySQL version 3)](mysql-stored-proc-gtid.md#mysql_rds_gtid_purged) first. Otherwise, start from the file and position. See [Step 2: Load the dump into the DB cluster](AuroraMySQL.Migrating.Logical.md#AuroraMySQL.Migrating.Logical.Load). | 

## Starting replication from the source
<a name="AuroraMySQL.Migrating.ExtMySQL.S3.RepSync"></a>

For the full procedure and options, see [6. Turn on replication on your replica target](AuroraMySQL.Replication.MySQL.SettingUp.md#AuroraMySQL.Replication.MySQL.EnableReplication). Allow the DB cluster to reach the source on its MySQL port through your security groups and network. Then run the following statements on the writer instance of the DB cluster. Replace {{source-host}}, {{repl\_user}}, and {{password}} with your values, and use the starting point from the previous table:

```sql
CALL mysql.rds_set_external_source('{{source-host}}', 3306, '{{repl_user}}', '{{password}}',
    '{{mysql-bin.000010}}', {{120}}, {{0}});
CALL mysql.rds_start_replication;
SHOW REPLICA STATUS\G
```

The example uses a binlog file and position, so GTIDs aren't required. If the source uses GTIDs, you can use [mysql.rds\_set\_external\_source\_with\_auto\_position (Aurora MySQL version 3)](mysql-stored-proc-replicating.md#mysql_rds_set_external_source_with_auto_position) instead, after you turn on GTIDs on the DB cluster (see [Using GTID-based replication](mysql-replication-gtid.md)). On Aurora MySQL version 2 (MySQL 5.7), use `mysql.rds_set_external_master` in place of `mysql.rds_set_external_source`, and `SHOW SLAVE STATUS`, the MySQL 5.7 name for `SHOW REPLICA STATUS`.

**Note**  
On MySQL 8.0 and 8.4, new accounts use the `caching_sha2_password` authentication plugin by default. If the replication user uses it, the DB cluster can't log in to the source over an unencrypted connection, and replication stops with error 2061. Before you run `mysql.rds_start_replication`, turn on TLS for the replication connection with `CALL mysql.rds_set_binlog_source_ssl(1);`. For more information, see [mysql.rds\_set\_binlog\_source\_ssl (Aurora MySQL version 3)](mysql-stored-proc-replicating.md#mysql_rds_set_binlog_source_ssl).

If replication doesn't start or stops with an error, see [Troubleshooting Aurora MySQL migration errors](AuroraMySQL.Migrating.Troubleshooting.md). If it runs but falls behind, see [Troubleshooting binary log replication lag for Aurora MySQL](aurora-mysql-troubleshooting-replication-lag.md).

Watch the catch-up with `Seconds_Behind_Source`. With parallel apply, this value is approximate, so confirm the catch-up with the executed positions, as described in [Cutting over to the DB cluster](#AuroraMySQL.Migrating.Cutover). A large transaction on the source, such as a batch job that changes many rows at once, replicates as one unit and delays the catch-up. Where you can, schedule such jobs after the cutover.

## Cutting over to the DB cluster
<a name="AuroraMySQL.Migrating.Cutover"></a>

To move your applications from the source to the DB cluster, do the following:

1. Choose a period of low writes. Lower the DNS TTL of the names that your applications use, and check that the applications don't cache DNS lookups for longer than that.

1. While replication still runs, get the DB cluster ready for your applications: resize the writer, add the reader instances that you need, and reset parameters that you changed for the restore or load. Resizing the writer restarts it. Afterward, make sure that replication is running and has caught up again. A restarted writer and new reader instances start with empty buffer pools. Warm them before you cut over, for example by running your applications' most frequent read queries against each instance.

1. Wait until the DB cluster has nearly caught up, so that the time between stopping writes and moving your applications is short. Compare the replica's executed position (`Relay_Source_Log_File` and `Exec_Source_Log_Pos` in `SHOW REPLICA STATUS`) with the source's current binlog position, or, if you use GTIDs, compare `@@gtid_executed` on both. Use `Seconds_Behind_Source` only as a rough signal.

1. Stop writes on the source. MySQL has several settings for this. Which one fits depends on your source and your applications:
   + [read\_only](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_read_only) blocks writes from accounts that don't have the `CONNECTION_ADMIN` privilege (`SUPER` on MySQL 5.7).
   + [super\_read\_only](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_super_read_only) also blocks writes from accounts that have those privileges.
   + [offline\_mode](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_offline_mode) also disconnects every account that doesn't have the `CONNECTION_ADMIN` privilege, including the replication user that the DB cluster connects with. Before you turn it on, make sure that replication can stay connected.

   For more information, see these variables in the *MySQL Reference Manual* on the MySQL website.

1. Wait until the DB cluster has applied every change: compare the source's binlog position with the replica's executed position, or, if you use GTIDs, compare `@@gtid_executed` on both.

1. Stop replication with [mysql.rds\_stop\_replication](mysql-stored-proc-replicating.md#mysql_rds_stop_replication), so that no later change on the source reaches the DB cluster.

1. Point your applications at the writer endpoint.

After you cut over, do the following:

1. Keep the source until you no longer need to roll back. For a fallback that stays current, replicate from the DB cluster to the source. For more information, see [Replication between Aurora and MySQL or between Aurora and another Aurora DB cluster (binary log replication)](AuroraMySQL.Replication.MySQL.md).

1. When you no longer need to roll back, clean up so that binlogs don't keep growing:
   + Remove the replication configuration from the DB cluster with [mysql.rds\_reset\_external\_source (Aurora MySQL version 3)](mysql-stored-proc-replicating.md#mysql_rds_reset_external_source).
   + Set binlog retention on the source, and on the DB cluster if you changed it, back to its usual value.
   + If you turned on binary logging on the DB cluster only for a fallback, set the `binlog_format` parameter in the DB cluster parameter group back to `OFF`, and then reboot the writer for the change to take effect. To confirm that binary logging is off, run `SELECT @@log_bin;`, which returns `0`. `@@binlog_format` still shows a row format.
   + Remove network access that you opened between the source and the DB cluster for replication.