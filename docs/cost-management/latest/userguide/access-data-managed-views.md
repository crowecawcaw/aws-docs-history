

# Accessing cost management data using AWS managed billing views

AWS managed billing views are billing transfer views and billing group views. Use them to see cost management data for accounts that transfer their bills to you or that are in billing groups.

**To choose an AWS managed billing view**

1. Open the [Billing and Cost Management console](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, turn on **billing view** mode.

1. From the dropdown list, choose a billing transfer view.

   The dropdown shows your 10 most recently accessed views. To see all views, choose **See all views** at the bottom of the dropdown menu.

1. In the **Billing view** modal, choose **Billing group** or **Billing transfer view**.

1. Use the search bar to filter results across all columns in the table.

   Search for views using these parameters:
   + View name: a partial match that starts with your text
   + Account ID: an exact match
   + Type: an exact match for `BILLING_TRANSFER` or `BILLING_TRANSFER_SHOWBACK`
   + Billing period: choose a month

1. Select the desired billing view and select **Choose**.

You can use billing transfer showback/chargeback views and billing group views in AWS Cost and Usage Report, Cost Explorer, and on the **Bills** page.