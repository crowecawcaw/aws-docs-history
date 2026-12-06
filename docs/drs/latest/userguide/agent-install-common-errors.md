

# Common agent installation errors

This topic covers platform-agnostic installation errors related to AWS credentials, account configuration, IAM, and agent lifecycle. These errors occur on both Linux and Windows.

**Topics**
+ [DRS-INST-007: Reboot required after uninstallation](#error-reboot-after-uninstall)
+ [DRS-INST-010: Outdated agent installer version](#error-outdated-installer)
+ [DRS-INST-020: Missing marketplace license permissions](#error-marketplace-permissions)
+ [DRS-INST-021: Server registered to different Region or account](#error-account-region-mismatch)
+ [DRS-INST-901: Account not initialized](#error-uninitialized-account)
+ [DRS-INST-902: Failed to validate AWS credentials](#error-invalid-credentials)
+ [DRS-INST-903: Connection attempt failed on port 443](#error-connection-timeout)
+ [DRS-INST-904: Missing agent installation policy](#error-missing-installer-policy)
+ [DRS-INST-905: Source server already exists](#error-source-server-exists)
+ [DRS-INST-906: Volume exceeds size limit](#error-volume-too-large)
+ [DRS-INST-907: Request signature mismatch](#error-request-signature)
+ [DRS-INST-908: Root or administrator privileges required](#error-root-privileges)
+ [DRS-INST-911: Secure connection failed while downloading files](#error-download-ssl-failure)
+ [DRS-INST-912: Operating system is not supported](#error-unsupported-os)
+ [DRS-INST-913: Invalid endpoint](#error-invalid-endpoint)
+ [DRS-INST-918: Operating system has reached its end of life](#error-end-of-life-os)
+ [DRS-INST-923: Agent volume is not an Amazon EBS volume](#error-maz-agent-disk-not-ebs)
+ [DRS-INST-924: Multi-AZ requires an Amazon EC2 instance](#error-maz-agent-disk-not-ec2)
+ [DRS-INST-925: Installer could not read the agent volume ID](#error-maz-agent-disk-unresolved)
+ [DRS-INST-926: Agent volume layout not supported](#error-maz-agent-disk-mount)
+ [DRS-INST-927: Instance is not a Nitro-based instance](#error-maz-agent-disk-not-nitro)
+ [DRS-INST-928: Agent volume not replicated](#error-maz-agent-disk-not-reported)
+ [DRS-INST-929: Multi-AZ not confirmed by the service](#error-maz-not-confirmed)
+ [Registration refused because of Amazon EBS Multi-AZ volumes](#error-maz-registration-refused)
+ [Could not verify the Amazon EBS Multi-AZ status of the attached volumes](#error-maz-volumes-not-verified)
+ [AWS Elastic Disaster Recovery could not use its service-linked role](#error-maz-service-linked-role)
+ [Account setup errors](#common-account-setup-errors)

## DRS-INST-007: Reboot required after uninstallation
<a name="error-reboot-after-uninstall"></a>

**Error message:** `Error code: DRS-INST-007 - Reboot required after uninstallation`

**Cause:** The previous agent was uninstalled but the kernel driver is still loaded in memory. A reboot is required to fully remove it.

**Resolution:**

1. Reboot the source server.

1. Run the installer again after the reboot completes.

## DRS-INST-010: Outdated agent installer version
<a name="error-outdated-installer"></a>

**Error message:** `Error code: DRS-INST-010 - Outdated agent installer version`

**Cause:** You are using an old version of the installer. The installer does not self-update in all scenarios.

**Resolution:**

1. Download the latest installer from the AWS Elastic Disaster Recovery console. Choose **Source servers**, then choose **Add server**.

1. On Linux, check the installed agent version:

   ```
   cat /var/lib/aws-replication-agent/agent.version
   ```

1. If a previous agent is installed, uninstall it first, reboot the server, then install the new version.

1. For download instructions, see [Adding source servers](adding-servers.md).

## DRS-INST-020: Missing marketplace license permissions
<a name="error-marketplace-permissions"></a>

**Error message:** `Error code: DRS-INST-020 - Missing marketplace license permissions`

**Cause:** The IAM credentials used for installation do not have permission to access AWS Marketplace product codes. This error only occurs when replicating Amazon EC2 instances that use Marketplace AMIs.

**Resolution:**

1. Add the `ec2:DescribeInstances` permission to the IAM user or role.

1. This permission is needed to retrieve Marketplace product codes from the source instance for license compliance.

## DRS-INST-021: Server registered to different Region or account
<a name="error-account-region-mismatch"></a>

**Error message:** `Error code: DRS-INST-021 - Server registered to different Region or account`

**Cause:** The source server's agent configuration file references a previous AWS Elastic Disaster Recovery Region or account.

**Resolution:**

**Important**  
Resolving this requires disconnecting and deleting the existing source server from the AWS Elastic Disaster Recovery console. This removes the server from AWS Elastic Disaster Recovery and terminates its replication resources. Consult your DR administrator before proceeding.

1. Disconnect and delete the source server from the AWS Elastic Disaster Recovery console in the previously configured Region or account.

1. Run the installer again with the correct Region and credentials.

## DRS-INST-901: Account not initialized
<a name="error-uninitialized-account"></a>

**Error message:** `Error code: DRS-INST-901 - Account not initialized`

**Cause:** AWS Elastic Disaster Recovery has not been initialized in the target Region. Initialization creates the required service-linked roles and replication infrastructure.

**Resolution:**

1. Initialize AWS Elastic Disaster Recovery by following [Elastic Disaster Recovery initialization and permissions](getting-started-initializing.md).

1. Run the installer again after initialization completes.

## DRS-INST-902: Failed to validate AWS credentials
<a name="error-invalid-credentials"></a>

**Error message:** `Error code: DRS-INST-902 - Failed to validate AWS credentials`

**Cause:** The AWS Access Key ID or Secret Access Key provided during installation is incorrect, expired, or malformed.

**Resolution:**

1. Verify that the credentials are active in the IAM console.

1. If you are using temporary credentials (STS), check the expiration time.

1. Test the credentials independently:

   ```
   aws sts get-caller-identity --region {{region}}
   ```

1. On Windows, use PowerShell instead of CMD to avoid special character pasting issues with secret keys.

1. Ensure that the Region specified during installation matches the Region where AWS Elastic Disaster Recovery is initialized.

## DRS-INST-903: Connection attempt failed on port 443
<a name="error-connection-timeout"></a>

**Error message:** `Error code: DRS-INST-903 - Connection attempt failed on port 443`

**Cause:** The installer cannot reach the AWS Elastic Disaster Recovery endpoint. The source server cannot open an outbound TCP connection on port 443 to the AWS Elastic Disaster Recovery endpoints. This error is usually caused by one of the following:
+ A missing route from the source server to the AWS Elastic Disaster Recovery endpoints
+ A firewall that blocks outbound connections, either on the source server or on a network appliance
+ An incorrect web proxy configuration on the source server, for example a proxy that does not pass HTTPS traffic

**Resolution:** Verify that your firewall, security group, and web proxy configuration allow outbound traffic on port 443 to the following endpoints:
+ `drs.{{region}}.amazonaws.com`
+ `s3.{{region}}.amazonaws.com`

To test connectivity on Linux, run the following command on the source server:

```bash
$ curl -v https://drs.{{region}}.amazonaws.com
```

To test connectivity on Windows, run the following command on the source server:

```powershell
Test-NetConnection drs.{{region}}.amazonaws.com -Port 443
```

To avoid this error, verify connectivity to these endpoints from the source server before you run the AWS Elastic Disaster Recovery agent installer.

## DRS-INST-904: Missing agent installation policy
<a name="error-missing-installer-policy"></a>

**Error message:** `Error code: DRS-INST-904 - Missing agent installation policy`

**Cause:** The IAM user or role used for installation does not have the required permissions.

**Resolution:**

1. Attach the `AWSElasticDisasterRecoveryAgentInstallationPolicy` managed policy to the IAM user or role.

   Policy ARN: `arn:aws:iam::aws:policy/AWSElasticDisasterRecoveryAgentInstallationPolicy`

1. Verify the policy attachment for an IAM user:

   ```
   aws iam list-attached-user-policies --user-name {{username}}
   ```

1. If you are using an IAM role, verify the policy attachment:

   ```
   aws iam list-attached-role-policies --role-name {{role-name}}
   ```

## DRS-INST-905: Source server already exists
<a name="error-source-server-exists"></a>

**Error message:** `Error code: DRS-INST-905 - Source server already exists`

**Cause:** The source server is already registered with AWS Elastic Disaster Recovery in this Region and account.

**Resolution:**
+ If reinstalling on the same server: run the installer again without providing tags. You cannot update tags during installation. Use the AWS Elastic Disaster Recovery console or API to modify tags.
+ If registering as a new source server: disconnect and delete the existing source server from the AWS Elastic Disaster Recovery console first.

## DRS-INST-906: Volume exceeds size limit
<a name="error-volume-too-large"></a>

**Error message:** `Error code: DRS-INST-906 - Volume exceeds size limit`

**Cause:** A source volume exceeds the AWS Elastic Disaster Recovery size limits.

AWS Elastic Disaster Recovery volume limits:
+ Maximum volume size: 16 TiB per volume
+ Maximum boot volume size: 16 TiB
+ Maximum volumes per source server: 63

**Resolution:**

1. Exclude the oversized volume by using the `--devices` installer parameter (Linux) or replication settings.

1. Alternatively, reduce the volume size on the source server before installing.

## DRS-INST-907: Request signature mismatch
<a name="error-request-signature"></a>

**Error message:** `Error code: DRS-INST-907 - Request signature mismatch`

**Cause:** The installer signed the request with a corrupted AWS Secret Access Key, so the computed signature does not match. This commonly occurs when a command shell interprets special characters in the key and alters it during entry. A significantly skewed system clock can also cause this error.

**Resolution:**

1. Re-enter the Secret Access Key and make sure you paste it exactly. On Windows, use PowerShell instead of CMD, or enclose the key in double quotes.

1. Make sure the system clock is accurate. For example, synchronize with Network Time Protocol (NTP).

1. Verify the credentials with the following command:

   ```
   aws sts get-caller-identity
   ```

   Then run the installer again.

## DRS-INST-908: Root or administrator privileges required
<a name="error-root-privileges"></a>

**Error message:** `Error code: DRS-INST-908 - Root or administrator privileges required`

**Cause:** You ran the installer without the privileges it requires. The installer checks for sufficient privileges before it does any work, so it does not modify the source server.

**Resolution:** On Linux, run the installer with `sudo`:

```bash
$ sudo ./aws-replication-installer-init
```

On Windows, open a Command Prompt or PowerShell window with **Run as administrator** and run the installer from there.

## DRS-INST-911: Secure connection failed while downloading files
<a name="error-download-ssl-failure"></a>

**Error message:** `Error code: DRS-INST-911 - Secure connection failed while downloading files`

**Cause:** The installer could not complete a TLS handshake when it downloaded the agent installation files from Amazon S3. An intercepting proxy or a TLS-inspecting firewall might present a certificate that the installer does not trust. The certificate authority (CA) trust store on the source server might also be missing or outdated.

**Resolution:** Complete the following steps:

1. Allow direct HTTPS egress from the source server to the Amazon S3 endpoints in your target Region, without TLS inspection.

1. If you use a proxy, verify that the operating system trust store on the source server trusts the proxy CA certificate.

1. Verify that the system time on the source server is correct. Clock skew invalidates certificates that are otherwise valid.

## DRS-INST-912: Operating system is not supported
<a name="error-unsupported-os"></a>

**Error message:** `Error code: DRS-INST-912 - Operating system is not supported`

**Cause:** The source operating system is not supported. For `arm64`, this includes Windows on `arm64`. Elastic Disaster Recovery checks the operating system during installation.

**Resolution:** `arm64` source servers must run a 64-bit Linux operating system on an Amazon EC2 instance. Windows on `arm64` is not supported. For `x86_64` source servers, verify that Elastic Disaster Recovery supports the operating system, then run the installer again. For the supported versions, see [AWS DRS supported Linux operating systems](Supported-Operating-Systems-Linux.md) or [Supported Windows operating systems](Supported-Operating-Systems-Windows.md).

## DRS-INST-913: Invalid endpoint
<a name="error-invalid-endpoint"></a>

**Error message:** `Error code: DRS-INST-913 - Invalid endpoint`

**Cause:** The value that you provided for the `--endpoint` parameter, or a malformed `--region` value, is not a well-formed endpoint URL.

**Resolution:** Use one of the following options:
+ Omit the `--endpoint` parameter so that the installer uses the default Regional endpoint.
+ If you must set the `--endpoint` parameter, provide a valid HTTPS URL.
+ Verify that the `--region` value is a valid AWS Region code, for example `us-east-1`.

## DRS-INST-918: Operating system has reached its end of life
<a name="error-end-of-life-os"></a>

**Error message:** `Error code: DRS-INST-918 - Operating system has reached its end of life`

**Cause:** The operating system of the source server has passed the end-of-life date published by its vendor. AWS Elastic Disaster Recovery does not accept new source servers on an operating system that the vendor no longer supports. Unsupported operating systems can no longer receive security or compatibility fixes.

**Resolution:** Upgrade the source server to an operating system version that its vendor still supports. Then run the installer again. Source servers that were already registered before the end-of-life date continue to replicate, and can be recovered while they have an approved exception.

## DRS-INST-923: Agent volume is not an Amazon EBS volume
<a name="error-maz-agent-disk-not-ebs"></a>

**Error message**  
The installer shows the following error: `Error code: DRS-INST-923 - Agent state disk is not an EBS volume`

**Cause**  
You used `--multi-az-enabled-volumes`, but a volume that holds agent files is not an Amazon EBS volume. For example, it is an instance store volume. You cannot use instance store volumes as Multi-AZ volumes. For more information about the volumes that hold agent files, see [Requirements for Amazon EBS Multi-AZ volumes](ebs-multi-az-requirements.md).

**Resolution**  
Make sure that the volumes that hold agent files are Amazon EBS Multi-AZ volumes. Otherwise, install without `--multi-az-enabled-volumes`.

## DRS-INST-924: Multi-AZ requires an Amazon EC2 instance
<a name="error-maz-agent-disk-not-ec2"></a>

**Error message**  
The installer shows the following error: `Error code: DRS-INST-924 - Multi-AZ requires an EC2 instance`

**Cause**  
You used `--multi-az-enabled-volumes` on a machine that is not an Amazon EC2 instance. Multi-AZ is a feature of Amazon EBS volumes that are attached to Amazon EC2 instances.

**Resolution**  
Run the installer again without `--multi-az-enabled-volumes`.

## DRS-INST-925: Installer could not read the agent volume ID
<a name="error-maz-agent-disk-unresolved"></a>

**Error message**  
The installer shows the following error: `Error code: DRS-INST-925 - Agent state disk volume ID could not be read`

**Cause**  
The installer could not read the Amazon EBS volume ID of a volume that holds agent files. This error might be temporary. It also occurs when the installer does not run with root permission on Linux or Administrator permission on Windows. For more information about the volumes that hold agent files, see [Requirements for Amazon EBS Multi-AZ volumes](ebs-multi-az-requirements.md).

**Resolution**  
To resolve this error, complete the following steps:

1. Verify that you run the installer with root permission on Linux or Administrator permission on Windows.

1. Run the installer again. Because this error might be temporary, running the installer again might also resolve it.

## DRS-INST-926: Agent volume layout not supported
<a name="error-maz-agent-disk-mount"></a>

**Error message**  
The installer shows the following error: `Error code: DRS-INST-926 - Agent state volume layout not supported`

**Cause**  
A volume that holds agent files has a layout that the installer cannot match to its Amazon EBS volumes. On Windows, the volume is mounted into a folder and has no drive letter. On Linux, the volume is a multipath device that does not map to a single Amazon EBS volume.

**Resolution**  
On Windows, install the agent on a volume that has a drive letter. On Linux, keep the agent files off multipath devices that do not map to a single Amazon EBS volume.

## DRS-INST-927: Instance is not a Nitro-based instance
<a name="error-maz-agent-disk-not-nitro"></a>

**Error message**  
The installer shows the following error: `Error code: DRS-INST-927 - Agent state disk has no NVMe identity`

**Cause**  
The instance is not a Nitro-based instance. You can use Amazon EBS Multi-AZ volumes only with Nitro-based instances.

**Resolution**  
Run the installer on a Nitro-based instance, or install without `--multi-az-enabled-volumes`.

## DRS-INST-928: Agent volume not replicated
<a name="error-maz-agent-disk-not-reported"></a>

**Error message**  
The installer shows the following error: `Error code: DRS-INST-928 - Agent state disk not reported`

**Cause**  
A volume that holds agent files is not in the list of volumes to replicate. This error occurs when you use `--force-volumes` and `--devices` does not include that volume. For more information about the volumes that hold agent files, see [Requirements for Amazon EBS Multi-AZ volumes](ebs-multi-az-requirements.md).

**Resolution**  
Add the volume to `--devices`, or run the installer without `--force-volumes`.

## DRS-INST-929: Multi-AZ not confirmed by the service
<a name="error-maz-not-confirmed"></a>

**Error message**  
The installer shows the following error: `Error code: DRS-INST-929 - Multi-AZ not confirmed by the service`

**Cause**  
You used `--multi-az-enabled-volumes`, but AWS Elastic Disaster Recovery does not support Amazon EBS Multi-AZ volumes in this AWS Region. AWS Elastic Disaster Recovery registered the source server without Multi-AZ support.

**Resolution**  
Run the installer again without `--multi-az-enabled-volumes`, or contact AWS Support.

## Registration refused because of Amazon EBS Multi-AZ volumes
<a name="error-maz-registration-refused"></a>

**Error message**  
The installer shows the following error: `The source server registration was refused because of this server's EBS Multi-AZ volumes.` The next line of the message names the reason.

**Cause**  
You used `--multi-az-enabled-volumes`, and AWS Elastic Disaster Recovery could not register the source server with Multi-AZ support. The reason in the message names the cause. The following are examples of causes:
+ The root volume is not an Amazon EBS Multi-AZ volume.
+ A volume that holds agent files is not an Amazon EBS Multi-AZ volume.
+ The root volume or a volume that holds agent files is excluded from replication.
+ A volume that holds agent files has a different standby Availability Zone than the root volume.
+ An Amazon EBS Multi-AZ volume has Multi-Attach turned on.
+ You installed the agent with access keys instead of the credentials of the instance profile.

AWS Elastic Disaster Recovery also refuses the registration when it cannot check the volumes.

**Resolution**  
If the message says that the error is usually temporary, run the installer again. Otherwise, fix the cause that the message names, and run the installer again. For more information about the requirements, see [Requirements for Amazon EBS Multi-AZ volumes](ebs-multi-az-requirements.md).

## Could not verify the Amazon EBS Multi-AZ status of the attached volumes
<a name="error-maz-volumes-not-verified"></a>

**Error message**  
The installer shows an error that includes the following message: `Could not verify the EBS Multi-AZ status of the attached volumes. Retry the operation.`

**Cause**  
AWS Elastic Disaster Recovery could not read the volumes of the Amazon EC2 instance when it registered the source server. This can happen even if you do not use Amazon EBS Multi-AZ volumes.

**Resolution**  
Run the installer again.

## AWS Elastic Disaster Recovery could not use its service-linked role
<a name="error-maz-service-linked-role"></a>

**Error message**  
The installer shows an error that includes the following message: `DRS could not use its service-linked role (AWSServiceRoleForElasticDisasterRecovery) to read the instance's volumes. If the role was deleted, initialize DRS in this Region again (InitializeService, or the DRS console) to recreate it, then retry.`

**Cause**  
The `AWSServiceRoleForElasticDisasterRecovery` service-linked role was deleted or cannot be used. AWS Elastic Disaster Recovery uses this role to read the volumes of the Amazon EC2 instance when it registers the source server. This can happen even if you do not use Amazon EBS Multi-AZ volumes.

**Resolution**  
Initialize AWS Elastic Disaster Recovery again in this AWS Region to recreate the role. Then run the installer again.

## Account setup errors
<a name="common-account-setup-errors"></a>

### Agent IAM role missing
<a name="error-agent-role-missing"></a>

**Error:** Installation fails because required service roles do not exist.

**Cause:** The AWS Elastic Disaster Recovery service roles were not created during initialization or were manually deleted. These roles are:
+ `AWSElasticDisasterRecoveryReplicationServerRole`
+ `AWSElasticDisasterRecoveryConversionServerRole`
+ `AWSElasticDisasterRecoveryRecoveryInstanceRole`

**Resolution:**

1. Reinitialize AWS Elastic Disaster Recovery from the console. This recreates the roles.

1. For more information, see [Elastic Disaster Recovery initialization and permissions](getting-started-initializing.md).

### DRS cannot confirm that the arm64 source is an EC2 instance
<a name="error-arm64-requires-ec2"></a>

**Error:** `ARM64 recovery is only supported for verified EC2 instances`

A verified Amazon EC2 instance is one that Elastic Disaster Recovery can confirm is an `arm64` Amazon EC2 instance with the instance ID that the agent reports. When you install the agent on an `arm64` source server, Elastic Disaster Recovery confirms this from the instance's signed Amazon EC2 instance identity document, which the agent reads from the instance metadata service.

**Cause:** The `arm64` source server is not an Amazon EC2 instance, Elastic Disaster Recovery could not read its signed identity document, or the document reports a different instance ID or architecture.

**Resolution:** Install the agent on the `arm64` Amazon EC2 instance itself. AWS Elastic Disaster Recovery does not support `arm64` source servers in on-premises, vCenter, or other cloud environments. Make sure that the instance can reach the Amazon EC2 instance metadata service. For more information, see [AWS DRS supported Linux operating systems](Supported-Operating-Systems-Linux.md).