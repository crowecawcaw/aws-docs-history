

# Accessing the AWS Marketplace Metering and Entitlement Service APIs

How you meter and check entitlements depends on the product type and the pricing model. For contract pricing, you check the purchased quantity with the AWS Marketplace Entitlement Service `GetEntitlements` operation and don't report usage. SSE Connect pay-as-you-go products report metered usage with the AWS Marketplace Metering Service (`BatchMeterUsage`).

**Topics**
+ [Checking entitlements](#additional-product-types-metering-contract)
+ [Metering for usage](#additional-product-types-metering-payg)
+ [IAM permissions for metering](#additional-product-types-metering-iam)

## Checking entitlements
<a name="additional-product-types-metering-contract"></a>

For contract pricing, you retrieve the purchased quantity with the AWS Marketplace Entitlement Service `GetEntitlements` operation.
+ **RTB Fabric module products** use contract pricing only and are not metered. You never call the AWS Marketplace Metering Service for this product type. AWS RTB Fabric checks the buyer's entitlement. You only need to call the AWS Marketplace Entitlement Service `GetEntitlements` operation if you would like additional information.
+ **ECR Public products** with contract pricing are not metered. Amazon ECR Public verifies the buyer's entitlement each time an image is pulled, so you don't call the AWS Marketplace Metering Service for contract-priced products. You only need to call the AWS Marketplace Entitlement Service `GetEntitlements` operation if you would like more information.
+ **SSE Connect products** are verified by both the SSE Connect service and you. The SSE Connect service gates access, and you also verify the buyer's subscription. For contract agreements, you verify the buyer's entitlement by calling the AWS Marketplace Entitlement Service `GetEntitlements` operation. For pay-as-you-go subscriptions, `GetEntitlements` doesn't return the agreement, so you confirm the subscription from the `License Updated` Amazon EventBridge event and treat the `License Deprovisioned` event as the end of the subscription.

## Metering for usage
<a name="additional-product-types-metering-payg"></a>

SSE Connect pay-as-you-go products report metered usage with the AWS Marketplace Metering Service (`BatchMeterUsage`). To identify the buyer, SSE Connect uses a registration token. The SSE Connect service team sends you the token. You call the `ResolveCustomer` operation to exchange the token for the buyer's information, including the `LicenseArn` and `CustomerAWSAccountId` – the same way SaaS products resolve a customer.

After you resolve the customer, you report usage with the `BatchMeterUsage` operation. The following rules apply:
+ Each usage record must include `LicenseArn` and `CustomerAWSAccountId`. Don't include a product code at the request level. A product code is rejected with `InvalidProductCodeException` and the message "ProductCode is not supported for this product. Provide LicenseArn and retry."
+ Submit one record per buyer, per dimension, per hour. Report usage hourly. Timestamps can be up to 6 hours in the past. A repeated record for the same license, dimension, and hour returns `DuplicateRecord`.
+ You use the `BatchMeterUsage` operation. The `MeterUsage` and `RegisterUsage` operations are not supported for SSE Connect products.

SSE Connect products resolve the customer and report usage the same way as SaaS products. For more information, see [Accessing the AWS Marketplace Metering and Entitlement Service APIs](saas-integration-metering-and-entitlement-apis.md).

## IAM permissions for metering
<a name="additional-product-types-metering-iam"></a>

To call `BatchMeterUsage`, grant your IAM identity the `aws-marketplace:BatchMeterUsage` action through an inline or customer managed policy. To also call `GetEntitlements`, attach the `AWSMarketplaceGetEntitlements` managed policy, or grant the `aws-marketplace:GetEntitlements` action. The `AWSMarketplaceMeteringFullAccess` managed policy grants only `MeterUsage`, not `BatchMeterUsage`, so don't rely on it for `BatchMeterUsage`.