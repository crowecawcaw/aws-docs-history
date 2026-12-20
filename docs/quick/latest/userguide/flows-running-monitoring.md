

# Running and monitoring a flow

You can run a flow on demand or on a routine. A flow runs with the access of the person who starts it. It uses only the capabilities each step is given, and only the data that person can access and the administrator allows. Flow runs don't use agent features such as memory.

Depending on permissions, an action such as sending an email runs automatically or needs approval. When an action needs approval, the flow pauses for you to allow or deny it, with the status **Needs input**. The request appears in Mission Control, and in the flow's chat if you have it open, and it expires if no one responds. For on-demand runs, your default user permissions decide which actions need approval. For a routine, the permissions set when you set up the routine apply.

With **Smart Approvals** on, AWS Quick automatically approves low-risk actions that match what the flow is meant to do, so the run pauses only for consequential actions, such as sending content outside your organization or deleting content. For more information, see [Choosing what a step can use](flows-editing.md#flows-edit-capabilities) and [Managing Smart approvals in AWS Quick](managing-smart-approvals.md).

<a name="flows-run-from-page"></a>

**To run a flow from its page**

1. Open the flow that you want to run.

1. Choose **Run** to run the flow. You run a draft and the published version the same way.

1. Enter the inputs.

1. Choose **Start**. The flow runs. This might take a few minutes, depending on the steps.

You can also ask Quick in chat to run a flow by name, such as "Run the contract review flow on the supply agreement." Quick shows a form with the inputs filled in with their defaults. Review the form, and then choose **Start**. While the flow runs, chat shows the current step. Choose **Send to background** to keep working. When the flow finishes, the results appear in the conversation or wherever the flow sends them.

**Important**  
Flow runs count toward your agent hours while steps run. For more information about how administrators set agent-hour limits, see [Managing limit profiles in AWS Quick](managing-limit-profiles.md).

## Running a flow on a routine
<a name="flows-run-on-routine"></a>

A routine runs a published flow automatically, on a schedule, when an email arrives, or when an event happens. You see and create routines on the Routines tab of the flow's page. You must publish the flow before you can run it on a routine. For more information, see [Routines](working-with-routines.md) and [Monitor and manage agents and flows with Mission Control](mission-control.md). When you set up a routine, the flow decides what you can change:
+ For the routine's **Inputs**, fill in each required input, or turn off **Manual input** and describe in instructions what the routine should do. Quick then works out the input values each run. Instructions set inputs, not steps. Optional inputs use the flow's default values.
+ Under **Uses**, set permissions for the capabilities the flow uses.

A routine runs the published version with your connector sign-ins. If a connector sign-in is needed, the routine asks you to sign in, and the run fails if you don't. After you publish a new version, the routine uses it on the next run.

If a step needs your computer, the routine runs it only while the desktop app is open and connected. Otherwise, the run is skipped. For more information about routine limits, see [Usage limits](usage-limits.md).

## Monitoring runs
<a name="flows-monitoring-runs"></a>

Every run is recorded. The Activity tab shows this flow's runs. Mission Control shows all your flows' runs alongside your agents. Only you can see your runs' data. A run opens in its own tab with a read-only flowchart that shows each step's progress, including how many items a loop finished. Choose **Stop** to stop the run. Choose a step for its details, which include its status, what it produced, a summary for agent steps, its inputs, and each action with its inputs and outputs. Choose **Open in chat** to ask about a step's result. You can also ask Quick in chat about past runs without rerunning them.

Each step output kept in the run can be up to 20,000 characters. Quick saves larger output to a file. A deterministic step that uses the output gets the full value. An agent step gets a short preview and the file location.

**Tip**  
If an agent step needs the full output rather than a preview, use a deterministic step, which gets the full value.

The following table describes the status of a flow run.


| Status | Description | 
| --- | --- | 
| Running | The run is working through its steps. | 
| Needs input | The run is paused until you respond, such as to sign in to a connector or approve an action. It continues after you respond. | 
| Completed | The run finished. | 
| Failed | A step failed and the run stopped. The run shows which step failed and why. | 
| Canceled | The person who started the run chose **Stop**. It doesn't continue. | 
| Skipped | A routine didn't run the flow because a step needs your computer and the desktop app wasn't open and connected. | 

## Troubleshooting failed runs
<a name="flows-run-fails"></a>

Running a flow again starts from the first step and performs every step again. Actions such as sending email happen again, because earlier actions aren't undone.

A failed or canceled run doesn't continue from where it stopped, and earlier steps' results stay in the run for review.

<a name="flows-fix-failed-run"></a>

**To fix a failed run**

1. Open the failed step to see the error.

1. In chat, ask Quick to fix it. Quick can compare the failed run with a successful one and propose a fix.

1. Review the proposed fix.

1. Test the fix.

1. Choose **Publish**.

If the cause is outside the flow, such as an expired connector sign-in, fix the cause and run the flow again.