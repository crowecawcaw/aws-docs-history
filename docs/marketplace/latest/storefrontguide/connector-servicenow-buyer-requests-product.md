

# Requesting the product from the storefront

**Who:** Buyer (then the Storefront Admin, by email)

On the buyer side of the same storefront, a procurement user finds your product. Then they ask to buy it. The buyer doesn't need an AWS Marketplace Storefront account or the AWS console. Anyone can browse the catalog without signing in.

## Step 1: Add the product to the cart
<a name="connector-servicenow-step-1-add-product-cart"></a>

1. Open the storefront (for example, *your-storefront* URL). The catalog shows the storefront's products.

1. Find the product (for example, *Example SaaS Contract*). Choose **Add to Cart** on its card, as you do for any other purchase. An **ADDED TO CART** confirmation appears.

1. Choose **Cart** (top-right corner). The **Shopping Cart** page opens.

1. Under **Cart Summary**, choose **Checkout**. For a private offer, checkout opens a **Purchase Request** form.

## Step 2: Fill in the Purchase Request form
<a name="connector-servicenow-step-2-fill-purchase-request"></a>


| Field | What to enter | 
| --- | --- | 
| Company | Your company name | 
| Name | Your name | 
| Email | Who to come back to. This address ends up on the ServiceNow ticket as the requester. For example, name@example.com. | 
| Phone | Your phone number | 
| Address | Your billing address | 
| Communication Opt In | Pick Yes or No (for example, No) | 
| Do you have a cloud account? | Pick Yes. This shows the next field. | 
| Enter the Cloud Account ID (AWS: 12-digit Account ID; GCP/Azure: alphanumeric Billing Account ID) | The one field that has to be right: the AWS account that receives the private offer. Enter your 12-digit AWS account ID, for example 111122223333. Get this wrong and the offer reaches the wrong buyer. | 
| Would you like to work through a channel partner? | Pick Yes or No. If you pick Yes, also fill in The name of the partner, and optionally The website of the partner (optional), The name of partner's contact person (optional), and The name of partner's contact email (optional). | 
| Free-text box (after the partner question) | Your instruction to procurement. This free text travels through into the ticket. For example, Deploy into the shared-services account only. Security review must be attached before provisioning. | 
| Document (Optional): | Optionally choose Upload to attach a document. | 

Then choose **Submit**. The form also has a **Dismiss** button.

The storefront confirms with **Requested successfully: [Order ID: *order-id*]**. The order ID identifies your request. The message continues: *"Thank you for providing your contact details and additional information. Your selections have been successfully submitted and sent directly to our sales executive. They will reach out shortly to discuss pricing and terms in further detail. We appreciate your business and look forward to assisting you\!"* Behind it, the cart now shows **Empty Cart**. Choose **Close**.

## Step 3: The Storefront Admin gets the "New Order Received" email
<a name="connector-servicenow-step-3-seller-gets-new"></a>

**Who:** Storefront Admin

This is the first email of the flow. It tells the Storefront Admin that an order came in:
+ It goes to the address that the Storefront Admin set on the storefront. It does **not** go to the buyer.
+ **Subject:** *New Order Received - ORDER-ID: order-id - company-name*
+ **Body:** *A new order has been submitted on storefront storefront-name. Review the order details below and contact the customer to discuss their order.*, followed by **Order Id** and **Customer Information** (**Name**, **Email**, **Phone**, **Company**, **Address**, **Has AWS account**).

Nothing has been approved yet. This email only tells you that a request exists. At the same moment, the connector opens a requested item in ServiceNow. For more information about the ServiceNow ticket, see [Reviewing the ticket in ServiceNow](connector-servicenow-ticket-servicenow.md).