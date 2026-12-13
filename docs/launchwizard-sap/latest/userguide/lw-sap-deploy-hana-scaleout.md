

# Deploy SAP HANA database: Scale-out

## Architecture overview
<a name="_architecture_overview"></a>

The following diagram shows the SAP HANA scale-out deployment with a primary node, subordinate worker nodes with dedicated Amazon Elastic Block Store (Amazon EBS) volumes, an optional standby node, and shared Amazon Elastic File System (Amazon EFS) storage.

![Architecture diagram of SAP HANA scale-out with coordinator and worker nodes.](https://docs.aws.amazon.com/launchwizard-sap/latest/userguide/images/deploy-hana-scaleout-architecture.png)


Deployed resources include:
+ 2 to 17 EC2 instances in a single Availability Zone (one primary, one or more subordinate, optional standby nodes)
+ EBS volumes per node for data, log, and shared filesystems - or Amazon FSx for NetApp ONTAP for shared storage across nodes
+ Security groups for database access
+ IAM instance profile with required permissions
+ Optional: SAP HANA host auto-failover with standby nodes
+ Optional: Amazon CloudWatch automatic recovery per node
+ Optional: Backint agent for backup to Amazon S3

## Before you begin
<a name="lw-sap-deploy-hana-scaleout-before"></a>
+ Complete the [prerequisites](lw-sap-prerequisites.md) (IAM, networking, operating system image, instance access).
+ Upload your SAP HANA installation media to an Amazon S3 bucket. The bucket name must begin with `launchwizard`. For details, see [Software downloads](lw-sap-software-downloads.md).
+ Decide how many worker (subordinate) nodes you need. The minimum is 2 hosts (1 primary \+ 1 subordinate) and the maximum is 17.
+ Decide whether to use host auto-failover with standby nodes. If yes, determine the number of standby nodes.
+ Decide on shared storage: EBS per-node or FSx for NetApp ONTAP for shared storage across all nodes.
+ Prepare hostnames for all nodes (primary, subordinate, and standby). Each hostname must be max 13 characters, alphanumeric and hyphens only.

## Deploy using the console
<a name="lw-sap-deploy-hana-scaleout-console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Create deployment**.

1. Select **SAP** as the workload, then **SAP HANA database multi-node (scale-out) deployment**. Choose **Launch deployment wizard**.

The wizard guides you through five steps:

1.  **Review Permissions** - Confirm the IAM role. Choose **Next**.

1.  **Define Infrastructure** - Enter the following:
   +  **Deployment name** - alphanumeric, no hyphens or spaces.
   +  **Configuration** - create a new infrastructure configuration or apply a saved one.
   +  **Key pair, VPC, Availability Zone, and subnet** - select the resources you created during prerequisites. All scale-out nodes deploy in the same AZ.
   +  **Security groups** - create new or select existing.

     Choose **Next**.

1.  **Configure application settings** - Enter the following:
   +  **HANA System ID (SID)** - a 3-character identifier, unique in your landscape.
   +  **HANA Instance number** - default: `00`.
   +  **Number of hosts** - total node count (2-17), including primary.
   +  **Host auto-failover** - `Yes` to enable standby nodes that take over if a worker fails.
   +  **Number of standby nodes** - if auto-failover is enabled, specify how many standby nodes.
   +  **Primary hostname** - hostname for the primary (coordinator) node.
   +  **Subordinate hostnames** - comma-separated hostnames for worker nodes.
   +  **Standby hostnames** - comma-separated hostnames for standby nodes (if auto-failover enabled).
   +  **HANA software install** - choose **Yes** to install HANA from S3, or **No** for infrastructure only.
   +  **S3 location for HANA media** - if installing, provide the S3 URI.
   +  **HANA password** - if installing, provide a password.

     Choose **Next**.

1.  **Configure deployment** - Enter the following:
   +  **Operating system and version** - select the image that matches your Marketplace subscription.
   +  **Instance type** - all nodes use the same instance type.
   +  **Capacity Reservation** - optional, turn on **Use Capacity Reservations** to launch the nodes into your Amazon EC2 Capacity Reservations. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations).
   +  **Storage type** - EBS (per-node) or FSx for NetApp ONTAP (shared). FSx requires specifying data, log, and other volume sizes.
   +  **Backup** - choose between self-managed backup to Amazon S3, fully managed backup with AWS Backup, or no backup.

     Choose **Next**.

