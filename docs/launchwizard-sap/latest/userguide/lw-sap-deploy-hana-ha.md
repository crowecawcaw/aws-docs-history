

# Deploy SAP HANA database: High availability

## Architecture overview
<a name="lw-sap-deploy-hana-ha-architecture"></a>

The following diagram shows the high availability (HA) SAP HANA deployment across two Availability Zones with HANA System Replication and a Pacemaker cluster managing failover.

![Architecture diagram of SAP HANA HA with two nodes across Availability Zones.](https://docs.aws.amazon.com/launchwizard-sap/latest/userguide/images/deploy-hana-ha-architecture.png)


Launch Wizard for SAP deploys and configures the following:
+ Two EC2 instances (primary and standby) in separate Availability Zones
+ EBS volumes for `/hana/data`, `/hana/log`, and `/hana/shared` on each node
+ Amazon EFS for shared filesystems (`/sapmnt`, `/usr/sap/trans`)
+ HANA System Replication (HSR) in synchronous mode between the primary and secondary sites
+ A Pacemaker cluster with `fence_aws` fencing agent for automated failover
+ An overlay IP address routed to the active node for client connectivity
+ Security groups for database and application access

## Before you begin
<a name="lw-sap-deploy-hana-ha-before"></a>
+ Complete the [prerequisites](lw-sap-prerequisites.md) (IAM, networking, operating system image, instance access).
+ Prepare **two private subnets in different Availability Zones** within the same VPC.
+ Upload your SAP HANA installation media to an Amazon S3 bucket. The bucket name must begin with `launchwizard`. For details, see [Software downloads](lw-sap-software-downloads.md).
+ Choose an overlay IP address. This address must be a valid private IPv4 address from one of the standard ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, or `100.64.0.0/10`) but must **not** fall within your VPC CIDR block. Launch Wizard for SAP creates a route table entry that points this address to the active HANA node.
+ Decide whether to install SAP HANA software during deployment or provision infrastructure only.

## Deploy using the console
<a name="lw-sap-deploy-hana-ha-console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Create deployment**.

1. Select **SAP** as the workload, then **SAP HANA database HA deployment**. Choose **Launch deployment wizard**.

The wizard guides you through five steps. Most fields have sensible defaults. Focus on the following decisions:

1.  **Review Permissions** - Confirm the IAM role. No input required. Choose **Next**.

1.  **Define Infrastructure** - Enter the following:
   +  **Deployment name** - alphanumeric, no hyphens or spaces.
   +  **Configuration** - create a new infrastructure configuration or apply a saved one. Give it a descriptive name (for example, `sap-finance-prod-ha` or `sap-erp-ha`). See [Reusable infrastructure settings](lw-sap-planning-inputs.md#lw-sap-infrastructure-configs).
   +  **Deployment environment** - choose **Production** or **Non-Production**.
   +  **Key pair, VPC** - select the resources you created during prerequisites.
   +  **Primary Availability Zone and subnet** - the AZ for the primary HANA node.
   +  **Secondary Availability Zone and subnet** - a different AZ for the standby node.
   +  **Verify Connectivity** - you must check this box to confirm your private subnets have outbound internet connectivity.
   +  **Security groups** - create new or select existing. If creating new, you can add CIDR ranges or security group IDs for external connectivity.

     The remaining fields on this step (timezone, EBS encryption, DNS, proxy, SAP system admin group ID, tags) have defaults or are optional. Choose **Next**.

1.  **Configure application settings** - Enter the following:
   +  **HANA System ID (SID)** - a 3-character identifier, unique in your landscape. Default: `HDB`.
   +  **HANA Instance number** - default: `00`.
   +  **Primary hostname** and **Secondary hostname** - max 13 characters each, alphanumeric and hyphens only.
   +  **Overlay IP address** - the virtual IP address that clients use to connect to the active HANA node. Must be outside your VPC CIDR.
   +  **Primary site name** and **Secondary site name** - identifiers for the two HSR replication sites (for example, `site1` and `site2`).
   +  **Pacemaker tag** - a unique tag name used for fencing. Must be unique within your AWS account.
   +  **HANA software install** - choose **Yes** to install HANA from S3, or **No** for infrastructure only.
   +  **S3 location for HANA media** - if installing, provide the S3 URI. The bucket name must begin with `launchwizard`.
   +  **HANA password** - if installing, provide a password (10-13 characters, mixed case, at least one digit, special characters `#`, `@`, `_` only).

     Choose **Next**.

1.  **Configure deployment** - Enter the following:
   +  **Operating system and version** - select the image that matches your Marketplace subscription. For HA deployments, use a `For-SAP` image that includes HA cluster packages. See [Operating system images](lw-sap-prerequisites-os-images.md).
   +  **Instance sizing** - use the resource recommendation (specify vCPU and memory) or select an instance type directly. Both nodes use the same instance type. Launch Wizard for SAP shows a cost estimate.
   +  **Capacity Reservation** - optional, turn on **Use Capacity Reservations** to launch both nodes into your Amazon EC2 Capacity Reservations. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations).
   +  **Backup** - choose between self-managed backup to Amazon S3, fully managed backup with AWS Backup, or no backup. If using AWS Backup, select an existing backup plan.
   +  **IAM permissions** - check the box to confirm the required policy is attached to the Launch Wizard IAM role.

     Choose **Next**.

