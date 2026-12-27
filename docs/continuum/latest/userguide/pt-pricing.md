

# Pricing and billing for penetration testing

Continuum for penetration testing and penetration testing in AWS Security Agent are the same AWS service. They share one free trial, whether you run penetration tests through AWS Continuum or AWS Security Agent.

With Continuum for penetration testing, you pay for the task hours that each run uses. Task hours measure the time that AWS Continuum spends reasoning and acting, not the time that you wait for a run to finish. Penetration testing costs $50 for each task hour.

AWS Continuum bills penetration testing, including threat modeling, for each second of task time. It converts the total to hours on your bill, so you pay for partial hours. You also pay for the other AWS resources that you use, such as the resources that host the application that you test. Eligible AWS discounts and credits might apply to AWS Continuum charges. For current rates and worked examples, see [AWS Continuum pricing](https://aws.amazon.com/continuum/pricing/) on the AWS website.

## Task hours compared to duration
<a name="pt-pricing-task-hours"></a>

A task hour measures the time of active work that AWS Continuum performs within a task. A run reports both its duration and its task hours, and they measure different things:
+ *Duration* is the elapsed time from when a run starts until it finishes.
+ *Task hours* are the total work across all tasks in the run.

Task hours have no fixed relationship to duration. When AWS Continuum runs several tasks at the same time, a run's task hours exceed its duration.

If you stop a run before it finishes, you pay for the task hours that accrued until the run stopped.

## Free trial and revalidations
<a name="pt-pricing-free"></a>

With the free trial, you can evaluate penetration testing before you commit to paid usage. New customers get a 2-month free trial that starts with their first penetration test run.

**Important**  
The free trial applies to your payer account, the account that pays your AWS bill. All accounts that the payer account pays for share one free trial. The trial starts when any of these accounts starts its first penetration test run, and it ends on the same date for all of them.  
Each trial month includes up to 400 task hours, shared by all accounts under the payer account. Standard pricing applies to usage beyond that limit and after the trial ends, so you incur charges after you exceed the free allotment.  
Continuum for penetration testing and penetration testing in AWS Security Agent are the same service, so they share one free trial. Runs that you start through AWS Continuum or AWS Security Agent count toward the same task hours. If you already ran a penetration test in AWS Security Agent, your free trial started with that run.

You aren't charged for the first three revalidations of each finding. Additional revalidations are charged by task hours. For more information about revalidating findings, see [Revalidating penetration test findings](pt-revalidating-findings.md).

## Finding the task hours for a run
<a name="pt-pricing-find"></a>

Open the penetration test in the AWS Continuum console. The **Jobs** tab reports the task hours of every run alongside its duration and job type. Choose a run to see the same values in its run summary.

To see which tasks accrued the task hours, choose the task logs tab of the run. Each task in the list reports its own task hours, and the task detail panel shows both its duration and its task hours.

## Tracking charges
<a name="pt-pricing-tracking"></a>

To track charges across runs, use AWS Cost Explorer. To get notified when charges pass a threshold that you set, create a budget in AWS Budgets. For more information, see [Analyzing your costs with AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) and [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html).

Quotas limit how many penetration tests you can create and run at the same time. They don't limit what you spend, and a quota increase doesn't change your rate. For more information, see [AWS Continuum quotas](quotas.md).

## Controlling penetration testing costs
<a name="pt-pricing-control"></a>

Task hours depend on how much work you ask AWS Continuum to do. To reduce the task hours that a run uses, do the following:
+ Narrow the test scope. Target specific URLs rather than an entire domain, and block the URLs that you don't want tested. For more information, see [Creating a penetration test](pt-creating-test.md).
+ Exclude the risk types that you don't need. Each additional risk type adds tasks to the run.
+ Set the maximum task hours in the test behavior settings of the test. For more information about these settings, see [Additional configuration](pt-creating-test.md#pt-creating-test-additional).
+ Request an estimate before you start a run, and use it to choose the maximum task hours. For more information, see [Estimating task hours (optional)](pt-creating-test.md#pt-creating-test-estimate).
+ Stop a run that's exploring areas that you don't care about. For more information, see [Viewing penetration test findings](pt-viewing-findings.md). To continue the run later instead, pause it. For more information, see [Pausing and resuming a penetration test run](pt-pause-resume.md).
+ Compare the task hours across runs of the same test to learn what a target typically costs.

An estimate is a guide, not the exact cost of a run. Task hours depend on the size of the application and the risk types that you select, and AWS Continuum adapts its plan as it explores your application.

## Pricing FAQ
<a name="pt-pricing-faq"></a>

### Why don't the task hours for my run match its duration?
<a name="pt-pricing-faq-duration"></a>

The task hours of a run reflect the total cumulative work that AWS Continuum does across all concurrent tasks. Duration is the elapsed time from when a run starts until it finishes. Task hours can exceed duration when AWS Continuum runs many tasks at the same time.

### Does reaching a quota stop my charges?
<a name="pt-pricing-faq-quota"></a>

No. Quotas limit how many resources you can create and how many runs you can start. They don't limit how much you can spend. For more information, see [AWS Continuum quotas](quotas.md).

### Can I estimate what a penetration test will cost before I start it?
<a name="pt-pricing-faq-estimate"></a>

Yes. After you create a penetration test, you can request an estimate of the task hours that it's likely to need from the **Pentest cost estimate** tab. Requesting an estimate is free. The estimate is a guide and not a quote, and the task hours that a run uses can be higher or lower. For more information, see [Estimating task hours (optional)](pt-creating-test.md#pt-creating-test-estimate).

### If I stop a run before it finishes, am I charged?
<a name="pt-pricing-faq-stop"></a>

Yes. AWS Continuum charges the task hours that accrue until the run stops.