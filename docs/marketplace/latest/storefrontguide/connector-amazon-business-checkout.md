

# Setting up Amazon Business checkout in the storefront

With embedded checkout, buyers place Amazon Business orders in the storefront, without going to Amazon Business. Orders use your Amazon Business purchasing group and its stored payment method, and Amazon Business invoices them. When embedded checkout is off, buyers use the **Buy on Amazon Business** link.

## Before you begin
<a name="connector-amazon-business-checkout-before"></a>
+ A connected Amazon Business connector that serves this storefront. For more information about connector setup, see [Configuring the Amazon Business connector](connector-amazon-business-configure.md).
+ The ID of the Amazon Business buying group that orders are placed in, from your Amazon Business Ordering API integration.
+ An Amazon Business email address that's authorized to buy in that group.

## To turn on embedded checkout
<a name="connector-amazon-business-checkout-enable"></a>

1. Open the Amazon Business connector. In the **Embedded checkout** section, turn on **Enable embedded checkout**.

1. (Optional) To test orders without placing real ones, turn on **Sandbox purchases**. The setting applies to every buyer who uses this connector. The order button then reads **Place order (Sandbox)**.

1. Enter the **Amazon Business purchasing email**.

1. Enter the **Amazon Business buying group ID**.

1. Choose **Save ordering settings**. The status next to the section title shows **Ready for orders**, **Sandbox**, or **Setup required**.

## Showing the Buy now button
<a name="connector-amazon-business-checkout-buy-now"></a>

On the storefront's **Checkout & Deployment** tab, the **Buy now button** toggle shows or hides **Buy now**, which buys one unit of a product right away. Buyers can still check out from the cart. To use "Buy now" as the label, leave **Buy now button label** empty. You can use the toggle only after you turn on and set up embedded checkout.

## Related topics
<a name="connector-amazon-business-checkout-related"></a>
+ [Adding Amazon Business products and the Buy button](connector-amazon-business-products.md)
+ [Buying Amazon Business products in the storefront](buyer-amazon-business-checkout.md)
+ [Checkout and deployment](storefronts-creating-deploying.md#deployment)