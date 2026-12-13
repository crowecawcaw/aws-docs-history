

# Additional API details

Use the `create-deployment` operation in the AWS Launch Wizard for SAP API to deploy SAP systems programmatically. This page covers general API concepts that apply to all deployment patterns. For pattern-specific parameters and examples, see the individual deployment pages.

## Discover available parameters
<a name="_discover_available_parameters"></a>

To retrieve the full list of parameters for any deployment pattern, use the `GetWorkloadDeploymentPattern` operation:

```bash
aws launch-wizard get-workload-deployment-pattern \
    --deployment-pattern-name SapHanaSingle \
    --workload-name SAP \
    --region us-east-1
```

Replace `SapHanaSingle` with your deployment pattern:


| Pattern name | Description | 
| --- | --- | 
|  `SapHanaSingle`  | SAP HANA database: Single instance | 
|  `SapHanaHA`  | SAP HANA database: High availability | 
|  `SapHanaMulti`  | SAP HANA database: Scale-out | 
|  `SapNWOnHanaSingle`  | SAP application on HANA: Single instance | 
|  `SapNWOnHanaHA`  | SAP application on HANA: High availability | 
|  `SapNWOnHanaMulti`  | SAP application on HANA: Distributed | 
|  `SapNWOnAseSingle`  | SAP application on ASE: Single instance | 
|  `SapNWOnAseMulti`  | SAP application on ASE: Distributed | 

## Validate with a dry run
<a name="_validate_with_a_dry_run"></a>

Before creating a deployment, validate your specification file with the `--dry-run` flag. This checks parameter names, types, and required fields without creating any resources:

```bash
aws launch-wizard create-deployment \
    --workload-name SAP \
    --deployment-pattern-name SapHanaSingle \
    --name "myvalidationtest" \
    --specifications file://my-specs.json \
    --dry-run \
    --region us-east-1
```

A successful dry run returns an empty error list. If validation fails, the response includes specific parameter names and error messages.

**Note**  
Dry-run validation checks parameter names and types but does not validate the content of stringified JSON fields such as `SapInstallationSpecifications`. Errors in those fields only appear during the actual deployment.

## Deployment modes
<a name="_deployment_modes"></a>

You can control how much software Launch Wizard for SAP installs by combining `InstallDatabaseSoftware` and `InstallSap`:


| InstallDatabaseSoftware | InstallSap | Result | 
| --- | --- | --- | 
|  `Yes`  |  `Yes`  | Full deployment - installs database software, SAP application, and provisions all infrastructure. | 
|  `Yes`  |  `No`  | Database only - installs database software and provisions all infrastructure. SAP application installation is skipped. | 
|  `No`  |  `No`  | Infrastructure only - provisions EC2 instances, EBS volumes, security groups, and networking without installing any software. Use this when you want Launch Wizard for SAP to create the infrastructure and install the software yourself. | 

**Note**  
For HANA-only patterns (`SapHanaSingle`, `SapHanaHA`, `SapHanaMulti`), only `InstallDatabaseSoftware` applies. Set it to `No` for infrastructure-only deployments.

## SAP installation specifications
<a name="_sap_installation_specifications"></a>

For NetWeaver patterns, the `SapInstallationSpecifications` parameter is a stringified JSON object that tells SWPM (SAP Software Provisioning Manager) how to install the SAP application. The format is:

```json
{
  "parameters": {
    "ASCS_INSTANCE_NR": "01",
    "CI_INSTANCE_NR": "02",
    "PRODUCT_ID": "saps4hana-2023",
    "HDB_SCHEMA_NAME": "SAPABAP1",
    "SAPINST_CD_SAPCAR": "s3://amzn-s3-demo-bucket/SAPCAR",
    "SAPINST_CD_SWPM": "s3://amzn-s3-demo-bucket/SWPM",
    "SAPINST_CD_KERNEL": "s3://amzn-s3-demo-bucket/KERNEL",
    "SAPINST_CD_LOAD": "s3://amzn-s3-demo-bucket/EXPORT",
    "SAPINST_CD_RDBMS": "s3://amzn-s3-demo-bucket/RDB",
    "SAPINST_CD_RDBMS_CLIENT": "s3://amzn-s3-demo-bucket/RDBCLIENT"
  },
  "onFailureBehaviour": "CONTINUE"
}
```

Key fields:
+  `PRODUCT_ID` - The SAP product to install. Allowed values: `saps4hana-2025`, `saps4hana-2023`, `saps4hana-2022`, `saps4hana-2021`, `saps4hana-2020`, `saps4hana-1909`, `saps4hanafoundations-2025`, `saps4hanafoundations-2023`, `saps4hanafoundations-2022`, `saps4hanafoundations-2021`, `sapbw4hana-2023`, `sapbw4hana-2021`, `sapbw4hana-2.0`, `sapNetWeaver-752`, `sapNetWeaver-750`, `sapNetweaverJavaOnly-750`, `sapsolman-7.2`.
+  `HDB_SCHEMA_NAME` - The HANA schema name. The SAP default is `SAPABAP1`.
+  `SAPINST_CD_*` - S3 paths to SAP installation media. Each path should point to a folder containing the relevant SAP archive files.
+  `onFailureBehaviour` - Set to `CONTINUE` to proceed with the deployment even if a SWPM step fails, or `ROLLBACK` to cancel. Optional; defaults to `ROLLBACK`.

