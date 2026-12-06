

# Project repository in SageMaker AI optimizer

The agent saves everything that it writes for a project as files in the project's repository. This includes the plan, specifications, evaluator code, scripts, notebooks, and dataset notes. The **Repository** page lists these files so that you can read them, edit them, or open the project in JupyterLab and run the code yourself.

## What you can do
<a name="sagemaker-ai-optimizer-repository-features"></a>
+ **Read what the agent did** – Open the project plan to see every step, its status, and the files and resources that it produced.
+ **Edit a file** – Change any file that the agent wrote, and save it to the project's workspace.
+ **Work in code** – Open the project in JupyterLab, with the same files and the agent available in the IDE.

## View the project's files
<a name="sagemaker-ai-optimizer-repository-view"></a>

1. Open your project.

1. In the project navigation, choose **Repository**.

The page lists the files that the agent created, in folders. Expand a folder to see its contents. To list the files again, for example after the agent writes new ones, choose **Refresh**.

The agent organizes the files as the project grows, so folder names can differ between projects. Typical contents include the following:
+ The project plan, which lists each step and its status, with a record of what ran and links to the files and resources that each step produced.
+ Specifications that you approved, such as the use case specification, the metric plan, and the data quality specification.
+ Code that the agent wrote and ran, such as evaluator code and data transformations.
+ Notebooks, and notes about the project's datasets.

## Read and edit a file
<a name="sagemaker-ai-optimizer-repository-edit"></a>

Choose a file to open it in a tab beside the conversation. Markdown files open in **Preview**. To see and edit the source, choose **Raw**. Other files open in the editor.

To save your changes, choose **Save**. Changes are saved to the project's workspace only. To sync your edits to the source repository, open the file in JupyterLab and use Git there, either with Git commands in a terminal or with the Git UI.

The project's repository is a Git repository from SageMaker AI Projects. For more information, see [Use SageMaker AI-Provided Project Templates](sagemaker-projects-templates-sm.md).

If a file changed after you opened it, for example because the agent saved a newer version, you see **This file changed since you opened it**. Choose **Compare versions** to see both versions side by side, and then choose **Keep your version** or **Keep saved version**. The page discards the version that you don't keep. If someone deletes a file while you edit it, choose **Restore with your changes** or **Discard and close**.

## Open the project in JupyterLab
<a name="sagemaker-ai-optimizer-repository-jupyterlab"></a>

Choose **Open in JupyterLab** to open the project in a JupyterLab space in a new browser tab. JupyterLab shows the same files. You can run notebooks, use Git, and work with the agent in the IDE. The status next to the button shows whether the project's JupyterLab space is running.

If your browser blocks the new tab, allow pop-ups for the site, and then choose **Try again**.

## What you might see
<a name="sagemaker-ai-optimizer-repository-states"></a>

The **Repository** page can show the following messages:

**No project files yet**  
The agent hasn't created any files. Files that the agent creates appear here.

**No repository for this project**  
The project doesn't have a repository yet.

**Project files are not available yet**  
The project's files can't be listed here yet.

**Access denied** or **Location not found**  
Check that you have permission to read the project's files and that their location exists.

## Next steps
<a name="sagemaker-ai-optimizer-repository-next-steps"></a>

For more information about what the agent did step by step, see [Project activity in SageMaker AI optimizer](sagemaker-ai-optimizer-activity.md).