1.  **Review and deploy** - Review your selections and choose **Deploy**. Deployment takes approximately 30-45 minutes.

## Deploy using the API
<a name="lw-sap-deploy-hana-ha-api"></a>

Use the AWS CLI to create a deployment with a JSON specification file:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapHanaHA \
    --name "<DeploymentName>" \
    --specifications file://SapHanaHa.json \
    --region <region>
```

The deployment name must be alphanumeric only (no hyphens, underscores, or spaces).

### Example specification files
<a name="_example_specification_files"></a>

#### Full deployment with HANA software
<a name="_full_deployment_with_hana_software"></a>

The following example installs SAP HANA in a high availability configuration across two Availability Zones with HSR and Pacemaker. Replace the example values with your own.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "AvailabilityZone2PrivateSubnet1Id": "subnet-0def456abc789012b",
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
  "DatabasePrimaryHostname": "hana1",
  "DatabaseSecondaryHostname": "hana2",
  "DatabaseVirtualIpAddress": "192.168.100.1",
  "DatabasePrimarySiteName": "site1",
  "DatabaseSecondarySiteName": "site2",
  "DatabasePacemakerTag": "sapHdbHaCluster",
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

The following example provisions the HA infrastructure (two EC2 instances, EBS volumes, overlay IP routes, Pacemaker tag) without installing HANA.

```json
{
  "KeyPairName": "my-sap-keypair",
  "VpcId": "vpc-0abc123def456789a",
  "AvailabilityZone1PrivateSubnet1Id": "subnet-0abc123def456789a",
  "AvailabilityZone2PrivateSubnet1Id": "subnet-0def456abc789012b",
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
  "DatabasePrimaryHostname": "hana1",
  "DatabaseSecondaryHostname": "hana2",
  "DatabaseVirtualIpAddress": "192.168.100.1",
  "DatabasePrimarySiteName": "site1",
  "DatabaseSecondarySiteName": "site2",
  "DatabasePacemakerTag": "sapHdbHaCluster",
  "DatabaseInstanceType": "r6i.8xlarge",
  "DatabaseLogVolumeType": "gp3",
  "DisableDeploymentRollback": "No",
  "SaveDeploymentArtifacts": "No"
}
```

For more details on deployment modes, see [Deploy using the API](lw-sap-deploy-api-reference.md).

### Specification reference
<a name="_specification_reference"></a>

The following tables list all available parameters for the `SapHanaHA` deployment pattern, grouped by function. Parameters specific to the HA pattern are marked with **(HA)**.

#### Infrastructure and networking
<a name="_infrastructure_and_networking"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `KeyPairName`  | Yes | EC2 key pair name. | 
|  `VpcId`  | Yes | VPC ID. | 
|  `AvailabilityZone1PrivateSubnet1Id`  | Yes | Private subnet ID for the primary node. | 
|  `AvailabilityZone2PrivateSubnet1Id` **(HA)**  | Yes | Private subnet ID for the secondary node. Must be in a different Availability Zone from `AvailabilityZone1PrivateSubnet1Id`. | 
|  `Timezone`  | Yes | Time zone for the SAP system (for example, `UTC`, `PST`). | 
|  `EnableEbsVolumeEncryption`  | Yes |  `Yes` or `No`. If `Yes`, provide `EbsKmsKeyArn`. | 
|  `EbsKmsKeyArn`  | Conditional | KMS key ARN. Required when `EnableEbsVolumeEncryption` is `Yes`. | 
|  `DomainName`  | No | Domain name for FQDN (for example, `example.com`). | 
|  `HostedZoneName`  | No | Route 53 hosted zone name (for example, `sap.example.com`). | 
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
|  `NewDatabaseSecurityGroupName`  | Conditional | Name for the new database security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewApplicationSecurityGroupName`  | Conditional | Name for the new application security group. Required when `CreateSecurityGroup` is `Yes`. | 
|  `NewSecurityGroupRules`  | Conditional | Stringified JSON array of inbound rules. Required when `CreateSecurityGroup` is `Yes`. `[{"type":"ip","value":"10.0.0.0/16"},{"type":"securityGroupId","value":"sg-0abc123def456789a"}]`  | 

