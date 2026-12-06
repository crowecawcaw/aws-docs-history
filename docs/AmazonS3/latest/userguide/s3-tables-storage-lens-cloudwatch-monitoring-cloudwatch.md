

# Working with Amazon S3 Storage Lens for Tables metrics in CloudWatch

You can publish Amazon S3 Storage Lens for Tables metrics to Amazon CloudWatch to create a unified view of your operational health in [CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html). You can also use CloudWatch features, such as alarms and triggered actions, metric math, and anomaly detection, to monitor and take action on your metrics. In addition, CloudWatch API operations enable applications, including third-party providers, to access your metrics. For more information about CloudWatch features, see the [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html).

For more information about working with Amazon S3 Storage Lens for Tables metrics in CloudWatch, see the following topics.

**Topics**
+ [Working with CloudWatch dashboards](#s3-tables-storage-lens-cloudwatch-monitoring-dashboards)
+ [Setting alarms, triggering actions, and using anomaly detection](#s3-tables-storage-lens-cloudwatch-monitoring-alarms)
+ [Filtering metrics using dimensions](#s3-tables-storage-lens-cloudwatch-monitoring-dimensions)
+ [Calculating new metrics with metric math](#s3-tables-storage-lens-cloudwatch-monitoring-metric-math)

## Working with CloudWatch dashboards
<a name="s3-tables-storage-lens-cloudwatch-monitoring-dashboards"></a>

You can use CloudWatch dashboards to monitor Amazon S3 Storage Lens for Tables metrics alongside other application metrics and create a unified view of your operational health. Dashboards are customizable home pages in the CloudWatch console that you can use to monitor your resources in a single view. 

CloudWatch has broad permissions control that doesn't support limiting access to a specific set of metrics or dimensions. Users in your account or organization who have access to CloudWatch will have access to metrics for all Amazon S3 Storage Lens for Tables configurations where the CloudWatch publishing option is enabled. You can't manage permissions for specific dashboards as you can in Amazon S3 Storage Lens for Tables. For more information about CloudWatch permissions, see [Managing access permissions to your CloudWatch resources](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/iam-access-control-overview-cw.html) in the *Amazon CloudWatch User Guide*.

For more information about using CloudWatch dashboards and configuring permissions, see [Using Amazon CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html) and [Sharing CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-dashboard-sharing.html) in the *Amazon CloudWatch User Guide*.

## Setting alarms, triggering actions, and using anomaly detection
<a name="s3-tables-storage-lens-cloudwatch-monitoring-alarms"></a>

You can configure CloudWatch alarms that watch Amazon S3 Storage Lens for Tables metrics in CloudWatch and take action when a threshold is breached.

You can also enable anomaly detection to continuously analyze your metrics, determine normal baselines, and surface anomalies. You can create an anomaly detection alarm based on a metric's expected value.

For more information and examples, see [Using Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) and [Creating an alarm from a metric on a graph](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create_alarm_metric_graph.html) in the *Amazon CloudWatch User Guide*.

## Filtering metrics using dimensions
<a name="s3-tables-storage-lens-cloudwatch-monitoring-dimensions"></a>

You can use dimensions to filter Amazon S3 Storage Lens for Tables metrics in the CloudWatch console. For example, you can filter by `configuration_id`, `aws_account_number`, `aws_region`, `table_bucket_name`, and more.

Amazon S3 Storage Lens for Tables supports multiple dashboard configurations per account. This means that different configurations can include the same table bucket. When these metrics are published to CloudWatch, the table bucket will have duplicate metrics within CloudWatch. To view metrics only for a specific configuration in CloudWatch, you can use the `configuration_id` dimension. When you filter by `configuration_id`, you see only the metrics that are associated with the configuration that you identify.

For more information about filtering by configuration ID, see [Searching for available metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/finding_metrics_with_cloudwatch.html) in the *Amazon CloudWatch User Guide*.

## Calculating new metrics with metric math
<a name="s3-tables-storage-lens-cloudwatch-monitoring-metric-math"></a>

You can use metric math to query multiple Amazon S3 Storage Lens for Tables metrics and use math expressions to create new time series based on these metrics.

For more information, see [Using metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) in the *Amazon CloudWatch User Guide*.