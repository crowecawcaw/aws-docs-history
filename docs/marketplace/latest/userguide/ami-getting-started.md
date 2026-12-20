

# Understanding AMI-based products in AWS Marketplace

As an AWS Marketplace seller, you can deliver your products to buyers with [Amazon Machine Images (AMIs)](https://docs.aws.amazon.com/glossary/latest/reference/glos-chap.html#AmazonMachineImage). An AMI provides the information required to launch an Amazon Elastic Compute Cloud (Amazon EC2) instance. The following section explains the key concepts for working with AMI-based products.

**Note**  
You can only use one AMI in an AMI product, but you can add versions of that AMI to the product.

**Topics**
+ [Product lifecycle](#ami-product-lifecycle)
+ [AMI product codes](#ami-product-codes)
+ [Change requests](#ami-change-requests)
+ [Pricing models and delivery methods](#ami-product-load-forms)
+ [Annual agreement amendments](#annual-agreement-amendments)
+ [FPGA Products](#ami-fpga-products)

## Product lifecycle
<a name="ami-product-lifecycle"></a>

AMI-based products include one or more versions of the software, plus metadata about the product as a whole. When you create the product, you enter its name. On the **Provide product details** page, you add a description, choose categories, and add keywords so your product appears in relevant searches. You set pricing when you create the public offer under **Step 3: Procurement configuration**.

You also create the first version of the software. This can be just the AMI, or you can include AWS CloudFormation templates or software packages that buyers can use to create their own AMIs. For more information, see [AMI-based product delivery methods](ami-products.md#ami-product-delivery-methods).

For paid products, buyers are billed for the number of installed instances. To meter on a different dimension that your software tracks, such as the number of product users, integrate your product with the AWS Marketplace Metering Service. For more information, see [Configuring custom metering for AMI products with AWS Marketplace Metering Service](custom-metering-with-mp-metering-service.md).

When you create your product, it starts with a status of **Draft**. After you complete the product details and add the first version of your software, you can move the product to **Limited**. Only your account and the accounts on the product's allowlist can access a **Limited** product. When you're ready, you can publish it to the AWS Marketplace catalog to allow buyers to subscribe and purchase your product.

You view your products on the [**Products and services**](https://console.aws.amazon.com/partnercentral/products) page in AWS Partner Central. The **Visibility** column shows each product's status. Products have one of the following statuses:
+ **Draft** – A product that you are still setting up. Complete the product details and delivery configuration, and then choose **Advance to procurement configuration** to move it to **Limited**. For more information, see [Create the listing](ami-single-ami-products.md#ami-create-product).
+ **Limited** – A product is complete after it is submitted to the system and passes all validation in the system. Then the product is released to a **Limited** state. At this point, the product has a detail page that is only accessible to your account and whoever you have allowlisted. You can test your product through the detail page. If necessary, for more information and help, contact the AWS Marketplace Seller Operations team on the [AWS Partner Central and Marketplace Support page](https://us-east-1.console.aws.amazon.com/partnercentral/support?region=us-east-1).
+ **Public** – When you're ready to publish the product so that buyers can view and subscribe to it, choose **Publish**, and then choose **Submit for review**. AWS Marketplace reviews your listing against its [policies](https://docs.aws.amazon.com/marketplace/latest/userguide/product-and-ami-policies.html). Reviews typically take 3 to 5 business days. After the review, the product moves from **Limited** to **Public**.
+ **Restricted** – To stop new buyers from subscribing to your product, choose **Edit visibility**, choose **Restricted**, and then choose **Update visibility**. Existing subscribers keep access, but they can't renew their contracts. The product is no longer visible to the public or available to new buyers. For more information, see [Updating AMI-based product visibility](ami-update-visibility.md).

The lifecycle of an AMI-based product for AWS Marketplace does not end after you publish the first version. You should keep your product up to date with new versions of your software, and with security patches for the base operating system.

As an example of a complete AMI-based product lifecycle, imagine a seller wants to sell their AMI-based product on AWS Marketplace. Following is how the seller creates and maintains the product over time:

1. **Create a product** – The seller creates the product, and publishes version 1.0.0 to AWS Marketplace. Buyers can create instances of version 1.0.0 and use it.

1. **Add a new version** – Later, the seller adds a new feature to the product, and adds a new version, 1.1.0, that includes the feature. Buyers can still use the original version, 1.0.0, or they can choose the new version, 1.1.0.
**Note**  
Unlike new products, new versions are published to full public availability. You can only test them in AWS Marketplace without customers seeing them if the product as a whole is in limited release.

1. **Update product information** – With version 1.1.0 available, the seller lets buyers know about the new feature by updating the product information with new highlight text describing the feature.

1. **Add a minor version** – When the seller fixes a bug in version 1.1.0, they release it by adding a new version 1.1.1. Buyers now have the choice of using version 1.0.0, 1.1.0, or 1.1.1.

1. **Restrict a version** – The seller decides that the bug is serious enough that they don’t want buyers to be able to use version 1.1.0, so they restrict that version. No new customers can then buy 1.1.0 (they can only choose 1.0.0 or 1.1.1), although existing buyers still have access to it.

1. **Update version information** – To help those existing buyers, the seller updates the version information for 1.1.0 with a suggestion to upgrade to version 1.1.1.

1. **Monitor usage** – As buyers purchase and use the product, the seller monitors sales, usage, and other metrics using the AWS Marketplace [Seller reports, data feeds, and dashboards in AWS Marketplace](reports-and-data-feed.md).

1. **Remove the product** – When the product is no longer needed, the seller restricts it. New buyers can no longer subscribe, and existing buyers keep access. For more information, see [Removing a product from AWS Marketplace](removing-products-from-aws-marketplace.md).

In this example, the seller created three different versions of the AMI in the product, but only two were available to new buyers (before removing the product).

To make modifications to versions or the product information, you create [change requests](single-ami-create-change-request.md) in AWS Partner Central.

For detailed instructions on the steps to create and manage your AMI-based product, see [Creating AMI-based products](ami-single-ami-products.md).

## AMI product codes
<a name="ami-product-codes"></a>

A unique product code is assigned to your product when you create it in AWS Marketplace. That product code is associated with the AMI for your product and is used to track usage of your product. Product codes are propagated automatically as buyers work with the software. For example, a customer subscribes and launches an AMI, configures it, and produces a new AMI. The new AMI still contains the original product code, so correct usage tracking and permissions remain in place.

**Note**  
The product *code* is different than the product *ID* for your product. Each product in AWS Marketplace is assigned a unique product ID. The product ID is used to identify your product in the AWS Marketplace catalog, in customer billing, and in seller reports. The product code is attached to instances created from your AMI as instance metadata. When an AMI with that product code is used to create an instance, the customer will get a bill that shows the associated product ID. After you create your product, find the product code and the product ID in AWS Partner Central, in the **Product summary** section of your product's page. To see the product code, choose **Show more**.

As a seller, your software can get the product code for the running Amazon Elastic Compute Cloud (Amazon EC2) instance at runtime from the instance metadata. You can use the product code for extra security, such as validating the product code at product start. You can't make API calls to an AMI's product code until the product has been published into a limited state for testing. For more information about verifying the product code, see [Verifying your software is running on your AWS Marketplace AMI](best-practices-for-building-your-amis.md#verifying-ami-runtime) .

## Change requests
<a name="ami-change-requests"></a>

To make changes to a product or version in AWS Marketplace, you submit a **change request** in AWS Partner Central. Change requests are added to a queue and can take from minutes to days to resolve, depending on the type of request. You see the status of requests on the **Change history** tab of your product.

**Note**  
You can also create change requests by using the [AWS Marketplace Catalog API](https://docs.aws.amazon.com/marketplace-catalog/latest/api-reference/seller-products.html).

The types of changes you can request for AMI-based products include:
+ Update product information displayed to buyers.
+ Update version information displayed to buyers.
+ Add a new version of your product.
+ Restrict a version so that new buyers can no longer access that version.
+ Update the AWS Regions that a product is available in.
+ Update the pricing and instance types for a product.
+ Restrict a product so that new buyers can no longer subscribe to it.

To start one of these changes, see [Create a change request by using self-service](single-ami-create-change-request.md#ami-self-service-change-req). To change your prices, see [Pricing models and delivery methods](#ami-product-load-forms).

To list your AMI product without displaying public pricing, see [Leads-only listings](update-pricing-visibility.md).

### Update change request
<a name="update-change-request"></a>

Change requests that start with an update will load the current details. You then make updates, which overwrite the existing details.

### Add or restrict change request
<a name="add-restrict-requests"></a>

Add and restrict request pairs are specifically for steps and updates that are provisioned after each request succeeds.

For example, if the AMI asset is provisioned to the instances and Regions once added, then they can only be restricted rather than completely removed. This means existing subscribers and users can continue to use the product until their subscription or contract runs out. However, no new subscribers can be added to a product that is in a **Restricted** status.

## Pricing models and delivery methods
<a name="ami-product-load-forms"></a>

You choose a pricing model when you create the public offer for your product, under **Step 3: Procurement configuration**. AMI-based products support **Contract pricing**, **Usage pricing**, **Hourly**, **Free**, and **Bring your own license (BYOL)**. With **Usage pricing**, you define the dimensions that you meter, such as users, hosts, data, or bandwidth. For more information, see [AMI product pricing for AWS Marketplace](pricing-ami-products.md).

You can't change the pricing model later. To use a different pricing model, create a new product.

To change your prices, choose the **Procurement** tab of your product. On the **Public offer** card, choose **Update**, and then choose **Update pricing terms**. The **Update** menu appears after your public offer is released.

You choose a delivery method for each version when you add the version: **AMI (standalone)**, **AMI with CloudFormation**, or **EC2 Image Builder component**. In the AWS European Sovereign Cloud catalog, **AMI (standalone)** and **AMI with CloudFormation** are available, and **EC2 Image Builder component** isn't. With **AMI with CloudFormation**, you can add up to three CloudFormation templates. For more information, see [Add a new version](single-ami-versions.md#single-ami-adding-version).

## Annual agreement amendments
<a name="annual-agreement-amendments"></a>

Hourly annual (annual) plan amendments allow your buyers to make the following changes to their existing plans:
+ Switch between Amazon EC2 instance type families
+ Switch between Amazon EC2 instance type sizes
+ Add a new instance type
+ Increase the quantity of an existing instance type in the agreement

Buyers can make a change as long as the prorated cost of the change is greater than zero (they can't lower the value of the subscription). The prorated cost of the newly added Amazon EC2 instances is based on the annual cost of the instance type adjusted for the remaining term of the agreement. When switching instance types, the prorated cost of the removed Amazon EC2 instance type is deducted from the prorated cost of the newly added Amazon EC2 instance type.

No additional action is required to enable amendments on AMI annual products. Amendments are supported on all agreements made from public offers and agreements from private offers that don't use installment plans.

You can see the amendments made by your buyers on the following dashboards:
+ [Agreements and renewals dasboard](https://docs.aws.amazon.com/marketplace/latest/userguide/agreements-renewals-dashboard.html) – The list of amended agreements.
+ [Billed revenue dashboard](https://docs.aws.amazon.com/marketplace/latest/userguide/billed-revenue-dashboard.html) – Charges to the customer.
+ [Collections and disbursement dashboard](https://docs.aws.amazon.com/marketplace/latest/userguide/collections-disbursement-dashboard.html) – The disbursement.

## FPGA Products
<a name="ami-fpga-products"></a>

FPGA (Field Programmable Gate Array) products are specialized AMI products that support F2 instance types with Amazon FPGA Image (AFI) configurations. Unlike standard AMIs, FPGA products include AFI IDs that are dynamically loaded by the AMI for hardware acceleration on supported instance types.

**Key characteristics:**
+ FPGA products support F2 instance types exclusively for FPGA acceleration.
+ Each product version can include one or more AFI IDs, with a maximum of 15 AFI IDs per version.
+ AFIs are loaded on-the-fly rather than launched like AMIs, providing dynamic hardware acceleration capabilities.
+ When you add new regions to your FPGA product, automated regional AFI cloning is performed by AWS Marketplace to ensure your product is available across supported AWS Regions.
+ While FPGA products can be offered on other instance types, the AFIs will only be loaded and provide hardware acceleration on F2 instance types. On other instance types, the AMI functions without the FPGA acceleration capabilities.

FPGA products are ideal for compute-intensive workloads requiring specialized hardware acceleration such as genomics research, financial analytics, real-time video processing, big data analytics, and machine learning inference. The dynamic loading of AFIs enables buyers to use FPGA acceleration without managing the underlying FPGA infrastructure.