

# Tracking changes to a resilience score

Next generation Resilience Hub records a score event when the score or the band of a service changes. Each event shows the old and new score and the cause of the change. The cause is one of the following event types:
+ `FAILURE_MODE_ASSESSMENT_COMPLETED` – A failure mode assessment of the service completed.
+ `FAILURE_MODE_FINDING_CHANGED` – The status of a failure mode finding changed, or open findings became older than `resolutionTargetDays`.
+ `TEST_RUN_COMPLETED` – A run of a recommended resilience test ended with the status `PASSED` or `FAILED`.
+ `FAILURE_MODE_ASSESSMENT_RECENCY_THRESHOLD_CROSSED` – The last failure mode assessment became older than `stalenessThresholdDays`.
+ `SCORING_CONFIGURATION_CHANGED` – The scoring configuration changed, or the resilience tests recommended for the service changed.

Use the [ListServiceScoreEvents](https://docs.aws.amazon.com/resilience-hub/v2/APIReference/API_ListServiceScoreEvents.html) API operation to retrieve the score events of a service:

```
aws resiliencehubv2 list-service-score-events \
  --service-arn {{service-arn}}
```