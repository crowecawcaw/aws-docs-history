

# Deploy SAP ABAP application on SAP HANA: Distributed

## Architecture overview
<a name="_architecture_overview"></a>

The following diagram shows the distributed deployment with separate EC2 instances for the SAP HANA database and the SAP application server, including ABAP SAP Central Services (ASCS), Primary Application Server (PAS), and an optional Additional Application Server (AAS).

![Architecture diagram of distributed SAP application and HANA database on separate instances.](https://docs.aws.amazon.com/launchwizard-sap/latest/userguide/images/deploy-app-hana-distributed-architecture.png)


Deployed resources include:
+ 1 or more EC2 instances for SAP HANA database (supports scale-out with subordinate and standby nodes)
+ 1 EC2 instance for PAS (Primary Application Server with ASCS)
+ Optional: Additional Application Server (AAS) instances
+ Optional: SAP Web Dispatcher with load balancer
+ EBS volumes per node, or Amazon FSx for NetApp ONTAP for shared HANA storage
+ Amazon EFS for `/sapmnt` and `/usr/sap/trans` (transport directory)
+ Security groups for database and application access
+ IAM instance profile with required permissions

## Before you begin
<a name="lw-sap-deploy-app-hana-distributed-before"></a>
+ Complete the [prerequisites](lw-sap-prerequisites.md) (IAM, networking, operating system image, instance access).
+ Upload your SAP HANA and SAP application installation media to an Amazon S3 bucket. The bucket name must begin with `launchwizard`. For details, see [Software downloads](lw-sap-software-downloads.md).
+ Plan your instance topology: single HANA node or scale-out, number of AAS instances, whether to include Web Dispatcher.
+ Prepare hostnames for all nodes (database, PAS, AAS, Web Dispatcher as applicable).

## Deploy using the console
<a name="lw-sap-deploy-app-hana-distributed-console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Create deployment**.

1. Select **SAP** as the workload, then **SAP applications on HANA database distributed deployment**. Choose **Launch deployment wizard**.

The wizard guides you through five steps:

1.  **Review Permissions** - Confirm the IAM role. Choose **Next**.

1.  **Define Infrastructure** - Enter the following:
   +  **Deployment name** - alphanumeric, no hyphens or spaces.
   +  **Key pair, VPC, Availability Zone, and subnets**.
   +  **Security groups** - create new or select existing.

     Choose **Next**.

1.  **Configure application settings** - Enter the following:
   +  **HANA SID, instance number, and password**.
   +  **SAP SID and password**.
   +  **ASCS and PAS instance numbers**.
   +  **HANA scale-out** - host count, subordinate hostnames, and optional standby configuration.
   +  **SAP installation media S3 paths**.
   +  **Transport domain** - create new or use existing EFS.
   +  **Additional Application Servers** - optional, specify count and hostnames.

     Choose **Next**.

1.  **Configure deployment** - Enter the following per node tier:
   +  **Database node(s)** - OS, AMI, hostname, instance type, storage type (EBS or FSx).
   +  **Capacity Reservation** - optional, for the database nodes. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations).
   +  **PAS node** - OS, AMI, hostname, instance type.
   +  **Web Dispatcher** - optional, with load balancer configuration.
   +  **Backup** - choose backup method.

     Choose **Next**.

1.  **Review and deploy** - Review your selections and choose **Deploy**. Distributed deployments take 45 to 90 minutes depending on component count.

## Deploy using the API
<a name="lw-sap-deploy-app-hana-distributed-api"></a>

Use the AWS CLI to create a deployment with a JSON specification file:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapNWOnHanaMulti \
    --name "<DeploymentName>" \
    --specifications file://SapNWOnHanaMulti.json \
    --region <region>
