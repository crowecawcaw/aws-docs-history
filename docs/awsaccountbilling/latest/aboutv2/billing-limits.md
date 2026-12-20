

# Quotas and restrictions

You can use the following tables to find the current quotas, restrictions, and naming constraints within the AWS Billing and Cost Management console.

**Notes**  
To learn more about quotas and restrictions for AWS Cost Management, see [Quotas and restrictions](https://docs.aws.amazon.com/cost-management/latest/userguide/management-limits.html) in the *AWS Cost Management User Guide*.
For more information about other AWS service quotas, see [AWS service quotas](https://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html) in the *AWS General Reference*.

**Topics**
+ [Cost categories](#limits-categories)
+ [Purchase orders](#limits-po)
+ [Advance Pay](#limits-ap)
+ [Cost allocation tags](#limits-cat)
+ [AWS Price List](#price-list-api-quotas)
+ [Bulk policy migrator](#limits-bulk)
+ [Payment methods](#limits-payments)
+ [AWS invoice configuration](#limits-invoicing)
+ [Data Hub](#limits-datahub)

## Cost categories
<a name="limits-categories"></a>

You can adjust the total number of cost categories for a management account from Service Quotas. You can also adjust the number of cost category rules for a cost category (API). For more information, see [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) in the *Service Quotas User Guide*. You can't adjust the number of cost category rules for a cost category (UI).

See the following quotas and restrictions for cost categories.


| Description | Quotas and restrictions | 
| --- | --- | 
| The total number of cost categories for a management account. | 50 | 
| The number of cost category rules for a cost category (API). This quota also applies to the JSON editor on the console. | 500 | 
| The number of cost category rules for a cost category (UI). This quota applies to the rule builder on the console. | 100 | 
|  Cost category names. |  +  Names must be unique <br />+  Case sensitive   | 
| Cost category value names. | Names don't have to be unique | 
| The type and number of characters allowed in a cost category name and value name. |  +  Numbers: `0-9` <br />+  Unicode letters <br />+  `Space`, if it's not used at the beginning or end of the name <br />+  The following symbols: underscore (`_`) or hyphen (`-`) <br />+  Up to 50 characters   | 
| The number of split charge rules for a cost category. | 10 | 

## Purchase orders
<a name="limits-po"></a>

See the following quotas and restrictions for purchase orders.


| Description | Quotas and restrictions | 
| --- | --- | 
| The type of characters that you can use in a purchase order ID. |  +  `A-Z` and `a-z` <br />+  `Space` <br />+  The following symbols: `_.:/=+-%@`   | 
| The number of characters allowed in a purchase order ID. | 100 | 
| The number of contacts allowed for a purchase order. | 20 | 
| The number of tags allowed for a purchase order. | 50 | 
| The number of line items allowed for a purchase order. | 100 | 

## Advance Pay
<a name="limits-ap"></a>

See the following quotas and restrictions for Advance Pay.


| Description | Quotas and restrictions | 
| --- | --- | 
| User entity  | AWS Inc. or AWS Europe | 
| Currency | USD | 
| Fund usage after funds are added to your Advance Pay. |  +  Funds can only be used to pay for eligible AWS charges. Non-eligible charges (for example, AWS Marketplace invoices) are charged using the default payment method at the time of Advance Pay registration. <br />+ Advance Pay funds added in AWS Europe can only be used to pay AWS Europe invoices.<br />+  Funds can't be withdrawn, refunded, or transferred. <br />+  Funds can't be converted to other currencies.   | 
| If there are unused funds in your Advance Pay. |  +  You can't change your seller on record. <br />+  You can't change your preferred currency. <br />+  You can't change your default payment method.   | 

## Cost allocation tags
<a name="limits-cat"></a>

You can adjust the maximum number of active cost allocation tag keys from Service Quotas. For more information, see [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) in the *Service Quotas User Guide*.

**Note**  
The `awsApplication` tag and some split cost allocation data tags don't count toward your quota of active cost allocation tag keys. For more information, see [About the `awsApplication` tag](activating-tags.md#about-the-aws-application-tag) and [Understanding split cost allocation data](https://docs.aws.amazon.com/cur/latest/userguide/split-cost-allocation-data.html) in the *AWS Data Exports User Guide*.

See the following quotas and restrictions for cost allocation tags.


| Description | Quotas and restrictions | 
| --- | --- | 
| The maximum number of active cost allocation tag keys for each management account or standalone account. | 500 | 
| The number of cost allocation tags that can be activated or deactivated for one request, by using the API or the console. | 20 | 

## AWS Price List
<a name="price-list-api-quotas"></a>

Some Price List Query API and Price List Bulk API operations are throttled by using a token bucket scheme to maintain service availability. These quotas are per AWS account on a per Region basis. The following table shows the quotas for each API operation.


**Price List Query API**  

| API operation | Token bucket size | Refill rate per second | 
| --- | --- | --- | 
| DescribeServices | 10 | 5 | 
| GetAttributeValues | 10 | 5 | 
| GetProducts | 10 | 5 | 


**Price List Bulk API**  

| API operation | Token bucket size | Refill rate per second | 
| --- | --- | --- | 
| DescribeServices | 10 | 5 | 
| GetPriceListFileUrl | 10 | 5 | 
| ListPriceLists | 10 | 5 | 

## Bulk policy migrator
<a name="limits-bulk"></a>

See the following quotas and restrictions for bulk policy migrator.


| Description | Quotas and restrictions | 
| --- | --- | 
| The maximum number of affected accounts in an organization that you can migrate. | 200 | 
| The maximum number of affected policies in an organization that you can migrate. | 1,000 | 

## Payment methods
<a name="limits-payments"></a>

See the following quotas and restrictions for payments.


| Description | Quotas and restrictions | 
| --- | --- | 
| Tagging payment instruments. | This feature supports the following payment methods:<br />+ Credit cards<br />+ Bank accounts (ACH)<br />This feature doesn't support the following payment methods:<br />+ Advance pay<br />+ Net Banking<br />+ China bank redirect<br />+ PIX<br />+ United Payments Interface (UPI)<br />+ Pay by invoice | 

## AWS invoice configuration
<a name="limits-invoicing"></a>

See the following quotas and restrictions for Invoice configuration.


| Description | Quotas and restrictions | 
| --- | --- | 
| The number of invoice units for a payer account. | 500 | 
| The type of characters allowed in an invoice unit name. | +  The name must be between 1-50 characters. <br />+  Letters: `A-Z` and `a-z` <br />+  Numbers: `0-9` <br />+  `Space` <br />+  The following symbols: hyphen (`-`), underscore (`_`)  | 

## Data Hub
<a name="limits-datahub"></a>

See the following quotas and restrictions for Data Hub.


| Description | Quotas and restrictions | 
| --- | --- | 
| The AWS Regions where Data Hub is available. | US East (N. Virginia) | 
| The number of datasets for each account. | 1. A dataset that has not finished provisioning still counts, so delete it before creating another. | 
| The number of dataset schemas available. | 1 (cost\_usage, based on the CUR 2.0 schema) | 
| The number of billing views for a dataset. | 1 (the primary billing view of the account that provisioned the dataset) | 
| The history that a dataset holds. | The current month and the 12 months before it, at hourly, resource-level detail | 
| The type and number of characters allowed in a dataset name. |  +  The name must be between 1–64 characters <br />+  Lowercase letters: `a-z` <br />+  Numbers: `0-9` <br />+  The following symbol: underscore (`_`) <br />+  The name must start with a letter or a number   | 
| The number of tags allowed for a dataset. | 50 | 
| The number of characters allowed in a tag key and value. |  +  Key: 1–128 characters <br />+  Value: up to 256 characters   | 
| The number of rows returned for a query result. | 10,000. When a result reaches the limit, AWS Ops Agent for FinOps tells you the list stops at 10,000 rows. | 
| The number of concurrent queries for each account. | 15 | 
| How long a query result is retained. | 24 hours after the query finishes. Asking the question again runs a new query. | 
| The time taken to provision a new dataset. | Up to 24 hours | 