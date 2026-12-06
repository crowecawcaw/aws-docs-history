

# Goal and evaluation criteria in SageMaker AI optimizer

Every project has a goal and evaluation criteria. The goal is what you want the model to do, for example, extracting the relationship between each chemical and protein in a biomedical abstract. The evaluation criteria are measurable thresholds that show whether a model meets that goal, for example, document-level precision of at least 0.70 and recall of at least 0.60.

You describe the goal to the agent in the conversation. The agent turns it into criteria, asks you to approve them, and then registers them so that every evaluation in the project is scored against the same bar.

## What you can do
<a name="sagemaker-ai-optimizer-goal-features"></a>
+ **Define success before you choose a model** – The agent drafts a use case specification, a way to score each output, and a threshold for each metric. You can accept each one or edit it.
+ **See what the project is aiming for** – The **Goal** page shows the objective and every criterion with its threshold.
+ **Keep results comparable** – Criteria are locked, so every run in the project is judged by the same bar.

## How the agent defines success
<a name="sagemaker-ai-optimizer-goal-define"></a>

When you start a project, the agent does the following:

1. Asks about your use case and data, and drafts a use case specification for you to approve.

1. Chooses how each output is scored, for example with evaluator code that runs as an AWS Lambda function or with a judge model, and asks you to confirm.

1. Proposes a threshold for each metric. You can accept each threshold or change it. Besides quality metrics, criteria can cover latency and cost.

1. After you approve, deploys the evaluator and registers the criteria.

The agent asks you to approve the criteria and the evaluator before it registers or deploys them.

When a metric needs custom scoring, the agent writes the evaluator code for you. You don't need to write it yourself, but you can view and edit it. The code is saved in the project's repository. For more information, see [Project repository in SageMaker AI optimizer](sagemaker-ai-optimizer-repository.md).

## View a project's goal
<a name="sagemaker-ai-optimizer-goal-view"></a>

1. Open your project.

1. In the project navigation, choose **Goal**.

The page has two sections.

Objective  
The target that the project works toward, as you agreed it with the agent.

Evaluation criteria  
Each metric with its threshold, for example `doc_precision` at least 0.70. The agent measures runs against these criteria to show whether the project is reaching its goal.

## Change the criteria
<a name="sagemaker-ai-optimizer-goal-change"></a>

To change the objective, ask the agent in the conversation panel.

The project locks the criteria, so every run is judged by the same bar and results stay comparable over time. To change a criterion, ask the agent in the conversation. The agent proposes updated criteria for your approval.

Earlier results stay scored against the version that they ran under. To see results under a specific version, choose the criteria version on the **Experiments** or **Leaderboard** page.

## What you might see
<a name="sagemaker-ai-optimizer-goal-states"></a>

The **Goal** page can show the following messages:

**No evaluation criteria**  
The agent hasn't defined criteria yet. It defines them as you describe your goals in the conversation.

**Checking for criteria**  
The page is looking up the project's criteria.

**Some criteria are missing**  
To load the remaining criteria, choose **Retry**. Until then, the list is incomplete.

**Unable to load evaluation criteria**  
Choose **Retry**. If the message stays, check that you have permission to view the project's criteria.

## Next steps
<a name="sagemaker-ai-optimizer-goal-next-steps"></a>

For more information about experiments, see [Track experiments in SageMaker AI optimizer](sagemaker-ai-optimizer-experiments.md).