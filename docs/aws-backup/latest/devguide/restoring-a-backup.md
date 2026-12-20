

# Restoring a backup by resource type

For console restore instructions and links to documentation for each AWS Backup-supported resource type, see the links at the bottom of this page. For on-premises and self-managed resources, see the restore pages for each workload that follow.

To restore a backup programmatically, use the [StartRestoreJob](https://docs.aws.amazon.com/aws-backup/latest/APIReference/API_StartRestoreJob.html) API operation.

The configuration values (*restore metadata*) that you need to restore your resource vary depending on the resource that you want to restore. To get the configuration metadata that your backup was created with, you can call [GetRecoveryPointRestoreMetadata](https://docs.aws.amazon.com/aws-backup/latest/APIReference/API_GetRecoveryPointRestoreMetadata.html). Restore metadata examples are also available in the links at the bottom of this page.

For each restore, a restore job is created with a unique job ID—for example, `a1b2c3d4-5678-90ab-cdef-EXAMPLE11111`.

Restoring from cold storage typically takes 4 hours more than restoring from warm storage.

**Note**  
AWS Backup does not provide any service-level agreements (SLAs) for a restore time. Restore times can vary based upon system load and capacity, even for restores containing the same resources.

## Non-destructive restores
<a name="non-destructive-restores"></a>

When you use AWS Backup to restore a backup, it creates a new resource with the backup that you are restoring. This is to help protect your existing resources from being destroyed by your restore activity.

Restores of on-premises and self-managed resources are always non-destructive. AWS Backup skips or renames conflicting items and never overwrites existing data.

**Important**  
The following resource types perform destructive restores that overwrite existing data:  
**Amazon Redshift Serverless** – Namespace restores overwrite all existing data in the target namespace. For more information, see [Amazon Redshift Serverless restore considerations](redshift-serverless-restore.md#redshift-serverless-restore-considerations).
**SAP HANA on Amazon EC2** – Restores overwrite the database at the specified target restore location. For more information, see [Restoring an SAP HANA database on an Amazon EC2 instance](saphana-restore.md).
For all other resource types, AWS Backup creates a new resource during restore.

## Restore testing
<a name="restore-testing-intro"></a>

You can conduct tests on your resources to simulate a restore experience. This helps determine if you meet your organizational Restore Time Objective (RTO) and helps prepare for future restore needs.

For more information, see [Restore testing](restore-testing.md).

## Copying tags during a restore
<a name="tag-on-restore"></a>

**Note**  
Restores of Amazon DynamoDB, Amazon S3, SAP HANA on Amazon EC2 instances, virtual machines, and Amazon Timestream resources currently do not have this feature available.

You can copy tags as you restore a resource if the tags belonged to the protected resource at the time of backup. Tags, which are labels containing a key and value pair, can help you identify and search for resources. When you start a restore job, tags that belonged to the original backed-up resources can be added to the resource being restored.

When you choose to include tags during a restore job, this step can replace the overhead and labor of manually applying tags to resources after a restore job is completed. This is distinct from adding new tags to restored resources.

When you restore a backup in the console flow, your source tags are copied by default. In the console, uncheck the box if you wish to opt out of copying tags to a restored resource

In the API operation `StartRestoreJob`, the parameter `CopySourceTagsToRestoredResource` is set to `false` by default, which will exclude the original source tags from the resource you are restoring. If you wish to *include* tags from the original source, set this to `true`.

### Considerations
<a name="w2aac17c35c19c13"></a>

Keep the following considerations in mind:
+ A resource can have up to 50 tags, including restored resources. For more information about tag limits, see [Tagging your AWS resources](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html).
+ Ensure the correct permissions are present in the role used for restores to copy tags. The default role for restores contains the necessary permissions. A custom role must include additional permissions to tag resources. 
+ The following resources are not currently supported for restore tag inclusion: VMware Cloud™ on AWS, VMware Cloud™ on AWS Outposts, on-premises systems, SAP HANA on Amazon EC2 instances, Timestream, DynamoDB, Advanced DynamoDB, and Amazon S3.
+ For continuous backups, the tags on the original resource as of the most recent backup will be copied to the restored resource.
+ AWS Backup doesn't copy tags for item-level restores.
+ AWS Backup doesn't copy a tag to the restored resource if the tag was added to a backup after the backup job completed but wasn't present on the original resource before the backup. Only backups created after May 22, 2023 are eligible for tag copy on restore.

### Tag interaction with specific resources
<a name="backup-tag-resources"></a>

Tags interact with the following resource types:
+ The following tag behaviors apply to Amazon EC2 instances:
  + Tags applied to restored Amazon EC2 instances are also applied to the attached restored Amazon EBS volumes.
  + Tags applied to the EBS volumes attached to source instances are not copied to the volumes attached to restored instances. If you have IAM policies that allow or deny users access to EBS volumes based on their tags, you must manually reassign the required tags to the restored volumes to ensure your policies remain in effect.
+ When you restore an Amazon EFS resource, it must be copied to a new file system. Restorations to an existing file system cannot have tags copied to it.
+ The following tag behaviors apply to Amazon RDS clusters:
  + If the RDS cluster that was backed up is still active, tags from this cluster will be copied.
  + If the original cluster is no longer active, tags from the snapshot of the cluster will be copied instead.
  + Tags which were present on the resource at the time of the backup will be copied during the restore regardless if the Boolean parameter for `CopySourceTagsToRestoredResource` is set to `true` or `false`. However, if the snapshot does not contain tags, then the preceding Boolean setting will be used.
+ Amazon Redshift clusters, by default, always include tags during a restore job. 

### Copying tags during a restore
<a name="w2aac17c35c19c17"></a>

**To copy tags (console)**

1. Open the AWS Backup console at [https://console.aws.amazon.com/backup](https://console.aws.amazon.com/backup).

1. In the navigation pane, choose **Protected resources**, and select the Amazon S3 resource ID that you want to restore.

1. On the **Resource details** page, you will see a list of recovery points for the selected resource ID. To restore a resource:

   1. In the **Backup** pane, choose the recovery point ID of the resource.

   1. In the upper-right corner of the pane, choose **Restore** (alternatively, you can go to the backup vault, find the recovery point, and then choose **Actions** then choose **Restore**).

1. On the **Restore backup page**, locate the panel named Restore with tags. To include all tags from the original resource, retain the check the box (note in the console this box is checked by default).

1. Choose **Restore backup** after you have selected all your preferred settings and roles.

**To copy tags (API)**
+ Use the API operation `StartRestoreJob`. Ensure the following Boolean parameter is set to `true`:

  ```
  CopySourceTagsToRestoredResource = true
  ```

  If the Boolean parameter `CopySourceTagsToRestoredResource` = `true`, the restore job will copy the tags from the original resources to the restored material. 
**Important**  
The restore job will fail if this parameter is included for an unsupported resource (VMware, AWS Outposts, on-premises systems, SAP HANA on EC2 instances, Timestream, DynamoDB, Advanced DynamoDB, and Amazon S3).

  The following example `StartRestoreJob` request restores an Amazon EC2 instance and copies the source tags from the original resource to the restored instance:

  ```json
  {
      "RecoveryPointArn": "arn:aws:ec2:us-east-1::image/ami-1234567890a1b234",
      "Metadata": {
          "InstanceInitiatedShutdownBehavior": "stop",
          "DisableApiTermination": "false",
          "EbsOptimized": "false",
          "InstanceType": "t1.micro",
          "SubnetId": "subnet-123ab456cd7efgh89",
          "SecurityGroupIds": "[\"sg-0a1bc2d345ef67890\"]",
          "Placement": "{\"GroupName\":null,\"Tenancy\":\"default\"}",
          "HibernationOptions": "{\"Configured\":false}",
          "IamInstanceProfileName": "UseBackedUpValue",
          "aws:backup:request-id": "1a2345b6-cd78-90e1-2345-67f890g1h2ij"
      },
      "IamRoleArn": "arn:aws:iam::111122223333:role/EC2Restore",
      "ResourceType": "EC2",
      "IdempotencyToken": "34ab5678-9012-3c4d-5678-efg9h01f23i4",
      "CopySourceTagsToRestoredResource": true
  }
  ```

### Troubleshooting tag restore issues
<a name="w2aac17c35c19c19"></a>

If you receive an error about insufficient permissions, ensure that you have the necessary permissions in your restore role so you can include tags on your restored resource. The default [AWS managed](security-iam-awsmanpol.md#aws-managed-policies) service role policy for restores, [AWSBackupServiceRolePolicyForRestores](https://console.aws.amazon.com/iam/home#/policies/arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForRestores$jsonEditor), contains the necessary permissions for this task.

If you choose to use a custom role, ensure the following permissions are present:
+ `elasticfilesystem:TagResource`
+ `storagegateway:AddTagsToResource`
+ `rds:AddTagsToResource`
+ `ec2:CreateTags`
+ `cloudformation:TagResource`

For more information, see [API permissions](access-control.md#backup-api-permissions-ref).

## Restore job statuses
<a name="restore-job-statuses"></a>

You can view the status of a restore job on the **Jobs** page of the AWS Backup console. Restore job statuses include **pending**, **running**, **completed**, **aborted**, and **failed**.

**Topics**
+ [Non-destructive restores](#non-destructive-restores)
+ [Restore testing](#restore-testing-intro)
+ [Copying tags during a restore](#tag-on-restore)
+ [Restore job statuses](#restore-job-statuses)
+ [Restoring an Amazon Aurora cluster](restoring-aur.md)
+ [Restoring an Amazon Aurora DSQL cluster](restore-auroradsql.md)
+ [Restoring CloudFormation stacks](restore-application-stacks.md)
+ [Restoring a DocumentDB cluster](restoring-docdb.md)
+ [Restoring an Amazon DynamoDB table](restoring-dynamodb.md)
+ [Restoring an Amazon EBS volume](restoring-ebs.md)
+ [Restoring an Amazon EC2 instance](restoring-ec2.md)
+ [Restoring an Amazon EFS file system](restoring-efs.md)
+ [Restoring an Amazon EKS cluster](restoring-eks.md)
+ [Restoring an FSx file system](restoring-fsx.md)
+ [Restoring a Neptune cluster](restoring-nep.md)
+ [Restoring an Amazon RDS database](restoring-rds.md)
+ [Restoring an Amazon Redshift cluster](redshift-restores.md)
+ [Restoring an Amazon Redshift Serverless namespace](redshift-serverless-restore.md)
+ [Restoring an SAP HANA database on an Amazon EC2 instance](saphana-restore.md)
+ [Restoring Amazon S3 data](restoring-s3.md)
+ [Restoring a Storage Gateway volume](restoring-storage-gateway.md)
+ [Restoring an Amazon Timestream table](timestream-restore.md)
+ [Restoring a virtual machine](restoring-vm.md)
+ [Restoring on-premises and self-managed resources](restoring-onprem.md)