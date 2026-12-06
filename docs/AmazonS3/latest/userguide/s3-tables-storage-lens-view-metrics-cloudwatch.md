

# Monitor Amazon S3 Storage Lens for Tables metrics in CloudWatch

You can publish Amazon S3 Storage Lens for Tables metrics to Amazon CloudWatch to create a unified view of your operational health in [CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html). You can also use CloudWatch features, such as alarms and triggered actions, metric math, and anomaly detection, to monitor and take action on Amazon S3 Storage Lens for Tables metrics. In addition, CloudWatch API operations enable applications, including third-party providers, to access your metrics. For more information about CloudWatch features, see the [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html).

You can enable the CloudWatch publishing option for new or existing dashboard configurations by using the Amazon S3 console, AWS CLI, and AWS SDKs. Dashboards that use the advanced tier can publish metrics to CloudWatch. For advanced tier pricing, see [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/). No additional CloudWatch metrics publishing charges apply; however, other CloudWatch charges, such as dashboards, alarms, and API calls, do apply. For more information, see [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/). 

After you enable the CloudWatch publishing option, you can use the following CloudWatch features to monitor and analyze your Amazon S3 Storage Lens for Tables data:
+ [Dashboards](s3-tables-storage-lens-cloudwatch-monitoring-cloudwatch.md#s3-tables-storage-lens-cloudwatch-monitoring-dashboards) – Use CloudWatch dashboards to create customized dashboards. Share your CloudWatch dashboard with people who don't have direct access to your AWS account, across teams, with stakeholders, and with people external to your organizations. 
+ [Alarms and triggered actions](s3-tables-storage-lens-cloudwatch-monitoring-cloudwatch.md#s3-tables-storage-lens-cloudwatch-monitoring-alarms) – Configure alarms that watch metrics and take action when a threshold is breached. 
+ [Anomaly detection](s3-tables-storage-lens-cloudwatch-monitoring-cloudwatch.md#s3-tables-storage-lens-cloudwatch-monitoring-alarms) – Enable anomaly detection to continuously analyze metrics, determine normal baselines, and surface anomalies. You can create an anomaly detection alarm based on the expected value of a metric.
+ [Metric math](s3-tables-storage-lens-cloudwatch-monitoring-cloudwatch.md#s3-tables-storage-lens-cloudwatch-monitoring-metric-math) – You can also use metric math to query multiple metrics and use math expressions to create new time series based on these metrics.

For more information about the CloudWatch publishing option for Amazon S3 Storage Lens for Tables metrics, see the following topics.

**Topics**
+ [Amazon S3 Storage Lens for Tables metrics and dimensions](s3-tables-storage-lens-cloudwatch-metrics-dimensions.md)
+ [Enabling CloudWatch publishing for Amazon S3 Storage Lens for Tables](s3-tables-storage-lens-cloudwatch-enable-publish-option.md)
+ [Working with Amazon S3 Storage Lens for Tables metrics in CloudWatch](s3-tables-storage-lens-cloudwatch-monitoring-cloudwatch.md)