

# Working with SQL Server Developer Edition on RDS for SQL Server

SQL Server Developer Edition is a free edition of SQL Server, licensed only for development and testing. RDS for SQL Server supports two Developer Edition variants:
+ **Enterprise Developer Edition (`sqlserver-dev-ee`)** includes all SQL Server Enterprise Edition features. It's available for SQL Server 2019, 2022, and 2025, and it supports Single-AZ and Multi-AZ deployments.
+ **Standard Developer Edition (`sqlserver-dev-se`)** includes all SQL Server Standard Edition features. It's available starting with SQL Server 2025, and it supports only Single-AZ deployments.

To create a Developer Edition DB instance, you provide your own installation media and create a custom engine version (CEV) from it.

With RDS for SQL Server, you can also use Bring Your Own Media (BYOM) for Standard Edition and Enterprise Edition. BYOM is for production workloads that use your own SQL Server licenses. For feature differences, see [Differences between Developer Edition and BYOM](sqlserver-byom-comparison.md).

## Benefits
<a name="sqlserver-dev-edition.benefits"></a>

With RDS for SQL Server Developer Edition, you can:
+ **Reduce development and test costs.** You pay only for AWS infrastructure. There's no SQL Server licensing fee.
+ **Match your production edition.** Test against Enterprise Edition or Standard Edition features, so your non-production environments behave like production.
+ **Offload database management.** Amazon RDS handles backups, patching, and monitoring.
+ **Test high availability.** Use Multi-AZ deployments to test automatic failover. (Multi-AZ is available for Enterprise Developer Edition only.)

## Region availability
<a name="sqlserver-dev-edition.regions"></a>

RDS for SQL Server Developer Edition is available in the following AWS Regions:
+ US East (Ohio)
+ US East (N. Virginia)
+ US West (N. California)
+ US West (Oregon)
+ Africa (Cape Town)
+ Asia Pacific (Hong Kong)
+ Asia Pacific (Taipei)
+ Asia Pacific (Hyderabad)
+ Asia Pacific (Jakarta)
+ Asia Pacific (Malaysia)
+ Asia Pacific (Melbourne)
+ Asia Pacific (Mumbai)
+ Asia Pacific (New Zealand)
+ Asia Pacific (Osaka)
+ Asia Pacific (Seoul)
+ Asia Pacific (Singapore)
+ Asia Pacific (Sydney)
+ Asia Pacific (Thailand)
+ Asia Pacific (Tokyo)
+ Canada (Central)
+ Canada West (Calgary)
+ China (Beijing)
+ China (Ningxia)
+ Europe (Frankfurt)
+ Europe (Zurich)
+ Europe (Ireland)
+ Europe (London)
+ Europe (Milan)
+ Europe (Paris)
+ Europe (Spain)
+ Europe (Stockholm)
+ Israel (Tel Aviv)
+ Mexico (Central)
+ South America (São Paulo)
+ AWS GovCloud (US-East)
+ AWS GovCloud (US-West)

## Licensing and usage
<a name="sqlserver-dev-edition.licensing"></a>

SQL Server Developer Edition is licensed by Microsoft for development and test environments only. You cannot use Developer Edition as a production server. When you use SQL Server Developer Edition on Amazon RDS, you are responsible for complying with Microsoft's SQL Server Developer Edition licensing terms. You pay only for the AWS infrastructure costs - there is no additional SQL Server licensing fee. For pricing details, see [RDS for SQL Server pricing](https://aws.amazon.com/rds/sqlserver/pricing/).

