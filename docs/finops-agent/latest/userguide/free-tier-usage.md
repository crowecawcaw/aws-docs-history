

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Reviewing Free Tier usage

Ask AWS Ops Agent for FinOps to review the AWS Free Tier usage data available for your account. The agent can compare actual usage with the limits returned for each offer and filter the results by service, Region, or usage type.

## Before you begin
<a name="free-tier-usage-access"></a>

The agent needs `freetier:GetFreeTierUsage` for the account you want to review. For role setup, see [Agent permissions policy](setting-up.md#setting-up-agent-policy).

Identify the account and any services or Regions to inspect. Specify a usage threshold if you want to focus on offers approaching their limits, such as offers at or above 80 percent of the reported allocation.

## Ask the agent
<a name="free-tier-usage-prompts"></a>
+ "Show our Free Tier usage by service and Region, including actual usage, limit, and measurement unit."
+ "Which Free Tier offers are at or above 80 percent of their limits? Rank them by usage percentage."
+ "Review Free Tier usage for {{<service>}} in {{<Region>}}. Identify offers with missing usage or limit data."

## Review the results
<a name="free-tier-usage-results"></a>

The response identifies the service, Region, usage type, actual usage, limit, and unit available for each offer. Compare usage and limits within the same unit. When usage or limit data is missing, a usage percentage might not be available.

Review any account, service, or Region filters and incomplete results before treating the response as a full Free Tier usage summary. The results cover the offer data returned by the Free Tier Usage API. For overall account spend, see [Asking about costs](cost-inquiry.md). For credit balances and expiration dates, see [Reviewing AWS credits](credits.md).

The agent reads usage without changing your Free Tier plan, offer eligibility, or alert settings. Manage those settings through the Billing and Cost Management console.