

# Checkout and billing

You can use AWS App Monetization to create an end-to-end billing system for your customers. Buyers subscribe through hosted pages, manage their subscriptions in a self-service portal, and receive invoices in your name.

**Topics**
+ [Hosted pricing and checkout pages](#billing-hosted-pages)
+ [Subscriptions and the buyer portal](#billing-subscriptions-portal)
+ [Invoices](#billing-invoices)
+ [Refunds and disputes](#invoice-refunds)
+ [Custom charges](#billing-custom-charges)

## Hosted pricing and checkout pages
<a name="billing-hosted-pages"></a>

AWS App Monetization hosts pricing and checkout pages that present your plans and one-time prices. Buyers complete payment through Stripe. Because the pages are hosted, you don't build a payment interface, and your application never handles payment card data. The pages follow the buyer's light or dark mode setting.

Your application opens the hosted pages by requesting a link for the buyer and redirecting the buyer's browser to it:
+ `CreateSubscriptionCheckoutSession` subscribes a buyer to a plan or changes their plan. The response returns exactly one of the following outcomes:
  + Payment is required. Redirect the buyer to the returned checkout URL.
  + No payment is required, such as for a scheduled downgrade. The response returns when the change takes effect.
  + Plan selection is required, because you didn't specify a plan. Redirect the buyer to the returned hosted pricing page URL.

  For a pay-as-you-go plan, checkout collects the buyer's payment method. Nothing is charged at checkout.
+ `CreateOneTimeCheckoutSession` lets a buyer purchase one-time prices, up to 10 lines in a cart. A buyer doesn't need a subscription. A one-time purchase always requires payment, so the response always returns a checkout URL.
+ `CreateBillingPortalSession` returns the URL of the buyer portal.

You can pass URLs in your application that the buyer returns to after they complete or cancel a checkout. A checkout that the buyer starts from the hosted pricing page or the buyer portal returns them to the hosted pages instead.

Each link works once and expires 10 minutes after you request it, so request a new link each time the buyer opens a hosted page. Pass the same `scope`, `live` or `sandbox`, that you use for the buyer's usage events.

## Subscriptions and the buyer portal
<a name="billing-subscriptions-portal"></a>

A subscription is a customer's active enrollment in one of your plans. A subscription bills on a monthly or annual cycle, anchored to the customer's individual start date, and renews automatically until it is canceled. An upgrade starts a new billing period. For more information, see [Change and cancel subscriptions](customer-management.md#customer-management-subscriptions). You are responsible for making your app's payment terms and cancellation policy clear to your customers.

Buyers manage their own subscriptions in a self-service portal. In the portal, a buyer can do the following:
+ View their current-period usage against their plan limits, their estimated charges, and their next billing date.
+ Change their plan, after they see a quote for the change, or cancel their plan. A cancellation takes effect at the end of the current billing period, and the subscription stays active until then.
+ View and download invoices, and pay an outstanding invoice.
+ Update or remove their payment method.
+ Update their billing details, including their billing address and whether they buy as a business or as an individual. These details determine the tax on later invoices.

If a renewal payment fails, the subscription becomes past due, and the buyer keeps access during a grace period while AWS App Monetization retries the payment. If the payment still fails, the subscription is suspended. For how to configure this, see [Failed recurring payments](defining-pricing.md#pricing-payment-failure).

## Invoices
<a name="billing-invoices"></a>

AWS App Monetization issues one invoice for each buyer for each billing period, after the period closes. The invoice covers the period's usage charges and custom charges. Payments that a buyer makes at checkout, such as for a new subscription, an upgrade, or a one-time purchase, are invoiced separately. An invoice records what the customer paid, the usage that it covers, and the tax calculated at the point of sale.

Invoices are issued in your name. Buyers view, download, and pay their invoices in the buyer portal. You can't list or view your buyers' invoices in the console or through the API.

Invoices show the support email, logo, and contact details that you set in **Invoice preferences** on your app's **Payments and payouts** tab in the console. If other apps share the same payment registration, your changes apply to those apps too.

Tax is calculated on each charge. For more information, see [Tax calculation](tax-calculation.md) and [Tax on invoices](tax-on-invoices.md).

## Refunds and disputes
<a name="invoice-refunds"></a>
+ **Refunds** return a payment to a buyer. To request a refund, contact Support. A refund covers the full invoice amount. After you request a refund, Stripe issues it. The tax on the original invoice is reversed automatically, and the buyer is emailed a credit note that references the original invoice. You don't adjust the tax yourself.
+ **Disputes** occur when a buyer challenges a charge with their card issuer, also called a chargeback. To respond to a dispute with evidence, contact Support.

For how refunds and disputes affect tax, see [Tax on refunds and disputes](tax-on-refunds.md).

## Custom charges
<a name="billing-custom-charges"></a>

A custom charge is an amount that your application computes and adds to a buyer's next subscription invoice, such as a professional-services fee or usage that you price yourself. You add custom charges with the `PutCustomCharges` API operation, in addition to the buyer's plan pricing. The buyer must have a subscription.

Custom charges follow these rules:
+ AWS App Monetization adds the charges to the billing period of the buyer's current subscription that contains the current time. You don't specify a period.
+ Each charge has a `chargeId` that you choose. If you submit the same `chargeId` again in the same billing period, AWS App Monetization replaces the existing charge instead of adding it again. Use a value that is unique for the buyer across all billing periods, such as a UUID or your own invoice line ID.
+ If you submit a `chargeId` after its billing period has ended, the request fails with a `ConflictException`. The charge is already recorded. Don't submit it again under a new `chargeId`, because that bills it twice.
+ A request contains 1 to 49 charges, and succeeds or fails as a whole.
+ A billing period holds at most 100 `chargeId` values for each buyer.
+ Amounts are in US dollars.