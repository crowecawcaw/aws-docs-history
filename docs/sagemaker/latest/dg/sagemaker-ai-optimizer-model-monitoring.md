

# Model monitoring

The **Model monitoring** page in SageMaker AI optimizer shows the monitoring status and results of your deployed models in one place, so that you can check on them without opening each project. Monitoring evaluates a sample of an endpoint's requests and responses against your evaluation criteria, on a schedule that you choose. This topic describes the page. For more information about how monitoring works, which model deployments it supports, and how to set it up, see [Generative AI model monitoring](genai-model-monitoring.md). For the page that shows the models of one project, see [Monitoring](sagemaker-ai-optimizer-project-monitoring.md).

## What you can do
<a name="sagemaker-ai-optimizer-model-monitoring-tasks"></a>

On the **Model monitoring** page, you can do the following:
+ **See which models are monitored** – See every model that is deployed to a SageMaker AI endpoint in your account in the current AWS Region, whether monitoring is enabled for it, and which projects it's in.
+ **Compare quality** – See how each model's traces scored against your evaluation criteria in the time range that you choose.
+ **Review issues** – See the issues with your models that need your attention.
+ **Inspect results** – Open a model to see its pass rate, the traces that failed, and the request, response, and scores of each trace.
+ **Pause or resume monitoring** – Pause a monitoring configuration, or resume one that is paused.
+ **Get help from the agent** – Choose a project in which the agent helps you with a model, for example, to enable monitoring for it.

To open the page, choose **Model monitoring** in the navigation pane.

## View your models
<a name="sagemaker-ai-optimizer-model-monitoring-models"></a>

The **Models** table has a row for each model that is deployed to a SageMaker AI endpoint in your account in the current Region. It lists an endpoint's models whether or not the endpoint is in a project, and whether or not monitoring is enabled for it. The table also lists each model on Amazon Bedrock that has monitoring results in the time range. To show only the models on SageMaker AI endpoints or only the models on Amazon Bedrock, choose a value for **Source**.

The table has the same columns as the **Models** table on the **Monitoring** page of a project, and a **Project** column. The **Project** column lists the projects that a model's endpoint is in. To open the model on a project's **Monitoring** page, choose the project name. For the other columns, the values of **Monitoring status**, the time range, and the limit on the result records that the table and the chart use, see [View the models in a project](sagemaker-ai-optimizer-project-monitoring.md#sagemaker-ai-optimizer-project-monitoring-models).

If the **Project** column shows **Unavailable**, the page couldn't read your projects, and the **Disabled** status of a model doesn't offer **Ask the agent**. Check that your domain role has the `sagemaker:ListContexts`, `sagemaker:ListArtifacts`, and `sagemaker:QueryLineage` permissions. For more information about your domain role and its permissions, see [Set up permissions for monitoring](genai-model-monitoring-permissions.md).

The **Updates** panel lists issues with your models in the Region. To see them, expand the panel. Examples are an endpoint that failed to deploy, a model whose traces failed your evaluation criteria, a model that has no active monitoring configuration, and a monitoring run that failed.

The **Shadow tests** tab of the page lists the shadow tests on your endpoints.

## View a model's results
<a name="sagemaker-ai-optimizer-model-monitoring-results"></a>

To see a model's results in more detail, choose the model name in the **Models** table. The results are on the same **Eval Criteria**, **Traces**, and **Configuration** tabs as on a project's **Monitoring** page. For more information, see [View a model's results](sagemaker-ai-optimizer-project-monitoring.md#sagemaker-ai-optimizer-project-monitoring-results).

On the **Configuration** tab, you can pause or resume a monitoring configuration. The steps are the same as in a project, from the step in which you choose the model in the **Models** table. For more information, see [Pause or resume monitoring](sagemaker-ai-optimizer-project-monitoring.md#sagemaker-ai-optimizer-project-monitoring-pause).

The **Model monitoring** page has no agent chat, so you can't send traces to the agent or change a monitoring configuration with the agent from this page. To do these tasks, open the model on the **Monitoring** page of its project.

## Get help from the agent
<a name="sagemaker-ai-optimizer-model-monitoring-agent"></a>

The agent works in a project. When you choose **Ask the agent** for a model on the **Model monitoring** page, for example, for a model whose **Monitoring status** is **Disabled**, you first choose a project: one that you already have, or a new project. The **Create project** action for an issue in the **Updates** panel works in the same way. For a monitoring run that failed, **Ask the agent** in the **Updates** panel can open the run's project directly.
+ If you choose a project that you already have, SageMaker AI optimizer adds the endpoint to the project if it isn't there already. It then opens the project's **Monitoring** page and sends your request to the agent in the project's chat.
+ If you choose a new project, SageMaker AI optimizer starts a new project conversation. The request asks the agent to create the project, to add the endpoint to it, and then to help with the model.

For more information about what the agent does when you ask it to enable monitoring, see [Enable monitoring](genai-model-monitoring-enable.md).

## Prerequisites
<a name="sagemaker-ai-optimizer-model-monitoring-prerequisites"></a>

Before the page can show a model's results, you need the following:
+ Permissions for your domain role to view monitoring results, and a CloudWatch Dataset integration that forwards your endpoints' trace log groups to the CloudWatch Dataset that the page queries. The page might not show the results that monitoring wrote before the integration started to forward an endpoint's trace log group. For more information about your domain role and these permissions, see [Set up permissions for monitoring](genai-model-monitoring-permissions.md).
+ Monitoring enabled for the model's endpoint, and a run that has evaluated the endpoint's traffic. For what you need before you enable monitoring, see [Prerequisites](genai-model-monitoring.md#genai-model-monitoring-prerequisites) in [Generative AI model monitoring](genai-model-monitoring.md).

The traces that the page shows contain the requests and responses that your endpoints serve. To restrict access to them or to mask sensitive data, see [Protect captured data](genai-model-monitoring-data-protection.md). For the limitations of monitoring, see [Monitoring limitations](genai-model-monitoring-limitations.md). If the page doesn't show a model's status or results, see [Troubleshoot monitoring](genai-model-monitoring-troubleshoot.md).