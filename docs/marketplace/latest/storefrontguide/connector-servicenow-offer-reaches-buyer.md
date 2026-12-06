

# Delivering the offer to the buyer

**Who:** Buyer and ServiceNow admin

After the seller publishes the private offer, it must reach the buyer's account before anyone can accept it. For information about publishing the offer, see [Creating the private offer](connector-servicenow-create-private-offer.md). The same sync also fills in the ServiceNow ticket that started the request.

## Step 1: (Optional) Confirm that the offer reached the buyer's account
<a name="connector-servicenow-step-1-confirm-offer-reached"></a>

In this example, this is checked from the buyer's AWS account in AWS Marketplace Storefront.

1. Sign in to Storefront with the buyer account. In the left navigation, choose **Offers**.

1. On the **Subscriptions** tab, choose **Sync** (next to the search box). **Sync** pulls whatever AWS has published for this account.

1. Choose **Refresh** to re-read the list. Nothing is simulated here. You are waiting for AWS, so it can take a moment.

1. Choose the **Offers** tab. The new private offer appears at the top of the list, for example *Example offer ORDER-ID:* followed by the order ID, with its **Listing Name** and **Offer ID**.

The **Offers** tab has the filters **All**, **Available**, **Accepted**, and **Expired**, plus **Sync**, **Refresh**, and **Export**. The new offer is extended to this account and waiting for a decision.

**Note**  
The buyer reviews and accepts the private offer in AWS Marketplace, as with any other private offer.

## Step 2: Review what the sync wrote onto the ticket (ServiceNow admin)
<a name="connector-servicenow-step-2-review-sync-wrote"></a>

Open the same Requested Item in ServiceNow (for example *RITMxxxxxxx*). Under **Variables**, the sync has filled in the offer details:


| Field | What it shows | Example | 
| --- | --- | --- | 
| Purchase Price Tcv | The total contract value of the new offer | 0 | 
| Private Offer Id | The offer this ticket is now attached to | An ID that starts with offer- | 
| Product Title | The product the offer is for, by name | Example SaaS Contract | 
| Contract Duration | How long the contract runs | 1 Month | 
| Eula Reference | The license terms that the buyer agrees to (a link to the end user license agreement (EULA) document) | https://example.com/eula.pdf | 
| Offer Creation Date | The day the seller issued the offer | 2026-09-14 | 
| Offer Expiration Date | The day the offer stops being available | 2026-10-15 | 
| Status | Lifecycle status of the request | PRIVATE\_OFFER\_RECEIVED | 

The fields **Contract Start Date**, **Contract End Date**, **Agreement Id**, **Acceptance Status**, and **Acceptance Timestamp** are still empty at this point. They are filled in after the buyer accepts the offer.

The ticket also shows **Approve this request** (checked; see [Approving the request in ServiceNow](connector-servicenow-approve-servicenow.md)) and **Approval callback**, which records the result and time of the approval call to Storefront, for example *HTTP 200 at 2026-09-14 19:44:49*.

It is valid for the time configured on the connector, *20 minutes*, for example, in this setup.