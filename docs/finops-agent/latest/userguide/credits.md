

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Reviewing AWS credits

Ask AWS Ops Agent for FinOps to review your AWS credits and explain how they reduce eligible charges. The agent can show the unused balance of each credit, identify credits approaching expiration, review product and purchase-type restrictions, and inspect the credit sharing configuration. You can also review credit allocation by account, service, and billing month.

## Before you begin
<a name="credits-access"></a>

The agent needs `billing:GetCredits` to read credit details and `billing:GetCreditAllocationHistory` to read how credits were applied. For role setup, see [Agent permissions policy](setting-up.md#setting-up-agent-policy).

Specify the account and whether you want its credits or a summary across your organization. Organization-wide credit summaries require management-account data access. A member-account response describes the credits visible for that account.

For allocation questions, provide a billing month or date range. Include a credit ID if you want to trace one credit.

## Ask the agent
<a name="credits-prompts"></a>
+ "Show our remaining AWS credits and identify those expiring in the next 90 days. Keep balances in different currencies separate."
+ "Which services and purchase types can credit {{<credit-id>}} apply to? Show its sharing settings."
+ "Summarize how credits were applied last month by account and service. Identify any incomplete data."
+ "For credit {{<credit-id>}}, show the allocation history for {{<billing month>}}."

## Review the results
<a name="credits-results"></a>

Credit details include the identifier, description, unused balance, expiration, eligible products, and sharing information available to the agent. Check the account scope and currencies before interpreting a combined summary.

Allocation history shows where credits were applied. Review the billing months returned and any missing months or incomplete results before treating an allocation total as complete. Amounts associated with open bills can change as those bills are finalized.

AWS Cost Explorer credit adjustments describe the effect on reported costs. Credit balances and allocation history provide credit-level details, so the figures can describe different aspects of the same billing activity. For period-to-period cost effects, see [Explaining cost changes](cost-change-attribution.md).

The agent reads credit data without redeeming credits or changing sharing settings. Apply sharing changes yourself in the Billing and Cost Management console.