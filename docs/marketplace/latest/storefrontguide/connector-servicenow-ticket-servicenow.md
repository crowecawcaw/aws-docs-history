

# Reviewing the ticket in ServiceNow

**Who:** ServiceNow admin (procurement)

As soon as the buyer submits the request on the storefront, the connector opens a **Requested Item** (RITM) in your ServiceNow instance. You don't create anything by hand. Every field the connector maps is on this one ticket.

## Open the requested item
<a name="connector-servicenow-open-requested-item"></a>

1. In ServiceNow, open the requested item the connector created (for example, *RITMxxxxxxx*). The header shows **Requested Item** and the RITM number.

1. Review the standard ticket fields at the top. In this example they read:


<table>
<thead>
  <tr><th>Field</th><th>Value shown (example)</th></tr>
</thead>
<tbody>
  <tr><td><b>Number</b></td><td><i>RITMxxxxxxx</i></td></tr>
  <tr><td><b>Item</b></td><td><b>AWS Marketplace Private Offer</b></td></tr>
  <tr><td><b>Request</b></td><td><i>REQxxxxxxx</i></td></tr>
  <tr><td><b>Requested for</b></td><td><i>System Administrator</i></td></tr>
  <tr><td><b>Due date</b></td><td><i>(date and time)</i></td></tr>
  <tr><td><b>Opened</b></td><td><i>(date and time)</i></td></tr>
  <tr><td><b>Opened by</b></td><td><i>System Administrator</i></td></tr>
  <tr><td><b>Stage</b></td><td><b>Assess or Scope Task</b></td></tr>
  <tr><td><b>State</b></td><td><b>Open</b></td></tr>
  <tr><td><b>Quantity</b></td><td><i>1</i></td></tr>
</tbody>
</table>


   **Configuration item**, **Watch list**, **Estimated delivery**, **Backordered**, and **Order Guide** are also on the form.

## Review the Variables section
<a name="connector-servicenow-review-variables-section"></a>

Scroll down to **Variables**. This is where the connector writes the request. Top to bottom, the fields are:


| \# | Field (on-screen label) | What it holds | Value when the ticket is first created | 
| --- | --- | --- | --- | 
| 1 | Product Id | The AWS Marketplace product ID of what the buyer asked for | Filled (for example, prod-xxxxxxxxxxxx) | 
| 2 | Order Id | The storefront order ID, the thread everything else hangs off | Filled (for example, order-ID) | 
| 3 | Aws Account Id | The cloud account the software has to be delivered into | Filled (the buyer's 12-digit AWS account ID) | 
| 4 | Storefront | Which company's storefront the request came from | Filled (storefront URL) | 
| 5 | Purchase Price Tcv | Purchase price | Empty, nothing has been priced yet | 
| 6 | Private Offer Id | The private offer ID | Empty, no offer exists yet | 
| 7 | Short Description | A one-line summary of what is being bought | AWS Marketplace Product Request | 
| 8 | Request Date | When the request was raised, in UTC | Filled | 
| 9 | Product Title | The product by name | Filled (for example, your product name) | 
| 10 | Requested By | The person who asked for it | Filled (for example, name@example.com) | 
| 11 | Status | Lifecycle status | REQUEST\_CREATED | 
| 12 | Special Instructions | The buyer's note, carried over word for word | Filled (whatever the buyer typed) | 
| 13 | Long Description | The whole request in one field, company, contact, address, and the buyer's note | Filled | 
| 14 | Contract Start Date | Contract start date | Empty | 
| 15 | Contract End Date | Contract end date | Empty | 
| 16 | Contract Duration | Contract duration | Empty, there is no offer to have a term yet | 
| 17 | Agreement Id | Agreement ID | Empty, nothing has been agreed | 
| 18 | Acceptance Status | Acceptance status | Empty, nothing to accept yet | 
| 19 | Acceptance Timestamp | When the offer was accepted | Empty | 
| 20 | Eula Reference | License terms; they come with the offer | Empty | 
| 21 | Acceptance Url | The link for accepting the private offer | Empty | 
| 22 | Offer Creation Date | Offer creation date | Empty | 
| 23 | Offer Expiration Date | Offer expiration date | Empty | 
| 24 | Approve this request (checkbox) | Procurement's approval (see [Approving the request in ServiceNow](connector-servicenow-approve-servicenow.md)) | Cleared | 
| 25 | Approval callback | The receipt the business rule writes after it calls AWS Marketplace Storefront: the HTTP status Storefront answered with, and when | Empty | 

**Note**  
Fields 14–23 are filled later, by the offer and the acceptance, not by the approval.

This is the ticket as procurement finds it: opened by the storefront request, **State** **Open**, still waiting on a decision.