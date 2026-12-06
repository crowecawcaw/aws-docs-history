

# Products integrated with AWS services

Some AWS Marketplace products are delivered through an AWS service rather than through the seller's website or software that you deploy. You subscribe to the product in AWS Marketplace, and you use it inside the AWS service that it is integrated with. For example, you pull premium container images from Amazon ECR Public, deploy a module in AWS RTB Fabric, or create a connection to a security service edge (SSE) provider in Amazon VPC SSE Connect. Your subscription is checked automatically when you use the product.

With these products, you can use the following pricing models. Depending on the AWS service that the product is integrated with, you might have contract pricing only, or both contract and pay-as-you-go pricing.
+ [Subscribing with upfront commitments (contracts)](#buyer-integrated-contracts)
+ [Subscribing with pay-as-you-go pricing](#buyer-integrated-payg)
+ [Subscribing to free trials](#buyer-integrated-free-trials)

Some products don't show a price. For these products, choose **Request private offer** on the product page, and the seller sends you an offer with negotiated terms that you accept in AWS Marketplace. For more information, see [Private offers in AWS Marketplace](buyer-private-offers.md).

You subscribe on AWS Marketplace, or in the AWS service you are using, and then you use the product through the AWS service that fulfills it:
+ **RTB Fabric module products** are bid-traffic modules from advertising technology vendors that you deploy in the AWS RTB Fabric console.
+ **ECR Public products** are premium container images that a seller hosts in Amazon ECR Public. You authenticate to Amazon ECR Public and pull the images with the ECR pull commands that you already use.
+ **SSE Connect products** are SSE solutions that you connect to your Amazon VPC through SSE Connect.

## Finding these products
<a name="buyer-integrated-finding"></a>

You find products integrated with an AWS service on the AWS Marketplace website, on the AWS Marketplace console, the AWS Marketplace MCP server, or the AWS service you are using. On the AWS Marketplace search, to narrow your search to one of these product types, use the **Delivery method** filter and select the delivery method for the product type: **RTB Fabric Module** for RTB Fabric module products, **ECR Public** for ECR Public products, or **AWS VPC SSE Connect** for SSE Connect products. The product detail page shows the AWS service that the product is delivered through under **Delivery method**, and the **Usage information** section describes what to do in that service after you subscribe.

You can also reach these products from the AWS service itself. For example, the Amazon ECR Public gallery and the AWS RTB Fabric console link to the AWS Marketplace listing.

## What happens after you subscribe
<a name="buyer-integrated-after-subscribe"></a>

You subscribe on AWS Marketplace, and then you use the product through the AWS service that fulfills it. For more information about how to use each product type, see the following:
+ **RTB Fabric module products** – You deploy the module in the AWS RTB Fabric console. For additional information, see [RTB Fabric module documentation](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/discovering-attaching-modules.html).
+ **ECR Public products** – You authenticate to Amazon ECR Public and pull the images with the ECR pull commands that you already use. For additional information, see [Amazon ECR Public documentation](https://docs.aws.amazon.com/AmazonECR/latest/public/what-is-ecr.html).
+ **SSE Connect products** – You connect to your Amazon VPC through SSE Connect.

Your subscription is checked by the AWS service or by the seller when you use the product. Your entitlement is usually active within a few minutes of subscribing. Charges appear on your AWS bill under the product title.

## Subscribing with upfront commitments (contracts)
<a name="buyer-integrated-contracts"></a>

With a contract, you pay upfront for a set quantity of the product for a fixed duration of 1, 12, 24, or 36 months. The seller defines the dimensions that you can purchase, such as access to a repository or a module.

**To subscribe with a contract**

1. On the product detail page, choose **View purchase options** to go to the procurement experience.

1. If the product has multiple available offers, choose one from **Available offers**.

1. Select the contract duration and the quantity for each dimension (if applicable).

1. Review the total, and accept the EULA.

1. Choose **Subscribe**.

Your agreement starts immediately, and you are invoiced for the full contract value. If the seller offered a payment schedule in a private offer, you are invoiced on that schedule instead. To review your current subscriptions, see the subscriptions page in the [AWS Marketplace console](https://console.aws.amazon.com/marketplace/home?region=us-east-1#/subscriptions).

Contracts renew automatically at the end of the term unless you turn off auto-renewal. During the term, you can upgrade a contract to a higher quantity or a higher-value dimension and receive a prorated credit. You can't reduce a contract until renewal.

You can't cancel a contract agreement for these products yourself. To cancel, contact the seller. The seller cancels the agreement, including public-offer agreements, and issues any refund from AWS Partner Central, and you approve the request in the AWS Marketplace console. You can also contact AWS Support.

**Note**  
To request a private offer, choose **Request a private offer** on the product details page. You can also view available private offers on the purchase page or through the private link that the seller provides.

## Subscribing with pay-as-you-go pricing
<a name="buyer-integrated-payg"></a>

Of the products integrated with AWS services, only SSE Connect products support pay-as-you-go pricing. RTB Fabric module products and ECR Public products are contract only.

With usage-based subscriptions, you pay only for what you use. This pay-as-you-go model is similar to many AWS services. Billing for your usage is managed through your AWS bill.

**To subscribe with a usage-based subscription**

1. On the product detail page, choose **View purchase options** to start the subscription process.

1. If the product has multiple available offers, choose one from the **Available offers** dropdown list.

1. Review the **Pricing dimensions** that you're billed for and the price for each dimension. You can search for a specific dimension by entering its name in the search bar above the pricing. Price dimensions are displayed in your preferred currency. For more information, see [Changing your preferred currency](buyer-paying-for-products.md#changing-your-preferred-currency).

1. Choose **Download EULA** to review the terms and conditions for this offer.

1. Review the subscription, and choose **Subscribe** to create an active subscription.

1. To review your current subscriptions, go to [Marketplace subscriptions](https://console.aws.amazon.com/marketplace/home?region=us-east-1#/subscriptions).

## Subscribing to free trials
<a name="buyer-integrated-free-trials"></a>

Some vendors offer free trials so that you can evaluate a product. You can search products and filter to show only those that offer a free trial. All free-trial products display the **Free trial** badge next to the product logo. On the product procurement page, you find the duration of the free trial and what happens when it ends.

What happens when a free trial ends depends on the pricing model:
+ **Subscription (usage-based) free trials** – When the free trial ends, it converts to a paid subscription. You keep access, and you don't need to subscribe again. For more information, see [Free trials that convert automatically](#buyer-integrated-free-trials-auto).
+ **Contract free trials** – When the free trial ends, it expires. To continue, subscribe to a public offer or negotiate a private offer. If you no longer want the product, let the free trial expire.

To view your subscriptions, choose **Manage subscriptions** in the AWS Marketplace console.

**Note**  
Each AWS account can use one free trial per product.

**To subscribe to a contract free trial offer**

1. Sign in to the AWS Marketplace console, and choose **Discover products**.

1. In **Refine results**, go to **Free trial** and select **Free trial**.

1. For **Delivery methods**, select the delivery method for your product type: **RTB Fabric Module**, **ECR Public**, or **AWS VPC SSE Connect**.

1. For **Pricing model**, select **Upfront Commitment** to view products that offer free trials.

1. Select the product.

1. Choose **Try for free** on the product detail page.

1. For **Offer type**, select a free trial option.

1. For **Purchase**, choose **Try for free**.

1. Go to the AWS service to start using the product.

Usage-based (pay-as-you-go) free trials are available only for SSE Connect products. RTB Fabric module products and ECR Public products offer contract free trials, described in the preceding procedure.

**To subscribe to a usage-based free trial offer**

1. Sign in to the AWS Marketplace console, and choose **Discover products**.

1. In **Refine results**, go to **Free trial** and select **Free trial**.

1. For **Delivery methods**, select **AWS VPC SSE Connect**.

1. For **Pricing model**, select **Usage Based**.

1. Select the product.

1. Choose **Try for free**.

1. Review the free trial length, the conversion date, and the pricing after the free trial.

1. Select the acknowledgment check box.

1. Choose **Subscribe**.

1. Go to the AWS service to start using the product.

### Free trials that convert automatically
<a name="buyer-integrated-free-trials-auto"></a>

Before you subscribe, the product procurement page shows the free trial length, the conversion date, and the pricing after the free trial. The page states that the free trial converts automatically to a paid subscription and that you can cancel any time before conversion. To subscribe, accept the conversion terms.

You aren't charged for software usage during the free trial. Starting on the conversion date, you're charged at the seller's pricing.

AWS Marketplace sends an email before conversion: 15 days before (for trials longer than 15 days), 3 days before, and 1 day before. Each email includes how to cancel. For where these emails go and how to add recipients, see [Buyer notifications for AWS Marketplace events](buyer-notifications.md).

AWS Marketplace also sends the `Purchase Agreement Free Trial Converting Soon - Acceptor` event to Amazon EventBridge at each reminder.

### Canceling a free trial
<a name="buyer-integrated-free-trials-cancel"></a>

You can cancel a free trial any time. To cancel, cancel your subscription. For more information, see [Canceling product subscriptions](cancel-subscription.md). You can also follow the guidance in the reminder email.

If you cancel before the conversion date, you aren't charged for software usage during the free trial. If you cancel after the conversion date, you're charged for usage from the conversion date until you cancel. In both cases, your subscription ends, and the seller can end your access.

## Managing and canceling your subscription
<a name="buyer-integrated-managing"></a>

You view and manage subscriptions to these products the same way as your other AWS Marketplace subscriptions. For more information, see [Managing subscriptions in AWS Marketplace](buyer-managing-subscriptions.md).

To stop a subscription, cancel it from your AWS Marketplace subscriptions. For more information, see [Canceling product subscriptions](cancel-subscription.md).

**Note**  
For SSE Connect products, canceling your subscription doesn't remove the connection from the AWS VPC SSE Connect console. To remove it, use the AWS VPC SSE Connect console.