

# Viewing and creating Data Exports using billing views

AWS Cost Management Data Export supports primary, billing group, and billing transfer views. You can use them to generate detailed cost and usage reports, and to filter data across multiple accounts in your organization. When you create a data export, you can choose a billing view to define which cost and usage data to include. This lets you focus on specific departments or projects, without access to the management account.

You can customize your exports by choosing specific data dimensions, time periods, and accounts. AWS Cost Management saves all configurations for future use, and automatically delivers exported data to your specified Amazon Simple Storage Service bucket on a schedule. This lets you integrate with external analysis tools.

**To view or create an export using a billing view**

1. Open the [Billing and Cost Management console](https://console.aws.amazon.com/costmanagement/).

1. In the navigation pane, turn on **Billing Views**. The default selection is the **Primary view**, which represents cost management data for the account you're currently logged in to.

1. From the dropdown list, choose the billing view you want to use:
   + **Primary view**: Shows cost management data for your current account.
   + **Billing Group views**: Shows cost management data for accounts in billing groups in AWS Billing Conductor.
   + **Billing Transfer views**: Shows cost management data for accounts that transfer their AWS billing responsibility to you.

1. In the navigation pane, choose **Data Exports**.

1. For existing exports, the exports list displays only the exports created using the selected billing view.

1. For a new export, choose **Create export**, and then follow the export creation workflow. The selected billing view is automatically applied to the new export.

**Note**  
Data Exports doesn't support custom billing views. It supports all other billing view types.  
For the features that support pro forma costs in each account type, see [AWS services that support pro forma-based billing view costs](https://docs.aws.amazon.com/billingconductor/latest/userguide/service-integrations-support-proforma.html) in the *AWS Billing Conductor User Guide*.