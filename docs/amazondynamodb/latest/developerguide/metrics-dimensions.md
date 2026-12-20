

# DynamoDB Metrics and dimensions

When you interact with DynamoDB, it sends metrics and dimensions to CloudWatch.

DynamoDB outputs consumed provisioned throughput for one-minute periods. [Auto scaling](AutoScaling.md) triggers when your consumed capacity breaches the configured target utilization for two consecutive minutes. CloudWatch alarms might have a short delay of up to a few minutes before triggering auto scaling. This delay ensures accurate CloudWatch metric evaluation. If the consumed throughput spikes are more than a minute apart, auto scaling might not trigger. Similarly, a scale down event can occur when 15 consecutive data points are lower than the target utilization. In either case, after auto scaling triggers, the [UpdateTable](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_UpdateTable.html) API is invoked. It then takes several minutes to update the provisioned capacity for the table or index. During this period, any requests that exceed the previous provisioned capacity of the tables are throttled.

## Viewing metrics and dimensions
<a name="dynamodb-metrics-dimensions"></a>

CloudWatch displays the following metrics for DynamoDB:

### DynamoDB metrics
<a name="dynamodb-metrics"></a>

**Note**  
Amazon CloudWatch aggregates these metrics at one-minute intervals:  
`ConditionalCheckFailedRequests`
`ConsumedReadCapacityUnits`
`ConsumedWriteCapacityUnits`
`ReadAccountLimitThrottleEvents`
`ReadKeyRangeThroughputThrottleEvents`
`ReadMaxOnDemandThroughputThrottleEvents`
`ReadProvisionedThroughputThrottleEvents`
`ReadThrottleEvents`
`ReturnedBytes`
`ReturnedItemCount`
`ReturnedRecordsCount`
`SuccessfulRequestLatency`
`SystemErrors`
`TimeToLiveDeletedItemCount`
`ThrottledRequests`
`TransactionConflict`
`UserErrors`
`WriteAccountLimitThrottleEvents`
`WriteKeyRangeThroughputThrottleEvents`
`WriteMaxOnDemandThroughputThrottleEvents`
`WriteProvisionedThroughputThrottleEvents`
`WriteThrottleEvents`
`FaultInjectionServiceInducedErrors`
For all other DynamoDB metrics, the aggregation granularity is five minutes.

Not all statistics, such as *Average* or *Sum*, are applicable for every metric. However, all of these values are available through the Amazon DynamoDB console, or by using the CloudWatch console, AWS CLI, or AWS SDKs for all metrics. 

In the following list, each metric has a set of valid statistics that are applicable to that metric.

