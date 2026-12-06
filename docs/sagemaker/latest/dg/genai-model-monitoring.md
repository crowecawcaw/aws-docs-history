

# Generative AI model monitoring

Monitor the response quality of a generative AI model that you deploy to a SageMaker AI real-time endpoint. On a schedule that you choose, monitoring evaluates a sample of the endpoint's requests and responses against your evaluation criteria. It stores the results in Amazon CloudWatch in your AWS account. Use the results to track how often responses meet your criteria, find the responses that don't, and save those requests and responses as a dataset to test a fix or fine-tune a model.

This capability is separate from Amazon SageMaker Model Monitor, which the other topics in this chapter describe. It has its own API operations, and it evaluates the traces that an endpoint's trace capture records. It doesn't use the data capture, baselines, or monitoring schedules of Model Monitor.

You can enable and manage monitoring by asking the agent in [SageMaker AI optimizer](sagemaker-ai-optimizer.md), or with the SageMaker AI API. In this section, the agent is the SageMaker agent, which is the default agent in the SageMaker AI optimizer chat. For more information about agents, see [Agent chat](sagemaker-ai-optimizer-agent-chat.md). You can review the results in SageMaker AI optimizer, ask the agent about them, or query them with Amazon CloudWatch Logs Insights or CloudWatch Omni. For the pages of SageMaker AI optimizer that show monitoring status and results, see [Model monitoring](sagemaker-ai-optimizer-model-monitoring.md) and [Monitoring](sagemaker-ai-optimizer-project-monitoring.md).

