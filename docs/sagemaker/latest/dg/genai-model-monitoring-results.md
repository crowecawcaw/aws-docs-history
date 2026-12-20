

# View monitoring results

Monitoring writes its results to Amazon CloudWatch in your AWS account. You can review them in SageMaker AI optimizer, ask the agent in SageMaker AI optimizer about them, or query them in CloudWatch. In the example requests on this page, replace {{endpoint-name}} with the name of your endpoint.

To review the results in SageMaker AI optimizer, open the **Model monitoring** page, or the **Monitoring** page of a project. For more information, see [Model monitoring](sagemaker-ai-optimizer-model-monitoring.md) and [Monitoring](sagemaker-ai-optimizer-project-monitoring.md).

To ask the agent about results, name the endpoint and a time range. For example:

```
What did monitoring find for {{endpoint-name}} over the last 24 hours?
```

The agent reports how many traces the most recent run sampled and scored, the pass rate and its lowest and highest values in the time range, and how many traces passed and failed each pass condition. It also reports the lowest-scoring traces, with the evaluator's explanation and the pass conditions that each trace failed.

The scores and explanations come from judge models that read the text of your inference data, so that text can influence them. Use scores to find inference data to review, not as the only basis for a decision to promote, replace, or delete a model or an endpoint. For more information, see [Shared responsibility for judge scores](genai-evaluation-evaluators.md#genai-evaluation-evaluators-judge-trust).

A run doesn't produce a pass rate when no trace passed or failed, for example, when the endpoint received no traffic or every trace was unevaluable. Such a run is neither a passing nor a failing result.

## Query monitoring results in CloudWatch
<a name="genai-model-monitoring-cloudwatch"></a>

Monitoring writes its results to the `sm-eval-results` log stream in the endpoint's trace log group, `/aws/sagemaker/Endpoints/{{endpoint-name}}/traces`. For each evaluated trace, a run writes a record for each score that an evaluator returns, with the evaluator's explanation, and a record for each pass condition, with its result. For each call to a judge model, it also writes a record with the text that the run sent to the model and the model's reply. Each run also writes summary records, which include the run's pass rate and its counts of passed, failed, and unevaluable traces. To list recent results with Amazon CloudWatch Logs Insights, run the following query on the log group:

```
fields @timestamp, @message
| filter @logStream = "sm-eval-results"
| sort @timestamp desc
| limit 20
```

To list the traces that failed a pass condition, run the following query. Replace {{configuration-name}} with the name of your monitoring configuration.

```
fields @timestamp, traceId, `attributes.aws.sagemaker.evaluation.output` as failed_condition
| filter @logStream = "sm-eval-results" and eventName = "gen_ai.evaluation.result"
    and `attributes.aws.sagemaker.model_monitor.config_name` = "{{configuration-name}}"
    and `attributes.aws.sagemaker.evaluation.role` = "PASS_CONDITION"
    and `attributes.gen_ai.evaluation.score.label` = "fail"
| sort @timestamp desc
| limit 100
```

The query returns one row for each pass condition that a trace failed. The records for a trace have the time of the trace's request, or the time of the run if the endpoint received the request more than 23 hours before the run evaluated it. Choose a time range that includes the time when the endpoint received the requests and the time of the run that evaluated them.

For more information, see [Analyzing log data with CloudWatch Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html) in the *Amazon CloudWatch Logs User Guide*.

If you use CloudWatch Omni, you can also query the results there. The monitoring pages in SageMaker AI optimizer require a CloudWatch Dataset integration that forwards the endpoint's trace log group to the CloudWatch Dataset, and CloudWatch Omni queries the CloudWatch Dataset. CloudWatch Omni might not have the results that monitoring wrote before forwarding started. For more information, see [Explore and query your telemetry](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-explore-and-query-your-telemetry.html) in the *Amazon CloudWatch User Guide*.

Monitoring also publishes metrics in the `AWS/SageMaker/OnlineEval` namespace for each run that completes. The namespace includes the following metrics.


**Monitoring metrics**  

| Metric | Description | 
| --- | --- | 
| CriteriaPassRate | The share of a run's passed and failed traces that passed, from 0 to 1. Monitoring doesn't publish this metric for a run in which no trace passed or failed, such as a run with no traffic or a run whose traces are all unevaluable.<br />Units: None<br />Valid statistics: Average, Minimum, Maximum | 
| CriteriaRowsPassed | The number of traces in a run that passed.<br />Units: Count<br />Valid statistics: Sum | 
| CriteriaRowsFailed | The number of traces in a run that failed.<br />Units: Count<br />Valid statistics: Sum | 
| CriteriaRowsUnevaluable | The number of traces in a run that are unevaluable.<br />Units: Count<br />Valid statistics: Sum | 
| TracesSampled | The number of traces that a run selected for evaluation.<br />Units: Count<br />Valid statistics: Sum | 
| TracesScored | The number of sampled traces in a run for which at least one evaluator returned a score. Monitoring publishes this metric for each run that completes, including runs that score no traces.<br />Units: Count<br />Valid statistics: Sum | 

Monitoring publishes each metric for the `aws.sagemaker.endpoint.name` dimension, for `aws.sagemaker.endpoint.name` with `aws.sagemaker.model_monitor.config_name`, and for each of these with `gen_ai.evaluation.name` added. It also publishes `CriteriaPassRate`, `CriteriaRowsPassed`, `CriteriaRowsFailed`, and `CriteriaRowsUnevaluable` for each model that the evaluated traces name, in dimension sets that include `gen_ai.request.model`. For a monitoring configuration that evaluates one variant, monitoring also publishes each metric with the `aws.sagemaker.variant.name` dimension added. The metrics use the following dimensions.


**Dimensions for monitoring metrics**  

| Dimension | Description | 
| --- | --- | 
| aws.sagemaker.endpoint.name | The name of the monitored endpoint. | 
| aws.sagemaker.model\_monitor.config\_name | The name of the monitoring configuration. | 
| gen\_ai.evaluation.name | The name of the evaluation criteria that the monitoring configuration uses. It isn't the name of an evaluator or of a pass condition. | 
| gen\_ai.request.model | The model name that the evaluated traces record for their requests. | 
| aws.sagemaker.variant.name | The name of the variant that the monitoring configuration evaluates. | 

## Create alarms
<a name="genai-model-monitoring-alarms"></a>

Monitoring doesn't create alarms for you. To be notified when quality drops, ask the agent to create CloudWatch alarms for a monitored endpoint. For example:

```
Create an alarm that notifies me when the pass rate for {{endpoint-name}} drops below 80 percent.
```

The agent can create alarms on the pass rate, on runs that stop scoring traffic, and on the endpoint's latency, errors, and utilization. For pass-rate and scoring alarms, the agent reads the metric names and dimensions from results that monitoring has published. Create an alarm on runs that stop scoring traffic after at least one run completes, and create a pass-rate alarm after a run has produced a pass rate. The agent shows the alarm settings and waits for your confirmation before it creates anything.

To receive notifications, you need an Amazon Simple Notification Service (Amazon SNS) topic in the same AWS account and Region, with a confirmed subscription, such as an email subscription. If the topic is encrypted, it must use a customer managed AWS Key Management Service (AWS KMS) key whose key policy lets CloudWatch use the key. The agent doesn't create AWS KMS keys or change topic or key policies. For more information, see [Notifying users on alarm changes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Notify_Users_Alarm_Changes.html) in the *Amazon CloudWatch User Guide* and [Managing Amazon SNS encryption keys and costs](https://docs.aws.amazon.com/sns/latest/dg/sns-key-management.html#compatibility-with-aws-services) in the *Amazon Simple Notification Service Developer Guide*.

If you create alarms yourself, an alarm on `CriteriaPassRate` gets no data for runs in which no trace passed or failed. `CriteriaPassRate` is a value from 0 to 1, so a threshold of 80 percent is `0.8`. To detect runs that stop scoring traffic, also create an alarm on `TracesScored` for the `aws.sagemaker.endpoint.name` and `aws.sagemaker.model_monitor.config_name` dimensions. Use the `Sum` statistic, a period equal to the interval of your monitoring schedule, a threshold of `0` with the `LessThanOrEqualToThreshold` comparison, and 2 out of 2 datapoints to alarm, and treat missing data as breaching. CloudWatch limits an alarm's period multiplied by its number of evaluation periods to 7 days, so for a schedule interval longer than 3.5 days, use 1 out of 1 datapoints to alarm. An alarm's period can't be longer than 7 days, so you can't create this alarm for a schedule interval longer than 7 days. This alarm also goes into the `ALARM` state when the endpoint receives no traffic or when monitoring is paused. For more information, see [Create a CloudWatch alarm based on a static threshold](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ConsoleAlarms.html) in the *Amazon CloudWatch User Guide*. For more information about endpoint latency and error metrics, see [SageMaker AI endpoint invocation metrics](monitoring-cloudwatch.md#cloudwatch-metrics-endpoint-invocation).

## Save failed traces as a dataset
<a name="genai-model-monitoring-datasets"></a>

To test a fix or fine-tune a model with the traces that failed, ask the agent to save traces as a dataset in your project. For example:

```
Save the traces that failed on {{endpoint-name}} in the last 24 hours as a dataset.
```

The dataset stores each trace as it was recorded: the request, the model's response, the evaluators' scores, and the result of each pass condition. The responses include the ones that failed your criteria, so review or replace them before you use the dataset for training. After the agent saves the dataset, the agent can convert the dataset to a training or evaluation format.

Before it saves anything, the agent shows the dataset name, the traces that it includes, and where it stores the data, and then waits for your confirmation. It stores the dataset in your default Amazon S3 bucket for SageMaker AI, keeps a copy in your project's files, and registers the dataset in your project.

To start from the traces that you're looking at in SageMaker AI optimizer, select them on a model's **Traces** tab on your project's **Monitoring** page, and then choose **Analyze** or **Add to training dataset**. For more information, see [Hand a task to the agent](sagemaker-ai-optimizer-project-monitoring.md#sagemaker-ai-optimizer-project-monitoring-agent).

## Next steps
<a name="genai-model-monitoring-next"></a>

For more information about improving a model with the traces that failed, see [Track experiments in SageMaker AI optimizer](sagemaker-ai-optimizer-experiments.md). For more information about the datasets in your project, see [Datasets](sagemaker-ai-optimizer-datasets.md).