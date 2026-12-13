

# Monitoring limitations

The following limitations apply to monitoring.

Monitoring is available in the US East (N. Virginia) and US West (Oregon) Regions. For more information, see [Availability and pricing](sagemaker-ai-optimizer.md#sagemaker-ai-optimizer-availability).

## Model deployments and traffic
<a name="genai-model-monitoring-limitations-deployments"></a>
+ Of the SageMaker AI endpoint types, monitoring supports only real-time endpoints that have trace capture enabled, including endpoints that host inference components. Trace capture isn't available for serverless endpoints or multi-model endpoints, so monitoring doesn't support them. Monitoring also doesn't support asynchronous endpoints or multi-container endpoints.
+ Monitoring doesn't support models on SageMaker HyperPod. The agent in SageMaker AI optimizer doesn't enable monitoring for models on Amazon Bedrock. You can create a monitoring configuration for a model on Amazon Bedrock only with the SageMaker AI API. To do so, enable model invocation logging in Amazon Bedrock with an Amazon CloudWatch Logs destination in the AWS account and Region where you create the monitoring configuration, and make sure that the user or role that calls the API has the `bedrock:GetModelInvocationLoggingConfiguration` permission.
+ For a model on Amazon Bedrock, the request metadata key `sagemaker:online-evaluation:judge` is reserved for the judge model calls that monitoring runs make. Monitoring skips every invocation that carries this key, so that it doesn't evaluate its own calls. Don't set this key on your own invocations, because monitoring doesn't evaluate them.

  A custom evaluator that runs as an AWS Lambda function doesn't set this key. If your function calls the model that you monitor, later runs can evaluate those calls when a run samples them and they match the `ModelId` and `RequestMetadata` of the monitoring configuration. To prevent this, set `RequestMetadata` to an entry that only your application's calls carry.
+ A monitoring configuration evaluates the traffic of the whole endpoint or of one variant, not of a single inference component. On an endpoint that hosts several inference components, a configuration evaluates the traffic of all of them against the same evaluation criteria.
+ If an endpoint has a shadow variant, create a separate monitoring configuration for each variant that you want to monitor.
+ An endpoint can't use data capture and trace capture at the same time.
+ The agent enables trace capture by default when it deploys a model to a new endpoint, except for an endpoint that it creates from a deployment recommendation. The agent doesn't have a guided workflow to enable trace capture for an existing endpoint, except when it starts a shadow test on that endpoint.
+ Monitoring evaluates only the requests that trace capture records. If the endpoint's tracing configuration records fewer than 100 percent of requests, each run takes its sample from that share.
+ Monitoring evaluates only the text of requests and responses. It's designed for text generation models that use the OpenAI-compatible Chat Completions, Completions, or Responses request formats. For a request with more than one message, built-in evaluators and large language model (LLM) judges that use your own prompt receive the last user message and the response. They don't receive the system prompt or earlier messages. A custom evaluator that runs as an AWS Lambda function receives the complete trace record, which includes every message.
+ Trace capture doesn't record requests that you send with the [InvokeEndpointWithResponseStream](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_runtime_InvokeEndpointWithResponseStream.html) operation, so monitoring doesn't evaluate streaming responses.
+ Trace capture doesn't record requests whose content type is an image, audio, or video type, or `application/octet-stream`.
+ Trace capture records at most 512 KB of the text of each message in a request and in a response. For a longer message, monitoring evaluates only the recorded part, even when the endpoint delivers large payloads to Amazon S3.
+ Monitoring evaluates only traces that include both the request and the response.

## Evaluation criteria
<a name="genai-model-monitoring-limitations-criteria"></a>
+ Each monitoring configuration uses one set of evaluation criteria. Evaluation criteria for monitoring can have up to 20 evaluators and up to 20 pass conditions. Of the evaluators, up to 5 can be LLM judges that use your own prompt or custom evaluators. The evaluation criteria that the agent creates for monitoring have one evaluator.
+ Monitoring decides the pass conditions for each response on its own. It can't run evaluation criteria that aggregate scores, such as an average score, that have pass conditions on the results of a whole evaluation run, or that use a public benchmark. The agent doesn't use such evaluation criteria for monitoring, and it doesn't use the evaluation criteria of your SageMaker AI optimizer project as they are. It offers to create evaluation criteria for monitoring from them instead.
+ When you create or update a monitoring configuration through the SageMaker AI API, SageMaker AI rejects evaluation criteria that use a public benchmark. It doesn't check whether monitoring can run other evaluation criteria. If monitoring can't run them, for example, because they aggregate scores or exceed the limits in this section, the configuration's status is `Active`, but each of its runs fails.
+ Evaluation criteria that have no pass condition produce scores, but no passed or failed traces and no pass rate. The agent doesn't use them for monitoring.
+ The evaluation criteria must be registered in the same AWS account and Region as the endpoint, and must have the status `Available`.
+ Live traffic doesn't include an expected answer. Built-in evaluators score a response without one. An LLM judge that uses your own prompt, or a custom evaluator whose definition lists its scores, runs on live traffic only if the definition says that the evaluator, or at least one of its scores, doesn't require an expected answer (`RequiresGroundTruth` is `false`). Monitoring never decides a pass condition that uses a score that requires an expected answer. If none of the evaluators can run, or if every pass condition uses such a score, each run fails.
+ A custom evaluator receives each trace as the endpoint recorded it, not as a row of an evaluation dataset. A function that reads only dataset rows fails or returns incorrect scores. Before the agent uses a custom evaluator for monitoring, it checks whether the function's source code in your project's files reads the trace record, and it tells you if it can't confirm that.
+ Monitoring scores the content of requests and responses with your evaluators. To track latency or errors, create alarms on the endpoint's metrics.
+ You can't choose the judge model for a built-in evaluator. SageMaker AI calls it through a US cross-Region inference profile, so Amazon Bedrock can process request and response text in a US Region other than the endpoint's Region. An LLM judge that uses your own prompt calls the judge model that its evaluator names, which must be a foundation model or an inference profile in Amazon Bedrock. For more information, see [Protect captured data](genai-model-monitoring-data-protection.md).

## Schedules, sampling, and runs
<a name="genai-model-monitoring-limitations-runs"></a>
+ Runs occur only on the schedule. You can't start a run on demand or evaluate a past interval again.
+ Runs must be at least 5 minutes apart.
+ Cron expressions use UTC and can't use the `L`, `W`, or `#` wildcards.
+ Each run evaluates a sample of the traces captured in one schedule interval that ends 5 minutes before the run starts. Monitoring doesn't evaluate older traces. With a low percentage and little traffic, a run might evaluate no traces.
+ When a schedule uses a rate expression, the first run starts when you create the monitoring configuration and evaluates the traces captured in the interval that ends 5 minutes before the run starts. When a schedule uses a cron expression, the first run starts at the next scheduled time.
+ While a configuration is paused, no runs occur. After you resume it, the first run evaluates only the traces captured in the schedule interval that ends 5 minutes before that run starts. Traces captured between the last run before the pause and the start of that interval aren't evaluated.
+ After a configuration has a maximum number of traces to evaluate in each run, you can change the maximum, but you can't remove it. To evaluate traces without a maximum, create a new configuration.
+ When a run fails, its results and metrics can be missing or incomplete.
+ A configuration's status stays `Active` when its runs fail.

## Monitoring configurations
<a name="genai-model-monitoring-limitations-configurations"></a>
+ You can have up to 100 monitoring configurations in your AWS account in each AWS Region. Paused configurations count toward this quota.
+ You can't change a configuration's name, endpoint, or variant. To monitor another endpoint or variant, create a new configuration.
+ A configuration name can have up to 128 characters. It must start with a letter and can contain letters, numbers, hyphens (-), and underscores (\_). Names must be unique in your AWS account and Region.
+ Endpoint names are case sensitive. A configuration must name the endpoint exactly as it was created.
+ The endpoint, the evaluation criteria, and the role for monitoring runs must be in the same AWS account. Monitoring doesn't support cross-account or cross-Region configurations.
+ When you create a configuration, SageMaker AI doesn't check that the role for monitoring runs exists or that SageMaker AI can assume it. If SageMaker AI can't assume the role, the configuration's runs fail.
+ Deleting an endpoint doesn't pause or delete its monitoring configurations. Their runs continue on schedule and find no traces until you pause or delete the configurations.
+ To resume a paused configuration, its endpoint must be `InService` and have trace capture enabled.
+ You can change a configuration when its status is `Active` or `Inactive`. If a change doesn't finish and the status stays `Updating`, make the change again.

## Results
<a name="genai-model-monitoring-limitations-results"></a>
+ Monitoring writes results only to CloudWatch Logs and publishes metrics in CloudWatch. By default, the results go to the endpoint's trace log group. The agent doesn't use evaluation criteria that name another log group for their results. To export or delete results, use CloudWatch Logs.
+ Monitoring doesn't mask or redact the content of traces or results. To mask sensitive data, use a CloudWatch Logs data protection policy. For more information, see [Protect captured data](genai-model-monitoring-data-protection.md).

## Interfaces and features
<a name="genai-model-monitoring-limitations-interfaces"></a>
+ Monitoring doesn't detect data drift.
+ Monitoring doesn't create CloudWatch alarms, and it doesn't notify you when quality drops. To be notified when quality drops, create CloudWatch alarms. For more information, see [Create alarms](genai-model-monitoring-results.md#genai-model-monitoring-alarms).
+ The agent doesn't set up trace delivery, and it doesn't have a guided workflow to create the role for monitoring runs or to grant permissions. You or your administrator complete this setup. For more information, see [Prerequisites](genai-model-monitoring.md#genai-model-monitoring-prerequisites).
+ The monitoring pages in SageMaker AI optimizer have their own limitations. For more information, see [Model monitoring](sagemaker-ai-optimizer-model-monitoring.md) and [Monitoring](sagemaker-ai-optimizer-project-monitoring.md).
+ The agent doesn't create AWS Key Management Service (AWS KMS) keys or change the policies of Amazon Simple Notification Service (Amazon SNS) topics or AWS KMS keys.
+ The SageMaker Python SDK and SageMaker Agent Skills in a coding agent don't support monitoring.