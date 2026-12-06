

# Creating a custom engine version for RDS for SQL Server

A custom engine version (CEV) for RDS for SQL Server consists of your SQL Server Developer Edition installation media imported into Amazon RDS. It is necessary to upload the base ISO installer and cumulative update files (.exe) to your Amazon S3 bucket. Once uploaded, you should provide the Amazon S3 location to RDS for it to download, validate, and subsequently create your CEV.

Create a CEV by using the AWS Management Console, the [AWS CLI](https://aws.amazon.com/cli/), [AWS Tools for PowerShell](https://aws.amazon.com/powershell/), or the [Amazon RDS API](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html). The AWS CLI and AWS Tools for PowerShell come preinstalled in [AWS CloudShell](https://aws.amazon.com/cloudshell/).

## Naming limitations
<a name="sqlserver-dev-edition.create-cev.naming-limitations"></a>

When creating a CEV, you must follow specific naming conventions:
+ CEV name must follow the pattern `major-version.minor-version.customized-string`.
+ `customized-string` can contain 1-50 lowercase alphanumeric characters, hyphens, underscores, and periods. For example: `17.00.4075.5.my-dev-cev` for SQL Server 2025.

The `major-version.minor-version` part of the name must be a supported engine version. For the list of supported versions and the commands to get the current list, see [Supported versions](sqlserver-dev-edition.md#sqlserver-dev-edition.supported-versions).

## Console
<a name="sqlserver-dev-edition.create-cev.CON"></a>

**To create a custom engine version for Developer Edition**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Custom engine versions**.

1. Choose **Create custom engine version**.

1. On the **Create custom engine version** page, do the following:

   1. Under **Engine options**, for **Engine type**, choose **SQL Server**.

   1. For **Database management type**, choose **Amazon RDS**.

   1. For **Edition**, choose one of the following:
      + **SQL Server Developer Edition** – Provides Enterprise Edition capabilities.
      + **SQL Server Standard Developer Edition** – Provides Standard Edition capabilities. Available for SQL Server 2025 only.

   1. For **Engine version**, choose the version that matches your installation files (for example, **SQL Server 2025 17.00.4075.5**).

   1. Under **Version details**, for **Custom engine version name**, enter the part of the name that follows the engine version (for example, **cev-dev-ss2025-cu8**). The console shows the engine version as a fixed prefix.

   1. (Optional) For **Description**, enter a description of the CEV.

   1. Under **Installation media**, for **S3 object**, enter the Amazon S3 URI of the ISO file in the first box and of the cumulative update file in the second box. For example, enter **s3://{{amzn-s3-demo-bucket}}/{{sqlserver-dev-media}}/{{SQLServer2025-x64-ENU-EntDev.iso}}**. To select a file instead, choose **Browse S3**.

   1. (Optional) Under **Tags**, choose **Add new tag** and enter a key and value.

1. Choose **Create custom engine version**.

CEV creation typically takes 15-30 minutes. To monitor the CEV creation progress, in the navigation pane, choose **Custom engine versions**, and then check the **Status** column.

## AWS CLI
<a name="sqlserver-dev-edition.create-cev.CLI"></a>

**To create a custom engine version**
+ Use the [create-custom-db-engine-version](https://docs.aws.amazon.com/cli/latest/reference/rds/create-custom-db-engine-version.html) command.

  For Developer Edition (Enterprise Edition capabilities):

  ```bash
  aws rds create-custom-db-engine-version \
      --engine sqlserver-dev-ee \
      --engine-version {{17.00.4075.5.cev-dev-ss2025-cu8}} \
      --region us-west-2 \
      --database-installation-files-s3-bucket-name {{amzn-s3-demo-bucket}} \
      --database-installation-files-s3-prefix {{sqlserver-dev-media}} \
      --database-installation-files "{{SQLServer2025-x64-ENU-EntDev.iso}}" "{{SQLServer2025-KB5104822-x64.exe}}"
  ```

  For Developer Edition (Standard Edition capabilities):

  ```bash
  aws rds create-custom-db-engine-version \
      --engine sqlserver-dev-se \
      --engine-version {{17.00.4075.5.cev-dev-se-ss2025-cu8}} \
      --region us-west-2 \
      --database-installation-files-s3-bucket-name {{amzn-s3-demo-bucket}} \
      --database-installation-files-s3-prefix {{sqlserver-dev-media}} \
      --database-installation-files "{{SQLServer2025-x64-ENU-StdDev.iso}}" "{{SQLServer2025-KB5104822-x64.exe}}"
  ```

CEV creation typically takes 15-30 minutes. To monitor creation, check the CEV status, which changes from `pending-validation` to `validating` to `available`. For more information, see [Describe CEV Status](#sqlserver-dev-cev-status-check).

## PowerShell
<a name="sqlserver-dev-edition.create-cev.PS"></a>

**To create a custom engine version**
+ Use the [New-RDSCustomDBEngineVersion](https://docs.aws.amazon.com/powershell/latest/reference/items/New-RDSCustomDBEngineVersion.html) cmdlet.

  For Developer Edition (Enterprise Edition capabilities):

  ```powershell
  New-RDSCustomDBEngineVersion `
      -Engine sqlserver-dev-ee `
      -EngineVersion {{17.00.4075.5.cev-dev-ss2025-cu8}} `
      -Region us-west-2 `
      -DatabaseInstallationFilesS3BucketName {{amzn-s3-demo-bucket}} `
      -DatabaseInstallationFilesS3Prefix {{sqlserver-dev-media}} `
      -DatabaseInstallationFile "{{SQLServer2025-x64-ENU-EntDev.iso}}","{{SQLServer2025-KB5104822-x64.exe}}"
  ```

  For Developer Edition (Standard Edition capabilities):

  ```powershell
  New-RDSCustomDBEngineVersion `
      -Engine sqlserver-dev-se `
      -EngineVersion {{17.00.4075.5.cev-dev-se-ss2025-cu8}} `
      -Region us-west-2 `
      -DatabaseInstallationFilesS3BucketName {{amzn-s3-demo-bucket}} `
      -DatabaseInstallationFilesS3Prefix {{sqlserver-dev-media}} `
      -DatabaseInstallationFile "{{SQLServer2025-x64-ENU-StdDev.iso}}","{{SQLServer2025-KB5104822-x64.exe}}"
  ```

CEV creation typically takes 15-30 minutes. To monitor creation, check the CEV status, which changes from `pending-validation` to `validating` to `available`. For more information, see [Describe CEV Status](#sqlserver-dev-cev-status-check).

## Lifecycle of an RDS for SQL Server CEV
<a name="sqlserver-dev-cev-lifecycle"></a>

When working with SQL Server Developer Edition on RDS for SQL Server, your custom engine versions transition through various lifecycle states.


| Lifecycle State | Description | When It Occurs | Available Actions | 
| --- | --- | --- | --- | 
| pending-validation | Initial state when CEV is created | This is the initial state after creation with the `create-custom-db-engine-version` command. | Monitor status via `describe-db-engine-version`. | 
| validating | CEV Validation state | Amazon RDS is validating your custom engine version (CEV). This asynchronous process may take some time to complete. | Monitor the status until validation is complete. | 
| available | The custom engine version (CEV) validation completed successfully. | Custom Engine Version (CEV) is now available. Amazon RDS successfully validated your SQL Server ISO and cumulative update files. You can now create DB instances using this CEV. | Create DB instances using this CEV | 
| failed | RDS for SQL Server can't create the custom engine version (CEV) because the validation check failed. | ISO and cumulative media validation failed.  | ISO validation failed. Check the failure reason in `describe-db-engine-version`, fix any file issues such as hash mismatches or corrupted content, and then recreate your custom engine version (CEV). | 
| deleting | The custom engine version (CEV) is deleting | After customer calls `delete-custom-db-engine-version` until deletion workflow completes. | Monitor status via `describe-db-engine-version`. | 
| incompatible-installation-media | Amazon RDS was unable to validate the installation media provided for the custom engine version (CEV) | The custom engine version (CEV) validation has failed. This is a terminal state. | See failureReason via `describe-db-engine-versions` for info on why validation failed; delete CEV. | 

### Describe CEV Status
<a name="sqlserver-dev-cev-status-check"></a>

You can check the status of a CEV and, if validation failed, the reason.

#### Console
<a name="sqlserver-dev-cev-status-check.CON"></a>

**To check the status of a CEV**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Custom engine versions**.

1. Find your CEV and check the **Status** column.

#### AWS CLI
<a name="sqlserver-dev-cev-status-check.CLI"></a>

Use the [describe-db-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-engine-versions.html) command.

```bash
aws rds describe-db-engine-versions \
    --engine sqlserver-dev-ee \
    --engine-version {{17.00.4075.5.my-dev-cev}} \
    --include-all \
    --region us-west-2 \
    --query "DBEngineVersions[0].{Version:EngineVersion,Status:Status,FailureReason:FailureReason}"
```

The command returns output similar to the following example. `FailureReason` is `null` unless validation failed.

```json
{
    "Version": "17.00.4075.5.my-dev-cev",
    "Status": "available",
    "FailureReason": null
}
```

For Developer Edition (Standard Edition capabilities), replace `sqlserver-dev-ee` with `sqlserver-dev-se`.

#### PowerShell
<a name="sqlserver-dev-cev-status-check.PS"></a>

Use the [Get-RDSDBEngineVersion](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-RDSDBEngineVersion.html) cmdlet.

```powershell
Get-RDSDBEngineVersion `
    -Engine sqlserver-dev-ee `
    -EngineVersion {{17.00.4075.5.my-dev-cev}} `
    -IncludeAll $true `
    -Region us-west-2 |
    Select-Object EngineVersion, Status, FailureReason
```

The cmdlet returns output similar to the following example. `FailureReason` is empty unless validation failed.

```
EngineVersion           Status    FailureReason
-------------           ------    -------------
17.00.4075.5.my-dev-cev available
```

For Developer Edition (Standard Edition capabilities), replace `sqlserver-dev-ee` with `sqlserver-dev-se`.