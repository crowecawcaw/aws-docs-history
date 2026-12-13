

# Configuring SQL Server security protocols and ciphers

You can turn certain security protocols and ciphers on and off using DB parameters. The security parameters that you can configure (except for TLS version 1.2) are shown in the following table. 



| DB parameter | Allowed values (default in bold) | Description | 
| --- | --- | --- | 
| rds.tls10 | default, enabled, disabled | TLS 1.0. | 
| rds.tls11 | default, enabled, disabled | TLS 1.1. | 
| rds.tls12 | default | TLS 1.2. You can't modify this value. | 
| rds.fips | 0, 1 | When you set the parameter to 1, Amazon RDS forces the use of modules that are compliant with the Federal Information Processing Standard (FIPS) 140-2 standard.<br />For more information, see [Use SQL Server 2016 in FIPS 140-2-compliant mode](https://docs.microsoft.com/en-us/troubleshoot/sql/security/sql-2016-fips-140-2-compliant-mode) in the Microsoft documentation. | 
| rds.rc4 | default, enabled, disabled | RC4 stream cipher. | 
| rds.diffie-hellman | default, enabled, disabled | Diffie-Hellman key-exchange encryption. | 
| rds.diffie-hellman-min-key-bit-length | default, 1024, 2048, 3072, 4096 | Minimum bit length for Diffie-Hellman keys. | 
| rds.curve25519 | default, enabled, disabled | Curve25519 elliptic-curve encryption cipher. This parameter isn't supported for all engine versions. | 
| rds.3des168 | default, enabled, disabled | Triple Data Encryption Standard (DES) encryption cipher with a 168-bit key length. | 

**Note**  
For minor engine versions after 16.00.4120.1, 15.00.4365.2, 14.00.3465.1, 13.00.6435.1, and 12.00.6449.1, the default setting for the DB parameters `rds.tls10`, `rds.tls11`, `rds.rc4`, `rds.curve25519`, and `rds.3des168` is *disabled*. Otherwise the default setting is *enabled*.  
For minor engine versions after 16.00.4120.1, 15.00.4365.2, 14.00.3465.1, 13.00.6435.1, and 12.00.6449.1, the default setting for `rds.diffie-hellman-min-key-bit-length` is 3072. Otherwise the default setting is 2048.

Use the following process to configure the security protocols and ciphers:

1. Create a custom DB parameter group.

1. Modify the parameters in the parameter group.

1. Associate the DB parameter group with your DB instance.

For more information on DB parameter groups, see [Parameter groups for Amazon RDS](USER_WorkingWithParamGroups.md).

Configure the security protocols and ciphers by using the AWS Management Console, the [AWS CLI](https://aws.amazon.com/cli/), [AWS Tools for PowerShell](https://aws.amazon.com/powershell/), or the [Amazon RDS API](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html). The AWS CLI and AWS Tools for PowerShell come preinstalled in [AWS CloudShell](https://aws.amazon.com/cloudshell/).

## Creating the security-related parameter group
<a name="CreateParamGroup.Ciphers"></a>

Create a parameter group for your security-related parameters that corresponds to the SQL Server edition and version of your DB instance.

The following procedures create a parameter group for SQL Server Standard Edition 2022.

### Console
<a name="CreateParamGroup.Ciphers.Console"></a>

**To create the parameter group**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Parameter groups**.

1. Choose **Create parameter group**.

1. In the **Create parameter group** pane, do the following:

   1. For **Parameter group name**, enter an identifier for the parameter group, such as **sqlserver-ciphers-se-16**.

   1. For **Description**, enter **Parameter group for security protocols and ciphers**.

   1. For **Engine type**, choose **SQL Server Standard Edition**.

   1. For **Parameter group family**, choose **sqlserver-se-16.0**.

1. Choose **Create**.

### AWS CLI
<a name="CreateParamGroup.Ciphers.CLI"></a>

**To create the parameter group**
+ Use the [create-db-parameter-group](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-parameter-group.html) command.

  ```bash
  aws rds create-db-parameter-group \
      --db-parameter-group-name {{sqlserver-ciphers-se-16}} \
      --db-parameter-group-family "sqlserver-se-16.0" \
      --description "{{Parameter group for security protocols and ciphers}}"
  ```

### PowerShell
<a name="CreateParamGroup.Ciphers.PS"></a>

**To create the parameter group**
+ Use the [New-RDSDBParameterGroup](https://docs.aws.amazon.com/powershell/latest/reference/items/New-RDSDBParameterGroup.html) cmdlet.

  ```powershell
  New-RDSDBParameterGroup `
      -DBParameterGroupName {{sqlserver-ciphers-se-16}} `
      -DBParameterGroupFamily "sqlserver-se-16.0" `
      -Description "{{Parameter group for security protocols and ciphers}}"
  ```

## Modifying security-related parameters
<a name="ModifyParams.Ciphers"></a>

Modify the security-related parameters in the parameter group that corresponds to the SQL Server edition and version of your DB instance.

The following procedures modify the parameter group that you created for SQL Server Standard Edition 2022. This example turns on FIPS 140-2 mode.

### Console
<a name="ModifyParams.Ciphers.Console"></a>

**To modify the parameter group**

1. Sign in to the AWS Management Console and open the Amazon RDS console at [https://console.aws.amazon.com/rds/](https://console.aws.amazon.com/rds/).

1. In the navigation pane, choose **Parameter groups**.

1. Choose the parameter group, such as **sqlserver-ciphers-se-16**.

1. Choose **Edit**.

1. Under **Modifiable parameters**, filter the parameter list for **rds**.

1. Select **rds.fips**, and then choose **1**.

1. Choose **Save Changes**.

### AWS CLI
<a name="ModifyParams.Ciphers.CLI"></a>

**To modify the parameter group**
+ Use the [modify-db-parameter-group](https://docs.aws.amazon.com/cli/latest/reference/rds/modify-db-parameter-group.html) command.

  ```bash
  aws rds modify-db-parameter-group \
      --db-parameter-group-name {{sqlserver-ciphers-se-16}} \
      --parameters "ParameterName='rds.fips',ParameterValue='1',ApplyMethod=pending-reboot"
  ```

### PowerShell
<a name="ModifyParams.Ciphers.PS"></a>

**To modify the parameter group**
+ Use the [Edit-RDSDBParameterGroup](https://docs.aws.amazon.com/powershell/latest/reference/items/Edit-RDSDBParameterGroup.html) cmdlet.

  ```powershell
  Edit-RDSDBParameterGroup `
      -DBParameterGroupName {{sqlserver-ciphers-se-16}} `
      -Parameter @{ParameterName='rds.fips';ParameterValue='1';ApplyMethod='pending-reboot'}
  ```

## Associating the security-related parameter group with your DB instance
<a name="AssocParamGroup.Ciphers"></a>

You can associate the parameter group with a new or existing DB instance by using the AWS Management Console, the AWS CLI, or AWS Tools for PowerShell.

### Console
<a name="AssocParamGroup.Ciphers.Console"></a>

Do one of the following:
+ For a new DB instance, associate it when you launch the instance. For more information, see [Creating an Amazon RDS DB instance](USER_CreateDBInstance.md).
+ For an existing DB instance, associate it by modifying the instance. For more information, see [Modifying an Amazon RDS DB instance](Overview.DBInstance.Modifying.md).

### AWS CLI
<a name="AssocParamGroup.Ciphers.CLI"></a>

**To create a DB instance with the parameter group**
+ Specify the same DB engine type and major version as you used when creating the parameter group. Use the [create-db-instance](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-instance.html) command.

  ```bash
  aws rds create-db-instance \
      --db-instance-identifier {{mydbinstance}} \
      --db-instance-class db.m8i.2xlarge \
      --engine sqlserver-se \
      --engine-version 16.00.4120.1.v1 \
      --allocated-storage {{100}} \
      --master-username {{admin}} \
      --manage-master-user-password \
      --storage-type gp3 \
      --license-model license-included \
      --db-parameter-group-name {{sqlserver-ciphers-se-16}}
  ```

  This example uses `--manage-master-user-password` to store the master user password in AWS Secrets Manager. For more information, see [Password management with Amazon RDS and AWS Secrets Manager](rds-secrets-manager.md).

  To set your own password instead, replace `--manage-master-user-password` with `--master-user-password {{password}}`.

**To modify a DB instance and associate the parameter group**
+ Use the [modify-db-instance](https://docs.aws.amazon.com/cli/latest/reference/rds/modify-db-instance.html) command.

  ```bash
  aws rds modify-db-instance \
      --db-instance-identifier {{mydbinstance}} \
      --db-parameter-group-name {{sqlserver-ciphers-se-16}} \
      --apply-immediately
  ```

### PowerShell
<a name="AssocParamGroup.Ciphers.PS"></a>

**To create a DB instance with the parameter group**
+ Specify the same DB engine type and major version as you used when creating the parameter group. Use the [New-RDSDBInstance](https://docs.aws.amazon.com/powershell/latest/reference/items/New-RDSDBInstance.html) cmdlet.

  ```powershell
  New-RDSDBInstance `
      -DBInstanceIdentifier {{mydbinstance}} `
      -DBInstanceClass db.m8i.2xlarge `
      -Engine sqlserver-se `
      -EngineVersion 16.00.4120.1.v1 `
      -AllocatedStorage {{100}} `
      -MasterUsername {{admin}} `
      -ManageMasterUserPassword $true `
      -StorageType gp3 `
      -LicenseModel license-included `
      -DBParameterGroupName {{sqlserver-ciphers-se-16}}
  ```

  This example uses `-ManageMasterUserPassword $true` to store the master user password in AWS Secrets Manager. For more information, see [Password management with Amazon RDS and AWS Secrets Manager](rds-secrets-manager.md).

  To set your own password instead, replace `-ManageMasterUserPassword $true` with `-MasterUserPassword {{password}}`.

**To modify a DB instance and associate the parameter group**
+ Use the [Edit-RDSDBInstance](https://docs.aws.amazon.com/powershell/latest/reference/items/Edit-RDSDBInstance.html) cmdlet.

  ```powershell
  Edit-RDSDBInstance `
      -DBInstanceIdentifier {{mydbinstance}} `
      -DBParameterGroupName {{sqlserver-ciphers-se-16}} `
      -ApplyImmediately $true
  ```