

# Software downloads

Before deploying SAP with Launch Wizard, you must download the required SAP installation media from the [SAP Software Download Center](https://support.sap.com/en/my-support/software-downloads.html) and upload it to an Amazon S3 bucket (Standard storage class) in the target Region.

You can source the software either automatically using a pre-deployment script, or manually by downloading from SAP and uploading to Amazon S3.

**Note**  
An SAP S-User with software download authorization is required. S-User passwords expire every 6 months and must be renewed through the [SAP Me Portal](https://me.sap.com).

**Topics**
+ [Automated software download (recommended)](#lw-sap-software-downloads-automation)
+ [Manual software download](#lw-sap-software-downloads-manual)
+ [Finding the latest software versions](#lw-sap-software-downloads-versions)

## Automated software download (recommended)
<a name="lw-sap-software-downloads-automation"></a>

The [aws-sap-automation](https://github.com/awslabs/aws-sap-automation/tree/main/software_download) repository provides a pre-deployment script that automatically downloads all required SAP media from the SAP Software Download Center and stages it in Amazon S3 in the correct folder structure.

The automation script:
+ Downloads the latest available patch levels directly from SAP
+ Validates file integrity using SHA-256 checksums
+ Organizes files into the correct S3 folder structure that Launch Wizard expects
+ Can run as a Launch Wizard pre-deployment script or standalone from any Linux terminal

To use this as a pre-deployment script in Launch Wizard, specify the following S3 URL in the **Pre-deployment configuration script** field:

```
s3://aws-sap-automation/software_download/run.sh
```

For distributed deployments, select **Database (DB) Server** as the target server.

For prerequisites and standalone usage, see the [repository documentation](https://github.com/awslabs/aws-sap-automation/tree/main/software_download#prerequisites-once-only).

## Manual software download
<a name="lw-sap-software-downloads-manual"></a>

If you prefer to download and stage files manually, organize them into the S3 folder structure described in this section. Name your bucket with the prefix `launchwizard` (for example, `launchwizard-<account-id> `) so that the default `AmazonEC2RolePolicyForLaunchWizard` policy grants read access to it. If you use another bucket name, add a policy to the `AmazonEC2RoleForLaunchWizard` role that allows `s3:GetObject` and `s3:GetBucketLocation` on that bucket.

The S3 path for each deployment follows this convention:

```
s3://launchwizard-<account-id>/<product-id>/<folder>
```

The expected folder structure within your S3 bucket:

```
launchwizard-<account-id>/
├── <product-id>/
│   ├── SAPCAR/        # SAPCAR extraction tool
│   ├── SWPM/          # SAP Software Provisioning Manager
│   ├── KERNEL/        # SAP Kernel (SAPEXE, SAPEXEDB, igsexe, Host Agent, IGS Helper)
│   ├── EXPORT/        # SAP application export files
│   ├── RDB/           # Database platform (SAP HANA or SAP ASE)
│   └── RDBCLIENT/     # Database client libraries (HANA Client or ASE Client)
```

These folder names correspond directly to the `SapInstallationSpecifications` parameters:


| S3 folder | API parameter | 
| --- | --- | 
|  `SAPCAR`  |  `SAPINST_CD_SAPCAR`  | 
|  `SWPM`  |  `SAPINST_CD_SWPM`  | 
|  `KERNEL`  |  `SAPINST_CD_KERNEL`  | 
|  `EXPORT`  |  `SAPINST_CD_LOAD`  | 
|  `RDB`  |  `SAPINST_CD_RDBMS`  | 
|  `RDBCLIENT`  |  `SAPINST_CD_RDBMS_CLIENT`  | 

For example, if you are deploying S/4HANA 2023, your S3 bucket structure should look like:

```
launchwizard-123456789012/
└── saps4hana-2023/
    ├── SAPCAR/
    │   └── SAPCAR_<version>-80004393.EXE
    ├── SWPM/
    │   └── SWPM20SP<version>-80003424.SAR
    ├── KERNEL/
    │   ├── SAPEXE_<version>-70007807.SAR
    │   ├── SAPEXEDB_<version>-70007806.SAR
    │   ├── igsexe_<version>-70005417.sar
    │   ├── igshelper_<version>-10010245.sar
    │   └── SAPHOSTAGENT<version>-80004822.SAR
    ├── EXPORT/
    │   ├── S4CORE108_INST_EXPORT_1.zip
    │   ├── S4CORE108_INST_EXPORT_2.zip
    │   └── ... (30 export files)
    ├── RDB/
    │   └── IMDB_SERVER20_<version>.SAR
    └── RDBCLIENT/
        └── IMDB_CLIENT20_<version>.SAR
```

SAP filenames follow the pattern `<COMPONENT><patch-level>-<object-id>.<ext>`. The patch level changes with each SAP release, but the **object ID** (the number after the hyphen) is stable. When searching the [SAP Software Download Center](https://me.sap.com/softwarecenter), filter by **Linux on x86\_64 64bit** and use the object ID to find the latest version of each component.

**Note**  
For SAP HANA-only deployments (without an application layer), only the `RDB` folder containing the HANA platform is required. The remaining folders are needed when deploying SAP application systems such as S/4HANA, BW/4HANA, or NetWeaver.

## Finding the latest software versions
<a name="lw-sap-software-downloads-versions"></a>

SAP frequently releases updated patch levels for shared components. Always use the latest available version from the [SAP Software Download Center](https://me.sap.com/softwarecenter).

To find the latest versions:
+  **SAP Maintenance Planner** - Use the [SAP Maintenance Planner](https://support.sap.com/en/alm/solution-manager/processes-72/maintenance-planner.html) to generate a download basket for your target stack.
+  **SAP Software Downloads** - Search the [SAP Software Download Center](https://me.sap.com/softwarecenter) directly. Filter by **Linux on x86\_64 64bit** and search by object ID.
+  **Automation script** - The [links.csv](https://github.com/awslabs/aws-sap-automation/blob/main/software_download/links.csv) in the aws-sap-automation repository is maintained with current download links and can be used to validate or update specific components.

**Note**  
SAP may take shared components such as SAPCAR, SWPM, and database software offline when new patch levels are released. If a download fails, check for a newer version on the SAP Software Download Center.

### Product reference
<a name="lw-sap-software-downloads-products"></a>

The following table lists all supported products with their Launch Wizard product ID, database type, kernel version, SWPM version, and export details. Find your product to determine which components you need.


| Product | Launch Wizard ID | DB | Kernel | SWPM | Export pattern | Export files | 
| --- | --- | --- | --- | --- | --- | --- | 
| S/4HANA 2025 |  `saps4hana-2025`  | HANA | 9.16 | 2.0 |  `S4HANAOP109_INST_EXPORT`  | 34 | 
| S/4HANA 2025 Foundations |  `saps4hanafoundations-2025`  | HANA | 9.16 | 2.0 |  `S4FND109_INST_EXPORT`  | 10 | 
| S/4HANA 2023 |  `saps4hana-2023`  | HANA | 7.93 | 2.0 |  `S4CORE108_INST_EXPORT`  | 30 | 
| S/4HANA 2023 Foundations |  `saps4hanafoundations-2023`  | HANA | 7.93 | 2.0 |  `S4FND108_INST_EXPORT`  | 9 | 
| S/4HANA 2022 |  `saps4hana-2022`  | HANA | 7.89 | 2.0 |  `S4CORE107_INST_EXPORT`  | 30 | 
| S/4HANA 2022 Foundations |  `saps4hanafoundations-2022`  | HANA | 7.89 | 2.0 |  `S4FND107_INST_EXPORT`  | 9 | 
| S/4HANA 2021 |  `saps4hana-2021`  | HANA | 7.89 | 2.0 |  `S4CORE106_INST_EXPORT`  | 28 | 
| S/4HANA 2021 Foundations |  `saps4hanafoundations-2021`  | HANA | 7.89 | 2.0 |  `S4FND106_INST_EXPORT`  | 8 | 
| S/4HANA 2020 |  `saps4hana-2020`  | HANA | 7.77 | 2.0 |  `S4CORE105_INST_EXPORT`  | 24 | 
| S/4HANA 1909 |  `saps4hana-1909`  | HANA | 7.77 | 2.0 |  `S4CORE104_INST_EXPORT`  | 25 | 
| BW/4HANA 2023 |  `sapbw4hana-2023`  | HANA | 7.93 | 2.0 |  `BW4HANA400_INST_EXPORT`  | 9 | 
| BW/4HANA 2021 |  `sapbw4hana-2021`  | HANA | 7.89 | 2.0 |  `BW4HANA300_INST_EXPORT`  | 8 | 
| BW/4HANA 2.0 |  `sapbw4hana-2.0`  | HANA | 7.77 | 2.0 |  `BW4HANA200_INST_EXPORT`  | 7 | 
| NetWeaver 7.52 |  `sapNetweaver-752`  | HANA / ASE | 7.53 | 1.0 |  `51051806`  | 2 | 
| NetWeaver 7.50 |  `sapNetweaver-750`  | HANA / ASE | 7.53 | 1.0 |  `51050829_3.ZIP`  | 1 | 
| NetWeaver 7.50 Java |  `sapNetweaverJavaOnly-750`  | HANA / ASE | 7.53 | 1.0 |  `51055106.ZIP`  | 1 | 
| Solution Manager 7.2 |  `sapsolman-7.2`  | HANA / ASE | 7.54 | 1.0 |  `51054655`  | 4 | 

### Object ID lookup
<a name="lw-sap-software-downloads-object-ids"></a>

Use the object IDs below to find the latest version of each component on the [SAP Software Download Center](https://me.sap.com/softwarecenter).

#### Shared components (all products)
<a name="_shared_components_all_products"></a>


| Component | S3 folder | Object ID | Files | Notes | 
| --- | --- | --- | --- | --- | 
| SAPCAR |  `SAPCAR`  |  `70006178`  | 1 |  `.EXE` executable | 
| SWPM 2.0 |  `SWPM`  |  `80003424`  | 1 | S/4HANA, BW/4HANA | 
| SWPM 1.0 |  `SWPM`  |  `20009701`  | 1 | NetWeaver 7.5x, Solution Manager 7.2 | 
| SAP Host Agent |  `KERNEL`  |  `80004822`  | 1 |  | 
| IGS Helper |  `KERNEL`  |  `10010245`  | 1 |  | 
| SAP JVM 8 |  `KERNEL`  |  `80000202`  | 1 | Java deployments only | 
| HANA Client |  `RDBCLIENT` or `HANA_Client_Software`  |  `80002082`  | 1 | HANA deployments | 
| ASE Client |  `RDBCLIENT`  |  `20012477`  | 1 | ASE deployments only | 
| HANA Platform |  `RDB` or `HANA_DB_Software`  | — | 1 | Search "SAP HANA Platform Edt. 2.0" (ZIP). Use latest SPS. | 
| ASE RDBMS |  `SAPASE_DB_Software` or `RDB`  | — | 1 | Search "SAP ASE RDBMS Linux on x86\_64 64bit". ASE only. | 
| Web Dispatcher |  `WD`  | — | 1 | See [SAP Note 908097](https://me.sap.com/notes/908097/E). Optional. | 

**Note**  
SAP Host Agent 7.22 SP62 or later is recommended in HA setups for SAP HANA system replication.

#### Kernel (product-specific)
<a name="_kernel_product_specific"></a>

The `KERNEL` folder also requires three product-specific files (SAPEXE, SAPEXEDB, igsexe). Use the kernel version from the product reference table to find your row.

 **HANA deployments:** 


| Kernel | S3 folder | SAPEXE | SAPEXEDB | igsexe | Products | 
| --- | --- | --- | --- | --- | --- | 
| 9.16 |  `KERNEL`  |  `70008102`  |  `70008101`  |  `70008564`  | S/4HANA 2025, S/4HANA 2025 Foundations | 
| 7.93 |  `KERNEL`  |  `70007807`  |  `70007806`  |  `70005417`  | S/4HANA 2023, S/4HANA 2023 Foundations, BW/4HANA 2023 | 
| 7.89 |  `KERNEL`  |  `70006642`  |  `70006641`  |  `70005417`  | S/4HANA 2021-2022, S/4HANA 2021-2022 Foundations, BW/4HANA 2021 | 
| 7.77 |  `KERNEL`  |  `80004393`  |  `80004392`  |  `80003187`  | S/4HANA 1909-2020, BW/4HANA 2.0 | 
| 7.53 |  `KERNEL`  |  `80002573`  |  `80002572`  |  `80003187`  | NetWeaver 7.50, NetWeaver 7.52 | 
| 7.54 |  `KERNEL`  |  `80007612`  |  `80007611`  |  `80007786`  | Solution Manager 7.2 | 

 **ASE deployments** (only SAPEXEDB differs):


| Kernel | S3 folder | SAPEXE | SAPEXEDB | igsexe | Products | 
| --- | --- | --- | --- | --- | --- | 
| 7.53 |  `KERNEL`  |  `80002573`  |  `80002616`  |  `80003187`  | NetWeaver 7.50 (ASE), NetWeaver 7.52 (ASE) | 
| 7.54 |  `KERNEL`  |  `80007612`  |  `80007655`  |  `80007786`  | Solution Manager 7.2 (ASE) | 