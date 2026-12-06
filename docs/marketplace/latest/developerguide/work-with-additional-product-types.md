

The AWS Marketplace API Reference was restructured. For more information about the supported API operations, see the [AWS Marketplace API Reference](https://docs.aws.amazon.com/marketplace/latest/APIReference/Welcome.html).

# Working with products integrated with AWS Services

You can use the AWS Marketplace Catalog API to create and manage RTB Fabric module, ECR Public, and SSE Connect products. These product types share the same generic `Product@1.0` entity. The delivery option that you add to the product differentiates one type from another. You add the delivery option with the `AddDeliveryOption` change type.

You create these products in AWS Partner Central or with the AWS Marketplace Catalog API. When you use the Catalog API, you work in the US East (N. Virginia) Region and the `AWSMarketplace` catalog, the same as other AWS Marketplace product types.

Because these product types share the same entity and the same Catalog API change types, the examples on this page are written once and call out the differences for each type. For the seller-facing concepts, pricing models, and fulfillment steps for these product types, see [Products Integrated with AWS Services in AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/additional-product-types.html) in the *AWS Marketplace Seller Guide*.

Each product type maps to a delivery-option `Type` string that identifies the product type, and you can't change the `Type` after you create the product. The following table lists the delivery-option `Type` string for each product type.


| Product type | Delivery option `Type` string | 
| --- | --- | 
| Amazon ECR Public | ecr-public-premium | 
| RTB Fabric module | rtb-module | 
| SSE Connect | sse-connect | 

**Topics**
+ [Order of operations for a first listing](#work-with-additional-product-types-order-of-operations)
+ [Delivery options by product type](#work-with-additional-product-types-delivery)
+ [Pricing and offer change types](#work-with-additional-product-types-pricing)
+ [Metering and checking entitlements](#work-with-additional-product-types-metering)
+ [Catalog API commands for ECR Public and SSE Connect products](#work-with-additional-product-types-commands)

## Order of operations for a first listing
<a name="work-with-additional-product-types-order-of-operations"></a>

To create a first listing for one of these product types, you submit one change set that creates the product, sets its details, adds a delivery option, and adds pricing dimensions. You then release the product, set targeting, and create and release an offer. The change types are the same for all of these product types. The delivery option type string and the dimension types differ by product type, as described in the notes before the following example.

You submit the create steps in a single change set with the following change types, in order:

1. [CreateProduct](work-with-seller-products.md#create-product) – Creates the `Product@1.0` entity in the `Draft` state.

1. [UpdateInformation](work-with-seller-products.md#update-information) – Sets the product title, description, and other product details.

1. `AddDeliveryOption` – Adds the delivery option that identifies the product type. The delivery option type string differs by product type.

1. [AddDimensions](work-with-seller-products.md#add-dimensions) – Adds the pricing dimensions. Use the `Entitled` dimension type for contract pricing and the `ExternallyMetered` dimension type for pay-as-you-go pricing.

The following example shows the single change set. Each change type uses the generic `Product@1.0` entity type. Replace the delivery option type string and the dimension type with the values for your product type, as noted before the example.
+ The delivery option `Type` is `ecr-public-premium` in this example. Use `rtb-module` for an RTB Fabric module product or `sse-connect` for an SSE Connect product.
+ The dimension `Types` value is `Entitled` for contract pricing, `ExternallyMetered` for pay-as-you-go pricing, or both. Amazon ECR Public products use `Entitled` only.
+ `Categories` must match the AWS Marketplace category names exactly, or the change fails with `INVALID_CATEGORY_NAMES`.

```json
POST /StartChangeSet HTTP/1.1
Content-type: application/json

{
  "Catalog": "AWSMarketplace",
  "ChangeSet": [
    {
      "ChangeType": "CreateProduct",
      "ChangeName": "CreateProduct",
      "Entity": { "Type": "Product@1.0" },
      "DetailsDocument": {}
    },
    {
      "ChangeType": "UpdateInformation",
      "Entity": { "Type": "Product@1.0", "Identifier": "{{$CreateProduct.Entity.Identifier}}" },
      "DetailsDocument": {
        "ProductTitle": "{{Example product title}}",
        "ShortDescription": "{{A short description of the product}}",
        "LongDescription": "{{A longer description of the product}}",
        "Highlights": ["{{First highlight}}", "{{Second highlight}}"],
        "SearchKeywords": ["{{keyword1}}", "{{keyword2}}"],
        "Categories": ["{{Security}}"],
        "LogoUrl": "{{https://amzn-s3-demo-bucket.s3.amazonaws.com/logo.png}}",
        "SupportDescription": "{{How buyers reach your support team}}"
      }
    },
    {
      "ChangeType": "AddDeliveryOption",
      "Entity": { "Type": "Product@1.0", "Identifier": "{{$CreateProduct.Entity.Identifier}}" },
      "DetailsDocument": {
        "DeliveryOptions": [
          {
            "Details": {
              "DeliveryOptionDetails": {
                "Type": "ecr-public-premium",
                "UsageInstructions": "Instructions shown to the buyer after purchase"
              }
            }
          }
        ]
      }
    },
    {
      "ChangeType": "AddDimensions",
      "Entity": { "Type": "Product@1.0", "Identifier": "{{$CreateProduct.Entity.Identifier}}" },
      "DetailsDocument": [
        {
          "Key": "image_access",
          "Name": "{{Example dimension}}",
          "Description": "{{Description of the dimension}}",
          "Unit": "Units",
          "Types": ["Entitled"]
        }
      ]
    }
  ]
}
```

After the change set completes, the product is in the `Draft` state. You then complete the listing with the following steps:

1. Set up delivery for your product type. For some product types, you can't move the product to the `Public` state until the fulfilling AWS service confirms that delivery is set up. For the per-type delivery steps, see [Delivery options by product type](#work-with-additional-product-types-delivery).

1. Call the [ReleaseProduct](work-with-seller-products.md#release-product) change type to validate and publish the product.

1. Call the [UpdateTargeting](work-with-seller-products.md#update-targeting) change type to set the AWS accounts that can view the product while it is in the `Limited` state.

1. Create and release a public offer. For more information, see [Pricing and offer change types](#work-with-additional-product-types-pricing).

The `start-change-set` command returns a `ChangeSetId` value. To monitor a change set, see [Monitoring a change set](work-with-ec2-image-builder-products.md#monitor-changeset).

## Delivery options by product type
<a name="work-with-additional-product-types-delivery"></a>

You add a delivery option with the `AddDeliveryOption` change type. The delivery option type string and the way you confirm delivery differ by product type. The following list describes the delivery and fulfillment differences for each type.
+ **Amazon ECR Public products** – You associate your Amazon ECR Public repository with the product in the Amazon ECR console. Amazon ECR confirms the association before you can move the product to the `Public` state. After a buyer subscribes, the buyer authenticates to Amazon ECR Public and pulls your images with the container tools they already use. Amazon ECR Public checks the buyer's subscription each time an image is pulled.
+ **RTB Fabric module products** – You associate your module with the product in the AWS RTB Fabric console in the US East (N. Virginia) Region. After a buyer subscribes, the buyer deploys your module in the RTB Fabric console.
+ **SSE Connect products** – You provide usage instructions on the delivery option that are shown to the buyer after purchase. After a buyer subscribes, the buyer activates the connection in the SSE Connect console. Both the SSE Connect service and you verify entitlement. As the SSE provider, you verify the buyer's subscription by calling `GetEntitlements` for contract agreements, or by using the `License Updated` event for pay-as-you-go subscriptions.

## Pricing and offer change types
<a name="work-with-additional-product-types-pricing"></a>

You set pricing on the offer, not on the product. These product types support contract pricing. SSE Connect products support contract, pay-as-you-go, and contract with consumption pricing. With contract pricing, buyers choose the quantity of each dimension and a contract duration of 1, 12, 24, or 36 months. A pay-as-you-go-only offer uses `PricingModel` `Usage` with a `UsageBasedPricingTerm` and no upfront term. A usage-only offer can't include a `RenewalTerm`; the API rejects it. Amazon ECR Public and RTB Fabric module products use contract pricing only. For the pricing models that each type supports, see [Products Integrated with AWS Services in AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/additional-product-types.html) in the *AWS Marketplace Seller Guide*.

You create the offer with the [CreateOffer](work-with-private-offers.md#create-offer) change type, set pricing with the `UpdatePricingTerms` change type, and then publish the offer with the [ReleaseOffer](work-with-private-offers.md#release-offer) change type. The offer change types are the same as for other AWS Marketplace product types. The pricing terms that you use depend on your pricing model:
+ `ConfigurableUpfrontPricingTerm` – Use for contract pricing, with `Entitled` dimensions.
+ `UsageBasedPricingTerm` – Use for pay-as-you-go pricing, with `ExternallyMetered` dimensions.
+ `FreeTrialPricingTerm` – Use to offer a free trial.

The following offer rules apply to these product types:
+ A public contract offer must include a renewal term (`UpdateRenewalTerms`).
+ A product can carry one paid public offer plus a free-trial offer.
+ `UpdateSupportTerms` is available for public offers only.

You can also set the `UpdateLegalTerms` and `UpdateRenewalTerms` change types on the offer. For the full offer and pricing workflow, the request syntax, and the field descriptions for each of these change types, see [Work with offers using the AWS Marketplace APIs](work-with-offers.md).

## Metering and checking entitlements
<a name="work-with-additional-product-types-metering"></a>

How you meter usage and check entitlements depends on the pricing model. Contract agreements don't call the AWS Marketplace Metering Service. Pay-as-you-go agreements report usage with the `BatchMeterUsage` operation.

**Contract pricing products don't call the Metering Service**  
Amazon ECR Public and AWS RTB Fabric products use contract pricing only and never call the AWS Marketplace Metering Service. Amazon ECR Public checks the buyer's entitlement on every image pull, so you don't call the AWS Marketplace Metering Service or the AWS Marketplace Entitlement Service for an Amazon ECR Public product. SSE Connect products call `BatchMeterUsage` for pay-as-you-go dimensions.

### Report usage with BatchMeterUsage
<a name="work-with-additional-product-types-batchmeterusage"></a>

SSE Connect products that use pay-as-you-go pricing report usage with the `BatchMeterUsage` operation in the AWS Marketplace Metering Service. You submit one record per buyer, per dimension, per hour. The following rules apply:
+ Each usage record must include `LicenseArn` and `CustomerAWSAccountId`. Don't include a product code. You get the `LicenseArn` and `CustomerAWSAccountId` by calling `ResolveCustomer` with the registration token that the SSE Connect service team sends you, the same way SaaS products resolve a customer.
+ Report usage hourly. Timestamps can be up to 6 hours in the past. A repeated record for the same license, dimension, and hour returns `DuplicateRecord`.
+ The `MeterUsage` and `RegisterUsage` operations are not supported for these product types.

The following Python example sends a metering record to AWS Marketplace to charge your customers for pay-as-you-go fees. The record includes the buyer's `LicenseArn` and `CustomerAWSAccountId` and doesn't include a product code.

```python
# NOTE: Your application will need to aggregate usage for the
#       customer for the hour and set the quantity as seen below.
#       AWS Marketplace can only accept records for up to 6 hours in the past.
#
# LicenseArn and CustomerAWSAccountId come from calling
# ResolveCustomer with the SSE Connect registration token.
# Don't include a product code in the request.

# Import AWS Python SDK
import boto3
from datetime import datetime, timezone

usageRecord = [{
    'LicenseArn': '{{arn:aws:license-manager::123456789012:license:l-exampleLicense12345}}',
    'Timestamp': datetime.now(timezone.utc).replace(minute=0, second=0, microsecond=0),
    'CustomerAWSAccountId': '{{111122223333}}',
    'Dimension': 'string',
    'Quantity': 123
}]

marketplaceClient = boto3.client('meteringmarketplace', region_name='us-east-1')

response = marketplaceClient.batch_meter_usage(
    UsageRecords=usageRecord
)
```

Replace the placeholders in the example with your own values:
+ `LicenseArn` – The license ARN for the buyer's agreement. You get this value by calling `ResolveCustomer` with the registration token that the SSE Connect service team sends you.
+ `CustomerAWSAccountId` – The buyer's AWS account ID, which you also get from the `ResolveCustomer` response.
+ `Dimension` – The key of the `ExternallyMetered` dimension that you are reporting usage for.
+ `Quantity` – The amount of usage to report for the dimension in that hour.

For more information about `BatchMeterUsage`, see [BatchMeterUsage](https://docs.aws.amazon.com/marketplacemetering/latest/APIReference/API_BatchMeterUsage.html) in the *AWS Marketplace Metering Service API Reference*.

### Check entitlements with GetEntitlements
<a name="work-with-additional-product-types-getentitlements"></a>

For contract pricing, you don't call the AWS Marketplace Metering Service. If your systems enforce the purchased quantity, retrieve it with the AWS Marketplace Entitlement Service `GetEntitlements` operation. AWS RTB Fabric and Amazon ECR Public verify the buyer's entitlement for you, so calling `GetEntitlements` is optional for those product types. For SSE Connect, both the AWS service and you verify entitlement. For SSE Connect contract agreements, you verify the buyer's entitlement yourself with `GetEntitlements`. Pay-as-you-go agreements don't appear in `GetEntitlements`; for those agreements, you confirm the subscription from the `License Updated` Amazon EventBridge event and treat the `License Deprovisioned` event as the end of the subscription. You get the `LicenseArn` and `CustomerAWSAccountId` from the `ResolveCustomer` response.

The following Python example verifies that a customer has an active entitlement and returns the purchased quantity.

```python
# Import AWS Python SDK
import boto3

client = boto3.client("marketplace-entitlement", region_name="us-east-1")

# The product code is available from describe-entity as soon as you
# release the product to the Limited state with ReleaseProduct.
response = client.get_entitlements(ProductCode="{{product-code}}")

# TODO: Verify the dimension a customer is subscribed to and the quantity,
# if applicable
```

For more information about `GetEntitlements`, see [GetEntitlements](https://docs.aws.amazon.com/marketplaceentitlement/latest/APIReference/API_GetEntitlements.html) in the *AWS Marketplace Entitlement Service API Reference*.

## Catalog API commands for ECR Public and SSE Connect products
<a name="work-with-additional-product-types-commands"></a>

This section shows the AWS Marketplace Catalog API commands that create, release, price, and manage an Amazon ECR Public or SSE Connect product, using the . The examples use Amazon ECR Public, which is contract only, as the primary example, and call out the SSE Connect differences where they apply. Every command uses the US East (N. Virginia) Region, the `AWSMarketplace` catalog, and the generic `Product@1.0` and `Offer@1.0` entity types.

Replace the following placeholders in the commands with your own values:
+ `product-id` – The product identifier that the change set returns (the part before the `@`).
+ `do-id` – The delivery option ID, which you get from `describe-entity` under `Versions[0].DeliveryOptions`.

The following table summarizes the differences between the two product types.


| Behavior | Amazon ECR Public | SSE Connect | 
| --- | --- | --- | 
| Delivery option Type | ecr-public-premium | sse-connect | 
| Dimension Types | Entitled only | Entitled (contract) and ExternallyMetered (pay-as-you-go) | 
| Pricing models | Contract | Contract, pay-as-you-go, and contract with consumption | 
| Who verifies entitlement | Amazon ECR Public, on every image pull | SSE Connect service and seller; the seller uses GetEntitlements for contract and the License Updated event for pay-as-you-go | 
| Delivery confirmation | Associate the Amazon ECR Public repository with the product in the Amazon ECR console before moving to Public | Usage instructions on the delivery option; the buyer activates in the AWS VPC SSE Connect console | 

**Note**  
Amazon ECR Public products are contract only. They use a single `Entitled` dimension, are never metered, and don't use a fulfillment URL. An `ExternallyMetered` dimension on an Amazon ECR Public product is rejected with `UsageDimensionRequiresUsagePricing`.

### Create the product
<a name="work-with-additional-product-types-cmd-create"></a>

The following command creates the product, sets its details, adds the delivery option, and adds the pricing dimensions in one change set. The product is in the `Draft` state after the change set succeeds. The `ChangeName` on `CreateProduct` lets the later changes reference `$CreateProduct.Entity.Identifier`. All eight `UpdateInformation` fields are required. `LogoUrl` must be an Amazon S3 URL that the catalog can read; a non-S3 URL is rejected, and an unreachable URL fails with `INVALID_MEDIA_LOCATION`. `ProductTitle` is 72 characters maximum, and `Categories` must match the catalog names exactly.

```bash
aws marketplace-catalog start-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-name "ecr-1-create" \
    --change-set '[
  {
    "ChangeType": "CreateProduct",
    "ChangeName": "CreateProduct",
    "Entity": { "Type": "Product@1.0" },
    "DetailsDocument": {}
  },
  {
    "ChangeType": "UpdateInformation",
    "Entity": { "Type": "Product@1.0", "Identifier": "{{$CreateProduct.Entity.Identifier}}" },
    "DetailsDocument": {
      "ProductTitle": "{{Product title, 72 characters maximum}}",
      "ShortDescription": "{{A short description}}",
      "LongDescription": "{{A longer description}}",
      "Highlights": ["{{First highlight}}", "{{Second highlight}}"],
      "SearchKeywords": ["{{keyword1}}", "{{keyword2}}"],
      "Categories": ["{{Security}}"],
      "LogoUrl": "{{https://amzn-s3-demo-bucket.s3.amazonaws.com/logo.png}}",
      "SupportDescription": "{{How buyers reach your support team}}"
    }
  },
  {
    "ChangeType": "AddDeliveryOption",
    "Entity": { "Type": "Product@1.0", "Identifier": "{{$CreateProduct.Entity.Identifier}}" },
    "DetailsDocument": {
      "DeliveryOptions": [
        {
          "Details": {
            "DeliveryOptionDetails": {
              "Type": "ecr-public-premium",
              "UsageInstructions": "{{What the buyer does after subscribing, for example authenticate to ECR Public and pull the images}}"
            }
          }
        }
      ]
    }
  },
  {
    "ChangeType": "AddDimensions",
    "Entity": { "Type": "Product@1.0", "Identifier": "{{$CreateProduct.Entity.Identifier}}" },
    "DetailsDocument": [
      {
        "Key": "image_access",
        "Name": "Image access",
        "Description": "Access to the premium repository for the contract term",
        "Unit": "Units",
        "Types": ["Entitled"]
      }
    ]
  }
]'
```

For SSE Connect, set the delivery option `Type` to `sse-connect`. For pay-as-you-go pricing, add a second dimension with `"Types": ["ExternallyMetered"]` in the same `AddDimensions` change.

### Poll the change set
<a name="work-with-additional-product-types-cmd-poll"></a>

Each `start-change-set` command returns a `ChangeSetId` value. The following command polls the change set and returns its status, any errors, and the entity identifiers.

```bash
aws marketplace-catalog describe-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-id {{ChangeSetId}} \
    --query '{Status:Status,Errors:ChangeSet[].ErrorDetailList,Entities:ChangeSet[].Entity.Identifier}'
```

The status is `PREPARING`, `APPLYING`, `SUCCEEDED`, `FAILED`, or `CANCELLED`. The product ID comes back as `prod-xxxxxxxxxxxxx@1`; use the part before the `@`. To cancel a change set while the status is still `PREPARING` or `APPLYING`, use the following command. For more information, see [Monitoring a change set](work-with-ec2-image-builder-products.md#monitor-changeset).

```bash
aws marketplace-catalog cancel-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-id {{ChangeSetId}}
```

### Release the product and allow-list test buyers
<a name="work-with-additional-product-types-cmd-release"></a>

The following command releases the product to the `Limited` state and sets the AWS accounts that can view it. `ReleaseProduct` works with zero offers. The targeting list replaces the previous list each time, so send all accounts in every call.

```bash
aws marketplace-catalog start-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-name "ecr-2-release" \
    --change-set '[
  {
    "ChangeType": "ReleaseProduct",
    "Entity": { "Type": "Product@1.0", "Identifier": "{{product-id}}" },
    "DetailsDocument": {}
  },
  {
    "ChangeType": "UpdateTargeting",
    "Entity": { "Type": "Product@1.0", "Identifier": "{{product-id}}" },
    "DetailsDocument": {
      "PositiveTargeting": {
        "BuyerAccounts": ["{{seller-account}}", "{{test-buyer-account}}"]
      }
    }
  }
]'
```

### Change usage instructions later
<a name="work-with-additional-product-types-cmd-usage"></a>

To change the usage instructions after you create the product, use the `UpdateDeliveryOption` change type. First get the delivery option ID (the `do-` ID) with `describe-entity`. The ID is under `Versions[0].DeliveryOptions`, not at the top level.

```bash
aws marketplace-catalog describe-entity \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --entity-id {{product-id}} \
    --query 'DetailsDocument.Versions[0].DeliveryOptions[].Id'

aws marketplace-catalog start-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-name "ecr-update-usage-instructions" \
    --change-set '[
  {
    "ChangeType": "UpdateDeliveryOption",
    "Entity": { "Type": "Product@1.0", "Identifier": "{{product-id}}" },
    "DetailsDocument": {
      "DeliveryOptions": [
        {
          "Id": "{{do-id}}",
          "Details": {
            "DeliveryOptionDetails": {
              "UsageInstructions": "{{New usage instructions}}"
            }
          }
        }
      ]
    }
  }
]'
```

### Create a public contract offer
<a name="work-with-additional-product-types-cmd-contract-offer"></a>

The following command creates one paid public contract offer. A product can carry one paid public offer; a second fails with `TOO_MANY_OFFERS`. A `RenewalTerm` is mandatory on a public contract offer. To offer extra durations, add more `RateCards` entries with `P1M`, `P24M`, or `P36M` selectors. For a fixed bundle with no quantity selector, set both `Constraints` to `Disallowed`.

```bash
aws marketplace-catalog start-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-name "ecr-3-contract-offer" \
    --change-set '[
  {
    "ChangeType": "CreateOffer",
    "ChangeName": "CreateOffer",
    "Entity": { "Type": "Offer@1.0" },
    "DetailsDocument": { "ProductId": "{{product-id}}" }
  },
  {
    "ChangeType": "UpdateInformation",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "Name": "Public offer - 12-month contract", "Description": "{{Offer description}}" }
  },
  {
    "ChangeType": "UpdatePricingTerms",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": {
      "PricingModel": "Contract",
      "Terms": [
        {
          "Type": "ConfigurableUpfrontPricingTerm",
          "CurrencyCode": "USD",
          "RateCards": [
            {
              "Selector": { "Type": "Duration", "Value": "P12M" },
              "Constraints": { "MultipleDimensionSelection": "Allowed", "QuantityConfiguration": "Allowed" },
              "RateCard": [ { "DimensionKey": "image_access", "Price": "{{price}}" } ]
            }
          ]
        }
      ]
    }
  },
  {
    "ChangeType": "UpdateRenewalTerms",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "Terms": [ { "Type": "RenewalTerm" } ] }
  },
  {
    "ChangeType": "UpdateLegalTerms",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "Terms": [ { "Type": "LegalTerm", "Documents": [ { "Type": "StandardEula", "Version": "2022-07-14" } ] } ] }
  },
  {
    "ChangeType": "UpdateSupportTerms",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "Terms": [ { "Type": "SupportTerm", "RefundPolicy": "{{Refund policy}}" } ] }
  },
  {
    "ChangeType": "ReleaseOffer",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": {}
  }
]'
```

For an SSE Connect pay-as-you-go offer, set `PricingModel` to `Usage` with one `UsageBasedPricingTerm` that prices the `ExternallyMetered` dimension, and omit the `UpdateRenewalTerms` change. `ReleaseOffer` rejects a renewal term on a usage offer with `INCOMPATIBLE_TERMS`. Use the following pricing terms in place of the contract pricing terms.

```json
{
  "PricingModel": "Usage",
  "Terms": [
    {
      "Type": "UsageBasedPricingTerm",
      "CurrencyCode": "USD",
      "RateCards": [
        { "RateCard": [ { "DimensionKey": "{{metered-dimension-key}}", "Price": "{{price per unit}}" } ] }
      ]
    }
  ]
}
```

### Add a free trial
<a name="work-with-additional-product-types-cmd-free-trial"></a>

For a contract product, a free trial is a separate public, trial-only offer. The duration is `P7D` to `P90D` (`P91D` fails with `INVALID_DURATION`). `Grants` list the dimension key and the quantity included. Use a legal term only; a `SupportTerm` or `ConfigurableUpfrontPricingTerm` is rejected with `INCOMPATIBLE_TERMS`. The trial expires at the end of the duration and does not convert. The product can hold this trial offer next to its paid public offer.

```bash
aws marketplace-catalog start-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-name "ecr-4-free-trial" \
    --change-set '[
  {
    "ChangeType": "CreateOffer",
    "ChangeName": "CreateOffer",
    "Entity": { "Type": "Offer@1.0" },
    "DetailsDocument": { "ProductId": "{{product-id}}" }
  },
  {
    "ChangeType": "UpdateInformation",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "Name": "Free Trial (7 days)", "Description": "7-day free trial" }
  },
  {
    "ChangeType": "UpdatePricingTerms",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": {
      "PricingModel": "Contract",
      "Terms": [ { "Type": "FreeTrialPricingTerm", "Duration": "P7D", "Grants": [ { "DimensionKey": "image_access", "MaxQuantity": 1 } ] } ]
    }
  },
  {
    "ChangeType": "UpdateLegalTerms",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "Terms": [ { "Type": "LegalTerm", "Documents": [ { "Type": "StandardEula", "Version": "2022-07-14" } ] } ] }
  },
  {
    "ChangeType": "ReleaseOffer",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": {}
  }
]'
```

`FreeTrialPricingTerm` is for public offers only; on a private offer it fails with `INCOMPATIBLE_TERMS`.

For an SSE Connect pay-as-you-go product, the free trial is a `FreeTrialPricingTerm` added alongside the `UsageBasedPricingTerm` inside the paid Usage offer, not a separate offer. The `Grants` list an `ExternallyMetered` dimension key and the included quantity, not an `Entitled` dimension. A trial-only usage offer is rejected with `INVALID_RATE_CARD` because usage-based rates are required for all free-trial dimensions. That trial converts to the paid rate when it ends.

### Create a private offer
<a name="work-with-additional-product-types-cmd-private-offer"></a>

A private offer doesn't require a public offer on the product. A private offer needs `UpdateTargeting` for the buyer accounts and `UpdateAvailability` for the date the buyer must accept by. A `SupportTerm` is rejected on a private offer. A `RenewalTerm` on a private offer must carry a `PriceIncrease` element, so the simplest shape omits it. Durations can be up to `P144M`.

```bash
aws marketplace-catalog start-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-name "ecr-private-offer-{{buyer}}" \
    --change-set '[
  {
    "ChangeType": "CreateOffer",
    "ChangeName": "CreateOffer",
    "Entity": { "Type": "Offer@1.0" },
    "DetailsDocument": { "ProductId": "{{product-id}}" }
  },
  {
    "ChangeType": "UpdateInformation",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "Name": "Private offer for {{buyer}}", "Description": "{{Offer description}}" }
  },
  {
    "ChangeType": "UpdatePricingTerms",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": {
      "PricingModel": "Contract",
      "Terms": [
        {
          "Type": "ConfigurableUpfrontPricingTerm",
          "CurrencyCode": "USD",
          "RateCards": [
            {
              "Selector": { "Type": "Duration", "Value": "P12M" },
              "Constraints": { "MultipleDimensionSelection": "Allowed", "QuantityConfiguration": "Allowed" },
              "RateCard": [ { "DimensionKey": "image_access", "Price": "{{price}}" } ]
            }
          ]
        }
      ]
    }
  },
  {
    "ChangeType": "UpdateLegalTerms",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "Terms": [ { "Type": "LegalTerm", "Documents": [ { "Type": "StandardEula", "Version": "2022-07-14" } ] } ] }
  },
  {
    "ChangeType": "UpdateTargeting",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "PositiveTargeting": { "BuyerAccounts": ["{{buyer-account-id}}"] } }
  },
  {
    "ChangeType": "UpdateAvailability",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": { "AvailabilityEndDate": "{{YYYY-MM-DD}}" }
  },
  {
    "ChangeType": "ReleaseOffer",
    "Entity": { "Type": "Offer@1.0", "Identifier": "{{$CreateOffer.Entity.Identifier}}" },
    "DetailsDocument": {}
  }
]'
```

The buyer accepts the offer at `https://aws.amazon.com/marketplace/procurement?productId={{product-id}}&offerId={{offer-id}}`.

### Add Request private offer and Request demo buttons
<a name="work-with-additional-product-types-cmd-engagement"></a>

To show the **Request private offer** and **Request demo** buttons on a leads-only listing, use the `UpdateBuyerEngagementOptions` change type. The array replaces the current list. The enum values are exactly `RequestPrivateOffer` and `RequestProductDemo`. The seller account must be eligible for APN Customer Engagements (ACE); otherwise the change fails.

```bash
aws marketplace-catalog start-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-name "ecr-enable-rpo" \
    --change-set '[
  {
    "ChangeType": "UpdateBuyerEngagementOptions",
    "Entity": { "Type": "Product@1.0", "Identifier": "{{product-id}}" },
    "DetailsDocument": [ { "EngagementOption": "RequestPrivateOffer" }, { "EngagementOption": "RequestProductDemo" } ]
  }
]'
```

There are two paths to a leads-only listing. In the first path, release the product with no public offer, enable `RequestPrivateOffer`, and then request the `Public` state. In the second path, when a public offer already exists, enable `RequestPrivateOffer` first, and then expire the public offer with `UpdateAvailability` and a date in the past. A future date is rejected on a public offer, and an active subscription on the offer blocks the change with `INVALID_AVAILABILITY_END_DATE`.

### Change visibility
<a name="work-with-additional-product-types-cmd-visibility"></a>

The following command moves the product to the `Public` state. The `Public` state requires a released product, a real logo in Amazon S3, and either an unexpired public offer with no availability end date or `RequestPrivateOffer` enabled. A product that has only private offers and no `RequestPrivateOffer` can't go `Public`, and a move directly from `Draft` to `Public` fails; both return `INVALID_STATE_TRANSITION`. The `Limited` and `Restricted` states apply without review. The `Public` state goes to AWS Marketplace Seller Operations review.

```bash
aws marketplace-catalog start-change-set \
    --catalog AWSMarketplace \
    --region us-east-1 \
    --change-set-name "ecr-public-{{product-id}}" \
    --change-set '[
  {
    "ChangeType": "UpdateVisibility",
    "Entity": { "Type": "Product@1.0", "Identifier": "{{product-id}}" },
    "DetailsDocument": { "TargetVisibility": "Public" }
  }
]'
```

### Submit everything in one change set
<a name="work-with-additional-product-types-cmd-combined"></a>

You can submit the create, release, and public offer steps together as a single change set of up to 20 changes, chaining `$CreateProduct.Entity.Identifier` into the offer's `ProductId`. If any change fails, the whole change set rolls back and nothing is created.