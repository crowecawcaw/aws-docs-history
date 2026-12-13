

# Viewing the resilience score of a service

You can view the resilience score of a service in the console and with the API.

**Console:**

1. Navigate to **Resilience Hub** > **Services**. The score and its band appear in the list of services.

1. Choose a service. The **Resilience score** and its band appear on the resilience section of the service.

1. Choose the score to open **Track resilience score**. It shows how the score changed over a time range and lists the changes in the **Score changelog**.

**AWS CLI:**

```
aws resiliencehubv2 get-resilience-score \
  --service-arn {{service-arn}}
```

The response contains the score, the band, and the sub-score of each signal. To preview the score that a service would get under a different scoring configuration without saving it, pass `--signals` and `--score-thresholds`. For more information, see [GetResilienceScore](https://docs.aws.amazon.com/resilience-hub/v2/APIReference/API_GetResilienceScore.html).