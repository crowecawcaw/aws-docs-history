

# Monitoring Aurora DSQL with Amazon CloudWatch

Monitor Aurora DSQL using CloudWatch, which collects raw data and processes it into readable, near real-time metrics. CloudWatch keeps these statistics for 15 months, helping you gain better perspective on your web application or service performance. Set alarms to watch for specific thresholds and send notifications or take actions when met. Review the following Usage and Observability metrics available for Aurora DSQL.

For more information, see the [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/). 

For a deeper understanding of the performance and cost of your clusters, see [Monitoring Aurora DSQL clusters with Aurora DSQL Database Insights](dsql-db-insights.md).

## Observability and performance
<a name="observability-performance"></a>

This table outlines observability metrics for Aurora DSQL. It includes metrics for tracking read-only and total transactions to provide overall workload characterization. Actionable metrics like query timeouts and OCC conflict rate are included to help identify performance issues and concurrency conflicts. Session-related metrics, both active and total, offer insights into the current load on the system.


| CloudWatch metric name | Metric | Unit | Description | 
| --- |--- |--- |--- |
| ReadOnlyTransactions | Read-only transactions | none | The number of read-only transactions | 
| TotalTransactions | Total transactions | none | The total number of transactions executed on the system, including read-only transactions. | 
| QueryTimeouts | Query timeouts | none | The number of queries which have timed out due to hitting the maximum transaction time | 
| OccConflicts | OCC conflicts | none | The number of transactions aborted due to key level OCC | 
| CommitLatency | Commit Latency | milliseconds | Time spent by commit phase of query execution (P50) | 
| BytesWritten | Bytes Written | bytes | Bytes written to storage | 
| BytesRead | Bytes Read | bytes | Bytes read from storage | 
| ComputeTime | QP compute time | milliseconds | QP wall clock time | 
| ClusterStorageSize | Cluster Storage Size | bytes | Cluster size | 

Aurora DSQL also publishes the following metrics under the AWS/Usage namespace. Use these metrics to monitor connection attempts and active connection count for your clusters.


| CloudWatch metric name | Type | Resource | ResourceId | Service | Unit | Description | 
| --- |--- |--- |--- |--- |--- |--- |
| ResourceCount | Resource | ClusterConnectionCount | cluster/<cluster-id> | AuroraDSQL | None | The number of active connections for a cluster. | 
| CallCount | API | DbConnectAdmin or DbConnect | cluster/<cluster-id> | AuroraDSQL | None | The number of API calls for database connection operations (DbConnectAdmin or DbConnect). | 

## Usage metrics
<a name="usage-metrics"></a>

 Aurora DSQL measures all request-based activity, such as query processing, reads, and writes, using a single normalized billing unit called Distributed Processing Unit (DPU). 


| CloudWatch metric name | Metric | Dimension: ResourceId | Unit | Description | 
| --- |--- |--- |--- |--- |
| WriteDPU | Write Units | <cluster-id> | DPU | Approximates the write active-use component of your Aurora DSQL cluster DPU usage. | 
| MultiRegionWriteDPU | Multi-Region Write Units | <cluster-id> | DPU | Applicable for Multi-Region clusters: Approximates the multi-Region write active-use component of your Aurora DSQL cluster DPU usage. | 
| ReadDPU | Read Units | <cluster-id> | DPU | Approximates the read active-use component of your Aurora DSQL cluster DPU usage. | 
| ComputeDPU | Compute Units | <cluster-id> | DPU | Approximates the compute active-use component of your Aurora DSQL cluster DPU usage. | 
| StreamDPU | Stream Units | <cluster-id> | DPU | Applicable for clusters with CDC streams: Approximates the CDC streaming active-use component of your Aurora DSQL cluster DPU usage, summed across all streams on the cluster. | 
| AuditDPU | Audit Units | <cluster-id> | DPU | Applicable for clusters with audit logging enabled: Approximates the audit logging active-use component of your Aurora DSQL cluster DPU usage. | 
| TotalDPU | Total Units | <cluster-id> | DPU | Approximates the total active-use component of your Aurora DSQL cluster DPU usage. This is the sum of the write, multi-Region write, read, compute, stream, and audit components. Use the Sum statistic. | 

## CDC stream metrics
<a name="cdc-stream-metrics"></a>

Aurora DSQL publishes the following metrics for change data capture (CDC) streams. These metrics use the `ClusterId` and `StreamId` dimensions, so you can monitor each CDC stream independently. For more information about CDC streams, see [Change data capture (CDC) streams](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/cdc-streams.html).


