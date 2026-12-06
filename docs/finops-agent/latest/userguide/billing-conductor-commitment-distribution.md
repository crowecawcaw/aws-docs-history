

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Reviewing commitment benefits across billing groups

Use AWS Ops Agent for FinOps to explain how Savings Plans and Reserved Instance benefits appear in AWS Billing Conductor billing groups. A commitment owned outside a billing group can benefit its accounts on the billable side while being excluded from the group's pro forma coverage. The agent can measure that difference and propose a custom line item credit for a missing benefit.

## Before you begin
<a name="billing-conductor-commitment-distribution-access"></a>

The agent needs payer-level access to Billing Conductor group membership, billing views, discount sharing preferences, and Cost Explorer commitment and cost data. Provide the billing group and period to analyze. Group membership and sharing settings can change, so the period is part of the comparison.

To inspect other pricing effects, give the agent read access to the billing group's pricing plans, pricing rules, and custom line items. The agent can review those details alongside the group's billable and pro forma cost reports.

For a monthly adjustment, ask for the full billing period. A single day's result describes that day and cannot establish the adjustment for a month.

## Ask the agent
<a name="billing-conductor-commitment-distribution-prompts"></a>
+ "Explain why our centrally purchased commitments do not provide the same coverage in billing group {{<group-name>}}'s pro forma costs."
+ "Compare billable and pro forma commitment coverage for {{<group-name>}} over the last complete billing month. Separate commitment effects from other pricing differences."
+ "Calculate a proposed custom line item credit for any missing commitment benefit in {{<group-name>}}. State the period and identify any estimated amounts. Do not apply it."
+ "Review billing group {{<group-name>}}'s pricing plan, pricing rules, and custom line items. Explain their effect on its pro forma costs."

## Review the results
<a name="billing-conductor-commitment-distribution-results"></a>

The comparison identifies commitment owners, group membership, billable and pro forma covered usage, sharing settings, and the commitment-related component of the cost difference. Pricing plans and other billing effects can also contribute to the total difference.

If the pro forma bill is missing a commitment benefit, the agent can provide a positive amount to enter as a custom line item credit. Greater pro forma coverage does not create a fee owed by the group. The agent does not apply credits, change sharing preferences or membership, or buy or move commitments.

Review the queried period, units, and data status. Open-period figures can change, and pro forma data can remain flagged as estimated after the period closes. Billed and amortized commitment fees can also differ within a period. Apply any approved adjustment yourself in Billing Conductor, using the stated amount and direction.