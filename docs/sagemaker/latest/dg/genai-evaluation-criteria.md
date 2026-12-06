

# Define Evaluation Criteria

Evaluation Criteria define the bar that a model must meet. One Evaluation Criteria document describes one benchmark and its bar: the Evaluators that score each sample, the checks that decide whether each sample passes, the aggregations over all samples, and the checks that decide whether the Evaluation Criteria passes. The same Evaluation Criteria document runs on a dataset and, for custom benchmarks, on live traffic.

## How Evaluation Criteria work
<a name="genai-evaluation-criteria-concepts"></a>

An Evaluation Criteria document has two parts that you can think of separately:
+ **The benchmark** says what to measure: the dataset and the Evaluators that score each response. A custom benchmark lists your own Evaluators. A public benchmark names a benchmark that SageMaker AI provides, with its own dataset and scoring.
+ **The bar** says how good the scores must be: the pass conditions, written as boolean expressions in the Common Expression Language (CEL).

The metrics flow through the document in a fixed order. Use this order to decide what to write, and to see which names an expression can use:

1. Each Evaluator emits named metrics for each sample, such as `correctness`. The names come from the `OutputMetrics` of the Evaluator. A built-in Evaluator's metric is available by its metric name, such as `correctness`, or by the Evaluator identifier, such as `Builtin.Correctness`.

1. `PerSamplePassConditions` read those metrics and decide whether each sample passes. A sample passes when all of the conditions pass. Each condition then becomes a per-sample value, with the name of the condition.

1. `MetricAggregations` combine a per-sample value across all samples into one number, such as the mean of `correctness`, or the pass rate of a condition. Each aggregation has a `Name`.

1. `BenchmarkPassConditions` read the aggregation names and decide whether the Evaluation Criteria pass. The Evaluation Criteria pass when all of them pass.

Keeping the benchmark and the bar separate means that scores stay comparable when only the bar changes, because the data and Evaluators are the same. Without `BenchmarkPassConditions`, the Evaluation Criteria report scores and the sample pass rate, with no pass or fail result. After a job runs, the summary of the job records each pass condition with the value that each name had, so you can see why the Evaluation Criteria passed or failed.

An Evaluation Criteria document describes one benchmark and its dataset. If you want to check several datasets, such as a general quality set and a set of hard cases, create one Evaluation Criteria document for each, and run one job for each. This keeps results from different datasets from mixing.

## Create Evaluation Criteria
<a name="genai-evaluation-criteria-create"></a>

1. Choose a benchmark type. Use `CustomBenchmark` to score your own data with Evaluators. Use `PublicBenchmark` to run a platform benchmark.

1. List the Evaluators in `Scorers` for a custom benchmark. Name exactly one of `Evaluator` or `BuiltInEvaluator` in each scorer.

1. Write `PerSamplePassConditions` that decide whether each sample passes, `MetricAggregations` that combine the samples, and `BenchmarkPassConditions` that decide whether the Evaluation Criteria passes.

1. Import the document as hub content of type `JsonDoc`, with `"SubType": "AWS/EvaluationCriteria"` in the envelope. The hub content name is the identity of the Evaluation Criteria. Note the hub content ARN, which you pass to the job.

## Example: custom benchmark
<a name="genai-evaluation-criteria-custom"></a>

The following Evaluation Criteria score support answers with a built-in Evaluator and an LLM judge that you created. A sample passes when both per-sample checks pass. The Evaluation Criteria pass when the mean correctness and the pass rate meet the bar.

```json
{
  "DisplayName": "Support answer quality",
  "Description": "Support answers are correct on average and at least 90% of samples have accuracy above 0.5.",
  "CustomBenchmark": {
    "Dataset": {
      "DatasetArn": "arn:aws:sagemaker:us-west-2:111122223333:hub-content/support-hub/DataSet/support-questions/1.0.0"
    },
    "Scorers": [
      {
        "BuiltInEvaluator": "Builtin.Correctness"
      },
      {
        "Evaluator": "arn:aws:sagemaker:us-west-2:111122223333:hub-content/support-hub/JsonDoc/accuracy-judge/1.0.0"
      }
    ]
  },
  "PerSamplePassConditions": [
    {
      "Name": "not_wrong",
      "Language": "CEL",
      "ReturnType": "boolean",
      "Value": "correctness >= 1.0"
    },
    {
      "Name": "accurate",
      "Language": "CEL",
      "ReturnType": "boolean",
      "Value": "accuracy > 0.5"
    }
  ],
  "MetricAggregations": [
    {
      "MetricName": "correctness",
      "Name": "correctness_mean",
      "AggregationType": "mean",
      "Direction": "higher_is_better"
    },
    {
      "MetricName": "accurate",
      "Name": "accurate_rate",
      "AggregationType": "mean",
      "Direction": "higher_is_better",
      "Description": "Share of samples with accuracy above 0.5."
    }
  ],
  "BenchmarkPassConditions": [
    {
      "Name": "quality_bar",
      "Language": "CEL",
      "ReturnType": "boolean",
      "Value": "correctness_mean >= 1.6"
    },
    {
      "Name": "pass_rate_bar",
      "Language": "CEL",
      "ReturnType": "boolean",
      "Value": "accurate_rate >= 0.9"
    }
  ],
  "OutputDataConfig": {
    "S3OutputPath": "s3://amzn-s3-demo-bucket/evals/support-quality/"
  }
}
```

Replace the Region, account ID, hub name, and resource names in the ARNs, and the bucket name, with your own values.

The metric names in the expressions, such as `correctness` and `accuracy`, are the names that the Evaluators declare in `OutputMetrics`. For a built-in Evaluator, you can also use the Evaluator identifier, such as `Builtin.Correctness`.

