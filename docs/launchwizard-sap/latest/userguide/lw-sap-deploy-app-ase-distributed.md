

# Deploy SAP ABAP application on SAP ASE: Distributed

## Architecture overview
<a name="_architecture_overview"></a>

The following diagram shows the distributed deployment with separate EC2 instances for the SAP ASE database and the SAP application server, including ABAP SAP Central Services (ASCS), Primary Application Server (PAS), and an optional Additional Application Server (AAS).

![Architecture diagram of distributed SAP application and ASE database on separate instances.](https://docs.aws.amazon.com/launchwizard-sap/latest/userguide/images/deploy-app-ase-distributed-architecture.png)


Deployed resources include:
+ 1 EC2 instance for SAP ASE database
+ 1 EC2 instance for PAS (Primary Application Server with ASCS)
+ Optional: Additional Application Server (AAS) instances
+ EBS volumes for ASE data, log, and backup filesystems per specification
+ EBS volumes for application tier
+ Amazon EFS for transport directory
+ Security groups for database and application access
+ IAM instance profile with required permissions
+ Optional: Amazon CloudWatch Logs integration

## Before you begin
<a name="lw-sap-deploy-app-ase-distributed-before"></a>
+ Complete the [prerequisites](lw-sap-prerequisites.md) (IAM, networking, operating system image, instance access).
+ Upload your SAP ASE and SAP application installation media to an Amazon S3 bucket. The bucket name must begin with `launchwizard`. For details, see [Software downloads](lw-sap-software-downloads.md).
+ Decide on ASE data, log, and backup filesystem sizes. If deploying a Java stack, also prepare Java-specific data and log specifications.
+ Plan your instance topology: number of AAS instances and hostnames.

## Deploy using the console
<a name="lw-sap-deploy-app-ase-distributed-console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Create deployment**.

1. Select **SAP** as the workload, then **SAP applications on ASE database distributed deployment**. Choose **Launch deployment wizard**.

The wizard guides you through five steps:

1.  **Review Permissions** - Confirm the IAM role. Choose **Next**.

1.  **Define Infrastructure** - Enter the following:
   +  **Deployment name** - alphanumeric, no hyphens or spaces.
   +  **Key pair, VPC, Availability Zone, and subnet**.
   +  **Security groups** - create new or select existing.

     Choose **Next**.

1.  **Configure application settings** - Enter the following:
   +  **SAP SID and password**.
   +  **ASE database password**.
   +  **ASCS and PAS instance numbers**.
   +  **ASE data, log, and backup volume specifications**.
   +  **Java stack** - if deploying Java, provide Java SID and storage specifications.
   +  **SAP installation media S3 paths**.
   +  **Transport domain** - create new or use existing EFS.
   +  **Additional Application Servers** - optional.

     Choose **Next**.

1.  **Configure deployment** - Enter the following per node tier:
   +  **Database node** - OS, AMI, hostname, instance type.
   +  **PAS node** - OS, AMI, hostname, instance type.

     Choose **Next**.

1.  **Review and deploy** - Review your selections and choose **Deploy**. Distributed deployments take 45 to 75 minutes.

## Deploy using the API
<a name="lw-sap-deploy-app-ase-distributed-api"></a>

Use the AWS CLI to create a deployment with a JSON specification file:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapNWOnAseMulti \
    --name "<DeploymentName>" \
    --specifications file://SapNWOnAseMulti.json \
    --region <region>
```

### Example specification files
<a name="_example_specification_files"></a>

#### Full deployment: ABAP stack
<a name="_full_deployment_abap_stack"></a>

The following example deploys SAP NetWeaver 7.52 (ABAP) with ASE in a distributed configuration (separate DB and PAS nodes). Replace the example values with your own.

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
  "SapSysGroupId": "1001",
  "SapSid": "ASE",
  "DatabasePassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "SybSidUserId": "1002",
  "InstallSap": "Yes",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabaseHostname": "asedb",
  "DatabaseVirtualHostName": "asedb",
  "DatabaseInstanceType": "m5.4xlarge",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseDataVolumeType": "gp3",
  "DatabaseLogVolumeType": "gp3",
  "DatabaseBackupVolumeType": "gp3",
  "ApplicationDataVolumeType": "gp3",
  "AseAbapDataFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseAbapLogFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseBackupFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"900\",\"throughPut\":\"250\"}]",
  "PasOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "PasAmiId": "ami-0abc123def456789a",
  "PasHostname": "sappas",
  "PasInstanceType": "m5.xlarge",
  "PasAutomaticRecovery": "Yes",
  "InstallAas": "No",
  "SapInstallationSpecifications": "{\"parameters\":{\"ASCS_INSTANCE_NR\":\"01\",\"CI_INSTANCE_NR\":\"02\",\"PRODUCT_ID\":\"sapNetWeaver-752\",\"SAPINST_CD_SAPCAR\":\"s3://launchwizard-mycompany-sapsoft/SAPCAR\",\"SAPINST_CD_SWPM\":\"s3://launchwizard-mycompany-sapsoft/SWPM\",\"SAPINST_CD_KERNEL\":\"s3://launchwizard-mycompany-sapsoft/KERNEL\",\"SAPINST_CD_LOAD\":\"s3://launchwizard-mycompany-sapsoft/EXPORT\",\"SAPINST_CD_RDBMS\":\"s3://launchwizard-mycompany-sapsoft/ASE\"}, \"onFailureBehaviour\": \"CONTINUE\"}",
  "SetupTransportDomainController": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

#### Full deployment: Java stack
<a name="_full_deployment_java_stack"></a>

The following example deploys SAP NetWeaver Java 7.50 with ASE in a distributed configuration. Java deployments require additional parameters for the Java SID, Java user IDs, and Java-specific ASE storage specifications.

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
  "SapSysGroupId": "1001",
  "SapSid": "JVA",
  "DatabasePassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "SybSidUserId": "1002",
  "AseJavaSID": "JVD",
  "JavaSybSidUserId": "1006",
  "InstallSap": "Yes",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabaseHostname": "asedb",
  "DatabaseVirtualHostName": "asedb",
  "DatabaseInstanceType": "m5.4xlarge",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseDataVolumeType": "gp3",
  "DatabaseLogVolumeType": "gp3",
  "DatabaseBackupVolumeType": "gp3",
  "ApplicationDataVolumeType": "gp3",
  "AseAbapDataFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseAbapLogFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseJavaDataFilesSpecifications": "[{\"fileSize\":\"100\",\"IOPS\":\"3000\",\"throughPut\":\"250\"},{\"fileSize\":\"100\",\"IOPS\":\"3000\",\"throughPut\":\"250\"},{\"fileSize\":\"100\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseJavaLogFilesSpecifications": "[{\"fileSize\":\"105\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseBackupFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"900\",\"throughPut\":\"250\"}]",
  "PasOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "PasAmiId": "ami-0abc123def456789a",
  "PasHostname": "sappas",
  "PasInstanceType": "m5.xlarge",
  "PasAutomaticRecovery": "Yes",
  "InstallAas": "No",
  "SapInstallationSpecifications": "{\"parameters\":{\"JAVA_SCS_INSTANCE_NR\":\"11\",\"JAVA_CI_INSTANCE_NR\":\"13\",\"PRODUCT_ID\":\"sapNetweaverJavaOnly-750\",\"SAPINST_CD_SAPCAR\":\"s3://launchwizard-mycompany-sapsoft/SAPCAR\",\"SAPINST_CD_SWPM\":\"s3://launchwizard-mycompany-sapsoft/SWPM\",\"SAPINST_CD_KERNEL\":\"s3://launchwizard-mycompany-sapsoft/KERNEL\",\"SAPINST_CD_LOAD\":\"s3://launchwizard-mycompany-sapsoft/EXPORT\",\"SAPINST_CD_RDBMS\":\"s3://launchwizard-mycompany-sapsoft/ASE\"}, \"onFailureBehaviour\": \"CONTINUE\"}",
  "SetupTransportDomainController": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

#### Infrastructure only
<a name="_infrastructure_only"></a>

The following example creates the distributed ASE infrastructure (separate DB and application EC2 instances) without installing any software.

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
  "SapSysGroupId": "1001",
  "SapSid": "ASE",
  "DatabasePassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "SybSidUserId": "1002",
  "InstallSap": "No",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabaseHostname": "asedb",
  "DatabaseInstanceType": "m5.4xlarge",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseDataVolumeType": "gp3",
  "DatabaseLogVolumeType": "gp3",
  "DatabaseBackupVolumeType": "gp3",
  "ApplicationDataVolumeType": "gp3",
  "AseAbapDataFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseAbapLogFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"3000\",\"throughPut\":\"250\"}]",
  "AseBackupFilesSpecifications": "[{\"fileSize\":\"300\",\"IOPS\":\"900\",\"throughPut\":\"250\"}]",
  "PasOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "PasAmiId": "ami-0abc123def456789a",
  "PasHostname": "sappas",
  "PasInstanceType": "m5.xlarge",
  "PasAutomaticRecovery": "Yes",
  "InstallAas": "No",
  "SetupTransportDomainController": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

### Specification reference
<a name="_specification_reference"></a>

The following tables list all available parameters for the `SapNWOnAseMulti` deployment pattern, grouped by function. This pattern uses `Database*` and `Pas*` prefixes for separate nodes. Parameters specific to ASE are marked with **(ASE)**.

#### Infrastructure and networking
<a name="_infrastructure_and_networking"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `KeyPairName`  | Yes | EC2 key pair name. | 
|  `VpcId`  | Yes | VPC ID. | 
|  `AvailabilityZone1PrivateSubnet1Id`  | Yes | Private subnet ID. | 
|  `Timezone`  | Yes | Time zone (for example, `UTC`). | 
|  `EnableEbsVolumeEncryption`  | Yes |  `Yes` or `No`. | 
|  `EbsKmsKeyArn`  | Conditional | KMS key ARN. | 
|  `EnableCloudwatchLogs`  | No |  `Yes` to send logs to CloudWatch Logs. | 
|  `SapVirtualIPOptIn`  | No | Opt in to virtual IP configuration. | 
|  `CustomerTags`  | No | Resource tags as stringified JSON. | 
|  `DedicatedHostId`  | No | Dedicated Host ID. | 

#### Security groups
<a name="_security_groups"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `CreateSecurityGroup`  | Yes |  `Yes` to create new, `No` to use existing. | 
|  `DatabaseSecurityGroupId`  | Conditional | Existing database SG. | 
|  `ApplicationSecurityGroupId`  | Conditional | Existing application SG. | 
|  `NewDatabaseSecurityGroupName`  | Conditional | New database SG name. | 
|  `NewApplicationSecurityGroupName`  | Conditional | New application SG name. | 
|  `NewSecurityGroupRules`  | Conditional | Stringified JSON array of inbound rules. | 

#### Database node (ASE)
<a name="_database_node_ase"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseOperatingSystem`  | Yes | OS label for the ASE database node. | 
|  `DatabaseAmiId`  | Yes | AMI ID for the database node. | 
|  `DatabaseHostname`  | Yes | Hostname for the database node. Max 13 characters. | 
|  `DatabaseVirtualHostName`  | No | Virtual hostname for the database. | 
|  `DatabaseInstanceType`  | Yes | EC2 instance type for the database node. | 
|  `DatabaseAutomaticRecovery`  | Yes |  `Yes` to enable CloudWatch recovery. | 
|  `DatabasePassword`  | Yes | ASE database password. | 
|  `DatabasePrimaryByoip`  | No | Private IPv4 for the database node. | 
|  `DatabasePrimaryVirtualByoip`  | No | Virtual IP for the database node. | 
|  `DatabaseRhelByosUserName`  | Conditional | RHEL BYOS username. | 
|  `DatabaseRhelByosUserPassword`  | Conditional | RHEL BYOS password. | 
|  `DatabaseSlesByosRegistrationCode`  | Conditional | SUSE BYOS registration code. | 

#### ASE storage specifications
<a name="_ase_storage_specifications"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseDataVolumeType`  | Yes | EBS volume type for ASE data: `gp2`, `gp3`, `io1`, `io2`. | 
|  `DatabaseLogVolumeType`  | Yes | EBS volume type for ASE logs. | 
|  `DatabaseBackupVolumeType` **(ASE)**  | Yes | EBS volume type for ASE backup filesystem. | 
|  `ApplicationDataVolumeType`  | Yes | EBS type for application tier volumes. | 
|  `AseAbapDataFilesSpecifications` **(ASE)**  | Yes | Stringified JSON for ABAP data filesystem sizing (`fileSize`, `numberOfFiles`, `IOPS`, `throughPut`). | 
|  `AseAbapLogFilesSpecifications` **(ASE)**  | Yes | Stringified JSON for ABAP log filesystem sizing. | 
|  `AseBackupFilesSpecifications` **(ASE)**  | Yes | Stringified JSON for backup filesystem sizing. | 
|  `AseJavaDataFilesSpecifications` **(ASE)**  | Conditional | Stringified JSON for Java stack data filesystem. Required for Java deployments. | 
|  `AseJavaLogFilesSpecifications` **(ASE)**  | Conditional | Stringified JSON for Java stack log filesystem. Required for Java deployments. | 

#### PAS node and AAS
<a name="_pas_node_and_aas"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `PasOperatingSystem`  | Yes | OS label for the PAS node. | 
|  `PasAmiId`  | Yes | AMI ID for the PAS node. | 
|  `PasHostname`  | Yes | Hostname for the PAS node. | 
|  `PasInstanceType`  | Yes | EC2 instance type for PAS. | 
|  `PasAutomaticRecovery`  | Yes |  `Yes` to enable CloudWatch recovery. | 
|  `PasByoip`  | No | Private IPv4 for PAS. | 
|  `PasVirtualHostname`  | No | Virtual hostname for PAS. | 
|  `PasVirtualByoip`  | No | Virtual IP for PAS. | 
|  `PasRhelByosUsername`  | Conditional | RHEL BYOS username for PAS. | 
|  `PasRhelByosUserPassword`  | Conditional | RHEL BYOS password for PAS. | 
|  `PasSlesByosRegistrationCode`  | Conditional | SUSE BYOS code for PAS. | 
|  `InstallAas`  | Yes |  `Yes` to deploy AAS instances, `No` to skip. | 
|  `AasInstanceType`  | Conditional | Instance type for AAS. | 
|  `AasHostCount`  | Conditional | Number of AAS instances. | 
|  `AasHostnames`  | Conditional | Comma-separated AAS hostnames. | 
|  `AasAutomaticRecovery`  | Conditional | CloudWatch recovery for AAS. | 
|  `AasByoip`  | No | Private IPs for AAS nodes. | 
|  `AasVirtualByoip`  | No | Virtual IPs for AAS nodes. | 
|  `AasVirtualHostnames`  | No | Virtual hostnames for AAS nodes. | 

#### Java stack (optional) **(ASE)**
<a name="_java_stack_optional_ase"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `AseJavaSID` **(ASE)**  | Conditional | Java stack ASE SID. Required for Java deployments. | 
|  `JavaSidUserId` **(ASE)**  | Conditional | User ID for the Java `<sid>adm` user. | 
|  `JavaSybSidUserId` **(ASE)**  | Conditional | User ID for the Java `syb<sid>` user. | 

#### Software installation
<a name="_software_installation"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallSap`  | Yes |  `Yes` to install SAP application and ASE, `No` for infrastructure only. | 
|  `SapSid`  | Yes | 3-character SAP SID. | 
|  `SapPassword`  | Yes | SAP system password. | 
|  `SidAdmUserId`  | No | User ID for `<sid>adm`. | 
|  `SybSidUserId` **(ASE)**  | Yes | User ID for `syb<sid>` OS user. | 
|  `SapSysGroupId`  | Yes | GID for `sapsys` group. | 
|  `SapInstallationSpecifications`  | Conditional | Stringified JSON with SAP install parameters. Must use `{"parameters":{…​}}` wrapper. | 
|  `ConfigurationScripts`  | No | Stringified JSON for pre/post deployment scripts. | 
|  `SetupTransportDomainController`  | Yes |  `Yes` to create or attach EFS transport, `No` to skip. | 
|  `CreateTransportDomainControllerFileSystem`  | Conditional |  `Yes` to create new EFS, `No` to use existing. | 
|  `TransportDomainControllerFileSystemId`  | Conditional | Existing EFS ID. | 
|  `DisableDeploymentRollback`  | Yes |  `Yes` or `No`. | 
|  `SaveDeploymentArtifacts`  | Yes |  `Yes` or `No`. | 
|  `DeploymentArtifactsS3Uri`  | Conditional | S3 URI for Service Catalog artifacts. | 

## After deployment
<a name="lw-sap-deploy-app-ase-distributed-after"></a>

### Verify the deployment
<a name="_verify_the_deployment"></a>

1. In the Launch Wizard for SAP console, confirm the deployment status is **Completed**.

1. Connect to the database node and verify ASE:

   ```bash
   sudo su - syb<sid>
   showserver
   ```

1. Connect to the PAS node and verify SAP application:

   ```bash
   sudo su - <sid>adm
   sapcontrol -nr <ascs-instance-number> -function GetProcessList
   sapcontrol -nr <pas-instance-number> -function GetProcessList
   ```

1. If AAS deployed, verify each AAS instance is running.

### Recommended next steps
<a name="_recommended_next_steps"></a>
+ Apply the latest SAP ASE patches and OS patches on all nodes.
+ Configure ASE database backups.
+ Set up monitoring with Amazon CloudWatch.
+ Review the deployed resources and cost in the Launch Wizard for SAP console.

### Manage the deployment
<a name="_manage_the_deployment"></a>

For information about viewing, modifying, and deleting deployments, see [Manage deployments](lw-sap-manage.md).