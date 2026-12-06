

# Dashboard

With the SageMaker AI optimizer dashboard, you get one view of your SageMaker AI work across your projects and conversations. The dashboard summarizes what needs your attention, what is running, and how your work is doing, so that you can decide what to look at next without checking each project separately. For example, when the dashboard shows an issue that needs your attention, you can open it from there to see the details.

## What you can do
<a name="sagemaker-ai-optimizer-dashboard-can-do"></a>

On the dashboard, you can do the following:
+ See the issues that need your attention, and open them in notifications.
+ See what is running now.
+ See your spend.
+ See the health of your deployed models.

To open the dashboard, choose **Dashboard** in the navigation pane. Choose a number on the dashboard to open the page where you can see the details and act on them.

## Enable spend information
<a name="sagemaker-ai-optimizer-dashboard-spend"></a>

To see your spend, ask your administrator to do the following:

1. Enable AWS Cost Explorer for your account in the AWS Billing and Cost Management console.

1. Add the following permissions to your execution role:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CostExplorerSpendReads",
            "Effect": "Allow",
            "Action": [
                "ce:GetCostAndUsage",
                "ce:GetCostForecast",
                "ce:ListCostAllocationTags"
            ],
            "Resource": "*",
            "Condition": {
                "StringEqualsIfExists": {
                    "aws:ResourceAccount": "${aws:PrincipalAccount}"
                }
            }
        },
        {
            "Sid": "CostAllocationTagActivation",
            "Effect": "Allow",
            "Action": [
                "ce:UpdateCostAllocationTagsStatus",
                "ce:StartCostAllocationTagBackfill"
            ],
            "Resource": "*",
            "Condition": {
                "StringEqualsIfExists": {
                    "aws:ResourceAccount": "${aws:PrincipalAccount}"
                }
            }
        }
    ]
}
```

Spend appears within about 24 hours.

## Next steps
<a name="sagemaker-ai-optimizer-dashboard-next"></a>
+ For more information about browsing your resources, see [Resources](sagemaker-ai-optimizer-resources.md).
+ For more information about monitoring your deployed models, see [Model monitoring](sagemaker-ai-optimizer-model-monitoring.md).