

# Customer Model Leaderboard

When you build a generative AI application, you usually try several options before you choose one. You might compare a few foundation models, fine-tune one of them, improve its prompt, and connect it to your own documents. Each option produces evaluation results, and without one place to see them, you compare them by hand.

A leaderboard stores your candidates and provides a ranked list of them, so that you can compare them by their evaluation metrics. A candidate is uniquely identified by its model and the evaluation criteria that it was scored against, and it carries the metrics from that evaluation, such as accuracy, faithfulness, or latency. For a retrieval-augmented generation (RAG) or prompt-optimized candidate, its knowledge base and prompt settings are also part of what identifies it. You can sort candidates by the metric that matters most to you, compare the top candidates, and pick the best one to deploy.

Each candidate is a model that you evaluated, with its evaluation metrics. The candidate also records how the model was customized, such as the technique that was used to train it. Customizations can be combined and chained. For example, a candidate can be a base model that you fine-tuned, fine-tuned again with another technique, and then paired with an optimized prompt and with RAG from a knowledge base. The base model can come from Amazon Bedrock or JumpStart, or it can be the model that you run today on a SageMaker AI endpoint.

## What you can do
<a name="sagemaker-customer-leaderboard-features"></a>
+ **Compare every candidate side by side** – Rank base models and customized models on the same leaderboard, whatever combination of fine-tuning, prompt optimization, and RAG produced them.
+ **Sort by the metric that matters** – Call `ListCandidates` with `SortBy` set to `METRIC` and a `SortMetric` to rank candidates by any evaluation metric, in ascending or descending order. You can also filter the list to candidates evaluated on the same dataset or against the same evaluation criteria.
+ **Keep comparisons fair** – Compare candidates that were evaluated on the same dataset and against the same evaluation criteria.
+ **Find the model to deploy** – Use the top candidate's model reference to deploy it with SageMaker AI hosting. The leaderboard doesn't deploy models. For more information, see [Deploy models for inference](deploy-model.md).

## Adding candidates
<a name="sagemaker-customer-leaderboard-how"></a>

Evaluations that run in a SageMaker AI optimizer project add their results to the project's leaderboard automatically. For more information about how this works, see [Automatic ingestion from MLflow](sagemaker-ai-optimizer-leaderboard.md#sagemaker-ai-optimizer-leaderboard-ingestion).

To add results from your own evaluations, use either of the following methods:
+ **MLflow** – Log your metrics to an MLflow run in a SageMaker AI MLflow App and tag the run with the leaderboard. When the run finishes, we add the candidate.
+ **AddCandidate API** – Call `AddCandidate` with the candidate and its metrics.

### Adding candidates from MLflow
<a name="sagemaker-customer-leaderboard-add-mlflow"></a>

Prerequisite: The execution role of your MLflow App must allow `sagemaker:AddCandidate` on the leaderboard. For more information about the role, see [Set up IAM permissions for MLflow Apps](mlflow-app-setup-prerequisites-iam.md).

Set the following tags on the run before the run ends.

`mlflow.sagemaker.leaderboard.arn`  
The ARN of the leaderboard to add the candidate to. Required.

`mlflow.sagemaker.leaderboard.subject.model_ref`  
The model that you evaluated, for example an Amazon Bedrock model ID or a model package ARN. Required.

`mlflow.sagemaker.leaderboard.eval_criteria_arn`  
The ARN of the evaluation criteria that you scored the model against. Required.

`mlflow.sagemaker.leaderboard.dataset_arn`  
The ARN or Amazon S3 URI of the dataset that you evaluated on. Optional.

`mlflow.sagemaker.leaderboard.candidate.display_name`  
The candidate's name on the leaderboard. Optional. If you don't set it, the run name is used.

`mlflow.sagemaker.leaderboard.candidate.labels`  
Labels for the candidate, as a JSON object of strings, for example `{"CandidateType": "Baseline"}`. Optional.

The following Python example logs two metrics and tags the run. When the `with` block exits, the run finishes and we add the candidate.

```python
import mlflow

mlflow.set_tracking_uri("arn:aws:sagemaker:us-west-2:111122223333:mlflow-app/app-EXAMPLE")

with mlflow.start_run(run_name="my-model-v2"):
    mlflow.set_tags({
        "mlflow.sagemaker.leaderboard.arn": "arn:aws:sagemaker:us-west-2:111122223333:leaderboard/my-leaderboard",
        "mlflow.sagemaker.leaderboard.subject.model_ref": "us.anthropic.claude-sonnet-5-5",
        "mlflow.sagemaker.leaderboard.eval_criteria_arn": "arn:aws:sagemaker:us-west-2:111122223333:hub-content/my-hub/JsonDoc/my-criteria/1.0.0",
        "mlflow.sagemaker.leaderboard.dataset_arn": "s3://amzn-s3-demo-bucket/eval/dataset.jsonl",
    })
    mlflow.log_metrics({"accuracy": 0.91, "format_valid": 0.98})
```

We add a candidate only for a run that finishes successfully with at least one metric. Metric names can contain letters, numbers, underscores (\_), hyphens (-), slashes (/), colons (:), and periods (.), and must start with a letter or number.

### Adding candidates with the API
<a name="sagemaker-customer-leaderboard-add-api"></a>

Prerequisite: Your IAM identity must allow `sagemaker:AddCandidate` on the leaderboard.

The following AWS CLI example adds a candidate with one evaluation result.

```bash
aws sagemaker add-candidate \
    --leaderboard-arn arn:aws:sagemaker:us-west-2:111122223333:leaderboard/my-leaderboard \
    --display-name my-model-v2 \
    --labels CandidateType=Baseline \
    --candidate-config '{"CustomerModelConfig": {
        "ModelRef": "us.anthropic.claude-sonnet-5-5",
        "EvalCriteriaArn": "arn:aws:sagemaker:us-west-2:111122223333:hub-content/my-hub/JsonDoc/my-criteria/1.0.0",
        "DatasetArn": "s3://amzn-s3-demo-bucket/eval/dataset.jsonl"}}' \
    --evaluation-results '[{
        "CriterionName": "default",
        "Metrics": {"accuracy": 0.91, "format_valid": 0.98},
        "Producer": "MY-EVAL-APP",
        "RecordedAt": "2026-11-20T18:00:00Z"}]'
```

The response contains the ID of the new candidate.

## Choosing a candidate to deploy
<a name="sagemaker-customer-leaderboard-use"></a>

The following steps describe a typical workflow.

1. Evaluate a number of base models on your dataset to set a baseline.

1. Evaluate the options that you want to try, such as a fine-tuned model, an optimized prompt, or a RAG setup, on the same dataset and with the same evaluation criteria.

1. Call `ListCandidates` with `SortBy` set to `METRIC` and a `SortMetric` for the metric that matters most for your use case.

1. Compare the candidates at the top across your other metrics, for example to trade a small loss in accuracy for lower latency or cost.

1. Call `GetCandidate` to get the chosen candidate's details, including its model reference, and then deploy that model with SageMaker AI hosting. For more information, see [Deploy models for inference](deploy-model.md).

## Supported Regions
<a name="sagemaker-customer-leaderboard-regions"></a>

The Leaderboard API is available in the following AWS Regions:
+ US East (N. Virginia)
+ US West (Oregon)