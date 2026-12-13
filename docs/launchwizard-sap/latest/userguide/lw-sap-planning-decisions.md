

# Deployment decisions

 AWS Launch Wizard for SAP provides flexibility in how your SAP system is deployed. Beyond the core infrastructure and SAP software choices, you can customise the deployment with pre- and post-deployment scripts, enable operational monitoring through SSM for SAP, configure backup agents, set up a shared transport directory, and control proxy and rollback behaviour. This page summarises each option to help you plan before you deploy.

## Pre- and post-deployment scripts
<a name="_pre_and_post_deployment_scripts"></a>

You can run custom shell scripts at two stages of the deployment:
+  **Pre-deployment scripts** run after instance launch and baseline OS configuration, before SAP software installation. Maximum runtime: 45 minutes.
+  **Post-deployment scripts** run after SAP software installation completes. Maximum runtime: 2 hours.

Upload your scripts to an Amazon S3 bucket, then reference them during deployment. Each script requires an S3 URL, execution sequence number, target node type, and a failure behavior (`CONTINUE` to proceed if the script fails, or `ROLLBACK` to cancel the deployment).

Common use cases include applying OS patches, installing monitoring agents, configuring NFS mounts, or running SAP post-installation tasks.

For API deployments, see the `ConfigurationScripts` parameter in the deployment specification reference for your pattern.

## SSM for SAP registration
<a name="_ssm_for_sap_registration"></a>

Launch Wizard for SAP can register deployed SAP systems with AWS Systems Manager for SAP (SSM for SAP) during deployment. When enabled, SSM for SAP discovers and monitors SAP components, provides operational insights, and enables automated operations such as backup scheduling.

