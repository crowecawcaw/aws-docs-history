

# Billed revenue dashboard

The billed revenue dashboard provides information about all billed sales in AWS Marketplace. This report is expected to save time and is available approximately 45 days earlier than the legacy [monthly billed revenue report](https://docs.aws.amazon.com/marketplace/latest/userguide/monthly-billed-revenue-report.html). The legacy report delivers on the 15th day of each month, which delays visibility on billings of the prior month.

To open this dashboard, sign in to [AWS Partner Central](https://us-east-1.console.aws.amazon.com/partnercentral/insights/billed-revenue). In the left navigation pane, under **Marketplace insights**, choose **Billed revenue**.

**Topics**
+ [Refresh frequency of the billed revenue dashboard](#publication-schedule)
+ [Section 1: Controls](#billed-revenue-dashboard-controls)
+ [Section 2: Filters](#section-2-invoice-date-range)
+ [Section 3: Key metrics](#section-3-metrics)
+ [Section 4: Trends](#section-3-metrics)
+ [Section 5: Breakdowns](#section-4-breakdowns)
+ [Section 6: Granular data](#section-5-new-product-subscribers)

## Refresh frequency of the billed revenue dashboard
<a name="publication-schedule"></a>

Dashboards are updated daily at midnight UTC. If an invoice is created on May 10 *before* midnight UTC, the update on May 11 will display the invoice. If an invoice is created on May 10 *after* midnight UTC, then the update on May 12 will display the invoice. If the latest invoicing or disbursement data received from upstream systems is delayed, there might be a 1–2 day delay for the latest data to reflect on the dashboards.

If you don’t see an expected customer invoice, use the following procedure before contacting your AWS Marketplace business development contact.

**To troubleshoot missing customer invoices for the billed revenue dashboard**

1. Confirm that the offer was accepted by the customer using one or more of the following tools:
   + [Notification for AWS Marketplace events](https://docs.aws.amazon.com/marketplace/latest/userguide/notifications.html)
   + [Agreements page in AWS Partner Central](https://docs.aws.amazon.com/marketplace/latest/userguide/private-offers-upgrades-and-renewals.html#private-offers-upgrades-and-renewals-process)

1. (For private offers) After you confirm that the customer accepted the offer, review the offer invoice schedule and amounts:
   + For private offers, check the **Private offers** tab of the **Offers** page in AWS Partner Central.
   + For channel partner private offers, check the selling authorization on the **Selling authorizations** page in AWS Partner Central to view a custom payment schedule.

1. Consider if the transaction uses a [usage pricing model](https://docs.aws.amazon.com/marketplace/latest/userguide/pricing.html#usage-pricing), where customers are billed on the second and third day of each month for the previous month of usage.

## Section 1: Controls
<a name="billed-revenue-dashboard-controls"></a>

This section of the dashboard provides filters to refine your billed revenue dashboard data. For example, you can select a filter on a field from the [notifications for AWS Marketplace events](https://docs.aws.amazon.com/marketplace/latest/userguide/notifications.html) to confirm billing for a specific customer account ID, subscriber company name, or offer ID. You can also add a filter to an analysis, such as the range of dates that you want to include in visuals. The filters selected within the controls update the data that is displayed in the metrics, trends, breakdowns, and granular data sections.

For more information about filtering, see [Filtering data on Quick](https://docs.aws.amazon.com/quicksight/latest/user/adding-a-filter.html) in the *Quick User Guide*.

### Control descriptions
<a name="control-descriptions"></a>


| Control name | Description | 
| --- | --- | 
| Subscriber AWS account ID | The ID of the account that subscribed to the product. | 
| Subscriber company name  | The name of the account that subscribed to the product. | 
| Product title | The title of the product.  | 
| Offer ID | The identifier for the offer that the buyer signed. | 
| Offer visibility | Whether the offer is a public, private, or enterprise contract offer. | 
| Offer Set ID | The identifier for the offer set associated with the offer. | 
| Agreement ID | A unique agreement data feed reference for the agreement signed between a proposer and an accepter to start using a product. | 
| AWS seller of record | An identifier of the business entity which facilitated the transaction. Possible values include:<br />+  AWS\_INC: The identifier for AWS, Inc. (based in the United States). <br />+  AWS\_EUROPE: The identifier for AWS EMEA SARL (based in Luxembourg). <br />+  AWS\_AUSTRALIA: The identifier for AWS Australia Pty Ltd <br />+  AWS\_JAPAN: The identifier for AWS Japan G.K. <br />+  AWS\_KOREA: The identifier for AWS Korea. <br />+  AWS\_SBL: The identifier for Amazon AWS Serviços Brasil Ltda. (based in Brazil).  | 
| Payer AWS account ID | The ID of the account that the charges are billed to. | 
| Payer company name | The business name of the account that the charges are billed to. | 
| Reseller company | The business name of the reseller account authorized to sell a software manufacturer's product. For distribution transactions, this field is not applicable. The value appears in Distributor company name in the granular data. | 
| Reseller AWS account ID | The ID of the account that purchased a product or service at wholesale from an ISV to resell to a customer. For distribution transactions, this field is not applicable. The value appears in Distributor AWS account ID in the granular data. | 
| Resale authorization ID | The unique identifier for a registered opportunity. For distribution transactions, this field is not applicable. The value appears in Distribution authorization ID in the granular data. | 
| Resale authorization name | The unique name for a registered opportunity. For distribution transactions, this field is not applicable. The value appears in Distribution authorization name in the granular data. | 
| Distributor company name | The name of the distributor account, for distribution transactions. | 
| Distributor AWS account ID | The ID of the distributor account, for distribution transactions. | 
| Distribution authorization ID | The unique identifier for the distribution authorization that the ISV granted the distributor, for distribution transactions. | 
| Subscriber country | The two-character country code associated with the account subscribed to the product. | 
| Subscriber state or region | The billing address state or region associated with the account subscribed to the product. | 
| Transaction reference ID | A unique identifier for the transaction that helps you correlate transactions across AWS Marketplace legacy reports. | 

## Section 2: Filters
<a name="section-2-invoice-date-range"></a>

This section of the dashboard provides filters to refine records based on the currency of the offer and the invoice date range. You can use the invoice date range to select whether the billing date is before or after a specified date or within a date range. The selected filters update the data displayed in the metrics, trends, breakdowns, and granular data sections. The default invoice date range is set to pull data from the last six months.

## Section 3: Key metrics
<a name="section-3-metrics"></a>

This section of the dashboard displays a key performance indicator (KPI) to visualize a comparison of key billed revenue figures using the selected filters. A KPI is displayed for gross revenue, gross refund, listing fee, wholesale cost (if applicable), and seller net revenue for the specified invoice date range and currency. You can update the filter criteria to see metrics for different currencies and dates.

## Section 4: Trends
<a name="section-3-metrics"></a>

This section of the dashboard provides billed revenue trends for a specified date range. You can view the trends by a specified date aggregation—such as day, month-over-month, quarter-over-quarter, or year-over-year—to gain insight into billed revenue. Billed revenue trends information is available at an aggregate level or by offer visibility type: 
+ **Billing trends** – Provides a snapshot of gross revenue, seller net revenue, wholesale cost (if applicable), and refunds over time for the selected date range from the date aggregation filter. 
+ **Billing trend by offer visibility** – Provides a snapshot of offer count and gross revenue by offer visibility type over time across [private offers](https://docs.aws.amazon.com/marketplace/latest/userguide/private-offers-overview.html), public offers (or self-service), and enterprise programs.

## Section 5: Breakdowns
<a name="section-4-breakdowns"></a>

This section of the dashboard provides you with key metrics about your business across subscribers, seller of records, subscriber geography, and product title. You can filter by gross revenue, payer count, subscriber count, gross refund, listing fee, seller net revenue, and wholesale cost.

## Section 6: Granular data
<a name="section-5-new-product-subscribers"></a>

This section of the dashboard shows all billed sales, including the total amount that AWS bills to customers for hourly, annual, or monthly usage of your products. AWS bills customers using the following three frequencies:
+ Date of subscription acceptance (upfront billing)
+ Custom payment schedule (private offers built by flexible payment scheduler)
+ Metered usage on the second and third day of the month for the prior month’s usage

**Note**  
Invoices created before April 1, 2021 might not have an associated agreement ID, offer ID, subscriber AWS account ID, or subscriber company name.

Customer charges display in this granular data section 24 hours after the customer has been billed. For example, if a customer was charged on November 3, then the dashboard reports this invoice on November 4. For more information about how to export and download data from a Quick table, see [Exporting data from visuals](https://docs.aws.amazon.com/quicksight/latest/user/exporting-data.html) in the *Quick User Guide*.

### Granular data descriptions
<a name="billed-revenue-dashboard-granular-data"></a>


| Column | Description | 
| --- | --- | 
| Invoice date | The date the customer was billed for the product subscription. | 
| Payment due date | The payment due date in the format of YYYY-MM-DD. | 
| Payment terms | The customer's AWS invoice payment terms. | 
| Invoice ID | The AWS ID assigned to the AWS invoice where charges were billed. | 
| Listing fee invoice ID | When an AWS Marketplace subscription is transacted through AWS EMEA SARL, Japan or Australia legal entities (seller of record), the operator for the sale is required to charge the seller a value-added tax (VAT) on the seller listing fee and given a tax compliant invoice. For applicable transactions, the invoice ID for the VAT assessed on the listing fee is different than the software or product subscription invoice ID. Transactions from AWS, Inc. have a value of "Missing\_listing\_fee\_invoice\_id" because the listing fee invoice ID is not applicable.  | 
| Wholesale invoice ID | The AWS ID assigned to the non-payable invoice that represents sale between ISV and Channel Partner in a Channel Partner Private offer (CPPO). For public offers and Marketplace Private offers (MPOs) this field will be 'Not applicable'. | 
| Distribution invoice ID | The AWS ID assigned to the invoice that represents the sale between the independent software vendor (ISV) and the distributor in a distribution transaction. If more than one distribution invoice applies, the IDs are separated by commas. For all other transactions, this field is not applicable. | 
| Distribution invoice date | The date of the distribution invoice. This field is empty for transactions without a distribution invoice. | 
| Distribution invoice due date | The payment due date of the distribution invoice. This field is empty for transactions without a distribution invoice. | 
| Seller issued invoice ID | An invoice issued by the Seller to AWS. | 
| Seller issued invoice variant | The kind of invoice that corresponds to the invoice\_id column. Possible values include:<br />+  PURCHASE: An invoice from the seller of record to the end buyer. <br />+  RESALE: An invoice from the ISV to the channel partner to pay the wholesale amount. <br />+  LISTING\_FEE: An invoice from AWS to the ISV to pay the listing fee <br />+  TAX\_VAT: An invoice from the seller to AWS, to pay the Deemed VAT.  | 
| Subscriber company name | The name of the account that subscribed to the product. | 
| Subscriber AWS account ID | The ID of the account that subscribed to the product. | 
| Subscriber email domain | The email domain associated with the account that subscribed to the product. For example, if the email address is liu-jie@example.com, the entry is example.com. | 
| Subscriber city | The billing address city associated with the account that subscribed to the product. | 
| Subscriber state or region | The billing address state associated with the account subscribed to the product. | 
| Subscriber country | The billing address country associated with the account that subscribed to the product.  | 
| Subscriber postal code | The billing address postal code associated with the account that subscribed to the product. | 
| Product title | The title of the product. | 
| Offer name | The seller-defined name of the offer. | 
| Offer ID | The identifier for the offer that the buyer signed.  | 
| Offer visibility | Whether the offer is a public, private, or enterprise contract offer. | 
| Offer Set ID | The identifier for the offer set associated with the offer. | 
| Agreement ID | A unique agreement data feed reference for the agreement signed between a proposer and an accepter to start using a product.  | 
| Agreement start date | The date that the customer's product subscription starts, formatted as MM-DD-YYYY. This date could be different than acceptance date if this is a future dated agreement. | 
| Agreement acceptance date | The date when the customer subscribed to the product, formatted as MM-DD-YYYY. | 
| Agreement end date | The date when the contract expires, formatted as MM-DD-YYYY. For metered/pay-as-you-go subscriptions, this date is set to JAN-1-9999. | 
| Agreement Term Types | The types of terms associated with and accepted by the acceptor during agreement creation. | 
| Usage period end date | The end date of the product usage period. | 
| Usage period start date | The start date of the product usage period. | 
| Disbursement status | A status associated with an invoice to confirm that AWS has disbursed no funds, partial or all funds to your bank account. Possible statuses are: Disbursed, Partially disbursed, Failed, Not disbursed.  | 
| Disbursement date | The date AWS initiated disbursement to the seller’s bank. | 
| Disbursement reference number | For disbursements, the Disbursement Reference Number is generated by AWS upon creating each disbursement request. The Disbursement Reference Number can be used to correlate seller bank-provided deposit notifications and reports to invoices in AWS Marketplace reports. | 
| Disburse bank trace ID | For disbursements, the trace ID is assigned by the bank. The disburse bank trace ID can be used to correlate seller bank-provided deposit notifications and reports to invoices in AWS Marketplace reports.  | 
| Gross revenue | The amount that is billed to the customer for the usage or monthly fees of the product. | 
| Gross refund | The total amount of the subscription cost refunded to customers if any refunds were processed during the data coverage period.  | 
| Listing fee | The AWS Marketplace fee amount to be deducted from the billed amount. | 
| Listing fee refund | The portion of the AWS Marketplace fee refunded if any refunds were processed during the data coverage period. | 
| Listing fee percentage | The AWS Marketplace fee percentage to be deducted from the billed amount. | 
| Seller tax share | The total amount of US sales and use tax billed for this transaction. | 
| Seller tax share refund | The total amount of US sales and use tax refunded for this transaction if a refund was processed. | 
| AWS tax share | The total amount of US sales and use tax billed for this transaction on behalf of the seller.  | 
| AWS tax share refund | The total amount of US sales and use tax refunded for this transaction if a refund was processed, when such taxes were collected on behalf of the seller. | 
| Wholesale cost | For channel partner private offers only. The cost of goods to a reseller. For example, what a reseller pays a manufacturer when they sell a manufacturer's product. The wholesale cost is the list price multiplied by the discount percentage.  | 
| Wholesale cost refund | For channel partner private offers only. The refunded cost of goods from a reseller. | 
| Wholesale seller tax sahre | The tax on the sale between ISV and Channel Partner in a Channel Partner Private offer (CPPO) where the seller is tax liable. For public offers and Marketplace Private offers (MPPOs) this field will be 'Not applicable'. | 
| Wholesale seller tax share refund | The refund on tax on the sale between ISV and Channel Partner in a Channel Partner Private offer (CPPO) where the seller is liable. For public offers and Marketplace Private offers (MPPOs) this field will be 'Not applicable'. | 
| Wholesale other seller tax share | The tax on the sale between ISV and Channel Partner in a Channel Partner Private offer (CPPO) where the seller is tax liable. This field is populated when the other seller involved in the transaction is liable. For public offers and Marketplace Private offers (MPPOs) this field will be 'Not applicable'. | 
| Wholesale other seller tax share refund | The refund on tax on the sale between ISV and Channel Partner in a Channel Partner Private offer (CPPO) where the seller is liable. This field is populated when the other seller involved in the transaction is liable. For public offers and Marketplace Private offers (MPPOs) this field will be 'Not applicable'. | 
| Wholesale AWS tax share | The tax on the sale between ISV and Channel Partner in a Channel Partner Private offer (CPPO) where AWS is tax liable. For public offers and Marketplace Private offers (MPPOs) this field will be 'Not applicable'. | 
| Wholesale AWS tax share refund | The refund on tax on the sale between ISV and Channel Partner in a Channel Partner Private offer (CPPO) where AWS is tax liable. For public offers and Marketplace Private offers (MPPOs) this field will be 'Not applicable'. | 
| Distribution cost | For distribution transactions only. The cost of goods to a distributor. For example, what a distributor pays a manufacturer when they distribute a manufacturer's product. | 
| Distribution cost refund | For distribution transactions only. The refunded cost of goods from a distributor. | 
| Distribution AWS tax share | The tax on the sale between the ISV and the distributor in a distribution transaction where AWS is tax liable, such as withholding tax deducted from the amount paid to the ISV. For all other transactions, this field is 0. | 
| Distribution AWS tax share refund | The refund on tax on the sale between the ISV and the distributor in a distribution transaction where AWS is tax liable. For all other transactions, this field is 0. | 
| Distribution seller tax share | The tax on the sale between the ISV and the distributor in a distribution transaction where the seller is tax liable. For all other transactions, this field is 0. | 
| Distribution seller tax share refund | The refund on tax on the sale between the ISV and the distributor in a distribution transaction where the seller is tax liable. For all other transactions, this field is 0. | 
| Distribution other seller tax share | The tax on the sale between the ISV and the distributor in a distribution transaction where another seller involved in the transaction is tax liable. For all other transactions, this field is 0. | 
| Distribution other seller tax share refund | The refund on tax on the sale between the ISV and the distributor in a distribution transaction where another seller involved in the transaction is tax liable. For all other transactions, this field is 0. | 
| Seller net revenue | The total amount billed for the transaction, net of AWS Marketplace fees, refunds, and US sales and use tax. | 
| Collected net revenue | The total amount AWS has successfully collected from the buyer for this transaction. | 
| Uncollected net revenue | The total amount AWS hasn't yet collected from the buyer for this transaction. | 
| Last collection date | The most recent date and time when AWS collected any payment from the buyer for this transaction. | 
| Currency | The currency of the transaction. For example, if the transaction is in US dollars, the entry is USD. | 
| Transaction reference ID | A unique identifier that represents the transaction, which you can use to correlate transactions across AWS Marketplace reports. | 
| AWS seller of record | An identifier of the business entity which facilitated the transaction. Possible values are as follows:<br />+  AWS\_INC: The identifier for AWS, Inc. (based in the United States) <br />+  AWS\_EUROPE: The identifier for AWS EMEA SARL (based in Luxembourg) <br />+  AWS AUSTRALIA: The identiﬁer for AWS Australia Pty Ltd <br />+  AWS\_JAPAN: The identifier for AWS Japan G.K. <br />+  AWS\_KOREA: The identifier for AWS Korea <br />+  AWS\_SBL: The identifier for Amazon AWS Serviços Brasil Ltda. (based in Brazil)  | 
| Resale authorization ID | The unique identifier for a registered opportunity. For distribution transactions, this field is not applicable. The value appears in Distribution authorization ID in the granular data. | 
| Distribution authorization ID | The unique identifier for the distribution authorization that the ISV granted the distributor, in a distribution transaction. For all other transactions, this field is not applicable. | 
| Resale authorization name | The unique name for a registered opportunity. For distribution transactions, this field is not applicable. The value appears in Distribution authorization name in the granular data. | 
| Distribution authorization name | The name of the distribution authorization, in a distribution transaction. For all other transactions, this field is not applicable. | 
| Resale authorization description | The ISV-defined description for a registered opportunity. For distribution transactions, this field is not applicable. The value appears in Distribution authorization description in the granular data. | 
| Distribution authorization description | The description of the distribution authorization, in a distribution transaction. If the authorization has no description, or for all other transactions, this field is not applicable. | 
| Resale company name | The name of the account that purchased a product or service at wholesale cost from an ISV to resell to a customer. For distribution transactions, this field is not applicable. The value appears in Distributor company name in the granular data. | 
| Distributor company name | The name of the distributor account that resold the product, in a distribution transaction. If the name isn't available, this field shows Not available. For all other transactions, this field is not applicable. | 
| Distributor AWS account ID | The ID of the distributor account that resold the product, in a distribution transaction. For all other transactions, this field is not applicable. | 
| Payer AWS account ID | The ID of the account that purchased a product or service at wholesale cost from an ISV to resell to a customer.  | 
| Payer email domain | The email domain that is associated with the account that the charges are billed to. For example, if the email address is liu-jie@example.com, the entry is example.com. | 
| Payer city | The billing address city associated with the account that charges are billed to. | 
| Payer state or region | The billing address state associated with the account that the charges are billed to. | 
| Payer country | The two-character country code associated with the account that the charges are billed to. | 
| Payer postal code | The billing address postal code associated with the account that the charges are billed to. | 
| ISV account ID | The identifier of the product or service owner. | 
| ISV company name | The business name of the product or service owner. | 
| Product ID | If a mapping is available, this column shows the product's legacy ID, such as a globally unique identifier (GUID). Otherwise, it shows the AWS Marketplace product ID, such as `prod-o4grxfafcxxxx`. If neither ID is available, it shows `Not provided`. | 
| Disbursed net revenue | The total amount for the transaction disbursed to the seller. If the amount does not equal the "seller net revenue", then this is a partial payment. | 
| Undisbursed net revenue | The total amount of the transaction not disbursed to the seller. If the amount is anything other than zero, a remaining balance is owed by the customer. | 