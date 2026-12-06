

# Creating the private offer

**Who:** Seller

You answer the approved request with a private offer. You create it in AWS Marketplace Storefront, which calls the AWS Marketplace Catalog API, so this is a real Marketplace offer.

## Open the offer list
<a name="connector-servicenow-open-offer-list"></a>

1. In Storefront, use the left navigation. **Products** lists your catalog, including the product the buyer asked for on the storefront.

1. In the left navigation, choose **Offers**. The **Offers** tab lists your existing offers (tabs: **All**, **Draft**, **Published**, **Accepted**, **Expired**).

1. In the top-right corner, choose **Create**.

The private offer wizard covers who the offer is for, what it prices, and how long the buyer has to accept it.

## Step 1: Contract Metadata
<a name="connector-servicenow-step-1-contract-metadata"></a>

1. The **Contract Metadata** panel shows 2 optional keys: **ACE Opportunity ID** (value: **Search Opportunities**) and **APN Solution ID** (value: **No Solutions Selected**). In this example both are left empty.

1. Choose **Next**.

## Step 2: Create Private Offer (who the offer is for)
<a name="connector-servicenow-step-2-create-private-offer"></a>


| Field | What to do | 
| --- | --- | 
| Select ISV | In this example, Select ISV is Self. | 
| Select Product\* | Pick the same product the buyer requested on the storefront. (Private offers aren't supported for discontinued products.) | 
| Buyer(s), AWS account ID(s) | Enter the buyer's AWS account ID exactly as it came through on the request (the Aws Account Id on the ticket, or the account ID in the approval email). The offer is extended to that account only. (Up to 24 account IDs; your own account ID is added automatically to view the offer.) | 
| Flexible payment schedule | In this example, Enable fixed units and allow buyers to pay for this product in installments. is cleared. | 

Choose **Next**.

## Step 3: Offer details (what it prices)
<a name="connector-servicenow-step-3-offer-details-prices"></a>

1. **Search Template - optional**: in this example, it shows **Select an option**.

1. Under **Offer metadata**, in **Offer Name**, replace the default name (**offer-***product name*) with a name that contains the order ID from the approval email, for example *Example offer ORDER-ID: order-ID*. The order ID in the name is the link back to the ServiceNow ticket.

   *(150 character limit. Don't use any personally identifiable data, for example first/last name, phone number, address.)*

   Under the name, **Product**, **Product Id**, **Buyer account ID(s)**, and **Flexible payment schedule** (**No**) are shown read-only. Check that they match the request.

1. Under **Service dates** → **Service length**, choose the term, for example **1 Month**.

1. **Currency** shows **US Dollar \| USD ($)**.

1. Under **Dimensions** → **Choose the entitlement type you want to offer**, choose **Buyer can choose one tier from multiple tiers offered** (you offer several tiers and the buyer picks exactly one). The other option is **Buyer can choose one or more options offered**.

1. In the dimension row, pick the dimension in **Name** (for example, *Date Period*; **Description** and **API Name** fill in), then enter its price in **Price $**. Each tier gets its own price. In this example the product exposes one dimension, priced at *0*.

Then set the remaining offer options:

1. Under **Additional Configuration**:
   + **I want to enable zero dollar pricing**, selected in this example, on purpose, so the acceptance is real but nothing is billed.
   + **This offer is renewal for an existing customer**, cleared in this example.

1. Under **End-user license agreement** → **EULA version**, choose the EULA (in this example, **Standard Contract for AWS Marketplace**; the other options are **Public Offer EULA** and **Custom EULA**).

1. Under **Offer expiration** → **Offer expiry date**, set the date by which the buyer must accept, for example *30 days out*. (*Buyer needs to accept the offer by the provided date.*)

1. Choose **Review Offer**. (**Save template**, **Prev**, and **Cancel** are also at the bottom.)

## Step 4: Review and submit
<a name="connector-servicenow-step-4-review-submit"></a>

The **Review Offer** page restates everything that the offer includes:


| Section | Shows | 
| --- | --- | 
| Offer metadata | Offer Name, Product, Product Id, Buyer ID(s), Service length | 
| Offer currency | Currency | 
| Product dimensions | Display name, Description, Metering unit, Price (for example, USD $0) | 
| Service agreement | Service agreement document | 
| Offer expiration | Offer expiration date | 

1. Check every value, especially the order ID in **Offer Name** and the **Buyer ID(s)**.

1. Choose the submit button at the bottom right. The offer goes to AWS Marketplace.

## Confirm the offer is in your list
<a name="connector-servicenow-confirm-offer-list"></a>

You return to **Offers**. The new offer is at the top of the list. It shows your offer name, the buyer ID, **Contract d…** (*1 month*), **Created on**, **Expires on**, and **Status** **UPDATING** while AWS applies the change set that creates the offer. This takes a moment. It is the real Marketplace API doing it. When it finishes, the offer is live in your offer list.