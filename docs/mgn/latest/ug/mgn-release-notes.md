

# Release notes

## December 2026
<a name="release-notes-dec-2026"></a>
+ This release adds support for the following operating systems:
  + Rocky Linux 10.3
  + AlmaLinux 10.3
+ You can now set the AMI for test and cutover instances directly in MGN, either through the MGN launch template to apply it to newly added source servers, or for many source servers at once with the new `mgn:launch:ami-id` column of the inventory file. MGN checks that the AMI exists and is available when you set it and before each launch. For more information, see [Launching from a specific AMI](launch-ami.md).

## November 2026
<a name="release-notes-nov-2026"></a>
+ Added support for Amazon EBS Adaptive Volumes for test and cutover instances. You can select the General Purpose SSD Adaptive (gp3a) and Provisioned IOPS SSD Adaptive (io2a) volume types in the launch template. For more information, see [Launch template](launch-template.md#default-ec2-launch-template).
+ MGN now supports source disks up to 64 TiB, up from 16 TiB. A disk larger than 16 TiB must use a General Purpose SSD (gp3) or Provisioned IOPS SSD (io2) staging disk. For more information, see [Disk size by staging disk type](ebs-storage.md#staging-disk-size) and [Replicating large disks](ebs-storage.md#large-disks).
+ Added support for the following operating systems:
  + Ubuntu 26.04 LTS
+ You can now set default Amazon EBS storage settings, such as volume type, IOPS, and throughput, for each source server. Edit them on the source server's **Launch settings** tab, through the MGN API, or in bulk through the inventory file. For more information, see [Storage settings defaults](storage-settings-defaults.md).
+ You can now use source actions to run your own scripts on the machines in your on-premises environment during the migration. Source actions run scripts that are stored in SSM Parameter Store on Linux and Windows machines through the AWS Transform MGN connector, and you can monitor each execution from the MGN console. For more information, see [Source actions](source-actions.md).
+ You can now migrate source servers to AWS Outposts. You can select a subnet within an Outpost as your staging area and cutover target. For more information, see [Migrating to AWS Outposts](outposts.md).

## October 2026
<a name="release-notes-oct-2026"></a>
+ Added support for the following operating systems:
  + Debian 13
+ Agentless replication is no longer available for new deployments. We recommend using agent-based replication for all migrations. For more information, see [Why we recommend agent-based replication](installing-vcenter-overview-mgn.md#why-agent-based).

## September 2026
<a name="release-notes-sep-2026"></a>
+ Added support for the following operating systems:
  + Debian 12
  + Oracle Linux 7.9
+ Added support for local snapshots in the following Local Zones:
  + Hanoi, Vietnam (ap-southeast-1-han-1a)
  + Athens, Greece (eu-central-1-ath-1a)
  + Istanbul, Türkiye (eu-central-1-ist-1a)

  For more information, see [Replicating to AWS Local Zones](replication-server-settings.md#local-zone-snapshots).
+ You can now configure the following Amazon EBS volume settings: **Volume initialization rate** and **Delete on termination** through the AWS Transform MGN account launch template. You can set the configuration in the template under the **Default EC2 launch template** section. These parameters can now be configured at the account level for new servers, or at the individual server level via their EC2 launch template. For more information, see [Launch template](launch-template.md#default-ec2-launch-template).

## August 2026
<a name="release-notes-aug-2026"></a>
+ Amazon FSx for NetApp ONTAP support as a target storage type is now generally available. You can migrate block storage workloads directly to FSx for ONTAP as part of the same migration wave, without intermediate storage or separate migration tools. For setup instructions, see [FSx for ONTAP configuration](fsx-ontap.md).
+ Added support for the following operating systems:
  + Amazon Linux 2023 with kernel 6.18
  + Oracle Linux 9.6
  + RHEL 10.2
  + Rocky Linux 10.2
  + AlmaLinux 10.2
+ The user-provided ID for a source server is now case insensitive. For more information, see [Edit server](add-server-server-page.md#server-edit-main).
+ Resolved an issue that caused the MS-SQL license conversion post-launch action to fail for SQL Server named instances. For more information, see [Convert MS-SQL license](predefined-post-launch-actions.md#predefined-windows-ms-sql-conversion).
+ The inventory import and export feature now supports additional parameters, including replication settings, launch settings, and post-launch actions settings. This expands the range of server settings you can update in bulk across your inventory. For the full list of supported parameters, see [Inventory Import parameters](import-parameters.md).
+ MGN connector setup has been simplified. The MGN console can now automatically create the required IAM roles for the connector, in an individual account or across all member accounts of your AWS Organization. The **MGNConnectorInstallerRole** is no longer required; its permissions are now included in the **AWSApplicationMigrationConnectorManagementRole**. For more information, see [Set up the MGN Connector](mgn-connector-setup-instructions.md).

## July 2026
<a name="release-notes-jul-2026"></a>

Added support for the following operating systems:
+ RHEL 9.8
+ Rocky Linux 9.8
+ AlmaLinux 9.8

## June 2026
<a name="release-notes-jun-2026"></a>
+ AWS Application Migration Service has been rebranded to AWS Transform MGN. All MGN capabilities remain unchanged. Same APIs, same replication engine, same compliance certifications (FedRAMP High, HIPAA, PCI DSS, ISO, SOC 1/2/3).
+ MGN now supports Amazon FSx for NetApp ONTAP as a target storage type (Public Preview). You can choose between Amazon EBS and FSx for ONTAP based on your workload requirements. For more information, see [FSx for ONTAP configuration](fsx-ontap.md).
+ Added support for the following operating systems:
  + Windows 11
  + Oracle Linux 9.7 and 10.1
  + CentOS Stream 10
+ Added no-rescan upon reboot support for Windows Server 2025, Windows 11, CentOS Stream 9, and CentOS Stream 10. For more information, see [Supported operating systems for no-rescan upon reboot](Replication-Related-FAQ.md#agent-no-rescan).
+ You can now update the user-provided ID for a source server. For more information, see [Edit server](add-server-server-page.md#server-edit-main).
+ You can now delete a source server from the service. For more information, see [Actions menu](add-server-server-page.md#server-actions-main).

## May 2026
<a name="release-notes-may-2026"></a>
+ Updated network requirements to include the Amazon Linux 2023 (AL2023) package repository bucket for staging area subnet connectivity. This applies to both firewall-restricted environments (allowlist the dual-stack Amazon S3 URL) and isolated subnets without internet access (Amazon S3 VPC gateway endpoint policy). For more information, see [Communication between the staging area subnet and S3](preparing-environments.md#Communication-Staging-S3).
+ Added support for CentOS Stream 9 operating system.
+ Added support for additional Amazon EBS storage parameters in the EC2 launch template. You can now configure these parameters for each source server through its EC2 launch template: **Delete on termination**, **Volume initialization rate**, **KMS key**, and **EBS card index**. For more information, see [Full launch template setting review](detailed-considerations.md).

## April 2026
<a name="release-notes-apr-2026"></a>
+ Service launch in these Regions: *Asia Pacific (New Zealand)*, *Asia Pacific (Taipei)*, *Canada West (Calgary)*, and *Mexico (Central)* Regions.

## March 2026
<a name="release-notes-mar-2026"></a>
+ MGN now supports storing EBS snapshots locally within AWS Local Zones that support this feature. For more information, see [Replicating to AWS Local Zones](replication-server-settings.md#local-zone-snapshots).
+ Added support for the following operating systems:
  + RHEL 9.7 and 10.1
  + Rocky Linux 9.7, 10, and 10.1
  + AlmaLinux 9.6, 9.7, 10, and 10.1
  + SUSE Linux Enterprise Server (SLES) 15 service packs 6 and 7

## December 2025
<a name="release-notes-dec-2025"></a>
+ You can now use MGN over Internet Protocol version 6 (IPv6) for both service communication and application migrations.
+ Added support for the following operating systems:
  + Rocky Linux 9–9.6
  + RHEL 10

## October 2025
<a name="release-notes-oct-2025"></a>
+ Added support for RHEL 9.6 operating system.

## September 2025
<a name="release-notes-sept-2025"></a>
+ Specify your operating system licensing approach (BYOL/LI) and tenancy when importing inventory. Learn more in [Inventory Import parameters](import-parameters.md).
+ Added support for Windows Server 2025 operating system.

## August 2025
<a name="release-notes-aug-2025"></a>
+ The post-launch actions *Enable Refactor Spaces* and *App2Container for Replatforming* are no longer supported.

## July 2025
<a name="release-notes-july-2025"></a>
+ You can now reset launch template values during the inventory import process. Learn more in [Editing your configuration](https://docs.aws.amazon.com/mgn/latest/ug/configuration-editing.html).
+ Service launch in these Regions: *Asia Pacific (Thailand)*, and *Asia Pacific (Malaysia)*.

## April 2025
<a name="release-notes-april-2025"></a>
+  MGN is now authorized for Department of Defense Cloud Computing Security Requirements Guide Impact Levels 4 and 5 (DoD CC SRG IL4 and IL5) in the AWS GovCloud (US-East and US-West) Regions. 

## February 2025
<a name="release-notes-february-2025"></a>
+  Enabled tagging of network interfaces during RunInstances. 

  Updated the AWSApplicationMigrationFullAccess policy to support tagging network interface during runInstance. If you’re managing your own policy, you must include a statement allowing `ec2:CreateTags` on `arn:aws:ec2:*:*:network-interface/* ` with a condition of `“ec2:CreateAction”: [“RunInstances”]`. 
+  Added support for RHEL 9.5 operating system. 

## January 2025
<a name="release-notes-january-2025"></a>
+  Enabled tagging of network interfaces during RunInstances. 
+  Changed the definition of the **mgn:region** import parameter, used in the [** Import** feature](https://docs.aws.amazon.com/mgn/latest/ug/import-main.html). Providing a region other than the console region results in an error.

## October 2024
<a name="release-notes-october-2024"></a>
+  Added support for Oracle 9.0-9.4 operating system. 

## September 2024
<a name="release-notes-september-2024"></a>
+  Introduced a new predefined post-launch action: TrendMicro. [Learn more about the TrendMicro action](predefined-post-launch-actions.md#predefined-trend-micro). 

## August 2024
<a name="release-notes-august-2024"></a>
+  Added support for updating AWS credentials for agentless replication. [Learn more about updating vCenter & AWS credentials for agentless replication](updating-vcenter-or-aws-credentials.md). 

## July 2024
<a name="release-notes-july-2024"></a>
+  Introduced a new predefined post-launch action: New Relic. [Learn more about the New Relic action](predefined-post-launch-actions.md#predefined-new-relic).
+ You can use MGN with workloads that require FedRAMP High categorization level in the AWS GovCloud (US-East and US-West) Regions. 

## June 2024
<a name="release-notes-june-2024"></a>
+  Added support for deploying AWS Replication Agent on a secured network in the Europe (Spain), Europe (Zurich), Middle East (UAE), Asia Pacific (Hyderabad), Asia Pacific (Osaka) and Asia Pacific (Melbourne) Regions. [Learn about installing the agent on a secured network](installing-agent-blocked.md). 
+  Added support for encrypting post-launch action parameters. Learn about [post launch action.](post-launch-settings.md#post-launch-settings-editing) 
+  [AWS managed policy updates ](security-iam-awsmanpol.md) - Updated the AWSApplicationMigrationFullAccess policy to support SecureString parameter type in SSM Parameters Store for post-migration framework actions. 
+  Added support for migrating servers with Kernel versions up to 6.8. 
+  Added support for Ubuntu LTS 24.04 operating system. 
+  Introduced a new predefined post-launch action: Dynatrace. [Learn more about Dynatrace action](predefined-post-launch-actions.md#predefined-dynatrace).

## May 2024
<a name="release-notes-may-2024"></a>
+  Added support for deploying AWS Replication Agent on a secured network in the Israel (Tel Aviv) region. [Learn about installing the agent on a secured network](installing-agent-blocked.md). 

## March 2024
<a name="release-notes-march-2024"></a>
+  Added support for migration of Linux servers retaining boot mode UEFI. 
+ Added support for the following operating systems:
  + Rocky Linux 9.0
  + SUSE Linux Enterprise Server 15 service packs 4 and 5
+  Added support for migrating servers with Kernel versions up to 6.5. 

## January 2024
<a name="release-notes-january-2024"></a>
+  Added support for agentless replication on VMware vCenter version 8. [Learn about agentless replication](installing-vcenter-appliance-mgn.md).

## December 2023
<a name="release-notes-december-2023"></a>
+ Added support for the MGN connector to communicate with Windows servers over HTTP and to authenticate with Linux servers using a password. [Learn more about MGN connector actions.](mgn-connector.md) 
+  [AWS managed policy updates](security-iam-awsmanpol.md) – Created a new revision to support MGN in AWS GovCloud and added Statement ID (SID) to a managed policy statement: AWSApplicationMigrationServiceEc2InstancePolicy. 
+  Added support for deploying AWS Replication Agent on a secured network in the Asia Pacific (Jakarta) Region. [Learn about installing the agent on a secured network](installing-agent-blocked.md). 

## November 2023
<a name="release-notes-november-2023"></a>
+  Introduced a new predefined post-launch action: App2Container for Replatforming. 

## September 2023
<a name="release-notes-september-2023"></a>
+ Introduced **MGN connector**, a feature that helps automate the agent installation on source servers. For more information, see [MGN Connectors](mgn-connector.md). 
+ Display tags as columns in the source servers, applications and waves table in the console.
+ Added support for Amazon Linux 2023 operating system.
+ Added support for kernel versions up to 6.1.
+ Added support for using agentless replication with a proxy server. For more information see [ agentless replication installation instructions](https://docs.aws.amazon.com/mgn/latest/ug/agentless-mgn.html#installing-vcenter-appliance-mgn). 

## August 2023
<a name="release-notes-august-2023"></a>
+ Introduced 3 new predefined post-launch actions:
  +  [Verify tags](predefined-post-launch-actions.md#predefined-verify-tags) 
  +  [Auto Scaling group setting](predefined-post-launch-actions.md#predefined-autoscaling-group-setting) 
  + Enable Refactor Spaces 

   [Learn more about predefined post-launch actions. ](predefined-post-launch-actions.md) 
+ Service launch in the Israel (Tel Aviv) region.

## July 2023
<a name="release-notes-july-2023"></a>
+ You can use MGN with workloads that require FedRAMP Moderate categorization level in the US East and US West Regions.

## June 2023
<a name="release-notes-june-2023"></a>
+ Service launch in the following Regions: Europe (Zurich), Europe (Spain), Asia Pacific (Hyderabad), Asia Pacific (Melbourne). 
+ Introduced Import and export from local disk. You can now import and export your source servers, applications, and waves from and to a CSV file on your local disk. [Learn more about the import and export feature. ](import-export.md) 
+ Introduced 4 new predefined post-launch actions:
  +  [Configure Time Sync](predefined-post-launch-actions.md#predefined-time-sync) 
  +  [Validate disk space](predefined-post-launch-actions.md#predefined-validate-disk-space) 
  +  [Verify HTTP/HTTPS response](predefined-post-launch-actions.md#predefined-verify-http-https-response) 
  +  [Enable Amazon Inspector](predefined-post-launch-actions.md#predefined-inspector) 

   [Learn more about predefined post-launch actions. ](predefined-post-launch-actions.md) 
+ Introduced global view, that allows you to manage migrations across multiple accounts using an integration with AWS Organizations. This feature provides visibility and the ability to perform actions on source servers, apps, and waves in different AWS accounts from a single console. [Learn more about global view.](global-view.md) 
+ Add new actions to the source server data replication process. You can now stop and start, pause and resume data replication, from the console. You can also install the AWS Replication Agent without immediately starting the data replication. [Learn more about data replication actions.](server-replication-main.md) 
+  [AWS managed policy updates](security-iam-awsmanpol.md) – Updated the AWSApplicationMigrationServiceRolePolicy policy to support the global view feature. 

## May 2023
<a name="release-notes-may-2023"></a>
+ Service launch in the following Regions: AWS GovCloud (US-East) and AWS GovCloud (US-West).

## April 2023
<a name="release-notes-april-2023"></a>
+  [AWS managed policy updates ](security-iam-awsmanpol.md) – Updated the AWSApplicationMigrationFullAccess policy to further support automation SSM documents. 

## March 2023
<a name="release-notes-March-2023"></a>
+ Introduced **Import and export**, a new feature that allows you to import and export your source servers, applications, and waves from and to a CSV file. [Learn more about the import and export feature.](import-export.md) 
+ Added support for the following operating systems:
  + CentOS 5.5–5.11
  + RHEL 5.5–5.11
+ Added support for migration of servers using the Oracle ASM Filter Driver.
+ Introduced 8 new predefined post-launch actions:
  +  [Conduct EC2 connectivity checks ](predefined-post-launch-actions.md#predefined-ec2-connectivity-check) 
  +  [Validate volume integrity ](predefined-post-launch-actions.md#predefined-volume-integrity-validation) 
  +  [Verify process status](predefined-post-launch-actions.md#predefined-process-status-validation) 
  +  [Convert MS-SQL license ](predefined-post-launch-actions.md#predefined-windows-ms-sql-conversion) 
  +  [Install a CloudWatch Agent ](predefined-post-launch-actions.md#predefined-cloudwatch-agent-installation) 
  +  [Upgrade Windows](predefined-post-launch-actions.md#predefined-windows-upgrade) 
  +  [Create AMI from instance ](predefined-post-launch-actions.md#predefined-create-ami-from-instance) 
  +  [Join Directory Service domain](predefined-post-launch-actions.md#predefined-joined-domain) 

   [Learn more about predefined post-launch actions. ](predefined-post-launch-actions.md) 
+ Introduced major UI enhancements to the post-launch action feature. [Learn more about the new post-launch actions layout. ](predefined-post-launch-actions.md) 
+ Enhanced the source server page dashboard, adding migration metrics view of the displayed servers. 
+ Service launch in the following Regions: Middle East (UAE).
+  [AWS managed policy updates ](security-iam-awsmanpol.md) – Updated the AWSApplicationMigrationFullAccess policy, the AWSApplicationMigrationSSMAccess policy, and the AWSApplicationMigrationReadOnlyAccess policy. 

## January 2023
<a name="release-notes-January-2023"></a>
+  [AWS managed policy updates](security-iam-awsmanpol.md) – Updated the AWSApplicationMigrationEC2Access policy. 

## November 2022
<a name="release-notes-november-2022"></a>
+ Introduced support for Application management. [Learn more about Applications](applications.md). 
+ Introduced support for Wave management. [Learn more about Waves](waves.md). 
+ Added support for additional launch template options. For more information, see [Launch template](launch-template.md). 
+ Added support for post-launch custom actions. For more information, see [Create a custom post-launch action](post-launch-settings.md#post-launch-settings-custom-actions-add). 
+ Added support for no rescan upon reboot for specific operating systems. [Learn more about the no-rescan feature](Replication-Related-FAQ.md#agent-no-rescan). 
+ The service onboarding process has been simplified. All initial templates: replication template, launch template, and post-launch template are initialized with defaults. The templates can be modified from the Settings page. [Learn more](settings.md). 
+ Added support for SUSE 11 operating system.
+  [AWS managed policy updates](security-iam-awsmanpol.md) – added one new policy and updated two existing policies. For details see [ AWS MGN updates for AWS managed policies ](https://docs.aws.amazon.com/mgn/latest/ug/security-iam-awsmanpol.html#security-iam-awsmanpol-updates). 

## August 2022
<a name="release-notes-august-2022"></a>
+  Added support for migration using [ AWS Local Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-local-zones). 
+ Service launch in the following region: Asia Pacific (Jakarta).
+ Added additional instance families to the right-sizing mechanism. For more information, see [Instance type right-sizing](right-sizing.md). 

## July 2022
<a name="release-notes-july-2022"></a>
+ Added support for automatically tagging migrated resources with the required MAP program tags. [Learn more about automatic tagging](launch-template.md). 

## June 2022
<a name="release-notes-june-2022"></a>
+ Added support for updating vCenter credentials for agentless replication. [Learn more about updating vCenter credentials for agentless replication](agentless-mgn.md). 
+ Support for agent installation using temporary credentials. [Learn more about agent installation using temporary credentials](credentials.md#credentials-agent-temporary). 

## May 2022
<a name="release-notes-may-2022"></a>
+ Added support for post-launch settings. Post-launch settings allow you to control and automate actions performed after the server has been launched in AWS. [Learn more about post-launch settings](post-launch-settings.md). 
+ Added support for Linux SUSE SLES 12 service packs 1 and 2 operating system.

## February 2022
<a name="release-notes-february-2022"></a>
+ Added support for the following operating systems:
  + Microsoft Windows Server 2003
  + Microsoft Windows Server 2008
  + Microsoft Windows Server 2022
  + Microsoft Windows 10
+ Added support for gp3 and io2 EBS volume types for replication servers.
+ Added support for UEFI boot for Windows.

## January 2022
<a name="release-notes-january-2022"></a>
+ Added support for Kernel 5.15.

## December 2021
<a name="release-notes-december-2021"></a>
+ Added support for Kernels 5.8-5.14.

## November 2021
<a name="release-notes-november-2021"></a>
+ Service launch in the following Regions: Europe (Paris), Europe (Milan), Middle East (Bahrain), and Africa (Cape Town). 
+ MGN now supports an additional replication method that does not require agent installation on each source server. This option is available for source servers running on VMware vCenter versions 6.7 and 7.0. [Learn more about agentless replication](agentless-mgn.md). 

## October 2021
<a name="release-notes-october-2021"></a>
+ Service launch in the following Regions: Asia Pacific (Mumbai), Asia Pacific (Seoul), Asia Pacific (Hong Kong), Europe (London). 

## July 2021
<a name="release-notes-july-2021"></a>
+ Service launch in the following Regions: US West (N. California), South America (São Paulo), Canada (Central), Asia Pacific (Osaka). 

## April 2021
<a name="release-notes-april-2021"></a>
+ Service initial launch in: US East (N. Virginia), US East (Ohio), US West (Oregon), Europe (Ireland), Europe (Frankfurt), Europe (Stockholm), Asia Pacific (Sydney), Asia Pacific (Singapore). 