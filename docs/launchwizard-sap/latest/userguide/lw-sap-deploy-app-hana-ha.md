

# Deploy SAP ABAP application on SAP HANA: High availability

## Architecture overview
<a name="_architecture_overview"></a>

The following diagram shows the high availability (HA) deployment across two Availability Zones. The SAP HANA database uses HANA System Replication with a Pacemaker cluster managing failover. ABAP SAP Central Services (ASCS) and Enqueue Replication Server (ERS) run on separate instances with Pacemaker managing application-tier failover. An overlay IP provides transparent client routing.

![Architecture diagram of SAP application HA with HANA and ASCS failover across Availability Zones.](https://docs.aws.amazon.com/launchwizard-sap/latest/userguide/images/deploy-app-hana-ha-architecture.png)


Deployed resources include:
+ 2 EC2 instances for SAP HANA (primary in AZ1, secondary in AZ2) with synchronous HANA System Replication
+ 1 EC2 instance for ASCS (ABAP Central Services)
+ 1 EC2 instance for ERS (Enqueue Replication Server)
+ 1 EC2 instance for PAS (Primary Application Server)
+ Optional: Additional Application Server (AAS) instances
+ Optional: SAP Web Dispatcher with load balancer
+ Pacemaker cluster with `fence_aws` STONITH agent for database HA
+ Overlay IP for client connection routing
+ Amazon EFS for `/sapmnt` and `/usr/sap/trans` (shared across nodes)
+ EBS volumes per node for data, log, and shared filesystems
+ Security groups for database and application access

## Before you begin
<a name="lw-sap-deploy-app-hana-ha-before"></a>
+ Complete the [prerequisites](lw-sap-prerequisites.md) (IAM, networking, operating system image, instance access).
+ Upload your SAP HANA and SAP application installation media to an Amazon S3 bucket. The bucket name must begin with `launchwizard`. For details, see [Software downloads](lw-sap-software-downloads.md).
+ Prepare two private subnets in different Availability Zones for HA. The HANA primary, ASCS, and PAS deploy in AZ1; the HANA secondary and ERS deploy in AZ2.
+ Choose an overlay IP address that is outside your VPC CIDR range for Pacemaker to manage (for example, `192.168.1.1`).
+ Choose unique Pacemaker tag, HSR site names, and hostnames for all nodes.
+ Decide whether to install SAP Web Dispatcher and/or Additional Application Servers.

## Deploy using the console
<a name="lw-sap-deploy-app-hana-ha-console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Create deployment**.

1. Select **SAP** as the workload, then **SAP applications on HANA database high availability deployment**. Choose **Launch deployment wizard**.

The wizard guides you through five steps:

1.  **Review Permissions** - Confirm the IAM role. Choose **Next**.

1.  **Define Infrastructure** - Enter the following:
   +  **Deployment name** - alphanumeric, no hyphens or spaces.
   +  **Key pair, VPC, and subnets** - select resources in two Availability Zones.
   +  **Security groups** - create new or select existing.
   +  **Overlay IP address** - a virtual IP outside your VPC CIDR for Pacemaker failover.

     Choose **Next**.

1.  **Configure application settings** - Enter the following:
   +  **HANA SID, instance number, and password**.
   +  **SAP SID and password** for the application layer.
   +  **ASCS instance number** and **ERS instance number**.
   +  **PAS instance number** (from SapInstallationSpecifications).
   +  **HSR primary and secondary site names** (alphanumeric only).
   +  **Pacemaker tag** - alphanumeric only, unique per account and Region.
   +  **SAP installation media S3 paths** (SAPCAR, SWPM, Kernel, Export, RDB, RDB Client).
   +  **Transport domain** - create new or use existing EFS.
   +  **Additional Application Servers** - optional, specify count and hostnames.

     Choose **Next**.

1.  **Configure deployment** - Enter the following per node tier:
   +  **Database nodes** - OS, AMI, hostname (primary and secondary), instance type.
   +  **Capacity Reservation** - optional, for the database nodes. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations).
   +  **ASCS node** - OS, AMI, hostname, instance type.
   +  **ERS node** - OS, AMI, hostname, instance type.
   +  **PAS node** - OS, AMI, hostname, instance type.
   +  **Web Dispatcher** - optional, with load balancer configuration.
   +  **Backup** - choose backup method.

     Choose **Next**.

