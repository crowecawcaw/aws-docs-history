

# ServiceNow connector

The AWS Marketplace Storefront ServiceNow connector turns each purchase request on your storefront into a ServiceNow ticket. You approve the ticket in ServiceNow and send the buyer a private offer, with no manual copy-paste between systems.

**Topics**
+ [Overview and prerequisites](#connector-servicenow-overview-prerequisites)
+ [Connecting ServiceNow](connector-servicenow-connect-servicenow.md)
+ [Mapping the ServiceNow fields](connector-servicenow-map-fields.md)
+ [Viewing logs and notifications](connector-servicenow-logs-notifications.md)
+ [Checking the setup in ServiceNow](connector-servicenow-check-was-set-up-servicenow.md)
+ [Adding the product to the storefront](connector-servicenow-add-product-storefront.md)
+ [Requesting the product from the storefront](connector-servicenow-buyer-requests-product.md)
+ [Reviewing the ticket in ServiceNow](connector-servicenow-ticket-servicenow.md)
+ [Approving the request in ServiceNow](connector-servicenow-approve-servicenow.md)
+ [Creating the private offer](connector-servicenow-create-private-offer.md)
+ [Delivering the offer to the buyer](connector-servicenow-offer-reaches-buyer.md)
+ [Tracking the request](connector-servicenow-track-request.md)

This page covers the end-to-end flow in 12 topics. Each topic starts with a **Who:** line that names the person who does that part: the **Storefront Admin** (in AWS Marketplace Storefront), the buyer's **ServiceNow admin**, or the **Buyer**.

The examples on these pages follow one purchase request from start to finish in a test setup. Names and values such as the *AWS Marketplace Private Offer* catalog item are examples. Use the names and values from your own setup.


| \# | Chapter | Who | 
| --- | --- | --- | 
| 1 | Overview & prerequisites | Storefront Admin, ServiceNow admin, and Buyer | 
| 2 | Connect ServiceNow | Storefront Admin | 
| 3 | Map the fields | Storefront Admin | 
| 4 | Logs & notifications | Storefront Admin | 
| 5 | Check what was set up in ServiceNow | ServiceNow admin | 
| 6 | Add the product to the storefront | Storefront Admin | 
| 7 | The buyer requests the product | Buyer (then the Storefront Admin, by email) | 
| 8 | The ticket in ServiceNow | ServiceNow admin (procurement) | 
| 9 | Approve in ServiceNow | ServiceNow admin (procurement); the Storefront Admin gets the result by email | 
| 10 | Create the private offer | Seller | 
| 11 | The offer reaches the buyer | Buyer and ServiceNow admin | 
| 12 | Track the request | Buyer, ServiceNow admin, and Storefront Admin | 

## Overview and prerequisites
<a name="connector-servicenow-overview-prerequisites"></a>

**Who:** Storefront Admin, ServiceNow admin, and Buyer

### What the connector does
<a name="connector-servicenow-connector"></a>

The ServiceNow connector links your AWS Marketplace Storefront organization to your company's own ServiceNow instance. A ServiceNow ticket then tracks each private offer request from your storefront, from request to acceptance.


| Stage | What happens | Who | 
| --- | --- | --- | 
| Setup | You connect your ServiceNow instance, choose the catalog item that requests are raised against, and map the ticket fields. | Storefront Admin | 
| Provisioning | When the connector connects, it creates three System Properties (the callback endpoint, the connector's API key, and its universally unique identifier (UUID)) and one Business Rule on the requested item in your ServiceNow instance. | Storefront Admin and ServiceNow admin | 
| Request | A buyer requests a product on your storefront. The connector opens a requested item (ticket) in ServiceNow with every mapped field. | Buyer | 
| Approval | Procurement approves on the ticket itself. The business rule calls Storefront back, and the storefront's notification receivers are emailed an instruction to create a private offer for the buyer's AWS account. | ServiceNow admin or procurement team | 
| Offer | The seller creates the private offer. | Seller | 
| Acceptance | The buyer opens the link, requests a verification code (sent only to the email configured on the connector), configures the terms, and accepts. The agreement ID, contract dates, and acceptance status are written back to the ticket. | Buyer | 

Two settings on the connector protect acceptance:
+ **Acceptance verification email**, the one email address that receives verification codes. Holding the link alone is not enough to accept the offer. The code goes only to this address, never to whoever opened the link.
+ **Acceptance Token TTL (minutes)**, how long the acceptance link stays valid after Storefront sends it. The default is 10 minutes.

### Prerequisites: complete all of these first
<a name="connector-servicenow-prerequisites-complete-all-these-first"></a>

1. **Storefront**
   + A Storefront organization that owns a buyer-facing storefront.
   + Your own AWS Marketplace product (listing), which you add to the storefront later. For more information about adding the product, see [Adding the product to the storefront](connector-servicenow-add-product-storefront.md).

1. **ServiceNow instance**
   + Your company's own ServiceNow instance. This is the only place the connector talks to.
   + A ServiceNow **service account** (username and password) that the connector authenticates as, with rights on the service catalog.
   + **Admin rights** on that service account if you want the connector to create the System Properties and Business Rule for you. Without admin rights the connector cannot write them. It says so on the connector, tickets are still created, and a ServiceNow administrator adds them by hand (see [Checking the setup in ServiceNow](connector-servicenow-check-was-set-up-servicenow.md)).

1. **The AWS Marketplace Private Offer catalog item**
   + A catalog item in your ServiceNow instance that requests are raised against, for example *AWS Marketplace Private Offer* in the *Service Catalog*. This can be a catalog item you already have, or one the connector helps you create. Each variable is the far end of one line in the field mapping. For more information about field mapping, see [Mapping the ServiceNow fields](connector-servicenow-map-fields.md).

1. **Acceptance email**
   + An email address (for example, a procurement email, *name@example.com*) that receives the acceptance verification codes and the replacement links.

1. **Buyer**
   + The buyer's AWS account ID, the account the private offer is extended to. The buyer enters it on the storefront request form. For more information about the request form, see [Requesting the product from the storefront](connector-servicenow-buyer-requests-product.md).

**Note**  
The buyer doesn't need a Storefront account, access to the AWS console, or a ServiceNow account to request or accept the offer.