## Example: public benchmark
<a name="genai-evaluation-criteria-public"></a>

A public benchmark defines its own dataset and scoring, so you add only the bar. You can name only the benchmarks that SageMaker AI provides. It emits the per-sample metric `accuracy`, which is 1 for a correct answer and 0 otherwise. The supported benchmarks are `mmlu_pro` and `gpqa_diamond`.

```json
{
  "DisplayName": "MMLU-Pro reasoning bar",
  "Description": "The model scores at least 70% on MMLU-Pro.",
  "PublicBenchmark": {
    "BenchmarkId": "mmlu_pro"
  },
  "BenchmarkPassConditions": [
    {
      "Name": "accuracy_bar",
      "Language": "CEL",
      "ReturnType": "boolean",
      "Value": "accuracy >= 0.70"
    }
  ],
  "OutputDataConfig": {
    "S3OutputPath": "s3://amzn-s3-demo-bucket/evals/mmlu-pro/"
  }
}
```

Replace the bucket name with your own bucket name.

**Note**  
Currently, you download the dataset of a public benchmark yourself, and provide it as your own dataset. Upload the dataset to Amazon S3, and create a dataset in SageMaker AI to get a dataset ARN. For more information, see [Datasets for public benchmarks](genai-evaluation-dataset.md#genai-evaluation-dataset-public).

A public benchmark needs reference answers, so it runs only on a dataset and not on live traffic.

## Evaluation Criteria document fields
<a name="genai-evaluation-criteria-fields"></a>


| Field | Description | 
| --- | --- | 
| DisplayName, Description | Optional. Up to 255 and 1,024 characters. | 
| CustomBenchmark | Scorers, and the dataset that they score. Name exactly one of CustomBenchmark or PublicBenchmark. | 
| CustomBenchmark.Dataset | The dataset that a job reads: a dataset ARN in DatasetArn, or a dataset file in S3Uri. For more information, see [Define the dataset in the Evaluation Criteria](genai-evaluation-dataset.md#genai-evaluation-dataset-criteria). | 
| CustomBenchmark.Scorers | 1 to 20 Evaluators. Each scorer names an Evaluator (the hub content ARN of an Evaluator, with its version) or a BuiltInEvaluator (such as Builtin.Correctness). You can list a scorer once. | 
| PublicBenchmark.BenchmarkId | mmlu\_pro or gpqa\_diamond. | 
| PerSamplePassConditions | 1 to 20 checks. A sample passes when all of them pass. A check sees only the scorer metrics. | 
| MetricAggregations | 1 to 50 aggregations over the samples. Each has a Name, an AggregationType, and a Direction (higher\_is\_better or lower\_is\_better). The Name becomes a value that BenchmarkPassConditions can use. | 
| BenchmarkPassConditions | 1 to 20 checks over all samples. The Evaluation Criteria pass when all of them pass, and fail when any fails. Without them, the Evaluation Criteria report scores and the sample pass rate, with no verdict. | 
| OutputDataConfig | Optional. Where a job writes the results: S3OutputPath and optionally CloudWatchLogsDestination.LogGroupArn. A job that sets its own OutputDataConfig uses that one instead. A job fails when neither names an S3OutputPath. | 

## Write pass conditions
<a name="genai-evaluation-criteria-conditions"></a>

Each pass condition has a `Name`, `Language` set to `CEL`, `ReturnType` set to `boolean`, and a `Value` expression of up to 4,096 characters. The expression uses metric names as variables. A weighted score needs a comparison operator. Division by zero gives infinity, so guard a ratio whose denominator can be zero. The following examples show common patterns:

```text
toxicity <= 0.01
correctness_mean >= 1.6 && not_wrong_rate >= 0.95
tp + fn > 0.0 && tp / (tp + fn) >= 0.9
```

A per-sample check can use only scorer metrics. A benchmark check can use the aggregation names, and the mean of any per-sample value. For a per-sample check, the mean is the pass rate.

## Choose an aggregation type
<a name="genai-evaluation-criteria-aggregations"></a>


| Type | Use it to | 
| --- | --- | 
| mean, median, min, max, sum, count, stddev | Reduce one per-sample value, set in MetricName. For a boolean value, the mean is the pass rate. | 
| precision, recall, f1, balanced\_accuracy | Score classification over all samples. Set PredictionMetricName to the metric that holds the predicted label. Set Average to macro (default), weighted, or binary. A binary average needs PositiveLabel. | 
| auroc | Rank classes by score. For a binary average, set ScoreMetricName. For macro and weighted averages, set ClassScoreMetrics with one number metric for each class. | 
| custom | Run your own Python aggregator from Amazon S3, set in Aggregator.Reference. | 

Optional `Labels` list the complete set of classes, 2 to 100. A reference label that comes from a scorer metric is set in `ReferenceMetricName`. Without it, the reference answer in the dataset is the reference label.

```json
{
  "Name": "contradiction_recall",
  "AggregationType": "recall",
  "Average": "binary",
  "PositiveLabel": "contradiction",
  "PredictionMetricName": "label",
  "Direction": "higher_is_better",
  "Description": "Share of contradictions the model finds."
}
```

An aggregation name can't match the name of a per-sample check or a scorer metric. It also can't be `criteria_passed` or `model_requests`. It also can't match a name that the run records itself, such as a token-usage name. Public benchmarks don't support classification aggregations.

## Next steps
<a name="genai-evaluation-criteria-next"></a>
+ To run the evaluation, see [Run an evaluation job](genai-evaluation-run.md).