| CloudWatch metric name | Metric | Unit | Description | 
| --- |--- |--- |--- |
| IsImpaired | Is impaired | none | Indicates whether the stream is impaired. The value is 1 when the stream is in the IMPAIRED state, and 0 when the stream is healthy. Use this metric to create a CloudWatch alarm that notifies you when a stream becomes impaired. | 
| PublishedBytes | Published bytes | bytes | The total number of bytes that Aurora DSQL wrote to the target Kinesis data stream. | 
| PublishedRecords | Published records | none | The number of CDC records that Aurora DSQL wrote to the target Kinesis data stream. | 
| BehindSourceLag | Behind source lag | milliseconds | The delay, in milliseconds, between when a transaction commits in Aurora DSQL and when the CDC system processes the resulting record. A rising value indicates that the CDC pipeline is falling behind the write workload. If lag grows beyond the failure threshold, the stream transitions to FAILED. | 
| BytesStreamed | Bytes streamed | bytes | The total bytes streamed through the CDC pipeline for billing purposes. This metric reflects the data volume used to calculate streaming charges. | 
| StreamDPU | Stream DPU | DPU | The Distributed Processing Units (DPU) consumed by the CDC stream. This metric reflects the processing cost of streaming change data. Aurora DSQL also publishes StreamDPU with only the ClusterId dimension, summed across all streams on the cluster. | 

## Audit logging metrics
<a name="audit-logging-metrics"></a>

