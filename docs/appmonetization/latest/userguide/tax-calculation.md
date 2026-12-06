

# Tax calculation

This chapter explains how AWS App Monetization calculates tax, which taxes are supported, and what isn't supported.

**Topics**
+ [How tax is calculated](#tax-calculation-how)
+ [Tax on subscriptions](#tax-calculation-subscriptions)
+ [Supported taxes](#tax-calculation-supported)
+ [What isn't supported](#tax-calculation-unsupported)
+ [Business buyers](#tax-calculation-business-buyers)

## How tax is calculated
<a name="tax-calculation-how"></a>

AWS App Monetization calculates tax for each charge from the following information.


| Information | Where it comes from | 
| --- | --- | 
| Buyer's location | The billing address the buyer enters at checkout | 
| Buyer type | Whether the buyer checks out as a business or as an individual | 
| Your tax registrations | Your business profile | 
| Product tax code | The code you map to each charge type, such as a plan, usage, or a one-time payment, during seller onboarding. For more information, see [Product tax codes](product-tax-codes.md). | 

For example, if you're registered in Texas, invoices to buyers in Texas would include Sales Tax.

Tax is calculated on every charge, using the product tax code for its charge type. Amounts are in US dollars.

Tax is calculated from the information that you and your buyers provide.

## Tax on subscriptions
<a name="tax-calculation-subscriptions"></a>

Tax is calculated on each billing period's charge, using the buyer's billing address and buyer type at the time of the charge. A new billing address applies to later charges. Invoices already issued don't change.

## Supported taxes
<a name="tax-calculation-supported"></a>


| Tax | Calculated for | 
| --- | --- | 
| US sales tax | Buyers in US states where you're registered | 
| VAT, GST, and similar taxes | Buyers in the other countries where you're registered. The invoice names the tax, such as VAT, GST, or JCT. | 
| Reverse charge | Business buyers in jurisdictions that use reverse charge | 

## What isn't supported
<a name="tax-calculation-unsupported"></a>


| Not supported | What this means for you | 
| --- | --- | 
| Tax exemptions, such as exemption certificates | Tax is charged as calculated. Buyers can't claim an exemption at checkout. | 
| Other taxes, such as income tax, withholding tax, and digital services tax | Determine any obligation with your tax professional. | 
| Filing returns and remitting tax | You file and remit the tax that you collect. | 
| Verifying tax registrations | AWS App Monetization doesn't confirm tax registrations with tax authorities. You are responsible for the accuracy of the registrations you provide. | 
| Partial refunds | Refunds cover the full invoice amount, so tax is never reversed in part. | 
| Invoices in other languages | Invoices are in English. | 

## Business buyers
<a name="tax-calculation-business-buyers"></a>

A buyer who checks out as a business can also enter a tax registration number, such as a VAT or GST number. In jurisdictions that use reverse charge, the business buyer accounts for the tax, and the invoice shows Reverse charge instead of a tax amount.