1.  **Review and deploy** - Review your selections and choose **Deploy**. Scale-out deployments take 45-90 minutes depending on node count and storage type.

## Deploy using the API
<a name="lw-sap-deploy-hana-scaleout-api"></a>

Use the AWS CLI to create a deployment with a JSON specification file:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapHanaMulti \
    --name "<DeploymentName>" \
    --specifications file://SapHanaMulti.json \
    --region <region>
```

The deployment name must be alphanumeric only (no hyphens, underscores, or spaces).

### Example specification files
<a name="_example_specification_files"></a>

#### Full deployment with HANA software
<a name="_full_deployment_with_hana_software"></a>

The following example deploys a 3-node HANA scale-out (1 primary \+ 2 subordinate) with EBS storage and no standby. Replace the example values with your own.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "SapSysGroupId": "1001",
  "DatabaseSystemId": "HDB",
  "DatabaseInstanceNumber": "00",
  "DatabaseHostCount": "3",
  "DatabaseHostAutoFailover": "No",
  "DatabasePrimaryHostname": "hanapr",
  "DatabaseSubordinateHostnames": "hanaw1,hanaw2",
  "InstallDatabaseSoftware": "Yes",
  "DatabasePassword": "<YourSecurePassword>",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseLogVolumeType": "gp3",
  "DatabaseInstallationMediaS3Uri": "s3://launchwizard-mycompany-sapsoft/HANA/install",
  "InstallAwsBackintAgent": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

For a scale-out with standby nodes and FSx shared storage, add `DatabaseHostAutoFailover`, `DatabaseStandbyNodeCount`, `DatabaseStandbyHostnames`, and the FSx volume size parameters. See the specification reference below.

#### Infrastructure only
<a name="_infrastructure_only"></a>

The following example provisions the scale-out EC2 instances and EBS volumes without installing HANA.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "Timezone": "UTC",
  "EnableEbsVolumeEncryption": "No",
  "CreateSecurityGroup": "No",
  "DatabaseSecurityGroupId": "sg-0abc123def456789a",
  "SapSysGroupId": "1001",
  "DatabaseSystemId": "HDB",
  "DatabaseInstanceNumber": "00",
  "DatabaseHostCount": "3",
  "DatabaseHostAutoFailover": "No",
  "DatabasePrimaryHostname": "hanapr",
  "DatabaseSubordinateHostnames": "hanaw1,hanaw2",
  "InstallDatabaseSoftware": "No",
  "InstallAwsBackintAgent": "No",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseLogVolumeType": "gp3",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

For more details on deployment modes, see [Deploy using the API](lw-sap-deploy-api-reference.md).

### Specification reference
<a name="_specification_reference"></a>

The following tables list all available parameters for the `SapHanaMulti` deployment pattern, grouped by function. Parameters specific to scale-out are marked with **(Scale-out)**.

#### Infrastructure and networking
<a name="_infrastructure_and_networking"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `KeyPairName`  | Yes | EC2 key pair name. | 
|  `VpcId`  | Yes | VPC ID. | 
|  `AvailabilityZone1PrivateSubnet1Id`  | Yes | Private subnet ID. All scale-out nodes deploy in this subnet. | 
|  `Timezone`  | Yes | Time zone for the SAP system (for example, `UTC`, `PST`). | 
|  `EnableEbsVolumeEncryption`  | Yes |  `Yes` or `No`. If `Yes`, provide `EbsKmsKeyArn`. | 
|  `EbsKmsKeyArn`  | Conditional | KMS key ARN. Required when `EnableEbsVolumeEncryption` is `Yes`. | 
|  `DomainName`  | No | Domain name for FQDN. | 
|  `HostedZoneName`  | No | Route 53 hosted zone name. | 
|  `HostedZoneId`  | Conditional | Route 53 hosted zone ID. Required when `HostedZoneName` is specified. | 
|  `ProxyServerAddress`  | No | HTTP proxy address. See [Proxy server configuration](lw-sap-prerequisites-proxy.md). | 
|  `NoProxy`  | No | Comma-separated proxy bypass list. | 
|  `SnsTopicArn`  | No | SNS topic for deployment notifications. | 

#### Security groups
<a name="_security_groups"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `CreateSecurityGroup`  | Yes |  `Yes` to create new security groups, `No` to use existing. See [Security groups](lw-sap-prerequisites-security-groups.md). | 
|  `DatabaseSecurityGroupId`  | Conditional | Existing database security group ID. Required when `CreateSecurityGroup` is `No`. | 
|  `NewDatabaseSecurityGroupName`  | Conditional | Name for the new database security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewApplicationSecurityGroupName`  | Conditional | Name for the new application security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewSecurityGroupRules`  | Conditional | Stringified JSON array of inbound rules. Required when `CreateSecurityGroup` is `Yes`. `[{"type":"ip","value":"10.0.0.0/16"},{"type":"securityGroupId","value":"sg-0abc123def456789a"}]`  | 

#### Scale-out configuration
<a name="_scale_out_configuration"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseHostCount` **(Scale-out)**  | Yes | Total number of HANA hosts to deploy, including the primary node. Minimum `2`, maximum `17`. | 
|  `DatabaseHostAutoFailover` **(Scale-out)**  | Yes |  `Yes` to enable HANA host auto-failover with standby nodes, `No` to deploy without standby. | 
|  `DatabaseStandbyNodeCount` **(Scale-out)**  | Conditional | Number of standby nodes (`0` to `17`). Required when `DatabaseHostAutoFailover` is `Yes` or FSx storage is used. | 
|  `DatabasePrimaryHostname`  | Yes | Hostname for the primary (coordinator) node. Max 13 characters. | 
|  `DatabaseSubordinateHostnames` **(Scale-out)**  | Yes | Comma-separated hostnames for subordinate (worker) nodes. The number of hostnames must match `DatabaseHostCount` minus 1 (primary) minus `DatabaseStandbyNodeCount` (if any). | 
|  `DatabaseStandbyHostnames` **(Scale-out)**  | Conditional | Comma-separated hostnames for standby nodes. Required when `DatabaseStandbyNodeCount` is greater than 0 or FSx storage is used. | 
|  `DatabasePrimaryByoip`  | No | Specific private IPv4 address for the primary node. Auto-assigned if omitted. | 
|  `DatabaseSubordinateByoips` **(Scale-out)**  | No | Comma-separated private IPv4 addresses for subordinate nodes. | 
|  `DatabaseStandbyByoips` **(Scale-out)**  | No | Comma-separated private IPv4 addresses for standby nodes. | 
|  `DedicatedHostId`  | Conditional | Comma-separated Dedicated Host IDs. Required for High Memory instances. Provide one ID per node. | 

