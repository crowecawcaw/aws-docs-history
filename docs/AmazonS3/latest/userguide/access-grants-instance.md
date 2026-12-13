

# Working with S3 Access Grants instances

To get started with using AmazonS3 Access Grants, you first create an S3 Access Grants instance. You can create only one S3 Access Grants instance per AWS Region per account. The S3 Access Grants instance serves as the container for your S3 Access Grants resources, which include registered locations and grants. 

With S3 Access Grants, you can create permission grants to your S3 data for AWS Identity and Access Management (IAM) users and roles, and for users and groups from your corporate directory. Your corporate users can sign in through IAM federation with your external identity provider or through AWS IAM Identity Center. If your IAM Identity Center instance uses the [simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html), it works with S3 Access Grants without extra setup. IAM Identity Center instances, including new ones, use the legacy experience until you turn on the simplified experience. If your instance uses the legacy experience, turn on the simplified experience or associate the instance with your S3 Access Grants instance. For more information, see [S3 Access Grants and corporate directory identities](access-grants-directory-ids.md).

**Topics**
+ [Create an S3 Access Grants instance](access-grants-instance-create.md)
+ [Get the details of an S3 Access Grants instance](access-grants-instance-view.md)
+ [List your S3 Access Grants instances](access-grants-instance-list.md)
+ [Associate or disassociate your IAM Identity Center instance](access-grants-instance-idc.md)
+ [Delete an S3 Access Grants instance](access-grants-instance-delete.md)