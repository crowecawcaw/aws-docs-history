

# Backup appliance software updates and patching

AWS manages updates for the appliance software, including patching. You manage updates for the agents on your application hosts. For agent updates, see [Upgrading backup agents](backup-agents-upgrade.md).

## AWS managed updates
<a name="appliance-updates-managed"></a>

AWS Backup automatically pushes appliance software updates and patches. Updates roll out one node at a time so that the appliance stays available during the update.

You cannot set a maintenance window for appliance updates.

## The 90-day rule
<a name="appliance-updates-90-day"></a>

You must keep the appliance within the update compliance window. If the appliance doesn't install a required software update for 90 days, its management status changes to `SUSPENDED`. New backups, copies to the appliance, and resource syncs stop until the update installs. For what still works and how to recover, see [Monitoring backup appliance status and health](appliance-monitor.md).

## Update failures
<a name="appliance-updates-failures"></a>

How AWS Backup handles an update failure depends on its cause:
+ AWS retries failures caused by internal errors until they succeed.
+ Failures caused by hardware or your configuration set the appliance's health status to `WARNING`, with a notification that gives the reason. You must remediate, after which AWS resumes the update.

To get alerted when an appliance has a problem, including a failed update, create a CloudWatch alarm on the `HealthStatusCritical` or `HealthStatusWarning` metric. See [Backup appliance metrics](cloudwatch.md#cloudwatch-appliance-metrics).