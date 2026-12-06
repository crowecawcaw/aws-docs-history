

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Explaining cost changes

Ask AWS Ops Agent for FinOps why costs changed between two periods. The agent can rank increases and decreases and identify the available evidence for usage, rate, discount, fee, credit, and refund effects. For general spend summaries, see [Asking about costs](cost-inquiry.md).

## Before you begin
<a name="cost-change-attribution-access"></a>

The agent needs access to AWS Cost Explorer cost and usage data. Comparisons between completed calendar months also use Cost Explorer cost comparison and driver data when those permissions are available.

Specify both periods and any account, service, Region, or billing view filters. You can choose a cost metric, such as unblended cost or amortized cost. If you ask about a difference from expected spend, identify the expectation, such as a budget or prior period.

## Ask the agent
<a name="cost-change-attribution-prompts"></a>
+ "Explain why last month's costs changed from the month before. Rank the increases and decreases, including credits and refunds."
+ "Compare month-to-date costs with the equivalent days last month and identify the largest drivers by service and account."
+ "Explain the change in amortized costs for {{<account or billing view>}} between {{<baseline period>}} and {{<comparison period>}}. Separate usage effects from rate and adjustment effects where the data supports them."

## Review the results
<a name="cost-change-attribution-results"></a>

The result states the periods, filters, and metric and ranks positive and negative contributions. Credits and refunds are included by default, with gross charges, adjustment effects, and net costs distinguished. New or ended spending can appear as a separate contributor.

To investigate credit balances, expiration dates, or the allocation of individual credits, see [Reviewing AWS credits](credits.md).

For partial periods, the agent uses comparable elapsed days or daily averages. Review the comparison basis before interpreting a percentage change. A rate or mix effect alone does not establish a published price change, resource configuration change, or operational root cause.

This analysis explains cost variation; it does not establish that Cost Anomaly Detection identified an anomaly or reconcile invoice line items. For a detected anomaly, see [Investigating cost anomalies](cost-anomaly-detection.md). Missing driver data can leave some changes unclassified.