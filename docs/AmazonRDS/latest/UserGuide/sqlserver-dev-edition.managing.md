

# Viewing and managing custom engine versions

You can view all your RDS for SQL Server Developer Edition custom engine versions (CEVs), or the details of a specific CEV. Use `sqlserver-dev-ee` for Enterprise Edition capabilities or `sqlserver-dev-se` for Standard Edition capabilities (SQL Server 2025 only).

## Console
<a name="sqlserver-dev-edition.managing.CON"></a>

**To view your CEVs**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Custom engine versions**.

1. Review the list. For each CEV, the list shows the **Version Name**, **Engine**, **Engine media type**, **Status**, and **Created at** values.

## AWS CLI
<a name="sqlserver-dev-edition.managing.CLI"></a>

To list all your CEVs, use the [describe-db-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-engine-versions.html) command with `--include-all`, which also returns CEVs that aren't available, such as CEVs that are being validated.

For Developer Edition (Enterprise Edition capabilities):

```bash
aws rds describe-db-engine-versions \
    --engine sqlserver-dev-ee \
    --include-all \
    --region us-west-2
```

For Developer Edition (Standard Edition capabilities):

```bash
aws rds describe-db-engine-versions \
    --engine sqlserver-dev-se \
    --include-all \
    --region us-west-2
```

To view the details of a specific CEV, also specify `--engine-version`.

```bash
aws rds describe-db-engine-versions \
    --engine sqlserver-dev-ee \
    --engine-version {{17.00.4075.5.my-dev-cev}} \
    --include-all \
    --region us-west-2
```

## PowerShell
<a name="sqlserver-dev-edition.managing.PS"></a>

To list all your CEVs, use the [Get-RDSDBEngineVersion](https://docs.aws.amazon.com/powershell/latest/reference/items/Get-RDSDBEngineVersion.html) cmdlet with `-IncludeAll $true`, which also returns CEVs that aren't available, such as CEVs that are being validated.

For Developer Edition (Enterprise Edition capabilities):

```powershell
Get-RDSDBEngineVersion `
    -Engine sqlserver-dev-ee `
    -IncludeAll $true `
    -Region us-west-2
```

For Developer Edition (Standard Edition capabilities):

```powershell
Get-RDSDBEngineVersion `
    -Engine sqlserver-dev-se `
    -IncludeAll $true `
    -Region us-west-2
```

To view the details of a specific CEV, also specify `-EngineVersion`.

```powershell
Get-RDSDBEngineVersion `
    -Engine sqlserver-dev-ee `
    -EngineVersion {{17.00.4075.5.my-dev-cev}} `
    -IncludeAll $true `
    -Region us-west-2
```

## Deleting custom engine versions
<a name="sqlserver-dev-deleting-cevs"></a>

Before deleting a CEV, make sure it isn't being used by any of the following:
+ An Amazon RDS DB instance
+ A snapshot of an Amazon RDS DB instance
+ An automated backup of an Amazon RDS DB instance

**Note**  
You can't delete a CEV if there are any resources associated with it.

While the CEV is being deleted, its status is `deleting`. After the deletion completes, the CEV no longer appears in the list.

### Console
<a name="sqlserver-dev-deleting-cevs.CON"></a>

**To delete a CEV**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Custom engine versions**.

1. Choose the CEV that you want to delete.

1. For **Actions**, choose **Delete**.

1. To confirm, enter **delete me**, and then choose **Delete**.

### AWS CLI
<a name="sqlserver-dev-deleting-cevs.CLI"></a>

Use the [delete-custom-db-engine-version](https://docs.aws.amazon.com/cli/latest/reference/rds/delete-custom-db-engine-version.html) command.

```bash
aws rds delete-custom-db-engine-version \
    --engine sqlserver-dev-ee \
    --engine-version {{17.00.4075.5.my-dev-cev}} \
    --region us-west-2
```

To monitor the deletion, use the `describe-db-engine-versions` command with `--include-all`.

```bash
aws rds describe-db-engine-versions \
    --engine sqlserver-dev-ee \
    --engine-version {{17.00.4075.5.my-dev-cev}} \
    --include-all \
    --region us-west-2
```

### PowerShell
<a name="sqlserver-dev-deleting-cevs.PS"></a>

Use the [Remove-RDSCustomDBEngineVersion](https://docs.aws.amazon.com/powershell/latest/reference/items/Remove-RDSCustomDBEngineVersion.html) cmdlet.

```powershell
Remove-RDSCustomDBEngineVersion `
    -Engine sqlserver-dev-ee `
    -EngineVersion {{17.00.4075.5.my-dev-cev}} `
    -Region us-west-2
```

To monitor the deletion, use the `Get-RDSDBEngineVersion` cmdlet with `-IncludeAll $true`.

```powershell
Get-RDSDBEngineVersion `
    -Engine sqlserver-dev-ee `
    -EngineVersion {{17.00.4075.5.my-dev-cev}} `
    -IncludeAll $true `
    -Region us-west-2
```