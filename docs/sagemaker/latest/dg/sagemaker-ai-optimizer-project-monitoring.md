

# Monitoring

The **Monitoring** page of a project shows the monitoring status and results of each model that is deployed to an endpoint in the project. Monitoring evaluates a sample of an endpoint's requests and responses against your evaluation criteria, on a schedule that you choose. This topic describes the page. For more information about how monitoring works, which model deployments it supports, and how to set it up, see [Generative AI model monitoring](genai-model-monitoring.md).

## What you can do
<a name="sagemaker-ai-optimizer-project-monitoring-tasks"></a>

On the **Monitoring** page, you can do the following:
+ **See which models are monitored** – See whether monitoring is enabled for each model in the project.
+ **Compare quality** – See how each model's traces scored against your evaluation criteria in the time range that you choose.
+ **Review issues** – See the issues with the project's models that need your attention.
+ **Inspect results** – Open a model to see its pass rate, the traces that failed, and the request, response, and scores of each trace.
+ **Pause or resume monitoring** – Pause a monitoring configuration, or resume one that is paused.
+ **Hand a task to the agent** – Send a request to the agent in the project's chat to enable monitoring, change a monitoring configuration, analyze traces, or add traces to a training dataset.

To open the page, open a project, and then choose **Monitoring** in the project navigation. For more information about projects, see [Projects](sagemaker-ai-optimizer-projects.md).

## View the models in a project
<a name="sagemaker-ai-optimizer-project-monitoring-models"></a>

The **Models** table has a row for each model that is deployed to an endpoint in the project. The info icon next to a model name shows the model's endpoint and variant. The table also lists the models on Amazon Bedrock that are associated with the project and that have monitoring results in the time range. To show only the models on SageMaker AI endpoints or only the models on Amazon Bedrock, choose a value for **Source**.

To set the time range of the results, choose a range. The default is the last 3 days. Times are in UTC. The following table lists the columns of the **Models** table and what each column shows.


**Columns of the Models table**  

| Column | What it shows | 
| --- | --- | 
| **Model name** | The model. To see the model's results in more detail, choose the name. | 
| **Deployment status** | The status of the model's endpoint, such as `InService`. | 
| **Monitoring status** | Whether monitoring is enabled for the endpoint. For the values, see the list that follows this table. | 
| **Criteria met** | The number of sets of evaluation criteria that the model met, out of the sets that have results in the time range. Each monitoring configuration of the endpoint uses one set of evaluation criteria. A model meets a set when none of its traces failed it in the time range. When a model didn't meet a set, choose the value to see which one. | 
| **Low-scoring traces** | The number of traces that failed in the time range. | 
| **Latency (P90)**, **Avg input tokens**, and **Avg output tokens** | The 90th percentile of the latency, and the average numbers of input and output tokens, of the requests that monitoring evaluated. | 
| **Last updated** | The time of the most recent result in the time range. | 

**Monitoring status** has the following values. For a model whose endpoint isn't `InService`, the column shows no value.
+ **Enabled** – A monitoring configuration whose status is **Active** evaluates the endpoint's traffic. The value shows only whether monitoring is enabled. It doesn't indicate quality.
+ **Disabled** – The endpoint has no monitoring configuration whose status is **Active**. To see the reason, choose the value. **Not configured** means that the endpoint has no monitoring configuration. **Not turned on** means that none of its configurations has the status **Active**.
+ **Unknown** – The page couldn't read the endpoint's monitoring configurations. If the value stays **Unknown** after you reload the page, check that your domain role has the `sagemaker:ListModelMonitorConfigs` permission. For more information about your domain role and its permissions, see [Set up permissions for monitoring](genai-model-monitoring-permissions.md).

The **Model quality over time** chart shows the low-scoring traces of each model over the time range. For an endpoint with many results, the table and the chart use the most recent 5,000 result records in the time range, and the table's description says so.

The **Updates** panel lists issues with the models in the project. To see them, expand the panel. Examples are an endpoint that failed to deploy, a model whose traces failed your evaluation criteria, a model that has no active monitoring configuration, and a monitoring run that failed. To send an issue to the agent, choose **Ask the agent** for the issue.

The **Shadow tests** tab of the page lists the shadow tests on the project's endpoints.

## View a model's results
<a name="sagemaker-ai-optimizer-project-monitoring-results"></a>

