

# Upgrading a Db2 DB instance to a new major version

You can upgrade an RDS for Db2 DB instance from Db2 `11.5` to Db2 `12.1.5` or later by modifying the DB instance with the AWS Management Console, the AWS Command Line Interface (AWS CLI), or the Amazon RDS API. You can't upgrade to an earlier Db2 `12.1` version, such as `12.1.4`. Amazon RDS doesn't automatically upgrade a DB instance to a new major version. You must modify the DB instance to start the upgrade. A major version upgrade can change how your applications behave, so we recommend that you test it first. To test, restore a DB snapshot to a new DB instance, and then upgrade the new DB instance.

## Before you upgrade
<a name="Db2.Concepts.VersionMgmt.MajorUpgrade.Before"></a>

Amazon RDS doesn't support a major version upgrade of a read replica or of a DB instance that has read replicas. Before you upgrade, do the following:
+ If your DB instance uses the bring your own license (BYOL) model, create a custom DB parameter group in the Db2 `12.1` family, for example `db2-se-12.1`, that contains your IBM Customer ID and your IBM Site ID, and specify it in the upgrade request. For more information, see [Creating a DB parameter group in Amazon RDS](USER_WorkingWithParamGroups.Creating.md) and [Bring your own license (BYOL) for Db2](db2-licensing.md#db2-licensing-options-byol). If your DB instance uses a Db2 license through AWS Marketplace, you don't need to create a DB parameter group.
+ Create a manual DB snapshot of the DB instance. For more information, see [Creating a DB snapshot for a Single-AZ DB instance for Amazon RDS](USER_CreateSnapshot.md).
+ Delete the read replicas of the DB instance. After the upgrade, create the read replicas again.
+ Make sure that no `rdsadmin.rename_database` task is running. If one is running, wait until it completes. To check, connect to the DB instance and list the tasks that are still running. A `rename_database` task that has a `LIFECYCLE` of `IN_PROGRESS` is still running. For more information, see [rdsadmin.get\_task\_status](db2-user-defined-functions.md#db2-udf-get-task-status).

  ```
  db2 "select task_id, task_type, database_name, lifecycle
      from table(rdsadmin.get_task_status(null,null,null))
      where lifecycle = 'IN_PROGRESS'"
  ```

## How the upgrade works
<a name="Db2.Concepts.VersionMgmt.MajorUpgrade.Process"></a>

1. Amazon RDS checks each database for upgrade readiness while the DB instance is still available. This check runs while your databases are active and doesn't interrupt your connections. If a check fails, Amazon RDS stops the upgrade, keeps the DB instance available on Db2 `11.5`, and generates an event that gives the reason.

1. Amazon RDS takes the DB instance offline, switches it to Db2 `12.1`, and upgrades each database.

1. Amazon RDS applies the DB parameter group for Db2 `12.1` and reboots the DB instance once.

1. The DB instance returns to the `available` status.

The DB instance is offline during the database upgrade. The downtime depends on the number and size of your databases. 

## Starting the upgrade
<a name="Db2.Concepts.VersionMgmt.MajorUpgrade.Starting"></a>

In the following examples, replace `{{my-db2-instance}}`, `{{12.1.5.0.sb00000000.r1}}`, and `{{my-db2-12-1-parameter-group}}` with your own values.

For Linux, macOS, or Unix:

The following Linux command upgrades the DB instance to Db2 `12.1`:

```
aws rds modify-db-instance \
    --db-instance-identifier {{my-db2-instance}} \
    --engine-version {{12.1.5.0.sb00000000.r1}} \
    --db-parameter-group-name {{my-db2-12-1-parameter-group}} \
    --allow-major-version-upgrade \
    --apply-immediately
```

For Windows:

The following Windows command upgrades the DB instance to Db2 `12.1`:

```
aws rds modify-db-instance ^
    --db-instance-identifier {{my-db2-instance}} ^
    --engine-version {{12.1.5.0.sb00000000.r1}} ^
    --db-parameter-group-name {{my-db2-12-1-parameter-group}} ^
    --allow-major-version-upgrade ^
    --apply-immediately
```

After you run the command, Amazon RDS changes the DB instance status to `upgrading`, and then to `available` when the major version upgrade completes. To check the status, run the following command:

```
aws rds describe-db-instances \
    --db-instance-identifier {{my-db2-instance}} \
    --query "DBInstances[0].DBInstanceStatus"
```
+ `{{my-db2-instance}}`: the identifier of your DB instance.
+ `{{12.1.5.0.sb00000000.r1}}`: the Db2 `12.1` engine version to upgrade to. It must be `12.1.5` or later. To see the versions that a DB instance can upgrade to, run the [describe-db-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-engine-versions.html) command and check `ValidUpgradeTarget` in the output.
+ `{{my-db2-12-1-parameter-group}}`: the name of your Db2 `12.1` DB parameter group. Include this option for a BYOL DB instance. Omit it for a DB instance that uses a Db2 license through AWS Marketplace.

## After the upgrade
<a name="Db2.Concepts.VersionMgmt.MajorUpgrade.After"></a>
+ Test your applications and workload on Db2 12.1.
+ Update your Db2 client to the same Db2 version as your DB instance.
+ To return to Db2 `11.5`, restore the DB snapshot that you took before the upgrade. The restored DB instance has the data as of the time of the snapshot, so Amazon RDS doesn't keep any changes that you made to the databases on Db2 `12.1`. Amazon RDS doesn't support downgrading a DB instance in place. 