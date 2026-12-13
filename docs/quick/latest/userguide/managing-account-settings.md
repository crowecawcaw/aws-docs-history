

# Managing account settings in AWS Quick

With account settings, you choose the email address that receives access requests and service notifications for your AWS Quick account. You also delete the account when you no longer need it. You change these settings in the AWS Region where you signed up. In any other Region, the console asks you to switch to that Region.

You must have the Admin role in Quick to change account settings. To delete the account, you must also have the AWS Identity and Access Management (IAM) permissions in [Permissions and access to account termination](#delete-account-permissions).

To open your account settings, choose your profile icon, and then choose **Manage account**. Under **Account**, choose **Account settings**.

## Viewing and changing account settings
<a name="account-settings-details"></a>

The **Account settings** page shows your account name and edition, and it has the following settings:

**Notification email address**  
Quick sends access requests and service notifications to this address. To change it, enter the new address, and then press **Enter** or choose anywhere outside the box. Quick saves the address when you leave the box.

**Enable IAM user access requests to this account**  
Select this option to let IAM users ask for access to your account. Clear it to stop these requests.

Some account types don't show these settings. Every account shows **Account termination**, where you delete the account.

## Deleting your AWS Quick subscription and closing your account
<a name="closing-account"></a>

**Warning**  
**Deleting your AWS Quick subscription permanently destroys all organizational data across all AWS Regions and cannot be reversed.**  
This action will immediately and permanently delete:  
Every dashboard, analysis, and dataset across your entire organization in all Regions
All user accounts and their associated work
Custom data sources and connections
All sharing permissions and folder structures
Historical usage data and audit logs
All customizations, themes, and organizational settings
**Account deletion from any Region affects your entire global Quick deployment.** Even if you have Quick resources in multiple AWS Regions, this single action deletes everything worldwide.  
**There is no recovery option.** Once deleted, this data cannot be restored by AWS or recovered through any means.  
**Before proceeding:** Export critical dashboards, back up datasets, and tell all stakeholders about this permanent action.

The act of deleting your AWS Quick subscription is immediate and final. Deletion removes every AWS Quick asset on the AWS account you are using. It doesn't delete namespaces that you added. (The **Default** namespace is deleted automatically.) You can locate and delete namespaces by using the API operations [ListNamespaces](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_ListNamespaces.html) and [DeleteNamespace](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_DeleteNamespace.html).

You can terminate your AWS Quick account from **Manage account** or by using the API. To prevent someone from deleting a AWS Quick account accidentally or maliciously, AWS Quick uses permissions, a switch for the **Account termination protection** setting, and a required confirmation word. 

After your account is deleted, you can create a new AWS Quick account. The process doesn't take more than 15 minutes. The settings for edition and user authorization method on the new account can be the same or different.

Before you can delete your AWS Quick account, make sure of the following: 
+ You're signed in using an IAM user or role with administrator permissions in AWS Quick. We strongly recommend using an IAM identity instead of the AWS root account. For more information about root user security best practices, see [AWS account root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html) in the *IAM User Guide*.
+ You understand that your AWS account is not deleted when you terminate your AWS Quick account. To instead close your AWS account, see [Closing an AWS account](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/close-account.html).
+ Terminating your account deletes all users, all uploaded data, and assets (for example, datasets, data sources, queries, dashboards, analyses, settings, and so on). 

### Permissions and access to account termination
<a name="delete-account-permissions"></a>

You must have these permissions to terminate a AWS Quick account. If you don't have them, contact your account administrator.
+ You're a AWS Quick administrator and have an `Admin` role in AWS Quick.
+ You need permissions to run the following, unless you're the root admin user (IAM) who added AWS Quick:
  + `quicksight:Unsubscribe` 
  + `quicksight:DeleteAccountSubscription` 
  + `ds:UnauthorizeApplication`
  + `ds:DeleteDirectory`
  + `ds:DescribeDirectories`
  + `quicksight:UpdateAccountSettings`
**Note**  
The `DeleteAccountSubscription` AWS Quick API requires both `quicksight:Unsubscribe` and `quicksight:DeleteAccountSubscription` IAM permissions. An explicit deny on either permission results in an `AccessDeniedException`.
+ To remove custom namespaces, you need permission to run the following API operations:
  + `quicksight:ListNamespaces` 
  + `quicksight:DeleteNamespace` 

  You don't need extra permissions to delete the default namespace.

**Warning**  
Terminating your account is an instant action that cannot be undone by you or by AWS.

### Deleting your account
<a name="delete-account"></a>

Before you start, make sure that you have the Admin role in Quick and the IAM permissions in [Permissions and access to account termination](#delete-account-permissions). You can then terminate your AWS Quick account with or without the AWS Quick UI.

**To terminate your AWS Quick account without the AWS Quick UI**

1. Sign in to AWS with the IAM identity that has the permissions in [Permissions and access to account termination](#delete-account-permissions).

1. Turn off termination protection by calling the [UpdateAccountSettings](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_UpdateAccountSettings.html) API operation with `TerminationProtectionEnabled` set to `false`.

1. Delete the account by calling the [DeleteAccountSubscription](https://docs.aws.amazon.com/quicksight/latest/APIReference/API_DeleteAccountSubscription.html) API operation.

**To terminate your account by using the AWS Quick UI**

1. Choose your profile on the application bar, and then choose **Manage account**.

1. Use one of the following methods to open the **Account termination** screen.
   + Use this [direct link](https://us-east-1.quicksight.aws.amazon.com/sn/console/unsubscribe) to the screen.
   + Choose **Account settings**, and then choose **Manage**.

1. On the **Account termination** page, confirm that you are viewing the correct AWS Quick account by checking the account name.

1. Toggle off **Account termination protection is on**. Doing this makes the **Delete account** section available.

1. For **Type "confirm" to delete this account**, enter the confirmation word shown on your screen.