**Topics**
+ [Supported model deployments](#genai-model-monitoring-supported-models)
+ [Supported interfaces](#genai-model-monitoring-interfaces)
+ [How monitoring works](#genai-model-monitoring-how)
+ [Prerequisites](#genai-model-monitoring-prerequisites)
+ [Set up trace delivery](genai-model-monitoring-trace-delivery.md)
+ [Set up permissions for monitoring](genai-model-monitoring-permissions.md)
+ [Enable monitoring](genai-model-monitoring-enable.md)
+ [View monitoring results](genai-model-monitoring-results.md)
+ [Change, pause, or delete monitoring](genai-model-monitoring-manage.md)
+ [Troubleshoot monitoring](genai-model-monitoring-troubleshoot.md)
+ [Protect captured data](genai-model-monitoring-data-protection.md)
+ [Monitoring limitations](genai-model-monitoring-limitations.md)

## Supported model deployments
<a name="genai-model-monitoring-supported-models"></a>

You can monitor a model that is deployed to a SageMaker AI real-time endpoint in the US East (N. Virginia) or US West (Oregon) Region. For more information, see [Availability and pricing](sagemaker-ai-optimizer.md#sagemaker-ai-optimizer-availability). The following table shows which model deployments monitoring supports. For the terms in the table, see [How monitoring works](#genai-model-monitoring-how).


**Model deployment support for monitoring**  

| Model deployment | Supported | Details | 
| --- | --- | --- | 
| SageMaker AI real-time endpoint | Yes | The endpoint must have trace capture enabled. A monitoring configuration evaluates the traffic of the whole endpoint or of one variant. For more information, see [Prerequisites](#genai-model-monitoring-prerequisites). | 
| SageMaker AI real-time endpoint that hosts inference components | Yes | A monitoring configuration evaluates the traffic of all the inference components on the endpoint together. It can't evaluate a single inference component. | 
| SageMaker AI serverless endpoint, asynchronous endpoint, multi-model endpoint, or multi-container endpoint | No | To monitor the model, deploy it to a real-time endpoint that has trace capture enabled. | 
| Model on Amazon Bedrock | API only | The agent doesn't enable monitoring for models on Amazon Bedrock, and the procedures in this section are written for SageMaker AI endpoints. You can create a monitoring configuration for a model on Amazon Bedrock with the SageMaker AI API. To do so, first enable model invocation logging in Amazon Bedrock with a CloudWatch Logs destination. For more information, see [Model deployments and traffic](genai-model-monitoring-limitations.md#genai-model-monitoring-limitations-deployments) and [CreateModelMonitorConfig](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateModelMonitorConfig.html) in the *Amazon SageMaker AI API Reference*. | 
| Model on SageMaker HyperPod | No | Monitoring doesn't evaluate the traffic of models on SageMaker HyperPod. | 

Monitoring evaluates only the text of requests and responses. It's designed for text generation models that use the OpenAI-compatible Chat Completions, Completions, or Responses request formats. Trace capture doesn't record requests that you send with the [InvokeEndpointWithResponseStream](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_runtime_InvokeEndpointWithResponseStream.html) operation, so monitoring doesn't evaluate streaming responses. For more information about what monitoring doesn't support, see [Monitoring limitations](genai-model-monitoring-limitations.md).

## Supported interfaces
<a name="genai-model-monitoring-interfaces"></a>

The following table shows which interfaces support monitoring.


**Interfaces for monitoring**  

| Interface | Supported | What you can do | 
| --- | --- | --- | 
| The agent in SageMaker AI optimizer | Yes | Enable monitoring and check its status and results. Change, pause, resume, or delete a monitoring configuration. Create alarms, save traces as a dataset, and troubleshoot monitoring. The agent shows you each change and waits for your confirmation before it creates or changes anything. | 
| The monitoring pages in SageMaker AI optimizer | Yes | View monitoring status and results, inspect traces, and pause or resume a monitoring configuration. On a project's **Monitoring** page, you can also choose **Edit** to change a configuration, which hands the task to the agent. For more information, see [Model monitoring](sagemaker-ai-optimizer-model-monitoring.md) and [Monitoring](sagemaker-ai-optimizer-project-monitoring.md). | 
| CloudWatch | Yes | Query the results with CloudWatch Logs Insights or CloudWatch Omni, graph the monitoring metrics, and create alarms on them. You can't enable or change monitoring in CloudWatch. | 
| SageMaker AI API, AWS SDKs, and AWS Command Line Interface (AWS CLI) | Yes | Create, view, update, and delete monitoring configurations, and view their runs. In the API, a monitoring configuration is a model monitor configuration, and a run is an execution. For more information, see [CreateModelMonitorConfig](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateModelMonitorConfig.html) in the *Amazon SageMaker AI API Reference*. | 
| SageMaker Python SDK or SageMaker Agent Skills in a coding agent | No | To enable and manage monitoring, use the agent in SageMaker AI optimizer or the SageMaker AI API. | 

The procedures to enable and manage monitoring in this section use the agent in SageMaker AI optimizer.

## How monitoring works
<a name="genai-model-monitoring-how"></a>

The following concepts apply to monitoring:

**Trace**  
A record of one request to your endpoint and its response. Trace capture is the endpoint's tracing setting (`TracingConfig`), which you set in the endpoint configuration. When trace capture is enabled for an endpoint and trace delivery is set up, SageMaker AI writes the endpoint's traces to the Amazon CloudWatch Logs log group `/aws/sagemaker/Endpoints/{{endpoint-name}}/traces` in your account. For more information, see [TracingConfig](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_TracingConfig.html) in the *Amazon SageMaker AI API Reference*.

**Evaluation criteria**  
The quality bar that a response must meet. Evaluation criteria for monitoring have one or more evaluators, which score a response, and one or more pass conditions, which are rules on those scores. Monitoring uses evaluation criteria that are registered in SageMaker AI in the same AWS account and Region as the endpoint. For more information about evaluation criteria, see [Review evaluation results in SageMaker AI optimizer](sagemaker-ai-optimizer-evals.md).

**Evaluator**  
The part of your evaluation criteria that scores a response. An evaluator is one of the following: a built-in evaluator, which is a large language model (LLM) judge that SageMaker AI provides; an LLM judge that uses your own prompt; or a custom evaluator that runs as an AWS Lambda function. An LLM judge calls a judge model in Amazon Bedrock. An evaluator returns one or more scores for a response.

**Pass condition**  
A rule in your evaluation criteria that each response must meet, such as a minimum score from an evaluator. A pass condition is an expression on the scores that the evaluators return for one response.

**Monitoring configuration**  
The settings for monitoring one endpoint: the evaluation criteria, the schedule, the percentage of captured traces to evaluate, an optional maximum number of traces to evaluate in each run, and the AWS Identity and Access Management (IAM) role that SageMaker AI uses for each run. Each monitoring configuration uses one set of evaluation criteria. An endpoint can have more than one monitoring configuration, for example, to evaluate its traffic against different evaluation criteria.

**Run**  
A single execution of a scheduled evaluation. Each run evaluates a sample of the traces captured in one schedule interval that ends 5 minutes before the run starts. For example, with an hourly schedule, a run that starts at 10:00 UTC evaluates the traces captured from 08:55 to 09:55. For each evaluated trace, the run records each evaluator's scores and explanations, and the result of each pass condition. A trace passes when it meets every pass condition that applies to it, and it fails when it doesn't meet at least one pass condition. In any other case, the trace is unevaluable, for example, when an evaluator returns no score that a pass condition uses.

**Pass rate**  
The share of a run's passed and failed traces that passed: passed traces divided by the sum of passed and failed traces. Unevaluable traces aren't included.

## Prerequisites
<a name="genai-model-monitoring-prerequisites"></a>

Before you enable monitoring, make sure that you have the following:
+ A project in SageMaker AI optimizer, to enable monitoring with the agent. For more information, see [Get started with SageMaker AI optimizer](sagemaker-ai-optimizer-get-started.md).
+ Trace delivery set up in the AWS account and Region of the endpoint. If you can, set up trace delivery before you deploy the endpoint.
+ A SageMaker AI real-time endpoint whose status is `InService` and that has trace capture enabled. To check an endpoint, call the [DescribeEndpoint](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_DescribeEndpoint.html) operation. Trace capture is enabled when `EnableTracing` in the `TracingConfig` of the response is `true`. When the agent deploys a model to a new endpoint, it enables trace capture by default. The exception is an endpoint that the agent creates from a deployment recommendation, which doesn't have trace capture enabled. If trace capture isn't enabled, the agent stops before it creates a monitoring configuration. To enable trace capture for a model that is already deployed, do one of the following:
  + If the endpoint doesn't use data capture, create an endpoint configuration that has the same settings as the endpoint's current configuration and that also sets `TracingConfig`, with `EnableTracing` set to `true` and `InitialSamplingPercentage` set to the percentage of requests to trace. Then update the endpoint to the new configuration with the [UpdateEndpoint](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_UpdateEndpoint.html) operation, and set `RetainAllVariantProperties` to `true` in the request so that the endpoint keeps its current instance counts and variant weights. The agent doesn't have a guided workflow for this update. An endpoint can't use data capture and trace capture at the same time, so if the endpoint uses data capture, or if creating the endpoint configuration or the update returns a validation error, deploy the model to a new endpoint instead.
  + Ask the agent to deploy the model to a new endpoint, and then send your application's traffic to the new endpoint.
**Important**  
You pay for both endpoints while both run. After you move your application's traffic, delete the old endpoint to stop its charges. For more information, see [Delete Endpoints and Resources](realtime-endpoints-delete-resources.md).

  Monitoring evaluates only the requests that trace capture records, so the value of `InitialSamplingPercentage` limits the traffic that monitoring can evaluate.
+ Evaluation criteria for monitoring, with at least one evaluator that can score a response without an expected answer. For example, a large language model (LLM) judge that scores a response against a rubric can evaluate live traffic. An evaluator that compares a response with an expected answer can't, because live traffic doesn't include one. The agent doesn't use your project's evaluation criteria for monitoring as they are. When you enable monitoring, the agent helps you choose evaluation criteria for monitoring, or it creates them from your project's evaluation criteria. For more information, see [Evaluation criteria](genai-model-monitoring-limitations.md#genai-model-monitoring-limitations-criteria).
+ An IAM role for monitoring runs, and access for your account to the judge models in Amazon Bedrock that your evaluators use.
+ Permissions to manage monitoring and view the results for the role that you use in SageMaker AI optimizer. To view results on the monitoring pages in SageMaker AI optimizer, you also need a CloudWatch Dataset integration, which forwards the endpoint's trace log group to the CloudWatch Dataset that the pages query.

To set up trace delivery, see [Set up trace delivery](genai-model-monitoring-trace-delivery.md). To set up the role for monitoring runs and the permissions, see [Set up permissions for monitoring](genai-model-monitoring-permissions.md). These tasks change IAM roles and account-wide settings. If you don't have permission to make these changes, ask your administrator to complete them. The agent doesn't set up trace delivery for you, and it doesn't have a guided workflow to create the role for monitoring runs or to grant these permissions. When it deploys a model, or when you ask why monitoring shows no results and the endpoint has no recent traces, it checks CloudWatch Transaction Search, the permissions of the endpoint's execution role, and the CloudWatch Logs resource policy, and reports what it finds. To fix a missing item, use the steps in [Set up trace delivery](genai-model-monitoring-trace-delivery.md).

Traces contain the requests and responses that your endpoint serves. Before you capture production traffic, see [Protect captured data](genai-model-monitoring-data-protection.md).