For high-availability patterns (`SapNWOnHanaHA`), additional fields are required inside `parameters`:
+  `ASCS_VIRTUAL_HOSTNAME` and `ASCS_OVERLAY_IP` - Virtual hostname and overlay IP for the ASCS Pacemaker resource.
+  `ERS_VIRTUAL_HOSTNAME` and `ERS_OVERLAY_IP` - Virtual hostname and overlay IP for the ERS Pacemaker resource.
+  `DB_VIRTUAL_HOSTNAME` - Virtual hostname for the HANA database Pacemaker resource.
+  `SAP_PACEMAKER_TAG` - Tag name for the Pacemaker cluster. Must be unique across your account.

For Web Dispatcher deployments, add `WD_INSTANCE_NR` and `SAPINST_CD_WD` to the `parameters` object.

**Important**  
This entire JSON object must be passed as a single escaped string value in the specification file. See the pattern-specific deployment pages for correctly escaped examples.

## Backint specifications
<a name="_backint_specifications"></a>

To install the AWS Backint Agent for SAP HANA, set `InstallAwsBackintAgent` to `Yes` and provide the `BackintSpecifications` parameter as a stringified JSON object:

```json
{
  "backintBucketName": "my-hana-backups",
  "backintBucketFolder": "HANABackintBucketFolder",
  "backintBucketRegion": "us-east-1",
  "backintKmsKeyArn": "arn:aws:kms:us-east-1:111122223333:alias/aws/s3",
  "backintContinueOnFailure": "No",
  "backintCreateEbsVolume": "Yes"
}
```

Key fields:
+  `backintBucketName` - S3 bucket for HANA backups.
+  `backintBucketFolder` - Folder prefix within the bucket.
+  `backintBucketRegion` - Region where the S3 bucket resides.
+  `backintKmsKeyArn` - KMS key ARN for encrypting backups in S3.
+  `backintAgentVersion` - (Optional) SSM document version number for the AWS Backint Agent for SAP HANA installation document. This is a sequential integer (for example, `86`), not the agent binary version. Omit this field to install the latest version.
+  `backintContinueOnFailure` - Whether the deployment should continue if Backint installation fails. `Yes` or `No`.
+  `backintCreateEbsVolume` - Whether to create a dedicated EBS volume for local backup staging. `Yes` or `No`.

## Pre- and post-deployment scripts
<a name="_pre_and_post_deployment_scripts"></a>

Use the `ConfigurationScripts` parameter to run custom scripts before or after the deployment. The format is a stringified JSON object:

```json
{
  "preConfigurationScripts": {
    "onFailureBehaviour": "CONTINUE",
    "configurationScripts": [
      {
        "nodeTypesToRunScriptFor": ["DB"],
        "s3URL": "s3://amzn-s3-demo-bucket/scripts/pre-install.sh",
        "sequence": "0"
      }
    ]
  },
  "postConfigurationScripts": {
    "onFailureBehaviour": "CONTINUE",
    "configurationScripts": [
      {
        "nodeTypesToRunScriptFor": ["DB", "PAS"],
        "s3URL": "s3://amzn-s3-demo-bucket/scripts/post-install.sh",
        "sequence": "0"
      }
    ]
  }
}
```

Supported node types depend on the deployment pattern:
+ HANA-only patterns: `DB` 
+ NetWeaver single: `DB`, `PAS` 
+ NetWeaver HA: `DB`, `ASCS`, `ERS`, `PAS` 
+ NetWeaver distributed: `DB`, `PAS`, `AAS` 

## Security group options
<a name="_security_group_options"></a>

You can either bring your own security groups or have Launch Wizard for SAP create them:

 **Use existing security groups (recommended for production):** 

Set `CreateSecurityGroup` to `No` and provide the security group IDs. See [Security group prerequisites](lw-sap-prerequisites-security-groups.md) for the port rules each tier requires.

```json
"CreateSecurityGroup": "No",
"DatabaseSecurityGroupId": "sg-0abc123def456789a",
"ApplicationSecurityGroupId": "sg-0def456789abcdef0"
```

 **Create new security groups:** 

Set `CreateSecurityGroup` to `Yes` and provide names and ingress rules. Launch Wizard for SAP creates both a database-tier and application-tier security group with the inter-tier rules added automatically.

