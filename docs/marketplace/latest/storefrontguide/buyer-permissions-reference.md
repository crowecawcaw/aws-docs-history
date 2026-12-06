

# Buyer permissions reference

The role toggles on the **Checkout & Deployment** tab control which actions buyers can take on the storefront: signing in, carts and quotes, requests, and what AWS Marketplace information is displayed. Each toggle takes effect on the buyer side of the storefront.

## Default settings
<a name="buyer-permissions-reference-s-by-default"></a>

On a new storefront, these toggles start **on**: **Login**, **Request Access**, **List Product**, **Display action buttons** (set to Anyone), **Cart**, **Add to cart** (set to Anyone), **Cart quantities**, **Request Demo**, **Work through partner**, **Cloud Marketplace Filters**, **Buy with AWS banner**, and **Available on AWS banner**.

These start **off**: **Request Quote button**, **Buy with AWS**, **Display AWS Marketplace pricing**, **AWS Fields**, and **AWS Special Filters**.

## Access and sign-in
<a name="buyer-permissions-reference-access-sign"></a>
+ **Login** – Controls whether buyers can sign in. When it's on, the **Login** button appears in the storefront header. When it's off, the header hides the button, and visitors browse only as guests.
+ **Request Access** – Controls whether visitors can request a storefront account. On, the Request Access button is displayed, and visitors fill in a contact form to request a user account. Off, the button is removed.
+ **List Product** – Controls whether the List my product button appears in the storefront header, where a vendor can submit a product for the storefront. The button is visible to all visitors when on.

## Buttons, cart, and quotes
<a name="buyer-permissions-reference-buttons-cart-quotes"></a>
+ **Display action buttons** – Controls who sees the quote and cart action buttons. **Anyone** shows them to all visitors, including guests. **Users Only** shows them only to signed-in buyers.
+ **Cart** – Turns the shopping cart on or off for the storefront.
+ **Add to cart** – Controls who can add items to the cart. With **Anyone**, all visitors can add items. With **Users Only**, a guest who chooses the button goes to the sign-in page, and the button stays visible. You can also change the checkout button label here. The default is "Checkout".
+ **Request Quote button** – When it's on, listings show a Request Quote button. The quote flow then replaces the standard cart checkout and overrides the **Cart** and **Add to cart** settings. You can change the button label. The default is "Request Quote". You can also set a redirect URL. If you do, the button opens that URL in a pop-up window instead of the quote form, and the URL replaces the whole quote flow.
+ **Cart quantities** – Controls whether buyers can set the quantity of each item. When off, quantity selection is unavailable and every item is added with a quantity of one. Quantities already in carts reset to one.
+ **Request Demo** – Controls whether a Request Demo button is displayed on the product details page.
+ **Work through partner** – When on, the checkout form adds a section where the buyer can indicate they want to purchase through a channel partner and provide the partner's information.

## Pricing, filters, and AWS display
<a name="buyer-permissions-reference-pricing-filters-aws-display"></a>
+ **Display AWS Marketplace pricing** – Controls whether AWS Marketplace prices and offer terms are shown. On, product cards show the pricing summary and the product details page shows the pricing table from AWS Marketplace. Off, no price text is shown anywhere on the storefront.
+ **Buy with AWS** – Controls whether you show a Buy with AWS button on listings, so that buyers can complete the purchase through AWS Marketplace. You can change the button label. The default is "View offers on AWS". On some storefronts, Buy with AWS is turned on centrally. The toggle then shows as on, and you can't change it.
+ **Buy with AWS banner** – Controls whether a banner promoting purchasing on AWS is displayed on the storefront.
+ **Available on AWS banner** – Controls whether the product listing shows a banner that says the product is available on AWS Marketplace.
+ **AWS Fields** – Controls whether listings show fields with AWS information.
+ **Cloud Marketplace Filters** – Controls whether buyers see cloud marketplace filters to narrow search results.
+ **AWS Special Filters** – Controls whether buyers see more search filters for AWS products.

## Setting precedence
<a name="buyer-permissions-reference-settings-override"></a>
+ When **Request Quote button** is on, it overrides the cart. The quote flow replaces the standard cart checkout, whatever the **Cart** and **Add to cart** settings are.
+ A Request Quote **redirect URL** overrides the in-app quote form: the button opens the URL in a pop-up window instead.
+ When **Display action buttons** is set to **Users Only**, it locks **Add to cart**. To set up **Add to cart**, **Cart** must also be on.
+ Centrally enabled **Buy with AWS** overrides the toggle, which shows as on and locked.

## Related topics
<a name="buyer-permissions-reference-related"></a>
+ [Governance](storefronts-governance.md)
+ [Checkout and deployment](storefronts-creating-deploying.md#deployment)