#### Instance and HANA configuration
<a name="_instance_and_hana_configuration"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseOperatingSystem`  | Yes | Operating system label from the Launch Wizard for SAP dropdown. See [valid values](lw-sap-deploy-api-reference.md). | 
|  `DatabaseAmiId`  | Yes | AMI ID for the operating system image. See [Finding the AMI ID for API deployments](lw-sap-prerequisites-os-images.md#lw-sap-prerequisites-os-images-ami-lookup). | 
|  `DatabaseInstanceType`  | Yes | EC2 instance type. All nodes use the same instance type. | 
|  `DatabaseAutomaticRecovery`  | Yes |  `Yes` to enable CloudWatch action-based recovery for each node. | 
|  `SapSysGroupId`  | Yes | GID for the `sapsys` group. Default: `1001`. | 
|  `DatabaseSystemId`  | Yes | 3-character SAP HANA SID (for example, `HDB`). | 
|  `DatabaseInstanceNumber`  | Yes | Instance number, `00` to `97`. | 
|  `DatabasePassword`  | Conditional | HANA system password. Required when `InstallDatabaseSoftware` is `Yes`. Must be 10-13 characters with mixed case, at least one digit, and only `#`, `@`, `_` as special characters. | 
|  `DatabaseSlesByosRegistrationCode`  | Conditional | SUSE registration code. Required for SUSE BYOS images. | 
|  `DatabaseRhelByosUserName`  | Conditional | RHEL username. Required for RHEL BYOS images. | 
|  `DatabaseRhelByosUserPassword`  | Conditional | RHEL password. Required for RHEL BYOS images. | 

