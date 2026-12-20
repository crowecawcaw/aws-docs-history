

# Viewing Billing and Cost Management data as a bill transfer account

When the transfer begins, the bill transfer account:
+ Receives distinct AWS invoices (for example, distinct consolidated bills) for charges from bill source accounts after the transfer becomes effective. These appear only in the bill transfer account. For more information, see [What is AWS Billing and Cost Management?](billing-what-is.md).
+ Controls the cost data visible to the bill source account in the Billing and Cost Management console, using Billing Conductor.
**Note**  
If you set up the transfer with the API, also call [`CreateBillingGroup`](https://docs.aws.amazon.com/billingconductor/latest/APIReference/API_CreateBillingGroup.html) to use Billing Conductor.
+ Gains access to two billing transfer views for each bill source account:
  + My view – Shows the billing data that the bill transfer account is financially responsible for.
  + Showback/chargeback view – Shows billing data that the bill transfer account configures in AWS Billing Conductor for showback or chargeback purposes.

  The two views might show different totals for the same account. For more information about how AWS Billing Conductor sets the rates in each view, including two-level transfers, see [Pricing plans](https://docs.aws.amazon.com/billingconductor/latest/userguide/abc-pricingplan.html) in the *AWS Billing Conductor User Guide*.

The bill transfer account can access these billing views in Cost Explorer, AWS Cost and Usage Report, AWS Budgets, and the **Bills** page.

**To view transferred invoices for bill source accounts**

1. Sign in to the bill transfer account and open the Billing and Cost Management console.

1. In the navigation pane, choose **Bill**.

1. Choose the **Invoice** tab.

1. Use the **Bill source account ID** column to find the transferred invoices.
**Note**  
Your own invoices also appear on the **Invoice** tab. To find them, search the **Bill source account ID** column for your management account ID.

**To view payments for bill source accounts**

1. Sign in to the bill transfer account and open the Billing and Cost Management console.

1. In the navigation pane, choose **Payments**.

1. Each tab shows the payments for the bill source accounts' invoices.

**Note**  
You don't need to turn on billing view mode for invoices or payments. They belong to your account, not to a billing view.

**To view cost management data for bill source accounts**

1. Sign in to the bill transfer account and open the Billing and Cost Management console.

1. On the home page, turn on billing view mode with the toggle at the top of the navigation pane.

1. Choose the billing transfer view that shows the costs of the bill source accounts: **My view** or **Showback/chargeback view**.
**Note**  
If you have more than 10 billing views, choose **All views** at the bottom of the list.

1. Use a tool that supports billing views:
   + **Bills** page
   + Cost Explorer
   + Cost Explorer forecasting
   + Cost Explorer saved reports
   + Data Exports
   + AWS Budgets

1. To configure resources (for example, Cost Explorer saved reports, Cost and Usage Reports, or budgets), choose the billing view for the resource before you create it. For more information, see [What is AWS Billing and Cost Management?](billing-what-is.md).