#### Instance and HANA configuration
<a name="_instance_and_hana_configuration"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseOperatingSystem`  | Yes | Operating system label from the Launch Wizard for SAP dropdown. See [valid values](lw-sap-deploy-api-reference.md). | 
|  `DatabaseAmiId`  | Yes | AMI ID for the operating system image. See [Finding the AMI ID for API deployments](lw-sap-prerequisites-os-images.md#lw-sap-prerequisites-os-images-ami-lookup). | 
|  `DatabasePrimaryHostname`  | Yes | Hostname for the primary node. Max 13 characters, alphanumeric and hyphens. | 
|  `DatabaseSecondaryHostname` **(HA)**  | Yes | Hostname for the secondary (standby) node. Max 13 characters, alphanumeric and hyphens. | 
|  `DatabaseInstanceType`  | Yes | EC2 instance type (for example, `r6i.8xlarge`). Both nodes use the same type. | 
|  `DatabasePrimaryByoip`  | No | Specific private IPv4 address for the primary node. Auto-assigned if omitted. | 
|  `DatabaseStandbyByoips` **(HA)**  | No | Specific private IPv4 address for the secondary node. Auto-assigned if omitted. | 
|  `DedicatedHostId`  | Conditional | Dedicated Host ID. Required for High Memory instances. | 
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
|  `DatabaseSecondaryCapacityReservationId` **(HA)**  | Conditional | Capacity Reservation ID for the secondary node, in the second Availability Zone. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationId`. | 
|  `DatabaseCapacityReservationGroupArn`  | Conditional | ARN of the Capacity Reservation group. Required when `DatabaseCapacityReservationTarget` is `CapacityReservationGroup`. | 
|  `DatabaseCapacityReservationOnly`  | No |  `Yes` (default) to fail the launch when the group does not have enough available capacity, `No` to launch into On-Demand capacity instead. Applies to a group target only. | 

#### High availability
<a name="_high_availability"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseVirtualIpAddress` **(HA)**  | Yes | Overlay IP address for client connections. Must be outside the VPC CIDR range. Pacemaker moves this IP to the active node during failover. Example: `192.168.1.1`. | 
|  `DatabasePrimarySiteName` **(HA)**  | Yes | HANA System Replication primary site name (for example, `WS1`). Alphanumeric only. | 
|  `DatabaseSecondarySiteName` **(HA)**  | Yes | HANA System Replication secondary site name (for example, `WS2`). Alphanumeric only. | 
|  `DatabasePacemakerTag` **(HA)**  | Yes | Unique tag for the Pacemaker cluster, used by the `fence_aws` STONITH agent. Alphanumeric only - no hyphens, underscores, or special characters. Must be unique across all HA deployments in the same account and Region. | 

#### Storage
<a name="_storage"></a>


| Parameter | Required | Description | 
| --- | --- | --- | 
|  `DatabaseLogVolumeType`  | Yes | EBS volume type for logs: `gp2`, `gp3`, `io1`, `io2`, or `fsx`. | 
|  `DatabaseDataVolumeType`  | No | EBS type for data volumes. Default: same as `DatabaseLogVolumeType`. | 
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