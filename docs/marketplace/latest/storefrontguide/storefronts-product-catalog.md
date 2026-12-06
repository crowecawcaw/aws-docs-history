

# Product catalog

Add products to your storefront and organize them with categories, badges, and tags.

## Selecting products for a storefront
<a name="importing-products"></a>

The **Selection** tab is where you choose which products appear on the storefront. You browse products from one or more marketplace sources, select the ones that you want buyers to see, and organize them with tags and groups. Changes on this tab take effect right away. Each selection, tag, and group action saves on its own, so there is no save step for the page.

### Choosing a marketplace
<a name="importing-products-choosing-marketplace"></a>

A row of marketplace cards switches between the sources that you can select products from:
+ **My Listings** – The products of your own marketplace accounts.
+ **Amazon Web Services** – AWS Marketplace products.
+ **Custom** – Products that you create yourself as storefront tiles. For more information about custom tiles, see [Custom listings and tiles](#custom-listings-and-tiles).
+ **Amazon Business** – Appears when the Amazon Business integration is turned on for your organization.

### Finding products
<a name="importing-products-finding-products"></a>
+ **Search for products...** – Enter a term and press Enter to add it as a chip ("Type enter to add a search term"). You can combine several terms.
+ **Show selected only** – Select this checkbox to hide everything except the products already selected for the storefront.
+ **Products per page** – Choose how many products to show on each page and move between pages with the page selector.
+ **Filters sidebar** – Narrow the results by your tag categories, including the built-in **System Tags** category and your own custom categories. It also has filters for the marketplace that you're browsing. System tags organize products on the admin side. Buyers don't see them.

### Working with a product tile
<a name="importing-products-working-product-tile"></a>

Each product is a tile with 3 actions:
+ **Use this product** – Selects or unselects the product. A selected product is shown to buyers on the storefront. Unselecting removes it from the buyer side.
+ **Tag icon** – Opens the tag dialog, where you add or remove the product's tags: **System Tags** (built-in) and **Custom Tags** (the categories you created).
+ **Group icon** – Opens the **Add listing to groups** dialog. Choose a group chip to add the product to that group or remove it, then choose **Update**.

### About groups
<a name="importing-products-group"></a>

A group is a set of products that a specific set of buyers sees. You assign storefront buyers to a group, and they see only that group's products. Every storefront has 2 built-in groups:
+ **Public** – The default group. When you select a product, AWS Marketplace Storefront adds it to the Public group. Visitors who aren't signed in see this group. So do signed-in buyers who don't have another group.
+ **Private** – A built-in group for a restricted audience. Its products are visible only to signed-in buyers assigned to it.

You can also create custom groups, for example one per customer, and assign both products and buyers to them. For more information about groups, see [Storefront groups and auto-approval](storefronts-governance.md#groups-and-auto-approval).

### Where pricing is configured
<a name="importing-products-pricing-configured"></a>

For an AWS product that's already selected for the storefront, open the **Pricing Model Configuration** dialog from the product's details page, not from the Selection grid. Custom products carry their own pricing in the tile dialog. For more information about custom tiles, see [Custom listings and tiles](#custom-listings-and-tiles).

### Bulk Update
<a name="importing-products-bulk-update"></a>

The **Bulk Update** card under the product grid applies many changes from one file. It works differently depending on the marketplace you are viewing.

#### To update your selection in bulk (My Listings and Amazon Web Services)
<a name="importing-products-update-selection-bulk-listings-amazon"></a>

1. Choose **Download template** to get a CSV file pre-filled with this storefront's current products for the marketplace that you're viewing. For **My Listings**, it lists your products both selected and deselected. For **Amazon Web Services**, it lists only the products currently selected on the storefront. The template doesn't list every product in the marketplace.

1. Edit the file: the **Selection** column sets whether each product is selected, and the **Tags** and **Groups** columns apply tags and groups to each product. For AWS products, the **Custom Pricing** and **Custom Pricing Details** columns set your own pricing. The file can hold up to 1,000 rows.

1. Choose **Upload file** to apply the changes. Use a CSV file. Any other file type shows "Only CSV files are allowed". AWS Marketplace Storefront checks each uploaded file before it uses the file. For more information about file checks, see [Secure file uploads](secure-file-uploads.md).

#### To create custom products in bulk (Custom)
<a name="importing-products-create-custom-products-bulk-custom"></a>

On the **Custom** card, Bulk Update creates new custom products from a spreadsheet, one row per product:

1. Choose **Download template** to get the Excel template. The required columns are **Title**, **Description**, **Creator**, **Category**, **Product Code**, and **SKU**. Optional columns cover **Contract Duration**, the pricing dimensions (**Dimension Name**, **Dimension Description**, **Dimension SKU**, **Price**), and the Yes/No settings **Available on AWS Marketplace**, **Request Demo**, and **Request Private Offer**.

1. Choose **Upload file** and add your file: XLSX, CSV, or ZIP, up to 100 MB ("File size exceeds 100 MB limit" appears for larger files). If your products have icons, include the images in a ZIP file together with the spreadsheet.

1. The upload runs as a background job. The jobs table shows each job's **Status** (initiated, in progress, completed, or failed) and **Progress**, and when and by whom it was created. To update the list, choose **Refresh**. To see the result of every row, choose a job. It shows which rows were created, which failed and why, and which were duplicates.

### Product sources
<a name="importing-products-sources"></a>


| Source | Description | 
| --- | --- | 
| AWS Marketplace | Browse and choose from publicly available AWS Marketplace listings | 
| My Listings | Choose from your connected seller account's products, including limited-visibility listings | 
| Amazon Business | Import Amazon Business products by Amazon Standard Identification Number (ASIN) through a connected Amazon Business connector. For more information about Amazon Business products, see [Adding Amazon Business products and the Buy button](connector-amazon-business-products.md). | 
| Custom | Manually create product entries or group listings | 

## Custom listings and tiles
<a name="custom-listings-and-tiles"></a>

A custom listing is a product tile you define yourself and show on the storefront alongside the products you selected from AWS Marketplace. Use one for a service or offering that isn't listed on a marketplace, or to group or bundle existing products into a single tile. You manage custom listings on the **Selection** tab. Choose the **Custom** source in the row of marketplace sources, and then use the **Add** menu.

### Custom listing types
<a name="custom-listings-and-tiles-three-types"></a>
+ **Group** – A tile that holds 2 or more existing products. Buyers open it to see the products inside. Use it for a product family, for example "Security tools".
+ **Bundle** – 2 or more products presented, and optionally priced, as one offering. Use it for a package deal.
+ **Single Listing** – A product you define yourself, with its own product code and SKU (stock keeping unit) and optional pricing. This is the only type that can be connected to Automated Offers.

Groups and Bundles can contain products from your selected marketplaces and also your own Single Listing custom listings.

### To create a custom listing
<a name="custom-listings-and-tiles-create-custom-listing"></a>

1. On the **Selection** tab, choose the **Custom** source, then choose **Add** and the type: **Group**, **Bundle**, or **Single Listing**.

1. In the **Add Group**, **Add Bundle**, or **Add Single Listing** dialog, fill in the fields for that type, as described in the following list.

1. Choose **Upload** and add a logo. You must add a logo when you create the listing.

1. Choose **Add**. A message such as "Single Listing added successfully" confirms the creation and the new tile appears in the grid.

1. Select **Use this product** on the tile to show it on the storefront.

### Fields for each type
<a name="custom-listings-and-tiles-fields-each-type-have"></a>

All types: **Title** – Required. **Description** – Required. **Creator** – Optional provider name. **Resource Text** and **Resource URL** – An optional link shown on the details page. The URL field becomes available, and required, after you enter the link text.
+ **Select products** – Groups and Bundles only, required: search and add at least 2 products.
+ **Version** – Bundles and Single Listings, optional.
+ **SKU** – Optional on a Bundle, required on a Single Listing.
+ **Product Code** – Single Listings only, required.
+ **Categories** and **Badges** – Bundles and Single Listings, optional. Separate several values with commas.
+ **Configuration** checkboxes (Bundles and Single Listings): **Available on AWS MP**, **Request Demo**, **Request Private Offer/Quote**, and **Hide Overview (Categories/Creator/Badges)**. Bundles also have **Do not use Marketplace listings**.

### To add pricing to a Bundle or Single Listing
<a name="custom-listings-and-tiles-add-pricing-bundle-single-listing"></a>

1. Under **Pricing Configuration**, select **Enable Pricing**.

1. Choose at least one **Contract Duration**: **Monthly**, **1 Year**, **2 Years**, or **3 Years**.

1. Choose the **Currency**. The list offers the storefront's allowed currencies. When the storefront's currency configuration is off, the currency is US dollars.

1. For each dimension, enter a **Name**, **Description**, and **SKU**, and a price for each selected duration. To add more, choose **Add Another Dimension**. You can remove a dimension only while more than one exists.

The pricing appears as a table on the listing's details page.

### To manage a listing from its tile
<a name="custom-listings-and-tiles-manage-listing-from-its-tile"></a>
+ **Edit** (pencil icon) – Opens the dialog with the current values. **Update** stays unavailable until something changes.
+ **Add tags** (tag icon) – Opens **Select tags**. Choose a chip to add or remove that tag right away.
+ **Buyer groups** (group icon) – Opens **Add listing to groups**. Choose the group chips, and then choose **Update**. The message "Listing groups updated" confirms the change.
+ **Delete** (trash icon) – Enter "delete" in the confirmation and choose **Delete**. A message such as "Bundle deleted successfully" confirms the removal.
+ **Use this product** – Adds the listing to the storefront or removes it from the buyer view.

## Bulk catalog import
<a name="bulk-catalog-import"></a>

You can import many products to your storefront in one step with a CSV file. This helps when you add a large number of products or move an existing catalog.

### CSV template
<a name="bulk-catalog-import-template"></a>

Download the CSV template from the Bulk Update panel on the Selection tab.

### To import products in bulk
<a name="bulk-catalog-import-import"></a>

1. Open the storefront and choose the **Selection** tab.

1. On the Selection tab, scroll to the **Bulk Update** panel and choose **Download template** to get the CSV.

1. After you complete the CSV, choose **Upload file**.

1. The system validates the CSV and displays a preview of products to import.

1. Review the preview and choose **Import**.

AWS Marketplace Storefront adds the imported products to your storefront catalog.

### CSV format requirements
<a name="bulk-catalog-import-format"></a>
+ The supported format is CSV.
+ The first row must have column headers that match the template.
+ Required columns vary by marketplace (refer to the downloaded template)
+ Product identifiers must match existing marketplace listings
+ For large datasets, split the data into multiple files.

To import Amazon Business products, use the Amazon Business catalog import, which uses the `asin`, `selected`, `group`, and `tags` columns. For more information about Amazon Business products, see [Adding Amazon Business products and the Buy button](connector-amazon-business-products.md).

### Error handling
<a name="bulk-catalog-import-errors"></a>

If the CSV contains invalid rows:
+ AWS Marketplace Storefront imports the valid rows.
+ An error summary lists the rows that aren't valid, with the reason for each failure.
+ You can correct errors and re-import the failed rows.

### Related topics
<a name="bulk-catalog-import-related"></a>
+ [Selecting products for a storefront](#importing-products)
+ [Categories and badges](#categories-and-badges)
+ [Storefront tags and filters](#managing-tags)

## Categories and badges
<a name="categories-and-badges"></a>

Categories organize the tags that buyers filter by. Badges are short labels that you add to a custom listing.

### Categories
<a name="categories-and-badges-categories"></a>

A category is a named collection of tags that becomes a section of the storefront's filter panel. You create categories, and the tags in them, on the **Tags** tab. For more information, see [Storefront tags and filters](#managing-tags).

To add a product to a category, give the product one of that category's tags. On the **Selection** tab, choose the tag icon on the product's tile, and then add or remove its tags. For more information, see [Working with a product tile](#importing-products-working-product-tile).

### Badges
<a name="categories-and-badges-badges"></a>

Bundles and Single Listings have optional **Categories** and **Badges** fields of their own. To add several values, separate them with commas. For more information, see [Fields for each type](#custom-listings-and-tiles-fields-each-type-have).

### Related topics
<a name="categories-and-badges-related"></a>
+ [Selecting products for a storefront](#importing-products)
+ [Storefront tags and filters](#managing-tags)

## Storefront tags and filters
<a name="managing-tags"></a>

On the **Tags** tab, you create and manage the custom tags and tag categories that filter the products on a storefront. The filters work for you on the admin side and for buyers on the storefront. The tab has 3 panes: the **Tags list**, the **Tags' categories list**, and a **Tags and Categories relationship** overview under them.

### How tags and categories work together
<a name="managing-tags-tags-categories-work-together"></a>

A tag is a label you apply to products, for example "Security" or "Analytics". A category is a named collection of tags that becomes a filter section. A tag appears in the filter lists only after you assign it to a category. The category gives it a place in the filter sidebar, on the admin **Selection** tab and on the buyer storefront alike. Buyers then select the checkboxes in that section to narrow down the catalog.

Two kinds of category behave differently:
+ The built-in **System Tags** category holds tags such as **Featured** that work on the admin side only. Its tags are never shown to buyers, and they can't be edited, deleted, or moved to another category.
+ A category with the **URLs only** checkbox selected holds link tags instead of filter tags. On the storefront, it appears as a group of links rather than a filter section.

### To create a tag
<a name="managing-tags-create-tag"></a>

1. In the **Tags list**, choose **Add Tag**.

1. Enter a name and a description. You must enter both.

1. **Tag URL** – Optional web address. Fill it in only if the tag belongs to a URLs-only category. A tag in a URLs-only category must have a URL, and a tag in any other category can't have one.

1. Choose **Add**. The tag appears in the **Tags list**.

Each tag row has edit and delete actions. Tags that belong to the **System Tags** category appear dimmed and can't be changed.

### To create a category
<a name="managing-tags-create-category"></a>

1. In the **Tags' categories list**, choose **Add Category**.

1. Enter a name and a description. You must enter both.

1. Select **URLs only** if you want the category to show its tags as web links instead of filters.

1. Choose **Add**. The category appears in the **Tags' categories list**.

Each category row has edit, delete, and assign-tags actions.

### To assign tags to a category
<a name="managing-tags-assign-tags-category"></a>

1. On the category's row, choose the assign-tags action (the arrows icon). A dialog opens and lists the tags that can belong to this category. A URLs-only category lists only tags that have a URL. Any other category lists only tags without one.

1. Choose a tag to add it to the category, or choose an assigned tag to remove it.

Assigning a tag to a category is what makes it visible as a filter or link, on both the admin and the buyer side.

### To reorder the filter sections
<a name="managing-tags-reorder-filter-sections"></a>

Drag the category cards in the **Tags' categories list** into the order you want, then choose **Save**. The **Save** button is available only after you change the order. The order you save is the order in which the sections appear on the storefront. The **System Tags** category always stays first and can't be moved.

### To import tags or categories from a file
<a name="managing-tags-import-tags-categories-from-file"></a>

Each list has its own **Import** button, and the file must be a CSV (comma-separated values) file. Each row holds a name and a description, with no header row. Importing a name that already exists updates its description instead of creating a duplicate. A confirmation message appears when the import completes.

### Tags and Categories relationship
<a name="managing-tags-tags-categories-relationship"></a>

The table at the bottom of the tab shows the full picture: each category with the tags assigned to it, as an expandable hierarchy with each item's name and description. Use it to spot tags that haven't been assigned to any category yet.

### Tags and categories on the storefront
<a name="managing-tags-buyers-see"></a>

On the storefront, each category appears as a filter section containing its tags, in the order you saved on this tab. Buyers select the checkboxes to filter the product catalog. A URLs-only category appears as a group of links instead. Tags in the **System Tags** category are not shown to buyers.

## Drag-and-drop tag ordering
<a name="drag-and-drop-ordering"></a>

The order of the category cards on the **Tags** tab sets the order of the sections in the storefront's filter panel. You change it by dragging the cards.

### To reorder the tag categories
<a name="drag-and-drop-ordering-reorder"></a>

1. Open the storefront and choose the **Tags** tab.

1. In the **Tags' categories list**, choose and hold the drag handle (the 6-dot icon on the left of a card), drag the card to the new position, then release.

1. Choose **Save**. The **Save** button is available only after you change the order.

The **System Tags** category always stays first and can't be moved.

### How ordering affects the storefront
<a name="drag-and-drop-ordering-affects"></a>
+ The filter panel shows the categories in the order that you save.
+ Buyers see the sections in this order when they browse the storefront.

### Tips
<a name="drag-and-drop-ordering-tips"></a>
+ Place the categories that buyers use most near the top.
+ Group related tags in the same category.
+ Reordering doesn't change which tags a product has.

### Related topics
<a name="drag-and-drop-ordering-related"></a>
+ [Storefront tags and filters](#managing-tags)
+ [Categories and badges](#categories-and-badges)