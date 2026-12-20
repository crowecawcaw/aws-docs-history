

# Monitor workloads with Amazon CloudWatch metrics

Amazon EMR on EKS publishes metrics about the job runs and interactive sessions in each of your virtual clusters to Amazon CloudWatch. It publishes them automatically. You don't need to install an agent, turn on a setting, or change any AWS Identity and Access Management (IAM) policies. Amazon EMR on EKS publishes these metrics at no additional charge. Charges apply for CloudWatch alarms. For more information, see [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/).

You can use these metrics to do the following:
+ Build a CloudWatch dashboard that shows job run activity for each virtual cluster.
+ Get notified when job runs fail or when interactive sessions end with errors.
+ Find out when job runs wait in the queue or take a long time to start.
+ Track how long your job runs take.

To find the metrics, see [View metrics](#monitoring-cloudwatch-metrics-view). To set up notifications, see [Create alarms](#monitoring-cloudwatch-metrics-alarms).

## How the metrics are published
<a name="monitoring-cloudwatch-metrics-publishing"></a>

The following list describes where Amazon EMR on EKS publishes the metrics and when they appear.
+ **Namespace** – Amazon EMR on EKS publishes the metrics to the `AWS/EMRContainers` namespace. The metrics are in the AWS account that owns the virtual cluster, in the same AWS Region as the virtual cluster.
+ **Permissions** – Amazon EMR on EKS publishes the metrics for you with the `AWSServiceRoleForAmazonEMRContainers` service-linked role. The `AmazonEMRContainersServiceRolePolicy` managed policy allows this role to call `cloudwatch:PutMetricData` only for the `AWS/EMRContainers` namespace. For more information, see [Using service-linked roles for Amazon EMR on EKS](using-service-linked-roles.md).
+ **Timing** – Data points that count state changes or record times have the timestamp of the minute when the state change happened. Data points for `JobsRunning` and `JobsInQueue` have the time when the snapshot was taken.
+ **Gaps** – Amazon EMR on EKS publishes a data point only when there is activity to report. For example, if no job runs fail in a period, that period has no `JobsFailed` data point.

**Note**  
The metrics in this topic are only in the `AWS/EMRContainers` namespace. Kernel metrics for interactive clients, such as EMR Studio and Jupyter notebooks, are in a separate custom namespace named `EMRContainers`, without the `AWS/` prefix. For those kernel metrics, see [Monitoring interactive endpoints](managed-endpoints-customer-metrics.md).

Every metric has the two dimensions `VirtualClusterId` and `EKSClusterName`. The following table describes them.


**Dimensions for Amazon EMR on EKS metrics**  

| Dimension | Description | 
| --- | --- | 
| VirtualClusterId | The ID of the virtual cluster. | 
| EKSClusterName | The name of the Amazon EKS cluster that the virtual cluster runs on. | 

## Job metrics
<a name="monitoring-cloudwatch-metrics-jobs"></a>

The following table lists the metrics for the job runs in a virtual cluster.


**Job metrics**  

| Metric | Description | Unit | Statistic to use | 
| --- | --- | --- | --- | 
| JobsSubmitted | The number of job runs that changed to the SUBMITTED state. Job runs that are cancelled or that fail before they reach SUBMITTED aren't counted. | Count | Sum | 
| JobsCompleted | The number of job runs that changed to the COMPLETED state. | Count | Sum | 
| JobsFailed | The number of job runs that changed to the FAILED state. | Count | Sum | 
| JobsCancelled | The number of job runs that changed to the CANCELLED state. | Count | Sum | 
| JobsRunning | The number of job runs in the virtual cluster that are running. | Count | Maximum or Average, with a period of five minutes or longer | 
| JobsInQueue | The number of job runs in the virtual cluster that were accepted but haven't started running, such as job runs in the PENDING or SUBMITTED state. | Count | Maximum or Average, with a period of five minutes or longer | 
| JobStartUpDelay | The time from when the job run is created until its first Spark driver pod starts. | Seconds | p50, p90, p99, Average, or Maximum | 
| JobDuration | The time from when the job run is created until it changes to COMPLETED or FAILED. | Seconds | p50, p90, p99, Average, or Maximum | 

When you read the job metrics, keep the following in mind:
+ **State counts** – Each data point for `JobsSubmitted`, `JobsCompleted`, `JobsFailed`, and `JobsCancelled` is the number of job runs that changed to that state during one minute. For example, the `Sum` of `JobsFailed` over a period of one hour is the number of job runs that failed in that hour.
+ **Snapshots** – `JobsRunning` and `JobsInQueue` show how many job runs are in a state at one point in time. Amazon EMR on EKS publishes them at most once every five minutes for each virtual cluster. It doesn't publish a data point when the value is zero.
+ **Times** – `JobStartUpDelay` and `JobDuration` record at most one sample for each job run. Use percentiles to see typical and worst-case times.

## Interactive session metrics
<a name="monitoring-cloudwatch-metrics-sessions"></a>

These metrics count the Spark Connect, Apache Livy, and Jupyter Enterprise Gateway interactive sessions in a virtual cluster that changed state. Each data point is the number of interactive sessions that changed to a state during one minute. Use the `Sum` statistic.

In the metric names, `Created` means that the interactive session changed to the `ACTIVE` state and is ready to use. An interactive session that fails before it becomes active isn't counted as created. It's counted in the metric whose name ends in `TerminatedWithError`.

The following table lists the interactive session metrics.


**Interactive session metrics**  

| Metric | Description | Unit | Statistic to use | 
| --- | --- | --- | --- | 
| SparkConnectEndpointsCreated | The number of Spark Connect interactive sessions that changed to the ACTIVE state. | Count | Sum | 
| SparkConnectEndpointsTerminated | The number of Spark Connect interactive sessions that changed to the TERMINATED state. | Count | Sum | 
| SparkConnectEndpointsTerminatedWithError | The number of Spark Connect interactive sessions that changed to the TERMINATED\_WITH\_ERRORS state. | Count | Sum | 
| LivyEndpointsCreated | The number of Apache Livy interactive sessions that changed to the ACTIVE state. | Count | Sum | 
| LivyEndpointsTerminated | The number of Apache Livy interactive sessions that changed to the TERMINATED state. | Count | Sum | 
| LivyEndpointsTerminatedWithError | The number of Apache Livy interactive sessions that changed to the TERMINATED\_WITH\_ERRORS state. | Count | Sum | 
| JegEndpointsCreated | The number of Jupyter Enterprise Gateway interactive sessions that changed to the ACTIVE state. | Count | Sum | 
| JegEndpointsTerminated | The number of Jupyter Enterprise Gateway interactive sessions that changed to the TERMINATED state. | Count | Sum | 
| JegEndpointsTerminatedWithError | The number of Jupyter Enterprise Gateway interactive sessions that changed to the TERMINATED\_WITH\_ERRORS state. | Count | Sum | 

## View metrics
<a name="monitoring-cloudwatch-metrics-view"></a>

You can view the metrics in the CloudWatch console or with the AWS CLI.

**To view the metrics in the CloudWatch console**

1. Open the [All metrics](https://console.aws.amazon.com/cloudwatch/home#metricsV2:) page of the CloudWatch console.

1. On the **Browse** tab, under **AWS namespaces**, choose the namespace for Amazon EMR on EKS (`AWS/EMRContainers`). Don't choose `EMRContainers` under **Custom namespaces**. That namespace has the kernel metrics for interactive clients.

1. Choose the **EKSClusterName, VirtualClusterId** dimension group.

1. In the list of metrics, select the check box next to each metric that you want to graph. To change the statistic or the period, choose the **Graphed metrics** tab.

To list the metrics for a virtual cluster, run the following AWS CLI command. The output shows each metric with its dimensions.

```shell
aws cloudwatch list-metrics \
    --namespace AWS/EMRContainers \
    --dimensions Name=VirtualClusterId,Value={{virtual-cluster-id}} Name=EKSClusterName,Value={{eks-cluster-name}}
```

The following AWS CLI command gets the number of failed job runs in each five-minute period.

```shell
aws cloudwatch get-metric-statistics \
    --namespace AWS/EMRContainers \
    --metric-name JobsFailed \
    --dimensions Name=VirtualClusterId,Value={{virtual-cluster-id}} Name=EKSClusterName,Value={{eks-cluster-name}} \
    --start-time {{2026-01-01T00:00:00Z}} \
    --end-time {{2026-01-01T12:00:00Z}} \
    --period 300 \
    --statistics Sum
```

In these commands, replace the following values.

{{virtual-cluster-id}}  
The ID of your virtual cluster.

{{eks-cluster-name}}  
The name of the Amazon EKS cluster that the virtual cluster runs on.

{{2026-01-01T00:00:00Z}} and {{2026-01-01T12:00:00Z}}  
The start and end of the time range, in UTC.

To get a percentile, such as the `p90` of `JobStartUpDelay`, replace `--statistics Sum` with `--extended-statistics p90`.

## Create alarms
<a name="monitoring-cloudwatch-metrics-alarms"></a>

A CloudWatch alarm watches a metric and notifies you, for example through an Amazon SNS topic, when the metric crosses a threshold. The following table lists recommended alarms for Amazon EMR on EKS metrics.


**Recommended alarms**  

| Goal | Metric | Statistic | Alarm condition | 
| --- | --- | --- | --- | 
| Get notified when a job run fails | JobsFailed | Sum | Greater than or equal to 1 | 
| Detect a growing job queue | JobsInQueue | Maximum | Greater than a threshold that you choose | 
| Detect slow job startup | JobStartUpDelay | p90 | Greater than your target startup time, in seconds | 
| Detect long-running job runs | JobDuration | p99 | Greater than your expected run time, in seconds | 
| Get notified when an interactive session ends with an error | SparkConnectEndpointsTerminatedWithError, LivyEndpointsTerminatedWithError, or JegEndpointsTerminatedWithError | Sum | Greater than or equal to 1 | 

Choose the period and the number of evaluation periods based on how quickly you need to be notified and how many job runs you run. For `JobsRunning` and `JobsInQueue`, use a period of at least five minutes, because Amazon EMR on EKS publishes them at most once every five minutes. For percentile statistics such as `p90`, use a period long enough to include several job runs.

The following AWS CLI command creates an alarm that notifies an Amazon SNS topic when a job run fails in a virtual cluster. In this example, the alarm uses a five-minute period.

```shell
aws cloudwatch put-metric-alarm \
    --alarm-name {{emr-eks-job-failures}} \
    --namespace AWS/EMRContainers \
    --metric-name JobsFailed \
    --dimensions Name=VirtualClusterId,Value={{virtual-cluster-id}} Name=EKSClusterName,Value={{eks-cluster-name}} \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 1 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions {{sns-topic-arn}}
```

In this command, replace the following values.

{{emr-eks-job-failures}}  
A name for the alarm.

{{virtual-cluster-id}}  
The ID of your virtual cluster.

{{eks-cluster-name}}  
The name of the Amazon EKS cluster that the virtual cluster runs on.

{{sns-topic-arn}}  
The ARN of the Amazon SNS topic to notify.

When you create alarms on these metrics, keep the following in mind:
+ Use `--treat-missing-data notBreaching`. Amazon EMR on EKS doesn't publish a data point for a period with no activity to report.
+ For a percentile alarm, such as the `p90` of `JobStartUpDelay`, use `--extended-statistic p90` instead of `--statistic`.

To create an alarm in the CloudWatch console instead, see [Create a CloudWatch alarm based on a static threshold](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ConsoleAlarms.html) in the *Amazon CloudWatch User Guide*.

## Considerations
<a name="monitoring-cloudwatch-metrics-considerations"></a>

Amazon EMR on EKS delivers the metrics on a best-effort basis, so for an exact record of each job run, use the `ListJobRuns` and `DescribeJobRun` API operations or the `EMR Job Run State Change` events described in [Monitor job runs with Amazon CloudWatch Events](monitoring-cloudwatch-events.md).

For more information about job run states, see [Job run states](emr-eks-jobs-states.md).