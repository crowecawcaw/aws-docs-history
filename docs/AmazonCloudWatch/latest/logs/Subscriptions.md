

# Real-time processing of log data with subscriptions

You can use subscriptions to get access to a real-time feed of log events from CloudWatch Logs and have it delivered to other services such as an Amazon Kinesis stream, an Amazon Data Firehose stream, or AWS Lambda for custom processing, analysis, or loading to other systems. You can also deliver log events directly to an HTTPS endpoint that accepts OpenTelemetry Protocol (OTLP) data, such as a third-party observability platform. When log events are sent to the receiving service, they are compressed with the gzip format. AWS Lambda receives the data base64 encoded in the `awslogs.data` field. Amazon Kinesis Data Streams records contain the gzip bytes; the AWS CLI and AWS Lambda event sources display them base64 encoded. OTLP endpoints receive gzip-compressed OTLP protobuf payloads without base64 encoding.

You can also use CloudWatch Logs centralization to replicate log data from multiple accounts and regions into a central location. For more information, see [Cross-account cross-Region log centralization](CloudWatchLogs_Centralization.md).

To begin subscribing to log events, create the receiving resource, such as a Amazon Kinesis Data Streams stream, where the events will be delivered. A subscription filter defines the filter pattern to use for filtering which log events get delivered to your AWS resource, as well as information about where to send matching log events to. Log events are sent to the receiving resource soon after being ingested, usually less than three minutes.

**Note**  
If a log group with a subscription uses log transformation, the filter pattern is compared to the transformed versions of the log events. For more information, see [Transform logs during ingestion](CloudWatch-Logs-Transformation.md).

You can create subscriptions at the account level and at the log group level. Each account can have one account-level subscription filter per Region. Each log group can have up to five subscription filters associated with it. Subscription filters that send to an OTLP endpoint count toward this limit.

**Note**  
If the destination service returns a retryable error such as a throttling exception or a retryable service exception (HTTP 5xx for example), CloudWatch Logs continues to retry delivery for up to 24 hours. CloudWatch Logs doesn't try to re-deliver if the error is a non-retryable error, such as AccessDeniedException or ResourceNotFoundException. In these cases the subscription filter is disabled for up to 10 minutes, and then CloudWatch Logs retries sending logs to the destination. During this disabled period, logs are skipped.  
For OTLP endpoints, delivery is at-least-once, and CloudWatch Logs retries failed deliveries for up to 24 hours after a log event is ingested. After that, undelivered events are dropped. CloudWatch Logs retries the HTTP status codes 401, 403, 429, 502, 503, and 504, along with timeouts and connection errors. Other responses, including any 3xx redirect (CloudWatch Logs doesn't follow redirects), are non-retryable, and the affected events are dropped. When an endpoint keeps failing or rejects the credential, CloudWatch Logs pauses delivery to that endpoint and keeps the data for retry within the 24-hour window, rather than disabling the subscription filter.

CloudWatch Logs also produces CloudWatch metrics about the forwarding of log events to subscriptions. For more information, see [Monitoring with CloudWatch metrics](CloudWatch-Logs-Monitoring-CloudWatch-Metrics.md).

 You can also use a CloudWatch Logs subscription to stream log data in near real time to an Amazon OpenSearch Service cluster. For more information, see [Streaming CloudWatch Logs data to Amazon OpenSearch Service](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_OpenSearch_Stream.html). 

Subscriptions are supported only for log groups in the Standard log class. For more information about log classes, see [Log classes](CloudWatch_Logs_Log_Classes.md). This requirement applies to subscription filters that send to an OTLP endpoint. These filters also support `applyOnTransformedLogs`.

**Note**  
A subscription filter that sends to an OTLP endpoint has no destination ARN. If you have tools or scripts that read the output of `DescribeSubscriptionFilters` and expect `destinationArn` to always be present, update them to handle filters where it is absent and `otlpDestination` is present instead.

**Note**  
Subscription filters might batch log events to optimize transmission and reduce the amount of calls made to the destination. Batching is not guaranteed but is used when possible.

For batch processing and analysis of log data on a schedule, consider using [Automating log analysis with scheduled queries](ScheduledQueries.md). Scheduled queries run CloudWatch Logs Insights queries automatically and deliver results to destinations such as Amazon S3 buckets or Amazon EventBridge event buses.

**Note**  
Subscription filters ensure at least one time delivery of events, while duplicate events may occasionally occur.

**Topics**
+ [Concepts](subscription-concepts.md)
+ [Log group-level subscription filters](SubscriptionFilters.md)
+ [Account-level subscription filters](SubscriptionFilters-AccountLevel.md)
+ [OpenTelemetry attributes added to exported logs](Subscriptions-otlp-attributes.md)
+ [Cross-account cross-Region subscriptions](CrossAccountSubscriptions.md)
+ [Confused deputy prevention](Subscriptions-confused-deputy.md)
+ [Log recursion prevention](Subscriptions-recursion-prevention.md)