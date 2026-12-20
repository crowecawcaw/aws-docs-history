

# How AWS Backup works with supported AWS services

Some AWS Backup-supported AWS services offer their own, stand-alone backup features. Those features are available to you independent of whether you use AWS Backup. However, the backups other AWS services create are not available for central governance through AWS Backup.

To configure AWS Backup to centrally manage data protection for all your supported services, you must opt in to managing that service with AWS Backup, create an on-demand backup or schedule backups using a backup plan, and store your backups in backup vaults.

See [Assigning resources](assigning-resources.md) for information on choosing which services (resource types) you want to back up.

**Topics**
+ [Working with on-premises and self-managed resources](#working-with-onprem)
+ [Working with Amazon S3 data](#working-with-s3)
+ [Working with VMware virtual machines (Backup Gateway)](#working-with-vms)
+ [Working with Amazon DynamoDB](#working-with-ddb)
+ [Working with Amazon FSx file systems](#working-with-fsx)
+ [Working with Amazon EC2](#working-with-ec2)
+ [Working with Amazon EFS](#working-with-efs)
+ [Working with Amazon EBS](#working-with-ebs)
+ [Working with Amazon RDS and Aurora](#working-with-rds)
+ [Working with Aurora DSQL](#working-with-aurora-dsql)
+ [Working with AWS BackInt](#working-with-backint)
+ [Working with AWS Storage Gateway](#working-with-storage-gateway)
+ [Working with Amazon DocumentDB](#working-with-docdb)
+ [Working with Amazon Neptune](#working-with-nep)
+ [Working with Amazon Redshift and Amazon Redshift Serverless](#working-with-redshift)
+ [Working with Amazon Timestream](#working-with-timestream)
+ [Working with AWS Organizations](#working-with-orgs)
+ [Working with CloudFormation](#working-with-cloudformation)
+ [Working with AWS BackInt, AWS Systems Manager for SAP, and SAP HANA](#working-with-saphana-and-backint-and-ssm)
+ [Working with Amazon EKS](#working-with-eks)
+ [Working with Amazon GuardDuty](#working-with-guardduty)
+ [How AWS services back up their own resources](#services-backup)

## Working with on-premises and self-managed resources
<a name="working-with-onprem"></a>

AWS Backup helps protect VMware virtual machines, network-attached storage (NAS) file shares, SQL Server and Oracle databases, and Linux and Windows server resources that run in your data center or that you manage yourself on Amazon EC2. You help protect them through a backup appliance. To learn more, see [Using AWS Backup for on-premises and self-managed resources](backup-onprem.md).

## Working with Amazon S3 data
<a name="working-with-s3"></a>

AWS Backup offers fully managed backup and restore for Amazon S3 backups. To learn more, see [Amazon S3 backups](s3-backups.md).

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Amazon S3 data using AWS Backup: [Restoring Amazon S3 data](restoring-s3.md)

For detailed information about Amazon S3 data, see the [Amazon S3 documentation](https://docs.aws.amazon.com/s3/).

## Working with VMware virtual machines (Backup Gateway)
<a name="working-with-vms"></a>

AWS Backup supports centralized and automated data protection for on-premises VMware virtual machines (VMs) along with VMs in the VMware Cloud™ (VMC) on AWS. You can back up from your on premises and VMC virtual machines to AWS Backup. Then, you can restore from AWS Backup to either on premises or VMC.

Backup gateway is downloadable AWS Backup software that you deploy to your VMware infrastructure to connect your VMware VMs to AWS Backup. The gateway connects to your VM management server to discover your VMs, encrypt data, and efficiently transfer data to AWS Backup. The following diagram illustrates how Backup gateway connects to your VMs:

![A backup gateway is an OVF template that connects your VMware environment to AWS Backup.](https://docs.aws.amazon.com/aws-backup/latest/devguide/images/Horizon.png)


Use the following resources to back up and restore VMware virtual machines:
+ How to back up resources: [Virtual machine backups](vm-backups.md)
+ How to restore VM resources: [Restoring a virtual machine](restoring-vm.md)

## Working with Amazon DynamoDB
<a name="working-with-ddb"></a>

AWS Backup supports backing up and restoring Amazon DynamoDB (DynamoDB) tables. DynamoDB is a fully managed NoSQL database service that provides fast and predictable performance with seamless scalability.

Since its launch, AWS Backup has always supported DynamoDB. Starting November 2021, AWS Backup also introduced advanced features for DynamoDB backups. Those advanced features include copying your backups across AWS Regions and accounts, tiering backups to cold storage, and using tags for permissions and cost management.

New AWS Backup customers onboarding after November 2021 will have advanced DynamoDB backup features enabled by default.

If you are an existing AWS Backup customer, consider enabling advanced features for DynamoDB to also receive incremental backups. Advanced features are a prerequisite for incremental backups. With the incremental launch, enabling advanced features also automatically enables DynamoDB incremental backups.

However, if you are an existing customer with advanced features already enabled, incremental is not turned on by default. If you have already enabled advanced features but are still using full backups, you can opt in to incremental backups.

To opt in, enable the **Incremental Backup** setting under **Advanced Features for DynamoDB** in AWS Backup settings. Before you opt in, review the pricing for DynamoDB incremental backups on the [AWS Backup pricing page](https://aws.amazon.com/backup/pricing/). If you prefer, you can always revert to full backups by turning off the same **Incremental Backup** setting, although you keep advanced features enabled. For instructions on enabling incremental backups, see [Enabling Amazon DynamoDB incremental backups using the console](incremental-ddb-backups.md#incremental-ddb-backups-enable-console).

You can save on backup storage by tiering backups to cold storage, and you can optimize your costs by using cost allocation tags.

For a full list of advanced features and how to enable them, see [Advanced DynamoDB backup](advanced-ddb-backup.md).

With incremental backups, you can capture only the data that changed since your last backup instead of taking a full snapshot each time. You can keep frequent backup schedules—recovery point objectives (RPOs) as low as 1 hour—although you reduce backup storage. AWS Backup supports incremental backups for RPOs up to 1 week. Incremental backups build on advanced features, so you enable them with the **Incremental Backup** setting after advanced features are turned on. For new AWS Backup customers, incremental backups for DynamoDB are turned on by default. Existing customers opt in. To learn how incremental backups work and how to enable them, see [Amazon DynamoDB incremental backups](incremental-ddb-backups.md).

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore DynamoDB resources: [Restoring an Amazon DynamoDB table](restoring-dynamodb.md)

For detailed information about DynamoDB, see [What is Amazon DynamoDB?](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) in the *Amazon DynamoDB Developer Guide*.

## Working with Amazon FSx file systems
<a name="working-with-fsx"></a>

AWS Backup supports backing up and restoring Amazon FSx file systems. Amazon FSx provides fully managed third-party file systems with the native compatibility and feature sets for workloads. AWS Backup uses the built-in backup functionality of Amazon FSx. So backups taken from the AWS Backup console have the same level of file system consistency and performance, and the same restore options as backups that are taken through the Amazon FSx console.

If you use AWS Backup to manage these backups, you gain additional functionality, such as unlimited retention options, and the ability to create scheduled backups as frequently as every hour. In addition, AWS Backup retains your backups even after the source file system is deleted. This helps protect against accidental or malicious deletion.

Use AWS Backup to help protect Amazon FSx file systems if you want to configure backup policies and monitor backup tasks from a central backup console that also extends support for other AWS services.

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Amazon FSx resources: [Restoring an FSx file system](restoring-fsx.md)

For detailed information about Amazon FSx file systems, see the [Amazon FSx documentation](https://docs.aws.amazon.com/fsx/).

## Working with Amazon EC2
<a name="working-with-ec2"></a>

AWS Backup supports Amazon EC2 instances. For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Amazon EC2 resources: [Restoring an Amazon EC2 instance](restoring-ec2.md)

You can schedule or perform on-demand backup jobs that include entire EC2 instances, including its Amazon EBS volumes. Therefore, you can restore an entire Amazon EC2 instance from a single recovery point, including the root volume, data volumes, and some instance configuration settings, such as the instance type and key pair.

You can also back up and restore your Volume Shadow Copy Service (VSS)-enabled Microsoft Windows applications. You can schedule application-consistent backups, define lifecycle policies, and perform consistent restores as part of an on-demand backup or a scheduled backup plan. For more information, see [Create Windows VSS backups](windows-backups.md).

AWS Backup does not reboot your EC2 instances at any time.

### Images and snapshots
<a name="ec2-images-and-snapshots"></a>

When backing up an Amazon EC2 instance, AWS Backup takes a snapshot of the root Amazon EBS storage volume, the launch configurations, and all associated EBS volumes. AWS Backup stores certain configuration parameters of the EC2 instance, including instance type, security groups, Amazon VPC, monitoring configuration, and tags. The backup data is stored as an Amazon EBS volume-backed Amazon Machine Image (AMI).

If the instance was launched from an AMI from AWS Marketplace, the instance has a product code. An AMI created from the instance also has a product code. With Amazon EC2, you can't copy an AMI with a product code to another account. Therefore, AWS Backup also has this restriction.

If you delete an Amazon Machine Image (AMI) or Amazon EBS snapshot that is managed by AWS Backup using AWS Backup and you have the Amazon EC2 recycle bin configured, the image or snapshot might incur charges according to the Amazon EC2 recycle bin policy. Snapshots and images in the Amazon EC2 recycle bin are no longer managed by AWS Backup and will not be managed by AWS Backup policies if you restore them from the recycle bin.

**Note**  
AWS Backup periodically identifies orphaned AMIs—AMIs created by AWS Backup that are no longer associated with a recovery point—and places them as expired recovery points in the account's Default vault. You can then delete these expired recovery points, which also deletes the associated AMI and snapshots. If the Default vault does not exist in the Region, create one so that orphaned AMIs can be placed there as expired recovery points. You must then delete these recovery points manually.

AWS Backup does not delete AWS Backup managed Amazon EBS snapshots or snapshots associated with a AWS Backup managed Amazon EC2 AMI that have Amazon EBS Snapshot Lock applied as part of the recovery point lifecycle. This applies when the snapshot lock duration exceeds the backup lifecycle. Instead, these recovery points will have the status of `EXPIRED`. These recovery points can be [deleted manually](deleting-backups.md#deleting-backups-manually) if you choose to first remove the Amazon EBS snapshot lock.

AWS Backup can encrypt EBS snapshots associated with an Amazon EC2 backup. This is similar to how it encrypts EBS snapshots. AWS Backup uses the same encryption applied on the underlying EBS volumes when creating a snapshot of the Amazon EC2 AMI, and the configuration parameters of the original instance are persisted in the restore metadata.

A snapshot derives its encryption from the volume, and AWS Backup applies the same encryption to the corresponding snapshots. EBS snapshots of a copied AMI are always encrypted. If you specify a KMS key during the copy, the specified key is applied. If you don't specify a KMS key, a default KMS key is applied.

For more information, see [Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Instances.html) in the *Amazon EC2 User Guide* and [Amazon EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html) in the *Amazon EBS User Guide*.

## Working with Amazon EFS
<a name="working-with-efs"></a>

AWS Backup supports Amazon Elastic File System (Amazon EFS).

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Amazon EFS resources: [Restoring an Amazon EFS file system](restoring-efs.md)

The Amazon EFS automatic backup vault `aws/efs/automatic-backup-vault` is reserved for those automatic backups only.

This vault should not be used to create cross-account copies or as a destination for backups created by other non-automated backup plans. If you use it as a destination for other backup plans, you receive an `insufficient privileges` error.

For detailed information about Amazon EFS file systems, see [What is Amazon Elastic File System?](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html) in the *Amazon Elastic File System User Guide*.

## Working with Amazon EBS
<a name="working-with-ebs"></a>

AWS Backup supports Amazon Elastic Block Store (Amazon EBS) volumes.

AWS Backup managed Amazon EBS snapshots and snapshots associated with a AWS Backup managed Amazon EC2 AMI which have Amazon EBS Snapshot Lock applied may not be deleted as part of the recovery point lifecycle if the snapshot lock duration exceeds the backup lifecycle. Instead, these recovery points will have the status of `EXPIRED`. These recovery points can be [deleted manually](deleting-backups.md#deleting-backups-manually) if you choose to first remove the Amazon EBS snapshot lock.

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Amazon EBS volumes: [Restoring an Amazon EBS volume](restoring-ebs.md)

You can also learn more using the following tutorial: [Amazon EBS Backup and Restore Using AWS Backup](https://aws.amazon.com/getting-started/hands-on/amazon-ebs-backup-and-restore-using-aws-backup/).

For more information, see [Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) in the *Amazon EBS User Guide*.

## Working with Amazon RDS and Aurora
<a name="working-with-rds"></a>

AWS Backup supports Amazon RDS database engines and Aurora clusters.

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ [Amazon Relational Database Service backups](rds-backup.md)
+ How to restore Amazon RDS resources: [Restoring an Amazon RDS database](restoring-rds.md)
+ How to restore Aurora clusters: [Restoring an Amazon Aurora cluster](restoring-aur.md)

You can also learn by trying the following how-to guide: [Amazon RDS Backup and Restore Using AWS Backup](https://aws.amazon.com/getting-started/hands-on/amazon-rds-backup-restore-using-aws-backup/).

For more information about Amazon RDS, see [What is Amazon Relational Database Service?](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) in the *Amazon RDS User Guide*.

For detailed information about Aurora, see [What is Amazon Aurora?](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html) in the *Amazon Aurora User Guide*.

If you initiate a backup job from the Amazon RDS console, this can conflict with an Aurora clusters backup job, causing the error `Backup job expired before completion`. If this occurs, configure a longer backup window in AWS Backup.

AWS does not charge for Aurora snapshots stored inside a backup vault as long as Aurora has automated backups enabled and the retention period for Aurora automated backups is more than the retention period of Aurora snapshots. Any snapshots within the backup vault will be charged if the snapshots' database is deleted (deletions may occur accidentally or during blue/green deployment).

Large snapshots and frequent backups from a deleted database could result in significant storage charges. Visit the [AWS Backup calculator](https://calculator.aws/#/addService/Backup) to estimate potential AWS Backup charges.

## Working with Aurora DSQL
<a name="working-with-aurora-dsql"></a>

AWS Backup supports Aurora DSQL clusters for centralized backup and restore operations. Aurora DSQL is a serverless, distributed SQL database that provides ACID transactions with strong consistency and snapshot isolation across multiple AWS Regions.

Aurora DSQL supports both single-Region and multi-Region cluster configurations. Multi-Region clusters include linked cluster Regions that handle read and write operations, and witness Regions that participate in consensus without serving client traffic.

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Aurora DSQL clusters: [Restoring an Amazon Aurora DSQL cluster](restore-auroradsql.md)

For detailed information about Aurora DSQL, see [What is Aurora DSQL?](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/what-is-aurora-dsql.html) in the *Aurora DSQL User Guide*.

When backing up multi-Region Aurora DSQL clusters, AWS Backup coordinates backup operations across all linked cluster Regions while leveraging witness Regions for transaction consistency. This ensures that your backup captures a consistent state across the entire distributed database system.

## Working with AWS BackInt
<a name="working-with-backint"></a>

AWS Backup works with AWS Backint to support SAP HANA database backup and restore on Amazon EC2 instances.

For more information, see the following:
+ Instructions to backup and restore SAP HANA resources: [SAP HANA Amazon EC2 Instances backup and restore](backup-saphana.md)
+ Set up AWS Backint Agent: [AWS Backint Agent for SAP HANA](https://docs.aws.amazon.com/sap/latest/sap-hana/aws-backint-agent-sap-hana.html)

## Working with AWS Storage Gateway
<a name="working-with-storage-gateway"></a>

AWS Backup supports Storage Gateway Volume Gateway. You can also restore Amazon EBS snapshots as Storage Gateway volumes.

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Storage Gateway resources: [Restoring a Storage Gateway volume](restoring-storage-gateway.md).

## Working with Amazon DocumentDB
<a name="working-with-docdb"></a>

AWS Backup supports Amazon DocumentDB clusters.

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Amazon DocumentDB resources: [Restoring a DocumentDB cluster](restoring-docdb.md).

## Working with Amazon Neptune
<a name="working-with-nep"></a>

AWS Backup supports Amazon Neptune clusters.

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to restore Amazon Neptune clusters: [Restoring a Neptune cluster](restoring-nep.md).

## Working with Amazon Redshift and Amazon Redshift Serverless
<a name="working-with-redshift"></a>

AWS Backup supports Amazon Redshift provisioned clusters and Redshift Serverless namespaces.

For more information, see the following:
+ How to [ back up Amazon Redshift](redshift-backups.md) provisioned clusters.
+ How to [ back up Redshift Serverless](redshift-backups.md) data warehouses.
+ How to [restore Amazon Redshift](redshift-restores.md).
+ How to [restore Redshift Serverless](https://docs.aws.amazon.com/aws-backup/latest/devguide/redshift-serverless-restores.html).

## Working with Amazon Timestream
<a name="working-with-timestream"></a>

AWS Backup supports Amazon Timestream tables.

For more information, see the following:
+ How to [ backup Timestream](timestream-backup.md) tables.
+ How to [ restore Timestream](timestream-restore.md) tables.

## Working with AWS Organizations
<a name="working-with-orgs"></a>

AWS Backup works with AWS Organizations to simplify cross-account monitoring and management

For more information, see the following:
+ [ Create a management account in Organizations](manage-cross-account.md#create-organization).
+ Turn on [ cross-account management](manage-cross-account.md#enable-cross-account).
+ Designate [ delegated administrator accounts and delegate policies](manage-cross-account.md#backup-delegatedadmin).

## Working with CloudFormation
<a name="working-with-cloudformation"></a>

AWS Backup supports CloudFormation templates and application stacks.

For more information, see the following:
+  [CloudFormation stack backups](applicationstackbackups.md)

## Working with AWS BackInt, AWS Systems Manager for SAP, and SAP HANA
<a name="working-with-saphana-and-backint-and-ssm"></a>

AWS Backup works with AWS BackInt and with SSM for SAP to support SAP HANA backup and restore functions.

For more information, see the following:
+ [SAP HANA databases on Amazon EC2 instances backup](backup-saphana.md)
+ [ Get started with AWS Systems Manager for SAP](https://docs.aws.amazon.com/ssm-sap/latest/userguide/get-started.html)
+ [AWS Backint Agent for SAP HANA](https://docs.aws.amazon.com/sap/latest/sap-hana/aws-backint-agent-sap-hana.html)

## Working with Amazon EKS
<a name="working-with-eks"></a>

AWS Backup supports backups of Amazon EKS clusters, including Kubernetes cluster state and persistent storage attached to the EKS cluster via a persistent volume claim (EBS volumes, EFS file systems, and Amazon S3 buckets).

An Amazon EKS backup will create a composite recovery point, where a child recovery point will be for each resource backed up.

For more information, see the following:
+ How to back up resources: [Getting started with AWS Backup](getting-started.md)
+ How to back up Amazon EKS clusters: [Amazon EKS backups](eks-backups.md)
+ How to restore Amazon EKS clusters: [Restoring an Amazon EKS cluster](restoring-eks.md)

For detailed information about Amazon EKS, see [What is Amazon EKS?](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) in the *Amazon EKS User Guide*.

## Working with Amazon GuardDuty
<a name="working-with-guardduty"></a>

AWS Backup integrates with Amazon GuardDuty to provide automated malware scanning of your recovery points. This integration helps you detect potential malware in your EC2, EBS, and Amazon S3 backups.

AWS Backup provides the following types of malware scanning:
+ **Automated scanning** – Configure backup plans to automatically scan recovery points as they are created
+ **On-demand scanning** – Manually initiate scans of specific recovery points using the StartScanJob API
+ **Incremental scanning** – Scan only changed data since the last scan to reduce costs
+ **Scan results** – View scan status and results in the AWS Backup console and APIs

To enable malware scanning, you must configure IAM roles that allow GuardDuty to read your recovery points and AWS Backup to initiate scans. For more information, see [Managed policies for AWS Backup](security-iam-awsmanpol.md).

## How AWS services back up their own resources
<a name="services-backup"></a>

You might refer to the technical documentation for a specific AWS service's backup and restore process, particularly when, during a restore, you need to configure a new instance of that AWS service. The following is a list of documentation:
+ [Amazon EC2 Related Services](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html#related-services)
+ [Using AWS Backup with Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/awsbackup.html)
+ [Backup and restore for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Backup-and-Restore.html)
+ [Amazon EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
+ [Backing Up and Restoring Amazon RDS DB Instances](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html)

  For more information, see the following:
  + [Overview of Backing Up and Restoring an Aurora DB Cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html)
+ [Using AWS Backup with FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/using-backups.html)
+ [Using AWS Backup with FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-backups-fsx.html)
+ [Backing up your volumes](https://docs.aws.amazon.com/storagegateway/latest/vgw/backing-up-volumes.html)
+ [Backing Up and Restoring in Amazon DocumentDB](https://docs.aws.amazon.com/documentdb/latest/developerguide/backup_restore.html)
+ [ Backing Up and Restoring an Amazon Neptune Cluster](https://docs.aws.amazon.com/neptune/latest/userguide/backup-restore.html)