```

### Example specification files
<a name="_example_specification_files"></a>

#### Full deployment with SAP software
<a name="_full_deployment_with_sap_software"></a>

The following example deploys S/4HANA with a 2-node HANA scale-out database, one PAS, and one AAS. Replace the example values with your own.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet2Id": "subnet-0abc123def456789b",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "ApplicationSecurityGroupId": "sg-0def456789abcdef0",
  "SapSysGroupId": "1001",
  "DatabaseSystemId": "HDB",
  "DatabaseInstanceNumber": "00",
  "SapSid": "S4D",
  "SapPassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "InstallDatabaseSoftware": "Yes",
  "InstallSap": "Yes",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabasePrimaryHostname": "hanadb",
  "DatabaseHostCount": "2",
  "DatabaseSubordinateHostnames": "hanasub1",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseLogVolumeType": "gp3",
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
  "SapInstallationSpecifications": "{\"parameters\":{\"ASCS_INSTANCE_NR\":\"01\",\"CI_INSTANCE_NR\":\"02\",\"PRODUCT_ID\":\"saps4hana-2023\",\"HDB_SCHEMA_NAME\":\"SAPABAP1\",\"SAPINST_CD_SAPCAR\":\"s3://launchwizard-mycompany-sapsoft/SAPCAR\",\"SAPINST_CD_SWPM\":\"s3://launchwizard-mycompany-sapsoft/SWPM\",\"SAPINST_CD_KERNEL\":\"s3://launchwizard-mycompany-sapsoft/KERNEL\",\"SAPINST_CD_LOAD\":\"s3://launchwizard-mycompany-sapsoft/EXPORT\",\"SAPINST_CD_RDBMS\":\"s3://launchwizard-mycompany-sapsoft/RDB\",\"SAPINST_CD_RDBMS_CLIENT\":\"s3://launchwizard-mycompany-sapsoft/RDBCLIENT\"}, \"onFailureBehaviour\": \"CONTINUE\"}",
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

The following example creates the distributed infrastructure (separate DB and application EC2 instances, EBS volumes, security groups) without installing HANA or SAP software.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet2Id": "subnet-0abc123def456789b",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "ApplicationSecurityGroupId": "sg-0def456789abcdef0",
  "SapSysGroupId": "1001",
  "DatabaseSystemId": "HDB",
  "DatabaseInstanceNumber": "00",
  "SapSid": "S4D",
  "SapPassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "InstallDatabaseSoftware": "No",
  "InstallSap": "No",
  "InstallAwsBackintAgent": "No",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabasePrimaryHostname": "hanadb",
  "DatabaseHostCount": "2",
  "DatabaseSubordinateHostnames": "hanasub1",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseLogVolumeType": "gp3",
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

The following tables list all available parameters for the `SapNWOnHanaMulti` deployment pattern, grouped by function. This pattern uses `Database*` and `Pas*` prefixes for separate nodes, unlike `SapNWOnHanaSingle` which uses `CentralSystem*` for a combined instance.

#### Infrastructure and networking
<a name="_infrastructure_and_networking"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `KeyPairName`  | Yes | EC2 key pair name. | 
|  `VpcId`  | Yes | VPC ID. | 
|  `AvailabilityZone1PrivateSubnet1Id`  | Yes | Primary AZ private subnet. | 
|  `AvailabilityZone1PrivateSubnet2Id`  | No | Second subnet in AZ1. | 
|  `AvailabilityZone2PrivateSubnet1Id`  | No | Second AZ subnet (for scale-out standby or Web Dispatcher). | 
|  `AvailabilityZone2PrivateSubnet2Id`  | No | Second subnet in AZ2. | 
|  `Timezone`  | Yes | Time zone (for example, `UTC`). | 
|  `EnableEbsVolumeEncryption`  | Yes |  `Yes` or `No`. | 
|  `EbsKmsKeyArn`  | Conditional | KMS key ARN. | 
|  `DomainName`  | No | Domain name for FQDN. | 
|  `HostedZoneName`  | No | Route 53 hosted zone name. | 
|  `HostedZoneId`  | Conditional | Route 53 hosted zone ID. | 
|  `ProxyServerAddress`  | No | HTTP proxy address. | 
|  `NoProxy`  | No | Comma-separated proxy bypass list. | 
|  `SnsTopicArn`  | No | SNS topic for notifications. | 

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

#### Database node configuration
<a name="_database_node_configuration"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseOperatingSystem`  | Yes | OS label for HANA nodes. | 
|  `DatabaseAmiId`  | Yes | AMI ID for HANA nodes. | 
|  `DatabasePrimaryHostname`  | Yes | Hostname for primary HANA node. | 
|  `DatabaseInstanceType`  | Yes | EC2 instance type for HANA. | 
|  `DatabaseAutomaticRecovery`  | Yes |  `Yes` to enable CloudWatch recovery. | 
|  `DatabasePrimaryByoip`  | No | Private IPv4 for primary node. | 
|  `DedicatedHostId`  | No | Dedicated Host ID(s) for High Memory instances. | 
|  `DatabaseSystemId`  | Yes | 3-character SAP HANA SID. | 
|  `DatabaseInstanceNumber`  | Yes | HANA instance number, `00` to `97`. | 
|  `DatabasePassword`  | Conditional | HANA password. Required when `InstallDatabaseSoftware` is `Yes`. | 
|  `DatabaseRhelByosUserName`  | Conditional | RHEL BYOS username. | 
|  `DatabaseRhelByosUserPassword`  | Conditional | RHEL BYOS password. | 
|  `DatabaseSlesByosRegistrationCode`  | Conditional | SUSE BYOS registration code. | 