**Note**  
You can change the license model when you do a snapshot restore. For more information, see [Microsoft SQL Server considerations](USER_RestoreFromSnapshot.md#USER_RestoreFromSnapshot.MSSQL).

## Prerequisites
<a name="sqlserver-dev-edition.prerequisites"></a>

Before using SQL Server Developer Edition on RDS for SQL Server, ensure you have the following requirements:
+ You must obtain the installation binaries directly from Microsoft and ensure compliance with Microsoft's licensing terms.
+ You must have access to use the following resources to create a Developer Edition DB instance:
  + AWS account with `AmazonRDSFullAccess` and `s3:GetObject` permissions.
+ An Amazon S3 bucket is required for storing installation media. You will need an ISO and cumulative update file to upload to the Amazon S3 bucket as part of CEV creation. For more information, see [Upload installation media to Amazon S3](sqlserver-dev-edition.preparing.md#sqlserver-dev-prepare-upload).
+ All installation media files must reside within the same Amazon S3 bucket and the same folder path within that Amazon S3 bucket in the same Region where the custom engine version is created.

### Supported versions
<a name="sqlserver-dev-edition.supported-versions"></a>

Amazon RDS adds support for newer cumulative updates (CUs) over time. Developer Edition on RDS for SQL Server supports the following versions. For the supported CUs for each version, see the table in [Prepare SQL Server Developer Edition installation media](sqlserver-dev-edition.preparing.md#sqlserver-dev-prepare-media), or use the commands later in this section.
+ SQL Server 2025 – Developer Edition (Enterprise Edition capabilities)
+ SQL Server 2025 – Developer Edition (Standard Edition capabilities)
+ SQL Server 2022
+ SQL Server 2019

**Note**  
Starting with SQL Server 2025, Amazon RDS supports two Developer Edition engine types:  
`sqlserver-dev-ee` – includes all Enterprise Edition features, licensed for non-production use only.
`sqlserver-dev-se` – new in SQL Server 2025, includes all Standard Edition features, licensed for non-production use only.
For 2025 SQL Server, Multi-AZ is supported only for Enterprise Developer Edition (`sqlserver-dev-ee`) and not for Standard Developer Edition (`sqlserver-dev-se`).  
For more information about SQL Server Developer Edition variants, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025?view=sql-server-ver17) in the Microsoft documentation.

Engine versions with the status `requires-custom-engine-version` are the templates that you can use to create a CEV. They show which SQL Server versions you can import.

List the supported engine versions by using the [AWS CLI](https://aws.amazon.com/cli/), [AWS Tools for PowerShell](https://aws.amazon.com/powershell/), or the [Amazon RDS API](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html). The AWS CLI and AWS Tools for PowerShell come preinstalled in [AWS CloudShell](https://aws.amazon.com/cloudshell/).

#### AWS CLI
<a name="sqlserver-dev-edition.supported-versions.CLI"></a>

To list the supported engine versions, use the [describe-db-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-engine-versions.html) command.

For Developer Edition (Enterprise Edition capabilities):

```bash
aws rds describe-db-engine-versions \
    --engine sqlserver-dev-ee \
    --query "DBEngineVersions[?Status=='requires-custom-engine-version'].{DBEngineDescription:DBEngineDescription,DBEngineVersionDescription:DBEngineVersionDescription,DBParameterGroupFamily:DBParameterGroupFamily}" \
    --output table
```

For Developer Edition (Standard Edition capabilities):

```bash
aws rds describe-db-engine-versions \
    --engine sqlserver-dev-se \
    --query "DBEngineVersions[?Status=='requires-custom-engine-version'].{DBEngineDescription:DBEngineDescription,DBEngineVersionDescription:DBEngineVersionDescription,DBParameterGroupFamily:DBParameterGroupFamily}" \
    --output table
```

The command returns output similar to the following example, which shows the first few versions for Enterprise Edition capabilities:

```
----------------------------------------------------------------------------------------------------------------------
|                                              DescribeDBEngineVersions                                              |
+-----------------------------------------------------+-----------------------------------+--------------------------+
|                 DBEngineDescription                 |     DBEngineVersionDescription    |  DBParameterGroupFamily  |
+-----------------------------------------------------+-----------------------------------+--------------------------+
|  Microsoft SQL Server Enterprise Developer Edition  |  SQL Server 2019 15.00.4455.2.v1  |  sqlserver-dev-ee-15.0   |
|  Microsoft SQL Server Enterprise Developer Edition  |  SQL Server 2022 16.00.4215.2.v1  |  sqlserver-dev-ee-16.0   |
|  Microsoft SQL Server Enterprise Developer Edition  |  SQL Server 2025 17.00.4045.5.v1  |  sqlserver-dev-ee-17.0   |
|  ...                                                |  ...                              |  ...                     |
+-----------------------------------------------------+-----------------------------------+--------------------------+
```

#### PowerShell
<a name="sqlserver-dev-edition.supported-versions.PS"></a>

To list the supported engine versions, use the [Get-RDSDBEngineVersion](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-RDSDBEngineVersion.html) cmdlet.

For Developer Edition (Enterprise Edition capabilities):

```powershell
Get-RDSDBEngineVersion -Engine sqlserver-dev-ee |
    Where-Object Status -eq 'requires-custom-engine-version' |
    Select-Object DBEngineDescription, DBEngineVersionDescription, DBParameterGroupFamily
```

For Developer Edition (Standard Edition capabilities):

```powershell
Get-RDSDBEngineVersion -Engine sqlserver-dev-se |
    Where-Object Status -eq 'requires-custom-engine-version' |
    Select-Object DBEngineDescription, DBEngineVersionDescription, DBParameterGroupFamily
```

The cmdlet returns output similar to the following example, which shows the first few versions for Enterprise Edition capabilities:

```
DBEngineDescription                               DBEngineVersionDescription      DBParameterGroupFamily
-------------------                               --------------------------      ----------------------
Microsoft SQL Server Enterprise Developer Edition SQL Server 2019 15.00.4455.2.v1 sqlserver-dev-ee-15.0
Microsoft SQL Server Enterprise Developer Edition SQL Server 2022 16.00.4215.2.v1 sqlserver-dev-ee-16.0
Microsoft SQL Server Enterprise Developer Edition SQL Server 2025 17.00.4045.5.v1 sqlserver-dev-ee-17.0
...
```

## Limitations
<a name="sqlserver-dev-edition.limitations"></a>

The following limitations apply to SQL Server Developer Edition on Amazon RDS:
+ Supported instance classes vary by SQL Server version. For the current list, see [DB instance class support for Microsoft SQL Server](SQLServer.Concepts.General.InstanceClasses.md), or use the [describe-orderable-db-instance-options](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-orderable-db-instance-options.html) AWS CLI command or the [Get-RDSOrderableDBInstanceOption](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-RDSOrderableDBInstanceOption.html) AWS Tools for PowerShell cmdlet.
+ Amazon RDS doesn't support read replicas for this edition.
+ For SQL Server 2025, Multi-AZ is available only for Developer Edition (Enterprise Edition capabilities) (`sqlserver-dev-ee`).
+ You must provide and manage your own SQL Server installation media.
+ You can't share custom engine versions for SQL Server Developer Edition (`sqlserver-dev-ee` and `sqlserver-dev-se`) across Regions or accounts.