

# Sharing custom billing views with other accounts using AWS RAM

You can share custom billing views with accounts within and outside your organization. Sharing is not supported for billing views of type "Primary" or "Billing group".

**Note**  
For member accounts within an organization to access a shared custom billing view using Cost Explorer, the management account must have granted them access to Cost Explorer. Member account access to discounts, credits, and refunds when accessing a shared custom billing view is determined by current Cost Explorer preferences, including Linked Account Access, Linked Account Refunds and Credits, and Linked Account Discounts. For more information, see [Controlling access using Cost Explorer preferences](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-access.html#ce-controlling-access).

**To share a custom billing view**

1. Open the [Billing and Cost Management console](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Cost Management Preferences**.

1. Choose the **Billing View** tab.

1. To access the sharing page, do one of the following:
   + Select the custom billing view you want to share, and choose **Share view**.
   + Choose the name of the custom billing view you want to share and, on the view details page, choose the **Sharing** tab.

1. Choose **Share**.

1. You can share custom billing views with accounts within and outside of your organization. From **Select**:
   + Choose **Within AWS organization** to share with accounts within your organization.
   + Choose **With any account** to manually enter an account ID to share with.

1. Select a managed permission for the custom billing view. Managed permissions define how recipient accounts can interact with the shared resource. For more information about managed permissions, see [Managing permissions in AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/security-ram-permissions.html).

1. Select which accounts you want to share the custom billing view.
   + If sharing **Within AWS organization**, select member accounts to share with.
   + If sharing **With any account**, manually enter the 12-digit AWS account ID you want to share with. If sharing with an account outside your organization, the recipient must accept the invitation to access the view.

1. Choose **Share**.

**Note**  
Custom billing views use AWS Resource Access Manager (AWS RAM) for sharing. When you share a custom billing view, an AWS resource share is automatically created. You can directly share custom billing view resources with specific accounts in your organization using AWS RAM. Only the management account needs permissions to share resources with AWS RAM, with no permissions required for member accounts receiving a shared resource.  
For more advanced use cases such as sharing with an entire AWS Organizational Unit or defining custom managed policies, create a resource share directly through AWS RAM. When a custom billing view has been shared with IAM principals, other than an AWS account, directly through AWS RAM, these shares are displayed under **Other principals shared with** in the **Sharing** tab on the view details page. Resource shares created directly through AWS RAM can only be managed in AWS RAM.

After you share a custom billing view, you can see which accounts have access to it from the **Sharing** tab on the view details page. Note that if you're using AWS Billing Conductor, a custom billing view contains cost management data based on your standard AWS bill, even when being accessed by an account belonging to a billing group. Additionally, you can view a list of all resource shares you’ve created in AWS RAM. For more information, see [Viewing resource shares you created in AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/working-with-sharing-view-rs.html).

You have the flexibility to edit the sharing permissions of a custom billing view at any time, allowing you to maintain control over who has access to your cost management data. For details, see [Managing shared access to custom billing views](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-shared-access-custom-billing-views.html).

If sharing fails with the error "The resource you are attempting to share can only be shared within your AWS Organization.", sharing with AWS Organizations isn't turned on in AWS RAM. Use the following procedure to turn it on.

**To turn on sharing with AWS Organizations in AWS RAM**

1. Sign in to the management account.

1. Open the [AWS RAM console](https://console.aws.amazon.com/ram/home#Settings:), and then turn on sharing with AWS Organizations. Don't use the AWS Organizations console for this step. For more information, see [Enable resource sharing within AWS Organizations](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-orgs) in the *AWS RAM User Guide*.

1. Share the custom billing view again. If the error continues, contact AWS Support.