#### Database scale-out (optional)
<a name="_database_scale_out_optional"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseHostCount`  | No | Total HANA hosts (1 = single node, 2-17 = scale-out). Default: `1`. | 
|  `DatabaseHostAutoFailover`  | Conditional |  `Yes` to enable standby nodes for host auto-failover. | 
|  `DatabaseStandbyNodeCount`  | Conditional | Number of standby nodes. | 
|  `DatabaseSubordinateHostnames`  | Conditional | Comma-separated worker node hostnames. | 
|  `DatabaseStandbyHostnames`  | Conditional | Comma-separated standby node hostnames. | 
|  `DatabaseSubordinateByoips`  | No | Private IPs for subordinate nodes. | 
|  `DatabaseStandbyByoips`  | No | Private IPs for standby nodes. | 
|  `DatabaseSubordinateVirtualByoips`  | No | Virtual IPs for subordinate nodes. | 
|  `DatabaseSubordinateVirtualHostnames`  | No | Virtual hostnames for subordinate nodes. | 
|  `DatabaseStandbyVirtualByoips`  | No | Virtual IPs for standby nodes. | 
|  `DatabaseStandbyVirtualHostnames`  | No | Virtual hostnames for standby nodes. | 

#### Capacity Reservations for database instances
<a name="_capacity_reservations_for_database_instances"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseCapacityReservationTarget`  | No |  `None` (default), `CapacityReservationId`, or `CapacityReservationGroup`. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations). | 
|  `DatabasePrimaryCapacityReservationId`  | Conditional | Capacity Reservation ID for the primary database node. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId`. | 
|  `DatabaseSubordinateCapacityReservationIds`  | Conditional | Comma-separated Capacity Reservation IDs for subordinate nodes. Provide one ID per node, or one ID for all nodes. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId` and the deployment has subordinate nodes. | 
|  `DatabaseCapacityReservationGroupArn`  | Conditional | ARN of the Capacity Reservation group. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationGroup`. | 
|  `DatabaseCapacityReservationOnly`  | No |  `Yes` (default) to fail the launch when the group does not have enough available capacity, `No` to launch into On-Demand capacity instead. Applies to a group target only. | 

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
|  `PasRhelByosUsername`  | Conditional | RHEL BYOS username for PAS. | 
|  `PasRhelByosUserPassword`  | Conditional | RHEL BYOS password for PAS. | 
|  `PasSlesByosRegistrationCode`  | Conditional | SUSE BYOS code for PAS. | 
|  `InstallAas`  | Yes |  `Yes` to deploy AAS instances, `No` to skip. | 
|  `AasInstanceType`  | Conditional | Instance type for AAS. Required when `InstallAas` is `Yes`. | 
|  `AasHostCount`  | Conditional | Number of AAS instances. | 
|  `AasHostnames`  | Conditional | Comma-separated AAS hostnames. | 
|  `AasAutomaticRecovery`  | Conditional | CloudWatch recovery for AAS. | 
|  `AasByoip`  | No | Private IPs for AAS nodes. | 

#### Storage
<a name="_storage"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseLogVolumeType`  | Yes | Storage for HANA logs: `gp2`, `gp3`, `io1`, `io2`, or `fsx`. | 
|  `DatabaseDataVolumeType`  | No | Storage for HANA data. Default: same as log type. | 
|  `DatabaseOthersVolumeType`  | No | EBS type for other volumes. | 
|  `ApplicationDataVolumeType`  | Yes | EBS type for application tier. | 
|  `DatabaseDataFsxVolumeSize`  | Conditional | FSx data volume size in GB. | 
|  `DatabaseLogFsxVolumeSize`  | Conditional | FSx log volume size in GB. | 
|  `DatabaseOtherFsxVolumeSize`  | Conditional | FSx other volume size in GB. | 