1.  **Review and deploy** - Review your selections and choose **Deploy**. HA deployments take 60 to 120 minutes.

## Deploy using the API
<a name="lw-sap-deploy-app-hana-ha-api"></a>

Use the AWS CLI to create a deployment with a JSON specification file:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapNWOnHanaHA \
    --name "<DeploymentName>" \
    --specifications file://SapNWOnHanaHA.json \
    --region <region>
```

### Example specification files
<a name="_example_specification_files"></a>

#### Full deployment with SAP software
<a name="_full_deployment_with_sap_software"></a>

The following example deploys S/4HANA 2023 with HANA HA across two Availability Zones, including one AAS instance for application-tier redundancy. Replace the example values with your own.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "AvailabilityZone2PrivateSubnet1Id": "subnet-0def456789abcdef0",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "ApplicationSecurityGroupId": "sg-0def456789abcdef0",
  "SapSysGroupId": "1001",
  "DatabaseSystemId": "HDB",
  "DatabaseInstanceNumber": "00",
  "DatabasePassword": "<YourSecurePassword>",
  "SapSid": "S4P",
  "SapPassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "InstallDatabaseSoftware": "Yes",
  "InstallSap": "Yes",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabasePrimaryHostname": "hanapr",
  "DatabaseSecondaryHostname": "hanast",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseVirtualIpAddress": "192.168.1.1",
  "DatabasePrimarySiteName": "WS1",
  "DatabaseSecondarySiteName": "WS2",
  "DatabasePacemakerTag": "sapHanaHaCluster",
  "DatabaseLogVolumeType": "gp3",
  "AscsOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "AscsAmiId": "ami-0abc123def456789a",
  "AscsHostname": "sapascs",
  "AscsInstanceNumber": "01",
  "AscsInstanceType": "m5.xlarge",
  "ErsOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "ErsAmiId": "ami-0abc123def456789a",
  "ErsHostname": "sapers",
  "ErsInstanceNumber": "10",
  "ErsInstanceType": "m5.xlarge",
  "PasOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "PasAmiId": "ami-0abc123def456789a",
  "PasHostname": "sappas",
  "PasInstanceType": "m5.xlarge",
  "PasAutomaticRecovery": "Yes",
  "InstallAas": "Yes",
  "AasHostCount": "1",
  "AasInstanceType": "m5.xlarge",
  "AasHostnames": "sapaas1",
  "AasAutomaticRecovery": "Yes",
  "ApplicationDataVolumeType": "gp3",
  "DatabaseInstallationMediaS3Uri": "s3://launchwizard-mycompany-sapsoft/HANA/install",
  "SapInstallationSpecifications": "{\"parameters\":{\"CI_INSTANCE_NR\":\"02\",\"PRODUCT_ID\":\"saps4hana-2023\",\"HDB_SCHEMA_NAME\":\"SAPABAP1\",\"ASCS_VIRTUAL_HOSTNAME\":\"sapvirascs\",\"ASCS_OVERLAY_IP\":\"192.168.2.1\",\"ERS_VIRTUAL_HOSTNAME\":\"sapvirers\",\"ERS_OVERLAY_IP\":\"192.168.2.2\",\"DB_VIRTUAL_HOSTNAME\":\"sapvirdb\",\"SAP_PACEMAKER_TAG\":\"sapHanaHaCluster\",\"SAPINST_CD_SAPCAR\":\"s3://launchwizard-mycompany-sapsoft/SAPCAR\",\"SAPINST_CD_SWPM\":\"s3://launchwizard-mycompany-sapsoft/SWPM\",\"SAPINST_CD_KERNEL\":\"s3://launchwizard-mycompany-sapsoft/KERNEL\",\"SAPINST_CD_LOAD\":\"s3://launchwizard-mycompany-sapsoft/EXPORT\",\"SAPINST_CD_RDBMS\":\"s3://launchwizard-mycompany-sapsoft/RDB\",\"SAPINST_CD_RDBMS_CLIENT\":\"s3://launchwizard-mycompany-sapsoft/RDBCLIENT\"}, \"onFailureBehaviour\": \"CONTINUE\"}",
  "SetupTransportDomainController": "No",
  "InstallSapWebDispatcher": "No",
  "InstallWebDispatcherLoadBalancer": "No",
  "InstallAwsBackintAgent": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

#### Infrastructure only
<a name="_infrastructure_only"></a>

The following example creates the HA infrastructure (EC2 instances, EBS volumes, security groups, overlay IP routes) without installing HANA or SAP software. Use this when you want Launch Wizard to provision the infrastructure and install the software yourself.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "AvailabilityZone2PrivateSubnet1Id": "subnet-0def456789abcdef0",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "ApplicationSecurityGroupId": "sg-0def456789abcdef0",
  "SapSysGroupId": "1001",
  "DatabaseSystemId": "HDB",
  "DatabaseInstanceNumber": "00",
  "DatabasePassword": "<YourSecurePassword>",
  "SapSid": "S4P",
  "SapPassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "InstallDatabaseSoftware": "No",
  "InstallSap": "No",
  "InstallAwsBackintAgent": "No",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabasePrimaryHostname": "hanapr",
  "DatabaseSecondaryHostname": "hanast",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseVirtualIpAddress": "192.168.1.1",
  "DatabasePrimarySiteName": "WS1",
  "DatabaseSecondarySiteName": "WS2",
  "DatabasePacemakerTag": "sapHanaHaCluster",
  "DatabaseLogVolumeType": "gp3",
  "AscsOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "AscsAmiId": "ami-0abc123def456789a",
  "AscsHostname": "sapascs",
  "AscsInstanceNumber": "01",
  "AscsInstanceType": "m5.xlarge",
  "ErsOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "ErsAmiId": "ami-0abc123def456789a",
  "ErsHostname": "sapers",
  "ErsInstanceNumber": "10",
  "ErsInstanceType": "m5.xlarge",
  "PasOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "PasAmiId": "ami-0abc123def456789a",
  "PasHostname": "sappas",
  "PasInstanceType": "m5.xlarge",
  "PasAutomaticRecovery": "Yes",
  "InstallAas": "No",
  "ApplicationDataVolumeType": "gp3",
  "SetupTransportDomainController": "No",
  "InstallSapWebDispatcher": "No",
  "InstallWebDispatcherLoadBalancer": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

### Specification reference
<a name="_specification_reference"></a>

The following tables list all available parameters for the `SapNWOnHanaHA` deployment pattern, grouped by function. Parameters specific to the HA pattern are marked with **(HA)**.

#### Infrastructure and networking
<a name="_infrastructure_and_networking"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `KeyPairName`  | Yes | EC2 key pair name. | 
|  `VpcId`  | Yes | VPC ID. | 
|  `AvailabilityZone1PrivateSubnet1Id`  | Yes | Primary AZ private subnet. | 
|  `AvailabilityZone1PrivateSubnet2Id`  | No | Second subnet in AZ1 (for Web Dispatcher or AAS). | 
|  `AvailabilityZone2PrivateSubnet1Id` **(HA)**  | Yes | Secondary AZ private subnet for HANA standby and ERS. | 
|  `AvailabilityZone2PrivateSubnet2Id` **(HA)**  | No | Second subnet in AZ2. | 
|  `Timezone`  | Yes | Time zone (for example, `UTC`). | 
|  `EnableEbsVolumeEncryption`  | Yes |  `Yes` or `No`. If `Yes`, provide `EbsKmsKeyArn`. | 
|  `EbsKmsKeyArn`  | Conditional | KMS key ARN. Required when `EnableEbsVolumeEncryption` is `Yes`. | 
|  `DomainName`  | No | Domain name for FQDN. | 
|  `HostedZoneName`  | No | Route 53 hosted zone name. | 
|  `HostedZoneId`  | Conditional | Route 53 hosted zone ID. Required when `HostedZoneName` is specified. | 
|  `ProxyServerAddress`  | No | HTTP proxy address. | 
|  `NoProxy`  | No | Comma-separated proxy bypass list. | 
|  `SnsTopicArn`  | No | SNS topic for deployment notifications. | 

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

#### Database nodes (HANA primary and secondary)
<a name="_database_nodes_hana_primary_and_secondary"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseOperatingSystem`  | Yes | OS label for HANA nodes. | 
|  `DatabaseAmiId`  | Yes | AMI ID for HANA nodes. | 
|  `DatabasePrimaryHostname` **(HA)**  | Yes | Hostname for primary HANA node. Max 13 characters. | 
|  `DatabaseSecondaryHostname` **(HA)**  | Yes | Hostname for secondary HANA node. Max 13 characters. | 
|  `DatabaseInstanceType`  | Yes | EC2 instance type for both HANA nodes. | 
|  `DatabasePrimaryByoip` **(HA)**  | No | Private IPv4 for primary node. | 
|  `DatabaseStandbyByoips` **(HA)**  | No | Private IPv4 for secondary node. | 
|  `DedicatedHostId`  | No | Dedicated Host ID for High Memory instances. | 
|  `DatabaseSystemId`  | Yes | 3-character SAP HANA SID. | 
|  `DatabaseInstanceNumber`  | Yes | HANA instance number, `00` to `97`. | 
|  `DatabasePassword`  | Conditional | HANA database password. Required when `InstallDatabaseSoftware` is `Yes`. | 
|  `DatabaseRhelByosUsername`  | Conditional | RHEL BYOS username. | 
|  `DatabaseRhelByosUserPassword`  | Conditional | RHEL BYOS password. | 
|  `DatabaseSlesByosRegistrationCode`  | Conditional | SUSE BYOS registration code. | 

