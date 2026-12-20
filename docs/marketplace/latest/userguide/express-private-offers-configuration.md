

# Express private offer configuration

Configuring express private offers involves establishing the necessary permissions, selecting appropriate rate card types, setting global controls, and optionally defining renewal terms to manage your automated private offer generation process.

## Required permissions
<a name="express-private-offers-configuration-permissions"></a>

To configure express private offers, sellers must have an active SaaS contract or SaaS contract with pay-as-you-go listing on AWS Marketplace. Additionally, sellers must complete the onboarding process for the **Request Private Offer** button feature and possess the right permissions for pricing configuration.

For express private offer configuration permissions, you can use the [AWSMarketplaceFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSMarketplaceFullAccess.html) or [AWSMarketplaceSellerFullAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSMarketplaceSellerFullAccess.html) managed policy. You also can use the following IAM policy:

```json
{
    "Version": "2012-10-17"		 	 	 ,
    "Statement": [{
            "Sid": "AWSMarketplaceChangeSetReadAccess",
            "Effect": "Allow",
            "Action": [
                "aws-marketplace:DescribeChangeSet",
                "aws-marketplace:ListChangeSets"
            ],
            "Resource": "*"
        },
        {
            "Sid": "AWSMarketplaceTokenManagement",
            "Effect": "Allow",
            "Action": [
                "aws-marketplace:StartChangeSet"
            ],
            "Resource": [
                "arn:aws:aws-marketplace:*:*:AWSMarketplace/AgentTokenContainer/*",
                "arn:aws:aws-marketplace:*:*:AWSMarketplace/ChangeSet/*"
            ],
            "Condition": {
                "StringEquals": {
                    "catalog:ChangeType": [
                        "CreateAgentTokenContainer",
                        "ExpireToken"
                    ]
                }
            }
        },
        {
            "Sid": "AWSMarketplaceEpoConfigManagement",
            "Effect": "Allow",
            "Action": [
                "aws-marketplace:StartChangeSet"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "catalog:ChangeType": [
                        "CreateExpressPrivateOfferConfiguration",
                        "DeleteExpressPrivateOfferConfiguration",
                        "UpdatePricing",
                        "UpdateOfferSettings",
                        "UpdatePaymentSchedule",
                        "UpdateRenewal"
                    ]
                }
            }
        },
        {
            "Sid": "AWSMarketplaceEntityReadAccess",
            "Effect": "Allow",
            "Action": [
                "aws-marketplace:ListEntities",
                "aws-marketplace:DescribeEntity"
            ],
            "Resource": "*"
        }
    ]
}
```

## Access express private offers
<a name="express-private-offers-access"></a>

You can access express private offers from two places on AWS Partner Central: the product listing experience when you create or manage a product listing, or from the Private offers tab.

## Rate card types and implementation
<a name="express-private-offers-configuration-rate-cards"></a>

Express private offers provide sellers with four rate card types that can be implemented individually or in specific combinations to create comprehensive pricing strategies.

**Dimension-Based Rate Cards**  
Dimension-based rate cards allow sellers to implement granular discount structures based on specific product dimension quantities or usage levels. When configuring these cards, sellers can establish quantity tiers for each product dimension, with each tier containing a minimum threshold and its associated discount percentage. The system automatically manages quantities that fall outside configured tiers - applying 0% discount to quantities below the lowest tier or above the highest tier (though less than the seller specified global level TCV maximum) without requiring explicit configuration. For example, if a seller configures tiers starting at 1,000 units (5% discount) and 10,000 units (15% discount), purchases of 500 units would receive no discount, while purchases of 5,000 units would qualify for the 5% discount tier.

**TCV-Based Rate Cards**  
Total Contract Value (TCV) based rate cards focus on the overall monetary value of customer contracts rather than individual dimension quantities. This approach enables sellers to incentivize larger total purchases through graduated discount tiers. The system applies only the highest qualified discount tier based on the total contract value. Similar to dimension-based cards, contracts falling below the minimum threshold or exceeding the maximum threshold receive no discount. However, it's crucial to note that when contract values exceed the global TCV maximum set in top-level controls, buyers are routed to a sales-assisted workflow rather than receiving a 0% discount offer.

