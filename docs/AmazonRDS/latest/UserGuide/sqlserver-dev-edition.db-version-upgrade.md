

# Applying database version upgrades

RDS for SQL Server Developer Edition supports both minor and major version upgrades using custom engine versions (CEVs). Upgrading requires creating a new CEV with the latest Cumulative Update (CU) and applying it to your instance. Database version upgrades for SQL Server Developer Edition involve the following steps:

## Understanding major and minor versions
<a name="sqlserver-dev-edition.db-version-upgrade.major-minor"></a>

A major version represents a full release of Microsoft SQL Server. Each major version introduces new features, significant changes in functionality or performance characteristics, and engine-level changes that might not be backward-compatible with existing applications.

The following table shows the major versions:


| SQL Server release | Example engine version | 
| --- | --- | 
| SQL Server 2025 Enterprise Developer Edition | 17.00.4045.5 | 
| SQL Server 2025 Standard Developer Edition | 17.00.4045.5 | 
| SQL Server 2022 Developer Edition | 16.00.4215.2 | 
| SQL Server 2019 Developer Edition | 15.00.4455.2 | 

## Minor versions (cumulative updates)
<a name="sqlserver-dev-edition.db-version-upgrade.minor-versions"></a>

A minor version represents a Cumulative Update (CU) released by Microsoft within a given major version. Minor version upgrades include security patches, bug fixes, and engine improvements.

For example, within SQL Server 2022 (major version 16.00), the following are minor versions:
+ 16.00.4255.1 (CU25)
+ 16.00.4215.2 (CU21)

Before performing a version upgrade, review the following resources to understand potential impacts and best practices:
+ [Considerations for upgrading the SQL Server DB engine](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.SQLServer.Considerations.html) – Covers compatibility levels, deprecated features, collation changes, linked servers, and other factors that might affect your workloads after an upgrade.
+ [Testing an upgrade](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.SQLServer.UpgradeTesting.html) – Describes how to test a major version upgrade on a snapshot restore before applying it to your production instance, helping you identify issues without impacting live workloads.

## Verify current engine version and identify target version
<a name="sqlserver-dev-edition.db-version-upgrade.verify"></a>

Identify the engine version that you want to upgrade to. For the SQL Server versions that are available on Amazon RDS, see [Supported versions](sqlserver-dev-edition.md#sqlserver-dev-edition.supported-versions).

An engine version is a valid upgrade target only after you create a CEV for it in the same account and AWS Region. Create the CEV first, and then confirm that it's a valid upgrade target.

## Create a new custom engine version
<a name="sqlserver-dev-edition.db-version-upgrade.create-cev"></a>

Obtain and upload the installation media for the target version, and then create a new CEV. For more information, see [Creating a custom engine version for RDS for SQL Server](sqlserver-dev-edition.creating-cev.md).

After the new CEV is available, confirm that it's a valid upgrade target for your current CEV.

### AWS CLI
<a name="sqlserver-dev-edition.db-version-upgrade.create-cev.CLI"></a>

Use the [describe-db-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-engine-versions.html) command.

```bash
aws rds describe-db-engine-versions \
    --engine sqlserver-dev-ee \
    --engine-version {{17.00.4075.5.my-dev-cev}} \
    --include-all \
    --region us-west-2 \
    --query "DBEngineVersions[0].ValidUpgradeTarget[*].{EngineVersion:EngineVersion,IsMajorVersionUpgrade:IsMajorVersionUpgrade}" \
    --output table
```

The command returns output similar to the following example:

```
--------------------------------------------------------
|               DescribeDBEngineVersions               |
+----------------------------+-------------------------+
|        EngineVersion       |  IsMajorVersionUpgrade  |
+----------------------------+-------------------------+
|  17.00.5005.3.my-target-cev|  False                  |
+----------------------------+-------------------------+
```

### PowerShell
<a name="sqlserver-dev-edition.db-version-upgrade.create-cev.PS"></a>

Use the [Get-RDSDBEngineVersion](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-RDSDBEngineVersion.html) cmdlet.

```powershell
(Get-RDSDBEngineVersion `
    -Engine sqlserver-dev-ee `
    -EngineVersion {{17.00.4075.5.my-dev-cev}} `
    -IncludeAll $true `
    -Region us-west-2).ValidUpgradeTarget |
    Select-Object EngineVersion, IsMajorVersionUpgrade
```

The cmdlet returns output similar to the following example:

```
EngineVersion              IsMajorVersionUpgrade
-------------              ---------------------
17.00.5005.3.my-target-cev                 False
```

In this output, `IsMajorVersionUpgrade` is `False` for a minor version upgrade and `True` for a major version upgrade. If your new CEV isn't listed, verify that its status is `available`.

## Apply the version upgrade
<a name="sqlserver-dev-edition.db-version-upgrade.apply"></a>

Apply the upgrade by modifying the DB instance to use the new CEV. By default, the upgrade happens during the next maintenance window. A major version upgrade also requires that you explicitly allow it.

### Console
<a name="sqlserver-dev-edition.db-version-upgrade.apply.console"></a>

**To upgrade the engine version of a DB instance**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Databases**, and then choose the DB instance that you want to upgrade.

1. Choose **Modify**.

1. Under **Settings**, for **DB engine version**, choose the new CEV.

1. Choose **Continue**.

1. Under **Summary of modifications**, verify the new **Engine version**.

1. For **When to apply modifications**, choose **Apply during the next scheduled maintenance window** or **Apply immediately**.

1. Choose **Modify DB instance**.

### AWS CLI
<a name="sqlserver-dev-edition.db-version-upgrade.apply.cli"></a>

Use the [modify-db-instance](https://docs.aws.amazon.com/cli/latest/reference/rds/modify-db-instance.html) command. The following example applies a minor version upgrade immediately.

```bash
aws rds modify-db-instance \
    --db-instance-identifier {{my-dev-sqlserver}} \
    --engine-version {{17.00.5005.3.my-target-cev}} \
    --apply-immediately \
    --region us-west-2
```

To apply the upgrade during the next maintenance window, omit `--apply-immediately`. For a major version upgrade, also include `--allow-major-version-upgrade`.

### PowerShell
<a name="sqlserver-dev-edition.db-version-upgrade.apply.PS"></a>

Use the [Edit-RDSDBInstance](https://docs.aws.amazon.com/powershell/latest/reference/items/Edit-RDSDBInstance.html) cmdlet. The following example applies a minor version upgrade immediately.

```powershell
Edit-RDSDBInstance `
    -DBInstanceIdentifier {{my-dev-sqlserver}} `
    -EngineVersion {{17.00.5005.3.my-target-cev}} `
    -ApplyImmediately $true `
    -Region us-west-2
```

To apply the upgrade during the next maintenance window, omit `-ApplyImmediately`. For a major version upgrade, also include `-AllowMajorVersionUpgrade $true`.