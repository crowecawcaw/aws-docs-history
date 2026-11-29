

# EC2 Insights

EC2 Insights gives you more detailed visibility into your Amazon EC2 instances than the default instance metrics provide. With Amazon CloudWatch (CloudWatch), you get this deeper visibility in two ways. You turn on detailed monitoring, and you add packages of additional metrics for specific monitoring scenarios.

Detailed monitoring is a native Amazon EC2 feature. When you turn it on for an instance, Amazon EC2 sends the default instance metrics at a 1-minute frequency instead of the default 5-minute frequency. For instructions on turning detailed monitoring on or off for an instance, see [Manage detailed monitoring for your EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/manage-detailed-monitoring.html) in the *Amazon EC2 User Guide*.

To add packages of additional metrics, you use metric categories. A metric category is a Regional Amazon EC2 resource that bundles a reusable set of OpenTelemetry metrics for a specific monitoring scenario, which you can query with PromQL. You can add metric categories for the following scenarios:
+ GPU metrics for accelerated computing instance types.
+ High-resolution CPU utilization, which is CPU utilization at a 10-second frequency.

## Key capabilities
<a name="EC2-Insights-capabilities"></a>

With EC2 Insights, you can access the following key capabilities:
+ **Detailed monitoring.** With detailed monitoring turned on, Amazon EC2 sends instance metrics at a 1-minute frequency instead of the default 5-minute frequency.
+ **Additional metrics through metric categories.** With metric categories (a Regional Amazon EC2 resource), you can add selected OpenTelemetry metrics: GPU metrics at a 1-minute frequency and CPU utilization at a 10-second frequency.
+ **PromQL query support.** You can query the OpenTelemetry metrics with PromQL. For more information, see [Query metrics with PromQL](CloudWatch-PromQL.md).
+ **GPU metrics on supported instance types.** GPU metrics require a supported accelerated computing Amazon EC2 instance type.

The following AWS CLI example is illustrative. It shows how to create a metric category and associate it with an instance. For the complete procedure, see the *Amazon EC2 User Guide*.

The following AWS CLI command creates a metric category. The `create-metric-category` command adds the `instance.cpu.utilization` OpenTelemetry metric:

```bash
aws ec2 create-metric-category \
    --metrics instance.cpu.utilization \
    --tag-specifications 'ResourceType=metric-category,Tags=[{Key=Name,Value=cpu-10-second}]'
```

The following AWS CLI command associates the metric category with an instance and also enables detailed monitoring. The `monitor-instances` command uses the `metric-category-ids` parameter:

```bash
aws ec2 monitor-instances \
    --instance-ids {{i-1234567890abcdef0}} \
    --metric-category-ids {{mc-abcdef01234567890}}
```

In the preceding command, replace the following values:
+ Replace `{{i-1234567890abcdef0}}` with your instance ID.
+ Replace `{{mc-abcdef01234567890}}` with your metric category ID.

**Note**  
The GPU metrics are available only on supported accelerated computing Amazon EC2 instance types. If an instance type does not support a selected metric, Amazon EC2 does not publish that metric for the instance. For more information about the GPU metrics and the instance types that support each one, see [Accelerator metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html#accelerator-metrics) in the *Amazon EC2 User Guide*.

## Pricing
<a name="EC2-Insights-pricing"></a>

Basic monitoring is free. Detailed monitoring is a paid tier. For OpenTelemetry metrics, CloudWatch charges by the volume of data ingested. Standard CloudWatch pricing applies. For more information, see [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/) on the AWS website.