#### Capacity Reservations for database instances
<a name="_capacity_reservations_for_database_instances"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseCapacityReservationTarget`  | No |  `None` (default), `CapacityReservationId`, or `CapacityReservationGroup`. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations). | 
|  `DatabasePrimaryCapacityReservationId`  | Conditional | Capacity Reservation ID for the primary database node. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId`. | 
|  `DatabaseSecondaryCapacityReservationId` **(HA)**  | Conditional | Capacity Reservation ID for the secondary database node, in the second Availability Zone. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId`. | 
|  `DatabaseCapacityReservationGroupArn`  | Conditional | ARN of the Capacity Reservation group. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationGroup`. | 
|  `DatabaseCapacityReservationOnly`  | No |  `Yes` (default) to fail the launch when the group does not have enough available capacity, `No` to launch into On-Demand capacity instead. Applies to a group target only. | 

#### High availability (database)
<a name="_high_availability_database"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseVirtualIpAddress` **(HA)**  | Yes | Overlay IP for client connections. Must be outside VPC CIDR. Pacemaker moves this IP during failover. | 
|  `DatabasePrimarySiteName` **(HA)**  | Yes | HSR primary site name (alphanumeric only). | 
|  `DatabaseSecondarySiteName` **(HA)**  | Yes | HSR secondary site name (alphanumeric only). | 
|  `DatabasePacemakerTag` **(HA)**  | Yes | Unique Pacemaker cluster tag. Alphanumeric only - no hyphens. Must be unique per account and Region. | 

#### ASCS node **(HA)**
<a name="_ascs_node_ha"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `AscsOperatingSystem`  | Yes | OS label for the ASCS node. | 
|  `AscsAmiId`  | Yes | AMI ID for the ASCS node. | 
|  `AscsHostname`  | Yes | Hostname for the ASCS node. Max 13 characters. | 
|  `AscsInstanceNumber`  | Yes | ASCS instance number (for example, `01`). | 
|  `AscsInstanceType`  | Yes | EC2 instance type for the ASCS node. | 
|  `AscsByoip`  | No | Private IPv4 for the ASCS node. | 
|  `AscsRhelByosUsername`  | Conditional | RHEL BYOS username for ASCS. | 
|  `AscsRhelByosUserPassword`  | Conditional | RHEL BYOS password for ASCS. | 
|  `AscsSlesByosRegistrationCode`  | Conditional | SUSE BYOS registration code for ASCS. | 

#### ERS node **(HA)**
<a name="_ers_node_ha"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `ErsOperatingSystem`  | Yes | OS label for the ERS node. | 
|  `ErsAmiId`  | Yes | AMI ID for the ERS node. | 
|  `ErsHostname`  | Yes | Hostname for the ERS node. Max 13 characters. | 
|  `ErsInstanceNumber`  | Yes | ERS instance number (for example, `10`). | 
|  `ErsInstanceType`  | Yes | EC2 instance type for the ERS node. | 
|  `ErsByoip`  | No | Private IPv4 for the ERS node. | 
|  `ErsRhelByosUsername`  | Conditional | RHEL BYOS username for ERS. | 
|  `ErsRhelByosUserPassword`  | Conditional | RHEL BYOS password for ERS. | 
|  `ErsSlesByosRegistrationCode`  | Conditional | SUSE BYOS registration code for ERS. | 

#### PAS node and AAS
<a name="_pas_node_and_aas"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `PasOperatingSystem`  | Yes | OS label for the PAS node. | 
|  `PasAmiId`  | Yes | AMI ID for the PAS node. | 
|  `PasHostname`  | Yes | Hostname for the PAS node. Max 13 characters. | 
|  `PasInstanceType`  | Yes | EC2 instance type for the PAS node. | 
|  `PasAutomaticRecovery`  | Yes |  `Yes` to enable CloudWatch recovery for the PAS node. | 
|  `PasByoip`  | No | Private IPv4 for the PAS node. | 
|  `PasRhelByosUsername`  | Conditional | RHEL BYOS username for PAS. | 
|  `PasRhelByosUserPassword`  | Conditional | RHEL BYOS password for PAS. | 
|  `PasSlesByosRegistrationCode`  | Conditional | SUSE BYOS registration code for PAS. | 
|  `InstallAas`  | Yes |  `Yes` to deploy Additional Application Servers, `No` to skip. | 
|  `AasInstanceType`  | Conditional | Instance type for AAS nodes. Required when `InstallAas` is `Yes`. | 
|  `AasHostCount`  | Conditional | Number of AAS instances. Required when `InstallAas` is `Yes`. | 
|  `AasHostnames`  | Conditional | Comma-separated AAS hostnames. Required when `InstallAas` is `Yes`. | 
|  `AasAutomaticRecovery`  | Conditional | CloudWatch recovery for AAS nodes. Required when `InstallAas` is `Yes`. | 
|  `AasByoip`  | No | Private IPv4 addresses for AAS nodes. | 

#### Storage
<a name="_storage"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseLogVolumeType`  | Yes | EBS volume type for HANA logs: `gp2`, `gp3`, `io1`, `io2`. | 
|  `DatabaseDataVolumeType`  | No | EBS type for HANA data. Default: same as log type. | 
|  `DatabaseOthersVolumeType`  | No | EBS type for other volumes. Default: `gp3`. | 
|  `ApplicationDataVolumeType`  | Yes | EBS type for application tier volumes. | 
|  `DatabaseDataFsxVolumeSize`  | Conditional | FSx data volume size in GB. | 
|  `DatabaseLogFsxVolumeSize`  | Conditional | FSx log volume size in GB. | 
|  `DatabaseOtherFsxVolumeSize`  | Conditional | FSx other volume size in GB. | 

