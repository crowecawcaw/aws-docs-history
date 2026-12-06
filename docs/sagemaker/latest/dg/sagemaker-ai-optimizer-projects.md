

# Projects

In SageMaker AI optimizer, a project holds the work for one use case. You describe the use case to the agent, and the agent creates the project in your AWS account and works in it with you. Each project has its own pages for the goal, files, data, and results, with the agent chat beside them.

## What you can do
<a name="sagemaker-ai-optimizer-projects-features"></a>
+ **Keep one use case together** – Every dataset, experiment, and result belongs to the project that it serves.
+ **Work with the agent** – The agent chat opens beside the project page, so you can ask for changes while you read results.
+ **Return to your work** – Find any project on the **Projects** page, and open it to continue where you stopped.

## What's in a project
<a name="sagemaker-ai-optimizer-projects-contents"></a>

Each project has the following pages in the project navigation:

**Goal**  
The **Goal** page shows the use case that the project works toward and the criteria that show whether a model meets it. For more information about goals and evaluation criteria, see [Goal and evaluation criteria in SageMaker AI optimizer](sagemaker-ai-optimizer-goal.md).

**Repository**  
The **Repository** page lists the code and files that the agent writes for the project. For more information about the project repository, see [Project repository in SageMaker AI optimizer](sagemaker-ai-optimizer-repository.md).

**Datasets**  
The **Datasets** page lists the datasets that the project uses. For more information about datasets, see [Datasets](sagemaker-ai-optimizer-datasets.md).

**Experiments**  
The **Experiments** page shows the fixes that the agent proposes and their results. For more information about experiments, see [Track experiments in SageMaker AI optimizer](sagemaker-ai-optimizer-experiments.md).

**Evals**  
The **Evals** page lists the evaluation runs that the agent launches for the project, and the records of each run. For more information about evaluations, see [Review evaluation results in SageMaker AI optimizer](sagemaker-ai-optimizer-evals.md).

**Leaderboard**  
The **Leaderboard** page compares the candidate models against your thresholds. For more information about the leaderboard, see [Leaderboard](sagemaker-ai-optimizer-leaderboard.md).

**Monitoring**  
The **Monitoring** page shows the monitoring status and results of the models that you deploy from the project. For more information about project monitoring, see [Monitoring](sagemaker-ai-optimizer-project-monitoring.md).

**Activity**  
The **Activity** page lists the jobs, evaluations, datasets, decisions, and plan changes in the project. For more information about project activity, see [Project activity in SageMaker AI optimizer](sagemaker-ai-optimizer-activity.md).

**Catalog**  
The **Catalog** page shows the data and AI assets in your account that you can bring into the project. For more information about the catalog, see [Catalog](sagemaker-ai-optimizer-catalog.md).

## Create a project
<a name="sagemaker-ai-optimizer-projects-create"></a>

The agent creates the project after you describe your use case, so the project starts with a goal that you agreed on.

**Prerequisites**

Complete the setup in [Get started with SageMaker AI optimizer](sagemaker-ai-optimizer-get-started.md).

1. In the left navigation, choose **Projects**.

1. Choose **Create project**. If a menu opens, choose the agent that you want to use. Each option starts with **Create with**.

   A conversation opens with the title **New project**.

1. In the conversation, answer the agent's questions about your goal, and approve what it proposes.

   The agent creates the project, and the project navigation appears. Until then, the page shows only the conversation.

You can also start a project from the home page. Enter your use case in the prompt box, and then submit the prompt.

For more information about working with the agent, see [Agent chat](sagemaker-ai-optimizer-agent-chat.md).

## Open a project
<a name="sagemaker-ai-optimizer-projects-open"></a>

1. In the left navigation, choose **Projects**.

1. To narrow the list, enter a name in the **Find projects** box.

1. In the **Name** column, choose the project.

   The project opens on the **Experiments** page. To open another page, choose it in the project navigation.

The **Projects** page lists the projects in your account in the following columns:

**Name**  
The name of the project. Choose it to open the project.

**Status**  
The state of the project, for example `CreateInProgress`, `CreateCompleted`, or `CreateFailed`.

**Goal**  
The description of what the project works toward. A dash means that the project has no description.

**Created**  
How long ago the project was created.

**JupyterLab space status**  
The status of the project's JupyterLab space.

**Actions**  
The **Open in JupyterLab** action, which opens the project in its JupyterLab space. For more information, see [Project repository in SageMaker AI optimizer](sagemaker-ai-optimizer-repository.md).

To change the page size, line wrapping, or the columns that you see, choose the preferences icon above the list.

## Add existing data to a project
<a name="sagemaker-ai-optimizer-projects-add-data"></a>

You can bring data that's already in your account into a project. On the **Catalog** page, open a dataset or a data file in an Amazon S3 bucket, choose **Actions**, and then choose **Add to project**. SageMaker AI optimizer adds a dataset or a .jsonl file to the project directly. For other data files, such as .csv or .parquet files, the agent converts the file into a dataset and adds it. For more information, see [Catalog](sagemaker-ai-optimizer-catalog.md) and [Datasets](sagemaker-ai-optimizer-datasets.md).

## What you might see
<a name="sagemaker-ai-optimizer-projects-states"></a>

**This project was deleted**  
Someone deleted the project outside SageMaker AI optimizer. You can still read the project and its conversations, but you can't add to it. The project's resources, such as data in Amazon S3, training jobs, and endpoints, stay in your account.

If you can't see or create projects, ask your administrator to check your domain, user profile, and execution role. For more information, see [Get started with SageMaker AI optimizer](sagemaker-ai-optimizer-get-started.md).

## Next steps
<a name="sagemaker-ai-optimizer-projects-next-steps"></a>

For more information about defining what the project works toward, see [Goal and evaluation criteria in SageMaker AI optimizer](sagemaker-ai-optimizer-goal.md).