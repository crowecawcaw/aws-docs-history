

# Onboarding customers to your product

A buyer subscribes to your product on the AWS Marketplace website, or, where supported, from the fulfilling AWS service. When the buyer accepts your offer, AWS Marketplace creates an agreement and a license for the subscription, and the buyer moves to the fulfillment experience to start using the product. How the buyer starts using the product depends on your product type.
+ **RTB Fabric module products** – The buyer deploys your module in the AWS RTB Fabric console, and AWS RTB Fabric verifies the subscription before the module runs. To learn more, see [RTB Fabric module documentation](https://docs.aws.amazon.com/rtb-fabric/latest/userguide/discovering-attaching-modules.html).
+ **ECR Public products** – The buyer authenticates to Amazon ECR Public and pulls your images with the container tools they already use. Amazon ECR Public verifies the buyer's entitlement each time an image is pulled. For more information, see [Amazon ECR Public documentation](https://docs.aws.amazon.com/AmazonECR/latest/public/what-is-ecr.html).
+ **SSE Connect products** – The buyer activates the connection in the AWS VPC SSE Connect console to start using the product.

For how you set usage instructions and associate your asset so that buyers can fulfill the product, see [Creating your product](additional-product-types-creating.md).