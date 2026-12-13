

# Configuring the resilience score

The scoring configuration belongs to your AWS account and applies to every service in it. It holds a `status` (`ENABLED` or `DISABLED`), the signals that count with their weights, the `good` and `fair` score thresholds, and a `scope` of `ACCOUNT` or `ORG_STANDARD`. The weights of the enabled signals must add up to 100. If you disable scoring, the next generation of Resilience Hub stops calculating scores and clears the scores of your services.

**Console:**

1. Navigate to **Resilience Hub** > **Resilience score configuration**.

1. Choose **Configure resilience score**. To change an existing configuration, choose **Edit**.

1. For **Criteria and weights**, enable the signals that you want to count and set their weights. The console adjusts the other weights so the total stays 100. For the failure mode finding resolution rate signal, enter **Target days to resolve a finding**. For the assessment recency signal, enter **Maximum acceptable days since last assessment**.

1. For **Score thresholds**, set where the **Fair** and **Good** bands start.

1. Choose **Enable resilience score configuration**. When you edit a configuration, choose **Save changes**.

To turn scoring off, choose **Disable** on the **Resilience score configuration** page.

**AWS CLI:**

```
aws resiliencehubv2 put-scoring-configuration \
  --status ENABLED \
  --scope ACCOUNT \
  --signals '{
    "failureModeAssessment": {
      "failureModeFindingSeverity": {"status": "ENABLED", "weight": 30},
      "failureModeFindingResolutionRate": {"status": "ENABLED", "weight": 15, "resolutionTargetDays": 14},
      "policyAchievability": {"status": "ENABLED", "weight": 20},
      "failureModeAssessmentRecency": {"status": "ENABLED", "weight": 20, "stalenessThresholdDays": 30}
    },
    "resilienceTesting": {
      "testRunSuccessRate": {"status": "ENABLED", "weight": 15}
    }
  }' \
  --score-thresholds '{"good": 80, "fair": 50}'
```