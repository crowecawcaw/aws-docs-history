

# Set, edit, or remove a credit-level sharing preference

A credit-level sharing preference controls which linked accounts can use one credit. It uses Cost Categories to define the accounts based on your cost allocation structure. For how credit-level preferences compare with group sharing, see [Credit sharing options compared](credit-sharing-compared.md).

**Before you begin**
+ Sign in to the management account (payer account). Only this account can set credit-level sharing preferences.
+ Turn on credit sharing for the account that owns the credit and for each receiving account. For more information, see [Turn credit sharing on or off for accounts](consolidated-billing-credit-sharing-preferences.md).
+ Have a Cost Category with the Benefit level sharing association. You can use the same Cost Category for level sharing on Reserved Instances and Savings Plans. Cost Categories that already use the existing credit-level sharing association continue to work. The Cost Category must meet the requirements in [Cost Category requirements for sharing](ri-turn-off.md#sharing-cost-category-requirements).

**Note**  
A Cost Category that doesn't meet these requirements doesn't appear in the **Cost category** list, and the console shows no error.

**To configure a credit-level sharing preference**

1. Open the AWS Billing and Cost Management console at [https://console.aws.amazon.com/costmanagement/](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, under **Billing and Payments**, choose **Credits**.

1. Select the credit that you want to configure sharing for.

1. In the **Sharing preference** section, choose **Edit**.

1. For **Cost category**, select an existing Cost Category, or choose to create a new one to define the accounts. If you don't see a Cost Category that you just created, choose **Refresh**.

1. For **Rule**, select the rule that defines which accounts can use the credit.

1. Review the **Selected preference details** section to confirm the Cost Category, rule, and accounts.

1. Choose **Save**.

**To edit a credit-level sharing preference**

1. Go to the credit details page.

1. In the **Sharing preference** section, choose **Edit**.

1. Update the **Cost category** or **Rule**.

1. Review the updated **Selected preference details**, and then choose **Save**.

**To remove a credit-level sharing preference**

1. Go to the credit details page.

1. In the **Sharing preference** section, choose **Remove association**.