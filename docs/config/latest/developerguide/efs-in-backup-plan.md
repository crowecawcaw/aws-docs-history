

# efs-in-backup-plan

Checks if Amazon Elastic File System (Amazon EFS) file systems are added in the backup plans of AWS Backup. The rule is NON\_COMPLIANT if EFS file systems are not included in the backup plans. 



**Identifier:** EFS\_IN\_BACKUP\_PLAN

**Resource Types:** AWS::EFS::FileSystem

**Trigger type:** Periodic

**AWS Region:** All supported AWS regions except South America (Chile) Region

**Parameters:**

None  

## AWS CloudFormation template
<a name="w2aac20c16c17b7d727c19"></a>

To create AWS Config managed rules with AWS CloudFormation templates, see [Creating AWS Config Managed Rules With AWS CloudFormation Templates](aws-config-managed-rules-cloudformation-templates.md).