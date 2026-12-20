

# Amazon Data Firehose Snowflake as a destination end of support

**Important**  
End of support notice: Snowflake as a destination in Amazon Data Firehose (Firehose) will no longer be available to new customers starting January 14, 2027. Existing customers can continue to use Snowflake as a destination in Firehose until December 15, 2027. After December 15, 2027, customers will no longer be able to use Snowflake as a destination in Firehose.

## Overview
<a name="firehose-snowflake-eos-overview"></a>

We will end support for Snowflake as a destination in Amazon Data Firehose (Firehose), effective December 15, 2027. Snowflake now offers native streaming ingestion with buffering, retries, and schema evolution through their Snowpipe Streaming SDK, so you can deliver data to Snowflake directly. This change applies only to Snowflake as a destination in Firehose. All other Firehose sources, destinations, and features are not affected.

## How to find your Firehose streams with Snowflake as a destination
<a name="firehose-snowflake-eos-find-streams"></a>

Check each AWS Region where you use Firehose. In the Firehose console, check the Destination column for Snowflake. With the AWS CLI, run [list-delivery-streams](https://docs.aws.amazon.com/cli/latest/reference/firehose/list-delivery-streams.html), then run [describe-delivery-stream](https://docs.aws.amazon.com/cli/latest/reference/firehose/describe-delivery-stream.html) on each stream and look for [SnowflakeDestinationDescription](https://docs.aws.amazon.com/firehose/latest/APIReference/API_SnowflakeDestinationDescription.html).

## Alternatives to Snowflake as a destination in Firehose
<a name="firehose-snowflake-eos-alternatives"></a>

The alternative you choose depends on how data reaches your Firehose stream today.


| How data reaches Firehose today | How to identify it | Alternatives | 
| --- | --- | --- | 
| Your application directly calls the Firehose `PutRecord` or `PutRecordBatch` API. | The stream source is Direct PUT, and your application code calls Firehose. | The Snowpipe Streaming software development kit (SDK), or the Snowpipe Streaming REST API for short-lived compute. See section on ‘Your application directly writes to Firehose’. | 
| A KDS stream. | The stream source is a KDS stream. | Multiple alternatives, chosen based on latency and transformation requirements. See section on ‘A KDS stream is your Firehose source.’ | 
| Another AWS or Amazon service, such as Amazon EventBridge or Amazon Simple Notification Service (Amazon SNS). | The stream source is Direct PUT, and an AWS or Amazon service lists the Firehose stream as a target. | Change the service target. See ‘An AWS or Amazon service writes to Firehose’. | 

### Your application directly writes to Firehose
<a name="firehose-snowflake-eos-alt-direct"></a>

Replace the Firehose API calls in your application with the Snowpipe Streaming SDK. Your application writes rows directly to your Snowflake tables. The SDK keeps channels open for the life of your application, so use it in long-running applications, such as Amazon ECS services or applications on Amazon EC2 or Amazon EKS. For short-lived or event-driven compute, such as AWS Lambda functions, scheduled Amazon ECS tasks, or AWS Batch jobs, use the Snowpipe Streaming REST API.

### A KDS stream is your Firehose source
<a name="firehose-snowflake-eos-alt-kds"></a>

There are multiple alternatives to read from your existing KDS stream, so your producers do not change. The following table compares them.


| Alternative | How it works | Latency | Change required | Use when | 
| --- | --- | --- | --- | --- | 
| KDS data delivery: S3 bucket | KDS writes records to an S3 general purpose bucket using [Kinesis Data Streams data delivery](https://docs.aws.amazon.com/streams/latest/dev/data-delivery.html). [Snowpipe auto-ingest](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3) loads each new file into Snowflake. Data delivery does not transform records. | Minutes. Data delivery writes files on a configurable interval, and Snowpipe auto-ingest loads each file after it lands. | Configuration. If your stream uses provisioned [capacity mode](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html), switch it to on-demand. | Your workload accepts minutes of latency, and you want AWS-managed delivery that scales with your stream's throughput. | 
| KDS data delivery: S3 Tables | KDS writes records as Apache Iceberg tables in [S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html) (streaming tables) using [Kinesis Data Streams data delivery](https://docs.aws.amazon.com/streams/latest/dev/data-delivery.html). Amazon Athena, Amazon Redshift, Apache Spark, and [Snowflake](https://docs.snowflake.com/en/user-guide/tables-iceberg) query these tables in place. Data delivery does not transform records. | Minutes. Data delivery writes to the tables on a configurable interval, and query engines read them in place. | Configuration, plus a schema in [AWS Glue Schema Registry](https://docs.aws.amazon.com/glue/latest/dg/schema-registry.html). If your stream uses provisioned [capacity mode](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html), switch it to on-demand. | You want your data on AWS for more than one query engine. Snowflake reads these tables but does not write to them. | 
| Lambda with the Snowpipe Streaming REST API | An [event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html) invokes a Lambda function that reads your stream, transforms records, and sends them to Snowflake through the [Snowpipe Streaming REST API](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-rest-api). | Seconds, plus your event source mapping batching window. | A Lambda function | You need custom transformations and want no servers to manage. | 
| KCL application with the Snowpipe Streaming SDK | An application that you build with the [Kinesis Client Library (KCL)](https://docs.aws.amazon.com/streams/latest/dev/kcl.html) reads your stream, transforms records, and writes them to Snowflake with the [Snowpipe Streaming SDK](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/data-load-snowpipe-streaming-overview). The application runs on [AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html), and Amazon ECS [service auto scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html) adds tasks when the application falls behind the stream. | Seconds | A custom application | You need control over transformations, retries, and error handling, at high throughput. | 
| Snowflake Openflow Connector for Amazon Kinesis Data Streams | A Snowflake-managed [Openflow connector](https://docs.snowflake.com/en/user-guide/data-integration/openflow/connectors/kinesis/about) reads your stream and writes to Snowflake. It includes a dead-letter queue (DLQ), schema evolution, and inline transformations. | Near real-time. The connector writes through Snowpipe Streaming. | Configuration | You want Snowflake-managed, near real-time ingestion without code changes. The connector runs on a fixed number of nodes, so size it for your peak throughput. | 

Latency depends on your configuration and traffic. We recommend testing with representative traffic before you cut over.

### An AWS or Amazon service writes to Firehose
<a name="firehose-snowflake-eos-alt-service"></a>

Your Firehose stream uses Direct PUT as its source, but another AWS or Amazon service sends the data to the stream. Examples include Amazon EventBridge, Amazon SNS, and Amazon CloudWatch Logs.


| Source service | Migration path | 
| --- | --- | 
| [EventBridge rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-targets.html), [EventBridge Pipes](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes-event-target.html), [AWS IoT Core rules](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rule-actions.html) | Change the target to a KDS stream, then use [data delivery](https://docs.aws.amazon.com/streams/latest/dev/data-delivery.html) or another KDS stream alternative. To transform data in flight, target a Lambda function that calls the [Snowpipe Streaming REST API](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-rest-api). AWS IoT Core rules can also write directly to S3 for [Snowpipe auto-ingest](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3). | 
| [Amazon CloudWatch Logs subscription filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html#DestinationKinesisExample) | Create a Firehose stream with an Amazon S3 destination and turn on [decompression of CloudWatch Logs records](https://docs.aws.amazon.com/firehose/latest/dev/writing-with-cloudwatch-logs-decompression.html). Then load the files with Snowpipe auto-ingest. | 
| [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-event-destinations.html) | Subscribe a Lambda function that calls the Snowpipe Streaming REST API. Or subscribe an Firehose stream with an S3 destination, then load the files with Snowpipe auto-ingest. | 
| [Amazon SES event publishing](https://docs.aws.amazon.com/ses/latest/dg/event-publishing-add-event-destination.html) | Publish events to Amazon EventBridge, then follow the EventBridge path above. | 
| [Amazon Marketing Stream](https://advertising.amazon.com/API/docs/en-us/guides/amazon-marketing-stream/overview) | [Migrate to Amazon Marketing Stream v2](https://advertising.amazon.com/API/docs/en-us/guides/amazon-marketing-stream/v2/migrate-from-v1), which writes Parquet files to your S3 bucket, then load the files with Snowpipe auto-ingest. Version 1 shuts off on June 30, 2027. | 
| [Amazon API Gateway REST API access logging](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-logging-to-kinesis.html) | Create an Firehose stream with an S3 destination, send the service data to that stream, then load the files with Snowpipe auto-ingest. | 

For step-by-step migration instructions for each alternative, see [How to migrate to an alternative](firehose-snowflake-migrate.md).