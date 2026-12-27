

# Aurora MySQL database engine updates 2026-12-23 (version 3.14.1, compatible with MySQL 8.0.46)

<a name="3141"></a>

<a name="3.14.1"></a>

**Version:** 3.14.1

Aurora MySQL 3.14.1 is now generally available and is compatible with MySQL 8.0.46. For more information about the community changes, see [MySQL 8.0 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/) on the MySQL website.

For details of the new features in Aurora MySQL version 3, see [Aurora MySQL version 3 compatible with MySQL 8.0](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.MySQL80.html).

For differences between Aurora MySQL version 3 and Aurora MySQL version 2, see [Comparison of Aurora MySQL version 2 and Aurora MySQL version 3](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Compare-v2-v3.html).

For a comparison of Aurora MySQL version 3 and MySQL 8.0 Community Edition, see [Comparison of Aurora MySQL version 3 and MySQL 8.0 Community Edition](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Compare-80-v3.html) in the *Amazon Aurora User Guide*.

You can upgrade from any currently supported Aurora MySQL version 2 cluster to an Aurora MySQL version 3.14.1 cluster in one of three ways: perform an in-place upgrade using [Zero Downtime Patching (ZDP)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Updates.ZDP.html), restore a snapshot, or initiate a managed blue/green upgrade using [Amazon RDS Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments-overview.html).

For information about planning an upgrade to Aurora MySQL version 3, see [Planning a major version upgrade for an Aurora MySQL cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Updates.MajorVersionUpgrade.html#AuroraMySQL.Upgrading.Planning). For more information about upgrades, see [Upgrading Aurora MySQL DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Updates.Upgrading.html) in the *Amazon Aurora User Guide*.

For troubleshooting information, see [Troubleshooting for Aurora MySQL in-place upgrade](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Updates.MajorVersionUpgrade.html#AuroraMySQL.Upgrading.Troubleshooting) in the *Amazon Aurora User Guide*.

If you have any questions or concerns, Support is available on the community forums and through [Support](https://aws.amazon.com/support). For more information, see [Maintaining an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.Maintenance.html) in the *Amazon Aurora User Guide*.

## Improvements
<a name="AuroraMySQL.Updates.3141.Improvements"></a>

### Security fixes
<a name="AuroraMySQL.Updates.3141.SecurityFixes"></a>

This release includes fixes for the following high severity CVEs. Each CVE ID links to its record on the CVE website:
+ [CVE-2026-92392](https://www.cve.org/CVERecord?id=CVE-2026-92392)
+ [CVE-2026-101775](https://www.cve.org/CVERecord?id=CVE-2026-101775)
+ [CVE-2026-101785](https://www.cve.org/CVERecord?id=CVE-2026-101785)
+ [CVE-2026-101796](https://www.cve.org/CVERecord?id=CVE-2026-101796)
+ [CVE-2026-114949](https://www.cve.org/CVERecord?id=CVE-2026-114949)
+ [CVE-2026-114950](https://www.cve.org/CVERecord?id=CVE-2026-114950)
+ [CVE-2026-114951](https://www.cve.org/CVERecord?id=CVE-2026-114951)
+ [CVE-2026-127428](https://www.cve.org/CVERecord?id=CVE-2026-127428)

This release includes fixes for the following medium severity CVEs. Each CVE ID links to its record on the CVE website:
+ [CVE-2026-114953](https://www.cve.org/CVERecord?id=CVE-2026-114953)

### Availability improvements
<a name="AuroraMySQL.Updates.3141.AvailabilityImprovements"></a>
+ Fixed an issue where a race between the binary log dump and purge threads could cause repeated database restarts on DB clusters with Enhanced binlog enabled.
+ Fixed an issue that could cause a DB instance with enhanced binlog enabled to restart when a connection was killed during commit.
+ Fixed an issue that could cause a DB instance with enhanced binlog and GTID enabled to restart after a transaction that modified an InnoDB temporary table.
+ Fixed an issue that can cause reader instances to restart during read queries using a backward index scan.

### General improvements
<a name="AuroraMySQL.Updates.3141.GeneralImprovements"></a>
+ Fixed an issue where binary log rotation could fail to complete on a binlog replica with enhanced binlog enabled, causing replication to stop making progress.