

# Amazon RDS for Db2 database log files

You can access RDS for Db2 diagnostic logs, notify logs, and slow query logs by using the Amazon RDS console, AWS CLI, or RDS API. For more information about viewing, downloading, and watching file-based database logs, see [Monitoring Amazon RDS log files](USER_LogAccess.md).

**Topics**
+ [Retention schedule](#USER_LogAccess.Concepts.Db2.Retention)
+ [Publishing Db2 logs to Amazon CloudWatch Logs](#USER_LogAccess.Db2.PublishtoCloudWatchLogs)

## Retention schedule
<a name="USER_LogAccess.Concepts.Db2.Retention"></a>

Log files are rotated each day and whenever your DB instance is restarted. The following is the retention schedule for RDS for Db2 logs on Amazon RDS. 



| Log type | Retention schedule | 
| --- | --- | 
| Diagnostic logs | Db2 deletes logs outside of the retention settings in the instance-level configuration. Amazon RDS sets the `diagsize` parameter to 1000. | 
| Notify logs | Db2 deletes logs outside of the retention settings in the instance-level configuration. Amazon RDS sets the `diagsize` parameter to 1000. | 
| Slow query logs | On the DB instance, Amazon RDS rotates the slow query log at 5 MB and keeps the four newest files. When you turn off slow query logging, Amazon RDS deletes the files one hour after the last one was written. If you publish the log to CloudWatch Logs, the log group's retention setting controls how long the published entries are kept.  | 

## Publishing Db2 logs to Amazon CloudWatch Logs
<a name="USER_LogAccess.Db2.PublishtoCloudWatchLogs"></a>

With RDS for Db2, you can publish diagnostic, notify, and slow query log events directly to Amazon CloudWatch Logs. Analyze the log data with CloudWatch Logs, then use CloudWatch to create alarms and view metrics.

With CloudWatch Logs, you can do the following:
+ Store logs in highly durable storage space with a retention period that you define.
+ Search and filter log data.
+ Share log data between accounts.
+ Export logs to Amazon S3.
+ Stream data to Amazon OpenSearch Service.
+ Process log data in real time with Amazon Kinesis Data Streams. For more information, see [Working with Amazon CloudWatch Logs](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/cloudwatch-logs.html) in the *Amazon Managed Service for Apache Flink for SQL Applications Developer Guide*.

When you publish the slow query log, Amazon RDS writes it to the CloudWatch Logs log group `/aws/rds/instance/{{my_instance}}/slowquery`. Each entry contains one statement that ran longer than the {{long\_query\_time}} value, in seconds, that you set with the [rdsadmin.enable\_database\_insights](db2-sp-managing-databases.md#db2-sp-enable-database-insights) stored procedure. Each entry has the following fields.


**Slow query log fields**  

| Field | Description | 
| --- | --- | 
| Timestamp | When the statement finished, in UTC. | 
| `User@Host` | The user that ran the statement and the client host. | 
| `Db` | The database name. | 
| `Id` | The Db2 application handle. | 
| `App` | The application name. | 
| `Query_time` | Elapsed time of the statement, in seconds. | 
| `Lock_time` | Time spent waiting for locks, in seconds. | 
| `Rows_sent` | Rows returned to the client. | 
| `Rows_examined` | Rows read. | 
| `CPU_time` | CPU time used by the statement, in seconds. | 
| SQL text | The statement text. | 

The following is an example entry.

```
# User@Host: APPUSER @ 10.0.1.25  Db: SALESDB  Id: 4711  App: db2bp
# Query_time: 12.418  Lock_time: 0.000  Rows_sent: 100  Rows_examined: 2500000  CPU_time: 11.902
SELECT ... FROM SALES.ORDERS WHERE ...
```

On the DB instance, Amazon RDS rotates the slow query log at 5 MB and keeps the four newest files. For more information, see [Retention schedule](#USER_LogAccess.Concepts.Db2.Retention).

 Amazon RDS publishes each RDS for Db2 database log as a separate database stream in the log group. For example, if you publish the diagnostic logs and notify logs, diagnostic data is stored in a diagnostic log stream in the `/aws/rds/instance/{{my_instance}}/diagnostic` log group, and notify log data is stored in the `/aws/rds/instance/{{my_instance}}/notify` log group. If you publish slow query logs, slow query data is stored in the `/aws/rds/instance/{{my_instance}}/slowquery` log group.

RDS for Db2 writes slow query logs only for databases that have slow query monitoring turned on. Slow query monitoring requires the Advanced mode of Database Insights for the DB instance. To turn on slow query monitoring for a database, call the [rdsadmin.enable\_database\_insights](db2-sp-managing-databases.md#db2-sp-enable-database-insights) stored procedure with `SLOW_QUERY_ENABLE`.

**Note**  
Publishing RDS for Db2 logs to CloudWatch Logs isn't enabled by default. Publishing self-tuning memory manager (STMM) and optimizer statistics logs isn't supported. Publishing RDS for Db2 logs to CloudWatch Logs is supported in all Regions, except for Asia Pacific (Hong Kong).

### Console
<a name="USER_LogAccess.Db2.PublishtoCloudWatchLogs.console"></a>

**To publish RDS for Db2 logs to CloudWatch Logs from the AWS Management Console**

1. Open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Databases**, and then choose the DB instance that you want to modify.

1. Choose **Modify**.

1. In the **Log exports** section, choose the logs that you want to start publishing to CloudWatch Logs.

   You can choose **diag.log**, **notify.log**, **slowquery**, or any combination of them.

1. Choose **Continue**, and then choose **Modify DB Instance** on the summary page.

### AWS CLI
<a name="USER_LogAccess.Db2.PublishtoCloudWatchLogs.CLI"></a>

To publish RDS for Db2 logs, you can use the [`modify-db-instance`](https://docs.aws.amazon.com/cli/latest/reference/rds/modify-db-instance.html) command with the following parameters: 
+ `--db-instance-identifier`
+ `--cloudwatch-logs-export-configuration`

**Note**  
A change to the `--cloudwatch-logs-export-configuration` option is always applied to the DB instance immediately. Therefore, the `--apply-immediately` and `--no-apply-immediately` options have no effect.

You can also publish RDS for Db2 logs using the following commands: 
+ [`create-db-instance`](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-instance.html)
+ [`restore-db-instance-from-db-snapshot`](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-instance-from-db-snapshot.html)
+ [`restore-db-instance-to-point-in-time`](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-instance-to-point-in-time.html)

**Example**  
The following example creates an RDS for Db2 DB instance with CloudWatch Logs publishing enabled. The `--enable-cloudwatch-logs-exports` value is a JSON array of strings that can include `diag.log`, `notify.log`, `slowquery`, or any combination of them.  
For Linux, macOS, or Unix:  

```
aws rds create-db-instance \
    --db-instance-identifier {{mydbinstance}} \
    --enable-cloudwatch-logs-exports '["diag.log","notify.log","slowquery"]' \
    --db-instance-class {{db.m4.large}} \
    --engine {{db2-se}}
```
For Windows:  

```
aws rds create-db-instance ^
    --db-instance-identifier {{mydbinstance}} ^
    --enable-cloudwatch-logs-exports "[\"diag.log\",\"notify.log\",\"slowquery\"]" ^
    --db-instance-class {{db.m4.large}} ^
    --engine {{db2-se}}
```
When using the Windows command prompt, you must escape double quotes (") in JSON code by prefixing them with a backslash (\\).

**Example**  
The following example modifies an existing RDS for Db2 DB instance to publish log files to CloudWatch Logs. The `--cloudwatch-logs-export-configuration` value is a JSON object. The key for this object is `EnableLogTypes`, and its value is an array of strings that can include `diag.log`, `notify.log`, `slowquery`, or any combination of them.  
For Linux, macOS, or Unix:  

```
aws rds modify-db-instance \
    --db-instance-identifier {{mydbinstance}} \
    --cloudwatch-logs-export-configuration '{"EnableLogTypes":["diag.log","notify.log","slowquery"]}'
```
For Windows:  

```
aws rds modify-db-instance ^
    --db-instance-identifier {{mydbinstance}} ^
    --cloudwatch-logs-export-configuration "{\"EnableLogTypes\":[\"diag.log\",\"notify.log\",\"slowquery\"]}"
```
When using the Windows command prompt, you must escape double quotes (") in JSON code by prefixing them with a backslash (\\).

**Example**  
The following example modifies an existing RDS for Db2 DB instance to disable publishing diagnostic log files to CloudWatch Logs. The `--cloudwatch-logs-export-configuration` value is a JSON object. The key for this object is `DisableLogTypes`, and its value is an array of strings that can include `diag.log`, `notify.log`, `slowquery`, or any combination of them.  
For Linux, macOS, or Unix:  

```
aws rds modify-db-instance \
    --db-instance-identifier {{mydbinstance}} \
    --cloudwatch-logs-export-configuration '{"DisableLogTypes":["diag.log"]}'
```
For Windows:  

```
aws rds modify-db-instance ^
    --db-instance-identifier {{mydbinstance}} ^
    --cloudwatch-logs-export-configuration "{\"DisableLogTypes\":[\"diag.log\"]}"
```
When using the Windows command prompt, you must escape double quotes (") in JSON code by prefixing them with a backslash (\\).