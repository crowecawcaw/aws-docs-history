

# Blocking Amazon Bedrock usage with an AI cost budget

You can set up an AI cost budget to block new Amazon Bedrock requests when the budget's spend reaches 100 percent of its limit. When blocking takes effect, AWS Budgets also sends you an alert.

<a name="budgets-action-block-bedrock-turn-on"></a>

**To turn on blocking for an AI cost budget**

1. Create an AI cost budget that meets the requirements in [Requirements for blocking Amazon Bedrock usage](#budgets-action-block-bedrock-requirements). For the steps, see [Creating an AI cost budget for Amazon Bedrock, Kiro, and AWS Quick](create-ai-cost-budget.md).

1. On the **Alerts and blocking** step, under **Block requests**, turn on **Block Bedrock requests**.

1. Select **Allow AWS Budgets to block requests with Service Control Policies (SCPs)**.

1. Finish creating the budget. Blocking takes effect when you create the budget.

## Requirements for blocking Amazon Bedrock usage
<a name="budgets-action-block-bedrock-requirements"></a>

To block Amazon Bedrock usage with an AI cost budget, you must meet the following requirements:
+ The budget is an account-level budget. Blocking isn't available for AI cost budgets for users or groups.
+ You create the budget from the management account of an organization in AWS Organizations. You can't block usage from a budget in a member account or a standalone account.
+ Your organization has all features turned on, and service control policies (SCPs) are turned on for the organization root. For more information, see [Service control policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) in the *AWS Organizations User Guide*.
+ The budget covers only Amazon Bedrock, with **All models** selected. Linked account is the only filter that you can use. You can select up to 100 linked accounts. If you choose specific providers or models, or add any other filter, blocking isn't available.
+ You allow AWS Budgets to create the `AWSServiceRoleForBudgetsActionExecution` service-linked role. For more information, see [Using service-linked roles for AWS Budgets actions](budgets-actions-SLR.md).

## How blocking works
<a name="budgets-action-block-bedrock-how"></a>

Blocking uses two pieces that work together:
+ A service control policy (SCP) enforces the block. An SCP is an AWS Organizations policy that limits what the accounts in your organization can do. A deny in the SCP stops Amazon Bedrock requests in those accounts.
+ The `AWSServiceRoleForBudgetsActionExecution` service-linked role lets AWS Budgets create, update, and remove that SCP on your behalf. The role can manage only SCPs that have the `budgets:managed` tag. For more information, see [Using service-linked roles for AWS Budgets actions](budgets-actions-SLR.md).

When you turn on blocking for an AI cost budget, AWS Budgets creates one SCP for that budget in your organization. The SCP has the tag `budgets:managed` with the value `true`. AWS Budgets attaches the SCP as follows:
+ If the budget has no linked account filter, AWS Budgets attaches the SCP to the organization root. The SCP then applies to every account in the organization except the management account.
+ If the budget has a linked account filter, AWS Budgets attaches the SCP to each linked account in the filter.

Until the budget reaches its limit, the SCP doesn't deny any actions. When the budget's spend reaches its limit, AWS Budgets updates the SCP to deny the following actions:
+ `bedrock:InvokeModel*`, which also covers the `Converse` and `ConverseStream` operations
+ `bedrock:CreateModelInvocationJob`
+ `bedrock-mantle:CreateInference`

AWS Budgets removes the deny from the SCP and restores Amazon Bedrock access in either of the following cases:
+ A new budget period starts, such as a new month for a monthly budget.
+ You increase the budget amount above the current spend.

AWS Budgets sends you a notification when it blocks Amazon Bedrock, when it restores access, and when it can't apply blocking. For example, you receive a notification if the service-linked role was deleted, or if the SCP was detached or deleted.

## Considerations for blocking Amazon Bedrock usage
<a name="budgets-action-block-bedrock-considerations"></a>
+ SCPs don't apply to the management account. Amazon Bedrock usage in the management account isn't blocked, but it still counts toward the budget's spend.
+ Blocking stops all new Amazon Bedrock model inference requests, including requests that aren't priced by token and aren't tracked in the budget.
+ Blocking stops new requests. It doesn't stop Amazon Bedrock work that is already running, such as Provisioned Throughput or batch inference jobs that already started. A request that Amazon Bedrock accepted before the block took effect, such as queued background inference, also keeps running.
+ The service control policy (SCP) applies to every request, whatever credentials the caller uses, including long-term Amazon Bedrock API keys.
+ If more than one AI cost budget covers the same account, blocking from any one of those budgets blocks Amazon Bedrock in that account.
+ Each AI cost budget that blocks Amazon Bedrock uses one SCP on each target that it's attached to. AWS Organizations limits the number of SCPs that you can attach to a root, organizational unit, or account. If AWS Budgets can't attach the SCP to every target, it doesn't turn on blocking and sends you a notification. For more information, see [Quotas and service limits for AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_reference_limits.html) in the *AWS Organizations User Guide*.
+ Don't edit, detach, or delete the SCPs that have the `budgets:managed` tag. If you do, AWS Budgets might not be able to block Amazon Bedrock usage.
+ When you turn off blocking for an AI cost budget, or delete the budget, AWS Budgets detaches and deletes the SCP for that budget.
+ Standard AWS Budgets pricing applies for action-enabled budgets, including budgets with blocking turned on. For more information, see [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/).

## Turning on blocking with the API
<a name="budgets-action-block-bedrock-api"></a>

To turn on blocking with the AWS Budgets API, call [`CreateBudgetAction`](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_budgets_CreateBudgetAction.html) with the action type `BLOCK_SERVICE`, and specify the service to block in `BlockServiceActionDefinition`. The budget must be a `COST` budget that uses the `PublicOnDemandCost` or `EstimatedContractedCost` metric, and it must meet the requirements in [Requirements for blocking Amazon Bedrock usage](#budgets-action-block-bedrock-requirements).