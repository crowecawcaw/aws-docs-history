

# Taxes

With AWS App Monetization, you are the seller of record for every transaction. AWS App Monetization calculates the applicable tax at the point of sale and applies it to the invoice, which is issued in your name. The buyer pays the tax with the product charge, and both go to your payout account. As the seller of record, you are responsible for your own tax compliance: you own tax registration, filing, and remittance in every jurisdiction where you have an obligation.

AWS App Monetization calculates and applies tax on invoices only in jurisdictions where your business profile shows a tax registration. Where you have no registration, invoices to buyers there show no tax. Whether you need to register in a jurisdiction is your responsibility as the seller of record.

The following table shows who does what for tax on your sales.


| Task | AWS App Monetization | You | Your buyer | 
| --- | --- | --- | --- | 
| Tax registrations | Checks the format of each registration number | Decide where you have tax obligations, register, add the registrations to your business profile, and keep them current |  | 
| Product tax codes | Applies the code to each charge | Map a product tax code to each charge type during seller onboarding |  | 
| Checkout details |  | Pass the buyer's billing address and buyer type at checkout | Enters an accurate billing address, and chooses to buy as a business when buying for a business | 
| Tax calculation | Calculates tax on each charge where you're registered, and notifies you before changing how tax is calculated | Determine whether the calculation is appropriate for your use case, and any tax due where AWS App Monetization doesn't calculate tax | Accounts for the tax when the invoice shows Reverse charge | 
| Invoices and credit notes | Issues invoices and credit notes in your name, emails and stores them, and reverses the tax when a full refund is issued | Retain the records your tax obligations require, and provide a tax invoice when a buyer needs one |  | 
| Filing and remittance | Doesn't register, file, or remit tax on your behalf | File returns and remit the tax that you collect |  | 
| Incorrect tax | Investigates calculation errors that you report to Support, and corrects future charges | Correct the tax with tax authorities and buyers |  | 

These responsibilities are set out in the [AWS Service Terms](https://aws.amazon.com/service-terms/).

**Important**  
AWS App Monetization calculates tax at the point of sale, but it does not register, file, or remit tax on your behalf. For example, if you have transactions in 15 US states, you might have 15 tax filing obligations that you must meet. You are responsible for determining your tax obligations.

We recommend that you consult a tax professional to understand your obligations before you go live.

You are responsible for retaining the invoices and records that your tax obligations require.

**Topics**
+ [Tax registrations](tax-registrations.md)
+ [Product tax codes](product-tax-codes.md)
+ [Tax calculation](tax-calculation.md)
+ [Tax on invoices](tax-on-invoices.md)
+ [Tax on refunds and disputes](tax-on-refunds.md)
+ [Help your customers with tax questions](tax-help.md)
+ [Countries and territories where tax is calculated](countries-where-tax-calculated.md)
+ [Tax reports](tax-reports.md)