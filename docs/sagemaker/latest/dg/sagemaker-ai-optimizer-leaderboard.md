

# Leaderboard

The leaderboard stores the candidates and provides a ranked list of them, so that you can compare candidate models by their evaluation metrics. Each candidate is a model that you evaluated, with its evaluation metrics. The candidate also records how the model was customized, such as the technique that was used to train it. Customizations can be combined and chained. For example, a candidate can be a base model that you fine-tuned, fine-tuned again with another technique, and then paired with an optimized prompt and with retrieval-augmented generation (RAG) from a knowledge base. The base model can come from Amazon Bedrock or JumpStart, or it can be the model that you run today on a SageMaker AI endpoint. Every optimization that the agent runs adds a candidate to the same leaderboard. You can deploy the model that wins to a SageMaker AI endpoint, and you can test a candidate on a copy of live traffic before you switch models.

A candidate is uniquely identified by its model and the evaluation criteria that it was scored against, and it carries the metrics from that evaluation, such as accuracy, faithfulness, or latency. For a RAG or prompt-optimized candidate, its knowledge base and prompt settings are also part of what identifies it. You can sort candidates by the metric that matters most to you, compare the top candidates, and deploy the best one. For more information about leaderboards outside a project, see [Customer Model Leaderboard](sagemaker-customer-leaderboard.md).

## What you can do
<a name="sagemaker-ai-optimizer-leaderboard-features"></a>
+ **Compare every candidate side by side** – Rank base models and customized models on the same leaderboard, whatever combination of fine-tuning, prompt optimization, and RAG produced them.
+ **Sort by the metric that matters** – Sort candidates by any evaluation metric to see which candidate performs best for your use case.
+ **Keep comparisons fair** – Every candidate in a project is scored on the same dataset and against the same evaluation criteria.
+ **Deploy the winner** – Choose the top candidate and deploy it. To test a fine-tuned candidate on real traffic before you switch models, run a shadow test against your production endpoint: choose **Deploy shadow test** for the candidate, or ask the agent. A percentage of live requests that you choose is copied to the candidate, your users see only the production model's responses, and both models are scored against the same evaluation criteria side by side. The test runs until you promote the candidate to production, stop the test, or discard it. Shadow tests work with real-time endpoints that serve a single model, and you pay for the candidate's instances while the test runs.

## Choosing and deploying a candidate
<a name="sagemaker-ai-optimizer-leaderboard-use"></a>

The following steps describe a typical workflow.

1. Evaluate a number of base models to set a baseline.

1. Evaluate the options that you want to try, such as a fine-tuned model, an optimized prompt, or a RAG setup.

1. Open the leaderboard and sort it by the metric that matters most for your use case.

1. Compare the candidates at the top across your other metrics, for example to trade a small loss in accuracy for lower latency or cost.

1. Deploy the candidate that you choose, or first run it as a shadow test against your production endpoint and promote it when its results hold up on live traffic.

## Automatic ingestion from MLflow
<a name="sagemaker-ai-optimizer-leaderboard-ingestion"></a>

You don't copy evaluation results into the leaderboard. Each evaluation logs its results to MLflow, and we add them to the project's leaderboard when the evaluation finishes.

### Prerequisites
<a name="sagemaker-ai-optimizer-leaderboard-ingestion-prerequisites"></a>

MLflow adds candidates with the execution role of your project's MLflow App. That role must allow `sagemaker:AddCandidate` on the project's leaderboard. The following policy statement grants it. Set `Resource` to the ARN of the project's leaderboard by replacing {{region}}, {{account-id}}, and {{leaderboard-name}} with your AWS Region, account ID, and the leaderboard's name.

```json
{
  "Effect": "Allow",
  "Action": "sagemaker:AddCandidate",
  "Resource": "arn:aws:sagemaker:region:account-id:leaderboard/leaderboard-name"
}
```

For more information about the MLflow App execution role, see [Set up IAM permissions for MLflow Apps](mlflow-app-setup-prerequisites-iam.md).

### How ingestion works
<a name="sagemaker-ai-optimizer-leaderboard-ingestion-flow"></a>

1. You start an evaluation in the project. The evaluation runs your candidate on the dataset and scores it against the project's evaluation criteria.

1. The evaluation logs its metrics to MLflow, together with what was evaluated: the model, the dataset, the evaluation criteria, and, for a RAG or prompt-optimized candidate, its knowledge base and prompt settings.

1. When the evaluation finishes, we add the candidate to the project's leaderboard with its metrics and a link to the evaluation.

We add only evaluations that finish successfully and produce at least one metric. We don't add evaluations that fail or that you stop.

### Missing candidates
<a name="sagemaker-ai-optimizer-leaderboard-ingestion-missing"></a>

If an evaluation finished but its candidate isn't on the leaderboard, check the following:
+ The evaluation produced metrics. If every request in the evaluation failed, there are no metrics to add. Check the evaluation's results, fix the cause, and run it again.
+ The MLflow App execution role allows `sagemaker:AddCandidate`. Add the permission so that later evaluations are added to the leaderboard automatically.
+ To add a candidate that is missing because the MLflow App execution role didn't allow `sagemaker:AddCandidate`, choose **Retry** for the candidate on the leaderboard, or ask the agent to add the missing candidate to the leaderboard. Retry adds the candidate with the execution role that SageMaker AI optimizer uses, which already allows `sagemaker:AddCandidate`, so you don't need to change the MLflow App role or run the evaluation again.