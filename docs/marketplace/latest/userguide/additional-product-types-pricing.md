

# Pricing

RTB Fabric module, ECR Public, and SSE Connect products support contract pricing. With contract pricing, the buyer purchases a contract for a duration of 1, 12, 24, or 36 months, with static quantities for the `Entitled` dimensions that you define.

The pricing models that each type supports differ. The following table lists the pricing models for each product type.


**Supported pricing models by product type**  

| Product type | Supported pricing models | 
| --- | --- | 
| RTB Fabric module products | Contract pricing only. | 
| ECR Public products | Contract pricing only. | 
| SSE Connect products | Contract, pay-as-you-go, and contract with consumption. | 

For product types that support contract pricing, buyers are billed immediately when they accept the contract, unless it is a future-dated agreement.

RTB Fabric module products and ECR Public products are not metered. AWS RTB Fabric and Amazon ECR Public validate the buyer's entitlement before granting access, so you don't report usage for these products.

For product types that support pay-as-you-go pricing, buyers are billed for the usage that you report. Describe the unit in the dimension description. For more information about usage pricing, see [Usage pricing](https://docs.aws.amazon.com/marketplace/latest/userguide/usage-pricing.html).

Contract with consumption pricing combines `Entitled` and `ExternallyMetered` dimensions. Contract-priced dimensions use the `Entitled` dimension type.

Private offers are supported for these product types. Channel partner private offers are not available for these product types at this time.