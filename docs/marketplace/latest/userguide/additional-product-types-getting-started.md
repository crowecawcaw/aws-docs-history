

# Getting started with products integrated with AWS services

Products integrated with AWS services share a create path, prerequisites, and the way buyers find and buy them. These products differ in how they are delivered and fulfilled. This topic describes each type, the prerequisites, and how buyers can discover and subscribe to these products on AWS Marketplace.

The following list describes each product type and how buyers receive it:
+ **RTB Fabric module products.** Advertising technology vendors sell bid-traffic modules. Buyers can subscribe to these products on AWS Marketplace or directly from the RTB Fabric console, and then deploy your module through the AWS RTB Fabric service.
+ **ECR Public products.** You sell premium container images and Open Container Initiative (OCI) images that you host in your Amazon ECR Public repository. Buyers subscribe on AWS Marketplace, then authenticate to Amazon ECR Public and pull the images with the ECR pull commands they already use.
+ **SSE Connect products.** You sell Security Service Edge (SSE) products that buyers can subscribe to on AWS Marketplace or directly from the AWS VPC SSE Connect console, and then connect through the SSE Connect service. The AWS service team co-owns the fulfillment configuration and the post-purchase experience.

**Note**  
At launch, RTB Fabric module products and SSE Connect products are available to a limited set of sellers on an allow-list basis. ECR Public products are open to all sellers and are not allow-listed. For more information or to request access, contact AWS Marketplace Seller Operations on the [AWS Partner Central and Marketplace Support page](https://us-east-1.console.aws.amazon.com/partnercentral/support?region=us-east-1).

## Prerequisites
<a name="additional-product-types-prerequisites"></a>

Before you create one of these products, make sure that you meet the following prerequisites:
+ You are a registered AWS Marketplace seller with a complete public profile. For paid products, you also provide your tax and banking information and a disbursement method.
+ Your seller account is enabled for the product type that you want to create. In some cases, publishing a product with an AWS service is available on an allow-list basis only. If that applies to your product type, make sure that your seller account is on the allow list. For more information, contact AWS Marketplace Seller Operations on the AWS Partner Central and Marketplace Support page.
+ You have IAM permissions to call the AWS Marketplace Catalog API.
+ You have the asset that your product delivers ready in the corresponding AWS service. After you publish the product on AWS Marketplace, which creates the product ID, you associate that product ID with your asset in the service's console. The asset depends on the AWS service you are working with:
  + **RTB Fabric module products.** You have your module in the AWS RTB Fabric service. You associate your AWS Marketplace product ID with the module in the AWS RTB Fabric console.
  + **ECR Public products.** You have your premium container repository in Amazon ECR Public. You associate your AWS Marketplace product ID with the repository in the Amazon ECR console.
  + **SSE Connect products.** You have your asset ready in the SSE Connect service, and you coordinated the fulfillment configuration with the AWS service team, which co-owns the post-purchase experience. You associate your AWS Marketplace product ID with your asset in the AWS VPC SSE Connect console.

## How buyers find and buy your product
<a name="additional-product-types-finding"></a>

You find products integrated with AWS services on the AWS Marketplace website, on the AWS Marketplace console, the AWS Marketplace Model Context Protocol (MCP) server, or the console of the AWS service that fulfills the product. On the AWS Marketplace search, to narrow your search to these products, use the **Delivery method** filter and select the delivery method for the product type, such as **RTB Fabric Module**. The product detail page shows the AWS service that the product is delivered through under **Delivery method**, and the **Usage information** section describes what to do in that service after you subscribe.

While you test your product, you keep it in the `Limited` state and add the AWS accounts that are allowed to view it to an allowlist. Products in the `Limited` state don't appear in AWS Marketplace search for public customers not allowlisted to view the listing.

Buyers can also find your product in the AWS service that fulfills it. Each service shows the products available on that service:
+ **RTB Fabric module products.** The AWS RTB Fabric console.
+ **ECR Public products.** The Amazon ECR Public Gallery.
+ **SSE Connect products.** The SSE Connect service console.

## Next steps
<a name="additional-product-types-next-steps"></a>

After you complete the required prerequisites, you can create and configure your product.