

# Exporting the product list

Use **Export** on the Products page to download your product list as a spreadsheet. The export respects the tab you are on and your search text, and it includes all matching products across every page, not only the page on screen.

## To export the product list
<a name="exporting-product-list-export-product-list"></a>

1. Choose **Products** in the left menu.

1. Select a tab (**All**, **SaaS**, **AMI**, **ProServe**, or **Solutions**) and, if you want, narrow the list with the search box.

1. Choose **Export**, next to **Sync** and **Refresh** above the table.

1. Select a format: **Excel (.xls)** or **CSV (.csv)**.

The file downloads through your browser. The file name starts with "products" and includes the date and time. The CSV name also includes your organization and account name.

## Contents of the exported file
<a name="exporting-product-list-file"></a>

The export has a fixed set of columns. It does not mirror the columns shown on screen:
+ **Title**, **Vendor**, **Status**, **Website** – The product's title, vendor name, current status, and vendor website.
+ **Listing URL** – The product's AWS Marketplace page address.
+ **Listing Type** – The product type: Contract, Subscription, Amazon Machine Image (AMI), ProServe, or Solution.
+ **Listing Visibility** – For example Limited or Public.
+ **Product SKU** – Your SKU, blank when not set.
+ **Product Id**, **Product Code**, **Product Identifier** – The product's internal ID, its AWS Marketplace product code, and its AWS product entity ID, which starts with `prod-`.
+ **Last Modified** – When the product last changed.
+ **Self hosted** – Yes or No for managed software as a service (SaaS) products.
+ **Fulfillment URL** – The current fulfillment URL (SaaS products).
+ **AWS Marketplace Storefront Fulfillment URL** – Filled in only when a hosted SaaS product's current fulfillment URL doesn't match the expected one. It shows the URL to use.