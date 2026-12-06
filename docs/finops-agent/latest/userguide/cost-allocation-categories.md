

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Improving cost allocation with Cost Categories

Use AWS Ops Agent for FinOps to review inconsistent cost allocation tags and prepare Cost Category definitions. The agent can identify variations in tag keys and values, such as differences in capitalization, spelling, separators, or namespaces, and propose rules that consolidate them for billing analysis.

## Before you begin
<a name="cost-allocation-categories-access"></a>

Run the analysis with access to the management account or a standalone account, where cost allocation tag and Cost Category management is available. The agent needs read access to tag activation status, existing Cost Category definitions, and the cost and usage data used in the analysis. Reviewing backfill history also requires `ce:ListCostAllocationTagBackfillHistory`.

Identify the allocation dimension you want to improve, such as cost center, team, or application. Provide any naming standards or mappings you want the proposed category to follow.

## Ask the agent
<a name="cost-allocation-categories-prompts"></a>
+ "Review our cost allocation tags for inconsistent keys and values. Show active and inactive tags separately."
+ "Propose Cost Category rules to consolidate the tag variants for {{<allocation dimension>}}. Check our existing categories before proposing a new one."
+ "Generate a report and Cost Category JSON using this mapping: {{<source tag values and desired category values>}}. Identify tags that need activation."
+ "Review our recent cost allocation tag backfill requests. Show the requested periods and whether each request completed successfully."

## Review and apply the proposal
<a name="cost-allocation-categories-results"></a>

The agent provides a downloadable Markdown report with tag findings and proposed Cost Category JSON. Inherited-value rules can consolidate multiple tag keys, while regular rules can map inconsistent tag values to a common category value. Existing categories can be candidates for consolidation or updates.

Tag-based rules match active cost allocation tags. Review inactive variants and activate the tags you intend to use before applying those rules. The cleanup assessment excludes AWS-generated tag keys from rename proposals.

You can inspect existing backfill requests to understand which historical billing periods were requested and whether processing completed. A request that is still processing or failed does not establish that the requested history has been updated. The agent reads the history without starting a backfill.

Review the definitions and apply them through the Billing and Cost Management console or the AWS CLI. The agent does not create or update categories, activate tags, backfill billing data, or retag resources. Cost Categories consolidate billing dimensions while the source resource tags remain in place.