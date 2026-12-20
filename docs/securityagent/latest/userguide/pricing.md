

# Pricing and billing

With AWS Security Agent, you pay for penetration testing and threat modeling in *task hours*. Task hours measure the time the agent spends reasoning and acting, not the time you wait for a run to finish. This topic explains what accrues task hours so that you can predict and track what a penetration test costs.

For current rates and worked billing examples, see [AWS Security Agent pricing](https://aws.amazon.com/security-agent/pricing/).

## Billable capabilities
<a name="_billable_capabilities"></a>

The following table describes which capabilities AWS Security Agent bills for.


| Capability | How AWS Security Agent charges you | 
| --- | --- | 
| Continuum for penetration testing | AWS Security Agent meters each task hour by the second of task time | 
| Code review | No charge while in preview | 
| Design review | No charge while in preview | 
| Threat modeling | AWS Security Agent meters each task hour by the second of task time | 

AWS Security Agent bills penetration testing, including continuous pentest runs, and threat modeling for each second of task time. It converts the total to hours on your bill, so you pay for partial hours. You still pay for the other AWS resources you use, such as hosting the application you test. For more information, see [Run penetration tests from your CI/CD pipeline](cicd-pentest.md).

## Free trial
<a name="_free_trial"></a>

Penetration testing in AWS Security Agent and Continuum for penetration testing are the same AWS service. They share one free trial, whether you run penetration tests through AWS Security Agent or AWS Continuum.

New customers get a 2-month free trial that starts with their first penetration test run in AWS Security Agent or AWS Continuum. The free trial applies to your payer account, the account that pays your AWS bill. All accounts that the payer account pays for share one free trial, and it ends on the same date for all of them.

Each trial month includes up to 400 task hours. Runs that you start through AWS Security Agent or AWS Continuum, from any account under the payer account, count toward the same 400 task hours. Standard pricing applies to usage beyond that limit and after the trial ends.

For more information, see [Pricing and billing for penetration testing](https://docs.aws.amazon.com/continuum/latest/userguide/pt-pricing.html) in the *AWS Continuum User Guide*.

## What counts as a task hour
<a name="_what_counts_as_a_task_hour"></a>

A task hour measures the time of active work performed by AWS Security Agent within a task.

## Task hours compared to duration
<a name="_task_hours_compared_to_duration"></a>

The run summary and the **All runs** table both report duration and task hours. They measure different things.

 **Duration** is the elapsed time from when a run starts until it finishes. This represents how long you wait for results.

 **Task hours** are the agent work inside that run. Task hours have no fixed relationship to duration.

Task hours exceed duration when the agent runs many tasks at the same time.

## Find the task hours for a run
<a name="_find_the_task_hours_for_a_run"></a>

Open the penetration test in the AWS Security Agent web application. The **All runs** table reports task hours for every run alongside its duration and job type. Select a run to see the same values in its run summary.

To see which tasks accrued the task hours, select the **Logs** tab. Each task in the list reports its own task hours, and the task detail panel shows both its duration and its task hours.

To track charges across runs, use AWS Cost Explorer. To get notified when charges pass a threshold that you set, create a budget in AWS Budgets. For more information, see [Analyzing your costs with AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) and [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html).

The `PentestExecutionDuration` metric that AWS Security Agent publishes to Amazon CloudWatch reports duration in seconds. For more information, see [Logging and monitoring in AWS Security Agent](logging-monitoring.md).

## Service quotas are not spending limits
<a name="_service_quotas_are_not_spending_limits"></a>

AWS Security Agent applies monthly quotas to design reviews and pull request code reviews. It also applies configuration quotas to resources such as Agent Spaces and penetration test projects. These quotas limit capacity, not spending. Reaching a monthly quota blocks additional reviews until the next month. It doesn’t cap what you spend on penetration testing, and a quota increase doesn’t change your rate. For more information, see [Service Quotas](quotas.md).

## Control penetration testing costs
<a name="_control_penetration_testing_costs"></a>

Task hours depend on how much reasoning and acting you ask the agent to do. To reduce the task hours that a run consumes, do the following:
+  **Narrow the test scope** – Target specific URL paths rather than an entire domain, and list URLs that you want to exclude. For more information, see [Create a penetration test](perform-penetration-test.md).
+  **Select only the risk types you need** – Each additional risk type adds tasks to the run.
+  **Stop a run that is off track** – Monitor the penetration test logs as a run progresses. If the logs show that the agent is exploring areas you don’t care about, stop the run. For more information, see [Review findings from a penetration test](review-penetration-findings.md).
+  **Reuse a configuration to build a baseline** – Penetration test configurations are reusable. Compare the task hours across runs of the same configuration to learn what a target typically costs.

## Pricing FAQ
<a name="_pricing_faq"></a>

### Why don’t the task hours for my job match its duration?
<a name="_why_dont_the_task_hours_for_my_job_match_its_duration"></a>

A job’s task hours reflect the total cumulative work done by AWS Security Agent across all concurrent tasks. Duration is the elapsed time from when a job starts until it finishes. Task hours can exceed duration when the agent runs many tasks at the same time.

### Which capabilities does AWS Security Agent charge for?
<a name="_which_capabilities_does_aws_security_agent_charge_for"></a>

Penetration testing, including continuous pentest runs, and threat modeling. AWS doesn’t charge for code reviews or design reviews while those capabilities are in preview. Quotas still apply to the capabilities that are in preview. For more information, see [Service Quotas](quotas.md).

### Does reaching a quota stop my charges?
<a name="_does_reaching_a_quota_stop_my_charges"></a>

No. Quotas limit how many resources you can create and how many reviews you can run. They don’t limit how much you can spend. For more information, see [Service Quotas](quotas.md).

### Can I estimate what a penetration test will cost before I start it?
<a name="_can_i_estimate_what_a_penetration_test_will_cost_before_i_start_it"></a>

Yes. After you create a penetration test, you can request an estimate of the task hours that it’s likely to need from the **Pentest cost estimate** tab. Requesting an estimate is free. The estimate is a guide and not a quote, and the task hours that a test uses can be higher or lower. For more information, see [Estimate task hours (optional)](perform-penetration-test.md#task-hour-estimate). For worked examples, see [AWS Security Agent pricing](https://aws.amazon.com/security-agent/pricing/).

### If I stop a run before it finishes, am I charged?
<a name="_if_i_stop_a_run_before_it_finishes_am_i_charged"></a>

Yes, the task hours that accrue until the job stops are charged.