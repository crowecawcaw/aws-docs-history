

# Defining your pricing

Your pricing determines what your customers pay and how you earn revenue. AWS App Monetization supports several pricing models, recommends a pricing model based on your costs and inputs, and lets you create and manage plans. You can define your pricing in the console, with the AWS App Monetization skill, or through the REST API or the AWS SDKs.

**Topics**
+ [Pricing models](#pricing-models)
+ [Using Guided Pricing Strategy](#pricing-guided-strategy)
+ [Creating and managing plans](#pricing-plans)
+ [One-time pricing](#pricing-one-time)

## Pricing models
<a name="pricing-models"></a>

A pricing model determines how a plan charges customers. Each plan uses one of the following pricing models.
+ **Free** — Customers pay nothing.
+ **Subscription** — Customers pay a recurring monthly or annual fee. You can also charge for usage on top of the fee.
+ **Pay as you go** (shown as **Usage based**) — Customers pay only for what they use. A pay-as-you-go plan has no subscription price. Each metric usually has an included quantity of 0, with a unit price or tiers, so customers are charged from the first unit. At checkout, customers provide a payment method but pay nothing, and their usage is billed at the end of each billing period.

A metric is a unit of customer activity that you measure and bill for. You charge for usage by adding usage pricing to a metric in a plan. For more information, see [Adding usage pricing to a metric](#pricing-usage).

In addition to plans, you can sell one-time prices: blocks of units of a metric that customers buy once. For more information, see [One-time pricing](#pricing-one-time).

For more information about creating and managing plans, see [Creating and managing plans](#pricing-plans).

## Using Guided Pricing Strategy
<a name="pricing-guided-strategy"></a>

Guided Pricing Strategy recommends a pricing model and prices based on your application's cost structure and value proposition. It identifies the billable actions in your application, estimates what each is worth to your customers and what it costs you to serve, and proposes plans and rates. You have final authority over your prices.

### Review pricing recommendations
<a name="pricing-recommendations"></a>

To recommend a price, Guided Pricing Strategy estimates what one use of your application is worth to a customer, simulates how potential customers decide whether to buy at each price, and picks the price that earns the most after your costs.

The recommendation draws on the following inputs:
+ **Your customers** – Whether your application is for consumers, prosumers, or enterprises.
+ **Your application's value** – Estimated from what your application does for its users, such as the time it saves them.
+ **Your costs** – Your AWS costs to serve each billable action, and any third-party costs that you provide, such as external API usage. You can have your AWS costs checked before the recommendation. If you skip the check, the costs are estimated.
+ **Your target margin** – The gross margin that you want on each paying customer.
+ **Comparable applications (optional)** – If you choose, the public pricing of similar applications, so that the recommendation reflects what your customers could buy instead. Comparable pricing is used only if you opt in, and only public pricing is used.

Each recommendation has a confidence level of high, medium, or low, with the reason. For example, confidence is low when your AWS costs are estimated rather than checked. You review the inputs behind the recommendation and correct any of them before you continue.

### Simulate revenue and margin
<a name="pricing-simulation"></a>

The simulation tool models how revenue and margins change across pricing scenarios. You adjust rates, tiers, and customer assumptions, and compare the results before you commit to a pricing model.

### Approve the configuration
<a name="pricing-approval-gate"></a>

Guided Pricing Strategy does not create plans, metering hooks, or entitlement checks until you approve the configuration. This approval gate gives you final control over your pricing. You can adjust any recommendation. Your prices don't need to match the recommendation, and choosing different prices doesn't affect how AWS App Monetization works for you.

## Creating and managing plans
<a name="pricing-plans"></a>

A plan combines a pricing model with the metrics you charge for and the access it grants to customers. After you approve a pricing configuration, AWS App Monetization creates your plans. You can also create and manage plans yourself in the console, with the AWS App Monetization skill, or through the REST API or the AWS SDKs.

### How plans are structured
<a name="pricing-plan-structure"></a>

A plan pairs a pricing model with the metrics you charge for. Each plan has a billing cycle, either monthly or annual. A subscription plan also has a price that customers pay on that cycle. A subscription price is in US dollars, greater than 0, with up to two decimal places.

The plans in a single application follow these rules:
+ Your published plans stay within the Published plans per app quota, which is 5 by default. Archived plans don't count toward this quota. For more information, see [Quotas and Regions for AWS App Monetization](quotas-and-regions.md).
+ Each plan must have a different subscription price, regardless of billing cycle. Because a free plan and a pay-as-you-go plan have no subscription price, an application can have only one of each.

Customers can switch between plans. An upgrade takes effect immediately, and the customer is charged a prorated amount. A downgrade takes effect at the end of the current billing period, and nothing is charged at the time of the change. AWS App Monetization decides whether a change is an upgrade or a downgrade as follows:
+ Between two paid plans with different billing cycles, moving from monthly to annual is an upgrade, and moving from annual to monthly is a downgrade, whatever the prices.
+ Moving from the free plan is an upgrade, and moving to the free plan is a downgrade.
+ Otherwise, moving to a plan with a higher price is an upgrade, and moving to a plan with a lower price is a downgrade.

For more information, see [Change and cancel subscriptions](customer-management.md#customer-management-subscriptions).

### Adding usage pricing to a metric
<a name="pricing-usage"></a>

Within a plan, you add usage pricing to a metric to charge customers for how much they use. For each metric, you set an included quantity, which is the number of units included each billing period. The included quantity can be 0.

For usage past the included quantity, you choose one of the following:
+ **Gate** — Usage stops at the included quantity. Entitlement checks for the metric are denied until the billing period resets or the customer moves to a plan with a higher included quantity.
+ **Unit price** — Each additional unit is charged at a single overage price.
+ **Tiers** — Additional usage is priced in bands, each with its own per-unit price. You choose how the bands apply:
  + **Graduated tiers** charge the units in each band at that band's rate, and add the results.
  + **Volume tiers** charge every unit at the rate of the band that the total reaches.

Consider a hypothetical example. The rates in it are for illustration only. Suppose that a metric has two bands: units 1 to 100 at USD $0.10 per unit, and units above 100 at USD $0.08 per unit. If a customer uses 150 units past the included quantity, graduated tiers charge (100 × USD $0.10) \+ (50 × USD $0.08) = USD $14.00. Volume tiers charge all 150 units at USD $0.08, for USD $12.00.

With unit price or tiers, you can also set an optional usage cap. A usage cap is the total number of units per billing period, including the included quantity, after which entitlement checks for the metric are denied. The cap must be at least the included quantity. Units that a customer buys through one-time prices don't count toward the cap. AWS App Monetization doesn't limit the total overage charge, so use a usage cap if you want to bound it.

For more information about defining metrics, see [Metering usage](metering-usage.md). For more information about how AWS App Monetization enforces entitlements at runtime, see [Quota enforcement](metering-usage.md#entitlements).

### Create a plan
<a name="pricing-create-plan"></a>

To create a plan, you give it a name, choose a pricing model, set a billing cycle of monthly or annual, and add usage pricing to the metrics you want to charge for. You can also set a product tax code for the plan's price, and a policy for failed recurring payments. You can create a plan in the console, with the AWS App Monetization skill, or through the REST API or the AWS SDKs. For more information about the access that a plan grants, see [Quota enforcement](metering-usage.md#entitlements). For more information about product tax codes, see [Product tax codes](product-tax-codes.md).

### Failed recurring payments
<a name="pricing-payment-failure"></a>

Each plan has a policy for failed recurring payments. The policy sets the following:
+ The total number of payment attempts, including the first attempt.
+ The number of days over which AWS App Monetization retries the payment.
+ The plan that the subscriber moves to after the final attempt fails.

If you don't set a value, AWS App Monetization uses its default. If you don't choose a plan to move the subscriber to, the subscriber moves to your app's free plan. If your app has no free plan, the subscription ends and the customer loses access.

### Changing or archiving a published plan
<a name="pricing-changing-plans"></a>

After you publish a plan, its configuration is locked. You can't change its price, billing cycle, or included usage. To change a plan's terms, archive it and create a new plan.

To stop offering a plan to new customers, archive it. Ask the AWS App Monetization skill in your coding agent to archive the plan, or call the `ArchivePlan` API operation. After you archive the plan and publish, new customers can't subscribe to it, and existing subscribers keep it until they change or cancel. Archiving a plan frees its name, so you can use the name for a new plan.

## One-time pricing
<a name="pricing-one-time"></a>

A one-time price is a block of units of a single metric that a customer buys once, without a subscription. It works as a top-up: the customer pays a single fee to add the units to their balance. Customers buy one-time prices through the same hosted checkout pages as subscriptions, and a purchase doesn't renew.

A customer can buy and use one-time prices without subscribing to a plan.

One-time-price units work as follows:
+ When a customer uses a metric, AWS App Monetization draws down the customer's plan allowance first. One-time-price units then cover usage past the allowance, until they run out. After that, the plan's usual behavior applies: usage is gated or billed as overage.
+ Units aren't tied to a billing period. Units left at the end of a period carry over to the next one.
+ Units expire 12 months after purchase.
+ If a customer has more than one purchase for a metric, AWS App Monetization uses the oldest purchase first, so the units that expire first are used first.
+ Usage that one-time-price units cover appears on the invoice as a $0 line instead of an overage charge.
+ One-time-price units don't cover usage that a metric prices with volume tiers. With graduated tiers, covered units come off the highest-priced tier first.
+ One-time-price units don't count toward a plan's usage cap.

An application can have up to 100 one-time prices. For more information, see [Quotas and Regions for AWS App Monetization](quotas-and-regions.md).

Unlike a plan, a one-time price isn't locked when you publish it. You can update or delete it.