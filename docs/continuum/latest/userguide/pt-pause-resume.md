

# Pausing and resuming a penetration test run

A penetration test run can take many hours. Pause a run to stop AWS Continuum without losing its work, and then resume the run later to continue from where it left off. A resumed run keeps the findings from its earlier attempts and continues from the testing that it already did, instead of starting over.

You can resume a run in any of the following situations:
+ You paused the run.
+ The run failed for one of the following reasons, and you corrected the problem:
  + AWS Continuum couldn't sign in to your application.
  + AWS Continuum couldn't reach an endpoint.
  + AWS Continuum couldn't use an AWS Identity and Access Management (IAM) role.
+ The run reached its maximum task hours, and you want to raise the limit and continue.

You can't pause or resume a continuous testing run that your continuous integration and continuous delivery (CI/CD) pipeline started. Your pipeline starts a new run for each change.

## Pausing a run
<a name="pt-pause-resume-pause"></a>

You can pause a run that's in progress after its preflight checks finish. During preflight, AWS Continuum is still setting up the run and has no testing progress to save.

**To pause a run**

1. Open the run that you want to pause. For more information, see [Opening a run](pt-viewing-findings.md#pt-viewing-findings-run).

1. Choose **Pause run**.

The run status reports its progress through the pause:
+ **Pausing** – AWS Continuum is saving the run's progress.
+ **Paused** – AWS Continuum saved the run's progress and isn't testing. You can resume the run.

A paused run keeps its findings. You can review them and generate a report without resuming the run.

## Resuming a run
<a name="pt-pause-resume-resume"></a>

AWS Continuum can resume a run when all of the following are true:
+ You started the run within the last 7 days. The 7 days count from when the run started, not from when it paused.
+ The run paused, or it failed for one of the reasons listed at the start of this topic.
+ The run saved its progress before it ended.
+ You have room in your quota for concurrent penetration test runs. A resumed run counts toward that quota, the same as a run that you start. For more information, see [AWS Continuum quotas](quotas.md).

If a run saved no progress, AWS Continuum tells you why it can't resume the run when you try.

You can't resume a run that you stopped with **Stop run**. You also can't resume a run that finished normally, or a run that stopped because of an internal error. Start a new run instead.

**Important**  
To keep a run's progress so that you can continue it later, choose **Pause run** rather than **Stop run**. Only a paused run, or a run that failed for one of the reasons listed at the start of this topic, saves the progress that a resumed run needs.

**Note**  
A run that finished normally and a run that reached its maximum task hours both report a status of **Completed**. A run that reached its limit also shows **Completed at task-hours budget**. To continue that run, choose **Resume with overrides** and raise **Maximum task hours**. **Resume run** reuses the limit that the run already reached.

You can resume a run in three ways. Each continues the run from where it left off and keeps its findings. They differ in the configuration that the resumed run uses.

**To resume a run**

1. Open the run that you want to resume. For more information, see [Opening a run](pt-viewing-findings.md#pt-viewing-findings-run).

1. Choose one of the following:
   + **Resume run** – Continues the run with the configuration that it used before it paused or stopped.
   + **Resume with pentest configuration** – From the **Resume run** menu, continues the run with the penetration test's current configuration. Choose this option after you change the penetration test itself, such as when you update its credentials.
   + **Resume with overrides** – From the **Resume run** menu, opens a page where you change the configuration before you resume. For more information, see [Resuming a run with overrides](#pt-pause-resume-overrides).

The run status changes to **In progress**, and its **Resume generation** increases by one. **Resume generation** appears on the run's **Overview** tab and counts the times that you resumed the run. The run keeps the same run ID, so its findings, endpoints, task hours, and reports stay together under that run.

## Resuming a run with overrides
<a name="pt-pause-resume-overrides"></a>

Use **Resume with overrides** to change a run's configuration before you continue it. The **Resume penetration test** page opens with the configuration that the run used before it paused or stopped, so you can see and change what the resumed run uses.

You can't change a run's test scope when you resume it, so the page doesn't show the run's target URLs, repositories, or documents. To test a different scope, create a new penetration test.

You can change the following settings:
+ **Login credentials** – The credentials that the resumed run uses to sign in to your application.
+ **Network configuration** – The **Additional allowed URLs**, the **Blocked URLs**, and the **Custom headers** that the run sends.
+ **Resources** – The virtual private cloud (VPC), subnets, and security groups that the run uses, and its **Maximum task hours**. Raise the limit for the resumed run, or choose **No limit** to remove it. A new limit must be at least 2 hours more than the task hours that the run has already used.

**Clearing a field removes that setting from the resumed run**  
The page shows the whole configuration that the resumed run uses, not only the parts that you change. If you clear a field, the resumed run runs without that setting. For example, if you remove every credential, the resumed run doesn't sign in to your application.

After you make your changes, choose **Resume run**.