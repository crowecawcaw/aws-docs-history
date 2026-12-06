

# Supported product types for AWS Marketplace private offers

As an AWS Marketplace seller, you can use private offers to sell the following product types: Amazon Machine Images (AMIs), container, professional services, machine learning (ML), software as a service (SaaS), Data as a Service (DaaS), RTB Fabric module, ECR Public, and SSE Connect products. Private offers are negotiated terms used to purchase a product from AWS Marketplace. This topic provides information about private offers for AMI, container, SaaS, DaaS, ML, professional services, RTB Fabric module, ECR Public, and SSE Connect products.

For more information about private offers, see [Preparing a private offer for your AWS Marketplace product](private-offers-overview.md). 

**Topics**
+ [Private offers for AMI products](#supported-products-private-offers)
+ [Private offers for container products](#container-private-offers)
+ [Private offers for professional services products](#proserv-private-offers)
+ [Private offers for SaaS products](#saas-private-offers)
+ [Private offers for DaaS products](#daas-private-offers)
+ [Private offers for RTB Fabric module, ECR Public, and SSE Connect products](#rtb-daas-private-offers)
+ [Private offers for ML products](#ml-private-offers)

## Private offers for AMI products
<a name="supported-products-private-offers"></a>

You can provide private offers pricing for AMI products. 

The offer can be any custom duration for the following:
+ AMI hourly or AMI hourly with annual private offers: up to 12 years (4,380 days). Only AMI hourly with annual private offers or AMI contracts support flexible payment scheduling.
+ AMI contract private offers: up to 12 years (144 months)

  For AMI contracts, private offers don't monitor usage.

  Buyers can manually upgrade to new contract levels at any time. However, it is up to the independent software vendor (ISV) to define contract tiers, enforce service limitations, and advise buyers to manually upgrade their contracts with more units. Only non-tiered pricing-based contracts support upgrades at this time. The contract duration of the private offer can match the public product listing, or can be a custom duration in months (up to 144). 

License entitlements begin on the date the buyer accepts the private offer. 

For AMI private offers with flexible payment schedules, you can set the number of annual instance types agreed to in the contract, for the duration of the contract.

**Note**  
Private offers are not available for monthly billing contracts.

## Private offers for container products
<a name="container-private-offers"></a>

You can provide private offers pricing for container-based product contracts. 

The offer can be any custom duration for the following:
+ Container hourly or container hourly with long term private offers – Up to 12 years (4,380 days). Only container hourly with long term private offers or container contracts support flexible payment scheduling.
+ Container contract private offers – Up to 12 years (144 months)

  For Container contracts, private offers don't monitor usage. Upgrading for container contracts is only possible if you're using non-tiered pricing.

  Buyers can manually upgrade to new contract levels at any time. However, the independent software vendor (ISV) defines the contract tiers, enforces service limitations, and advises buyers to manually upgrade their contracts with more units. Only non-tiered pricing-based contracts support upgrades at this time. The contract duration of the private offer can match the public product listing, or it can be a custom duration in months (up to 144 months). 

License entitlements begin on the date the buyer accepts the private offer. For container private offers with flexible payment schedules, you can set the number of units agreed to in the contract, for the duration of the contract. You can also define a custom hourly price for those same units if the buyer uses more.

**Note**  
Private offers are not available for monthly billing contracts.

## Private offers for professional services products
<a name="proserv-private-offers"></a>

All professional services product offerings are done through private offers. For more information, see [Create private offers](proserv-getting-started.md#proserv-create-offer).

## Private offers for SaaS products
<a name="saas-private-offers"></a>

Software as a service (SaaS) private offer products can't change the pricing level for a given pricing tier based on timing. For example, an offer can't charge $0.80/hour for three months and then change pricing to $0.60/hour thereafter for the same pricing tier. For SaaS contracts, private offers don't monitor usage.

**Note**  
Agentic Commerce products don't support private offers or Concurrent Agreements. They have one usage-based public offer. For more information, see [Requirements and limitations](agentic-commerce-products.md#agentic-commerce-requirements).

Buyers can manually upgrade to new contract levels at any time. However, the independent software vendor (ISV) defines contract tiers, enforces service limitations, and advises buyers to manually upgrade to higher contract tiers when needed. The contract duration of the private offer can match the public product listing, or it can be a custom duration in months (up to 144 months).

Express private offers are available for SaaS contracts and SaaS contracts with pay-as-you-go products. Complex opportunities that don't meet your predefined criteria are automatically routed to your sales team for manual processing. For more information, see [Express private offers](express-private-offers.md).

## Private offers for DaaS products
<a name="daas-private-offers"></a>

You can create private offers for Data as a Service (DaaS) products. Channel partner private offers aren't available for DaaS products at this time. For more information about DaaS products, see [DaaS products in AWS Marketplace](daas-products.md).

## Private offers for RTB Fabric module, ECR Public, and SSE Connect products
<a name="rtb-daas-private-offers"></a>

You can create private offers for RTB Fabric module, ECR Public, and SSE Connect products with the AWS Marketplace Catalog API or in AWS Partner Central.

Private offers for these product types can't change the pricing level for a given pricing tier based on timing. For contract pricing, private offers don't monitor usage.

Buyers can manually upgrade to new contract levels at any time. The contract duration of the private offer can match the public product listing, or it can be a custom duration in months, up to 144 months.

Channel partner private offers aren't available for these product types at this time. Free trials can't be offered through a private offer.

## Private offers for ML products
<a name="ml-private-offers"></a>

Machine Learning (ML) private offer products give specific buyers a different price than your publicly displayed price. The set of terms and agreement between you and the buyer in private offers can differ from the one in the public offer or other private offers.

Private offers work in one of several ways: 
+ **Usage-based with hourly rates** – You can use private offers to provide buyers hourly rates for a custom duration that are different from the publicly available rates. At the end of the offer duration, buyers will automatically be transitioned to the public offer of your product. Existing running instances or endpoints of the products will automatically get billed the rates set in the public offer. If a price change is needed after a private offer has been accepted, you must extend a new private offer and the buyer will need to switch to the new private offer. 
+ **Usage-based with a per-inference rate** – You can use private offers to provide buyers a single per-inference rate for a custom duration that is different from the publicly available rates. To use this option, ensure you've configured [inference pricing](https://docs.aws.amazon.com/marketplace/latest/userguide/machine-learning-pricing.html#ml-pricing-inference) for your product. You can provide private offers with per-inference pricing even when your public offers contains hourly rates, and vice versa. At the end of the offer duration, buyers will automatically be transitioned to the public offer of your product. Existing running instances or endpoints of the products will automatically get billed the rates set in the public offer. If a price change is needed after a private offer has been accepted, you must extend a new private offer and the buyer will need to switch to the new private offer. 
+ **Contract** – Private offers can be a contract with a fixed upfront fee for a specified number of days. The buyer is allowed to use an unlimited number of instances for the entire duration of the contract. At the end of the contract, any instances that continue to run are billed perpetually at the usage-based rates that you set in the private offer, hourly or per-inference. For example, you can create a contract with a fixed upfront fee for 365 days of unlimited use. You also set hourly rates for the private offer. When the buyer accepts this private offer, they pay that upfront fee. When the contract ends, any instances still running are billed at the provided hourly rates. If you’re offering a free private trial by using a contract, ensure you set the correct usage-based rates in the private offer for when the free trial period ends to avoid a free perpetual license.

**Note**  
While contracts provide unlimited usage, you can still view usage data in [Machine Learning seller reports.](https://docs.aws.amazon.com/marketplace/latest/userguide/ml-reporting.html)

You can create and extend multiple private offers to a single buyer. Buyers that you extend the private offers to have the option to choose between the private offers and the public offer. Buyers can only be subscribed to one offer at any given time. They can't be subscribed to both a private offer and the public offer at the same time.

To create a private offer for a specific buyer for SageMaker products, see [Creating private offers for machine learning products](machine-learning-private-offers.md). 