**Duration-Based Rate Cards**  
Duration-based rate cards (**Duration discounts** in the console) allow sellers to offer a discount based on the contract duration that the buyer selects. Sellers can define up to 10 tiers. Each tier has a minimum and a maximum contract duration in whole months, from 1 to 60, and a discount percentage from 0% to 99%. In the console, the discount percentage is a whole number. A tier includes its minimum and maximum values. Tiers can't overlap. For example, a tier that ends at 12 months and a tier that starts at 12 months overlap. Gaps between tiers are permitted. Each tier must be within the contract duration limits in the offer settings (**Minimum offer duration in months** and **Maximum offer duration in months**). The system applies at most one duration tier, and applies that tier's percentage equally to each contract dimension in the offer. A contract duration outside all tiers receives no duration-based discount, and the buyer remains eligible for the offer. For example, the offer settings allow contract durations from 6 to 36 months, and a seller configures tiers of 12 to 23 months (5% discount) and 24 to 36 months (10% discount). A 12-month contract receives the 5% discount, a 30-month contract receives the 10% discount, and a 6-month contract receives no duration-based discount.

**Buyer-Profile Based Rate Cards**  
This most flexible rate card type allows sellers to implement sophisticated qualification criteria beyond simple quantity or value thresholds. Sellers provide natural language specifications describing their desired qualification strategy, which the system transforms into appropriate buyer questionnaires. The system supports up to five distinct qualifiers that can be used for both inclusive discounting and exclusionary filtering. For instance, sellers might offer additional discounts to specific industry segments or restrict offer access based on company size. While AWS doesn't verify buyer-provided responses, this mechanism enables precise market segmentation and targeted pricing strategies.

## Rate card combinations and discount calculations
<a name="express-private-offers-configuration-combinations"></a>

Express private offers supports specific combinations of rate card types while preventing others to maintain pricing logic integrity. Sellers can combine either dimension-based or TCV-based rate cards with buyer-profile based qualifications, but cannot use dimension-based and TCV-based rate cards simultaneously as these represent fundamentally different pricing approaches that could create conflicts. Duration-based rate cards can be used alone or combined with any of the other rate card types. If a buyer-profile qualification excludes a buyer, the buyer isn't eligible for an express private offer, even when a duration tier matches.

When multiple discounts apply through combined rate cards, the system uses multiplicative calculation. For example, if a customer qualifies for both a 10% TCV-based discount and a 5% buyer-profile discount, the final price would reflect a multiplicative combination (0.9 × 0.95 = 0.855)—a 14.5% discount—rather than a 15% reduction. The same calculation applies to duration-based discounts. For example, a 15% TCV-based discount and a 10% duration-based discount combine to a 23.5% discount (0.85 × 0.90 = 0.765), not 25%. The system rounds the final discount percentage one time, to two decimal places, and uses that percentage to calculate the offer price. The buyer's offer details show the discount as a whole number.

## Global controls and guardrails
<a name="express-private-offers-configuration-global-controls"></a>

Express private offers include overarching controls that serve as guardrails for all rate card configurations. These include a global TCV maximum threshold that determines overall offer eligibility and a maximum discount setting that caps the total discount possible through any combination of rate cards. If the calculated discount, from one rate card or from a combination, is higher than the maximum discount, the system applies the maximum discount. These controls ensure that larger deals receive appropriate sales attention and that discounts remain within acceptable bounds. Both of these are configurations that a seller provides in their express private offer setup.

Sellers can also set a minimum TCV threshold (**Minimum total contract value (TCV) for express private offers**). When the contract value of a buyer's request is below this threshold, the buyer is routed to a sales-assisted workflow. This setting is optional, and the default is 0. The minimum TCV can't be higher than the maximum TCV. The system compares the two TCV thresholds with the contract value at list price, before discounts.

Sellers may also choose to offer no discounts by setting the top-level maximum discount to 0%. To use any rate card type, the maximum discount must be above 0%. This also applies to a buyer-profile rate card that only excludes buyers. The console doesn't let the seller continue while a rate card is selected and the maximum discount is 0%.

## Buyer installment plans
<a name="express-private-offers-configuration-installment-plans"></a>

Sellers can allow buyers to pay for an express private offer in installments. Installment plans are also known as flexible payment schedules (FPS). Sellers set this option in the **Buyer installment plan** section of the offer settings. For more information about how AWS Marketplace invoices installments and pays sellers, see [Private offer installment plans](installment-plans.md).

The **Buyer installment plan** section includes the following settings:
+ **Installment plan** – **Allowed** or **Not allowed**. If the seller selects **Not allowed**, buyers pay the total contract value upfront.
+ **Allowed installment frequencies** – one or more of **Monthly**, **Quarterly**, and **Annually**. The buyer selects one of the allowed frequencies.
+ **Initial custom payment** – **Allowed** or **Not allowed**. If the seller selects **Allowed**, the buyer can set a different amount for the first payment. The system divides the remaining contract value evenly across the other payments.

When the configuration allows an installment plan, the buyer chooses to pay in full or on a payment schedule. A buyer who chooses a payment schedule and qualifies for an express private offer selects the first invoice date and the payment frequency. The buyer can also select the day of the month for the payments and, if the seller allows it, the amount of the first payment. The first invoice date must be within 31 days of the request.

