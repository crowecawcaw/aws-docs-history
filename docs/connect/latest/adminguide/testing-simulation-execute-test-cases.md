

# Execute test cases

When you run a test, you are simulating a real interaction with your contact center experience. A new contact is created to simulate inputs (for example, DTMF, text/utterance), and your interaction groups begin executing. Each interaction group is expected to execute exactly once.

In a test flow with multiple interaction groups, whether connected or not, if an interaction group does not result in a successful validation where the observe block fails to match an event from the contact flow, the test will eventually time out after 5 minutes with a failure status.

When interaction groups are connected in sequence, each group depends on the successful validation of the prior group. If a prior interaction group fails to observe its expected event, subsequent interaction groups will not be executed. The test will eventually time out after 5 minutes with a failure status.

When an interaction group is not connected to any other interaction groups, it is triggered when a matching event occurs independently of any dependent groups. With independent interaction groups, you can validate experiences that might occur in an undetermined sequence.

**How does a test run end when it uses a synthetic customer?**

When a test case uses a synthetic customer, the test ends when the expected outcome is reached. It also ends if your experience disconnects the contact, the conversation reaches the Max turns you set, or the test reaches the 5-minute duration limit. The test doesn't keep waiting for interaction groups whose Observe block hasn't matched. When the test ends, the test run is evaluated against the expected outcome and every interaction group, and any interaction group whose event wasn't observed fails. The test run passes only when the expected outcome and every interaction group pass.

Because the synthetic customer and the evaluation of the expected outcome both use generative AI, some variation between runs is expected, such as the wording of a turn or the order in which details are shared. To build confidence, run important test cases more than once and look at the trend rather than a single result. Use interaction groups with Observe and Send instruction actions and overrides for anything that must be exact.

During test execution, please be aware of the following limitations and behaviors:
+ **Test Execution Record Retention:** Test execution results and their respective records are retained for 30 days from the execution date for any test cases run before February 9th, 2026. Tests run on or after that date will have their records kept indefinitely.
+ **Concurrent Test Limit:** You can run up to 5 concurrent tests. Additional tests will remain in Queue state while 5 test cases are actively running.
+ **Test Execution Queue Capacity:** The system accepts up to 100 test executions in the queue including the five running tests. Any requests exceeding this limit will be rejected.
+ **Test Duration Limit:** Each test simulation has a maximum duration of 5 minutes. If a simulation exceeds this time limit, the test execution will automatically timeout and terminate.
+ **Automatic Timeout:** Tests that are not manually ended using Action block test commands will automatically timeout after 5 minutes of total execution time.
+ **Agent Queue Interaction:** If you do not end the test before the simulated contact is transferred to a queue, the simulated contact might reach the agent queue and connect with a live agent as a contact.
+ **Max turns:** When a test case uses a synthetic customer, you can set Max turns to cap the conversation at up to 50 customer and agent conversation exchanges. If you don't set it, the conversation ends at the 5-minute test duration limit or 50 turns (the default maximum) if the expected outcome isn't reached first.
+ **Languages:** Voice test cases support up to five languages, with one dialect per language. Some languages can only be used on their own. The Language field and the Language, Voice, and Engine settings on Send instruction utterances apply to voice test cases only.

To prevent simulated contacts from reaching live agents, consider these approaches:

**Best practice to handle simulated contact in the agent queue**
+ **Proactive Test Termination:** Use Action blocks to end tests before simulated contacts reach agents, preventing disruption to live operations if applicable.
+ **Test Queue Substitution:** Use Action blocks to replace production queues with dedicated test queues in your test case configuration, ensuring real agents are not impacted.

**To execute a test case**

1. Choose **Run test** to execute the test case. The test run page opens with a **Live** label and an **End test** button. The status changes from **Queued** to **In progress**.  
![The test run page showing the Live label, the End test button, and the status changing to In progress.](https://docs.aws.amazon.com/connect/latest/adminguide/images/GIF/test-execution-trigger-gif.gif)

1. While the test runs, the **Test trace** shows the conversation turn by turn as it happens, and the metrics update as checks complete. Choose **End test** to stop the run early.

1. When the run completes, choose the **Test runs** tab to view the list of in progress and completed test runs for the test case, and choose a test run to see its result.  
![Test runs tab showing three test runs from November 19, 2025 with Passed outcomes.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-runs.png)  
![Test run details showing passed status with session metrics, contact flow information, and test steps.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-execution-detail-page.png)

You can also view all the test runs across all test cases in the **Test runs** tab. This page lists all of the test executions in the same Connect Customer instance. You will only see the detail test results for the test cases you created or test cases you have permission to view. 

![Test runs tab showing eight test executions with names, dates, and pass or fail outcomes.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-run-list-page.png)


## What does the test run result show?
<a name="testing-simulation-execute-result-details"></a>

![A test run page with a Live label and the status changing to In progress.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-run-in-progress.png)


![A completed test run showing Passed, the metrics, and the details and settings.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-run-result-voice.png)


Outcome  
The status of the test run, such as Passed or Failed.

Metrics  
Total interactions, how many passed and failed, and the completion time.

Details and settings  
The initial contact ID, contact flow, channel, starting point, and attributes used for the run.

What we checked  
For test cases that use a synthetic customer, the **Expected outcome** table shows the result, the expected outcome you wrote, and what actually happened, with an explanation of why the run passed or failed. The **Functional** table shows each interaction group check with its result, validation, expected value, and actual value. Filter it by **All**, **Passed**, or **Failed** to see which check missed and why.

Test trace  
The full conversation between the synthetic customer and your experience. Choose **Detail test trace** to see each check at the turn where it happened, including the turn where the expected outcome was evaluated.

![The detail test trace showing each check at the turn where it happened.](https://docs.aws.amazon.com/connect/latest/adminguide/images/test-run-detail-trace.png)


## What should you do when a test with a synthetic customer fails?
<a name="testing-simulation-execute-synthetic-failures"></a>

A failed test run means one of two things. Either your experience did something wrong, or the scenario didn't give the synthetic customer what it needed. Read the conversation before you change your flow or your AI agent.
+ **Your experience failed:** The synthetic customer behaved reasonably and your experience still did the wrong thing, such as skipping identity verification or passing the wrong value to a tool. Fix the flow, prompt, tool, or knowledge base, then run the test again.
+ **The scenario was underspecified:** The synthetic customer didn't know a detail your experience asked for, gave up too early, or pursued a different goal. Update the reason for contact or known inputs, then run the test again.
+ **The expected outcome was too vague or too strict:** The conversation looks correct but the result is fail, or the conversation looks wrong but the result is pass. Rewrite the expected outcome as specific, observable behaviors.

For guidance, see [Write effective scenarios and personas](testing-simulation-write-scenarios-personas.md).