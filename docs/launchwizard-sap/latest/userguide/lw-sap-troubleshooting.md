

# Troubleshooting

## View provisioning events
<a name="lw-sap-troubleshooting-events"></a>

Launch Wizard for SAP uses AWS Systems Manager Automation and AWS CloudFormation to provision infrastructure and install SAP software. When a deployment fails, the first step is to review the provisioning events.

### Using the console
<a name="_using_the_console"></a>

1. Open the [Launch Wizard for SAP console](https://console.aws.amazon.com/launchwizard) and choose **Deployments**.

1. Choose the deployment name.

1. Review the **Deployment events** section. Failed events show a status of **FAILED** and include an error message describing the cause.

### Using the API
<a name="_using_the_api"></a>

```bash
aws launch-wizard list-deployment-events \
    --deployment-id <deployment-id> \
    --region <region>
```

Each event includes a name, status, description, and timestamp. Failed events contain the error message in the description.

## Inspect the AWS CloudFormation stack
<a name="lw-sap-troubleshooting-cloudformation"></a>

If the provisioning event points to an infrastructure creation failure, inspect the AWS CloudFormation stack events for the specific resource that failed.

### Using the console
<a name="_using_the_console_2"></a>

1. Open the [AWS CloudFormation console](https://console.aws.amazon.com/cloudformation).

1. Find the stack named `LaunchWizard-<DeploymentName>`.

1. Choose the **Events** tab and filter for `CREATE_FAILED` to identify the failing resource and its error message.

### Using the API
<a name="_using_the_api_2"></a>

```bash
aws cloudformation describe-stack-events \
    --stack-name LaunchWizard-<DeploymentName> \
    --region <region>
```

Look for events with `ResourceStatus` of `CREATE_FAILED`. The `ResourceStatusReason` field contains the error message.

## Installation log locations
<a name="lw-sap-troubleshooting-logs"></a>

When troubleshooting a failed deployment, the following log files on the deployed instances contain useful diagnostic information:


| Directory | Contents | 
| --- | --- | 
|  `/root/install/`  | Main Launch Wizard for SAP installation logs | 
|  `/root/install/scripts/`  | Installation scripts executed by Launch Wizard for SAP | 
|  `/root/install/scripts/log/`  | Script execution logs | 
|  `/tmp/` (or `/usr/sap/tmp/` on CIS-hardened AMIs) | SAP installation output files. For application patterns, look for `NW_ABAP_DB` (database), `NW_ABAP_APP` (application server), or `NW_ABAP_CI` (central instance for single-node deployments). | 
|  `/var/log/messages`  | System log (general OS and service messages) | 
|  `/var/log/zypper.log`  | SUSE package manager log (SUSE images only) | 
|  `/var/log/yum.log`  | RHEL package manager log (RHEL images only) | 
|  `/var/log/pacemaker/`  | Pacemaker cluster logs including `pacemaker.log` and `corosync.log` (HA deployments only) | 

Connect to the instance using Session Manager to access these logs. If the deployment rolled back and instances were terminated, check whether you set `DisableDeploymentRollback` to `Yes` during deployment to retain the instances for investigation.

### CloudWatch Logs
<a name="_cloudwatch_logs"></a>

Launch Wizard for SAP streams deployment logs to Amazon CloudWatch Logs. The log group name follows the format `LaunchWizard-<DeploymentName>`. Pre- and post-deployment configuration script output is logged to `lw-customization/…​/preDeploymentConfiguration` and `lw-customization/…​/postDeploymentConfiguration` within this log group.

## Common errors
<a name="lw-sap-troubleshooting-common-errors"></a>

 **Instance type not supported in Availability Zone** 

The requested instance type is not available in the selected Availability Zone. Choose a different Availability Zone for your deployment, or select an instance type that is available in your preferred zone.

 **Infrastructure template already exists** 

A saved infrastructure configuration with the same name already exists. Either rename the new configuration, choose a different existing configuration, or delete the existing configuration first.

 **An Internal Error Occurred (SSM for SAP)** 

This error can occur during the first deployment if the AWS Systems Manager for SAP service-linked role has not been created. Verify that the `AWSSSMForSAPServiceLinkedRolePolicy` managed policy exists in your account. If it does not, the service-linked role was not created automatically. Retry the deployment - Launch Wizard for SAP creates the role on the next attempt.

 **Media download/extraction failed** 

The SAP HANA installation media at the specified S3 path could not be downloaded or extracted. Verify that the S3 bucket name begins with `launchwizard`, the IAM role has read access to the bucket, and the media files are valid SAP installation archives.

 **WaitCondition timed out** 

The SAP installation script did not signal completion within the allowed time. Common causes include insufficient instance memory for the SAP HANA installation, network connectivity issues preventing access to OS package repositories, or incorrect SAP media files. Connect to the instance using Session Manager and review the installation logs.

If the instance was unexpectedly rebooted during deployment, check whether account-level automatic patching (such as AWS Systems Manager Patch Manager with a `RebootIfNeeded` baseline) triggered a reboot during the installation. Modify patching schedules or change calendars to prevent automatic reboots during Launch Wizard for SAP deployments.

 **Capacity Reservation validation failed** 

The SAP HANA database instances cannot use the Capacity Reservation or group that the deployment targets. Choose a target that matches the Availability Zone, instance type, tenancy, and AMI platform of the instances, and that has available capacity. See [Capacity Reservations for database instances](lw-sap-planning-decisions.md#lw-sap-planning-decisions-capacity-reservations).

 **Database instance failed to launch into a Capacity Reservation** 

The target did not have enough available capacity at launch. This can happen when another launch uses the capacity after the deployment starts. Add capacity or choose a different target, then deploy again.

 **Service quota exceeded** 

Launch Wizard for SAP enforces application-level limits of 25 active deployments per pattern per account and 3 concurrent deployments. For resource-level quotas (EC2 instances, EBS volumes, VPCs), see [Service quotas](lw-sap-prerequisites-quotas.md).

## Contact support
<a name="lw-sap-troubleshooting-support"></a>

If you cannot resolve the issue, create a support case with the following information:
+  **Error description** - the error message from the Launch Wizard for SAP console or API
+  **Deployment details** - account ID, deployment name, deployment pattern, SAP HANA version, SAP application, operating system, instance family and type, AMI type (Marketplace or BYOS)
+  **Proxy configuration** - whether a proxy server was configured
+  **Instance retention** - whether instances were retained after failure (`DisableDeploymentRollback`)
+  ** AWS CloudFormation stack ID** - the ID of the failed stack (format: `LaunchWizard-<DeploymentName>`)
+  **Troubleshooting steps taken** - what you have already tried