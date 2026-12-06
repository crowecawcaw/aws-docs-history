

# AWS managed policies for Amazon S3 Files

An AWS managed policy is a standalone policy that is created and administered by AWS. AWS managed policies are designed to provide permissions for many common use cases so that you can start assigning permissions to users, groups, and roles.

Keep in mind that AWS managed policies might not grant least-privilege permissions for your specific use cases because they're available for all AWS customers to use. We recommend that you reduce permissions further by defining [ customer managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#customer-managed-policies) that are specific to your use cases.

You cannot change the permissions defined in AWS managed policies. If AWS updates the permissions defined in an AWS managed policy, the update affects all principal identities (users, groups, and roles) that the policy is attached to. AWS is most likely to update an AWS managed policy when a new AWS service is launched or new API operations become available for existing services.

For more information, see [AWS managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies) in the *IAM User Guide*.

## AWS managed policy: AmazonS3FilesFullAccess
<a name="s3-files-security-iam-awsmanpol-amazons3filesfullaccess"></a>

You can attach the `AmazonS3FilesFullAccess` policy to your IAM identities. This policy grants full access to Amazon S3 Files, including permissions to create and manage file systems, mount targets, and access points, and to mount, read, write, and access files as the root user through VPC mount targets. For more information about this policy, see [AmazonS3FilesFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesFullAccess.html) in the AWS Managed Policy Reference. This policy doesn't grant access to file systems from outside a VPC through S3 Files Endpoints, which uses the separate `s3files-endpoint` IAM name.

## AWS managed policy: AmazonS3FilesReadOnlyAccess
<a name="s3-files-security-iam-awsmanpol-amazons3filesreadonlyaccess"></a>

You can attach the `AmazonS3FilesReadOnlyAccess` policy to your IAM identities. This policy grants read-only access to Amazon S3 file systems, including permissions to view file systems, mount targets, access points, and related configurations. For more information about this policy, see [AmazonS3FilesReadOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesReadOnlyAccess.html) in the AWS Managed Policy Reference.

## AWS managed policy: AmazonS3FilesClientFullAccess
<a name="s3-files-security-iam-awsmanpol-amazons3filesclientfullaccess"></a>

You can attach the `AmazonS3FilesClientFullAccess` policy to your IAM identities. This policy grants full client access to Amazon S3 file systems, including the ability to mount, read, write, and access files as the root user. This policy grants access through VPC mount targets only. To also grant access from outside a VPC through S3 Files Endpoints, use `AmazonS3FilesEndpointClientFullAccess`. For more information about this policy, see [AmazonS3FilesClientFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesClientFullAccess.html) in the AWS Managed Policy Reference.

## AWS managed policy: AmazonS3FilesClientReadWriteAccess
<a name="s3-files-security-iam-awsmanpol-amazons3filesclientreadwriteaccess"></a>

You can attach the `AmazonS3FilesClientReadWriteAccess` policy to your IAM identities. This policy grants read and write client access to Amazon S3 file systems, including the ability to mount, read, and write. This policy does not grant root access. This policy grants access through VPC mount targets only. To also grant access from outside a VPC through S3 Files Endpoints, use `AmazonS3FilesEndpointClientReadWriteAccess`. For more information about this policy, see [AmazonS3FilesClientReadWriteAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesClientReadWriteAccess.html) in the AWS Managed Policy Reference.

## AWS managed policy: AmazonS3FilesClientReadOnlyAccess
<a name="s3-files-security-iam-awsmanpol-amazons3filesclientreadonlyaccess"></a>

You can attach the `AmazonS3FilesClientReadOnlyAccess` policy to your IAM identities. This policy grants read-only client access to Amazon S3 file systems, including the ability to mount and read from the file system. This policy grants access through VPC mount targets only. To also grant access from outside a VPC through S3 Files Endpoints, use `AmazonS3FilesEndpointClientReadOnlyAccess`. For more information about this policy, see [AmazonS3FilesClientReadOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesClientReadOnlyAccess.html) in the AWS Managed Policy Reference.

## AWS managed policy: AmazonS3FilesEndpointClientFullAccess
<a name="s3-files-security-iam-awsmanpol-amazons3filesendpointclientfullaccess"></a>

You can attach the `AmazonS3FilesEndpointClientFullAccess` policy to your IAM identities. This policy grants full client access to Amazon S3 file systems through both VPC mount targets and S3 Files Endpoints, including the ability to mount, read, write, and access files as the root user. It includes the `s3files:ClientMount`, `s3files:ClientWrite`, and `s3files:ClientRootAccess` actions, the matching actions in the `s3files-endpoint` IAM name, and the `s3files:CreateMountSession` action that the mount helper uses. You don't need to attach `AmazonS3FilesClientFullAccess` in addition to this policy. For more information about this policy, see [AmazonS3FilesEndpointClientFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesEndpointClientFullAccess.html) in the AWS Managed Policy Reference.

