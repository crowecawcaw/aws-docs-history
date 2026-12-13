

# Deploy SAP ABAP application on SAP ASE: Single instance

## Architecture overview
<a name="_architecture_overview"></a>

The following diagram shows a single EC2 instance running the SAP ASE database and the SAP application server, including ABAP SAP Central Services (ASCS) and the Primary Application Server (PAS).

![Architecture diagram of SAP application and ASE database on a single instance.](https://docs.aws.amazon.com/launchwizard-sap/latest/userguide/images/deploy-app-ase-single-architecture.png)


Deployed resources include:
+ 1 EC2 instance running SAP ASE database and SAP application server (ASCS \+ PAS)
+ EBS volumes for ASE data, log, backup, and application filesystems
+ Security groups for database and application access
+ IAM instance profile with required permissions
+ Optional: Amazon EFS transport directory
+ Optional: Amazon CloudWatch automatic recovery
+ Optional: Amazon CloudWatch Logs integration

## Before you begin
<a name="lw-sap-deploy-app-ase-single-before"></a>
+ Complete the [prerequisites](lw-sap-prerequisites.md) (IAM, networking, operating system image, instance access).
+ Upload your SAP ASE and SAP application installation media to an Amazon S3 bucket. The bucket name must begin with `launchwizard`. For details, see [Software downloads](lw-sap-software-downloads.md).
+ Decide on ASE data, log, and backup filesystem sizes and performance requirements. These are specified as JSON objects during deployment.

## Deploy using the console
<a name="lw-sap-deploy-app-ase-single-console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Create deployment**.

1. Select **SAP** as the workload, then **SAP applications on ASE database single instance deployment**. Choose **Launch deployment wizard**.

The wizard guides you through five steps:

1.  **Review Permissions** - Confirm the IAM role. Choose **Next**.

1.  **Define Infrastructure** - Enter the following:
   +  **Deployment name** - alphanumeric, no hyphens or spaces.
   +  **Key pair, VPC, Availability Zone, and subnet**.
   +  **Security groups** - create new or select existing.

     Choose **Next**.

1.  **Configure application settings** - Enter the following:
   +  **SAP SID and password**.
   +  **ASCS and PAS instance numbers**.
   +  **ASE data, log, and backup volume specifications** (size, IOPS, throughput).
   +  **SAP installation media S3 paths**.
   +  **Transport domain** - create new or use existing EFS.

     Choose **Next**.

1.  **Configure deployment** - Enter the following:
   +  **Operating system and version**.
   +  **Hostname** - max 13 characters.
   +  **Instance type**.
   +  **Backup volume type**.

     Choose **Next**.

1.  **Review and deploy** - Review your selections and choose **Deploy**. Deployment takes approximately 45 to 60 minutes.

## Deploy using the API
<a name="lw-sap-deploy-app-ase-single-api"></a>

Use the AWS CLI to create a deployment with a JSON specification file:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapNWOnAseSingle \
    --name "<DeploymentName>" \
    --specifications file://SapNWOnAseSingle.json \
    --region <region>
```

### Example specification files
<a name="_example_specification_files"></a>

#### Full deployment with SAP software
<a name="_full_deployment_with_sap_software"></a>

The following example deploys SAP NetWeaver 7.52 with ASE on a single instance. Replace the example values with your own.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "ApplicationSecurityGroupId": "sg-0def456789abcdef0",
  "EC2InstanceRoleName": "AmazonEC2RoleForLaunchWizard",
  "SapSysGroupId": "1001",
  "SapSid": "ASE",
  "SapPassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "SybSidUserId": "1002",
  "InstallSap": "Yes",
  "CentralSystemOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "CentralSystemAmiId": "ami-0abc123def456789a",
  "CentralSystemHostname": "asesingle",
  "CentralSystemVirtualHostname": "asesingle",
  "CentralSystemAutomaticRecovery": "Yes",
  "CentralSystemInstanceType": "m5.4xlarge",
  "DatabaseDataVolumeType": "gp3",
  "DatabaseLogVolumeType": "gp3",
  "DatabaseBackupVolumeType": "gp3",
  "ApplicationDataVolumeType": "gp3",
  "AseAbapDataFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseAbapLogFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseBackupFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"900\",\"throughPut\":\"250\"}]",
  "SapInstallationSpecifications": "{\"parameters\":{\"ASCS_INSTANCE_NR\":\"01\",\"CI_INSTANCE_NR\":\"02\",\"PRODUCT_ID\":\"sapNetWeaver-752\",\"SAPINST_CD_SAPCAR\":\"s3://launchwizard-mycompany-sapsoft/SAPCAR\",\"SAPINST_CD_SWPM\":\"s3://launchwizard-mycompany-sapsoft/SWPM\",\"SAPINST_CD_KERNEL\":\"s3://launchwizard-mycompany-sapsoft/KERNEL\",\"SAPINST_CD_LOAD\":\"s3://launchwizard-mycompany-sapsoft/EXPORT\",\"SAPINST_CD_RDBMS\":\"s3://launchwizard-mycompany-sapsoft/ASE\"}, \"onFailureBehaviour\": \"CONTINUE\"}",
  "SetupTransportDomainController": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

#### Infrastructure only
<a name="_infrastructure_only"></a>

The following example creates the single-instance infrastructure for ASE without installing any software.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "ApplicationSecurityGroupId": "sg-0def456789abcdef0",
  "EC2InstanceRoleName": "AmazonEC2RoleForLaunchWizard",
  "SapSysGroupId": "1001",
  "SapSid": "ASE",
  "SapPassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "SybSidUserId": "1002",
  "InstallSap": "No",
  "CentralSystemOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "CentralSystemAmiId": "ami-0abc123def456789a",
  "CentralSystemHostname": "asesingle",
  "CentralSystemAutomaticRecovery": "Yes",
  "CentralSystemInstanceType": "m5.4xlarge",
  "DatabaseDataVolumeType": "gp3",
  "DatabaseLogVolumeType": "gp3",
  "DatabaseBackupVolumeType": "gp3",
  "ApplicationDataVolumeType": "gp3",
  "AseAbapDataFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseAbapLogFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseBackupFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"900\",\"throughPut\":\"250\"}]",
  "SetupTransportDomainController": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

### Specification reference
<a name="_specification_reference"></a>

The following tables list all available parameters for the `SapNWOnAseSingle` deployment pattern, grouped by function. Parameters specific to ASE are marked with **(ASE)**.

#### Infrastructure and networking
<a name="_infrastructure_and_networking"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `KeyPairName`  | Yes | EC2 key pair name. | 
|  `VpcId`  | Yes | VPC ID. | 
|  `AvailabilityZone1PrivateSubnet1Id`  | Yes | Private subnet ID. | 
|  `Timezone`  | Yes | Time zone (for example, `UTC`). | 
|  `EnableEbsVolumeEncryption`  | Yes |  `Yes` or `No`. If `Yes`, provide `EbsKmsKeyArn`. | 
|  `EbsKmsKeyArn`  | Conditional | KMS key ARN. Required when encryption is enabled. | 
|  `EC2InstanceRoleName`  | Yes | IAM role name for the EC2 instance. | 
|  `EnableCloudwatchLogs`  | No |  `Yes` to send logs to CloudWatch Logs. | 
|  `SapVirtualIPOptIn`  | No | Opt in to virtual IP configuration. | 

#### Security groups
<a name="_security_groups"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `CreateSecurityGroup`  | Yes |  `Yes` to create new, `No` to use existing. | 
|  `DatabaseSecurityGroupId`  | Conditional | Existing database SG. Required when `CreateSecurityGroup` is `No`. | 
|  `ApplicationSecurityGroupId`  | Conditional | Existing application SG. Required when `CreateSecurityGroup` is `No`. | 
|  `NewDatabaseSecurityGroupName`  | Conditional | New database SG name. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewApplicationSecurityGroupName`  | Conditional | New application SG name. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewSecurityGroupRules`  | Conditional | Stringified JSON array of inbound rules. Required when `CreateSecurityGroup` is `Yes`. | 

#### Instance and SAP configuration
<a name="_instance_and_sap_configuration"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `CentralSystemOperatingSystem`  | Yes | OS label from the Launch Wizard for SAP dropdown. | 
|  `CentralSystemAmiId`  | Yes | AMI ID for the instance. | 
|  `CentralSystemHostname`  | Yes | Hostname. Max 13 characters. | 
|  `CentralSystemVirtualHostname`  | Yes | Virtual hostname for SAP. | 
|  `CentralSystemInstanceType`  | Yes | EC2 instance type. | 
|  `CentralSystemAutomaticRecovery`  | Yes |  `Yes` to enable CloudWatch recovery. | 
|  `SapSid`  | Yes | 3-character SAP SID. | 
|  `SapPassword`  | Yes | SAP system password. | 
|  `SidAdmUserId`  | No | User ID for the `<sid>adm` user. | 
|  `SybSidUserId` **(ASE)**  | Yes | User ID for the `syb<sid>` OS user. ASE-specific - no equivalent in HANA patterns. | 
|  `SapSysGroupId`  | Yes | GID for the `sapsys` group. | 

#### ASE storage specifications
<a name="_ase_storage_specifications"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseDataVolumeType`  | Yes | EBS volume type for ASE data devices: `gp2`, `gp3`, `io1`, `io2`. | 
|  `DatabaseLogVolumeType`  | Yes | EBS volume type for ASE log devices: `gp2`, `gp3`, `io1`, `io2`. | 
|  `DatabaseBackupVolumeType` **(ASE)**  | Yes | EBS volume type for ASE backup filesystem: `gp2`, `gp3`, `io1`, `io2`. | 
|  `ApplicationDataVolumeType`  | Yes | EBS type for application tier volumes. | 
|  `AseAbapDataFilesSpecifications` **(ASE)**  | Yes | Stringified JSON specifying ASE ABAP data filesystem sizing. See [format](lw-sap-deploy-api-reference.md). | 
|  `AseAbapLogFilesSpecifications` **(ASE)**  | Yes | Stringified JSON specifying ASE ABAP log filesystem sizing. See [format](lw-sap-deploy-api-reference.md). | 
|  `AseBackupFilesSpecifications` **(ASE)**  | Yes | Stringified JSON specifying ASE backup filesystem sizing. See [format](lw-sap-deploy-api-reference.md). | 

#### Software installation
<a name="_software_installation"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallSap`  | Yes |  `Yes` to install SAP application and ASE, `No` for infrastructure only. | 
|  `SapInstallationSpecifications`  | Conditional | Stringified JSON with SAP install parameters. Must use `{"parameters":{…​}}` wrapper. Required when `InstallSap` is `Yes`. | 
|  `ConfigurationScripts`  | No | Stringified JSON for pre/post deployment scripts. Node type: `DB`. | 
|  `SetupTransportDomainController`  | Yes |  `Yes` to create or attach EFS transport directory, `No` to skip. | 
|  `CreateTransportDomainControllerFileSystem`  | Conditional |  `Yes` to create new EFS, `No` to use existing. | 
|  `DisableDeploymentRollback`  | Yes |  `Yes` to keep resources on failure, `No` to roll back. | 
|  `SaveDeploymentArtifacts`  | Yes |  `Yes` to export to AWS Service Catalog. | 
|  `DeploymentArtifactsS3Uri`  | Conditional | S3 URI for Service Catalog artifacts. | 

### Parameter details
<a name="_parameter_details"></a>

Some parameters accept structured JSON values or enumerated strings. For detailed formats and examples, see [Additional API details](lw-sap-deploy-api-reference.md).