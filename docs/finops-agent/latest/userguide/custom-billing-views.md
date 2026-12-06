

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Preparing custom billing views

Ask AWS Ops Agent for FinOps to prepare custom billing views for a Cost Category. You can request one view per category value or a combined view for selected values. The agent reviews the category, its values, and existing views, then generates an AWS CLI script for you to review and run.

## Before you begin
<a name="custom-billing-views-access"></a>

The agent needs access to the Primary Billing View, existing billing views, Cost Category definitions, and cost and usage data. Choose a Cost Category supported by Billing Views. For help preparing categories, see [Improving cost allocation with Cost Categories](cost-allocation-categories.md).

Running the generated script requires the AWS CLI, credentials with permission to create billing views, and access to the source billing view. The permissions needed to run the script are separate from the agent's read access.

## Ask the agent
<a name="custom-billing-views-prompts"></a>
+ "Prepare one custom billing view per value in Cost Category {{<category-name>}}. Check for existing views first."
+ "Generate a script for a combined billing view containing {{<selected values>}} from {{<category-name>}}."
+ "Show the proposed names and exact Cost Category filters before generating the script. Ask me how to handle duplicate names."
+ "Inspect billing view {{<billing-view-arn>}}. Show its filters, source views, health status, and sharing policy."

## Review and run the script
<a name="custom-billing-views-results"></a>

You can also ask the agent to inspect an existing billing view's filters, source views, health status, and sharing policy. This can help explain missing source data or access issues. Review sharing changes separately and apply them yourself.

Review the selected category values, proposed names, and existing view matches. If a category is processing or values have no observed spend, the agent identifies that condition rather than treating it as proof that a value is invalid.

Download the generated text file, review its bash and AWS CLI commands, and save it with a `.sh` extension. Run it using an authorized account, then verify the created views in the Billing and Cost Management console.

The agent generates the script without executing it or creating views. This workflow prepares Cost Category filters; it does not prepare account or tag filters or configure sharing permissions. Review sharing separately if other users need access to the created views.