To use this option:
+ Select **Register with SSM for SAP** during deployment.
+ The IAM role attached to the deployment must include SSM for SAP permissions. Attach the `AWSSystemsManagerForSAPFullAccess` managed policy to the `AmazonEC2RoleForLaunchWizard` role. For details, see [Setting up SSM for SAP](https://docs.aws.amazon.com/sap/latest/general/sap-management-ssm-setup.html) in the AWS SAP Guide.

If you plan to use AWS Backup fully managed mode for SAP HANA backups, SSM for SAP registration is required.

## Backup options
<a name="_backup_options"></a>

Launch Wizard for SAP supports three backup approaches for SAP HANA deployments:


| Option | Description | 
| --- | --- | 
|  **No backup**  | Deploy without backup configuration. Configure backups manually or using the `AWSSAP-InstallBackint` and `AWSSAP-InstallBackintForAWSBackup` SSM documents after deployment. | 
|  **Self-managed (Backint to Amazon S3)**  | Install the AWS Backint Agent during deployment. Backups are stored in an Amazon S3 bucket that you specify. You manage backup scheduling through SAP HANA tools. | 
|  **Fully managed (AWS Backup)**  | Register with SSM for SAP and associate the deployment with an AWS Backup plan. AWS Backup manages scheduling, retention, and lifecycle automatically. Requires an existing backup plan and vault. | 

For API deployments, set `InstallAwsBackintAgent` to `Yes` and provide `BackintSpecifications` for self-managed backups. For fully managed backups, configure the backup plan association through the console or through AWS Backup after deployment.

SAP ASE deployments do not use the Backint agent. Configure ASE backups using ASE tools after deployment.

## Proxy server
<a name="_proxy_server"></a>

If your instances require an HTTP proxy for outbound internet access, configure the proxy address during deployment. Launch Wizard for SAP sets the proxy environment variables, configures the package manager (zypper or yum), and updates the AWS CLI configuration on the deployed instances.

For details on the proxy parameters, see [Proxy server configuration](lw-sap-prerequisites-proxy.md).

## Transport domain
<a name="_transport_domain"></a>

For SAP application deployments (NetWeaver on HANA or ASE), you can configure an Amazon EFS transport directory during deployment. The transport directory provides shared `/usr/sap/trans` storage across SAP instances.

Options:
+  **Create new** - Launch Wizard for SAP creates an Amazon EFS file system and configures it as the transport directory.
+  **Use existing** - Provide an existing Amazon EFS file system ID.
+  **Skip** - Do not configure a transport directory. Set up transport sharing manually after deployment.

For API deployments, use the `SetupTransportDomainController`, `CreateTransportDomainControllerFileSystem`, and `TransportDomainControllerFileSystemId` parameters.

## Capacity Reservations for database instances
<a name="lw-sap-planning-decisions-capacity-reservations"></a>

For deployments with an SAP HANA database, you can launch the database instances into [Amazon EC2 On-Demand Capacity Reservations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-reservations.html) that you have created. The capacity that you reserved is then available for the database instances when you deploy. This applies to all six SAP HANA patterns. Capacity Reservations are not currently supported for application server instances or SAP ASE deployments.

The following table describes the targets that you can choose.


| Target | Description | 
| --- | --- | 
| No target (default) | The database instances launch into On-Demand capacity, or into an `open` Capacity Reservation that has matching attributes. | 
| Specific Capacity Reservation | You choose a Capacity Reservation for each database instance. If a Capacity Reservation does not have enough available capacity, the instance fails to launch and the deployment fails. | 
| Capacity Reservation group | You choose one group for all database instances. By default, an instance fails to launch if the group does not have enough available capacity. You can allow the instance to launch into On-Demand capacity instead. | 

In the console, turn on **Use Capacity Reservations** in the SAP HANA database settings, and then choose a target. For a group, turn off **Fail if reserved capacity isn’t available** to allow On-Demand capacity.

The following requirements apply:
+ The Capacity Reservation must be in the Availability Zone of the instance. It must match the instance type, tenancy, and the platform of the AMI.
+ You can use your own Capacity Reservations and Capacity Reservations that other accounts share with you.
+ Interruptible Capacity Reservations, Capacity Blocks, Dedicated Hosts, and the X1 and X1e instance types are not supported.
+ Launch Wizard for SAP does not create a cluster placement group when you target a Capacity Reservation. To reserve capacity in a placement group, create the Capacity Reservations in that group.

The platform of the Capacity Reservation must be the platform that the AMI reports. Most SAP images report `Linux/UNIX`. Older Red Hat Enterprise Linux for SAP versions and your own images can report a different platform, such as `Red Hat Enterprise Linux`. To check an AMI, run the following command:

```bash
aws ec2 describe-images \
    --image-ids <ami-id> \
    --query "Images[].PlatformDetails"
```

Create the Capacity Reservations before you deploy. We recommend `targeted` Capacity Reservations. An `open` Capacity Reservation also accepts other matching instances in your account, including the application instances of the same deployment. Amazon EC2 bills a Capacity Reservation at the On-Demand rate whether or not instances run in it. For more information, see [Capacity Reservation pricing and billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-reservations-pricing-billing.html) in the *Amazon EC2 User Guide*.

Instances that target a Capacity Reservation require Instance Metadata Service Version 2 (IMDSv2) and reject Instance Metadata Service Version 1 (IMDSv1) requests. Before you use Capacity Reservations for production systems, test your scripts and SAP software with IMDSv2.

When a Capacity Reservation ends, the instances that run in it keep running:
+ An instance that targets the Capacity Reservation by ID runs in On-Demand capacity. If you stop it, it cannot start again until you change its Capacity Reservation settings.
+ An instance that targets a group moves to another matching Capacity Reservation in the group, or runs in On-Demand capacity.

To change the target of a database instance after deployment, modify the instance in Amazon EC2. For the steps, see [Modify the Capacity Reservation settings of your instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-reservations-modify-instance.html) in the *Amazon EC2 User Guide*. For the permissions, see [Capacity Reservation permissions](lw-sap-prerequisites-iam.md#lw-sap-prerequisites-iam-capacity-reservations).

For API deployments, see [Capacity Reservation targets](lw-sap-deploy-api-reference.md#lw-sap-deploy-api-reference-capacity-reservations).

## Deployment rollback
<a name="_deployment_rollback"></a>

The `DisableDeploymentRollback` parameter controls whether Launch Wizard for SAP retains provisioned resources after a failed deployment.

When you deploy through the console, Launch Wizard for SAP retains all provisioned resources if the deployment fails. You can connect to the instances using Session Manager and inspect installation logs to diagnose the failure.

When you deploy through the API, set the `DisableDeploymentRollback` parameter. Set it to `Yes` to retain resources on failure, matching the console default. Set it to `No` to delete all created resources automatically. For initial deployments, set this parameter to `Yes` so that you can troubleshoot from the deployed instances.