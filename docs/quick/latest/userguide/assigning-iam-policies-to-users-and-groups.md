

# Assigning IAM policies to users and groups in AWS Quick

With AWS Identity and Access Management (IAM) policy assignments, you can control which AWS resources specific users and groups can reach through AWS Quick. You assign an IAM policy to users or groups, and you can turn an assignment on or off, or delete it, at any time. For everyone without an assignment, the default access policy applies.

**To add a new IAM policy assignment**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose your profile icon, and then choose **Manage account**.

1. In the navigation pane, choose **Permissions**, and then choose **IAM policy assignments**.

1. Choose **Add new assignment**.

1. Enter a name for this assignment and choose **Next**.

1. Select an IAM policy by either searching for it directly or scrolling through the displayed list, and then choose **Next**.

1. Assign users or groups to the IAM policy. Search by name, email address, or group name, or select users and groups in the list. To assign the policy to all current and future users and groups, select the check box for all users and groups. Then choose **Next**.

1. Review your selections and choose **Save and enable**.

To turn an assignment on or off later, select the check box next to its name, and then choose **Enable** or **Disable**. The **Status** column shows whether each assignment is on.

**To edit an IAM policy assignment**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose your profile icon, and then choose **Manage account**.

1. In the navigation pane, choose **Permissions**, and then choose **IAM policy assignments**.

1. Choose the edit (pencil) icon.

1. Review the sections and choose **Edit** to make any changes.

1. Choose **Save and enable** to apply your updates.

**To delete an IAM policy assignment**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose your profile icon, and then choose **Manage account**.

1. In the navigation pane, choose **Permissions**, and then choose **IAM policy assignments**.

1. Choose the delete (trash) icon.

1. To confirm, choose **Delete**.

## Setting the default access policy
<a name="default-access"></a>

If no IAM policy assignment applies to a user, Quick uses the default access policy. It either allows or denies access to all AWS data and resources for every user and group. The console shows the current default in an information box.

**To change the default access policy**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose your profile icon, and then choose **Manage account**.

1. In the navigation pane, choose **Permissions**, and then choose **Default access policy**.

1. Choose one of the following:
   + Allow access to all AWS data and resources to all users and groups.
   + Deny access to all AWS data and resources to all users and groups.

1. Choose **Update**.