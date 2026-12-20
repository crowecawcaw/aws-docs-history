

# Managing users and groups in AWS Quick

With users and groups, you control who can sign in to AWS Quick and what each person can do. You give people access by assigning users and groups to roles, such as Admin, Author, and Reader. When someone no longer needs access, you remove it. Each role maps to a subscription. For details, see [User roles and subscription types in AWS Quick](user-roles-and-subscription-types.md).

Where you create users and groups depends on your identity method. With AWS IAM Identity Center or Microsoft Active Directory, you create them in that service and assign groups to roles in Quick. With AWS Identity and Access Management (IAM) or Quick credentials, you create users in Quick and assign each user a role.

You can manage users and groups in the admin console or with the AWS Quick API. Some tasks, such as deleting a group, are available only with the API or the AWS Command Line Interface (AWS CLI). For more information, see the [AWS Quick API Reference](https://docs.aws.amazon.com/quicksight/latest/APIReference/Welcome.html).

**Topics**
+ [Managing user access in AWS Quick](managing-user-access.md)
+ [Creating and managing groups in AWS Quick](creating-and-managing-groups.md)
+ [Supporting multitenancy with isolated namespaces](supporting-multitenancy-with-isolated-namespaces.md)