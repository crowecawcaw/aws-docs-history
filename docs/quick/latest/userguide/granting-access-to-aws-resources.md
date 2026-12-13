

# Granting access to AWS resources in AWS Quick

With AWS resource access, you can choose the AWS services that AWS Quick can access, such as Amazon S3, Amazon RDS, Amazon Redshift, and Athena. You choose them on the **AWS resources** tab. AWS Quick Sight uses this access to connect to data sources in these services. In Enterprise edition, you can also limit access further. You can set a default access policy for everyone in your account, and you can assign AWS Identity and Access Management (IAM) policies to specific users and groups. For more information, see [Assigning IAM policies to users and groups in AWS Quick](assigning-iam-policies-to-users-and-groups.md).

Before you begin, your system administrator must grant you permissions for the following IAM actions in a policy that's attached to your IAM user or group:
+ **`quicksight:AccountConfigurations`** – Set default access to AWS resources.
+ **`quicksight:ScopeDownPolicy`** – Assign scoped-down IAM policies for access to AWS resources.

You can also bring your own IAM roles into AWS Quick. For more information, see [Passing IAM roles to AWS Quick](security-create-iam-role.md).

**To enable or disable the AWS services that AWS Quick can access**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose your profile icon, and then choose **Manage account**.

1. In the navigation pane, choose **Permissions**, and then choose **AWS resources**.

1. Under **Quick access to AWS services**, choose **Manage**.
**Note**  
If you see a permissions error, and you're an authorized AWS Quick administrator, contact your system administrator for assistance.

1. Select the check boxes for the services that you want to allow. Clear check boxes for services that you don't want to allow.

   If you have already enabled an AWS service, the check box for that service is already selected. If AWS Quick can't access a particular AWS service, its check box is not selected.

   In some cases, you might see a message like the following. 

   `This policy used by AWS Quick for AWS resource access was modified outside of AWS Quick, so you can no longer edit this policy to provide AWS resource permission to AWS Quick. To edit this policy permissions, go to the IAM console and delete this policy permission with policy arn - arn:aws:iam::111122223333:policy/service-role/AWSQuickSightS3Policy. `

   This type of message means that one of the IAM policies that AWS Quick uses was manually altered. To fix this, the system administrator needs to delete the IAM policy listed in the error message and reload the **Security & permissions** screen before you try again.

1. Choose **Update** to confirm, or **Cancel** to return to the previous screen.

**Topics**
+ [Choosing the account service role with the API](choosing-account-service-role-with-api.md)
+ [Setting granular access to AWS services through IAM](scoping-policies-iam-interface.md)
+ [Using Secrets Manager secrets instead of database credentials in AWS Quick](using-secrets-manager-secrets-instead-of-database-credentials.md)