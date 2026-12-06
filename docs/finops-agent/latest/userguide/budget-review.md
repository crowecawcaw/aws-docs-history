

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Reviewing budgets

Use AWS Ops Agent for FinOps to review existing AWS Budgets and identify cost budgets that have exceeded their limits or are forecast to exceed them. The agent can retrieve budget names, types, limits, periods, cost filters, and the actual and forecasted amounts available for each budget.

## Before you begin
<a name="budget-review-access"></a>

Create the budgets you want to review in AWS Budgets. The agent needs `budgets:ViewBudget` for the account that owns them. For role setup, see [Agent permissions policy](setting-up.md#setting-up-agent-policy).

Provide the account and a budget name if you want to inspect one budget. If you ask about budget performance across an account, identify whether you want cost budgets or another budget type, such as usage or commitment coverage.

## Ask the agent
<a name="budget-review-prompts"></a>
+ "Which of our cost budgets have exceeded their limits or are forecast to exceed them? Show actual spend, forecasted spend, and the budget period."
+ "Review budget {{<budget-name>}} in account {{<account-id>}}. Explain its limit and the cost filters that define what it tracks."
+ "List the budgets in {{<account-id>}} and group them by budget type. Identify budgets without a forecasted amount."

## Review the results
<a name="budget-review-results"></a>

For cost budgets, compare the actual and forecasted spend with the limit for the same budget period. A forecasted amount describes expected spend for that period; it is separate from spend already incurred. A missing forecast does not establish that the budget will remain within its limit.

Check each budget's type, measurement unit, period, and filters. Budgets can track overlapping costs, so adding their limits or actual amounts can count the same spend more than once. Review any incomplete results before treating the response as an account-wide budget inventory.

This workflow reads budget information without creating budgets, changing limits, or configuring notifications or budget actions. Manage those settings in AWS Budgets. For a broader spend breakdown, see [Asking about costs](cost-inquiry.md).