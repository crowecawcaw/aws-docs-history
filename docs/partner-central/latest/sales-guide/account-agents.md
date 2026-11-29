

# Using agents to analyze your accounts

The AWS Partner Central agent can analyze the charts on the **Insights** tab for you. Each chart has an **Analyze results** button. When you choose it, the AWS Partner Central agent opens in a chat panel and starts analyzing that chart. The agent uses the chart's current figures, so the analysis is specific to your accounts.

## Prerequisites
<a name="account-agents-prerequisites"></a>
+ Your account has migrated to AWS Partner Central in the AWS Management Console.
+ Your IAM user or role has the required permissions:
  + `partnercentral:GetCustomerAccount`
  + `partnercentral:SearchCustomerAccounts`
  + `partnercentral:GetCustomerAccountStatistics`
  + `partnercentral:ListCustomerAccountBulkJobs` (to review imports)
  + `partnercentral:GetCustomerAccountBulkJob` (to review imports)
  + `partnercentral:ListCustomerAccountBulkJobResults` (to review imports)
  + `partnercentral:GetCustomerAccountBulkJobReportUrl` (to review imports)
  + `partnercentral:CreateEngagement` (to request a planning session)
  + `partnercentral:CreateEngagementInvitation` (to request a planning session)
  + `partnercentral:ListEngagementInvitations` (to track planning requests)
  + `partnercentral:GetEngagementInvitation` (to track planning requests)
  + `partnercentral:UseSession`
+ Your organization is eligible for Account Mapping. For more information, see [Prerequisites](managing-accounts.md#accounts-prerequisites).
+ You have imported accounts, and at least one import has finished processing. For more information, see [Importing accounts](account-import.md).

**Important**  
Agent outputs are AI-generated and are intended to guide your sales activities. They don't guarantee accuracy or completeness. Verify all AI-generated content before you use it in customer engagements.

## Analyzing a chart
<a name="account-agents-access"></a>

**To analyze a chart**

1. On the **Account Mapping** page, choose the **Insights** tab. To analyze a single import instead, choose **View results** for the import on the **Imports** tab, and then choose the **Insights** tab.

1. On the chart that you want to analyze, choose **Analyze results**.

1. Review the analysis in the chat panel.

The following sections describe what the agent analyzes for each chart.

### Qualification breakdown
<a name="account-agents-qualification"></a>

The agent analyzes how many of your matched accounts qualify for an account planning session, and how the qualified accounts break down by segment.

### Program eligibility
<a name="account-agents-program"></a>

The agent analyzes how your accounts break down by the AWS partner programs that they're eligible for.

### AWS Marketplace solution categories
<a name="account-agents-solution-area"></a>

The agent compares the AWS Marketplace solution categories of your accounts against your own solutions and products. It highlights where your portfolio aligns with these accounts and where there are gaps.

### Engagement signals
<a name="account-agents-engagement"></a>

The agent analyzes how your accounts break down by AWS Marketplace engagement score and AWS Marketplace solution score.

## Related resources
<a name="account-agents-related"></a>
+ [Reviewing account insights](account-insights.md)
+ [Using agents for lead prospecting](lead-agents.md)
+ [Agents for opportunity management](https://docs.aws.amazon.com/partner-central/latest/sales-guide/partner-cosell-agent.html)