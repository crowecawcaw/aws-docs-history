

The AWS Marketplace API Reference was restructured. For more information about the supported API operations, see the [AWS Marketplace API Reference](https://docs.aws.amazon.com/marketplace/latest/APIReference/Welcome.html).

# Work with DaaS products using the AWS Marketplace APIs

You can use the AWS Marketplace Catalog API to create and manage Data as a Service (DaaS) products. DaaS products use the generic `Product@1.0` entity. The delivery option that you add to the product identifies it as a DaaS product. You add the delivery option with the `AddDeliveryOption` change type.

You create DaaS products in AWS Partner Central or with the AWS Marketplace Catalog API. When you use the Catalog API, you work in the US East (N. Virginia) Region and the `AWSMarketplace` catalog, the same as other AWS Marketplace product types.

For the seller-facing concepts, pricing models, and fulfillment steps for DaaS products, see [DaaS products in AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-products.html) in the *AWS Marketplace Seller Guide*.

The delivery option type string for a DaaS product is `data-as-a-service`. You can't change the delivery option type after you create the product.

**Topics**
+ [Create a DaaS product](#work-with-daas-products-create)
+ [Set the fulfillment URL](#work-with-daas-products-fulfillment)
+ [Check entitlements and report usage](#work-with-daas-products-entitlements)

## Create a DaaS product
<a name="work-with-daas-products-create"></a>

To create a DaaS product, complete the following steps in order. The product change types use the generic `Product@1.0` entity type, and the offer change types use the `Offer@1.0` entity type.

1. Create the product with the [CreateProduct](work-with-seller-products.md#create-product) change type.

   ```bash
   aws marketplace-catalog start-change-set \
       --catalog AWSMarketplace \
       --region us-east-1 \
       --change-set-name "daas-1-create" \
       --change-set '[{"ChangeType":"CreateProduct","ChangeName":"CreateProduct","Entity":{"Type":"Product@1.0"},"DetailsDocument":{}}]'
   ```

   Call `describe-change-set` until the status is `SUCCEEDED`. Then get the product ID from `ChangeSet[0].Entity.Identifier`. The value has the format `prod-{{xxxxxxxxxxxxx}}@1`. In the following steps, use only the part before the `@`. To monitor a change set, see [Monitoring a change set](work-with-ec2-image-builder-products.md#monitor-changeset).

1. Add the listing information with the [UpdateInformation](work-with-seller-products.md#update-information) change type.

   ```bash
   aws marketplace-catalog start-change-set \
       --catalog AWSMarketplace \
       --region us-east-1 \
       --change-set-name "daas-2-information" \
       --change-set '[{"ChangeType":"UpdateInformation","Entity":{"Type":"Product@1.0","Identifier":"{{product-id}}"},"DetailsDocument":{"ProductTitle":"{{Example product title}}","ShortDescription":"{{A short description of the product}}","LongDescription":"{{A longer description of the product}}","Highlights":["{{First highlight}}","{{Second highlight}}"],"SearchKeywords":["data","{{keyword}}"],"Categories":["{{category}}"],"LogoUrl":"{{https://amzn-s3-demo-bucket.s3.amazonaws.com/logo.png}}","SupportDescription":"{{How buyers reach your support team}}"}}]'
   ```

   All eight fields in the details document are required. The following rules apply:
   + `ProductTitle` can be up to 72 characters.
   + `LogoUrl` must point to an Amazon S3 location that AWS Marketplace can reach. A presigned URL works. If AWS Marketplace can't reach the logo, the change set fails with `INVALID_MEDIA_LOCATION`. A placeholder logo prevents you from moving the product to the `Public` state later.

1. Add the DaaS delivery option with the `AddDeliveryOption` change type. The delivery option type is `data-as-a-service`. In `UsageInstructions`, describe what the buyer does after subscribing.

   ```bash
   aws marketplace-catalog start-change-set \
       --catalog AWSMarketplace \
       --region us-east-1 \
       --change-set-name "daas-3-delivery-option" \
       --change-set '[{"ChangeType":"AddDeliveryOption","Entity":{"Type":"Product@1.0","Identifier":"{{product-id}}"},"DetailsDocument":{"DeliveryOptions":[{"Details":{"DeliveryOptionDetails":{"Type":"data-as-a-service","UsageInstructions":"{{What the buyer does after subscribing}}"}}}]}}]'
   ```

1. Add the pricing dimensions with the [AddDimensions](work-with-seller-products.md#add-dimensions) change type. The dimension type depends on how you charge:
   + `Entitled` – For anything that you sell on a contract.
   + `ExternallyMetered` – For anything that you bill on usage that you report.

   A contract with consumption product has one dimension of each type. The following example shows both. For a contract product, remove the `ExternallyMetered` dimension. For a pay as you go product, remove the `Entitled` dimension.

   ```bash
   aws marketplace-catalog start-change-set \
       --catalog AWSMarketplace \
       --region us-east-1 \
       --change-set-name "daas-4-dimensions" \
       --change-set '[{"ChangeType":"AddDimensions","Entity":{"Type":"Product@1.0","Identifier":"{{product-id}}"},"DetailsDocument":[{"Key":"data_access","Name":"Data access","Description":"Access to the data endpoint for the contract term","Unit":"Units","Types":["Entitled"]},{"Key":"data_unit","Name":"Data units","Description":"One metered unit of data, reported by the provider","Unit":"Units","Types":["ExternallyMetered"]}]}]'
   ```
**Note**  
The `Metered` dimension type isn't valid for DaaS products.

1. Set the fulfillment URL with the [StartDeploymentConfigurationJob](https://docs.aws.amazon.com/marketplace/latest/APIReference/API_marketplace-deployment_StartDeploymentConfigurationJob.html) API. Set it before you test the subscription flow. If the fulfillment URL isn't set, buyers can't access your product. You can't move the product to the `Public` state without it.

   ```bash
   aws marketplace-deployment start-deployment-configuration-job \
       --region us-east-1 \
       --catalog AWSMarketplace \
       --product-id {{product-id}} \
       --delivery-option-type data-as-a-service \
       --configuration '{"dataAsAService":{"fulfillmentUrl":"{{https://example.com/daas/register}}"}}'
   ```

   The response includes a `jobId` and the status `IN_PROGRESS`:

   ```json
   {
     "jobId": "{{cc23e26b7e3b42a1b60cb05ed97ec6c7}}",
     "configuration": {"dataAsAService": {"fulfillmentUrl": "{{https://example.com/daas/register}}"}},
     "status": "IN_PROGRESS",
     "createdAt": "2026-11-23T20:08:00.652214+00:00"
   }
   ```

   To check the job, call [GetDeploymentConfigurationJob](https://docs.aws.amazon.com/marketplace/latest/APIReference/API_marketplace-deployment_GetDeploymentConfigurationJob.html) with the job ID.

   ```bash
   aws marketplace-deployment get-deployment-configuration-job \
       --region us-east-1 \
       --catalog AWSMarketplace \
       --product-id {{product-id}} \
       --delivery-option-type data-as-a-service \
       --job-id {{job-id}}
   ```

   When the job finishes, the status is `SUCCEEDED` and the response includes the `configurationArn`:

   ```json
   {
     "jobId": "{{cc23e26b7e3b42a1b60cb05ed97ec6c7}}",
     "configuration": {"dataAsAService": {"fulfillmentUrl": "{{https://example.com/daas/register}}"}},
     "status": "SUCCEEDED",
     "createdAt": "2026-11-23T20:08:00.652214+00:00",
     "configurationArn": "arn:aws:aws-marketplace:us-east-1:{{123456789012}}:DeploymentConfiguration:catalogs/AWSMarketplace/products/{{prod-example123456}}/delivery-options/data-as-a-service",
     "endedAt": "2026-11-23T20:08:01.020046+00:00"
   }
   ```

   A failed job has the status `FAILED` and the error code `FULFILLMENT_URL_UNREACHABLE`, `ENDPOINT_INVALID`, or `INTERNAL_ERROR`.

1. Release the product to the `Limited` state with the [ReleaseProduct](work-with-seller-products.md#release-product) change type, and set the AWS accounts that can view it with the [UpdateTargeting](work-with-seller-products.md#update-targeting) change type. The product stays in the `Draft` state until you release it. You can release it before you add an offer.

   ```bash
   aws marketplace-catalog start-change-set \
       --catalog AWSMarketplace \
       --region us-east-1 \
       --change-set-name "daas-6-release" \
       --change-set '[{"ChangeType":"ReleaseProduct","Entity":{"Type":"Product@1.0","Identifier":"{{product-id}}"},"DetailsDocument":{}},{"ChangeType":"UpdateTargeting","Entity":{"Type":"Product@1.0","Identifier":"{{product-id}}"},"DetailsDocument":{"PositiveTargeting":{"BuyerAccounts":["{{seller-account-id}}","{{test-buyer-account-id}}"]}}}]'
   ```

   Each `UpdateTargeting` change replaces the previous list of accounts. Include every account that needs access each time.

1. Create and release the public offer. A product can have one paid public offer. If you create a second one, the change fails with `TOO_MANY_OFFERS`. You can't change the pricing model after you create the offer. The paid public offer uses the [CreateOffer](work-with-private-offers.md#create-offer), `UpdateInformation`, [UpdatePricingTerms](work-with-private-offers.md#update-pricing-terms), [UpdateLegalTerms](work-with-private-offers.md#update-legal-terms), [UpdateSupportTerms](work-with-private-offers.md#update-support-terms), and [ReleaseOffer](work-with-private-offers.md#release-offer) change types. Later changes refer to the new offer with `$CreateOffer.Entity.Identifier`.

   The following example creates a contract offer for 12 months. A paid public contract offer must include a renewal term ([UpdateRenewalTerms](work-with-private-offers.md#update-renewal-terms)). To offer more durations, add `RateCards` entries with `P1M`, `P24M`, or `P36M` selectors. For a fixed bundle with no quantity selection, set both `Constraints` values to `Disallowed`.

   ```bash
   aws marketplace-catalog start-change-set \
       --catalog AWSMarketplace \
       --region us-east-1 \
       --change-set-name "daas-7-contract-offer" \
       --change-set '[
    {"ChangeType":"CreateOffer","ChangeName":"CreateOffer","Entity":{"Type":"Offer@1.0"},"DetailsDocument":{"ProductId":"{{product-id}}"}},
    {"ChangeType":"UpdateInformation","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{"Name":"{{Public offer - 12-month contract}}","Description":"{{Offer description}}"}},
    {"ChangeType":"UpdatePricingTerms","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{"PricingModel":"Contract","Terms":[{"Type":"ConfigurableUpfrontPricingTerm","CurrencyCode":"USD","RateCards":[{"Selector":{"Type":"Duration","Value":"P12M"},"Constraints":{"MultipleDimensionSelection":"Allowed","QuantityConfiguration":"Allowed"},"RateCard":[{"DimensionKey":"data_access","Price":"{{price}}"}]}]}]}},
    {"ChangeType":"UpdateRenewalTerms","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{"Terms":[{"Type":"RenewalTerm"}]}},
    {"ChangeType":"UpdateLegalTerms","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{"Terms":[{"Type":"LegalTerm","Documents":[{"Type":"StandardEula","Version":"2022-07-14"}]}]}},
    {"ChangeType":"UpdateSupportTerms","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{"Terms":[{"Type":"SupportTerm","RefundPolicy":"{{Refund policy}}"}]}},
    {"ChangeType":"ReleaseOffer","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{}}
   ]'
   ```

   For a pay as you go offer, use the `Usage` pricing model with one `UsageBasedPricingTerm` that prices the `ExternallyMetered` dimension. Leave out the `UpdateRenewalTerms` change. `ReleaseOffer` rejects a renewal term on usage pricing with `INCOMPATIBLE_TERMS`. Replace the `UpdatePricingTerms` details document with the following:

   ```json
   {"PricingModel":"Usage","Terms":[{"Type":"UsageBasedPricingTerm","CurrencyCode":"USD","RateCards":[{"RateCard":[{"DimensionKey":"data_unit","Price":"{{price per unit}}"}]}]}]}
   ```

   For a contract with consumption offer, use the `Contract` pricing model with two terms: a `ConfigurableUpfrontPricingTerm` that prices the `Entitled` dimension, and a `UsageBasedPricingTerm` that prices the `ExternallyMetered` dimension for usage beyond the contract. Keep the `UpdateRenewalTerms` change. Replace the `UpdatePricingTerms` details document with the following:

   ```json
   {"PricingModel":"Contract","Terms":[{"Type":"ConfigurableUpfrontPricingTerm","CurrencyCode":"USD","RateCards":[{"Selector":{"Type":"Duration","Value":"P12M"},"Constraints":{"MultipleDimensionSelection":"Allowed","QuantityConfiguration":"Allowed"},"RateCard":[{"DimensionKey":"data_access","Price":"{{contract price}}"}]}]},{"Type":"UsageBasedPricingTerm","CurrencyCode":"USD","RateCards":[{"RateCard":[{"DimensionKey":"data_unit","Price":"{{price per unit}}"}]}]}]}
   ```

1. (Optional) Add a free trial. How you add it depends on the pricing model:
   + **Contract** and **contract with consumption** – Create a separate public offer that has only a `FreeTrialPricingTerm` and a legal term. The free trial expires at the end of the duration and doesn't convert. The product can have this free trial offer and its paid public offer at the same time.
   + **Pay as you go** – Add a `FreeTrialPricingTerm` next to the `UsageBasedPricingTerm` in the paid public offer. A separate free trial offer for usage pricing is rejected. The free trial converts to the paid rate when it ends.

   For a contract with consumption product, the free trial grants only the `Entitled` dimension.

   The duration can be from `P7D` to `P90D`. The `Grants` list the dimension keys and the quantity included. A free trial offer can't include a support term or a `ConfigurableUpfrontPricingTerm`. If it does, the change fails with `INCOMPATIBLE_TERMS`. Free trials are available on public offers only. The following example creates a 7-day contract free trial.

   ```bash
   aws marketplace-catalog start-change-set \
       --catalog AWSMarketplace \
       --region us-east-1 \
       --change-set-name "daas-8-free-trial" \
       --change-set '[
    {"ChangeType":"CreateOffer","ChangeName":"CreateOffer","Entity":{"Type":"Offer@1.0"},"DetailsDocument":{"ProductId":"{{product-id}}"}},
    {"ChangeType":"UpdateInformation","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{"Name":"{{Free trial (7 days)}}","Description":"{{7-day free trial}}"}},
    {"ChangeType":"UpdatePricingTerms","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{"PricingModel":"Contract","Terms":[{"Type":"FreeTrialPricingTerm","Duration":"P7D","Grants":[{"DimensionKey":"data_access","MaxQuantity":1}]}]}},
    {"ChangeType":"UpdateLegalTerms","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{"Terms":[{"Type":"LegalTerm","Documents":[{"Type":"StandardEula","Version":"2022-07-14"}]}]}},
    {"ChangeType":"ReleaseOffer","Entity":{"Type":"Offer@1.0","Identifier":"$CreateOffer.Entity.Identifier"},"DetailsDocument":{}}
   ]'
   ```

1. Request the `Public` state with the [UpdateVisibility](work-with-seller-products.md#update-visibility) change type. AWS Marketplace Seller Operations reviews the request. To move to `Public`, the product must meet these requirements:
   + It's released. You can't move a product from `Draft` to `Public`.
   + It has a fulfillment URL.
   + Its logo is a real logo in Amazon S3, not a placeholder.
   + It has a public offer that hasn't expired and has no availability end date.

   ```bash
   aws marketplace-catalog start-change-set \
       --catalog AWSMarketplace \
       --region us-east-1 \
       --change-set-name "daas-9-public" \
       --change-set '[{"ChangeType":"UpdateVisibility","Entity":{"Type":"Product@1.0","Identifier":"{{product-id}}"},"DetailsDocument":{"TargetVisibility":"Public"}}]'
   ```

You can also submit the product, release, and paid public offer changes as one change set of up to 20 changes. In the product changes, set `Entity.Identifier` to `$CreateProduct.Entity.Identifier`. In the offer changes, set `ProductId` to `$CreateProduct.Entity.Identifier`. If any change fails, the whole change set rolls back and nothing is created. This change set takes the product to the `Limited` state. After it succeeds, set the fulfillment URL (step 5) before you test the subscription flow, and then request the `Public` state (step 9).

## Set the fulfillment URL
<a name="work-with-daas-products-fulfillment"></a>

A DaaS product needs a fulfillment URL, which is the page that AWS Marketplace sends buyers to after they subscribe. You can set it in AWS Partner Central or with the deployment configuration APIs, as shown in [Create a DaaS product](#work-with-daas-products-create). For the fulfillment URL requirements and the registration flow, see [Onboarding customers to your DaaS product through AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-product-customer-setup.html) in the *AWS Marketplace Seller Guide*.

To call the deployment configuration APIs, the identity needs the permissions listed in [Policies and permissions for AWS Marketplace sellers](https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html) in the *AWS Marketplace Seller Guide*.

## Check entitlements and report usage
<a name="work-with-daas-products-entitlements"></a>

Which AWS Marketplace APIs your product calls depends on its pricing model:
+ **Contract** – Check entitlements with the AWS Marketplace Entitlement Service `GetEntitlements` operation. You don't report usage.
+ **Pay as you go** – Check entitlements, and report usage with the AWS Marketplace Metering Service `BatchMeterUsage` operation.
+ **Contract with consumption** – Check entitlements, and report only the usage that goes beyond the contract.

In each `BatchMeterUsage` usage record, include the buyer's `CustomerAWSAccountId` and `LicenseArn` from the `ResolveCustomer` response. Don't include `ProductCode` in the request.

For details for each pricing model, see [DaaS product pricing in AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-pricing-models.html) in the *AWS Marketplace Seller Guide*. For the API details, see [GetEntitlements](https://docs.aws.amazon.com/marketplaceentitlement/latest/APIReference/API_GetEntitlements.html) in the *AWS Marketplace Entitlement Service API Reference* and [BatchMeterUsage](https://docs.aws.amazon.com/marketplace/latest/APIReference/API_marketplace-metering_BatchMeterUsage.html) in the *AWS Marketplace API Reference*.