

# Products Integrated with AWS Services in AWS Marketplace

With products integrated with AWS services, you can publish a listing on AWS Marketplace for software that buyers use through an AWS service. For RTB Fabric module products, buyers use the module through AWS RTB Fabric. For ECR Public products, buyers pull premium container images from your Amazon ECR Public repository. For SSE Connect products, buyers use the product through the SSE Connect service. Buyers subscribe in AWS Marketplace or in the AWS service console, and the AWS service verifies their entitlement and delivers the software. For SSE Connect products, both the AWS service and you verify entitlement: the SSE Connect service gates access, and you verify the buyer's subscription by calling `GetEntitlements` for contract agreements, or by using the `License Updated` event for pay-as-you-go subscriptions. You are not responsible for account creation, resource provisioning, or access management; the AWS service handles fulfillment, and you remain responsible for the software itself and, in some cases, for any usage you meter. This chapter covers the following product types:
+ **RTB Fabric module products** – Advertising technology vendors sell bid-traffic modules that buyers deploy in the AWS RTB Fabric console.
+ **ECR Public products** – You sell premium container images that you host in your Amazon ECR Public repository.
+ **SSE Connect products** – You sell a product that buyers can subscribe to on AWS Marketplace or directly from the AWS VPC SSE Connect console, and then use through the SSE Connect service.

Each product integrated with an AWS service is published with a delivery option that defines how the product behaves on AWS Marketplace, including the supported pricing models, which pricing dimensions the AWS service provides, and where buyers go to use the product. After you create your initial product, you can submit change requests and configure its properties in AWS Marketplace, including your product description, pricing, and so on. Where your delivery option requires it, you also configure metering or entitlement integration. The following topics provide you with information that you need to get started.

**Note**  
At launch, RTB Fabric module products and SSE Connect products are available only to a limited, approved set of sellers. ECR Public products aren't allow-listed and are open to all sellers. For more information or to request access, contact AWS Marketplace Seller Operations. For contact details, see [AWS Partner Central and Marketplace Support on the AWS website](https://us-east-1.console.aws.amazon.com/partnercentral/support?region=us-east-1).

For assistance with your products integrated with AWS services, contact the AWS Marketplace Seller Operations team on the AWS Partner Central and Marketplace Support page.

**Topics**
+ [Getting started with products integrated with AWS services](additional-product-types-getting-started.md)
+ [Product lifecycle for products integrated with AWS services](additional-product-types-lifecycle.md)
+ [Creating your product](additional-product-types-creating.md)
+ [Marking your products public](additional-product-types-marking-public.md)
+ [Usage instructions](additional-product-types-usage-instructions.md)
+ [Pricing](additional-product-types-pricing.md)
+ [Creating a free trial](additional-product-types-free-trials.md)
+ [Onboarding customers to your product](additional-product-types-onboarding.md)
+ [Accessing the AWS Marketplace Metering and Entitlement Service APIs](additional-product-types-metering.md)
+ [Reporting](additional-product-types-managing.md)
+ [Code examples](additional-product-types-code-examples.md)