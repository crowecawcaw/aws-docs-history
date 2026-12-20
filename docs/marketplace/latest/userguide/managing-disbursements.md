

# Managing disbursements

After completing your initial disbursement setup during registration, you can manage your disbursement preferences, add multiple currencies, and monitor your payment history. For initial setup instructions, see [Set disbursement preferences](set-disbursement-preferences.md). 

## Modifying disbursement methods
<a name="modifying-disbursement-methods"></a>

You can update your existing disbursement methods or add new ones at any time:

**To modify disbursement methods**

1. Sign in to AWS Partner Central at [https://us-east-1.console.aws.amazon.com/partnercentral/home](https://us-east-1.console.aws.amazon.com/partnercentral/home). In the left navigation pane, under **Settings**, choose **Disbursements**.

1. In the **Bank accounts** table, select the bank account.

1. Choose **Actions**, and then choose **Update disbursement method**. If the bank account doesn't have a disbursement method yet, choose **Add disbursement method** instead.

1. To add currencies, choose them for **Currency**. To change your schedule, choose **Change** under **Disbursement schedule**, and then choose a new schedule. The new schedule applies to all your bank accounts and currencies.

1. Choose **Update disbursement method** or **Add disbursement method**, the same option that you chose in step 3.

**To move currencies to another bank account**

1. On the **Disbursements** page, in the **Bank accounts** table, select the bank account that receives the currencies.

1. Choose **Actions**, and then choose **Move currencies**.

1. For **Currencies**, choose the currencies to move.

1. Under **Bank accounts**, choose the bank account to move them to. A bank account that can't receive all the chosen currencies is unavailable.

1. Choose **Move currencies**. Your disbursement schedule doesn't change.

**Note**  
You need at least two bank accounts to move currencies. If you have only one, add another bank account first.

You can't edit a bank account after you add it. To change bank details, add the new bank account, move your currencies to it, and then delete the old account.

**To delete a bank account**

1. Move the bank account's currencies to another bank account. You can't delete a bank account that has disbursement methods.

1. In the **Bank accounts** table, select the bank account. Choose **Actions**, and then choose **Delete bank account**.

1. Type **confirm**, and then choose **Delete**.

**Note**  
Deleting a bank account also deletes its billing address, billing contacts, tax addresses, and tags. You can't undo this action. If the bank account is the default payment method in the AWS Billing and Cost Management console, set another payment method as the default there first.

## Currency restrictions and available currencies
<a name="currency-restrictions-and-options"></a>

AWS Marketplace supports disbursements in multiple currencies, but certain restrictions apply based on your bank account type:
+ **US-based ACH accounts** – Can only receive payments in USD
+ **SWIFT bank accounts** – Required for non-USD disbursements and optional for USD
+ **Multiple currencies** – Can be assigned to a single bank account where supported
+ **IFSC bank accounts** – Required for INR disbursements (for sellers in India only)

Available currencies for disbursements include:
+ United States dollar (USD)
+ Euro (EUR)
+ British pound (GBP)
+ Australian dollar (AUD)
+ Japanese yen (JPY)
+ Canadian dollar (CAD)
+ Singapore dollar (SGD)
+ New Zealand dollar (NZD)
+ Indian rupee (INR) – For sellers in India only

## Disbursement timing and processing
<a name="disbursement-timing"></a>

AWS disburses payments using the following schedule:
+ **Daily disbursements** – Occur when funds become available. You must have a positive balance to receive disbursements.
+ **Monthly disbursements** – Occur on the day of the month you specify (1-28).
+ **Custom frequency disbursements** occur every 2 to 14 days, as you choose. The schedule starts over at the beginning of each month.

Your schedule applies to all your bank accounts and currencies.

Payment processing details:
+ Payments take approximately 1-2 business days to arrive in your bank account following the disbursement date
+ Funds are disbursed only after they are collected from the customer
+ The disbursement dashboard is updated 3-5 days after the disbursement
+ AWS disburses payments using Automated Clearing House (ACH) transfer or SWIFT transfer

## Disbursement management options
<a name="disbursement-management-options"></a>

AWS Marketplace provides several options for managing your disbursements:
+ **Multiple disbursement methods** – You can set up different disbursement methods for different currencies
+ **Schedule adjustments** let you change between daily, monthly, and custom frequency disbursements, or change the day of the month. A new schedule applies to all your bank accounts and currencies.
+ **Currency management** lets you add currencies to a bank account or move them to another bank account.
+ **Disbursement thresholds** – Set minimum amounts that must accumulate before payments are disbursed

## Best practices for managing disbursements
<a name="disbursement-best-practices"></a>

Consider these best practices when managing your disbursement preferences:
+ Choose a disbursement schedule that aligns with your business's cash flow needs.
+ Set appropriate threshold amounts to minimize transaction fees. For international wire transfers, consider setting higher thresholds to offset wire transfer fees.
+ If you expect high sales volume, more frequent disbursements may be beneficial.
+ If you expect lower sales volume, less frequent disbursements may be more cost-effective.
+ Review your disbursement history regularly to ensure payments are being processed as expected.
+ If your bank details change, add the new bank account and move your currencies to it before you delete the old one. This helps you avoid payment delays.

## Multi-currency disbursement details
<a name="multi-currency-disbursement-details"></a>

When you create a private offer, you must configure appropriate disbursement preferences and banking arrangements for each currency you plan to support.

### Bank account requirements
<a name="bank-account-requirements"></a>

Before creating offers in non-USD currencies, you must:
+ Set up a bank account that can receive disbursements in the target currency
+ Configure disbursement preferences for each currency in your seller account
+ Ensure your bank supports SWIFT transfers for international currencies

**Important**  
Currency selection is only available if you have configured disbursement preferences for that currency. You must set up the appropriate bank account before creating offers in non-USD currencies.

### Disbursement process for multi-currency offers
<a name="disbursement-process"></a>

Disbursements for multi-currency private offers work as follows:
+ You receive disbursements in the same currency as the private offer
+ Listing fees are deducted in the offer currency
+ Disbursement timing may vary depending on the currency and banking requirements
+ For channel partner offers, both the ISV and channel partner receive disbursements in the offer currency