#### Software installation and backup
<a name="_software_installation_and_backup"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallDatabaseSoftware`  | Yes |  `Yes` to install HANA, `No` for infrastructure only. | 
|  `InstallSap`  | Yes |  `Yes` to install the SAP application, `No` to skip. | 
|  `SapSid`  | Yes | 3-character SAP application SID. | 
|  `SapPassword`  | Yes | SAP system password. | 
|  `SidAdmUserId`  | Yes | User ID for the `<sid>adm` user. | 
|  `SapSysGroupId`  | Yes | GID for the `sapsys` group. | 
|  `DatabaseInstallationMediaS3Uri`  | Conditional | S3 URI for HANA installation media. | 
|  `SapInstallationSpecifications`  | Conditional | Stringified JSON with SAP install parameters. Must use `{"parameters":{…​}}` wrapper. | 
|  `SetupTransportDomainController`  | Yes |  `Yes` to create or attach EFS transport directory, `No` to skip. | 
|  `CreateTransportDomainControllerFileSystem`  | Conditional |  `Yes` to create new EFS, `No` to use existing. | 
|  `TransportDomainControllerFileSystemId`  | Conditional | Existing EFS ID. | 
|  `InstallAwsBackintAgent`  | Yes |  `Yes` or `No`. | 
|  `BackintSpecifications`  | Conditional | Stringified JSON with backup configuration. | 
|  `ConfigurationScripts`  | No | Stringified JSON for pre/post deployment scripts. | 
|  `DisableDeploymentRollback`  | Yes |  `Yes` to keep resources on failure, `No` to roll back. | 
|  `SaveDeploymentArtifacts`  | Yes |  `Yes` to export to AWS Service Catalog. | 
|  `DeploymentArtifactsS3Uri`  | Conditional | S3 URI for Service Catalog artifacts. | 

#### SAP Web Dispatcher (optional)
<a name="_sap_web_dispatcher_optional"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallSapWebDispatcher`  | No |  `Yes` to deploy Web Dispatcher, `No` to skip. | 
|  `InstallWebDispatcherLoadBalancer`  | Yes |  `Yes` to deploy a load balancer for Web Dispatcher. | 
|  `WebDispatcherSystemId`  | Conditional | Web Dispatcher SID. | 
|  `WebDispatcherInstanceNumber`  | Conditional | Web Dispatcher instance number. | 
|  `WebDispatcherVersion`  | Conditional | Web Dispatcher software version. | 
|  `WebDispatcherOperatingSystem`  | Conditional | OS label for Web Dispatcher nodes. | 
|  `WebDispatcherAmiId`  | Conditional | AMI ID for Web Dispatcher. | 
|  `WebDispatcherInstanceType`  | Conditional | Instance type for Web Dispatcher. | 
|  `WebDispatcherServerHostname`  | Conditional | Primary Web Dispatcher hostname. | 
|  `WebDispatcherSecondaryServerHostname`  | Conditional | Secondary Web Dispatcher hostname (HA). | 
|  `WebDispatcherAutoRecovery`  | Conditional | CloudWatch recovery for Web Dispatcher nodes. | 
|  `WebDispatcherSecurityGroupId`  | Conditional | Existing SG for Web Dispatcher. | 
|  `NewWebDispatcherSecurityGroupName`  | Conditional | New SG name for Web Dispatcher. | 
|  `WebDispatcherAdminUserId`  | Conditional | Admin user ID for Web Dispatcher. | 
|  `WdByoip`  | Conditional | Primary Web Dispatcher IP. | 
|  `WdSecondaryByoip`  | Conditional | Secondary Web Dispatcher IP. | 
|  `WdVirtualByoip`  | Conditional | Virtual IP for primary WD. | 
|  `WdSecondaryVirtualByoip`  | Conditional | Virtual IP for secondary WD. | 
|  `WebDispatcherServerVirtualHostname`  | Conditional | Virtual hostname for primary WD. | 
|  `WebDispatcherSecondaryServerVirtualHostname`  | Conditional | Virtual hostname for secondary WD. | 
|  `WebDispatcherRhelByosUserName`  | Conditional | RHEL BYOS username for WD. | 
|  `WebDispatcherRhelByosUserPassword`  | Conditional | RHEL BYOS password for WD. | 
|  `WebDispatcherSlesByosRegistrationCode`  | Conditional | SUSE BYOS code for WD. | 
|  `WebDispatcherAvailabilityZone1PrivateSubnetId`  | Conditional | AZ1 subnet for WD. | 
|  `WebDispatcherAvailabilityZone2PrivateSubnetId`  | Conditional | AZ2 subnet for WD. | 
|  `WebDispatcherLoadBalancerType`  | Conditional |  `ALB` (Application Load Balancer) or `NLB` (Network Load Balancer). | 
|  `WebDispatcherLoadBalancerInternetFacing`  | Conditional |  `Yes` for internet-facing, `No` for internal. | 
|  `WebDispatcherLoadBalancerSecurityGroupId`  | Conditional | SG for the load balancer. | 
|  `WebDispatcherNewLoadBalancerSecurityGroupName`  | Conditional | New SG name for the load balancer. | 
|  `WebDispatcherLoadBalancerAvailabilityZone1SubnetId`  | Conditional | AZ1 subnet for the load balancer. | 
|  `WebDispatcherLoadBalancerAvailabilityZone2SubnetId`  | Conditional | AZ2 subnet for the load balancer. | 
|  `WebDispatcherLoadBalancerSecureProtocolEnabled`  | Conditional |  `Yes` to enable HTTPS. | 
|  `WebDispatcherLoadBalancerACMCertificateArn`  | Conditional | ACM certificate ARN for HTTPS. | 
|  `WebDispatcherPrimaryVirtualHostname`  | Conditional | Virtual hostname for primary Web Dispatcher (HA with virtual IP). | 
|  `WebDispatcherSecondaryVirtualHostname`  | Conditional | Virtual hostname for secondary Web Dispatcher (HA with virtual IP). | 