**Topics**<a name="available-metrics.title"></a>
+ [DynamoDB metrics](#dynamodb-metrics)
+ [AccountMaxReads](#AccountMaxReads)
+ [AccountMaxTableLevelReads](#AccountMaxTableLevelReads)
+ [AccountMaxTableLevelWrites](#AccountMaxTableLevelWrites)
+ [AccountMaxWrites](#AccountMaxWrites)
+ [AccountProvisionedReadCapacityUtilization](#AccountProvisionedReadCapacityUtilization)
+ [AccountProvisionedWriteCapacityUtilization](#AccountProvisionedWriteCapacityUtilization)
+ [AgeOfOldestUnreplicatedRecord](#AgeOfOldestUnreplicatedRecord)
+ [ConditionalCheckFailedRequests](#ConditionalCheckFailedRequests)
+ [ConsumedChangeDataCaptureUnits](#ConsumedChangeDataCaptureUnits)
+ [ConsumedReadCapacityUnits](#ConsumedReadCapacityUnits)
+ [ConsumedWriteCapacityUnits](#ConsumedWriteCapacityUnits)
+ [FailedToReplicateRecordCount](#FailedToReplicateRecordCount)
+ [MaxProvisionedTableReadCapacityUtilization](#MaxProvisionedTableReadCapacityUtilization)
+ [MaxProvisionedTableWriteCapacityUtilization](#MaxProvisionedTableWriteCapacityUtilization)
+ [OnDemandMaxReadRequestUnits](#OnDemandMaxReadRequestUnits)
+ [OnDemandMaxWriteRequestUnits](#OnDemandMaxWriteRequestUnits)
+ [OnlineIndexConsumedWriteCapacity](#OnlineIndexConsumedWriteCapacity)
+ [OnlineIndexPercentageProgress](#OnlineIndexPercentageProgress)
+ [OnlineIndexThrottleEvents](#OnlineIndexThrottleEvents)
+ [PendingReplicationCount](#PendingReplicationCount)
+ [ProvisionedReadCapacityUnits](#ProvisionedReadCapacityUnits)
+ [ProvisionedWriteCapacityUnits](#ProvisionedWriteCapacityUnits)
+ [ReadAccountLimitThrottleEvents](#ReadAccountLimitThrottleEvents)
+ [ReadKeyRangeThroughputThrottleEvents](#ReadKeyRangeThroughputThrottleEvents)
+ [ReadMaxOnDemandThroughputThrottleEvents](#ReadMaxOnDemandThroughputThrottleEvents)
+ [ReadProvisionedThroughputThrottleEvents](#ReadProvisionedThroughputThrottleEvents)
+ [ReadThrottleEvents](#ReadThrottleEvents)
+ [ReplicationLatency](#ReplicationLatency)
+ [ReturnedBytes](#ReturnedBytes)
+ [ReturnedItemCount](#ReturnedItemCount)
+ [ReturnedRecordsCount](#ReturnedRecordsCount)
+ [SuccessfulRequestLatency](#SuccessfulRequestLatency)
+ [SystemErrors](#SystemErrors)
+ [TimeToLiveDeletedItemCount](#TimeToLiveDeletedItemCount)
+ [ThrottledPutRecordCount](#ThrottledPutRecordCount)
+ [ThrottledRequests](#ThrottledRequests)
+ [TransactionConflict](#TransactionConflict)
+ [UserErrors](#UserErrors)
+ [WriteAccountLimitThrottleEvents](#WriteAccountLimitThrottleEvents)
+ [WriteKeyRangeThroughputThrottleEvents](#WriteKeyRangeThroughputThrottleEvents)
+ [WriteMaxOnDemandThroughputThrottleEvents](#WriteMaxOnDemandThroughputThrottleEvents)
+ [WriteProvisionedThroughputThrottleEvents](#WriteProvisionedThroughputThrottleEvents)
+ [WriteThrottleEvents](#WriteThrottleEvents)
+ [Usage metrics](#w2aac39c15c13b7c11)
+ [FaultInjectionServiceInducedErrors](#FaultInjectionServiceInducedErrors)
+ [VectorSearchRequestBytes](#VectorSearchRequestBytes)
+ [VectorWriteRequestBytes](#VectorWriteRequestBytes)

### AccountMaxReads
<a name="AccountMaxReads"></a>

The maximum number of read capacity units that can be used by an account. This limit doesn't apply to on-demand tables or global secondary indexes.

Units: `Count`

Valid Statistics:
+ `Maximum` – The maximum number of read capacity units that can be used by an account.

### AccountMaxTableLevelReads
<a name="AccountMaxTableLevelReads"></a>

The maximum number of read capacity units that can be used by a table or global secondary index of an account. For on-demand tables, this limit caps the maximum read request units a table or a global secondary index can use.

Units: `Count`

Valid Statistics:
+ `Maximum` – The maximum number of read capacity units that can be used by a table or global secondary index of the account.

### AccountMaxTableLevelWrites
<a name="AccountMaxTableLevelWrites"></a>

The maximum number of write capacity units that can be used by a table or global secondary index of an account. For on-demand tables, this limit caps the maximum write request units a table or a global secondary index can use.

Units: `Count`

Valid Statistics:
+ `Maximum` – The maximum number of write capacity units that can be used by a table or global secondary index of the account.

### AccountMaxWrites
<a name="AccountMaxWrites"></a>

The maximum number of write capacity units that can be used by an account. This limit doesn't apply to on-demand tables or global secondary indexes.

Units: `Count`

Valid Statistics:
+ `Maximum` – The maximum number of write capacity units that can be used by an account.

### AccountProvisionedReadCapacityUtilization
<a name="AccountProvisionedReadCapacityUtilization"></a>

The percentage of provisioned read capacity units utilized by an account.

Units: `Percent`

Valid Statistics:
+ `Maximum` – The maximum percentage of provisioned read capacity units utilized by the account.
+ `Minimum` – The minimum percentage of provisioned read capacity units utilized by the account.
+ `Average` – The average percentage of provisioned read capacity units utilized by the account. The metric is published for five-minute intervals. Therefore, if you rapidly adjust the provisioned read capacity units, this statistic might not reflect the true average.

### AccountProvisionedWriteCapacityUtilization
<a name="AccountProvisionedWriteCapacityUtilization"></a>

The percentage of provisioned write capacity units utilized by an account.

Units: `Percent`

Valid Statistics:
+ `Maximum` – The maximum percentage of provisioned write capacity units utilized by the account.
+ `Minimum` – The minimum percentage of provisioned write capacity units utilized by the account.
+ `Average` – The average percentage of provisioned write capacity units utilized by the account. The metric is published for five-minute intervals. Therefore, if you rapidly adjust the provisioned write capacity units, this statistic might not reflect the true average.

### AgeOfOldestUnreplicatedRecord
<a name="AgeOfOldestUnreplicatedRecord"></a>

The elapsed time since a record yet to be replicated to the Kinesis data stream first appeared in the DynamoDB table.

Units: `Milliseconds`

Dimensions: `TableName, DelegatedOperation`

Valid Statistics:
+ `Maximum`.
+ `Minimum`.
+ `Average`.

### ConditionalCheckFailedRequests
<a name="ConditionalCheckFailedRequests"></a>

The number of failed attempts to perform conditional writes. The `PutItem`, `UpdateItem`, and `DeleteItem` operations let you provide a logical condition that must evaluate to true before the operation can proceed. If this condition evaluates to false, `ConditionalCheckFailedRequests` is incremented by one. `ConditionalCheckFailedRequests` is also incremented by one for PartiQL Update and Delete statements where a logical condition is provided and that condition evaluates to false. 

**Note**  
A failed conditional write will result in an HTTP 400 error (Bad Request). These events are reflected in the `ConditionalCheckFailedRequests` metric, but not in the `UserErrors` metric.

Units: `Count`

Dimensions: `TableName`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `SampleCount`
+ `Sum`

### ConsumedChangeDataCaptureUnits
<a name="ConsumedChangeDataCaptureUnits"></a>

The number of consumed change data capture units.

Units: `Count`

Dimensions: `TableName, DelegatedOperation`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`

### ConsumedReadCapacityUnits
<a name="ConsumedReadCapacityUnits"></a>

The number of read capacity units consumed over the specified time period for both provisioned and on-demand capacity, so you can track how much of your throughput is used. You can retrieve the total consumed read capacity for a table and all of its global secondary indexes, or for a particular global secondary index. For more information, see [Read/Write Capacity Mode](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ProvisionedThroughputIntro.html).

The `TableName` dimension returns the `ConsumedReadCapacityUnits` for the table, but not for any global secondary indexes. To view `ConsumedReadCapacityUnits` for a global secondary index, you must specify both `TableName` and `GlobalSecondaryIndexName`.

**Note**  
 This means that short, intense spikes in capacity consumption lasting just a second might not be accurately reflected in the CloudWatch graph, potentially leading to a lower apparent consumption rate for that minute.   
 Use the `Sum` statistic to calculate the consumed throughput. For example, get the `Sum` value over a span of one minute, and divide it by the number of seconds in a minute (60) to calculate the average `ConsumedReadCapacityUnits` per second. You can compare the calculated value to the provisioned throughput value that you provide DynamoDB. 

Units: `Count`

Dimensions: `TableName, GlobalSecondaryIndexName`

Valid Statistics:
+ `Minimum` – The minimum number of read capacity units consumed by any individual request to the table or index.
+ `Maximum` – The maximum number of read capacity units consumed by any individual request to the table or index.
+ `Average` – The average per-request read capacity consumed.
**Note**  
The `Average` value is influenced by periods of inactivity where the sample value will be zero. 
+ `Sum` – The total read capacity units consumed. This is the most useful statistic for the `ConsumedReadCapacityUnits` metric.
+ `SampleCount` – represents the frequency at which the metric is emitted. Even tables with zero traffic will have the `SampleCount` emitted regularly, but the sample values will always be zero.
**Note**  
The `SampleCount` value is influenced by periods of inactivity where the sample value will be zero. 

### ConsumedWriteCapacityUnits
<a name="ConsumedWriteCapacityUnits"></a>

The number of write capacity units consumed over the specified time period for both provisioned and on-demand capacity, so you can track how much of your throughput is used. You can retrieve the total consumed write capacity for a table and all of its global secondary indexes, or for a particular global secondary index. For more information, see [Read/Write Capacity Mode](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ProvisionedThroughputIntro.html).

The `TableName` dimension returns the `ConsumedWriteCapacityUnits` for the table, but not for any global secondary indexes. To view `ConsumedWriteCapacityUnits` for a global secondary index, you must specify both `TableName` and `GlobalSecondaryIndexName`. The `Source` dimension can return either of two values: `Customer` and `GlobalTable`. Replicated writes will have `ConsumedWriteCapacityUnits` with the source `GlobalTable`, but regional table writes will have `ConsumedWriteCapacityUnits` with the source `Customer`.

**Note**  
Use the `Sum` statistic to calculate the consumed throughput. For example, get the `Sum` value over a span of one minute, and divide it by the number of seconds in a minute (60) to calculate the average `ConsumedWriteCapacityUnits` per second (recognizing that this average doesn't highlight any large but brief spikes in write activity that occurred during that minute). You can compare the calculated value to the provisioned throughput value that you provide DynamoDB.

Units: `Count`

Dimensions: `TableName, GlobalSecondaryIndexName, Source`

Valid Statistics: 
+ `Minimum` – The minimum number of write capacity units consumed by any individual request to the table or index.
+ `Maximum` – The maximum number of write capacity units consumed by any individual request to the table or index.
+ `Average` – The average per-request write capacity consumed.
**Note**  
The `Average` value is influenced by periods of inactivity where the sample value will be zero.
+ `Sum` – The total write capacity units consumed. This is the most useful statistic for the `ConsumedWriteCapacityUnits` metric.
+ `SampleCount` – represents the frequency at which the metric is emitted. Even tables with zero traffic will have the `SampleCount` emitted regularly, but the sample values will always be zero.
**Note**  
The `SampleCount` value is influenced by periods of inactivity where the sample value will be zero.

### FailedToReplicateRecordCount
<a name="FailedToReplicateRecordCount"></a>

The number of records that DynamoDB failed to replicate to your Kinesis data stream.

Units: `Count`

Dimensions: `TableName`, `DelegatedOperation`

Valid Statistics:
+ `Sum`

### MaxProvisionedTableReadCapacityUtilization
<a name="MaxProvisionedTableReadCapacityUtilization"></a>

The percentage of provisioned read capacity utilized by the highest provisioned read table or global secondary index of an account.

Units: `Percent`

Valid Statistics:
+ `Maximum` – The maximum percentage of provisioned read capacity units utilized by the highest provisioned read table or global secondary index of an account.
+ `Minimum` – The minimum percentage of provisioned read capacity units utilized by the highest provisioned read table or global secondary index of an account.
+ `Average` – The average percentage of provisioned read capacity units utilized by the highest provisioned read table or global secondary index of the account. The metric is published for five-minute intervals. Therefore, if you rapidly adjust the provisioned read capacity units, this statistic might not reflect the true average.

### MaxProvisionedTableWriteCapacityUtilization
<a name="MaxProvisionedTableWriteCapacityUtilization"></a>

The percentage of provisioned write capacity utilized by the highest provisioned write table or global secondary index of an account.

Units: `Percent`

Valid Statistics:
+ `Maximum` – The maximum percentage of provisioned write capacity units utilized by the highest provisioned write table or global secondary index of an account.
+ `Minimum` – The minimum percentage of provisioned write capacity units utilized by the highest provisioned write table or global secondary index of an account.
+ `Average` – The average percentage of provisioned write capacity units utilized by the highest provisioned write table or global secondary index of the account. The metric is published for five-minute intervals. Therefore, if you rapidly adjust the provisioned write capacity units, this statistic might not reflect the true average.

### OnDemandMaxReadRequestUnits
<a name="OnDemandMaxReadRequestUnits"></a>

The number of specified on-demand read request units for a table or a global secondary index.

To view `OnDemandMaxReadRequestUnits` for a table, you must specify `TableName`. To view `OnDemandMaxReadRequestUnits` for a global secondary index, you must specify both `TableName` and `GlobalSecondaryIndexName`.

Units: Count

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Minimum` – The lowest setting for on-demand read request units. If you use `UpdateTable` to increase read request units, this metric shows the lowest value of on-demand `ReadRequestUnits` during this time period.
+ `Maximum` – The highest setting for on-demand read request units. If you use `UpdateTable` to decrease read request units, this metric shows the highest value of on-demand `ReadRequestUnits` during this time period.
+ `Average` – The average on-demand read request units. The `OnDemandMaxReadRequestUnits` metric is published at five-minute intervals. Therefore, if you rapidly adjust the on-demand read request units, this statistic might not reflect the true average.

### OnDemandMaxWriteRequestUnits
<a name="OnDemandMaxWriteRequestUnits"></a>

The number of specified on-demand write request units for a table or a global secondary index.

To view `OnDemandMaxWriteRequestUnits` for a table, you must specify `TableName`. To view `OnDemandMaxWriteRequestUnits` for a global secondary index, you must specify both `TableName` and `GlobalSecondaryIndexName`.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Minimum` – The lowest setting for on-demand write request units. If you use `UpdateTable` to increase write request units, this metric shows the lowest value of on-demand `WriteRequestUnits` during this time period.
+ `Maximum` – The highest setting for on-demand write request units. If you use `UpdateTable` to decrease write request units, this metric shows the highest value of on-demand `WriteRequestUnits` during this time period.
+ `Average` – The average on-demand write request units. The `OnDemandMaxWriteRequestUnits` metric is published at five-minute intervals. Therefore, if you rapidly adjust the on-demand write request units, this statistic might not reflect the true average.

### OnlineIndexConsumedWriteCapacity
<a name="OnlineIndexConsumedWriteCapacity"></a>

This metric is expected to show 0 during index builds. This metric previously showed the number of write capacity units consumed when adding a new global secondary index to a table.

Units: `Count`

Dimensions: `TableName, GlobalSecondaryIndexName`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `SampleCount`
+ `Sum`

### OnlineIndexPercentageProgress
<a name="OnlineIndexPercentageProgress"></a>

The percentage of completion when a new global secondary index is being added to a table. DynamoDB must first allocate resources for the new index, and then backfill attributes from the table into the index. For large tables, this process might take a long time. You should monitor this statistic to view the relative progress as DynamoDB builds the index.

Units: `Count`

Dimensions: `TableName, GlobalSecondaryIndexName`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `SampleCount`
+ `Sum`

### OnlineIndexThrottleEvents
<a name="OnlineIndexThrottleEvents"></a>

This metric is expected to show 0 during index builds. This metric previously showed the number of write throttle events that occur when adding a new global secondary index to a table. 

Units: `Count`

Dimensions: `TableName, GlobalSecondaryIndexName`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `SampleCount`
+ `Sum`

### PendingReplicationCount
<a name="PendingReplicationCount"></a>

Metric for [Global tables version 2017.11.29 (Legacy)](globaltables.V1.md) (global tables only). The number of item updates that are written to one replica table, but that have not yet been written to another replica in the global table.

Units: `Count` 

Dimensions: `TableName, ReceivingRegion`

Valid Statistics:
+ `Average`
+ `Sample Count`
+ `Sum`

### ProvisionedReadCapacityUnits
<a name="ProvisionedReadCapacityUnits"></a>

The number of provisioned read capacity units for a table or a global secondary index. The `TableName` dimension returns the `ProvisionedReadCapacityUnits` for the table, but not for any global secondary indexes. To view `ProvisionedReadCapacityUnits` for a global secondary index, you must specify both `TableName` and `GlobalSecondaryIndexName`.

Units:`Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Minimum` – The lowest setting for provisioned read capacity. If you use `UpdateTable` to increase read capacity, this metric shows the lowest value of provisioned `ReadCapacityUnits` during this time period.
+ `Maximum` – The highest setting for provisioned read capacity. If you use `UpdateTable` to decrease read capacity, this metric shows the highest value of provisioned `ReadCapacityUnits` during this time period.
+ `Average` – The average provisioned read capacity. The `ProvisionedReadCapacityUnits` metric is published at five-minute intervals. Therefore, if you rapidly adjust the provisioned read capacity units, this statistic might not reflect the true average.

### ProvisionedWriteCapacityUnits
<a name="ProvisionedWriteCapacityUnits"></a>

The number of provisioned write capacity units for a table or a global secondary index.

The `TableName` dimension returns the `ProvisionedWriteCapacityUnits` for the table, but not for any global secondary indexes. To view `ProvisionedWriteCapacityUnits` for a global secondary index, you must specify both `TableName` and `GlobalSecondaryIndexName`.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Minimum` – The lowest setting for provisioned write capacity. If you use `UpdateTable` to increase write capacity, this metric shows the lowest value of provisioned `WriteCapacityUnits` during this time period.
+ `Maximum` – The highest setting for provisioned write capacity. If you use `UpdateTable` to decrease write capacity, this metric shows the highest value of provisioned `WriteCapacityUnits` during this time period.
+ `Average` – The average provisioned write capacity. The `ProvisionedWriteCapacityUnits` metric is published at five-minute intervals. Therefore, if you rapidly adjust the provisioned write capacity units, this statistic might not reflect the true average.

### ReadAccountLimitThrottleEvents
<a name="ReadAccountLimitThrottleEvents"></a>

The number of read requests throttled due to account limits.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Sum` – Total number of throttled events.
+ `SampleCount` – Number of throttling occurrences.
+ `Minimum` – Minimum number of throttled events in any given sample.
+ `Maximum` – Maximum number of throttled events in any given sample.

### ReadKeyRangeThroughputThrottleEvents
<a name="ReadKeyRangeThroughputThrottleEvents"></a>

The number of read requests throttled due to partition limits.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Sum` – Total number of throttled events.
+ `SampleCount` – Number of throttling occurrences.
+ `Minimum` – Minimum number of throttled events in any given sample.
+ `Maximum` – Maximum number of throttled events in any given sample.

### ReadMaxOnDemandThroughputThrottleEvents
<a name="ReadMaxOnDemandThroughputThrottleEvents"></a>

The number of read requests throttled due to on-demand maximum throughput.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Sum` – Total number of throttled events.
+ `SampleCount` – Number of throttling occurrences.
+ `Minimum` – Minimum number of throttled events in any given sample.
+ `Maximum` – Maximum number of throttled events in any given sample.

### ReadProvisionedThroughputThrottleEvents
<a name="ReadProvisionedThroughputThrottleEvents"></a>

The number of read requests throttled due to provisioned throughput limits.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Sum` – Total number of throttled events.
+ `SampleCount` – Number of throttling occurrences.
+ `Minimum` – Minimum number of throttled events in any given sample.
+ `Maximum` – Maximum number of throttled events in any given sample.

### ReadThrottleEvents
<a name="ReadThrottleEvents"></a>

Requests to DynamoDB that exceed the provisioned read capacity units for a table or a global secondary index.

A single request can result in multiple events. For example, a `BatchGetItem` that reads 10 items is processed as 10 `GetItem` events. For each event, `ReadThrottleEvents` is incremented by one if that event is throttled. The `ThrottledRequests` metric for the entire `BatchGetItem` is not incremented unless *all 10* of the `GetItem` events are throttled.

The `TableName` dimension returns the `ReadThrottleEvents` for the table, but not for any global secondary indexes. To view `ReadThrottleEvents` for a global secondary index, you must specify both `TableName` and `GlobalSecondaryIndexName`.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `SampleCount`
+ `Sum`

### ReplicationLatency
<a name="ReplicationLatency"></a>

(This metric is for DynamoDB global tables.) The elapsed time between an updated item appearing in the DynamoDB stream for one replica table, and that item appearing in another replica in the global table.

Units: `Milliseconds` 

Dimensions: `TableName, ReceivingRegion`

Valid Statistics:
+ `Average`
+ `Minimum`
+ `Maximum`

### ReturnedBytes
<a name="ReturnedBytes"></a>

The number of bytes returned by `GetRecords` operations (Amazon DynamoDB Streams) during the specified time period.

Units: `Bytes`

Dimensions: `Operation, StreamLabel, TableName`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `SampleCount`
+ `Sum`

### ReturnedItemCount
<a name="ReturnedItemCount"></a>

The number of items returned by `Query`, `Scan` or `ExecuteStatement` (select) operations during the specified time period.

The number of items *returned* is not necessarily the same as the number of items that were evaluated. For example, suppose that you requested a `Scan` on a table or an index that had 100 items, but specified a `FilterExpression` that narrowed the results so that only 15 items were returned. In this case, the response from `Scan` would contain a `ScanCount` of 100 and a `Count` of 15 returned items.

Units: `Count`

Dimensions: `TableName, Operation`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `SampleCount`
+ `Sum`

### ReturnedRecordsCount
<a name="ReturnedRecordsCount"></a>

The number of stream records returned by `GetRecords` operations (Amazon DynamoDB Streams) during the specified time period.

Units: `Count`

Dimensions: `Operation, StreamLabel, TableName`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `SampleCount`
+ `Sum`

### SuccessfulRequestLatency
<a name="SuccessfulRequestLatency"></a>

The latency of successful requests to DynamoDB or Amazon DynamoDB Streams during the specified time period. `SuccessfulRequestLatency` can provide two different kinds of information:
+ The elapsed time for successful requests (`Minimum`, `Maximum`, `Sum`, `Average`, or `Percentile`).
+ The number of successful requests (`SampleCount`).

`SuccessfulRequestLatency` reflects activity only within DynamoDB or Amazon DynamoDB Streams, and doesn't consider network latency or client-side activity. 

**Note**  
To analyze custom percentile values (such as p99.9), you can manually enter the desired percentile (e.g., p99.9) in the CloudWatch metric statistic field. This allows you to evaluate latency distributions beyond the default percentiles listed in the dropdown.

Units: `Milliseconds` 

Dimensions: `TableName, Operation, OperationType, StreamLabel`

**Note**  
When a `BatchGetItem`, `BatchWriteItem`, or `BatchExecuteStatement` request specifies more than one table, DynamoDB omits the `TableName` dimension from `SuccessfulRequestLatency`. You can't filter latency for these requests by table or by the number of tables in a batch. To view their latency, see the steps later in this section.

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Sum`
+ `Average`
+ `Percentile`
+ `SampleCount`

To view latency for these requests, use the `SuccessfulRequestLatency` metric that doesn't have the `TableName` dimension. For `BatchGetItem` and `BatchWriteItem`, this metric has only the `Operation` dimension. For `BatchExecuteStatement`, it also has the `OperationType` dimension. Requests that specify one table don't appear in it.

In the navigation pane of the CloudWatch console, choose **Metrics, All metrics**, and then choose the **DynamoDB** namespace. Choose the group of metrics that have only the `Operation` dimension, or the `Operation` and `OperationType` dimensions for `BatchExecuteStatement`. Then choose `SuccessfulRequestLatency` for the operation, such as `BatchGetItem`. On the **Graphed metrics** tab, for **Statistic**, choose `Average` or a percentile for latency, or `SampleCount` to count successful requests in each period. For instructions on viewing DynamoDB metrics in the CloudWatch console, see [Viewing metrics in the CloudWatch console](Monitoring-metrics-with-Amazon-CloudWatch.md#Viewing-metrics-in-CloudWatch-console).

The following AWS CLI command gets the average latency and the number of successful `BatchGetItem` requests in 5-minute periods over 24 hours. In the command, replace `{{2026-12-01T00:00:00Z}}` and `{{2026-12-02T00:00:00Z}}` with your own start and end times:

```
aws cloudwatch get-metric-statistics --namespace AWS/DynamoDB \
    --metric-name SuccessfulRequestLatency \
    --dimensions Name=Operation,Value=BatchGetItem \
    --statistics Average SampleCount \
    --start-time {{2026-12-01T00:00:00Z}} --end-time {{2026-12-02T00:00:00Z}} \
    --period 300
```

For `BatchWriteItem` requests, use `Value=BatchWriteItem`. For `BatchExecuteStatement` requests, use `Value=BatchExecuteStatement` and add `Name=OperationType,Value=Read` or `Name=OperationType,Value=Write`.

To see how much capacity each table consumed, use the `ConsumedReadCapacityUnits` or `ConsumedWriteCapacityUnits` metric with the `TableName` dimension and the `Sum` statistic. These metrics include the batch requests together with every other read or write on the table.

### SystemErrors
<a name="SystemErrors"></a>

The requests to DynamoDB or Amazon DynamoDB Streams that generate an HTTP 500 status code during the specified time period. An HTTP 500 usually indicates an internal service error.

**Note**  
When DynamoDB returns a system error (HTTP 500), most AWS SDKs automatically perform a configurable number of retries. If the issue resolves during a retry, your application continues without seeing the error, and you might notice increased client-side perceived latency. If the error persists after all retries, it propagates to your application code. 

**Note**  
The HTTP 500 errors that AWS FIS injects during a fault injection experiment are also counted in `SystemErrors`, in addition to being counted in `FaultInjectionServiceInducedErrors`. As a result, alarms on `SystemErrors` fire while an experiment is running. To distinguish experiment-induced errors from organic service errors, compare `SystemErrors` with `FaultInjectionServiceInducedErrors` for the same period.

Units: `Count`

Dimensions: `TableName, Operation`

**Note**  
DynamoDB publishes `SystemErrors` only on the `TableName` and `Operation` dimension pair. It does not publish this metric on `TableName` alone. A CloudWatch alarm that specifies only the `TableName` dimension never matches data and remains in the `INSUFFICIENT_DATA` state, so specify both `TableName` and `Operation`.

Valid Statistics:
+ `Sum`
+ `SampleCount`

### TimeToLiveDeletedItemCount
<a name="TimeToLiveDeletedItemCount"></a>

The number of items deleted by Time to Live (TTL) during the specified time period. This metric helps you monitor the rate of TTL deletions on your table. 

Units: `Count`

Dimensions: TableName

Valid Statistics:
+ `Sum`

### ThrottledPutRecordCount
<a name="ThrottledPutRecordCount"></a>

The number of records that were throttled by your Kinesis data stream due to insufficient Kinesis Data Streams capacity.

Units: `Count`

Dimensions: TableName, DelegatedOperation

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `SampleCount`

### ThrottledRequests
<a name="ThrottledRequests"></a>

Requests to DynamoDB that exceed the provisioned throughput limits on a resource (such as a table or an index).

`ThrottledRequests` is incremented by one if any event within a request exceeds a provisioned throughput limit. For example, if you update an item in a table with global secondary indexes, there are multiple events—a write to the table, and a write to each index. If one or more of these events are throttled, then `ThrottledRequests` is incremented by one.

**Note**  
In a batch request (`BatchGetItem` or `BatchWriteItem`), `ThrottledRequests` is incremented only if *every* request in the batch is throttled.  
If any individual request within the batch is throttled, one of the following metrics is incremented:  
`ReadThrottleEvents` – For a throttled `GetItem` event within `BatchGetItem`.
`WriteThrottleEvents` – For a throttled `PutItem` or `DeleteItem` event within `BatchWriteItem`.

To gain insight into which event is throttling a request, compare `ThrottledRequests` with the `ReadThrottleEvents` and `WriteThrottleEvents` for the table and its indexes.

**Note**  
A throttled request will result in an HTTP 400 status code. All such events are reflected in the `ThrottledRequests` metric, but not in the `UserErrors` metric.

Units: `Count`

Dimensions: `TableName, Operation`

Valid Statistics:
+ `Sum`
+ `SampleCount`

### TransactionConflict
<a name="TransactionConflict"></a>

Rejected item-level requests due to transactional conflicts between concurrent requests on the same items. For more information, see [Transaction Conflict Handling in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html#transaction-conflict-handling). 

Units: `Count`

Dimensions: `TableName`

Valid Statistics:
+ `Sum` – The number of rejected item-level requests due to transaction conflicts.
**Note**  
If multiple item-level requests within a call to `TransactWriteItems` or `TransactGetItems` were rejected, `Sum` is incremented by one for each item-level `Put`, `Update`, `Delete`, or `Get` request.
+ `SampleCount` – The number of rejected requests due to transaction conflicts.
**Note**  
If multiple item-level requests within a call to `TransactWriteItems` or `TransactGetItems` are rejected, `SampleCount` is only incremented by one.
+ `Min` – The minimum number of rejected item-level requests within a call to `TransactWriteItems`, `TransactGetItems`, `PutItem`, `UpdateItem`, or `DeleteItem`.
+ `Max` – The maximum number of rejected item-level requests within a call to `TransactWriteItems`, `TransactGetItems`, `PutItem`, `UpdateItem`, or `DeleteItem`.
+ `Average` – The average number of rejected item-level requests within a call to `TransactWriteItems`, `TransactGetItems`, `PutItem`, `UpdateItem`, or `DeleteItem`. 

### UserErrors
<a name="UserErrors"></a>

Requests to DynamoDB or Amazon DynamoDB Streams that generate an HTTP 400 status code during the specified time period. An HTTP 400 usually indicates a client-side error, such as an invalid combination of parameters, an attempt to update a nonexistent table, or an incorrect request signature.

 Some examples of exceptions that will log metrics related to `UserErrors` would be: 
+ `ResourceNotFoundException`
+ `ValidationException`
+ `TransactionConflict`

All such events are reflected in the `UserErrors` metric, except for the following:
+ *ProvisionedThroughputExceededException* – See the `ThrottledRequests` metric in this section.
+ *ConditionalCheckFailedException* – See the `ConditionalCheckFailedRequests` metric in this section.

`UserErrors` represents the aggregate of HTTP 400 errors for DynamoDB or Amazon DynamoDB Streams requests for the current AWS Region and the current AWS account.

Units: `Count`

Valid Statistics:
+ `Sum`
+ `SampleCount`

### WriteAccountLimitThrottleEvents
<a name="WriteAccountLimitThrottleEvents"></a>

The number of write requests throttled due to account limits.

Units: `Count`

Dimensions: `TableName`

Valid Statistics:
+ `Sum` – Total number of throttled events.
+ `SampleCount` – Number of throttling occurrences.
+ `Minimum` – Minimum number of throttled events in any given sample.
+ `Maximum` – Maximum number of throttled events in any given sample.

### WriteKeyRangeThroughputThrottleEvents
<a name="WriteKeyRangeThroughputThrottleEvents"></a>

The number of write requests throttled due to partition limits.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Sum` – Total number of throttled events.
+ `SampleCount` – Number of throttling occurrences.
+ `Minimum` – Minimum number of throttled events in any given sample.
+ `Maximum` – Maximum number of throttled events in any given sample.

### WriteMaxOnDemandThroughputThrottleEvents
<a name="WriteMaxOnDemandThroughputThrottleEvents"></a>

The number of write requests throttled due to on-demand maximum throughput.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Sum` – Total number of throttled events.
+ `SampleCount` – Number of throttling occurrences.
+ `Minimum` – Minimum number of throttled events in any given sample.
+ `Maximum` – Maximum number of throttled events in any given sample.

### WriteProvisionedThroughputThrottleEvents
<a name="WriteProvisionedThroughputThrottleEvents"></a>

The number of write requests throttled due to provisioned throughput limits.

Units: `Count`

Dimensions: `TableName`, `GlobalSecondaryIndexName`

Valid Statistics:
+ `Sum` – Total number of throttled events.
+ `SampleCount` – Number of throttling occurrences.
+ `Minimum` – Minimum number of throttled events in any given sample.
+ `Maximum` – Maximum number of throttled events in any given sample.

### WriteThrottleEvents
<a name="WriteThrottleEvents"></a>

Requests to DynamoDB that exceed the provisioned write capacity units for a table or a global secondary index.

A single request can result in multiple events. For example, a `PutItem` request on a table with three global secondary indexes would result in four events—the table write, and each of the three index writes. For each event, the `WriteThrottleEvents` metric is incremented by one if that event is throttled. For single `PutItem` requests, if any of the events are throttled, `ThrottledRequests` is also incremented by one. For `BatchWriteItem`, the `ThrottledRequests` metric for the entire `BatchWriteItem` is not incremented unless all of the individual `PutItem` or `DeleteItem` events are throttled.

The `TableName` dimension returns the `WriteThrottleEvents` for the table, but not for any global secondary indexes. To view `WriteThrottleEvents` for a global secondary index, you must specify both `TableName` and `GlobalSecondaryIndexName`. 

Units: `Count`

Dimensions: `TableName, GlobalSecondaryIndexName`

Valid Statistics:
+ `Sum`
+ `SampleCount`

### Usage metrics
<a name="w2aac39c15c13b7c11"></a>

Usage metrics in CloudWatch allow you to proactively manage usage by visualizing metrics in the CloudWatch console, creating custom dashboards, detecting changes in activity with CloudWatch anomaly detection, and configuring alarms that alert you when usage approaches a threshold.

DynamoDB also integrates these usage metrics with Service Quotas. You can use CloudWatch to manage your account's use of your service quotas. For more information, see [ Visualizing your service quotas and setting alarms ](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Quotas-Visualize-Alarms.html)

**Topics**<a name="ddb-usage-metrics.title"></a>
+ [AccountProvisionedWriteCapacityUnits](#w2aac39c15c13b7c11b9)
+ [AccountProvisionedReadCapacityUnits](#w2aac39c15c13b7c11c11)
+ [TableCount](#w2aac39c15c13b7c11c13)

#### AccountProvisionedWriteCapacityUnits
<a name="w2aac39c15c13b7c11b9"></a>

The sum of write capacity units provisioned for all tables and global secondary indexes of an account.

Units: `Count`

Valid Statistics:
+ `Minimum` – The lowest number of provisioned write capacity units during a time period. 
+ `Maximum` – The highest number of provisioned write capacity units during a time period. 
+ `Average` - The average number provisioned write capacity units account during a time period. 

This metric is published at five-minute intervals. Therefore, if you rapidly adjust the provisioned write capacity units, this statistic might not reflect the true average.

#### AccountProvisionedReadCapacityUnits
<a name="w2aac39c15c13b7c11c11"></a>

The sum of read capacity units provisioned for all tables and global secondary indexes of an account.

Units: `Count`

Valid Statistics:
+ `Minimum` – The lowest number of provisioned read capacity units during a time period. 
+ `Maximum` – The highest number of provisioned read capacity units during a time period.
+ `Average` - The average number provisioned read capacity units account during a time period.

This metric is published at five-minute intervals. Therefore, if you rapidly adjust the provisioned read capacity units, this statistic might not reflect the true average.

#### TableCount
<a name="w2aac39c15c13b7c11c13"></a>

The number of active tables of an account.

Units: `Count`

Valid Statistics:
+ `Minimum` – The lowest number of tables during a time period.
+ `Maximum` – The highest number of tables during a time period.
+ `Average` - The average number tables during a time period. 

### FaultInjectionServiceInducedErrors
<a name="FaultInjectionServiceInducedErrors"></a>

The requests to DynamoDB that generate a simulated HTTP 500 status code during the specified time period and during the catchup as a result of AWS FIS experiment.

**Note**  
These errors are a subset of the `SystemErrors` metric: each error that AWS FIS injects is counted in both `FaultInjectionServiceInducedErrors` and `SystemErrors`. Use this metric to identify how much of `SystemErrors` is due to a fault injection experiment rather than to organic service errors.

Units: `Count`

Dimensions: `TableName`, `Operation`

Valid Statistics:
+ `Sum` 
+ `SampleCount` 

### VectorSearchRequestBytes
<a name="VectorSearchRequestBytes"></a>

The number of bytes processed by `SearchVectors` operations on a vector index over the specified time period. This value scales with the size of the vector data that the search examines and returns, which grows with the number of dimensions in the index.

Units: `Bytes`

Dimensions: `TableName`, `VectorIndexName`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `Sum`
+ `SampleCount`

### VectorWriteRequestBytes
<a name="VectorWriteRequestBytes"></a>

The number of bytes processed by write operations (`PutItem`, `UpdateItem`, `DeleteItem`, `BatchWriteItem`, `TransactWriteItems`) that replicate data to a vector index over the specified time period. This value scales with the size of the data replicated to the index.

Units: `Bytes`

Dimensions: `TableName`, `VectorIndexName`

Valid Statistics:
+ `Minimum`
+ `Maximum`
+ `Average`
+ `Sum`
+ `SampleCount`

## Understanding metrics and dimensions for DynamoDB
<a name="ddb-understanding-metric-dimensions"></a>

The metrics for DynamoDB are qualified by the values for the account, table name, global secondary index name, or operation. You can use the CloudWatch console to retrieve DynamoDB data along any of the dimensions in the table below.

**Topics**<a name="available-metrics.title"></a>
+ [DelegatedOperation](#w2aac39c15c13b9b7)
+ [GlobalSecondaryIndexName](#w2aac39c15c13b9b9)
+ [Operation](#w2aac39c15c13b9c11)
+ [OperationType](#w2aac39c15c13b9c13)
+ [Verb](#w2aac39c15c13b9c15)
+ [ReceivingRegion](#w2aac39c15c13b9c17)
+ [Source](#w2aac39c15c13b9c19)
+ [StreamLabel](#w2aac39c15c13b9c21)
+ [TableName](#w2aac39c15c13b9c23)

### DelegatedOperation
<a name="w2aac39c15c13b9b7"></a>

This dimension limits the data to operations DynamoDB performs on your behalf. The following operations are captured:
+ Change data capture for Kinesis Data Streams.

### GlobalSecondaryIndexName
<a name="w2aac39c15c13b9b9"></a>

This dimension limits the data to a global secondary index on a table. If you specify `GlobalSecondaryIndexName`, you must also specify `TableName`.

### Operation
<a name="w2aac39c15c13b9c11"></a>

This dimension limits the data to one of the following DynamoDB operations:
+ `PutItem`
+ `DeleteItem`
+ `UpdateItem`
+ `GetItem`
+ `BatchGetItem`
+ `Scan`
+ `Query`
+ `BatchWriteItem`
+ `TransactWriteItems`
+ `TransactGetItems`
+ `ExecuteTransaction`
+ `BatchExecuteStatement`
+ `ExecuteStatement`

In addition, you can limit the data to the following Amazon DynamoDB Streams operation:
+ `GetRecords`

### OperationType
<a name="w2aac39c15c13b9c13"></a>

This dimension limits the data to one of the following operation types:
+ `Read`
+ `Write`

This dimension is emitted for `ExecuteTransaction` and `BatchExecuteStatement` requests.

### Verb
<a name="w2aac39c15c13b9c15"></a>

This dimension limits the data to one of the following DynamoDB PartiQL verbs:
+ Insert: `PartiQLInsert`
+ Select: `PartiQLSelect`
+ Update: `PartiQLUpdate`
+ Delete: `PartiQLDelete`

This dimension is emitted for the `ExecuteStatement` operation.

### ReceivingRegion
<a name="w2aac39c15c13b9c17"></a>

This dimension limits the data to a particular AWS region. It is used with metrics originating from replica tables within a DynamoDB global table.

### Source
<a name="w2aac39c15c13b9c19"></a>

DynamoDB emits this dimension for the `ConsumedWriteCapacityUnits` metric and lets you distinguish what drives the write capacity consumption. It can have one of the following values:

`Customer`  
Write capacity consumed by writes that you make directly to the table (including writes to a replica table in a global table).

`GlobalTable`  
Write capacity consumed by global table replication writes that DynamoDB applies to a replica table to keep the replicas in sync.

Use this dimension to separate your own write consumption from global table replication consumption, for example when planning capacity.

### StreamLabel
<a name="w2aac39c15c13b9c21"></a>

This dimension limits the data to a specific stream label. It is used with metrics originating from Amazon DynamoDB Streams `GetRecords` operations.

### TableName
<a name="w2aac39c15c13b9c23"></a>

This dimension limits the data to a specific table. This value can be any table name in the current region and the current AWS account.