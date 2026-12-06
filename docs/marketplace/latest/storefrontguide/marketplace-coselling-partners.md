

# Co-selling and partners

Use these pages to work on co-selling opportunities and to let channel partners resell your products.

This page applies to seller accounts.

**Topics**
+ [Managing co-selling opportunities](#managing-co-selling-opportunities)
+ [Selling authorizations](#resale-authorizations)
+ [Channel partner private offers (CPPO)](#channel-partner-private-offers)
+ [Custom payment schedules](custom-payment-schedules.md)
+ [Recruiting channel partners with campaigns](isv-campaigns.md)

## Managing co-selling opportunities
<a name="managing-co-selling-opportunities"></a>

On the Co-Selling Opportunities page, you can track and update your co-selling opportunities. The page shows all of them as a pipeline.

### To view opportunities
<a name="managing-co-selling-opportunities-view"></a>

1. In your connected account, choose **Co-Selling Opportunities**.

1. The opportunities table has these columns:
   + Source
   + Status
   + Stage
   + Opportunity ID
   + Customer Company Name
   + Project Title

1. To filter, use the All Opportunities list. The Source column shows whether AWS or a partner started the opportunity.

1. You can use these filters:
   + Search
   + All Opportunities dropdown
   + Sync
   + Refresh

1. Status values are: Pending Submission, Submitted, and Approved.

### To view additional details
<a name="managing-co-selling-opportunities-details"></a>

The opportunity detail view includes the following:
+ **Activity history** – A timeline of stage changes and updates.
+ **AWS feedback** – Comments or guidance from AWS for accepted opportunities.
+ **Related offers** – Private offers that you created for this opportunity.
+ **Contacts** – The customer and AWS contacts for the opportunity.

### Opportunity pipeline
<a name="managing-co-selling-opportunities-pipeline"></a>

The pipeline summary on the **Co-Selling Opportunities** page shows these cards:
+ All Opportunities
+ AWS Originated
+ Partner Originated
+ Estimated pipeline revenue
+ WIN rate
+ Validation rate

### Notes
<a name="managing-co-selling-opportunities-notes"></a>
+ Opportunities that sync with AWS Partner Customer Engagement (ACE) follow the AWS co-selling rules. To see who can take part, check your partner agreement.
+ Opportunities that you receive from AWS might include referral benefits or technical support offers.
+ Archiving an opportunity removes it from the active view but keeps it for reporting.

### Related topics
<a name="managing-co-selling-opportunities-related"></a>
+ [AWS ACE connector](connector-aws-ace.md)

## Selling authorizations
<a name="resale-authorizations"></a>

With a selling authorization, a channel partner (reseller) can sell your product on AWS Marketplace through a Channel Partner Private Offer (CPPO). You choose the resellers, the product, and the wholesale price or discount. You also choose how long the authorization lasts and, if you want, which buyers it covers. The reseller then makes private offers for buyers on your terms.

The **Selling Authorizations** tab on the Offers page has 2 views. **Selling authorizations created** lists the authorizations that you gave to resellers. **Selling authorizations received** lists the authorizations that other sellers gave to you as a reseller, and appears when channel partner offers are turned on for your organization.

### To create a selling authorization
<a name="resale-authorizations-create-selling-authorization"></a>

1. On the **Selling Authorizations** tab, choose the create action. The **Create Selling Authorization** form opens.

1. Fill in the following sections, then choose **Review Selling Authorization**.

1. On the review page, check the details. To save without releasing, choose **Create Draft**. The reseller can't use a draft yet. To create and release it, choose **Create Selling Authorization**. **Previous** returns to the form. The message "Selling Authorization Created" confirms it.

**Details**
+ **Selling authorization name** – Required.
+ **Selling authorization description** – Required.

**Resellers**
+ **Reseller(s) info** – Required. Choose one or more resellers. Each pair of reseller and product gets its own selling authorization.

**Discounts & Products**
+ **Discount type** – Required. With **Percentage discount**, the reseller gets your public price minus a percentage. With **Individual pricing**, you set each wholesale price. With **Flexible payment schedule**, the buyer pays for a fixed number of units in installments. For more information about payment schedules, see [Custom payment schedules](custom-payment-schedules.md). You can't change the discount type after you create the authorization, even on a draft.
+ **Percentage discount (%)** – For Percentage discount: the discount from the public price.
+ **Your Product(s) Info** – Required. Choose the product to authorize.
+ **Currency** – For software as a service (SaaS) Contract products without usage dimensions. The currency that resellers can use in their offers.

The pricing fields that follow depend on the product and the discount type you selected:
+ A **Contract durations** card appears for Amazon Machine Image (AMI) and SaaS Contract products. Choose how long the contract lasts for the buyer.
+ With **Individual pricing**, you enter a wholesale price for each dimension. With **Percentage discount**, the prices are shown but can't be edited.
+ With **Flexible payment schedule**, you enter units for each dimension and set up a payment schedule. This option isn't available for SaaS Subscription products.

For SaaS Contract products with usage dimensions, an **Additional usage** section sets the wholesale usage prices.

**Selling authorization duration**

Under **Selling authorization time length**, choose how long the resellers are authorized to create offers with these discounts:
+ **Single use** – The reseller can create one offer from it, up to the **End Date** you choose.
+ **Specific time duration** – Valid until the **End Date** you choose.
+ **No set time duration** – Valid until you deactivate it.

With **Flexible payment schedule**, you can select only **Single use**. The **End Date** must be before all the invoice dates in the payment schedule.

**Buyer(s)**
+ **Buyer account ID** – Optional. By default the authorization works for all buyers. To limit it, enter a buyer's 12-digit AWS account ID and choose **Add**, up to 24 accounts.

**Legal terms**
+ Buyer EULA (end user license agreement) – Required: **Public Offer EULA**, **Standard Contract for AWS Marketplace (SCMP)**, or **Custom EULA** (upload your own).
+ **Reseller agreement - optional**: **Reseller Contract for AWS Marketplace (RCMP)** or **Custom contract** (upload your own). The reseller agreement isn't visible to the buyer.

### To manage a created selling authorization
<a name="resale-authorizations-manage-created-selling-authorization"></a>

The **Selling authorizations created** view has **All**, **Draft**, **Active**, and **Inactive** sub-tabs, with **Search**, **Refresh**, and **Export**. Choose a row to open **Details**, which shows the authorization's details, pricing, and legal documents (choose **Download** to view a document as a PDF).
+ **Edit** – Shown for a **Draft**. Reopens the form. Finish with **Update Draft** or **Release Selling Authorization**. You can't change the resellers or discount type.
+ **Clone** – Shown for all authorizations. Opens the form pre-filled from this authorization.
+ **Deactivate** – Shown for an **Active** authorization. Stops the reseller from creating new offers. To confirm, choose **Deactivate** in the **Confirm Deactivation** dialog. The message "Selling authorization deactivated" confirms it, and the authorization shows **Restricted** on the **Inactive** sub-tab.

### To use a received selling authorization as a reseller
<a name="resale-authorizations-use-received-selling-authorization-as"></a>

1. On **Selling authorizations received**, note the name of the authorization and the seller who gave it to you. The list is view-only. You create the offer on the **Offers** tab.

1. Go to the **Offers** tab and start a new private offer. In the form, choose that seller under **Select ISV**, then the **Product**, then the authorization by name under **Select Selling Authorization**, and its **Selling Authorization Type**. Select the **Accept reseller contract** checkbox if it's shown.

1. Continue as for a regular private offer (see [Creating a private offer](marketplace-offers-agreements.md#creating-offers)).

## Channel partner private offers (CPPO)
<a name="channel-partner-private-offers"></a>

With a Channel Partner Private Offer (CPPO), you can resell the AWS Marketplace product of an independent software vendor (ISV) to the buyers that you choose. First, the ISV gives you a resale authorization. It appears as a selling authorization that you received. You then use it to create a private offer. You set the offer name, your price change, the dates, and any extra documents. Everything else comes from the selling authorization, and you can't change it. This includes the product, the wholesale prices, the currency, and the duration options. It also includes the end user license agreement (EULA), any default payment schedule, any fixed dimension quantities, and any targeted buyer accounts. To change any of these, contact the ISV.

### To view the selling authorizations you received
<a name="channel-partner-private-offers-view-selling-authorizations-received"></a>

Choose **Offers** in the left menu, then the **Selling Authorizations** tab. The page opens on **Selling authorizations created**. To see what you received, switch to **Selling authorizations received**. It appears when CPPO is turned on for your organization. The list is read-only and shows each authorization's name and ID, the product, the ISV, the status, and the expiration date, after which you can no longer create offers from it. **Refresh** reloads the list.

### To create a CPPO
<a name="channel-partner-private-offers-create-cppo"></a>

You create the offer from the **Offers** tab, not from the received list. Choose **Offers** on the left menu, and start a new private offer. The same 4-step wizard as any private offer opens. For instructions on steps 1 and 4, see [Creating a private offer](marketplace-offers-agreements.md#creating-offers). The CPPO-specific choices are in steps 2 and 3. If the selling authorization comes with its own installment schedule, see [Custom payment schedules](custom-payment-schedules.md).

On the Private Offer step:

1. In **Select ISV**, choose the ISV instead of **Self**. You can search by name or AWS account ID.

1. In **Select Product**, choose the product. Only products from that ISV's authorizations are listed.

1. In **Select Selling Authorization**, choose the selling authorization to use, then its **Selling Authorization Type**: AMI or SaaS Contract.

1. When the authorization includes a reseller contract, select the acceptance checkbox (choose **View** to read the contract first). Buyers don't see this contract.

1. Enter the buyers.

1. (Optional) Select the flexible payment schedule check box. If the authorization already has a payment schedule, the check box is selected and locked.

### Pricing a CPPO
<a name="channel-partner-private-offers-price-cppo"></a>

The offer details step shows a **Price adjustment** card with the pricing options. **Markup** is the usual choice. Enter a **Markup percentage (%)**, which starts at 0. As you type, the pricing tables show the wholesale price plus your markup. **Fixed price** appears when the authorization has a payment schedule. Enter the **Fixed Amount** that the buyer pays in total. The console works out the markup from it. The buyer total can't be lower than the total owed to the ISV. A **Discount** option appears in the card, but you can't select it. A CPPO uses only a markup or a fixed price.

If your organization can use custom payment schedules, and the authorization has a payment schedule, you first choose a **Price adjustment method**. The choices are **Apply markup percentage** (the default) and **Customize payment schedule**.

### How the payment schedule works
<a name="channel-partner-private-offers-payment-schedule-work"></a>

The payment schedule table shows the payment to the ISV, the payment from the buyer, and the invoice date for each installment, with totals that include your margin. What you can edit depends on the setup:
+ Authorization carries a schedule, markup mode: the table is read-only. Each buyer amount is the ISV amount plus your markup.
+ Authorization carries a schedule, **Customize payment schedule**: you edit the buyer amount of each installment. The dates and the number of installments come from the authorization and can't be changed. The console checks the schedule as you leave each field ("Validating schedule…"). When it's valid, the console shows the markup that results ("Effective markup").
+ You selected the flexible payment schedule check box, and the authorization has no schedule. You enter the amounts and invoice dates yourself. Each date must be unique and within the contract or service period. The buyer total must be at least the ISV total, and at most one installment can be dated on or before the offer expiry date.

### To finish and submit the offer
<a name="channel-partner-private-offers-finish-submit-offer"></a>

Check or edit the **Offer Name** (required, pre-filled), and choose the buyer targeted offer type and dates where shown. You can upload additional documents: up to 5 PDF or TXT files, 10 MB each, which are combined with the ISV's EULA into one PDF. Set the **Offer expiry date** (required), which is the last day that the buyer can accept. Then choose **Review Offer**, check every value, and choose **Create Offer**. On success, "Offer was created successfully" appears and the offers list opens. If the offer can't be created, you stay on the review page with a message that explains why. Correct the values and submit again.

### After you submit a CPPO
<a name="channel-partner-private-offers-happens-after-submit"></a>

The offer appears on the **Offers** tab. It takes a few minutes to become active. The buyer gets the offer in AWS Marketplace and accepts it before the offer expiry date. The agreement then appears on the **Agreements** tab.

To replace or renew an active CPPO agreement for the same buyer, open the agreement and choose **Create agreement-based offer**. The button is there only while the agreement is active, and only for the SaaS Contract type. The new offer keeps the ISV, product, selling authorization, buyers, and reseller contract, and you can't change them.

### Messages you might see
<a name="channel-partner-private-offers-messages-may-see"></a>
+ "Please sync the account in order to see the Product name and Resale authorization name. Please consider Sync process is not instantly, it might take some minutes." – Appears on a CPPO offer's details before the product and authorization names load. The names appear after the account's data syncs with AWS Marketplace. Wait a few minutes, and then refresh the page.
+ "Please accept reseller contract for the selling authorization" – Appears when you continue without selecting the check box that accepts the reseller contract. Select it to go on.
+ "Agreement-based offer is available just for SaaS Contract" – Appears when AMI is chosen as the type for an agreement-based offer. Choose SaaS Contract instead.