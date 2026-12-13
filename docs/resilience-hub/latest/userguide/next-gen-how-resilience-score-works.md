

# How the resilience score works

Each signal produces a sub-score from 0 to 100 for a service, and each enabled signal has a weight. The weights of the enabled signals add up to 100. Each signal contributes its sub-score multiplied by its weight as a percentage, and the sum is the resilience score of the service. A signal that has no data for a service doesn't count, and the weights of the remaining signals are scaled to add up to 100. The score thresholds map the score to a band. A score at or above the `good` threshold is `GOOD`, a score at or above the `fair` threshold is `FAIR`, and any other score is `NEEDS_ATTENTION`.

Next generation Resilience Hub updates the score of a service automatically. A service has a score once at least one enabled signal has data for it, for example after you assess the service or run its recommended resilience tests. It updates the score when any of the following happens:
+ A failure mode assessment of the service completes.
+ The status of a failure mode finding of the service changes.
+ A run of a recommended resilience test of the service ends with the status `PASSED` or `FAILED`.
+ You save the scoring configuration. Next generation Resilience Hub updates the score of every service that the configuration applies to.
+ You update a service and change its policy, its Regions, or its user journeys, which can change which resilience tests are recommended for it.
+ The resilience tests that are recommended for a service change.