

# Monitoring your AI spend with the AI cost dashboard

The AI cost dashboard shows your spend on Amazon Bedrock, Kiro, and AWS Quick within minutes of usage. AI workloads can run up large costs quickly, so seeing spend as it happens helps you spot a spike and act before it grows. You can break down spend by account, Region, model, IAM principal, and more to understand *what* is driving cost. You can also see spend by IAM Identity Center user and group, and by user attributes such as department and cost center, to see *who* is driving cost.

The dashboard includes the following costs:
+ Amazon Bedrock model inference (token-priced)
+ Kiro credits used through credit pooling. Every credit consumed has a cost.
+ AWS Quick agent hours. The dashboard shows all agent hours, including the hours included with your subscription. Included hours show a cost of $0 as you pre-paid for them, and only hours beyond them (pay-per-use agent hours, also called overage) have a cost.

Costs that aren't usage-based, such as AWS Quick subscriptions, Kiro seats and credit packs, and Amazon Bedrock Provisioned Throughput, aren't included.

The AI cost dashboard is available at no additional cost. It includes cost and usage data for all commercial AWS Regions, except the AWS GovCloud (US) Regions and the China Regions.

**Note**  
The AI cost dashboard shows data from November 25, 2026, onward.

## Accounts included in the dashboard
<a name="ai-cost-dashboard-accounts"></a>
+ When you sign in to the management account of an organization, the dashboard shows spend for the management account and all of its linked accounts.
+ When you sign in to a linked account or a standalone account, the dashboard shows spend for that account only.

## Cost metric
<a name="ai-cost-dashboard-cost-types"></a>

The dashboard can show your spend in two cost metric options:
+ **Public On-Demand Cost**: your on-demand usage priced at AWS public rates, before commitment-based discounts such as Reserved Instances and Savings Plans, tax, credits, and refunds. Each SKU is priced at a single public rate. Where a SKU has a free tier or volume tiers, the highest-tier rate is used.
+ **Estimated Contracted Cost**: your on-demand usage priced at your most recently billed rate, including negotiated discounts, and before commitment-based discounts such as Reserved Instances and Savings Plans, tax, credits, and refunds. Where no rate has been billed yet, the public on-demand rate is used.

## Tracking spend by user and group
<a name="ai-cost-dashboard-users"></a>

The dashboard can show your spend by individual user across Amazon Bedrock, Kiro, and AWS Quick. You can group and filter your spend by IAM Identity Center user, IAM Identity Center group, and user attributes: department, organization, division, and cost center.

To attribute spend to individual users, set up IAM Identity Center, turn on user-level attribution, and set up trusted identity propagation. For more information, see [Setting up AI tracking at the user level](ai-cost-dashboard-getting-started.md#ai-cost-dashboard-user-setup).

When you sign in to a linked account, the dashboard shows the spend of the users that operate within that linked account.

**Note**  
The users come from the IAM Identity Center instance of the management account.

For Amazon Bedrock, user-level tracking includes only token-priced model inference, and only when the requests are sent to the Amazon Bedrock Runtime endpoint. Requests sent to the Amazon Bedrock Mantle endpoint, batch inference, and bidirectional streaming aren't included.

## How the dashboard compares to your bill
<a name="ai-cost-dashboard-estimates"></a>

The dashboard calculates your costs from usage as it arrives, so costs appear within minutes. It multiplies your usage, such as tokens, by the rate for the selected cost metric. These costs can differ from your final bill and from Cost Explorer.

For billed costs, use Cost Explorer. For more information, see [Analyzing your costs and usage with AWS Cost Explorer](ce-what-is.md).

**Topics**
+ [Accounts included in the dashboard](#ai-cost-dashboard-accounts)
+ [Cost metric](#ai-cost-dashboard-cost-types)
+ [Tracking spend by user and group](#ai-cost-dashboard-users)
+ [How the dashboard compares to your bill](#ai-cost-dashboard-estimates)
+ [Getting started with the AI cost dashboard](ai-cost-dashboard-getting-started.md)
+ [Viewing and analyzing your AI spend](ai-cost-dashboard-using.md)