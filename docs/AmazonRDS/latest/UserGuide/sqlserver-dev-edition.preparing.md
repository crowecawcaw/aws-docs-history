

# Preparing a CEV for RDS for SQL Server

## Prerequisites
<a name="sqlserver-dev-prerequisites"></a>

Before creating a custom engine version, make sure you have completed the following prerequisites:

### Prepare SQL Server Developer Edition installation media
<a name="sqlserver-dev-prepare-media"></a>

You must obtain the SQL Server Developer Edition installation media from Microsoft and prepare it for upload to S3.

**To download installation media from Microsoft**

1. **Option A:** Use your [Visual Studio subscription](https://visualstudio.microsoft.com/subscriptions/) to download the Developer Edition ISO. Only the English version is supported.

1. **Option B: Using SQL Server Installer**

   1. Download the SQL Server Developer Edition installer for your target edition from the [Microsoft SQL Server Downloads](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) page:
      + **Developer Edition (Enterprise Edition capabilities)** – Download the **Developer** edition installer from the SQL Server 2025 section. The ISO file is named `SQLServer2025-x64-ENU-EntDev.iso`.
      + **Developer Edition (Standard Edition capabilities)** – Download the **Developer (Standard)** edition installer from the SQL Server 2025 section. The ISO file is named `SQLServer2025-x64-ENU-StdDev.iso`.

      Only the English version is supported.

   1. Run the installer and choose **Download Media** to download the full ISO.

   1. Choose **English** as the preferred language.

   1. Choose **ISO** as the media type.

   1. Choose **Download**.

**To download cumulative updates**

1. Visit the [Microsoft Catalog Update](https://www.catalog.update.microsoft.com/Home.aspx) page.

1. Find a SQL Server Developer Edition supported by RDS for SQL Server, for example "SQL Server 2025 Cumulative Update".

1. Download the latest supported CU executable file and save it to your machine.

1. For the required CU file name for each SQL Server version, see the following table.

**Important**  
RDS for SQL Server only supports specific Cumulative Update (CU) versions. You must use the exact version listed in the following table. Do not use newer CU versions even if available from Microsoft, as they may not be compatible with RDS.

Alternatively, you can also download the required Cumulative Update (CU) file directly from the following:

The following table lists the supported SQL Server Developer Edition version and its corresponding Cumulative Update for use with RDS:


| SQL Server Version | Supported CU | KB Article | Download File Name | 
| --- | --- | --- | --- | 
| SQL Server 2025 (Enterprise/Standard Developer Edition) | `CU11` | [KB5129223](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/cumulative-update/kb5129223-cu11) | `SQLServer2025-KB5129223-x64.exe` | 
| SQL Server 2025 (Enterprise/Standard Developer Edition) | `CU10` | [KB5125471](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/cumulative-update/kb5125471-cu10) | `SQLServer2025-KB5125471-x64.exe` | 
| SQL Server 2025 (Enterprise/Standard Developer Edition) | `CU9` | [KB5122048](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/cumulative-update/kb5122048-cu9) | `SQLServer2025-KB5122048-x64.exe` | 
| SQL Server 2025 (Enterprise/Standard Developer Edition) | `CU8` | [KB5104822](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/cumulative-update/kb5104822-cu8) | `SQLServer2025-KB5104822-x64.exe` | 
| SQL Server 2025 (Enterprise/Standard Developer Edition) | `CU7` | [KB5096981](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/cumulative-update/kb5096981-cu7) | `SQLServer2025-KB5096981-x64.exe` | 
| SQL Server 2025 (Enterprise/Standard Developer Edition) | `CU6` | [KB5093421](https://learn.microsoft.com/en-us/troubleshoot/sql/releases/sqlserver-2025/cumulativeupdate6) | `SQLServer2025-KB5093421-x64.exe` | 
| SQL Server 2025 (Enterprise/Standard Developer Edition) | `CU5` | [KB5084896](https://learn.microsoft.com/en-us/troubleshoot/sql/releases/sqlserver-2025/cumulativeupdate5) | `SQLServer2025-KB5084896-x64.exe` | 
| SQL Server 2022 | `CU28` | [KB5125472](https://support.microsoft.com/en-us/servicing/sql/sql-server-2022/cumulative-update/kb5125472-cu28) | `SQLServer2022-KB5125472-x64.exe` | 
| SQL Server 2022 | `CU27 GDR` | [KB5126934](https://support.microsoft.com/en-us/servicing/sql/sql-server-2022/cumulative-update/kb5126934-cu27-gdr-october-2026) | `SQLServer2022-KB5126934-x64.exe` | 
| SQL Server 2022 | `CU27` | [KB5104824](https://support.microsoft.com/en-us/servicing/sql/sql-server-2022/cumulative-update/kb5104824-cu27) | `SQLServer2022-KB5104824-x64.exe` | 
| SQL Server 2022 | `CU26` | [KB5093420](https://support.microsoft.com/en-us/servicing/sql/sql-server-2022/cumulative-update/kb5093420-cu26) | `SQLServer2022-KB5093420-x64.exe` | 
| SQL Server 2022 | `CU25` | [KB5081477](https://learn.microsoft.com/en-us/troubleshoot/sql/releases/sqlserver-2022/cumulativeupdate25) | `SQLServer2022-KB5081477-x64.exe` | 
| SQL Server 2022 | `CU21` | [KB5065865](https://learn.microsoft.com/en-us/troubleshoot/sql/releases/sqlserver-2022/cumulativeupdate21) | `SQLServer2022-KB5065865-x64.exe` | 
| SQL Server 2019 | `CU32 GDR` | [KB5132745](https://support.microsoft.com/en-us/servicing/sql/sql-server-2019/cumulative-update/kb5132745-cu32-gdr-november-2026) | `SQLServer2019-KB5132745-x64.exe` | 
| SQL Server 2019 | `CU32 GDR` | [KB5128494](https://support.microsoft.com/en-us/servicing/sql/sql-server-2019/cumulative-update/kb5128494-cu32-gdr-october-2026) | `SQLServer2019-KB5128494-x64.exe` | 
| SQL Server 2019 | `CU32 GDR` | [KB5122772](https://support.microsoft.com/en-us/servicing/sql/sql-server-2019/cumulative-update/kb5122772-cu32-gdr-september-2026) | `SQLServer2019-KB5122772-x64.exe` | 
| SQL Server 2019 | `CU32 GDR` | [KB5102335](https://support.microsoft.com/en-us/servicing/sql/sql-server-2019/general-distribution-release/kb5102335-july) | `SQLServer2019-KB5102335-x64.exe` | 
| SQL Server 2019 | `CU32 GDR` | [KB5090407](https://support.microsoft.com/en-us/servicing/sql/sql-server-2019/cumulative-update/kb5090407-description-of-the-security-update-for-sql-server-2019-cu32-may-12-2026) | `SQLServer2019-KB5090407-x64.exe` | 
| SQL Server 2019 | `CU32 GDR` | [KB5068404](https://support.microsoft.com/en-us/topic/kb5068404-description-of-the-security-update-for-sql-server-2019-cu32-november-11-2025-c203bfbf-036e-46d2-bc10-6c01200dc48a) | `SQLServer2019-KB5068404-x64.exe` | 

### Upload installation media to Amazon S3
<a name="sqlserver-dev-prepare-upload"></a>

Upload the ISO file and the cumulative update file to the same folder in an Amazon S3 bucket. The bucket must be in the same AWS Region and account where you plan to create the CEV.

#### Console
<a name="sqlserver-dev-prepare-upload.CON"></a>

1. Sign in to the AWS Management Console and open the Amazon S3 console at [https://console.aws.amazon.com/s3/](https://console.aws.amazon.com/s3/).

1. In the navigation pane, choose **Buckets**, and then choose the bucket for your installation media.

1. Choose **Upload**.

1. Choose **Add files**, and then select the ISO file and the cumulative update file.

1. Choose **Upload**.

The Amazon S3 console supports uploading files up to 160 GB.

#### AWS CLI
<a name="sqlserver-dev-prepare-upload.CLI"></a>

Use the [aws s3 cp](https://docs.aws.amazon.com/cli/latest/reference/s3/cp.html) command to upload the files.

Run these commands on the computer that has the installation media. To sign in with your console credentials, use the [aws login](https://docs.aws.amazon.com/cli/latest/reference/login/index.html) command.

```bash
aws s3 cp {{SQLServer2025-x64-ENU-EntDev.iso}} \
    s3://{{amzn-s3-demo-bucket}}/{{sqlserver-dev-media}}/ \
    --region us-west-2

aws s3 cp {{SQLServer2025-KB5104822-x64.exe}} \
    s3://{{amzn-s3-demo-bucket}}/{{sqlserver-dev-media}}/ \
    --region us-west-2
```

#### PowerShell
<a name="sqlserver-dev-prepare-upload.PS"></a>

Use the [Write-S3Object](https://docs.aws.amazon.com/powershell/latest/reference/items/Write-S3Object.html) cmdlet to upload the files.

Run these cmdlets on the computer that has the installation media. To sign in with your console credentials, use the [Invoke-AWSLogin](https://docs.aws.amazon.com/powershell/latest/reference/items/Invoke-AWSLogin.html) cmdlet.

```powershell
Write-S3Object `
    -BucketName {{amzn-s3-demo-bucket}} `
    -Key {{sqlserver-dev-media}}/{{SQLServer2025-x64-ENU-EntDev.iso}} `
    -File {{SQLServer2025-x64-ENU-EntDev.iso}} `
    -Region us-west-2

Write-S3Object `
    -BucketName {{amzn-s3-demo-bucket}} `
    -Key {{sqlserver-dev-media}}/{{SQLServer2025-KB5104822-x64.exe}} `
    -File {{SQLServer2025-KB5104822-x64.exe}} `
    -Region us-west-2
```