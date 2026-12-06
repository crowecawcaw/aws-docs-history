

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Investigating budget alerts

AWS Budgets tells you that spend crossed a threshold. Ask AWS Ops Agent for FinOps to find out why. The agent looks at the costs the budget tracks and ranks the services, accounts, Regions, and usage types that changed, and when. It shows whether each change came from higher usage or higher rates. The agent can also explain why a budget shows $0 when you know you are spending.

## Before you begin
<a name="budget-investigation-access"></a>

Use an agent in the account that owns the budget. The agent needs `budgets:ViewBudget` and access to AWS Cost Explorer cost and usage data. For more information about the agent role, see [Agent permissions policy](setting-up.md#setting-up-agent-policy).

Name the budget, or paste the alert. If you don't name a budget, the agent checks which budgets are over or forecast to go over. The agent investigates one budget at a time.

## Ask the agent
<a name="budget-investigation-prompts"></a>
+ "Why did my {{<budget-name>}} budget go over this month?"
+ "I got this budget alert. What's driving it? {{<pasted alert>}}"
+ "Why does my {{<budget-name>}} budget show $0 when I know we're spending?"

## Review the results
<a name="budget-investigation-results"></a>

The result states the budget, its limit and spend, the alert type (actual or forecasted), and the period analyzed. It then ranks what changed and says whether the changes share a cause. The result reports findings only; it doesn't recommend changes.

Reserved Instance and Savings Plans utilization or coverage budgets, AWS spend limits, and budgets on a billing group or custom billing view aren't supported. Usage budgets are reported in usage units.

This workflow doesn't change budgets, limits, alerts, or budget actions. To list budgets and compare them with their limits, see [Reviewing budgets](budget-review.md). For a cost change that doesn't involve a budget, see [Explaining cost changes](cost-change-attribution.md).