Aurora DSQL publishes the following metrics for audit logging in the `AWS/AuroraDSQL` namespace. These metrics use the `ClusterId` dimension. `AuditLogMeteredBytes` and `AuditLogDeliveryNotConfigured` also publish with the `ClusterId` and `DSQLVersion` dimensions. For more information, see [Metrics by cluster version](#cluster-version-metrics). Use the `Sum` statistic. For more information about monitoring audit logging, see [Monitoring audit logging](audit-logging-monitoring.md).


| CloudWatch metric name | Metric | Unit | Description | 
| --- |--- |--- |--- |
| AuditLogRecordsGenerated | Audit log records generated | none | The number of audit records that the cluster generated. | 
| AuditLogRecordsByCategory | Audit log records by category | none | The number of audit records that the cluster generated for each statement class. This metric also uses the Category dimension, whose value is the class of the records, such as READ, WRITE, or DDL. | 
| AuditLogMeteredBytes | Audit log metered bytes | bytes | The number of audit record bytes that Aurora DSQL metered for billing. | 
| AuditLogDeliveryNotConfigured | Audit log delivery not configured | none | The number of transactions that didn't generate audit records because audit log delivery isn't set up for the cluster. | 

## Point-in-time recovery metrics
<a name="pitr-metrics"></a>

Aurora DSQL publishes the following metrics for point-in-time recovery (PITR) in the `AWS/AuroraDSQL` namespace. These metrics use the `ClusterId` dimension. For more information about point-in-time recovery, see [Point-in-time recovery for Amazon Aurora DSQL](point-in-time-recovery.md). For more information about how Aurora DSQL bills PITR storage and restores, see [Point-in-time recovery billing](billing-metering.md#billing-pitr).


| CloudWatch metric name | Metric | Unit | Description | 
| --- |--- |--- |--- |
| PITRStorageBytes | PITR storage bytes | bytes | The PITR storage for the cluster: its cluster storage plus the incremental writes in its current recovery window. | 
| PITRClusterStorageBytes | PITR cluster storage bytes | bytes | The cluster storage part of PITRStorageBytes. | 
| PITRIncrementalStorageBytes | PITR incremental storage bytes | bytes | The incremental writes part of PITRStorageBytes: the writes in the cluster's current recovery window. | 
| RestoreBytes | Restore bytes | bytes | The bytes of data in a cluster restored to a point in time. Aurora DSQL publishes this metric once, on the new cluster. | 

## Metrics by cluster version
<a name="cluster-version-metrics"></a>

Aurora DSQL publishes some cluster metrics with two dimensions: `ClusterId` and `DSQLVersion`. The value of `DSQLVersion` is the name of the cluster version that handled the transaction or connection. For version names, see [Cluster versions in Aurora DSQL](cluster-versions.md).

These metrics are most useful during an upgrade, when your cluster runs two versions at the same time. They show how your workload splits between the versions.

Aurora DSQL also still publishes the same metrics with only the `ClusterId` dimension. Those metrics include all versions, so you can compare each version's share with the cluster total.

The following metrics in the `AWS/AuroraDSQL` namespace have the `DSQLVersion` dimension.


**Metrics with the DSQLVersion dimension**  

| Metric group | Metrics with `DSQLVersion` | 
| --- | --- | 
| Transactions | TotalTransactions, ReadOnlyTransactions, OccConflicts, QueryTimeouts, CommitLatency, ComputeTime, BytesRead, BytesWritten | 
| DPU | ReadDPU, WriteDPU, ComputeDPU, AuditDPU, MultiRegionWriteDPU (multi-Region clusters only) | 
| Audit logging | AuditLogMeteredBytes, AuditLogDeliveryNotConfigured | 
| Connections | ClusterConnectionCount, DbConnectCallCount, DbConnectAdminCallCount | 

Only the metrics in [Metrics with the DSQLVersion dimension](#cluster-version-metrics-table) have the `DSQLVersion` dimension. Aurora DSQL publishes the following metrics at the cluster or stream level only:
+ `StreamDPU` and the other change data capture (CDC) stream metrics in [CDC stream metrics](#cdc-stream-metrics). Aurora DSQL records stream usage for the cluster, not for each version.
+ `TotalDPU` in [Usage metrics](#usage-metrics). This includes `StreamDPU`.
+ `ClusterStorageSize` in [Observability and performance](#observability-performance). All versions share the same stored data.
+ The metrics in [Point-in-time recovery metrics](#pitr-metrics). Aurora DSQL records recovery storage and restores for the cluster, not for each version.
+ `AuditLogRecordsGenerated` and `AuditLogRecordsByCategory` in [Audit logging metrics](#audit-logging-metrics). Aurora DSQL counts audit records for the cluster, not for each version.

The three connection metrics in [Metrics with the DSQLVersion dimension](#cluster-version-metrics-table) count the same activity as connection metrics in the `AWS/Usage` namespace. For the `AWS/Usage` metrics, see [Observability and performance](#observability-performance). The following table maps each `AWS/Usage` metric to its `AWS/AuroraDSQL` name.


**Connection metric names**  

| `AWS/Usage` metric | `AWS/AuroraDSQL` metric with `DSQLVersion` | 
| --- | --- | 
| ResourceCount where Resource is ClusterConnectionCount | ClusterConnectionCount | 
| CallCount where Resource is DbConnect | DbConnectCallCount | 
| CallCount where Resource is DbConnectAdmin | DbConnectAdminCallCount | 

To get the DPU usage of one version, add up the `Sum` statistic of that version's DPU metrics in [Metrics with the DSQLVersion dimension](#cluster-version-metrics-table). For the whole cluster, use `TotalDPU`. For what each DPU metric measures, see [Available DPU metrics](billing-metering.md#billing-available-dpu-metrics).

For how these metrics change during an upgrade, see [Upgrade version metrics](version-upgrade.md#version-upgrade-monitor).

**To view metrics by cluster version in the CloudWatch console**

1. Open the [metrics page of the Amazon CloudWatch console](https://console.aws.amazon.com/cloudwatch/home#metricsV2).

1. On the **Browse** tab, under **AWS namespaces**, choose **AuroraDSQL**, and then choose **ClusterId, DSQLVersion**.

1. Search for your cluster ID, and then choose the metrics to graph. Each row is one metric for one version of one cluster.

The following AWS CLI command gets the hourly transaction count for one version. In the command, replace {{your-cluster-id}}, {{version-name}}, {{start-time}}, and {{end-time}} with your own values.

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/AuroraDSQL \
    --metric-name TotalTransactions \
    --dimensions Name=ClusterId,Value={{your-cluster-id}} \
        Name=DSQLVersion,Value={{version-name}} \
    --statistics Sum \
    --period 3600 \
    --start-time {{start-time}} \
    --end-time {{end-time}}
```

The command uses the following values:

{{your-cluster-id}}  
The ID of your cluster.

{{version-name}}  
The name of the cluster version, as shown in the **Cluster versions** section of the cluster details page.

{{start-time}} and {{end-time}}  
The time range, in ISO 8601 format in UTC, such as `2026-12-14T00:00:00Z`.

For how to use these metrics during an upgrade, see [Upgrade version metrics](version-upgrade.md#version-upgrade-monitor).

## Setting DPU cost alarms
<a name="dpu-cost-alarms"></a>

To get notified when your cluster uses more DPUs than you expect, create a CloudWatch alarm on the `TotalDPU` metric in the `AWS/AuroraDSQL` namespace. Use the `ClusterId` dimension and the `Sum` statistic. Because the alarm evaluates DPU usage over a period, such as one hour, set the threshold as the DPU usage for that period.

To choose an hourly threshold from a monthly DPU budget, use the steps in the following table. Storage has its own charge, so leave it out of your DPU budget.

For example, assume a price of USD $8.00 per 1 million DPUs and a monthly DPU budget of USD $100.00. For the price in your AWS Region, see [Aurora DSQL pricing on the AWS website](https://aws.amazon.com/rds/aurora/dsql/pricing/).


| Step | Calculation | Example | 
| --- |--- |--- |
| 1. Find how many million DPUs your budget covers each month. | Monthly DPU budget ÷ price per 1 million DPUs | 100 ÷ 8 = 12.5 million DPUs | 
| 2. Find the hourly DPUs at 100% of your budget. | Result of step 1 ÷ 730 hours in a month | 12,500,000 ÷ 730 = about 17,123 DPUs | 
| 3. Find the hourly DPUs for an earlier warning, such as at 80% of your budget. | Result of step 2 × 0.8 | 17,123 × 0.8 = about 13,699 DPUs | 

Use the result of step 3 as the hourly threshold for your alarm.

The easiest way to create a DPU cost alarm is to start from the Aurora DSQL console. The console fills in the metric, namespace, and cluster for you.

**To start a DPU cost alarm (Aurora DSQL console)**

1. Open the Aurora DSQL console at [https://console.aws.amazon.com/dsql/](https://console.aws.amazon.com/dsql/).

1. In the list of clusters, select your cluster.

1. On the **Summary** tab, in the **Usage and cost** panel, choose **Create alarm**. CloudWatch opens with the `TotalDPU` metric for your cluster already selected.

You can also start from the CloudWatch console by choosing the metric yourself.

**To choose the metric for a DPU cost alarm (CloudWatch console)**

1. Open the [Alarms page of the Amazon CloudWatch console](https://console.aws.amazon.com/cloudwatch/home#alarmsV2:).

1. Choose **Create alarm**, and then choose **Select metric**.

1. Choose **AuroraDSQL**, then **ClusterId**. Select the `TotalDPU` metric for your cluster, and then choose **Select metric**.

After you start the alarm from either console, configure it.

**To configure the DPU cost alarm (console)**

1. For **Statistic**, choose **Sum**. For **Period**, choose **1 hour**.

1. For **Threshold type**, select **Static**.

1. For **Whenever TotalDPU is**, select **Greater**.

1. For **than**, enter your hourly DPU threshold.

1. Under **Additional configuration**, for **Missing data treatment**, choose **Treat missing data as good (not breaching threshold)**. An idle cluster doesn't publish DPU metrics.

1. Choose **Next**. Choose an Amazon Simple Notification Service (Amazon SNS) topic to notify when the alarm changes state, and then finish creating the alarm.

The following AWS CLI command creates the same alarm. Replace {{your-cluster-id}} with your cluster ID, {{hourly-dpu-threshold}} with your hourly DPU threshold, and {{sns-topic-arn}} with the ARN of your Amazon SNS topic.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name "DSQL-Hourly-DPU-Budget-Warning" \
    --alarm-description "Alert when hourly DPU exceeds 80% of budget" \
    --metric-name TotalDPU \
    --namespace AWS/AuroraDSQL \
    --statistic Sum \
    --period 3600 \
    --evaluation-periods 1 \
    --datapoints-to-alarm 1 \
    --threshold {{hourly-dpu-threshold}} \
    --comparison-operator GreaterThanThreshold \
    --dimensions Name=ClusterId,Value={{your-cluster-id}} \
    --alarm-actions {{sns-topic-arn}} \
    --ok-actions {{sns-topic-arn}} \
    --treat-missing-data notBreaching
```

Keep the following in mind when you set DPU cost alarms:
+ The alarm tracks DPU usage for each period, not your total spend for the month. A short spike can trigger the alarm even if your monthly usage stays within budget. To track month-to-date spend, use [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html).
+ To reduce alarms from short spikes, require more than one breaching data point, such as two out of three evaluation periods.
+ A multi-Region cluster setup has a separate peered cluster in each Region, and each peered cluster reports its own `TotalDPU`. Create one alarm for each peered cluster, in that cluster's Region. DPU prices vary by Region, so set each peer's threshold from the DPU price for that peer's Region, shown on the Aurora DSQL pricing page.
+ If you use CDC streams, `TotalDPU` already includes `StreamDPU`, so your `TotalDPU` alarm covers stream costs. To track the cost of a single stream, you can also create a separate alarm on `StreamDPU`. Aurora DSQL reports `StreamDPU` for each stream with the `ClusterId` and `StreamId` dimensions.

For more information about finding the statements that drive DPU usage, see [Finding high-load queries with Aurora DSQL Database Insights](billing-metering.md#billing-db-insights).