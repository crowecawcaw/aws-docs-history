

# Controlling cost management data access with Billing View

Billing View is a feature that helps you manage and control access to cost management data within your AWS environment. With Billing View, cost management data is represented as an AWS resource. Through resource-based policies, you can configure what data is accessible to an account when using AWS Billing and Cost Management tools. A billing view is identified by a unique Amazon Resource Name (ARN), which can be referenced in identity-based policies to perform specific IAM actions on the cost management data contained in that billing view.

There are five types of billing views. The following table shows what each type contains.


| Type | Description | Months with data | What it contains | 
| --- | --- | --- | --- | 
| Primary billing view | Each account has one. | All months | All cost management data for the account. For the management account of an organization, this includes all accounts in the organization.<br />If your account is part of a billing group (standard or billing transfer), this view shows the cost data that your management account or the bill transfer account controls. | 
| Billing group billing view | One for each billing group in AWS Billing Conductor. For more information, see [Billing groups](https://docs.aws.amazon.com/billingconductor/latest/userguide/creating-abc.html) in the AWS Billing Conductor User Guide. | The months when the billing group exists | Pro forma cost data for the accounts in the billing group. | 
| Custom billing view | You create and delete this view. | The months that its source views cover | A filtered subset of one or more source views. A source can be a primary, custom, billing group, or billing transfer view. | 
| Billing transfer: My view | One for each bill source account. | From the month that the transfer begins | The billing data that the bill transfer account is financially responsible for. | 
| Billing transfer: Showback/chargeback view | One for each bill source account. | From the month that the transfer begins | The billing data that the bill transfer account configures in AWS Billing Conductor for showback or chargeback. | 

The following table shows who can see each type, who manages it, and whether you can share it.


| Type | Who can see it | Who manages it | Can you share it? | 
| --- | --- | --- | --- | 
| Primary billing view | The account itself | AWS | No | 
| Billing group billing view | The management account that created the billing group | AWS | No | 
| Custom billing view | The owner and each account that you share it with | You | Yes, with accounts in and outside your organization | 
| Billing transfer: My view | The bill transfer account | AWS | No | 
| Billing transfer: Showback/chargeback view | The bill transfer account | AWS | No | 

By using billing view, you can create custom billing views from your organization’s management (payer) account, which you can define to include a set of filtered cost management data you have access to. A custom billing view resource can then be shared with other accounts. When a custom billing view is shared with an account, that account can then access the cost management data defined in the custom billing view.

You can use custom billing views to grant end users and application owners access to relevant cost management data without requiring access to the management account. Customers with AWS Organizations enabled can create custom billing views containing a subset of cost management data from the management account's primary billing view, filtered by cost allocation tags or accounts. You can also combine cost management data from multiple organizations into a single custom billing view.

Key benefits of using custom billing views include:
+ **Streamlined access**: Enable business unit owners who manage multiple member accounts to access all of their cost management data without needing to access each account individually, saving end users time and eliminating the need for manual data aggregation.
+ **Consolidated data:** Consolidate cost management data across multiple organizations. Enable central teams to have consolidated views of their cost management data across multiple organizations.
+ **Reduced management account access**: Eliminate the need for end users to access the management account of your organization to access cost management data spanning multiple accounts.
+ **Native AWS Cost Management access**: Empower end users across your organization to independently visualize, understand, and forecast their AWS spend using Cost Explorer and the AWS Billing and Cost Management home page.

By sharing custom billing views with other accounts, application owners can monitor their application-level AWS spend using Cost Explorer and AWS Budgets, and central teams can monitor their spend across multiple organizations. This eliminates the need for central teams to manually aggregate information across multiple organizations, and the need for end users to access the management account to access cost management data. The following sections guide you through the process of creating, sharing, managing, and using custom billing views.

**Topics**
+ [Getting started with custom billing views](billing-view-getting-started.md)
+ [Creating custom billing views to share cost management data](create-custom-billing-views.md)
+ [Sharing custom billing views with other accounts using AWS RAM](share-custom-billing-views.md)
+ [Managing custom billing views](manage-custom-billing-views.md)
+ [Accessing cost management data using billing views](access-data-custom-billing-views.md)