## After deployment
<a name="lw-sap-deploy-app-hana-ha-after"></a>

### Verify the deployment
<a name="_verify_the_deployment"></a>

1. In the Launch Wizard for SAP console, confirm the deployment status is **Completed**.

1. Connect to the HANA primary node and verify HSR state:

   ```bash
   sudo su - <hana-sid>adm
   hdbnsutil -sr_state
   python3 /usr/sap/<HDB>/HDB<nn>/exe/python_support/systemReplicationStatus.py
   ```

1. Verify the Pacemaker cluster:

   ```bash
   sudo crm_mon -1
   ```

1. Verify ASCS and ERS are running:

   ```bash
   sudo su - <sap-sid>adm
   sapcontrol -nr <ascs-instance-number> -function GetProcessList
   sapcontrol -nr <ers-instance-number> -function GetProcessList
   ```

1. Verify PAS is running:

   ```bash
   sapcontrol -nr <pas-instance-number> -function GetProcessList
   ```

1. Test overlay IP routing from a client system.

### Recommended next steps
<a name="_recommended_next_steps"></a>
+ Apply the latest SAP HANA revision and OS patches on all nodes.
+ Configure backups if not enabled during deployment.
+ Set up monitoring with Amazon CloudWatch.
+ Test database failover and ASCS/ERS failover.
+ Review the deployed resources and cost in the Launch Wizard for SAP console.

### Manage the deployment
<a name="_manage_the_deployment"></a>

For information about viewing, modifying, and deleting deployments, see [Manage deployments](lw-sap-manage.md).