```json
"CreateSecurityGroup": "Yes",
"NewDatabaseSecurityGroupName": "sap-db-sg",
"NewApplicationSecurityGroupName": "sap-app-sg",
"NewSecurityGroupRules": "[{\"type\":\"ip\",\"value\":\"10.0.1.0/28\"},{\"type\":\"securityGroupId\",\"value\":\"sg-0abc123bastion\"}]"
```

**Important**  
The `NewSecurityGroupRules` ingress rules are applied identically to both the database and application security groups. You cannot provide different rules for each tier through this parameter. For fine-grained per-tier rules, create the security groups beforehand and use `CreateSecurityGroup: No`.

## Capacity Reservation targets
<a name="lw-sap-deploy-api-reference-capacity-reservations"></a>

To launch the SAP HANA database instances into your Amazon EC2 Capacity Reservations, set `DatabaseCapacityReservationTarget`. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations) for the targets and requirements.
+  `CapacityReservationId` - provide a Capacity Reservation ID for every database instance. In scale-out deployments, the subordinate and standby parameters take a list of IDs: the first ID is used for node 1, the second for node 2, and so on. Provide one ID for each node, or one ID for all nodes of the role.
+  `CapacityReservationGroup` - provide the group ARN instead.

The following example targets a Capacity Reservation for each node of a `SapHanaHA` deployment:

```json
"DatabaseCapacityReservationTarget": "CapacityReservationId",
"DatabasePrimaryCapacityReservationId": "cr-1234567890abcdef0",
"DatabaseSecondaryCapacityReservationId": "cr-0abcdef1234567890"
```

The following example targets a Capacity Reservation group:

```json
"DatabaseCapacityReservationTarget": "CapacityReservationGroup",
"DatabaseCapacityReservationGroupArn": "arn:aws:resource-groups:us-east-1:111122223333:group/hana-capacity-reservations"
```

Launch Wizard for SAP checks the targets before it creates any resource. To run the same check without creating resources, use the `--dry-run` flag.

## Operating system identifiers
<a name="lw-sap-deploy-api-reference-os"></a>

The `DatabaseOperatingSystem` and `ApplicationOperatingSystem` parameters accept the exact string values listed below. The value determines which AWS Marketplace subscription and AMI Launch Wizard for SAP selects for the deployment.

### SUSE Linux Enterprise Server (on-demand)
<a name="_suse_linux_enterprise_server_on_demand"></a>

 `SuSE-Linux-15-SP7-For-SAP-HVM`, `SuSE-Linux-15-SP6-For-SAP-HVM`, `SuSE-Linux-15-SP5-For-SAP-HVM`, `SuSE-Linux-15-SP4-For-SAP-HVM`, `SuSE-Linux-12-SP5-For-SAP-HVM` 

Without "for SAP" (no HA packages): `SuSE-Linux-15-SP7-HVM`, `SuSE-Linux-15-SP6-HVM`, `SuSE-Linux-15-SP5-HVM`, `SuSE-Linux-12-SP5-HVM` 

### SUSE Linux Enterprise Server (BYOS)
<a name="_suse_linux_enterprise_server_byos"></a>

 `SuSE-Linux-15-SP7-For-SAP-BYOS-HVM`, `SuSE-Linux-15-SP6-For-SAP-BYOS-HVM`, `SuSE-Linux-15-SP5-For-SAP-BYOS-HVM`, `SuSE-Linux-15-SP4-For-SAP-BYOS-HVM`, `SuSE-Linux-12-SP5-For-SAP-BYOS-HVM` 

### Red Hat Enterprise Linux (on-demand)
<a name="_red_hat_enterprise_linux_on_demand"></a>

 `Red-Hat-Enterprise-Linux-10.0-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-9.8-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-9.6-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-9.4-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-9.2-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-9.0-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-8.10-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-8.8-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-8.6-For-SAP-HA-US-HVM`, `Red-Hat-Enterprise-Linux-8.4-For-SAP-HA-US-HVM` 

### Red Hat Enterprise Linux (BYOS)
<a name="_red_hat_enterprise_linux_byos"></a>

 `Red-Hat-Enterprise-Linux-10.0-BYOS`, `Red-Hat-Enterprise-Linux-9.8-BYOS`, `Red-Hat-Enterprise-Linux-9.6-BYOS`, `Red-Hat-Enterprise-Linux-9.4-BYOS`, `Red-Hat-Enterprise-Linux-9.2-BYOS`, `Red-Hat-Enterprise-Linux-8.10-BYOS`, `Red-Hat-Enterprise-Linux-8.8-BYOS` 

**Note**  
BYOS AMIs for RHEL 8.4, 8.6, and 9.0 have been deregistered by Red Hat. Use the on-demand Marketplace AMIs for these versions, or use a custom AMI with `DatabaseAmiId`.

### Custom AMI
<a name="_custom_ami"></a>

When using a custom AMI, set the operating system parameter to the base OS that your AMI is built from (for example, `Red-Hat-Enterprise-Linux-9.4-BYOS`) and provide the AMI ID in `DatabaseAmiId` or the corresponding application AMI parameter.