## AWS managed policy: AmazonS3FilesEndpointClientReadWriteAccess
<a name="s3-files-security-iam-awsmanpol-amazons3filesendpointclientreadwriteaccess"></a>

You can attach the `AmazonS3FilesEndpointClientReadWriteAccess` policy to your IAM identities. This policy grants read and write client access to Amazon S3 file systems through both VPC mount targets and S3 Files Endpoints. It includes the `s3files:ClientMount` and `s3files:ClientWrite` actions, the matching actions in the `s3files-endpoint` IAM name, and the `s3files:CreateMountSession` action that the mount helper uses. This policy does not grant root access. You don't need to attach `AmazonS3FilesClientReadWriteAccess` in addition to this policy. For more information about this policy, see [AmazonS3FilesEndpointClientReadWriteAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesEndpointClientReadWriteAccess.html) in the AWS Managed Policy Reference.

## AWS managed policy: AmazonS3FilesEndpointClientReadOnlyAccess
<a name="s3-files-security-iam-awsmanpol-amazons3filesendpointclientreadonlyaccess"></a>

You can attach the `AmazonS3FilesEndpointClientReadOnlyAccess` policy to your IAM identities. This policy grants read-only client access to Amazon S3 file systems through both VPC mount targets and S3 Files Endpoints. It includes the `s3files:ClientMount` and `s3files-endpoint:ClientMount` actions, and the `s3files:CreateMountSession` action that the mount helper uses. You don't need to attach `AmazonS3FilesClientReadOnlyAccess` in addition to this policy. For more information about this policy, see [AmazonS3FilesEndpointClientReadOnlyAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesEndpointClientReadOnlyAccess.html) in the AWS Managed Policy Reference.

## AWS managed policy: AmazonS3FilesCSIDriverPolicy
<a name="s3-files-security-iam-awsmanpol-amazons3filescsidriverpolicy"></a>

You can attach the `AmazonS3FilesCSIDriverPolicy` policy to your IAM identities. This policy grants permissions for the Amazon EFS Container Storage Interface (CSI) driver to manage S3 Files access points on behalf of Amazon EKS clusters. For more information about this policy, see [AmazonS3FilesCSIDriverPolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3FilesCSIDriverPolicy.html) in the AWS Managed Policy Reference.

## AWS managed policy: AmazonElasticFileSystemsUtils
<a name="s3-files-security-iam-awsmanpol-amazonelasticfilesystemsutils"></a>

You can attach the `AmazonElasticFileSystemsUtils` policy to your IAM identities. This policy grants permissions for the S3 Files client utilities (amazon-efs-utils) to perform operations such as describing mount targets, publishing CloudWatch metrics and logs, and communicating with AWS Systems Manager. For more information about this policy, see [AmazonElasticFileSystemsUtils](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonElasticFileSystemsUtils.html) in the AWS Managed Policy Reference.

## Amazon S3 Files updates to AWS managed policies
<a name="s3-files-security-iam-awsmanpol-updates"></a>

View details about updates to AWS managed policies for Amazon S3 Files since S3 Files began tracking these changes.


| Change | Description | Date | 
| --- | --- | --- | 
| `AmazonS3FilesEndpointClientReadOnlyAccess` — Added | New managed policy that grants read-only client access to S3 file systems through VPC mount targets and S3 Files Endpoints. | November 29, 2026 | 
| `AmazonS3FilesEndpointClientReadWriteAccess` — Added | New managed policy that grants read and write client access to S3 file systems through VPC mount targets and S3 Files Endpoints. | November 29, 2026 | 
| `AmazonS3FilesEndpointClientFullAccess` — Added | New managed policy that grants full client access to S3 file systems, including root access, through VPC mount targets and S3 Files Endpoints. | November 29, 2026 | 
| `AmazonElasticFileSystemsUtils` — Updated | Added Amazon CloudWatch PutMetricData permissions to support publishing client connectivity metrics. | April 7, 2026 | 
| `AmazonS3FilesCSIDriverPolicy` — Added | New managed policy that grants permissions for the Amazon EFS CSI driver to manage S3 Files access points on behalf of Amazon EKS clusters. | April 7, 2026 | 
| `AmazonS3FilesClientReadOnlyAccess` — Added | New managed policy that grants read-only client access to S3 Files file systems. | April 7, 2026 | 
| `AmazonS3FilesClientReadWriteAccess` — Added | New managed policy that grants read and write client access to S3 Files file systems. | April 7, 2026 | 
| `AmazonS3FilesClientFullAccess` — Added | New managed policy that grants full client access to S3 Files file systems, including root access. | April 7, 2026 | 
| `AmazonS3FilesReadOnlyAccess` — Added | New managed policy that grants read-only access to S3 Files resources. | April 7, 2026 | 
| `AmazonS3FilesFullAccess` — Added | New managed policy that grants full access to S3 Files resources. | April 7, 2026 | 
| S3 Files started tracking changes | Amazon S3 Files started tracking changes for its AWS managed policies. | April 7, 2026 | 