#### Software installation and backup
<a name="_software_installation_and_backup"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallDatabaseSoftware`  | Yes |  `Yes` to install HANA, `No` for infrastructure only. | 
|  `InstallSap`  | Yes |  `Yes` to install SAP application, `No` to skip. | 
|  `SapSid`  | Yes | 3-character SAP SID. | 
|  `SapPassword`  | Yes | SAP system password. | 
|  `SidAdmUserId`  | Yes | User ID for `<sid>adm`. | 
|  `SapSysGroupId`  | Yes | GID for `sapsys` group. | 
|  `DatabaseInstallationMediaS3Uri`  | Conditional | S3 URI for HANA media. | 
|  `SapInstallationSpecifications`  | Conditional | Stringified JSON with SAP install parameters. Must use `{"parameters":{…​}}` wrapper. | 
|  `SetupTransportDomainController`  | Yes |  `Yes` to create or attach EFS transport directory, `No` to skip. | 
|  `CreateTransportDomainControllerFileSystem`  | Conditional |  `Yes` to create new EFS, `No` to use existing. | 
|  `TransportDomainControllerFileSystemId`  | Conditional | Existing EFS ID. | 
|  `InstallAwsBackintAgent`  | Yes |  `Yes` or `No`. | 
|  `BackintSpecifications`  | Conditional | Stringified JSON with backup configuration. | 
|  `ConfigurationScripts`  | No | Stringified JSON for pre/post deployment scripts. | 
|  `DisableDeploymentRollback`  | Yes |  `Yes` or `No`. | 
|  `SaveDeploymentArtifacts`  | Yes |  `Yes` or `No`. | 
|  `DeploymentArtifactsS3Uri`  | Conditional | S3 URI for Service Catalog artifacts. | 

#### SAP Web Dispatcher (optional)
<a name="_sap_web_dispatcher_optional"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallSapWebDispatcher`  | No |  `Yes` to deploy Web Dispatcher. | 
|  `InstallWebDispatcherLoadBalancer`  | Yes |  `Yes` to deploy a load balancer. | 
|  `WebDispatcherSystemId`  | Conditional | Web Dispatcher SID. | 
|  `WebDispatcherInstanceNumber`  | Conditional | Instance number. | 
|  `WebDispatcherVersion`  | Conditional | Software version. | 
|  `WebDispatcherOperatingSystem`  | Conditional | OS label. | 
|  `WebDispatcherAmiId`  | Conditional | AMI ID. | 
|  `WebDispatcherInstanceType`  | Conditional | Instance type. | 
|  `WebDispatcherServerHostname`  | Conditional | Primary hostname. | 
|  `WebDispatcherAutoRecovery`  | Conditional | CloudWatch recovery. | 
|  `WebDispatcherSecurityGroupId`  | Conditional | Existing SG. | 
|  `NewWebDispatcherSecurityGroupName`  | Conditional | New SG name. | 
|  `WebDispatcherAdminUserId`  | Conditional | Admin user ID. | 
|  `WdByoip`  | Conditional | Web Dispatcher IP. | 
|  `WebDispatcherAvailabilityZone1PrivateSubnetId`  | Conditional | AZ1 subnet. | 
|  `WebDispatcherAvailabilityZone2PrivateSubnetId`  | Conditional | AZ2 subnet. | 
|  `WebDispatcherLoadBalancerType`  | Conditional |  `ALB` (Application Load Balancer) or `NLB` (Network Load Balancer). | 
|  `WebDispatcherLoadBalancerInternetFacing`  | Conditional |  `Yes` for internet-facing. | 
|  `WebDispatcherLoadBalancerSecurityGroupId`  | Conditional | LB security group. | 
|  `WebDispatcherNewLoadBalancerSecurityGroupName`  | Conditional | New LB SG name. | 
|  `WebDispatcherLoadBalancerAvailabilityZone1SubnetId`  | Conditional | AZ1 LB subnet. | 
|  `WebDispatcherLoadBalancerAvailabilityZone2SubnetId`  | Conditional | AZ2 LB subnet. | 
|  `WebDispatcherLoadBalancerSecureProtocolEnabled`  | Conditional |  `Yes` for HTTPS. | 
|  `WebDispatcherLoadBalancerACMCertificateArn`  | Conditional | ACM certificate ARN. | 
|  `WebDispatcherPrimaryVirtualHostname`  | Conditional | Virtual hostname for primary Web Dispatcher (HA with virtual IP). | 
|  `WebDispatcherSecondaryVirtualHostname`  | Conditional | Virtual hostname for secondary Web Dispatcher (HA with virtual IP). | 
|  `WebDispatcherRhelByosUserName`  | Conditional | RHEL BYOS username. | 
|  `WebDispatcherRhelByosUserPassword`  | Conditional | RHEL BYOS password. | 
|  `WebDispatcherSlesByosRegistrationCode`  | Conditional | SUSE BYOS code. | 

