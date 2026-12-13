

# Components of a metric

An AWS Elemental Inference *metric*, such as `PutMediaRequestCount`, is a time-ordered set of values that Elemental Inference reports to Amazon CloudWatch. For example, each `PutMedia` request that a feed receives adds one sample with the value 1 to `PutMediaRequestCount` for that feed.

When you retrieve a metric, you specify a *statistic*, a *period*, and a *time range*. CloudWatch returns one *datapoint* for each period in the time range that has samples. For example, you can request `PutMediaRequestCount` for a feed as a sum (the statistic) for a 1-minute period over 10 minutes (the time range). The result has one datapoint for each minute in which the feed received `PutMedia` requests, so it has at most 10 datapoints. A minute without requests has no datapoint, rather than a datapoint with the value 0.

Elemental Inference metrics have a granularity of 1 minute. If you request a period shorter than 1 minute, CloudWatch returns the same values as for a 1-minute period. Datapoints don't appear in CloudWatch as soon as the requests occur, so the most recent minutes can have partial values or no datapoints yet.

Elemental Inference supports all the statistics offered by CloudWatch. However, some statistics aren't useful for Elemental Inference metrics. In the description of metrics later in this chapter, we include the recommended statistics for each metric.

An Elemental Inference metric can have more than one set of dimensions, as listed in the description of each metric later in this chapter. The dimension sets work as follows:
+ With the `Feed` dimension, the metric applies to one feed. The value of `Feed` is the feed ID.
+ Without the `Feed` dimension, the metric applies to all the feeds in your account in the AWS Region.
+ Some metrics also have a `StatusCode`, `Feature`, or `OutputName` dimension, which the description of the metric explains.

To list the Elemental Inference metrics and dimension sets that have recent data in your account, use the CloudWatch `ListMetrics` operation with the `AWS/ElementalInference` namespace. For example, run the following AWS CLI command:

```
aws cloudwatch list-metrics --namespace AWS/ElementalInference
```