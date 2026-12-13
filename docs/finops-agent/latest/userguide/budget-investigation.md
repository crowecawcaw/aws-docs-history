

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

For an AI budget that tracks spend per user or role, the result shows how many users have spend, how many reached their limit, and which users spent the most.

Reserved Instance and Savings Plans utilization or coverage budgets, AWS spend limits, and budgets on a billing group or custom billing view aren't supported. Usage budgets are reported in usage units.

This workflow doesn't change budgets, limits, alerts, or budget actions. To list budgets and compare them with their limits, see [Reviewing budgets](budget-review.md). For a cost change that doesn't involve a budget, see [Explaining cost changes](cost-change-attribution.md).

## Investigate budget alerts automatically
<a name="budget-investigation-automated"></a>

You can set up an event-based [automation](task-management.md#task-management-event-based) that investigates each budget alert when it arrives. When an alert threshold is reached, AWS Budgets sends a `Budget Threshold Reached` event from `aws.budgets` to the default event bus in your account in US East (N. Virginia). Budgets sends an event each time an alert threshold is crossed, and again in each new budget period if spend is still over it.

**Note**  
An organization-wide agent, in the delegated administrator or management account, investigates budgets owned by the management account. An account-scoped agent investigates budgets owned by the account it runs in. To investigate a budget owned by a member account automatically, use an account-scoped agent in that account.

To set one up in the AWS Ops Agent for FinOps web app, create a task, choose **Run when an event occurs**, and under **Event trigger** choose **Budget Threshold**. In the instructions, describe what you want, for example: "Investigate why the budget in this alert went over or alerted, and post the summary to {{<slack-channel>}}." You can't create budget alert automations in chat yet.

Each alert starts its own task. These tasks count toward the same event-driven usage limit as cost anomaly automations. When the limit is reached, new tasks are canceled until the limit resets.