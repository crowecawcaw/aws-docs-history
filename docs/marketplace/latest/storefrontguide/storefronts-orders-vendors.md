

# Orders, requests, and vendors

Track buyer orders and requests for a storefront, and manage the vendors who are notified about them.

## Storefront orders
<a name="storefront-orders"></a>

The **Orders** tab lists every order placed on the storefront. Each time a buyer submits the checkout form, AWS Marketplace Storefront creates an order. Use this tab to follow up on everything that your buyers requested. The newest orders appear first.

### To search for an order
<a name="storefront-orders-search-order"></a>

Use the **Search for storefront order...** bar at the top. Enter a term and press Enter to add it as a chip. You can add several terms, and an order must match all of them. You can search by order ID, company name, contact name or contact email, and product name.

### Order details
<a name="storefront-orders-each-order-show"></a>

Each row shows what the buyer entered on the checkout form, plus details about the order itself:
+ **Source** – Where the order came from: **Storefront** checkout, or a connector name when it arrived through an integration.
+ **Order ID** – The order's unique reference.
+ **Company Name**, **Contact Name**, **Contact Email**, **Contact Number** – The buyer's details from the checkout form. The email and AWS account ID each have a copy icon.
+ **AWS Account ID** – The buyer's AWS account, when provided.
+ **Partner** – When the buyer chose to work through a channel partner, an info icon opens the partner's name, website, and contact details.
+ **Currency** – The order's currency.
+ **Attachment** – A download icon appears when the buyer attached a file at checkout.
+ **Order Details** – An info icon opens the list of ordered products: product name, product code, a link to the product, and the quantity of each.
+ **Comm. Opt In** – Shows "Yes" when the buyer agreed to receive communications.
+ **Created At** / **Last Modified** – When the order was placed and last changed.
+ **Status** – A list you use to track progress: **Open** (new), **Fulfilled**, or **Cancelled**. The change takes effect as soon as you choose a value.

Choose a row to open a **Details** panel with the order's full information.

### To export orders
<a name="storefront-orders-export-orders"></a>

To download the orders as a CSV file, choose **Export** next to the search bar. The export follows your current search terms and sorting, so you can filter first and export only those results.

### To delete an order
<a name="storefront-orders-delete-order"></a>

Choose the delete icon at the end of a row. To confirm, type **delete order**. A deleted order can't be restored.

## Storefront requests
<a name="storefront-requests"></a>

When a vendor submits the **Product Listing Request Form** on your storefront, the storefront's notification receivers get the request by email. This topic describes how to process that request and list the vendor's product. Keep the request email. Choosing **Process Request** in it is the only way to open the processing flow. The storefront console has no entry point for it.

### Request email contents
<a name="storefront-requests-request-email"></a>

The email has the subject **New Product Listing Request** and contains the submitter's contact details: name, email, phone number, and company. When the vendor has an existing public listing on AWS Marketplace, the email also contains the product URL. Review these details before processing the request.

### To process a product listing request
<a name="storefront-requests-process-product-listing-request"></a>

1. In the request email, choose **Process Request**. The storefront console opens.

1. In the **Select Account** dialog, select the seller account in which you want to clone this product.

1. Choose **Clone**. A form opens with the details of the product to be cloned. The details come from the AWS Marketplace listing when the vendor provided a listing URL, or from the product details the vendor entered in the form.

1. Review and complete the product details, and then add the product. AWS Marketplace Storefront creates the product and lists it on AWS Marketplace.

## Storefront vendors
<a name="storefront-vendors"></a>

The storefront's **Vendors** tab registers the vendors whose products you sell on this storefront. AWS Marketplace Storefront then emails each vendor when a buyer checks out one of their products. For information about how this tab relates to the account-level vendor information on products, see [Vendor management](#vendor-management).

### How vendor notification works
<a name="storefront-vendors-vendor-notification-work"></a>

When a buyer completes checkout, AWS Marketplace Storefront matches each product's vendor (or creator) name against the names in the vendors list. Every matching vendor gets a checkout email that lists only their own products from that order. When a buyer orders products from several vendors in one checkout, each vendor gets a separate email containing only the products that carry their name. Vendors with no matching product in the order don't get an email.

The name must match. A vendor gets email messages only when the **Name** that you enter is the same as the vendor or creator name on the product. Capitalization doesn't matter.

### To add a vendor
<a name="storefront-vendors-add-vendor"></a>

1. On the **Vendors** tab, choose **Add Vendor**.

1. Fill in the form:
   + **Name** – Required. Must match the vendor or creator name shown on the product.
   + **Email** – Required. The address that receives the checkout email messages.
   + **Status** – **Active** or **Inactive**. Only active vendors receive email messages. Set a vendor to Inactive to pause their notifications without deleting them.

1. Choose **Add Vendor**.

### To edit or delete a vendor
<a name="storefront-vendors-edit-delete-vendor"></a>

Each row in the vendors table has an actions menu with **Edit** and **Delete**.

## Vendor management
<a name="vendor-management"></a>

Vendor information exists in 2 places that serve different purposes, and they are separate record sets. Knowing which one does what saves confusion when a vendor isn't getting notified or a filter isn't matching.

### The 2 vendor records
<a name="vendor-management-two-vendor-records"></a>


| Where | What it is | What it drives | 
| --- | --- | --- | 
| On the product (the Vendor field, set when the product is created or imported) | The vendor or creator name displayed with the product | What buyers see on the product, and the name that vendor matching runs against: the storefront's checkout email messages and the Vendor segment type both match products by this name | 
| The storefront's Vendors tab (per storefront) | A list of vendor names with notification email addresses | Which vendors receive checkout email messages for this storefront, and at which address. For more information about vendors, see [Storefront vendors](#storefront-vendors). | 

### How they work together
<a name="vendor-management-they-work-together"></a>
+ **Checkout notification emails** come from the storefront's **Vendors** tab. A vendor entry whose **Name** matches a product's vendor or creator name gets the checkout email for that product. To email a vendor whose name is on products, add the vendor on the Vendors tab.
+ **Vendor segments** (in Governance) match orders against each product's vendor or creator name directly, case-insensitively. They don't use the Vendors tab. Enter the name as it appears on the product. For more information about segments, see [Segments](storefronts-governance.md#segments).
+ Because both mechanisms match by name, keeping the product's vendor name, the Vendors tab entry, and any Vendor segment items spelled identically is what makes everything line up.

### Notes
<a name="vendor-management-notes"></a>
+ The Vendors tab is per storefront: registering a vendor on one storefront doesn't notify them for orders on another.
+ Vendor names on products also appear as a reporting dimension in Insights where vendor filters are enabled.