

# Cart and checkout

When a Storefront Admin turns on the shopping cart, buyers collect products in a cart and send them as one purchase request. Depending on the storefront's settings, guests can use the cart, or only signed-in buyers can. For Amazon Business products, see [Buying Amazon Business products in the storefront](buyer-amazon-business-checkout.md).

## To add products to your cart
<a name="buyer-cart-checkout-add-products-cart"></a>

1. Choose **Add to Cart** on a product tile or on the product details page. A confirmation appears at the top of the page showing **ADDED TO CART** with the product name.

1. Choose **Cart** in the confirmation, or the cart button in the storefront header, to open your cart.

## To manage your cart
<a name="buyer-cart-checkout-manage-cart"></a>

The **Shopping Cart** page lists each product in your cart with its logo, name, and short description. For each product you can:
+ Change the quantity with the stepper. The stepper appears only when the Storefront Admin allows quantities. Otherwise each product is added with a quantity of one.
+ Choose **Remove** to take the product out of the cart.
+ Choose **View Details** to return to the product page.

The **Cart Summary** shows the total number of items. To continue browsing, choose **Go back to storefront**. Your cart keeps its contents.

## To check out
<a name="buyer-cart-checkout-check-out"></a>

1. In the **Cart Summary**, choose **Checkout**. Storefront Admins can rename this button, so it might have a different label.

1. The **Purchase Request** form opens for the products in your cart. It's the same form as for quote requests. It asks for your company and contact details, the cloud account and channel partner questions, more information, and a document upload. The last 2 are optional. For the fields in detail, see [Buyer requests](buyer-requests.md).

1. If any product in your cart carries an automated offer, the **Do you have a cloud account?** question is locked to **Yes**, and you must enter your 12-digit AWS account ID. AWS Marketplace Storefront publishes the offer to that AWS account.

1. Choose **Submit**. A confirmation message appears. AWS Marketplace Storefront emails your order details to the team that runs the storefront. They contact you at the email address that you provided.

## Orders that need approval
<a name="buyer-cart-checkout-order-needs-approval"></a>

Storefront Admins can require approval for orders from specific users. If your account has this setting, your order is held after checkout until an approver in the organization that runs the storefront reviews it:
+ If the order is approved, you receive an email confirming that your order was approved, and the order continues as normal.
+ If the order is declined, you receive an email that your order was declined, and the order is not processed.

## Notes
<a name="buyer-cart-checkout-notes"></a>
+ When the Storefront Admin turns on Request Quote, the quote flow replaces the standard cart checkout on that storefront.
+ Depending on the storefront's settings, adding to the cart might require you to sign in first. Guests are taken to the sign-in page instead.

## Related topics
<a name="buyer-cart-checkout-related"></a>
+ [The buyer experience](buyer-experience.md)