To see a model's results in more detail, choose the model name in the **Models** table. The results are on the following tabs:
+ **Eval Criteria** – Lists the sets of evaluation criteria that monitoring evaluates the model's traces against. For each set, the table shows the status of the latest run, the number of failing traces, and the pass rate. The **Pass rate over time** chart shows how the pass rate changed in the time range. To see the traces that failed, select one or more rows, and then choose **View failing traces**.
+ **Traces** – Lists the traces that monitoring evaluated. **Eval verdict** shows whether a trace passed, failed, or wasn't evaluated. To inspect a trace, choose its ID. The details show the request (**Input**), the response (**Output**), the **Metadata**, the result for each set of evaluation criteria with the pass conditions that the trace failed, and the evaluators' scores and explanations.
+ **Configuration** – Lists the monitoring configurations of the model's endpoint, with the evaluation criteria, sampling rate, schedule, and status of each configuration. To see the evaluators and pass conditions of a configuration's evaluation criteria, choose the name of the evaluation criteria.

For more information about how monitoring decides whether a trace passes and how it calculates the pass rate, see [How monitoring works](genai-model-monitoring.md#genai-model-monitoring-how). For the results that the page doesn't show, such as each run's summary and the monitoring metrics, see [View monitoring results](genai-model-monitoring-results.md).

## Pause or resume monitoring
<a name="sagemaker-ai-optimizer-project-monitoring-pause"></a>

You can pause or resume a monitoring configuration on a model's **Configuration** tab, without the agent.

**To pause or resume monitoring on the Monitoring page**

1. Open the project, and then choose **Monitoring** in the project navigation.

1. In the **Models** table, choose the name of the endpoint's model.

1. Choose the **Configuration** tab, and then select a configuration.

1. To pause the configuration, choose **Turn off**. To resume it, choose **Turn on**. **Turn off** is available when the configuration's status is **Active**, and **Turn on** is available when its status is **Inactive**. The page applies the change immediately and doesn't ask for confirmation.

**Expected result:** The configuration's status changes to **Inactive** after you pause it, and to **Active** after you resume it.

The page doesn't check the Amazon CloudWatch alarms that use the configuration's metrics. If you pause a configuration on the page, update its alarms yourself. For more information about what pausing and resuming do, see [Change, pause, or delete monitoring](genai-model-monitoring-manage.md).

## Hand a task to the agent
<a name="sagemaker-ai-optimizer-project-monitoring-agent"></a>

The following controls send a request to the agent in the project's chat. If the agent is working on a request, wait for it to finish before you use them.
+ **Enable monitoring** – Choose the **Disabled** status of a model, and then choose **Ask the agent**. For more information, see [Enable monitoring](genai-model-monitoring-enable.md).
+ **Change a monitoring configuration** – On a model's **Configuration** tab, select a configuration, and then choose **Edit**. For more information, see [Change, pause, or delete monitoring](genai-model-monitoring-manage.md).
+ **Analyze traces** – On a model's **Traces** tab, select up to 20 traces whose **Eval verdict** is **Failed**, and then choose **Analyze**. The agent reports each trace's scores, the result of each pass condition, and the evaluators' explanations, and suggests next steps.
+ **Add traces to a training dataset** – On a model's **Traces** tab, select up to 20 traces, and then choose **Add to training dataset**. For more information about the dataset that the agent saves, see [Save failed traces as a dataset](genai-model-monitoring-results.md#genai-model-monitoring-datasets).

You can't change the schedule or sampling of a monitoring configuration, delete a monitoring configuration, or create alarms on the page. To do these tasks, ask the agent.

## Prerequisites
<a name="sagemaker-ai-optimizer-project-monitoring-prerequisites"></a>

Before the page can show a model's results, you need the following:
+ An endpoint that is associated with your project. If your endpoint isn't listed, see [Troubleshoot monitoring](genai-model-monitoring-troubleshoot.md).
+ Permissions for your domain role to view monitoring results, and a CloudWatch Dataset integration that forwards your endpoints' trace log groups to the CloudWatch Dataset that the page queries. The page might not show the results that monitoring wrote before the integration started to forward an endpoint's trace log group. For more information about your domain role and these permissions, see [Set up permissions for monitoring](genai-model-monitoring-permissions.md).
+ Monitoring enabled for the endpoint, and a run that has evaluated the endpoint's traffic. For what you need before you enable monitoring, see [Prerequisites](genai-model-monitoring.md#genai-model-monitoring-prerequisites) in [Generative AI model monitoring](genai-model-monitoring.md).

The traces that the page shows contain the requests and responses that your endpoint serves. To restrict access to them or to mask sensitive data, see [Protect captured data](genai-model-monitoring-data-protection.md). For the limitations of monitoring, see [Monitoring limitations](genai-model-monitoring-limitations.md).