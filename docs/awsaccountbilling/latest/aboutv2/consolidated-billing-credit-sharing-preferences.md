

# Turn credit sharing on or off for accounts

Accounts must have credit sharing turned on to participate in credit sharing. This includes both giving credits to and receiving credits from other accounts in the same organization.

**Note**  
Only the management account (payer account) in AWS Organizations can do this.  
When you use billing transfer and sign in as a bill transfer account, you can control sharing preferences only for accounts in your AWS Organizations. Each bill source account controls sharing preferences for accounts in its own AWS Organizations.

**To manage credit sharing for member accounts**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, choose **Billing preferences**.

1. In the **Credit sharing preferences** section, choose **Edit**.

1. To change specific accounts, select them in the table, and then choose **Activate** or **Deactivate**.

1. To change all accounts, choose **Actions**, and then choose **Activate All** or **Deactivate All**.

1. To turn sharing on for accounts that join or are created in your organization, under **New member accounts**, select **Activate credit sharing for new member accounts**.

1. To download a history of your credit sharing preferences, choose **Download preference history (CSV)**.

**Note**  
If you change a sharing preference before the month closes, AWS reapplies credits for the entire month to date. Credits can move between accounts on your estimated bill.

To set up group sharing for credits, see [To set up group sharing for credits](billing-pref.md#credit-group-sharing).