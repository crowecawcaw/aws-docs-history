

# Submit feedback to personalize Observations

CloudWatch uses your feedback to personalize Observations for your account. Omni combines the feedback you submit with related observations Omni produced and the anomalies behind them. Personalization starts when you submit feedback, and CloudWatch weighs it the next time it analyzes your telemetry. Feedback doesn't change a result that is already on your screen.

For example, suppose CloudWatch reports elevated database latency every night, when the cause is a scheduled batch job that your team runs on purpose. If you submit feedback explaining that, CloudWatch treats the nightly increase as expected for your account and stops reporting it.

**Note**  
Feedback affects only the account it was submitted from. CloudWatch doesn't apply your feedback to any other account, and it doesn't use your feedback to train or fine-tune any machine learning model.

## Submit feedback
<a name="omni-observations-submit-feedback-how"></a>
+ In the Omni web UI, open an observation, rate it, and describe what was wrong.
+ With the API, call `SubmitFeedback` with your feedback in the `text` member. You need the `cloudwatch:SubmitFeedback` permission. For more information, see [Security in Observations](omni-observations-security.md).
+ Your coding agent can also submit feedback when it finishes an investigation. For more information, see [Investigate observations with your coding agent](omni-observations-investigate-with-coding-agent.md).

## Write useful feedback
<a name="omni-observations-submit-feedback-write"></a>

Describe what was wrong, not only that something was wrong. Name the service that caused an incident, or the kind of observation you never want to see.


| Weak | Strong | 
| --- | --- | 
| "Wrong root cause." | "Root cause was connection pool exhaustion on payments-db, not checkout. Ignore orders-db latency from 01:00 to 02:00 UTC. It is a planned nightly batch job." | 

**Important**  
Do not include personally identifying, confidential, or sensitive information in your feedback.

For how CloudWatch handles feedback, see [Security in Observations](omni-observations-security.md).