The system divides the total contract value, after discounts, evenly across the payments. A payment schedule can have a maximum of 60 payments. If the contract duration is shorter than one payment interval, the schedule has one payment.

An offer with a payment schedule can expire earlier than the offer expiration in the offer settings. If the schedule has two or more payments, the offer expires no later than the day before the second payment date.

## Renewal terms
<a name="express-private-offers-configuration-renewal-terms"></a>

Sellers can add optional renewal terms to an express private offer configuration. Offers generated from the configuration carry these terms. The buyer chooses whether to opt in to auto-renewal when accepting the offer. When an agreement with auto-renewal reaches its end date, it renews automatically unless the seller or the buyer opts out. AWS Marketplace generates the renewal offer on the seller's behalf.

**Renewal pricing** sets whether agreements from generated offers can renew automatically, and how the price changes between renewal cycles. The seller must select one of the following options:
+ **No price uplift** – the agreement renews at the same price each cycle.
+ **Price uplift** – the price increases each cycle, by a fixed percentage or within a percentage range.
+ **No renewal** – the agreement doesn't renew automatically. Generated offers have no auto-renewal terms.

The renewal configuration includes the following settings:
+ **Renewal maximum** – the number of times the agreement can renew. This can be a fixed number or unlimited.
+ **Renewal decision deadline** – the date after which neither the buyer nor the seller can opt out of the next renewal. The seller sets it as a whole number of days before the agreement expiration date. The minimum is 1 day, and the value must be shorter than the minimum offer duration. This setting is optional. If the seller doesn't set it, the deadline is the agreement expiration date.
+ **Price uplift configuration** – a **Fixed percentage** applied every cycle, or a **Percentage range** with a minimum and a maximum. For a percentage range, the seller finalizes the uplift for each cycle before the adjustment deadline. In the console, a percentage can be from 0.01 to 100, with up to two decimal places. To renew at the same price, select **No price uplift**.
+ **Default uplift percentage** (percentage range only) – the percentage applied automatically if the seller doesn't finalize a value by the adjustment deadline. The default must be within the percentage range.
+ **Adjustment deadline** (percentage range only) – the number of days before the renewal decision deadline by which the seller must finalize the uplift for each cycle. The minimum is 1 day. The adjustment deadline and the renewal decision deadline together must be shorter than the minimum offer duration. In order to provide buyers with adequate time to review the final renewal terms, we recommend allowing a reasonable period between the adjustment deadline and the renewal decision deadline, no shorter than the minimum notice period mandated by applicable local laws (for example, 14 days where no stricter requirement applies).

The price uplift applies evenly to all dimensions in the offer, and it compounds each cycle. For example, if an agreement of USD $10,000 has a 5% uplift, it would renew at USD $10,500, and then at USD $11,025. The uplift applies to the price of the buyer's agreement after discounts. For a contract with consumption product, the price uplift applies only to the contract dimensions. The other terms of the original offer, including its dimensions, duration, and EULA, carry over to each renewal.

For a percentage range, the seller finalizes the uplift on the **Auto-generated private offers** tab, or on the **Renewal details** tab of the agreement. For an agreement from an express private offer, the seller sets one uplift percentage for all dimensions. For more information about finalizing a price uplift, see [Auto-generated private offers](auto-generated-private-offers.md) and [Managing agreement renewals](managing-agreement-renewals.md).

If the configuration allows buyers to pay on an installment plan (**Buyer installment plan**), a renewal uses the same payment frequency and day of month that the buyer chose for the first cycle. The system divides the renewal total evenly across the payments. The configuration has no separate payment frequency for renewals. The **Initial custom payment** option, which lets the buyer set a different amount for the first payment, doesn't apply to renewals.

## Updating a configuration
<a name="express-private-offers-configuration-updating"></a>

Changes to the rate cards, the installment plan settings, or the renewal terms in a configuration apply only to offers that buyers request after the change. Offers that are already generated and agreements that are already active keep their original pricing and renewal terms.

Changing or removing the renewal terms in a configuration doesn't opt an existing agreement out of auto-renewal. For more information about auto-renewal for an existing agreement, see [Managing agreement renewals](managing-agreement-renewals.md).

## Additional configuration considerations
<a name="express-private-offers-configuration-considerations"></a>

Sellers should note several important limitations and considerations when configuring rate cards. The consumption component within a CCP product cannot be discounted through express private offer rate cards and maintains public offer pricing. Buyer-profile qualifications cannot discriminate based on protected characteristics or conflict with other offer configurations. When implementing complex dimension rules through buyer-profile qualifications, sellers should provide extremely specific natural language instructions to ensure accurate system interpretation.