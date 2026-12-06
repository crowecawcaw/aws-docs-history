

# Log rotation and retention for MariaDB

When logging is enabled, Amazon RDS rotates table logs or deletes log files at regular intervals. This measure is a precaution to reduce the possibility of a large log file either blocking database use or affecting performance.

The MariaDB slow query log, error log, and the general log file sizes are constrained to no more than 2 percent of the allocated storage space for a DB instance. To maintain this threshold, logs are automatically rotated every hour and log files older than 24 hours are removed. If the combined log file size exceeds the threshold after removing old log files, then Amazon RDS deletes the oldest log files until the log file size no longer exceeds the threshold.

Amazon RDS deletes these log files even if it hasn't published them to CloudWatch Logs yet. If you publish the log type to CloudWatch Logs, you receive [RDS-EVENT-0610](USER_Events.Messages.md#RDS-EVENT-0610) when Amazon RDS deletes an unpublished file at the end of its retention period. You receive [RDS-EVENT-0611](USER_Events.Messages.md#RDS-EVENT-0611) when Amazon RDS deletes an unpublished file to keep the log files within 2 percent of the allocated storage.

To reduce this risk, do the following:
+ Log only the events that you need. For example, turn off `general_log` or increase `long_query_time`.
+ Increase the allocated storage for the DB instance.

Audit log files don't count toward the 2 percent threshold. The MariaDB Audit Plugin rotates them itself. When a file reaches `SERVER_AUDIT_FILE_ROTATE_SIZE`, the plugin starts a new file and keeps the number of rotated files set by `SERVER_AUDIT_FILE_ROTATIONS`. It then deletes the oldest file, even if Amazon RDS hasn't published it to CloudWatch Logs yet, and you don't receive an event. To keep audit log files until they're published, limit the audited events with `SERVER_AUDIT_EVENTS`, or increase `SERVER_AUDIT_FILE_ROTATE_SIZE` or `SERVER_AUDIT_FILE_ROTATIONS`. Audit log files use the allocated storage of the DB instance, so if you increase these values, make sure that the DB instance has enough free storage to hold the audit log files. For more information, see [Audit Plugin option settings](Appendix.MariaDB.Options.md#Appendix.MariaDB.Options.AuditPlugin.Options).

If you remove the MariaDB Audit Plugin, Amazon RDS deletes all audit log files on the DB instance, including files that it hasn't published to CloudWatch Logs yet. If audit logs are still published to CloudWatch Logs at that point, you receive [RDS-EVENT-0611](USER_Events.Messages.md#RDS-EVENT-0611) for each unpublished file, even though the files weren't deleted because of storage.

Amazon RDS rotates IAM database authentication error log files larger than 10 MB. Amazon RDS removes IAM database authentication error log files that are older than five days or larger than 100 MB.