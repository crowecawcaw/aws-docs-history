

# Overview of Amazon RDS Extended Support

After the Aurora end of standard support date, if you didn't disable RDS Extended Support during the [creation](extended-support-creating-db-instance.md) or [restoration](extended-support-restoring-db-instance.md) of your DB instances and DB clusters, then Amazon Aurora will automatically enroll them in RDS Extended Support. You can also prevent automatic enrollment by changing the `EngineLifecycleSupport` parameter on an existing DB instance or DB cluster. Aurora automatically upgrades your DB instance to the last minor version released before the Aurora end of standard support date, if you aren't already running that version. Amazon Aurora won't upgrade your minor version until *after* the Aurora end of standard support date for your major engine version. 

You can create new databases with major engine versions that have reached the Aurora end of standard support date. Aurora automatically enrolls these new databases in RDS Extended Support and charges you for this offering. 

If you upgrade to an engine that's still under Aurora standard support *before* the Aurora end of standard support date, Amazon Aurora won't enroll your engine in RDS Extended Support.

If you attempt to restore a snapshot of a database compatible with an engine that's past the Aurora end of standard support date but isn't enrolled in RDS Extended Support, then Amazon Aurora will attempt to upgrade the snapshot to be compatible with the latest engine version that is still under Aurora standard support. If the restore fails, then Amazon Aurora will automatically enroll your engine in RDS Extended Support with a version that's compatible with the snapshot. 

You can end enrollment in RDS Extended Support at any time. To end enrollment, you can change the `EngineLifecycleSupport` parameter using the AWS CLI or RDS API. If you disable the enrollment status of a DB instance or DB cluster that is already past its standard support end date, the instance or cluster automatically upgrades to a newer supported major version. The upgrade is scheduled as a pending maintenance action and applied during the next maintenance window, or earlier if you apply the action. For more information, see [Behavior at the end of standard support](#extended-support-end-of-standard-support).

You can also upgrade each enrolled engine to a newer engine version that's still under Aurora standard support to end enrollment. The end of RDS Extended Support enrollment becomes effective the day that you complete an upgrade to a newer engine version that's still under Aurora standard support. 

For more information about the Aurora end of standard support dates and the RDS end of Extended Support dates, see [Release calendar for Aurora MySQL major versions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraMySQLReleaseNotes/AuroraMySQL.release-calendars.html#AuroraMySQL.release-calendars.major) and [Release calendar for Aurora PostgreSQL major versions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraPostgreSQLReleaseNotes/aurorapostgresql-release-calendar.html#aurorapostgresql.major.versions.supported).

## Behavior at the end of standard support
<a name="extended-support-end-of-standard-support"></a>

What happens to an Aurora DB cluster or global cluster that's running a major engine version at the Aurora end of standard support date depends on the value of its `EngineLifecycleSupport` setting. To check the setting, see [Viewing the enrollment of your Aurora DB clusters or global clusters in Amazon RDS Extended Support](extended-support-viewing.md).

`open-source-rds-extended-support` (the default)  
Amazon Aurora automatically enrolls the DB cluster in RDS Extended Support. The database engine isn't changed, and there is no downtime. RDS Extended Support charges apply until you upgrade to a major engine version that's under Aurora standard support or delete the database. For more information, see [Amazon RDS Extended Support charges](extended-support-charges.md).

`open-source-rds-extended-support-disabled`  
Amazon Aurora doesn't delete the DB cluster. Instead, it schedules a required major version upgrade to the next major engine version that's under Aurora standard support. The upgrade appears as a pending maintenance action and is applied during the next maintenance window, or earlier if you apply the action yourself. A major version upgrade involves downtime and creates a pre-upgrade snapshot. For more information, see [Maintaining an Amazon Aurora DB cluster](USER_UpgradeDBInstance.Maintenance.md).  
If the upgrade fails, for example because of a pre-upgrade check, Amazon Aurora rolls the database back to the previous major version, changes `EngineLifecycleSupport` to `open-source-rds-extended-support`, and enrolls the database in RDS Extended Support. RDS Extended Support charges apply until you upgrade. Amazon Aurora doesn't retry the upgrade. After you resolve the cause of the failure, upgrade the database yourself.  
You can't create an Aurora DB cluster or global cluster with this setting on a major engine version that's already past the Aurora end of standard support date. The request fails.

After the RDS end of Extended Support date, Amazon Aurora attempts to upgrade databases that are still running the engine. For more information, see [Your responsibilities](extended-support-responsibilities.md#extended-support-customer-responsibilities).