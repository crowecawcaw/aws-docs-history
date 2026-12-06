

# Enable monitoring

Before you enable monitoring, complete the prerequisites. For more information, see [Prerequisites](genai-model-monitoring.md#genai-model-monitoring-prerequisites).

To enable monitoring for an endpoint, ask the agent in SageMaker AI optimizer. The agent proposes a monitoring configuration and creates it only after you confirm it. After the agent deploys a model to a new endpoint with trace capture enabled, it also offers to enable monitoring for that endpoint. To create a monitoring configuration without the agent, call the [CreateModelMonitorConfig](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateModelMonitorConfig.html) API operation.

In the example requests on this page, replace {{endpoint-name}} with the name of your endpoint.

**Important**  
You pay standard rates for the AWS resources that monitoring uses.

The charges appear under the following services:
+ Amazon CloudWatch for log data, including the AWS X-Ray spans that Transaction Search stores, and for Logs Insights queries, metrics, alarms, and the queries that the monitoring pages in SageMaker AI optimizer run
+ Amazon Bedrock for the judge models that your evaluators use
+ AWS Lambda for custom evaluators
+ Amazon Simple Notification Service (Amazon SNS) and AWS Key Management Service (AWS KMS) for alarm notifications
+ Amazon S3 for datasets that you save and for judge prompts
+ SageMaker AI for your endpoint

The exception is Anthropic Claude Haiku 4.5, the judge model that built-in evaluators use. It's billed through AWS Marketplace, and its charges appear on your bill under the model provider, not under Amazon Bedrock. Charges for another third-party judge model that one of your evaluators names can appear the same way.

A run scores each trace that it evaluates with every evaluator in your evaluation criteria that can run on live traffic, so the charges for judge models and custom evaluators grow with the number of evaluators.

For more information about pricing, see [Availability and pricing](sagemaker-ai-optimizer.md#sagemaker-ai-optimizer-availability) and the pricing pages for [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/pricing/), [Amazon Bedrock](https://aws.amazon.com/bedrock/pricing/), [AWS Lambda](https://aws.amazon.com/lambda/pricing/), [Amazon SNS](https://aws.amazon.com/sns/pricing/), [AWS KMS](https://aws.amazon.com/kms/pricing/), [Amazon S3](https://aws.amazon.com/s3/pricing/), and [SageMaker AI](https://aws.amazon.com/sagemaker/ai/pricing/).

**To enable monitoring for an endpoint**

1. To start, open SageMaker AI optimizer. For more information, see [Get started with SageMaker AI optimizer](sagemaker-ai-optimizer-get-started.md).

1. Open the project in which you want to monitor the endpoint.

1. To request monitoring, do one of the following:
   + In the chat, ask the agent and name the endpoint. For example:

     ```
     Turn on quality monitoring for my endpoint {{endpoint-name}}.
     ```
   + If the endpoint is already in your project, on the project's **Monitoring** page, choose the **Disabled** status of the endpoint's model, and then choose **Ask the agent**. For more information about the page, see [Monitoring](sagemaker-ai-optimizer-project-monitoring.md).

1. When the agent asks, name the evaluation criteria for monitoring, and enter the Amazon Resource Name (ARN) of the role for monitoring runs. For more information about the role, see [Set up a role for monitoring runs](genai-model-monitoring-permissions.md#genai-model-monitoring-role). If you don't name criteria, the agent lists the registered evaluation criteria that it can use for monitoring. Choose one of them, or ask the agent to create evaluation criteria for monitoring.

   The agent doesn't use your project's evaluation criteria for monitoring as they are. They can have conditions on the results of a whole evaluation run, such as a minimum average score, and monitoring decides each response on its own. Instead, the agent offers to create evaluation criteria for monitoring from them, under a separate name. It keeps one evaluator that can score a response without an expected answer, and that evaluator's pass conditions. If no evaluator qualifies, the agent recommends a built-in evaluator and asks you for the pass condition. The agent shows you the evaluator and the pass conditions, and it registers the new evaluation criteria only after you confirm them. Your project's evaluation criteria don't change. Because monitoring evaluates live traffic without expected answers, its pass rate can differ from the results of your model evaluations.

1. To check the proposed configuration, review the agent's summary. The summary shows each setting, whether the agent adds the endpoint to your project, the cost, and how to undo the change. If the agent's checks of the evaluation criteria find a problem, such as a pass condition that needs an expected answer, the summary also describes the problem and recommends evaluation criteria without it. To change a value, tell the agent. For the values that you can choose, see the table that follows this procedure.

1. To create the configuration, confirm the summary. The agent creates it with the [CreateModelMonitorConfig](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateModelMonitorConfig.html) API operation.

**Expected result:** The agent creates the monitoring configuration, adds the endpoint to your project if it isn't there already, and reports the configuration's status. The status `Active` means that runs are scheduled. Results appear after a run evaluates traffic that the endpoint received. A run evaluates only the traces that were captured at least 5 minutes before the run starts. With the recommended schedule, runs start at the top of each hour, so the results for a request can take up to 65 minutes to appear, plus the time that the run takes. If the agent can't add the endpoint to your project, monitoring still runs, but the endpoint doesn't appear on your project's **Monitoring** page. For more information, see [Troubleshoot monitoring](genai-model-monitoring-troubleshoot.md).

The following table shows the values that the agent recommends and the values that you can choose.


**Monitoring configuration settings**  

| Setting | Agent recommendation | Values that you can choose | 
| --- | --- | --- | 
| Schedule | Every hour, on the hour | A fixed interval (a rate expression) of 5 minutes or more, or a cron expression, in UTC, whose runs are at least 5 minutes apart | 
| Percentage of captured traces to evaluate in each run | 10 percent | From 0.01 to 100 percent | 
| Maximum number of traces to evaluate in each run | 50 | From 1 to 5,000, or no maximum | 

With a low percentage, a run that sees only a few traces might evaluate none of them. To test monitoring with a few requests, ask the agent to evaluate 100 percent of the captured traces, and lower the percentage afterward.

For an endpoint that has a shadow variant, the agent recommends a separate monitoring configuration for each variant. For those configurations, it recommends 100 percent of the captured traces and no maximum, so that the configurations evaluate the same requests.

## Next steps
<a name="genai-model-monitoring-enable-next"></a>

After a run finishes, review the results. For more information, see [View monitoring results](genai-model-monitoring-results.md). To be notified when quality drops, create alarms. For more information, see [Create alarms](genai-model-monitoring-results.md#genai-model-monitoring-alarms).