#### Capacity Reservations for database instances
<a name="_capacity_reservations_for_database_instances"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseCapacityReservationTarget`  | No |  `None` (default), `CapacityReservationId`, or `CapacityReservationGroup`. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations). | 
|  `DatabasePrimaryCapacityReservationId`  | Conditional | Capacity Reservation ID for the primary node. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId`. | 
|  `DatabaseSubordinateCapacityReservationIds` **(Scale-out)**  | Conditional | Comma-separated Capacity Reservation IDs for subordinate nodes. Provide one ID per node, or one ID for all nodes. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId`. | 
|  `DatabaseStandbyCapacityReservationIds` **(Scale-out)**  | Conditional | Comma-separated Capacity Reservation IDs for standby nodes. Provide one ID per node, or one ID for all nodes. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId` and the deployment has standby nodes. | 
|  `DatabaseCapacityReservationGroupArn`  | Conditional | ARN of the Capacity Reservation group. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationGroup`. | 
|  `DatabaseCapacityReservationOnly`  | No |  `Yes` (default) to fail the launch when the group does not have enough available capacity, `No` to launch into On-Demand capacity instead. Applies to a group target only. | 

#### Storage
<a name="_storage"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseLogVolumeType`  | Yes | Storage type for logs: `gp2`, `gp3`, `io1`, `io2`, or `fsx`. Use `fsx` for FSx for NetApp ONTAP shared storage. | 
|  `DatabaseDataVolumeType`  | No | Storage type for data volumes. Default: same as `DatabaseLogVolumeType`. | 
|  `DatabaseOthersVolumeType`  | No | EBS type for other volumes: `gp2`, `gp3`, `io1`, `io2`. Default: `gp3`. | 
|  `DatabaseDataFsxVolumeSize`  | Conditional | FSx data volume size in GB. Required when storage type is `fsx`. | 
|  `DatabaseLogFsxVolumeSize`  | Conditional | FSx log volume size in GB. Required when storage type is `fsx`. | 
|  `DatabaseOtherFsxVolumeSize`  | Conditional | FSx volume size in GB for other SAP filesystems. Required when storage type is `fsx`. | 

#### Software installation and backup
<a name="_software_installation_and_backup"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `InstallDatabaseSoftware`  | Yes |  `Yes` to install SAP HANA, `No` for infrastructure only. | 
|  `DatabaseInstallationMediaS3Uri`  | Conditional | S3 URI for HANA installation media. Required when `InstallDatabaseSoftware` is `Yes`. The bucket name must begin with `launchwizard`. | 
|  `InstallAwsBackintAgent`  | Yes |  `Yes` or `No`. Can only be `Yes` when `InstallDatabaseSoftware` is `Yes`. | 
|  `BackintSpecifications`  | Conditional | Stringified JSON with backup configuration. Required when `InstallAwsBackintAgent` is `Yes`. See [BackintSpecifications format](lw-sap-deploy-api-reference.md). | 
|  `ConfigurationScripts`  | No | Stringified JSON specifying pre- and post-deployment shell scripts. See [ConfigurationScripts format](lw-sap-deploy-api-reference.md). | 
|  `DisableDeploymentRollback`  | Yes |  `Yes` to keep resources on failure, `No` to roll back. | 
|  `SaveDeploymentArtifacts`  | Yes |  `Yes` to export to AWS Service Catalog. | 
|  `DeploymentArtifactsS3Uri`  | Conditional | S3 URI for Service Catalog artifacts. Required when `SaveDeploymentArtifacts` is `Yes`. | 

### Parameter details
<a name="_parameter_details"></a>

Some parameters accept structured JSON values or enumerated strings. For detailed formats and examples, see [Additional API details](lw-sap-deploy-api-reference.md).