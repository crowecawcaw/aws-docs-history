

# Product pricing and dimensions

A pricing dimension is one thing you charge for, such as a user, a host, or a gigabyte of data. Every software as a service (SaaS) product needs at least one dimension. A product can have up to 24. Buyers see each dimension's display name and description. Your software reports usage against its API identifier.

## To choose the category (unit of measure)
<a name="product-pricing-dimensions-choose-category-unit-measure"></a>

In the **Pricing** section, choose the **Category** that all dimensions on the product share.

Choose the unit that matches how you charge. The category stays fixed after you create the product.

The category list depends on the product type:
+ **SaaS Subscription**: Bandwidth (Gbps), Bandwidth (Mbps), Data (GB), Data (MB), Data (TB), Host (Hours), Requests, Tiers (Hours), Units, Users (Hours).
+ **SaaS Contract**: Bandwidth (Gbps), Bandwidth (Mbps), Data (GB), Data (MB), Data (TB), Hosts, Requests, Units, Users.

## To define a dimension
<a name="product-pricing-dimensions-define-dimension"></a>

Each dimension has:
+ **Display Name** – Required. The name buyers see. It also appears in billing.
+ **API identifier** – Required. Must start with a letter and use only letters, numbers, and underscores, and must be different for every dimension. Your software sends this identifier when it reports usage to AWS through the metering API. Buyers do not see it, but it appears in billing reports.
+ **Description** – Required. A description buyers see.

Choose **Add Pricing Dimension** for each extra dimension. A delete icon appears on each row when there is more than one. A row you add counts as started: complete it or delete it.

On a new SaaS Subscription product, each dimension's rate is fixed at the USD $0.00000001 test price. After the product is listed publicly, you replace the test rates with real prices.

## How SaaS Contract pricing differs
<a name="product-pricing-dimensions-saas-contract-pricing-differ"></a>

A SaaS Contract product charges up front for a chosen duration instead of monthly by usage. The Pricing section builds in order. Each part appears after you complete the one before it.

1. **Contract Duration** – Select at least one of Monthly, 1 Year, 2 Years, and 3 Years. Each selected duration adds a required price field per dimension (**Price / monthly**, **Price / 1 Year**, **Price / 2 Years**, **Price / 3 Years**). On a new product, these prices are fixed at the USD $0.001 test price. Prices must be greater than 0. When you edit an existing product, the contract durations stay fixed.

1. **Contract type** – Required. With **Buyer can choose multiple options**, the buyer enters a quantity for each dimension, such as 10 admin users plus 50 standard users. With **Buyer can choose only one tier**, the buyer picks a single package, such as Basic, Pro, or Enterprise.

1. **Usage unit category** – Required, from the preceding SaaS Contract list. Usage fees use the same unit, with one exception: for Users and Hosts, usage fees are measured per hour, as Users (Hours) or Host (Hours).

1. **Dimensions** – At least one, up to 24, added with **Add Another Dimension**. Each has a required **Name**, **Description**, and **API identifier**. For a contract, your software uses the API identifier to check what a buyer is entitled to.

## To add usage fees to a contract
<a name="product-pricing-dimensions-add-usage-fees-contract"></a>

A contract can be contract-price only, or also charge pay-as-you-go fees. There are 2 ways to add usage, and a product can use both:
+ **Overage on a dimension** – Select the **Yes, charge buyers additional fees for usage outside of this contract dimension** check box on the dimension. Then fill in the **Display Name of Additional Usage** and **Description of Additional Usage** that appear. The fee reports under the same API identifier as its dimension. Don't use that identifier for a separate usage fee as well. Otherwise, you see **This API name conflicts with an existing usage dimension**.
+ **Separate usage fee** – Under the additional usage fee area, choose **Add Another Usage Fee** (up to 24). Each fee has a required **Display Name**, **Description**, and its own unique **API identifier** that your software reports usage under.

Usage fee rates on a new product are fixed at the USD $0.00000001 test price. A usage fee row you add counts as started: complete it or delete it with the trash icon. For a contract with no usage, leave the checkbox cleared on every dimension and the additional usage fee area empty.

When you edit a no-usage contract product later, the form turns off the usage checkbox and hides the additional usage fee area. To sell the product with usage fees, create a new product.