

# Offers and agreements

Use AWS Marketplace Storefront to create AWS Marketplace private offers. You can also manage agreements, subscriptions, and metering for your connected account.

This page applies to seller accounts. For more information about buyer accounts, see [Buyer accounts](buyer-accounts.md).

**Topics**
+ [Creating a private offer](#creating-offers)
+ [Managing offers](#managing-offers)
+ [Private offer templates](private-offer-templates.md)
+ [Downloading offer PDFs](#downloading-offer-pdfs)
+ [Agreements and terms](#viewing-agreements)
+ [Agreement tags](agreement-tags.md)
+ [Viewing active subscriptions](#viewing-active-subscriptions)

## Creating a private offer
<a name="creating-offers"></a>

A private offer sells a product to specific buyers at terms that you agree on. The terms include custom prices, dates, payment schedule, and end user license agreement (EULA). You build one in a 4-step wizard. Only step 3 depends on the product type. To start, choose **Offers** on the left menu, and then choose the **Offers** tab. Choose **Create**. If templates are on, also choose **Offer**.

Before you start:
+ The product must be published with Limited or Public visibility.
+ You need each buyer's 12-digit AWS account ID.
+ A custom EULA must be ready as PDF or TXT files.
+ A flexible payment schedule needs the buyer's account to be on invoice terms with AWS.

### Step 1: Contract Metadata
<a name="creating-offers-step-1-contract-metadata"></a>

Metadata is key/value information that you store with the offer, such as a deal ID. The buyer doesn't see it. Choose **Add** to add a field, up to 10. Keys must be unique.
+ Fields from your account settings appear on their own, with locked keys. You must enter a value only for the fields that your settings mark as required.
+ Three keys get pickers instead of text boxes. **ACE Opportunity ID** searches your AWS Partner Customer Engagement (ACE) opportunities. **APN Solution ID** lets you choose one or more AWS Partner Network (APN) solutions. **Storefront Order ID** searches storefront orders.

### Step 2: Product and buyers
<a name="creating-offers-step-2-product-buyers"></a>
+ **Select ISV** – Keep **Self** for your own products, or choose another independent software vendor (ISV) to resell their product through a channel partner selling authorization. If you choose another ISV, the form adds **Select Selling Authorization**, for the selling authorization to use, and **Selling Authorization Type**. If the ISV attached a reseller contract, the form also adds an **Accept reseller contract** checkbox with a **View** link. If the selling authorization targets one buyer, the buyer field is filled in and locked.
+ **Select Product** – Required. The list shows each product's title and product code.
+ **Buyer(s)** – Required. The buyers' 12-digit AWS account IDs, separated by commas, up to 24 accounts. AWS Marketplace Storefront adds your own account so that you can view the offer.
+ **Enable fixed units and allow buyers to pay for this product in installments.** – Select this checkbox to bill in installments (a flexible payment schedule) instead of upfront. This option works with every product type except software as a service (SaaS) Subscription products.

### Step 3: Offer details
<a name="creating-offers-step-3-offer-details"></a>

Every product type shares these parts:
+ A template picker at the top fills the form from a saved template, and **Save template** / **Update template** stores the settings for reuse. For more information about templates, see [Private offer templates](private-offer-templates.md).
+ **Offer Name** – Required. The buyer sees this name, so choose one that the buyer knows, such as the customer's company name or "Renewal". Don't include confidential or personal information.
+ **Additional Configuration**:
  + **I want to enable zero dollar pricing** – Allows prices of 0.
  + **This offer is renewal for an existing customer** – Marks a renewal. It asks for an **Acquisition Channel** (External or AWS Marketplace) and a **Pricing Model** (Contract, Usage, bring your own license (BYOL), or Free).
+ **End-user license agreement** – Choose **Public Offer EULA** (when the product has one), **Standard Contract for AWS Marketplace**, or **Custom EULA**. Custom EULA takes up to 5 PDF or TXT files of up to 10 MB each, combined into one PDF. An offer based on an existing agreement also offers **Legal terms for current agreement**.
+ **Offer expiry date** – Required. The last day the buyer can accept the offer. It must be in the future.

#### SaaS Contract
<a name="creating-offers-saas-contract"></a>

The buyer pays upfront, or in installments, for units or tiers over a service length.
+ **Service length** – Required. How long the buyer can use the dimensions sold in this offer: 1 month, 12 to 144 months in 12-month steps, or **Custom** with a number of months. Agreement-based offers show the agreement's dates and a service end date instead.
+ **Currency** – Shown when the product has no usage dimensions. The list shows only the currencies that the account allows.
+ **Choose the entitlement type you want to offer** (without a flexible payment schedule) – With **Buyer can choose one tier from multiple tiers offered**, the buyer chooses one package. With **Buyer can choose one or more options offered**, the buyer chooses a quantity for each dimension.
+ **Dimensions** – Choose each dimension and set its price for the service length (more than 0), or the included **Units** with a flexible payment schedule. The list shows only dimensions that the public offer prices above 0. **Add dimension** adds rows up to the product's dimension count.
+ **Create and add new dimension** – Defines a new dimension and adds it to the product permanently. A product can have up to 100 dimensions, 24 of them custom.
+ **Payment Schedule** (flexible payment schedule only) – Rows of **Payment** amount and **Invoice Date**, all dates in UTC. Invoice dates must be after today and within the service length. No two payments can share a date. Only one payment can be dated before the offer expiry date. **Total payment due from buyer** shows the sum.
+ **Auto generate schedule** – Opens the **Payment Schedule Generator**. Enter the total contract value, payment frequency (Monthly, Quarterly, Semi-annually, or Annually), number of payments, and first invoice date. The generator then creates the payment rows.
+ **Usage dimensions** (products with usage pricing) – The price per unit of usage beyond the contract. To fill prices in bulk, import a CSV with the headers Dimension and Price.

#### SaaS Subscription
<a name="creating-offers-saas-subscription"></a>

The buyer pays only for usage at the rates you set, from acceptance until the **Subscription end date**. After that, the buyer returns to your public prices. This product type doesn't support a flexible payment schedule. Enter a **Rate($)** for every dimension in **Manufacturer Public Price**. Each rate must be more than 0 unless zero dollar pricing is on. You can also import a CSV file with the headers Dimension and Price. You must enter a **Subscription end date** after the offer expiry date.

#### AMI
<a name="creating-offers-ami"></a>

You set hourly prices per instance type, and optionally a contract for a fixed duration.
+ **Contract duration** – **Hourly** (no fixed contract), **1 Year** through **12 Years**, or **Custom duration (in days)** from 1 to 4380. The contract starts when the buyer accepts.
+ **Usage duration** (without a flexible payment schedule) – The end date for your metered prices after the contract ends. It must be later than the offer expiry date plus the contract duration, and is preset to the earliest allowed date.
+ **Manufacturer Public Price** – One row per instance type: **Hourly Price($)**, plus the contract price for the chosen duration (or **Units** with a flexible payment schedule). **Auto fill (first row)** copies the first row's prices to every row, and **Import** fills prices from a CSV with the headers Dimension, P12M, and P1H.
+ **Payment Schedule** – Same rules as SaaS Contract, with invoice dates within the contract duration.

### Step 4: Review Offer
<a name="creating-offers-step-4-review-offer"></a>

The review page shows everything read-only. **Create Offer** publishes the offer so the buyer can accept it. **Create Draft** saves it on AWS as a draft that the buyer can't see. **Prev** goes back. **Cancel** leaves without creating anything. When you review an existing draft later, the buttons are **Edit Draft** and **Publish Draft**.

### After you submit the offer
<a name="creating-offers-happens-after-submit"></a>

The offer appears in the Offers list with one of the statuses in the following table. Processing usually takes a few minutes. **Refresh** updates the status.


| Status | What it means | 
| --- | --- | 
| Updating | AWS Marketplace is processing the offer. | 
| Active | The offer is published. Copy the offer link from the Offer ID and send it to the buyer. | 
| Draft | The draft was saved. The buyer can't see it. | 
| Offer Failed / Draft Failed | AWS Marketplace could not process it. Hold the pointer over the status to see why. | 
| Accepted | The buyer accepted the offer. The agreement appears on the Agreements tab. | 

**Important**  
Dimensions you created in the offer stay on the product permanently.

## Managing offers
<a name="managing-offers"></a>

In a seller account, use the **Offers** page to manage your private offers and the records around them. It has up to 4 tabs: **Offers**, **Offer Templates**, **Agreements**, and **Selling Authorizations**. The Offer Templates tab appears when offer templates are turned on for your organization. Each tab except Offers has its own page. Buyers create agreements when they accept offers. So the **Create new Agreement** button on the **Agreements** tab stays unavailable, with an **Upgrade plan** tooltip.

This page covers the **Offers** tab. The tab lists this account's private offers, their statuses, and the actions you can take on each offer.

### The Offers list
<a name="managing-offers-offers-list"></a>

The tab has 5 sub-tabs: **All**, **Draft**, **Published**, **Accepted**, and **Expired**. **All** shows every private offer, including ones that are still processing or that failed. **Draft** shows drafts saved on AWS that the buyer can't see. **Published** shows active offers that the buyer can accept. Offers that are **Updating**, **Offer Failed**, or **Draft Failed** appear only on **All**.


| Status | Meaning | 
| --- | --- | 
| Updating | AWS Marketplace is still processing the offer. Actions are unavailable until it finishes. | 
| Draft | Saved on AWS but not published. | 
| Active | Published. The buyer can accept it until it expires. | 
| Accepted | The buyer accepted it, and it's now an agreement. | 
| Expired | Past its expiration date, or canceled. It can no longer be accepted. | 
| Offer Failed | AWS Marketplace could not process the offer when publishing it. The status shows in red. To see the reason, pause on the status. | 
| Draft Failed | AWS Marketplace could not process the offer when saving it as a draft. The status shows in red. To see the reason, pause on the status. | 

The visible columns are **Offer ID**, **Offer name**, **Contract duration**, **Buyer ID**, **Created on**, **Expires on**, **Status**, **Renewal**, and **Actions**. To add more columns, use **Manage columns** on the column menu. You can add **Product name**, **Product ID**, **Subscription end date**, **Type**, **Service agreement**, and **Total contract value**.

The **Offer ID** cell carries the buyer's AWS Marketplace offer link. Choose the copy icon to copy it for the buyer, or choose the ID to open it. The cell stays empty while the offer is being processed.

Toolbar: **Search** filters the current sub-tab, **Refresh** reloads it, and **Export** downloads it as an Excel or CSV file. **Create** starts a new offer. For more information about the offer form, see [Creating a private offer](#creating-offers). When sync is turned on for your organization, **Sync** pulls the latest offers from AWS Marketplace and shows "Synchronizing offers. This process might take approximately 2 minutes."

### The Details panel
<a name="managing-offers-details-panel"></a>

Choose a row to open **Details**. It shows the offer's basic details, your **Metadata**, and the terms: service dates, pricing, and the payment schedule, depending on the offer. For an offer that could not be processed, the error from AWS Marketplace is shown under a **Reset** button. For SaaS Contract and SaaS Subscription offers, **Generate Buy with AWS URL** copies a Buy with AWS link for the offer.

### Available actions
<a name="managing-offers-actions-available"></a>

Use the row's actions menu (⋮) or the buttons at the top of the **Details** panel. You can't use the menu while the offer is **Updating**.


| Offer status | Actions | 
| --- | --- | 
| Offer Failed / Draft Failed | Modify expiration date, Cancel offer, and Reset and Edit Metadata in Details | 
| Draft | Review offer, and Edit Metadata in Details | 
| Active | Modify expiration date, Cancel offer, and Edit Metadata in Details | 
| Accepted | Download PDF, Modify expiration date, Cancel offer, and Edit Metadata in Details | 
| Expired | Modify expiration date, and Edit Metadata in Details | 

Public offers are listed for reference only. The menu notes "Can't cancel or modify public offer".

#### To review and publish a draft
<a name="managing-offers-review-publish-draft"></a>

1. On the draft's row, choose **Review offer**. The review page opens with the draft's details.

1. Choose **Edit Draft** to return to the offer form and make changes, or **Publish Draft** to publish it so the buyer can accept it. The message "Draft published successfully" (or "Draft updated successfully" after editing) confirms it.

#### To modify the expiration date
<a name="managing-offers-modify-expiration-date"></a>

1. Choose **Modify expiration date**. The dialog **Set the expiration details you want to modify** opens with the current expiry date filled in. Past dates can't be chosen.

1. Choose the new date, then choose **Modify expiration date**. The message "Offer updated successfully" confirms it. The offer shows **Updating** while AWS Marketplace applies the change. Choose **Refresh** to see the new **Expires on** date. **Close** leaves without changing anything.

#### To cancel an offer
<a name="managing-offers-cancel-offer"></a>

Choose **Cancel offer**. AWS Marketplace Storefront sends the request right away, with no confirmation step. The message "Offer cancel request submitted successfully" confirms it. The request sets the offer's expiration date to the recent past, so the offer expires right away. After AWS Marketplace processes the change, the offer shows **Expired**. Cancelling an Accepted offer doesn't cancel the buyer's existing agreement. It only stops further acceptance of the offer.

#### To download a PDF of an accepted offer
<a name="managing-offers-download-pdf-accepted-offer"></a>

1. Choose **Download PDF**. Under "What is included:", the dialog always lists **Offer Details**. Under "What you can include:", it lists **Metadata**, **EULA and Terms of Service**, and **Buyer Instructions**. Buyer Instructions is a guide for accepting the private offer.

1. Select the optional sections, then choose **Download**.

#### To edit an offer's metadata
<a name="managing-offers-edit-offer-s-metadata"></a>

1. In the **Details** panel, choose **Edit Metadata**.

1. Add, change, or remove fields. The rules are the same as Contract Metadata when creating an offer, and the buyer doesn't see them.

1. Choose **Update Metadata**. The message "Metadata was updated successfully" confirms it.

#### To reset a failed offer
<a name="managing-offers-reset-failed-offer"></a>

1. On the **All** sub-tab, find the offer with status **Offer Failed** or **Draft Failed**, and read the reason: pause on the status, or open **Details**.

1. Choose **Reset**. The message "Offer reset successful" confirms it, and the offer leaves the list.

1. Correct what the error described, then create the offer again.

You can reset only offers that AWS Marketplace couldn't process. You can't reset offers that AWS Marketplace accepted.

## Downloading offer PDFs
<a name="downloading-offer-pdfs"></a>

You can download a PDF of any private offer. Use it for your records, for internal approvals, or to share with buyers outside the AWS Marketplace console.

### To download an offer PDF
<a name="downloading-offer-pdfs-download"></a>

1. Choose **Download PDF** from the actions menu.

1. In the **Download PDF** dialog, **Offer Details** is always included, and you can't turn it off. It covers the overview, pricing and payment, and customer contact information.

1. Optionally choose **Metadata**, **EULA and Terms of Service**, or **Buyer Instructions**.

1. Choose **Download**.

### Use cases
<a name="downloading-offer-pdfs-use-cases"></a>
+ **Internal approval workflows** – Share the PDF with finance or legal teams before sending to the buyer.
+ **Record keeping** – Keep a copy of accepted offers for audits.
+ **Buyer communication** – Send the PDF to buyer contacts who might not have AWS Marketplace console access.

### Notes
<a name="downloading-offer-pdfs-notes"></a>
+ PDFs reflect the offer state at the time of download.
+ If the offer changes after you download it, the PDF is out of date. Download a new copy after changes.
+ You can make a PDF of an offer in any status.

### Related topics
<a name="downloading-offer-pdfs-related"></a>
+ [Creating a private offer](#creating-offers)

## Agreements and terms
<a name="viewing-agreements"></a>

When a buyer accepts one of your offers on AWS Marketplace, the acceptance creates an agreement. The **Agreements** tab is the record of those agreements. It lists every agreement for the account with its buyer, dates, pricing, and status. You don't create agreements here. Buyers create them when they accept offers. From an agreement, you can start a follow-up offer or edit your metadata on it.

To open it, choose **Offers** in the left menu, then the **Agreements** tab. The sub-tabs **All**, **Active**, and **Expired** show their counts in parentheses.

### The agreements list
<a name="viewing-agreements-agreements-list"></a>

Each row shows the agreement and offer IDs and the AWS account IDs of the seller (proposer) and buyer (acceptor). It also shows the offer and product names, the status, the acceptance, start, and end dates, and renewal information. The column menu shows more columns. The search box filters by agreement ID, offer ID, buyer account ID, or offer name, and results update shortly after you stop typing.

The toolbar also offers:
+ **Sync** – Pulls the latest agreements from AWS Marketplace. Choose **Sync Active**, **Sync Archived**, or **Sync Expired**. A notice confirms "This process might take approximately 2 minutes", and the list reloads when the sync finishes.
+ **Refresh** – Reloads the list.
+ **Export** – Downloads the agreements on the current sub-tab, filtered by your search, as **Excel (.xls)** or **CSV (.csv)**. The export has all matching agreements from every page.

An agreement's status is one of: Active, Expired, Terminated, Canceled, Replaced, Renewed, or Archived.

### Agreement details
<a name="viewing-agreements-agreement-details"></a>

Selecting a row opens the details panel. The panel shows the agreement's IDs, buyer, product, status, type, duration, dates, and EULA document. It also shows the auto renewal, purchase amount, AWS listing fee, net, and renewal, with your metadata and the accepted terms.

The accepted terms are the pricing and conditions that the buyer agreed to. They can include contract pricing with its dimensions and quantities. They can also include usage-based pricing, shown as **Additional usage fee outside of contract**. They can also include a fixed upfront price, a payment schedule, a free trial, legal terms, support terms, and validity and renewal terms.

Two buttons appear at the top when they apply:
+ **Create agreement-based offer** – Shown while the agreement is active, for SaaS Contract products (including contract with consumption), whether sold directly or through a channel partner. It opens a new offer for the same buyer, pre-filled from this agreement. Use it for renewals, upgrades, or add-ons.
+ **Edit Metadata** – Appears when you created the agreement's offer here. It edits your internal key/value notes on the offer.

### To create a renewal or upgrade offer
<a name="viewing-agreements-create-renewal-upgrade-offer"></a>

1. Open the active agreement's details and choose **Create agreement-based offer**. The Create Offer flow opens pre-filled with the buyer, product, metadata, and the current agreement's legal terms.

1. Adjust the pricing and dates. The offer's expiry date can't be after the agreement's service end date.

1. Choose **Review Offer**, then **Create Offer**.

For the form fields, see [Creating a private offer](#creating-offers).

## Viewing active subscriptions
<a name="viewing-active-subscriptions"></a>

Use the **Metering** section to see all active subscriptions with usage data for your metered products. **Metering** opens on the **Active Subscriptions** tab.

### To view active subscriptions
<a name="viewing-active-subscriptions-view"></a>

1. In your connected account, choose **Metering**.

1. The subscription list has the columns in the following table.


<table>
<thead>
  <tr><th>Column name</th></tr>
</thead>
<tbody>
  <tr><td>Agreement ID</td></tr>
  <tr><td>Offer ID</td></tr>
  <tr><td>Proposer ID</td></tr>
  <tr><td>Acceptor ID</td></tr>
  <tr><td>Offer Name</td></tr>
  <tr><td>Product Name</td></tr>
</tbody>
</table>


1. To find subscriptions, use the **Search** field and the tabs: **Active Subscriptions**, **All**, **Failed**, **Verified**, and **Scheduled**. Choose **\+ Add New** to add a metering record.

### Subscription detail view
<a name="viewing-active-subscriptions-detail"></a>

The following table describes what the detail view shows.


| Section | Information | 
| --- | --- | 
| Overview | Subscription ID, buyer, product, status, dates | 
| Usage | Current period usage by dimension | 
| Metering history | Previous submissions with timestamps and amounts | 
| Billing | Invoiced amounts and payment status | 

### Notes
<a name="viewing-active-subscriptions-notes"></a>
+ Active subscriptions show live data from AWS Marketplace Metering Service.
+ Usage data updates each time your application or scheduled metering sends records.
+ If the buyer cancels a subscription, it stays in the list with a "Cancelled" status.

### Related topics
<a name="viewing-active-subscriptions-related"></a>
+ [Scheduled and recurring metering](metering.md#managing-scheduled-metering)
+ [Agreements and terms](#viewing-agreements)