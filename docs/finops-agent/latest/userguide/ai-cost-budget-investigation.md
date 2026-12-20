

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Investigating AI cost budgets

With [AI cost budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/create-ai-cost-budget.html) in AWS Budgets, you can track spend on AI services, such as Amazon Bedrock inference, within minutes of usage. Ask AWS Ops Agent for FinOps why an AI cost budget is close to or over its limit. You see which usage type groups, usage types, accounts, and AWS Regions changed, and when. For a budget that tracks spend for each user, you also see which users spent the most and which reached their limit.

## Before you begin
<a name="ai-cost-budget-investigation-access"></a>

Use an agent in the account that owns the budget. The agent needs `budgets:ViewBudget` and access to AWS Cost Explorer cost and usage data. For more information about the agent role, see [Agent permissions policy](setting-up.md#setting-up-agent-policy).

Name the budget, or paste the alert. For a budget that tracks spend for each user, you can also name a user to explain that user's spend. The agent investigates one budget at a time.

## Ask the agent
<a name="ai-cost-budget-investigation-prompts"></a>
+ "Why is my {{budget-name}} AI cost budget already at 90% this month?"
+ "Which usage types and accounts drove the spend in my {{budget-name}} budget this week?"
+ "Which users spent the most in {{budget-name}}, and who reached their limit?"
+ "Why did {{user}} reach their limit in {{budget-name}}?"
+ "My {{budget-name}} budget is blocking Amazon Bedrock usage. What drove the spend?"

## Review the results
<a name="ai-cost-budget-investigation-results"></a>

The result states the budget, its limit and spend, its alerts and budget actions, and the period analyzed. If the budget blocks Amazon Bedrock usage, the result says whether the block has run. The result then ranks what changed and says whether the changes share a cause.

The figures come from the same near real-time data as the AI cost dashboard. They include today's spend and are estimates. The agent can analyze about the last 60 days. AI cost budgets have no forecast, so the result doesn't include one.

For a budget that tracks spend for each user, the result depends on how the limit applies:
+ If each user has their own limit, the result shows how many users have spend and how many reached their limit. It lists the users who spent the most, with each user's share of the total and percent of their limit.
+ If all users share one limit, the result compares their combined spend with the limit and lists the users who spent the most.

You see each user as their IAM ARN or IAM Identity Center user ID. Budgets counts each user's spend itself. For a user close to the limit, the agent's figure and the budget's figure can differ, and the result gives you both. Spend with no user recorded has its own line.

The agent can't always break down a budget's spend, for example when the budget filters on an Amazon Bedrock model provider, model, or inference type. In that case, the result gives the budget's own figures only.

This workflow doesn't change budgets, limits, alerts, or budget actions. For more information about raising a limit or lifting a block, see AI cost budgets in the *AWS Cost Management User Guide*. For more information about other budgets, see [Investigating budget alerts](budget-investigation.md).