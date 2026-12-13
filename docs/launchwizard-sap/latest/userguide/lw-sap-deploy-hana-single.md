

# Deploy SAP HANA database: Single instance

## Architecture overview
<a name="_architecture_overview"></a>

The following diagram shows the single-instance SAP HANA deployment architecture.

![Architecture diagram of a single SAP HANA instance with EBS storage and S3 backup.](https://docs.aws.amazon.com/launchwizard-sap/latest/userguide/images/deploy-hana-single-architecture.png)


## Before you begin
<a name="lw-sap-deploy-hana-single-before"></a>
+ Complete the [prerequisites](lw-sap-prerequisites.md) (IAM, networking, operating system image, instance access).
+ Upload your SAP HANA installation media to an Amazon S3 bucket. The bucket name must begin with `launchwizard`. For details, see [Software downloads](lw-sap-software-downloads.md).
+ Decide whether to install SAP HANA software during deployment or provision infrastructure only.

## Deploy using the console
<a name="lw-sap-deploy-hana-single-console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Create deployment**.

1. Select **SAP** as the workload, then **SAP HANA database single instance deployment**. Choose **Launch deployment wizard**.

The wizard guides you through five steps. Most fields have sensible defaults. Focus on the following decisions:

1.  **Review Permissions** - Confirm the IAM role. No input required. Choose **Next**.

1.  **Define Infrastructure** - Enter the following:
   +  **Deployment name** - alphanumeric, no hyphens or spaces.
   +  **Configuration** - create a new infrastructure configuration or apply a saved one. Give it a descriptive name (for example, `sap-finance-prod` or `sap-finance-nonprod`). See [Reusable infrastructure settings](lw-sap-planning-inputs.md#lw-sap-infrastructure-configs).
   +  **Deployment environment** - choose **Production** or **Non-Production**.
   +  **Key pair, VPC, Availability Zone, and subnet** - select the resources you created during prerequisites.
   +  **Verify Connectivity** - you must check this box to confirm your private subnets have outbound internet connectivity.
   +  **Security groups** - create new or select existing. If creating new, you can add CIDR ranges or security group IDs for external connectivity.

     The remaining fields on this step (timezone, EBS encryption, DNS, proxy, SAP system admin group ID, tags) have defaults or are optional. Choose **Next**.

1.  **Configure application settings** - Enter the following:
   +  **HANA System ID (SID)** - a 3-character identifier, unique in your landscape. Default: `HDB`.
   +  **HANA Instance number** - default: `00`.
   +  **HANA software install** - choose **Yes** to install HANA from S3, or **No** for infrastructure only.
   +  **S3 location for HANA media** - if installing, provide the S3 URI. The bucket name must begin with `launchwizard`.
   +  **HANA password** - if installing, provide a password (10-13 characters, mixed case, at least one digit, special characters `#`, `@`, `_` only).

     Choose **Next**.

1.  **Configure deployment** - Enter the following:
   +  **Operating system and version** - select the image that matches your Marketplace subscription. See [Operating system images](lw-sap-prerequisites-os-images.md).
   +  **Hostname** - max 13 characters, alphanumeric and hyphens only.
   +  **Instance sizing** - use the resource recommendation (specify vCPU and memory) or select an instance type directly. Launch Wizard for SAP shows a cost estimate.
   +  **Capacity Reservation** - optional, turn on **Use Capacity Reservations** to launch the instance into your Amazon EC2 Capacity Reservations. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations).
   +  **Backup** - choose between self-managed backup to Amazon S3, fully managed backup with AWS Backup, or no backup. If using AWS Backup, select an existing backup plan.
   +  **IAM permissions** - check the box to confirm the required policy is attached to the Launch Wizard IAM role.

     Choose **Next**.

1.  **Review and deploy** - Review your selections and choose **Deploy**. Deployment takes approximately 30 minutes.

## Deploy using the API
<a name="lw-sap-deploy-hana-single-api"></a>

Use the AWS CLI to create a deployment with a JSON specification file:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapHanaSingle \
    --name "<DeploymentName>" \
    --specifications file://SapHanaSingle.json \
    --region <region>
```

The deployment name must be alphanumeric only (no hyphens, underscores, or spaces).

### Example specification files
<a name="_example_specification_files"></a>

#### Full deployment with HANA software
<a name="_full_deployment_with_hana_software"></a>

The following example installs SAP HANA with an existing security group and no backup agent. Replace the example values with your own.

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
  "InstallDatabaseSoftware": "Yes",
  "DatabasePassword": "<YourSecurePassword>",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabasePrimaryHostname": "hanadb1",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseLogVolumeType": "gp3",
  "DatabaseInstallationMediaS3Uri": "s3://launchwizard-mycompany-sapsoft/HANA/install",
  "InstallAwsBackintAgent": "No",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

#### Infrastructure only
<a name="_infrastructure_only"></a>

The following example provisions the EC2 instance and EBS volumes without installing HANA. Use this when you want Launch Wizard for SAP to create the infrastructure and install SAP HANA yourself.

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
  "InstallDatabaseSoftware": "No",
  "InstallAwsBackintAgent": "No",
  "DatabaseOperatingSystem": "SuSE-Linux-15-SP6-For-SAP-HVM",
  "DatabaseAmiId": "ami-0abc123def456789a",
  "DatabasePrimaryHostname": "hanadb1",
  "DatabaseAutomaticRecovery": "Yes",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseLogVolumeType": "gp3",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

For more details on deployment modes, see [Deploy using the API](lw-sap-deploy-api-reference.md).

### Specification reference
<a name="_specification_reference"></a>

The following tables list all available parameters for the `SapHanaSingle` deployment pattern, grouped by function.

#### Infrastructure and networking
<a name="_infrastructure_and_networking"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `KeyPairName`  | Yes | EC2 key pair name. | 
|  `VpcId`  | Yes | VPC ID. | 
|  `AvailabilityZone1PrivateSubnet1Id`  | Yes | Private subnet ID. | 
|  `Timezone`  | Yes | Time zone for the SAP system (for example, `UTC`, `PST`). | 
|  `EnableEbsVolumeEncryption`  | Yes |  `Yes` or `No`. If `Yes`, provide `EbsKmsKeyArn`. | 
|  `EbsKmsKeyArn`  | Conditional | KMS key ARN. Required when `EnableEbsVolumeEncryption` is `Yes`. | 
|  `DomainName`  | No | Domain name for FQDN (for example, `example.com`). When specified, instances are configured with hostnames in this domain. | 
|  `HostedZoneName`  | No | Route 53 hosted zone name (for example, `sap.example.com`). When specified, DNS records are created for deployed instances. | 
|  `HostedZoneId`  | Conditional | Route 53 hosted zone ID. Required when `HostedZoneName` is specified. | 
|  `ProxyServerAddress`  | No | HTTP proxy address. See [Proxy server configuration](lw-sap-prerequisites-proxy.md). | 
|  `NoProxy`  | No | Comma-separated proxy bypass list. | 
|  `SnsTopicArn`  | No | SNS topic for deployment notifications. | 
|  `CustomerTags`  | No | Resource tags as stringified JSON. | 

#### Security groups
<a name="_security_groups"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `CreateSecurityGroup`  | Yes |  `Yes` to create new security groups, `No` to use existing. See [Security groups](lw-sap-prerequisites-security-groups.md). | 
|  `DatabaseSecurityGroupId`  | Conditional | Existing database security group ID. Required when `CreateSecurityGroup` is `No`. | 
|  `ApplicationSecurityGroupId`  | Conditional | Existing application security group ID. Required when `CreateSecurityGroup` is `No`. | 
|  `NewDatabaseSecurityGroupName`  | Conditional | Name for the new database security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewApplicationSecurityGroupName`  | Conditional | Name for the new application security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewSecurityGroupRules`  | Conditional | Stringified JSON array of inbound rules. Required when `CreateSecurityGroup` is `Yes`. Each rule specifies a CIDR block or security group ID: `[{"type":"ip","value":"10.0.0.0/16"},{"type":"securityGroupId","value":"sg-0abc123def456789a"}]`  | 

#### Instance and HANA configuration
<a name="_instance_and_hana_configuration"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseOperatingSystem`  | Yes | Operating system label from the Launch Wizard for SAP dropdown (for example, `SuSE-Linux-15-SP6-For-SAP-HVM`). See [valid values](lw-sap-deploy-api-reference.md). | 
|  `DatabaseAmiId`  | Yes | AMI ID for the operating system image. See [Finding the AMI ID for API deployments](lw-sap-prerequisites-os-images.md#lw-sap-prerequisites-os-images-ami-lookup). | 
|  `DatabasePrimaryHostname`  | Yes | Hostname for the instance. Max 13 characters, alphanumeric and hyphens. | 
|  `DatabaseInstanceType`  | Yes | EC2 instance type (for example, `r6i.8xlarge`). | 
|  `DatabasePrimaryByoip`  | No | Specific private IPv4 address. Auto-assigned if omitted. | 
|  `DedicatedHostId`  | Conditional | Dedicated Host ID. Required for High Memory instances. | 
|  `DatabaseAutomaticRecovery`  | Yes |  `Yes` to enable CloudWatch action-based recovery. | 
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
|  `DatabasePrimaryCapacityReservationId`  | Conditional | Capacity Reservation ID for the instance. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId`. | 
|  `DatabaseCapacityReservationGroupArn`  | Conditional | ARN of the Capacity Reservation group. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationGroup`. | 
|  `DatabaseCapacityReservationOnly`  | No |  `Yes` (default) to fail the launch when the group does not have enough available capacity, `No` to launch into On-Demand capacity instead. Applies to a group target only. | 

#### Storage
<a name="_storage"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseLogVolumeType`  | Yes | EBS volume type for logs: `gp2`, `gp3`, `io1`, `io2`, or `fsx`. | 
|  `DatabaseDataVolumeType`  | No | EBS type for data volumes. Default: same as `DatabaseLogVolumeType`. Set to `fsx` for FSx for NetApp ONTAP storage. | 
|  `DatabaseOthersVolumeType`  | No | EBS type for other volumes. Default: `gp3`. | 
|  `DatabaseDataFsxVolumeSize`  | Conditional | FSx data volume size in GB. Required when `DatabaseLogVolumeType` is `fsx`. | 
|  `DatabaseLogFsxVolumeSize`  | Conditional | FSx log volume size in GB. Required when `DatabaseLogVolumeType` is `fsx`. | 
|  `DatabaseOtherFsxVolumeSize`  | Conditional | FSx volume size in GB for other SAP filesystems. Required when `DatabaseLogVolumeType` is `fsx`. | 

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