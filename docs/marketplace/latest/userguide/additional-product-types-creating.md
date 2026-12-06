

# Creating your product

You create these product types the same way as you would with other product types in AWS Marketplace: in AWS Partner Central or with the AWS Marketplace Catalog API. You create an initial product page, configure product settings, integrate the pricing model for your product (integrating with the appropriate AWS Marketplace API operations when applicable), and set up delivery. The steps that set up delivery and fulfillment differ by the AWS service that you are integrating with. This topic covers the shared create steps once, and then describes how you integrate and deliver each type.

Broadly, the steps are:
+ Create the product in AWS Marketplace.
+ Associate the asset from the AWS service with the product that you created.
+ Integrate with subscription, contract, or contract-with-consumption APIs within AWS Marketplace when applicable.
+ Test the product's integration with AWS Marketplace when applicable.
+ Submit your product for launch.

The following procedure shows you how to create a product in AWS Marketplace.

**Topics**
+ [Create a product](#additional-product-types-creating-create-product)
+ [Creating an initial product page](#additional-product-types-creating-product)
+ [Private offers](#additional-product-types-creating-private-offers)

## Create a product
<a name="additional-product-types-creating-create-product"></a>

Use the following procedures to create and configure the product, and then to test and launch it.

**To create and configure the product**

1. **Decide to list a product on AWS Marketplace.** Have a product that is integrated with an AWS service and that you want to sell in AWS Marketplace. The AWS service that you are integrating with determines how buyers receive your product and which pricing options you can offer. Confirm with that service's onboarding documentation that your product is ready to be listed.

1. **Determine pricing and offer type.** Products integrated with an AWS service use contract pricing: the buyer pays up front for a term of 1, 12, 24, or 36 months and receives an entitlement for that term. Depending on the AWS service that you are integrating with, you can also offer pay-as-you-go usage pricing or a contract with consumption. RTB Fabric module and ECR Public support contract pricing only; SSE Connect also supports usage pricing and contract with consumption. All integrations support free trials, private offers with custom terms and durations, flexible payment schedules, and renewals. You define the units that buyers purchase as dimensions on the product. For more information, see [Plan your pricing](https://docs.aws.amazon.com/marketplace/latest/userguide/saas-prepare.html#plan-pricing).

1. **Collect your assets.** Collect the assets that you need to submit your product. Assets include the following:
   + Provide a product logo URL, which is a publicly accessible Amazon S3 URL that points to a clear image of the product logo.
   + Provide an End User License Agreement (EULA) URL, which is a PDF in an Amazon S3 bucket.
   + Identify the service-side asset that you associate with the product: your module in AWS RTB Fabric, your repository in Amazon ECR Public, or your asset in SSE Connect.
   + Provide product information such as the title, description, categories, and keywords in AWS Partner Central or with the AWS Marketplace Catalog API.
   + Provide support information, such as email addresses and URLs for support channels.

1. **Create your product on AWS Marketplace using AWS Partner Central.** Create the product in AWS Partner Central or with the AWS Marketplace Catalog API. In AWS Partner Central, do the following:

   1. Open the [**Products and services**](https://console.aws.amazon.com/partnercentral/products) page.

   1. Choose **Create product**.

   1. Choose **Software**.

   1. Choose the AWS service that you are integrating with, such as AWS RTB Fabric or SSE Connect. For ECR Public, choose **Container**, and then **ECR Public**. A product has one delivery option, which identifies the AWS service that you are integrating with, and you can't change it after you create the product.

   1. Add your product information.

   1. Add the delivery option with its usage instructions.

   1. Release your product to the `Limited` state. Released products have `Limited` visibility: only your account, and buyer accounts that you add to the product's allowlist, can see and subscribe to them. Use `Limited` visibility to test your integration end to end.

   Your product ID and product code are shown on the product overview page in AWS Partner Central and are available from the Catalog API.
**Note**  
Your product must remain at a reduced price so that you and the AWS Marketplace Seller Operations team can test it without incurring a large cost. We ask you for the product's actual price when you request public visibility.

1. **Create an offer on AWS Marketplace.** A product can have one paid public offer, and can also add a free trial. If you want buyers to request pricing instead of subscribing, release the product without a public offer and turn on **Request private offer**. Interested buyers contact you through the product page, and you send them a private offer.

   1. Create a public offer with your contract pricing, EULA, support terms, and renewal terms.

   1. Release the offer.

**To test and launch the product**

1. **Open the AWS service console and associate your asset with the product.** Your solution exists in two places: the listing in AWS Marketplace and the asset that buyers use in the AWS service. After you release the product to the `Limited` state, open the console for the AWS service that you are integrating with, and link the two using your AWS Marketplace product ID. The AWS service uses this association to verify a buyer's entitlement before granting access, so complete it before you test a subscription. For SSE Connect products, both the AWS service and you verify entitlement: you verify by calling `GetEntitlements` for contract agreements, or by using the `License Updated` event for pay-as-you-go subscriptions. The steps depend on the service:
   + **ECR Public** – In the Amazon ECR console, create a public repository, choose **Premium content**, and associate the repository with your AWS Marketplace product ID. For more information, see [Amazon ECR Public documentation](https://docs.aws.amazon.com/AmazonECR/latest/public/public-premium-products.html).
   + **RTB Fabric module** – In the AWS RTB Fabric console, register your module and enter your AWS Marketplace product ID. For more information, see [RTB Fabric module documentation](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/discovering-attaching-modules.html).
   + **SSE Connect** – In the AWS VPC SSE Connect console, register as an SSE provider and associate your AWS Marketplace product ID with your provider configuration.

1. **Integrate with AWS Marketplace for entitlement and metering.** In most cases, the AWS service that you are integrating with verifies entitlement (for example, RTB Fabric or Amazon ECR Public). However, there are cases where you must verify entitlements and meter usage:
   + **Contract pricing, entitlements validated by the AWS service** – No integration is required to grant access. The AWS service validates entitlements as the customer uses your product.
   + **Contract pricing, entitlements validated by you** – To check a buyer's entitlements, call `GetEntitlements` with your product code. To check whether an agreement is a free trial, call `DescribeAgreement` and look for the free trial summary, or call `GetAgreementTerms` and look for a free trial pricing term. For more information, see [Checking entitlements](additional-product-types-metering.md#additional-product-types-metering-contract).
   + **Usage pricing or contract with consumption** – When needed, report the buyer's usage with `BatchMeterUsage`, identifying the buyer by license ARN and AWS account ID. Usage is billed on the second and third day of the following month. For more information, see [Metering for usage](additional-product-types-metering.md#additional-product-types-metering-payg).

1. **Test your product.** After integration, subscribe to your own product to evaluate the customer experience:
   + Review product information.
   + Examine purchase options.
   + Process test payments.
   + Verify links to your product website.
   + Validate the end-to-end experience with the AWS service.

1. **Submit your product for launch.** When you are ready, choose **Update visibility**. You set the product's price, and the AWS Marketplace Seller Operations team reviews your product before visibility can become `Public`.

Next, to keep your systems in sync with AWS Marketplace, you can subscribe to the seller events for agreements created, renewed, amended, cancelled, and ended.

## Creating an initial product page
<a name="additional-product-types-creating-product"></a>

You can use your product metadata to create an initial product page in the AWS Marketplace catalog, using AWS Partner Central. You can then add product information, product usage instructions, and public offer details. Optionally, you add accounts to the allowlist to test the product.

You can use AI-assisted product listing in AWS Partner Central Agents to generate product information from a website URL or uploaded documents. It scores listing quality against AWS Marketplace standards and gives field-level recommendations. For more information, see [AI-assisted product listing](https://docs.aws.amazon.com/marketplace/latest/userguide/ai-assisted-product-listing.html).

**To create the product page**

1. Open the [**Products and services**](https://console.aws.amazon.com/partnercentral/products) page in AWS Partner Central, and sign in to your seller account.

1. Create the product:

   1. Choose **Create Product**.

   1. Choose **Software**.

   1. Choose the AWS service that you are integrating with, such as AWS RTB Fabric or SSE Connect. For ECR Public, choose **Container**, and then **ECR Public**.

1. Generate a product ID and product code. You can also add optional tags to support tag-based authorization.

1. In **Step 1: Product details**, provide the product details: product title, SKU, short description, long description, product logo URL, highlights, product categories, keywords, product video URL, resources, and support information.

1. In **Step 2: Delivery configuration**, AWS Marketplace redirects you to the AWS service console to associate your asset, depending on the AWS service that you are integrating with:
   + **ECR Public** – Associate your public repository with your AWS Marketplace product ID. For more information, see [Amazon ECR Public documentation](https://docs.aws.amazon.com/AmazonECR/latest/public/public-premium-products.html).
   + **RTB Fabric module** – Associate your module with your AWS Marketplace product ID. For more information, see [RTB Fabric module documentation](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/discovering-attaching-modules.html).
   + **SSE Connect** – Associate your SSE Connect configuration with your AWS Marketplace product ID.

   From **Step 2**, you can also add usage instructions. Usage instructions tell customers the next steps to start using your product. They appear on the product detail page before purchase, and they are shown to the buyer again on the fulfillment page after purchase. Provide usage instructions that help the buyer successfully configure and use your product: assume that the reader is interested but uninformed, include all configuration settings and special steps, and be clear and complete.

**To configure procurement and testing**

1. In **Step 3: Procurement configuration**, you define what buyers purchase and how they pay: dimensions, pricing model, and public offer terms. The pricing strategies available depend on the AWS service that you are integrating with: contract only, usage only, contract and usage, or contract with consumption.


**Pricing models and dimension types by AWS service**  

<table>
<thead>
  <tr><th>AWS service</th><th>Pricing models available</th><th>Dimension types</th></tr>
</thead>
<tbody>
  <tr><td>Amazon ECR Public</td><td>Contract</td><td><code>Entitled</code></td></tr>
  <tr><td>AWS RTB Fabric</td><td>Contract</td><td><code>Entitled</code></td></tr>
  <tr><td>SSE Connect</td><td>Contract, pay-as-you-go, and contract with consumption</td><td><code>Entitled</code> and <code>ExternallyMetered</code></td></tr>
</tbody>
</table>


   Create a public offer and choose the pricing model:
   + **Contract** – Buyers pay up front for a term. Set a price per `Entitled` dimension for 1, 12, 24, or 36 months.
   + **Pay-as-you-go** – Buyers pay for what they use. Set a price per unit per `ExternallyMetered` dimension, report usage with `BatchMeterUsage`, and bill monthly.
   + **Contract with consumption** – Combine both.

   Define your dimensions. A dimension is a unit that buyers purchase, for example access to a repository, a module, or an SSE provider. Provide a key, display name, description, and unit. In **Purchasing options**, select the contract duration. For ECR Public and RTB Fabric module products, use a single dimension per contract to avoid confusing the buyer about how purchasing multiple dimensions affects entitlement on the AWS service. Add the price per dimension.
**Tip**  
Keep prices low while the product is `Limited` for testing. Set real prices before you request public visibility. Buyers can't see test prices.

   State your refund policy. Choose the Standard Contract for AWS Marketplace or upload your own EULA PDF. Add offer availability, and then review and create the offer.

1. (Optional) Add a free trial of 7 to 90 days. For contract pricing, the trial is a separate public offer alongside your paid offer and grants one or more `Entitled` dimensions. For usage pricing, the trial is part of the paid usage offer and grants a number of units of an `ExternallyMetered` dimension. A buyer who starts a trial receives an entitlement that expires at the end of the trial. Usage-pricing free trials automatically convert to a paid subscription.

1. (Optional) Choose a leads-only listing. If you negotiate every deal, don't create a paid public offer. In **Step 3: Procurement configuration**, turn on **Request private offer**. Buyers see the request button instead of subscribe, and you send each buyer a private offer. You can still publish a free trial offer on a leads-only listing. **Request private offer** requires AWS Customer Engagement (ACE) eligibility.

1. In **Step 4: Testing and integrations**, use the **Share with others for testing** card to add test accounts to the allowlist. While the product is `Limited`, only your account can see it. Add the AWS account IDs of your test buyers so that they can view and subscribe to the product. The testing available differs based on your pricing strategy. While the product is `Limited`, to see the listing as buyers see it, choose **View on AWS Marketplace**.

## Private offers
<a name="additional-product-types-creating-private-offers"></a>

After your public offer is released, you can create private offers for individual buyers with negotiated prices, custom contract durations of up to 144 months, future start dates, flexible payment schedules, and renewals. Private offers inherit your product's dimensions and the pricing models allowed by the AWS service.