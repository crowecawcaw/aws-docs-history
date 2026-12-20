

# Managing user access in AWS Quick

After you configure identity for your account, you give people access to Quick and decide what role each person has. How you do this depends on your Quick account identity configuration. For accounts that use IAM Identity Center or Active Directory, groups are assigned to Quick roles. Groups can be assigned the Admin, Author, Reader, Admin Pro, Author Pro, or Reader Pro roles. For more information about Pro roles in Quick, see [Get started with Generative BI](generative-bi-get-started.md). Note that Reader Pro maps to AWS Quick Professional subscription and Author Pro maps to AWS Quick Enterprise subscription. For more information about integrating your AWS Quick account with IAM Identity Center, see [Managing access for IAM Identity Center users](managing-access-for-iam-identity-center-users.md).

To understand how subscription names relate to user roles and their capabilities, see [Understanding AWS Quick subscriptions and roles](https://docs.aws.amazon.com/quick/latest/userguide/user-roles-and-subscription-types.html).

AWS Quick accounts that use Quick and IAM users create users directly in Quick. These users and their roles are managed at the user level. For more details, see [Managing access for AWS Quick and IAM users](managing-access-for-aws-quick-and-iam-users.md).

To manage Quick users, you must have administrative privileges in Quick and also the appropriate AWS permissions. For more information about the necessary AWS permissions, see [IAM policy examples for AWS Quick](iam-policy-examples.md). If you are using directory groups, you need to be a network administrator.

Each Quick Enterprise edition account can have an unlimited number of users. User names that contain a semicolon (`;`) aren't supported.

**Topics**
+ [Managing access for IAM Identity Center users](managing-access-for-iam-identity-center-users.md)
+ [Managing access for AWS Quick and IAM users](managing-access-for-aws-quick-and-iam-users.md)