

# Creating an RDS for SQL Server Developer Edition DB instance

Launching a Developer Edition instance on RDS for SQL Server is a two-step process. First, create a custom engine version (CEV). For more information, see [Creating a custom engine version for RDS for SQL Server](sqlserver-dev-edition.creating-cev.md). After your CEV is in the `available` state, you can create Amazon RDS DB instances that use it. You can create both single-AZ and Multi-AZ instances from the same CEV.

**Key differences for Developer Edition instance creation**


| Parameter | Developer Edition value | 
| --- | --- | 
| `--engine` (AWS CLI)<br />`-Engine` (PowerShell) | `sqlserver-dev-ee` (Enterprise Edition capabilities) or `sqlserver-dev-se` (Standard Edition capabilities, SQL Server 2025 only) | 
| `--engine-version` (AWS CLI)<br />`-EngineVersion` (PowerShell) | Custom engine version (for example, `17.00.4075.5.cev-dev-ss2025-cu8`) | 
| `--license-model` (AWS CLI)<br />`-LicenseModel` (PowerShell) | `bring-your-own-license` | 
| `--multi-az` (AWS CLI)<br />`-MultiAZ $true` (PowerShell) | (Optional) Creates a Multi-AZ deployment. | 

Create the DB instance by using the AWS Management Console, the [AWS CLI](https://aws.amazon.com/cli/), [AWS Tools for PowerShell](https://aws.amazon.com/powershell/), or the [Amazon RDS API](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html). The AWS CLI and AWS Tools for PowerShell come preinstalled in [AWS CloudShell](https://aws.amazon.com/cloudshell/).

## Console
<a name="sqlserver-dev-edition.creating-instance.CON"></a>

To create a SQL Server Developer Edition DB instance using the AWS Management Console:

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Databases**, and then choose **Create database**.

1. On the **Create database** page, do the following:

   1. Under **Engine options**, for **Engine type**, choose **Microsoft SQL Server**.

   1. For **Choose a database creation method**, choose **Full configuration**.

   1. Under **Settings**, for **Database management type**, choose **Amazon RDS**.

   1. For **Edition**, choose one of the following:
      + **SQL Server Developer Edition** – Provides Enterprise Edition capabilities. Corresponds to the `sqlserver-dev-ee` engine.
      + **SQL Server Standard Developer Edition** – Provides Standard Edition capabilities. Corresponds to the `sqlserver-dev-se` engine. Available for SQL Server 2025 only.

      For Developer editions, **License** is **Not applicable**.

   1. For **Custom engine version**, choose the CEV that you created (for example, `{{17.00.4075.5.cev-dev-ss2025-cu8}}`).
**Note**  
Only CEVs in the `available` state appear in the list. If your CEV is not listed, verify its status. For more information, see [Creating a custom engine version for RDS for SQL Server](sqlserver-dev-edition.creating-cev.md).

   1. For **DB instance identifier**, enter a unique name for your DB instance.

   1. Under **Credentials Settings**, for **Master username**, enter a name for the master user. For **Credentials management**, choose **Managed in AWS Secrets Manager**.

   1. (Optional) To create a Multi-AZ deployment, under **Availability & durability**, for **Multi-AZ deployment**, choose **Yes (Mirroring / Always On)**. For SQL Server 2025, Multi-AZ is available only for Enterprise Developer Edition.

   1. Configure **DB instance class**, **Storage**, **Connectivity**, and other settings as needed. For more information, see [Creating a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html#USER_CreateDBInstance.Creating).

1. Choose **Create database**.

## AWS CLI
<a name="sqlserver-dev-edition.creating-instance.CLI"></a>

Use the [create-db-instance](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-instance.html) command.

```bash
aws rds create-db-instance \
    --db-instance-identifier {{my-dev-sqlserver}} \
    --db-instance-class db.m8i.xlarge \
    --engine sqlserver-dev-ee \
    --engine-version {{17.00.4075.5.cev-dev-ss2025-cu8}} \
    --allocated-storage {{200}} \
    --storage-type gp3 \
    --master-username {{admin}} \
    --manage-master-user-password \
    --license-model bring-your-own-license \
    --vpc-security-group-ids {{sg-0123456789abcdef0}} \
    --db-subnet-group-name {{my-db-subnet-group}} \
    --backup-retention-period {{7}} \
    --region us-west-2
```

This example uses `--manage-master-user-password` to store the master user password in AWS Secrets Manager. For more information, see [Password management with Amazon RDS and AWS Secrets Manager](rds-secrets-manager.md).

To set your own password instead, replace `--manage-master-user-password` with the following:

```bash
--master-user-password {{password}}
```

**Note**  
For Developer Edition (Standard Edition capabilities), use `--engine sqlserver-dev-se` with a `sqlserver-dev-se` CEV version.

## PowerShell
<a name="sqlserver-dev-edition.creating-instance.PS"></a>

Use the [New-RDSDBInstance](https://docs.aws.amazon.com/powershell/latest/reference/items/New-RDSDBInstance.html) cmdlet.

```powershell
New-RDSDBInstance `
    -DBInstanceIdentifier {{my-dev-sqlserver}} `
    -DBInstanceClass db.m8i.xlarge `
    -Engine sqlserver-dev-ee `
    -EngineVersion {{17.00.4075.5.cev-dev-ss2025-cu8}} `
    -AllocatedStorage {{200}} `
    -StorageType gp3 `
    -MasterUsername {{admin}} `
    -ManageMasterUserPassword $true `
    -LicenseModel bring-your-own-license `
    -VpcSecurityGroupId {{sg-0123456789abcdef0}} `
    -DBSubnetGroupName {{my-db-subnet-group}} `
    -BackupRetentionPeriod {{7}} `
    -Region us-west-2
```

This example uses `-ManageMasterUserPassword $true` to store the master user password in AWS Secrets Manager. For more information, see [Password management with Amazon RDS and AWS Secrets Manager](rds-secrets-manager.md).

To set your own password instead, replace `-ManageMasterUserPassword $true` with the following:

```powershell
-MasterUserPassword {{password}}
```

**Note**  
For Developer Edition (Standard Edition capabilities), use `-Engine sqlserver-dev-se` with a `sqlserver-dev-se` CEV version.