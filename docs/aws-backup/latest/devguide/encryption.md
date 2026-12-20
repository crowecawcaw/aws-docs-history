

# Encryption for backups in AWS Backup

**Note**  
Local vaults support customer managed keys only. They don't support AWS managed keys (`aws/backup`) or AWS owned keys. The AWS KMS key is immutable after the local vault is created. To change the key, create a new local vault.

## Independent encryption
<a name="independent-encryption"></a>

AWS Backup offers independent encryption for [resource types that support full AWS Backup management](backup-feature-availability.md#features-by-resource). Independent encryption means that recovery points (backups) you create through AWS Backup can have an encryption method other than one determined by the source resource's encryption. For example, your backup of an Amazon S3 bucket can have a different encryption method than the source bucket you encrypted with Amazon S3 encryption. This encryption is controlled through the AWS KMS key configuration in the backup vault where your backup is stored.

Backups of resource types that are not fully managed by AWS Backup typically inherit the encryption settings from their source resource. You can configure these encryption settings according to that service's instructions, such as [Amazon EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html) in the *Amazon EBS User Guide*.

Your IAM role must have access to the KMS key being used to back up and restore the object. Otherwise the job is successful but the objects are not backed up or restored. The permissions in IAM policy and KMS key policy must be consistent. For more information, see [Specifying KMS keys in IAM policy statements](https://docs.aws.amazon.com/kms/latest/developerguide/cmks-in-iam-policies.html) in the *AWS Key Management Service Developer Guide*.

The following table lists each supported resource type, how encryption is configured for backups, and whether independent encryption for backups is supported. When AWS Backup independently encrypts a backup, it uses the industry-standard AES-256 encryption algorithm. For more information about encryption in AWS Backup, see [cross-Region](cross-region-backup.md) and [cross-account](create-cross-account-backup.md) backup.


| Resource type | How to configure encryption | Independent AWS Backup encryption | 
| --- | --- | --- | 
| Amazon Simple Storage Service (Amazon S3) | Amazon S3 backups are encrypted using a AWS KMS (AWS Key Management Service) key associated with the backup vault. The AWS KMS key can either be a customer managed key or an AWS managed key associated with the AWS Backup service. AWS Backup encrypts all backups even if the source Amazon S3 buckets are not encrypted. | Supported | 
| VMware virtual machines | VM backups are always encrypted. The AWS KMS encryption key for virtual machine backups is configured in the AWS Backup vault in which the virtual machine backups are stored. | Supported | 
| Amazon DynamoDB after enabling [Advanced DynamoDB backup](advanced-ddb-backup.md) | DynamoDB backups are always encrypted. The AWS KMS encryption key for DynamoDB backups is configured in the AWS Backup vault that the DynamoDB backups are stored in. | Supported | 
| Amazon DynamoDB without enabling [Advanced DynamoDB backup](advanced-ddb-backup.md) | DynamoDB backups are automatically encrypted with the same encryption key that was used to encrypt the source DynamoDB table. Snapshots of unencrypted DynamoDB tables are also unencrypted.<br />In order for AWS Backup to create a backup of an encrypted DynamoDB table, you must add the permissions `kms:Decrypt` and `kms:GenerateDataKey` to the IAM role used for backup. Alternately, you can use the AWS Backup default service role. | Not supported | 
| Amazon Elastic File System (Amazon EFS) | Amazon EFS backups are always encrypted. The AWS KMS encryption key for Amazon EFS backups is configured in the AWS Backup vault that the Amazon EFS backups are stored in. | Supported | 
| Amazon Elastic Block Store (Amazon EBS) | By default, Amazon EBS backups are either encrypted using the key that was used to encrypt the source volume, or they are unencrypted. During restore, you can choose to override the default encryption method by specifying a KMS key. | Not supported | 
| Amazon Elastic Compute Cloud (Amazon EC2) Amazon Machine Images (AMIs) | AMIs are unencrypted. EBS snapshots are encrypted by the default encryption rules for EBS backups (see entry for EBS). EBS snapshots of data and root volumes can be encrypted and attached to an AMI.  | Not supported | 
| Amazon Relational Database Service (Amazon RDS) | Amazon RDS snapshots are automatically encrypted with the same encryption key that was used to encrypt the source Amazon RDS database. Snapshots of unencrypted Amazon RDS databases are also unencrypted. | Not supported | 
| Amazon Aurora | Aurora cluster snapshots are automatically encrypted with the same encryption key that was used to encrypt the source Amazon Aurora cluster. Snapshots of unencrypted Aurora clusters are also unencrypted. | Not supported | 
| AWS Storage Gateway | Storage Gateway snapshots are automatically encrypted with the same encryption key that was used to encrypt the source Storage Gateway volume. Snapshots of unencrypted Storage Gateway volumes are also unencrypted. You don't need to use a customer managed key across all services to enable Storage Gateway. You only need to copy the Storage Gateway backup to a vault that configured a KMS key. This is because Storage Gateway does not have a service-specific AWS KMS managed key. | Not supported | 
| Amazon FSx | Encryption features for Amazon FSx file systems differ based on the underlying file system. To learn more about your particular Amazon FSx file system, see the appropriate [FSx User Guide](https://docs.aws.amazon.com/fsx/). | Not supported | 
| Amazon DocumentDB | Amazon DocumentDB cluster snapshots are automatically encrypted with the same encryption key that was used to encrypt the source Amazon DocumentDB cluster. Snapshots of unencrypted Amazon DocumentDB clusters are also unencrypted. | Not supported | 
| Amazon Neptune | Neptune cluster snapshots are automatically encrypted with the same encryption key that was used to encrypt the source Neptune cluster. Snapshots of unencrypted Neptune clusters are also unencrypted. | Not supported | 
| Amazon Timestream | Timestream table snapshot backups are always encrypted. The AWS KMS encryption key for Timestream backups is configured in the backup vault in which the Timestream backups are stored. | Supported | 
| Amazon Redshift | Amazon Redshift clusters are automatically encrypted with the same encryption key that was used to encrypt the source Amazon Redshift cluster. Snapshots of unencrypted Amazon Redshift clusters are also unencrypted. | Not supported | 
| Amazon Redshift Serverless | Redshift Serverless snapshots are automatically encrypted with the same encryption key that was used to encrypt the source. | Not supported | 
| CloudFormation | CloudFormation backups are always encrypted. The AWS KMS encryption key for CloudFormation backups is configured in the AWS Backup vault in which the CloudFormation backups are stored. | Supported | 
| SAP HANA databases on Amazon EC2 instances | SAP HANA database backups are always encrypted. The AWS KMS encryption key for SAP HANA database backups is configured in the AWS Backup vault in which the database backups are stored. | Supported | 

**Tip**  
[AWS Backup Audit Manager](aws-backup-audit-manager.md) helps you automatically detect unencrypted backups.

## Encryption for copies of a backup to a different account or AWS Region
<a name="copy-encryption"></a>

When you copy your backups across accounts or Regions, AWS Backup automatically encrypts those copies for most resource types, even if the original backup is unencrypted. The key that encrypts the copy depends on whether the resource is fully managed by AWS Backup and on the key that the destination vault uses.

Before you copy a backup from one account to another (cross-account copy job) or copy a backup from one Region to another (cross-Region copy job), note the following conditions, many of which depend on whether the resource type in the backup (recovery point) is [fully managed by AWS Backup or not fully managed](backup-feature-availability.md#features-by-resource):
+ For a resource that is **fully managed by AWS Backup**, a copy to another AWS Region, to another AWS account, or to both is encrypted with the key of the destination vault. The destination vault can use either a [customer managed key (CMK)](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#customer-cmk) or the AWS Backup managed key (`aws/backup`).
+ For a copy of a recovery point of a resource that is **not fully managed** by AWS Backup (for example, an Amazon EC2 or Amazon EBS resource), the key that encrypts the copy depends on whether you copy within the same account or across accounts:
  + For a same-account copy to another AWS Region, if the destination vault uses a CMK, the copy is encrypted with that key. If the destination vault uses the AWS Backup managed key (`aws/backup`), the copy is encrypted with the AWS managed key of the underlying service in the destination AWS Region (for example, `aws/ebs` for Amazon EBS unless the account's default EBS key was changed).
  + For a cross-account copy, the destination vault must use a CMK. If the destination vault uses the AWS Backup managed key (`aws/backup`), the copy job fails with the following error, because AWS managed keys can't be shared across accounts (see the following condition):

    `Access denied. Copy job failed because the destination Backup vault is encrypted with the default Backup service managed key. The contents of this vault cannot be copied. Only the contents of a Backup vault encrypted by an AWS KMS key may be copied.`
+ Cross-account copy with AWS managed keys isn't supported for resources that aren't fully managed by AWS Backup. The [key policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html) of an AWS managed key is immutable, which prevents copying the key across accounts. If your resources are encrypted with AWS managed keys and you want to perform a cross-account copy, you can [change the encryption keys](https://repost.aws/knowledge-center/update-encryption-key-rds) to a customer managed key, which can be used for cross-account copying. Or, you can follow the instructions in [ Protecting encrypted Amazon RDS instances with cross-account and cross-Region backups](https://aws.amazon.com/blogs/storage/protecting-encrypted-amazon-rds-instances-with-cross-account-and-cross-region-backups/) to continue using AWS managed keys. 
+ Copies of unencrypted Amazon Aurora, Amazon DocumentDB, and Amazon Neptune clusters are also unencrypted.

## AWS Backup permissions, grants, and deny statements
<a name="backup-permissions-grants-deny-statements"></a>

To help avoid failed jobs, you can examine the AWS KMS key policy to ensure it has required permissions and does not have any deny statements that prevent successful operations.

Failed jobs can occur due to either one or more `Deny` statements applied to the KMS key or due to a [grant](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html) revoked for the key.

In an AWS managed access policy such as [`AWSBackupFullAccess`](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSBackupFullAccess.html), there are `Allow` actions that permit AWS Backup to interface with AWS KMS to create a grant on a KMS key on a customer's behalf as part backup, copy, and storage operations.

At a minimum, the key policy requires the following permissions:
+ `kms:createGrant`
+ `kms:generateDataKey`
+ `kms:decrypt`

If `Deny` policies are necessary, you need to allowlist the required roles for backup and restore operations.

The following example key policy allowlists the required roles for backup and restore operations. In this example, replace {{111122223333}} with your AWS account ID:

```json
{
    "Version":"2012-10-17",
    "Statement": [
      {
          "Sid": "KmsPermissions",
          "Effect": "Allow",
          "Principal": {
              "AWS": "arn:aws:iam::{{111122223333}}:root"
          },
          "Action": [
              "kms:ListKeys",
              "kms:DescribeKey",
              "kms:GenerateDataKey",
              "kms:Decrypt",
              "kms:ListAliases"
          ],
          "Resource": "*"
      },
      {
          "Sid": "KmsCreateGrantPermissions",
          "Effect": "Allow",
          "Principal": {
              "AWS": "arn:aws:iam::{{111122223333}}:root"
          },
          "Action": [
              "kms:CreateGrant"
          ],
          "Resource": "*",
          "Condition": {
              "ForAnyValue:StringEquals": {
                  "kms:EncryptionContextKeys": "aws:backup:backup-vault"
              },
              "Bool": {
                  "kms:GrantIsForAWSResource": true
              },
              "StringLike": {
                  "kms:ViaService": "backup.*.amazonaws.com"
              }
          }
      }
    ]
}
```

For customer managed keys, ensure these permissions are included in the key policy. You can view and update the key policy using the following steps.

For AWS managed keys (such as `aws/backup` or `aws/ebs`), these permissions are already included in the key policy by AWS and cannot be modified by the customer.

**To view and update a KMS key policy**

1. Ensure required permissions are part of KMS key policy.

   1. Run KMS CLI `get-key-policy` ([`kms:GetKeyPolicy`](https://docs.aws.amazon.com/kms/latest/APIReference/API_GetKeyPolicy.html)) to view the key policy attached to the specified KMS key.

   1. Review the returned permissions.

1. Ensure there are no `Deny` statements that affect operations.

   1. Run (or re-run) CLI `get-key-policy` ([`kms:GetKeyPolicy`](https://docs.aws.amazon.com/kms/latest/APIReference/API_GetKeyPolicy.html)) to view the key policy attached to the specified KMS key.

   1. Review the policy.

   1. Remove relevant `Deny` statements from the KMS key policy.

1. If needed, run [`kms:put-key-policy`](https://docs.aws.amazon.com/kms/latest/APIReference/API_PutKeyPolicy.html) to replace or update key policy with revised permissions and removed `Deny` statements.

Additionally, the key associated with the role initiating a cross-Region copy job must have `"kms:ResourceAliases": "alias/aws/backup"` in the `DescribeKey` permission.