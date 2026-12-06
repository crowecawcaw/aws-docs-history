

# Working with S3 Access Grants instances

To get started with using AmazonS3 Access Grants, you first create an S3 Access Grants instance. You can create only one S3 Access Grants instance per AWS Region per account. The S3 Access Grants instance serves as the container for your S3 Access Grants resources, which include registered locations and grants. 

With S3 Access Grants, you can create permission grants to your S3 data for AWS Identity and Access Management (IAM) users and roles, and for users and groups from your corporate directory. Your corporate users can sign in through IAM federation with your external identity provider or through AWS IAM Identity Center. New IAM Identity Center instances use the [simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html). They work with S3 Access Grants without any extra setup. With the simplified experience, IAM Identity Center adds the user's identity to each AWS session. If you have an existing IAM Identity Center instance that isn't opted in yet, associate it with your S3 Access Grants instance until you opt in. For more information, see [S3 Access Grants and corporate directory identities](access-grants-directory-ids.md).

**Topics**
+ [Create an S3 Access Grants instance](access-grants-instance-create.md)
+ [Get the details of an S3 Access Grants instance](access-grants-instance-view.md)
+ [List your S3 Access Grants instances](access-grants-instance-list.md)
+ [Associate or disassociate your IAM Identity Center instance](access-grants-instance-idc.md)
+ [Delete an S3 Access Grants instance](access-grants-instance-delete.md)