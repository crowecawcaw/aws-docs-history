

# Project activity in SageMaker AI optimizer

The **Activity** page is the project's history. It shows the following:
+ Jobs that the agent started
+ Evaluations that the agent scored
+ Datasets that the agent created
+ Decisions that you approved
+ Changes to the plan

The page lists events newest first and grouped by day. Running jobs show their current status from the service that runs them.

## What you can do
<a name="sagemaker-ai-optimizer-activity-features"></a>
+ **Follow what happened** – See each event with its status, the plan step that it belongs to, and the files that it produced.
+ **Find what needs attention** – Filter to failed events or events with warnings.
+ **Trace an event to its source** – Open an event to see its configuration, results, and the conversation that produced it.

## View the activity in a project
<a name="sagemaker-ai-optimizer-activity-view"></a>

1. Open your project.

1. In the project navigation, choose **Activity**.

If more than one person works in the project, choose **My activity** or **All activity**. **All activity** shows who started each event. To read the latest events, choose the refresh button.

Each event has a type and a status. An event's type is one of the following:
+ **Job**
+ **Evaluation**
+ **Dataset**
+ **Artifact**
+ **Decision**
+ **Plan revision**
+ **Incident**
+ **Milestone**

An event's status is one of the following:
+ **Running**
+ **Complete**
+ **Failed**
+ **Stopped**
+ **Warning**
+ **Done**

## Filter activity
<a name="sagemaker-ai-optimizer-activity-filter"></a>

Use the filter to narrow the list by **Plan step**, **Conversation**, **Status**, **Type**, **Person**, or **Date**. Or choose a filter set:

**Running**  
Events that are still running.

**Needs attention**  
Events that failed or have warnings.

**Completed**  
Events that completed or that you stopped.

## Background jobs
<a name="sagemaker-ai-optimizer-activity-background-jobs"></a>

The **Background jobs** bar at the bottom of the project shows how many jobs are running, need attention, and are completed. Choose a job in the bar to open **Activity** filtered to events that mention that job. To see every event again, choose **Show all activity**.

## Open an event
<a name="sagemaker-ai-optimizer-activity-event"></a>

Choose an event to see its details. The details depend on the event's type and can include the following:

Overview  
Shows the event's status, who started it, its detection time, its completion time, its runtime, and the page that lists its output. For example, a training job's output is on the **Experiments** page, and a synthetic dataset is on the **Datasets** page.

Plan  
Shows the plan step that the event belongs to, and its substeps.

Failure details  
For a failed event, shows why it failed and a suggested fix. Choose **Ask the agent** to get help in the conversation.

Run configuration  
For a job, shows its configuration as the service reports it, such as its input, output, and model.

Evaluation results  
For an evaluation, shows the metric, value, threshold, whether it passed, the model, the evaluation dataset, and the number of samples evaluated.

Dataset details  
For a dataset, shows its file, format, number of records, size, and pass rate. For synthetic data, it also shows the generation and verification models. You can preview up to 20 sample rows.

Decision and plan revision  
For a decision, shows the question, the options, and your choice. For a plan revision, shows what the agent added, removed, or changed, and why.

Conversation  
Shows the prompt and the agent's response from the conversation turn that produced the event. Choose **Go to conversation** to open it.

To stop a running job, open its event and choose **Stop**. The job might take a few moments to stop.

## What you might see
<a name="sagemaker-ai-optimizer-activity-states"></a>

The **Activity** page can show the following messages:

**No activity**  
The project doesn't have a repository yet, so there is no activity to show.

This project's log is large, so only its most recent activity is shown  
The page shows the newest part of a large activity log.

Your conversations couldn't be read  
To try again, choose the refresh button. Until then, the page can't mark which events are yours.