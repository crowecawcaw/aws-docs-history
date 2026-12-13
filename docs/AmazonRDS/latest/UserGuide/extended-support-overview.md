

# Overview of Amazon RDS Extended Support

After the RDS end of standard support date, if you didn't disable RDS Extended Support during the [creation](extended-support-creating-db-instance.md) or [restoration](extended-support-restoring-db-instance.md) of your DB instances and DB clusters, then Amazon RDS will automatically enroll them in RDS Extended Support. You can also prevent automatic enrollment by changing the `EngineLifecycleSupport` parameter on an existing DB instance or DB cluster. Amazon RDS automatically upgrades your DB instance to the last minor version released before the RDS end of standard support date, if you aren't already running that version. Amazon RDS won't upgrade your minor version until *after* the RDS end of standard support date for your major engine version. 

**Important**  
RDS Extended Support applies only to major engine versions. Each minor engine version has its own support dates. The minor version upgrade described in the previous paragraph occurs even if automatic minor version upgrade is turned off for your DB instance. The same applies when the minor version that you run reaches the end of its support.

You can create new databases with major engine versions that have reached the RDS end of standard support date. RDS automatically enrolls these new databases in RDS Extended Support and charges you for this offering. 

If you upgrade to an engine that's still under RDS standard support *before* the RDS end of standard support date, Amazon RDS won't enroll your engine in RDS Extended Support.

If you attempt to restore a snapshot of a database compatible with an engine that's past the RDS end of standard support date but isn't enrolled in RDS Extended Support, then Amazon RDS will attempt to upgrade the snapshot to be compatible with the latest engine version that is still under RDS standard support. If the restore fails, then Amazon RDS will automatically enroll your engine in RDS Extended Support with a version that's compatible with the snapshot. 

You can end enrollment in RDS Extended Support at any time. To end enrollment, you can change the `EngineLifecycleSupport` parameter using the AWS CLI or RDS API. If you disable the enrollment status of a DB instance or DB cluster that is already past its standard support end date, the instance or cluster automatically upgrades to a newer supported major version. The upgrade can start immediately. For more information, see [Behavior at the end of standard support](#extended-support-end-of-standard-support).

You can also upgrade each enrolled engine to a newer engine version that's still under RDS standard support to end enrollment. The end of RDS Extended Support enrollment becomes effective the day that you complete an upgrade to a newer engine version that's still under RDS standard support. 

For more information about the RDS end of standard support dates and the RDS end of Extended Support dates, see [Supported MySQL major versions on Amazon RDS](MySQL.Concepts.VersionMgmt.md#MySQL.Concepts.VersionMgmt.ReleaseCalendar) and [Release calendar for Amazon RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-release-calendar.html#Release.Calendar).

## Behavior at the end of standard support
<a name="extended-support-end-of-standard-support"></a>

What happens to a DB instance or Multi-AZ DB cluster that's running a major engine version at the RDS end of standard support date depends on the value of its `EngineLifecycleSupport` setting. To check the setting, see [Viewing the enrollment of your DB instances or Multi-AZ DB clusters in Amazon RDS Extended Support](extended-support-viewing.md).

`open-source-rds-extended-support` (the default)  
Amazon RDS automatically enrolls the DB instance or Multi-AZ DB cluster in RDS Extended Support. The database engine isn't changed, and there is no downtime. RDS Extended Support charges apply until you upgrade to a major engine version that's under RDS standard support or delete the database. For more information, see [Amazon RDS Extended Support charges](extended-support-charges.md).

`open-source-rds-extended-support-disabled`  
Amazon RDS doesn't delete the DB instance or Multi-AZ DB cluster. Instead, it schedules a required major version upgrade to the latest major engine version that's under RDS standard support. The upgrade appears as a pending maintenance action and can start immediately. A major version upgrade involves downtime. For more information, see [Maintaining a DB instance](USER_UpgradeDBInstance.Maintenance.md).  
If the upgrade fails, for example because of a pre-upgrade check, Amazon RDS rolls the database back to the previous major version, changes `EngineLifecycleSupport` to `open-source-rds-extended-support`, and enrolls the database in RDS Extended Support. RDS Extended Support charges apply until you upgrade. Amazon RDS doesn't retry the upgrade. After you resolve the cause of the failure, upgrade the database yourself.  
You can't create a DB instance or Multi-AZ DB cluster with this setting on a major engine version that's already past the RDS end of standard support date. The request fails.

After the RDS end of Extended Support date, Amazon RDS attempts to upgrade databases that are still running the engine. For more information, see [Your responsibilities](extended-support-responsibilities.md#extended-support-customer-responsibilities).