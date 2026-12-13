

# Deploy SAP ABAP application on SAP HANA: Single instance

## Architecture overview
<a name="_architecture_overview"></a>

The following diagram shows a single EC2 instance running both the SAP HANA database and the SAP application server, including ABAP SAP Central Services (ASCS) and the Primary Application Server (PAS).

![Architecture diagram of SAP application and HANA database on a single instance.](https://docs.aws.amazon.com/launchwizard-sap/latest/userguide/images/deploy-app-hana-single-architecture.png)


## Before you begin
<a name="lw-sap-deploy-app-hana-single-before"></a>
+ Complete the [prerequisites](lw-sap-prerequisites.md) (IAM, networking, operating system image, instance access).
+ Upload your SAP HANA installation media and SAP application software to an Amazon S3 bucket. The bucket name must begin with `launchwizard`. For details, see [Software downloads](lw-sap-software-downloads.md).
+ Decide whether to install both SAP application and HANA software, HANA only, or provision infrastructure only.

## Deploy using the console
<a name="lw-sap-deploy-app-hana-single-console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Create deployment**.

1. Select **SAP** as the workload, then **SAP NetWeaver on SAP HANA system single instance deployment**. Choose **Launch deployment wizard**.

The wizard guides you through five steps. Most fields have sensible defaults. Focus on the following decisions:

1.  **Review Permissions** - Confirm the IAM role. No input required. Choose **Next**.

1.  **Define Infrastructure** - Enter the following:
   +  **Deployment name** - alphanumeric, no hyphens or spaces.
   +  **Configuration** - create a new infrastructure configuration or apply a saved one. Give it a descriptive name (for example, `sap-finance-prod` or `sap-dev-single`). See [Reusable infrastructure configurations](lw-sap-planning-inputs.md#lw-sap-infrastructure-configs).
   +  **Deployment environment** - choose **Production** or **Non-Production**.
   +  **Key pair, VPC, Availability Zone, and subnet** - select the resources you created during prerequisites.
   +  **Verify Connectivity** - you must check this box to confirm your private subnets have outbound internet connectivity.
   +  **Security groups** - create new or select existing. This pattern creates both database and application security groups.

     Choose **Next**.

1.  **Configure application settings** - Enter the following:
   +  **SAP application** - select the SAP product (for example, S/4HANA 2023, NetWeaver ABAP 7.52, BW/4HANA 2023).
   +  **HANA System ID (SID)** - a 3-character identifier for the HANA database.
   +  **SAP System ID (SID)** - a 3-character identifier for the SAP application (must differ from the HANA SID on the same instance).
   +  **HANA Instance number** and **ASCS Instance number** and **PAS Instance number** - must be unique on the host.
   +  **Hostname** - max 13 characters, alphanumeric and hyphens only.
   +  **Software install** - choose what to install: SAP application \+ HANA, HANA only, or infrastructure only.
   +  **S3 location for media** - if installing, provide S3 URIs for both HANA and SAP application media. The bucket name must begin with `launchwizard`.
   +  **HANA password** and **SAP primary password** - if installing software.

     Choose **Next**.

1.  **Configure deployment** - Enter the following:
   +  **Operating system and version** - select the image that matches your Marketplace subscription. See [Operating system images](lw-sap-prerequisites-os-images.md).
   +  **Instance sizing** - select an instance type. The instance must be HANA-certified because it hosts both the database and application tiers.
   +  **Capacity Reservation** - optional, turn on **Use Capacity Reservations** to launch the instance into your Amazon EC2 Capacity Reservations. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations).
   +  **Backup** - choose between self-managed backup to Amazon S3, fully managed backup with AWS Backup, or no backup.
   +  **IAM permissions** - check the box to confirm the required policy is attached to the Launch Wizard IAM role.

     Choose **Next**.

1.  **Review and deploy** - Review your selections and choose **Deploy**. Deployment takes approximately 45-60 minutes.

## Deploy using the API
<a name="lw-sap-deploy-app-hana-single-api"></a>

Use the AWS CLI to create a deployment with a JSON specification file:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapNWOnHanaSingle \
    --name "<DeploymentName>" \
    --specifications file://SapNWOnHanaSingle.json \
    --region <region>
```

The deployment name must be alphanumeric only (no hyphens, underscores, or spaces).

### Example specification files
<a name="_example_specification_files"></a>

#### Full deployment with SAP software
<a name="_full_deployment_with_sap_software"></a>

The following example deploys S/4HANA 2023 with HANA on a single instance. Replace the example values with your own.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "ApplicationSecurityGroupId": "sg-0abc123def456789a",
  "SapSysGroupId": "1001",
  "DatabaseSystemId": "HDB",
  "DatabaseInstanceNumber": "00",
  "SapSid": "S4D",
  "InstallDatabaseSoftware": "Yes",
  "SapPassword": "<YourSecurePassword>",
  "InstallSap": "Yes",
  "SidAdmUserId": "1001",
  "CentralSystemOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "CentralSystemAmiId": "ami-0abc123def456789a",
  "CentralSystemHostname": "s4single",
  "CentralSystemAutomaticRecovery": "Yes",
  "CentralSystemInstanceType": "r6i.8xlarge",
  "DatabaseLogVolumeType": "gp3",
  "ApplicationDataVolumeType": "gp3",
  "DatabaseInstallationMediaS3Uri": "s3://launchwizard-mycompany-sapsoft/HANA/install",
  "SapInstallationSpecifications": "{\"parameters\":{\"ASCS_INSTANCE_NR\":\"01\",\"CI_INSTANCE_NR\":\"02\",\"PRODUCT_ID\":\"saps4hana-2023\",\"HDB_SCHEMA_NAME\":\"SAPABAP1\",\"SAPINST_CD_SAPCAR\":\"s3://launchwizard-mycompany-sapsoft/SAPCAR\",\"SAPINST_CD_SWPM\":\"s3://launchwizard-mycompany-sapsoft/SWPM\",\"SAPINST_CD_KERNEL\":\"s3://launchwizard-mycompany-sapsoft/KERNEL\",\"SAPINST_CD_LOAD\":\"s3://launchwizard-mycompany-sapsoft/EXPORT\",\"SAPINST_CD_RDBMS\":\"s3://launchwizard-mycompany-sapsoft/RDB\",\"SAPINST_CD_RDBMS_CLIENT\":\"s3://launchwizard-mycompany-sapsoft/RDBCLIENT\"}, \"onFailureBehaviour\": \"CONTINUE\"}",
  "SetupTransportDomainController": "No",
  "InstallAwsBackintAgent": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

#### Infrastructure only
<a name="_infrastructure_only"></a>

The following example creates the single-instance infrastructure (EC2, EBS volumes, security groups) without installing HANA or SAP software. Use this when you want Launch Wizard to provision the infrastructure and install the software yourself.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "ApplicationSecurityGroupId": "sg-0abc123def456789a",
  "SapSysGroupId": "1001",
  "DatabaseSystemId": "HDB",
  "DatabaseInstanceNumber": "00",
  "SapSid": "S4D",
  "SapPassword": "<YourSecurePassword>",
  "SidAdmUserId": "1001",
  "InstallDatabaseSoftware": "No",
  "InstallSap": "No",
  "InstallAwsBackintAgent": "No",
  "CentralSystemOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "CentralSystemAmiId": "ami-0abc123def456789a",
  "CentralSystemHostname": "s4single",
  "CentralSystemAutomaticRecovery": "Yes",
  "CentralSystemInstanceType": "r6i.8xlarge",
  "DatabaseLogVolumeType": "gp3",
  "ApplicationDataVolumeType": "gp3",
  "SetupTransportDomainController": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

### Specification reference
<a name="_specification_reference"></a>

The following tables list all available parameters for the `SapNWOnHanaSingle` deployment pattern. This pattern uses `CentralSystem*` parameters for compute and OS settings because a single instance hosts both the application and database tiers.

#### Infrastructure and security
<a name="_infrastructure_and_security"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `KeyPairName`  | Yes | EC2 key pair name. | 
|  `VpcId`  | Yes | VPC ID. | 
|  `AvailabilityZone1PrivateSubnet1Id`  | Yes | Private subnet ID. | 
|  `Timezone`  | Yes | Time zone (for example, `UTC`). | 
|  `EnableEbsVolumeEncryption`  | Yes |  `Yes` or `No`. If `Yes`, provide `EbsKmsKeyArn`. | 
|  `EbsKmsKeyArn`  | Conditional | KMS key ARN. Required when `EnableEbsVolumeEncryption` is `Yes`. | 
|  `CreateSecurityGroup`  | Yes |  `Yes` to create new security groups, `No` to use existing. | 
|  `DatabaseSecurityGroupId`  | Conditional | Database security group ID. Required when `CreateSecurityGroup` is `No`. | 
|  `ApplicationSecurityGroupId`  | Conditional | Application security group ID. Required when `CreateSecurityGroup` is `No`. | 
|  `NewSecurityGroupRules`  | Conditional | Stringified JSON array of inbound rules. Required when `CreateSecurityGroup` is `Yes`. Format: `[{"type":"ip","value":"10.0.0.0/16"}]`. | 
|  `NewDatabaseSecurityGroupName`  | Conditional | Name for the new database security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewApplicationSecurityGroupName`  | Conditional | Name for the new application security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `ProxyServerAddress`  | No | HTTP proxy address. See [Proxy server configuration](lw-sap-prerequisites-proxy.md). | 
|  `NoProxy`  | No | Comma-separated proxy bypass list. | 
|  `DomainName`  | No | Domain name for FQDN (for example, `example.com`). | 
|  `HostedZoneName`  | No | Route 53 hosted zone name (for example, `sap.example.com`). | 
|  `HostedZoneId`  | Conditional | Route 53 hosted zone ID. Required when `HostedZoneName` is specified. | 
|  `DedicatedHostId`  | Conditional | Dedicated Host ID. Required for High Memory instances. | 
|  `ConfigurationScripts`  | No | Stringified JSON with pre- and post-deployment scripts. Node type is `DB` for this pattern. See [Additional API details](lw-sap-deploy-api-reference.md) for the JSON format. | 
|  `SnsTopicArn`  | No | SNS topic for deployment notifications. | 
|  `CustomerTags`  | No | Resource tags as stringified JSON. | 

#### Instance and SAP configuration
<a name="_instance_and_sap_configuration"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `CentralSystemOperatingSystem`  | Yes | Operating system identifier. See [Operating system images](lw-sap-prerequisites-os-images.md) for supported values. | 
|  `CentralSystemAmiId`  | Yes | AMI ID for the operating system image. | 
|  `CentralSystemInstanceType`  | Yes | EC2 instance type. Must be HANA-certified (hosts both DB \+ app). | 
|  `CentralSystemHostname`  | Yes | Hostname for the instance. Max 13 characters. | 
|  `CentralSystemAutomaticRecovery`  | Yes |  `Yes` to enable CloudWatch action-based recovery. | 
|  `CentralSystemByoip`  | No | Specific private IPv4 address. Auto-assigned if omitted. | 
|  `CentralSystemSlesByosRegistrationCode`  | Conditional | SUSE registration code. Required for SUSE BYOS images. | 
|  `CentralSystemRhelByosUserName`  | Conditional | RHEL username. Required for RHEL BYOS images. | 
|  `CentralSystemRhelByosUserPassword`  | Conditional | RHEL password. Required for RHEL BYOS images. | 
|  `SidAdmUserId`  | Yes | UID for the `<sid>adm` user. Default: `1002`. | 
|  `SapSysGroupId`  | Yes | GID for the `sapsys` group. Default: `1001`. | 
|  `DatabaseSystemId`  | Yes | 3-character SAP HANA SID (for example, `HDB`). | 
|  `SapSid`  | Yes | 3-character SAP application SID (for example, `S4H`). Must differ from `DatabaseSystemId`. | 
|  `DatabaseInstanceNumber`  | Yes | HANA instance number, `00` to `97`. | 
|  `SapPassword`  | Yes | Primary password for SAP application and database default users. Must be 10-13 characters with mixed case, at least one digit, and only `#`, `@`, `_` as special characters. | 

#### Capacity Reservations for database instances
<a name="_capacity_reservations_for_database_instances"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseCapacityReservationTarget`  | No |  `None` (default), `CapacityReservationId`, or `CapacityReservationGroup`. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations). | 
|  `CentralSystemCapacityReservationId`  | Conditional | Capacity Reservation ID for the instance. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId`. | 
|  `DatabaseCapacityReservationGroupArn`  | Conditional | ARN of the Capacity Reservation group. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationGroup`. | 
|  `DatabaseCapacityReservationOnly`  | No |  `Yes` (default) to fail the launch when the group does not have enough available capacity, `No` to launch into On-Demand capacity instead. Applies to a group target only. | 

#### Storage
<a name="_storage"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseLogVolumeType`  | Yes | EBS volume type for HANA logs: `gp2`, `gp3`, `io1`, `io2`, or `fsx`. | 
|  `DatabaseDataVolumeType`  | No | EBS volume type for HANA data. Default: same as `DatabaseLogVolumeType`. | 
|  `DatabaseOthersVolumeType`  | No | EBS type for other volumes. Default: `gp3`. | 
|  `ApplicationDataVolumeType`  | Yes | EBS volume type for SAP application data: `gp2`, `gp3`, `io1`, or `io2`. | 
|  `DatabaseDataFsxVolumeSize`  | Conditional | FSx data volume size in GB. Required when using `fsx` volume type. | 
|  `DatabaseLogFsxVolumeSize`  | Conditional | FSx log volume size in GB. Required when using `fsx` volume type. | 
|  `DatabaseOtherFsxVolumeSize`  | Conditional | FSx other volume size in GB. Required when using `fsx` volume type. | 

#### Software installation
<a name="_software_installation"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallDatabaseSoftware`  | Yes |  `Yes` to install SAP HANA, `No` for infrastructure only. | 
|  `DatabaseInstallationMediaS3Uri`  | No | S3 URI for HANA installation media. The bucket name must begin with `launchwizard`. | 
|  `InstallSap`  | Yes |  `Yes` to install the SAP application, `No` to skip. | 
|  `SapInstallationSpecifications`  | Conditional | Stringified JSON with SAP installation parameters. Required when `InstallSap` is `Yes`. The value must use a `{"parameters":{…​}}` wrapper. See [SapInstallationSpecifications format](lw-sap-deploy-api-reference.md). | 
|  `InstallAwsBackintAgent`  | Yes |  `Yes` or `No`. Can only be `Yes` when `InstallDatabaseSoftware` or `InstallSap` is `Yes`. | 
|  `BackintSpecifications`  | Conditional | Stringified JSON with backup configuration. Required when `InstallAwsBackintAgent` is `Yes`. | 
|  `DisableDeploymentRollback`  | Yes |  `Yes` to keep resources on failure, `No` to roll back. | 
|  `SaveDeploymentArtifacts`  | Yes |  `Yes` to export to AWS Service Catalog. | 
|  `DeploymentArtifactsS3Uri`  | No | S3 URI for Service Catalog artifacts. | 

#### Transport domain controller
<a name="_transport_domain_controller"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `SetupTransportDomainController`  | Yes |  `Yes` to create or attach an Amazon EFS transport directory, `No` to skip. | 
|  `CreateTransportDomainControllerFileSystem`  | Conditional |  `Yes` to create a new EFS, `No` to use existing. Required when `SetupTransportDomainController` is `Yes`. | 
|  `TransportDomainControllerFileSystemId`  | Conditional | Existing EFS filesystem ID. Required when `CreateTransportDomainControllerFileSystem` is `No`. | 

#### SAP Web Dispatcher (optional)
<a name="_sap_web_dispatcher_optional"></a>

The following parameters are available when `InstallSapWebDispatcher` is `Yes` and `InstallSap` is `Yes`.


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallSapWebDispatcher`  | No |  `Yes` to install SAP Web Dispatcher, `No` to skip. | 
|  `WebDispatcherSystemId`  | Conditional | 3-character SID for Web Dispatcher. | 
|  `WebDispatcherVersion`  | Conditional | Web Dispatcher version. Allowed value: `7.93`. | 
|  `WebDispatcherInstanceNumber`  | Conditional | Instance number for Web Dispatcher (00-97). | 
|  `WebDispatcherAdminUserId`  | Conditional | User ID for the Web Dispatcher administrator (100-65536). | 
|  `WebDispatcherSecurityGroupId`  | Conditional | Security group for Web Dispatcher nodes. | 
|  `NewWebDispatcherSecurityGroupName`  | Conditional | Name for a new Web Dispatcher security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `InstallWebDispatcherLoadBalancer`  | Conditional |  `Yes` to deploy a load balancer, `No` to skip. | 
|  `WebDispatcherLoadBalancerType`  | Conditional |  `ALB` (Application Load Balancer) or `NLB` (Network Load Balancer). | 
|  `WebDispatcherLoadBalancerInternetFacing`  | Conditional |  `Yes` for internet-facing, `No` for internal. | 
|  `WebDispatcherLoadBalancerSecureProtocolEnabled`  | Conditional |  `Yes` to enable HTTPS/TLS on the load balancer. | 
|  `WebDispatcherLoadBalancerACMCertificateArn`  | Conditional | ACM certificate ARN for TLS termination. Required when secure protocol is enabled. | 
|  `WebDispatcherLoadBalancerAvailabilityZone1SubnetId`  | Conditional | Subnet for load balancer in AZ 1. | 
|  `WebDispatcherLoadBalancerAvailabilityZone2SubnetId`  | Conditional | Subnet for load balancer in AZ 2. | 
|  `WebDispatcherLoadBalancerSecurityGroupId`  | Conditional | Security group for the load balancer. | 
|  `WebDispatcherNewLoadBalancerSecurityGroupName`  | Conditional | Name for a new load balancer security group. Required when `CreateSecurityGroup` is `Yes`. | 

### Parameter details
<a name="_parameter_details"></a>

Some parameters accept structured JSON values or enumerated strings. For detailed formats and examples, see [Additional API details](lw-sap-deploy-api-reference.md).