## After deployment
<a name="lw-sap-deploy-app-hana-distributed-after"></a>

### Verify the deployment
<a name="_verify_the_deployment"></a>

1. In the Launch Wizard for SAP console, confirm the deployment status is **Completed**.

1. Connect to the database node and verify HANA:

   ```bash
   sudo su - <hana-sid>adm
   sapcontrol -nr <instance-number> -function GetProcessList
   hdbsql -i <instance-number> -u SYSTEM -p <password> "SELECT * FROM M_DATABASE"
   ```

1. Connect to the PAS node and verify SAP application:

   ```bash
   sudo su - <sap-sid>adm
   sapcontrol -nr <ascs-instance-number> -function GetProcessList
   sapcontrol -nr <pas-instance-number> -function GetProcessList
   ```

1. If AAS deployed, verify each AAS instance is running.

### Recommended next steps
<a name="_recommended_next_steps"></a>
+ Apply the latest SAP HANA revision, SAP kernel patches, and OS patches.
+ Configure backups if not enabled during deployment.
+ Set up monitoring with Amazon CloudWatch.
+ Review the deployed resources and cost in the Launch Wizard for SAP console.

### Manage the deployment
<a name="_manage_the_deployment"></a>

For information about viewing, modifying, and deleting deployments, see [Manage deployments](lw-sap-manage.md).