

# Approving the request in ServiceNow

**Who:** ServiceNow admin (procurement); the Storefront Admin gets the result by email

Procurement approves the request where procurement already works: on the ticket itself. The **Approve this request** checkbox stands in for your platform's own approval record. The callback that it triggers is the same one that you connect to your own approval flow.

## Approve the request
<a name="connector-servicenow-approve-request"></a>

1. On the requested item, scroll to the bottom of **Variables**.

1. Select the **Approve this request** checkbox.

   Everything before it (**Contract Start Date** through **Offer Expiration Date**) stays empty. Those fields are filled by the acceptance, not by the approval.

1. Save the ticket (the form has an **Update** button at the top right and bottom left). Saving the ticket is what fires the business rule. The rule calls AWS Marketplace Storefront from inside ServiceNow.

## Check the receipt on the ticket
<a name="connector-servicenow-check-receipt-ticket"></a>

The rule writes its own receipt back onto the ticket.

1. Look at **Approval callback**, directly under **Approve this request**. It now shows the HTTP status Storefront answered with and the time of the call, for example *HTTP 200 at 2026-09-14 19:44:49*.

   An **HTTP 200** means ServiceNow called Storefront and Storefront accepted the approval.

1. Scroll up to **Status**. It now reads **REQUEST\_APPROVED**.

## Email to the Storefront Admin
<a name="connector-servicenow-seller-emailed"></a>

When the approval reaches AWS Marketplace Storefront, it emails the storefront's notification receivers (see [Notification receivers](storefronts-creating-deploying.md#deployment-notification-receivers)).


| Part of the email | What it says | 
| --- | --- | 
| Subject | Storefront Order Approved - order-ID | 
| Heading | ServiceNow Request Approved - Action Required | 
| Body | A ServiceNow approval request has been approved for buyer buyer company name. | 
| Order Details | Storefront Order ID, ServiceNow Request ID (the RITM number), and Listing (the product ID) | 
| Action Required | Create a private offer for buyer AWS account ID buyer-account-ID. | 
| IMPORTANT box | When creating the private offer, you must include ORDER-ID: order-ID in the offer's title. This is required to link the private offer with the ServiceNow request and enable order tracking. | 

Keep this email open. When you create the private offer (see [Creating the private offer](connector-servicenow-create-private-offer.md)), you copy the buyer AWS account ID and the order ID from it.