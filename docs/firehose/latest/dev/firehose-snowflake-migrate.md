

# How to migrate to an alternative

**Important**  
End of support notice: Snowflake as a destination in Amazon Data Firehose (Firehose) will no longer be available to new customers starting January 14, 2027. Existing customers can continue to use Snowflake as a destination in Firehose until December 15, 2027. After December 15, 2027, customers will no longer be able to use Snowflake as a destination in Firehose. For more information and guidance on alternatives, see [Amazon Data Firehose Snowflake as a destination end of support](firehose-snowflake-end-of-support.md).

Each migration has three stages: prepare, build the alternative, then validate and cut over.

## Stage 1: Prepare
<a name="firehose-snowflake-migrate-stage1"></a>

1. Find your Amazon Data Firehose (Firehose) streams with a Snowflake destination. Check each AWS Region where you use Firehose. In the Firehose console, check the Destination column for Snowflake. With the AWS CLI, run [list-delivery-streams](https://docs.aws.amazon.com/cli/latest/reference/firehose/list-delivery-streams.html), then run [describe-delivery-stream](https://docs.aws.amazon.com/cli/latest/reference/firehose/describe-delivery-stream.html) on each stream and look for [SnowflakeDestinationDescription](https://docs.aws.amazon.com/firehose/latest/APIReference/API_SnowflakeDestinationDescription.html).

1. Record your current settings. Record the target database, schema, and table; the Snowflake role and authentication method; the data loading option (JSON keys as columns, or content and metadata columns); and any Lambda function the stream invokes to transform data. Configure the new pipeline to write the same table structure.

## Stage 2: Build the alternative
<a name="firehose-snowflake-migrate-stage2"></a>

Go to the section for your source, then complete the steps for the alternative you chose. Until you finish validation, point the new pipeline at a staging table, or at your existing table with a deduplication key. The code and configuration examples use placeholder names such as `MY_DATABASE` and `my-stream`. Replace them with your own values.

### If your application directly writes to Firehose
<a name="firehose-snowflake-migrate-direct"></a>

**Snowpipe Streaming SDK.** The SDK is available for Java, Python, and Node.js. For the full walkthrough, see [Tutorial: Get started with the Snowpipe Streaming SDK](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-getting-started).

1. **Set up key-pair authentication.** Generate a key pair with OpenSSL, then create a Snowflake user and role, and register the public key on the user. See [Key-pair authentication and key-pair rotation](https://docs.snowflake.com/en/user-guide/key-pair-auth).

1. **Store the private key securely.** Store `rsa_key.p8` in a secrets store such as [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/create_secret.html), and load it when your application starts. Do not package the key with your application code.

1. **Add the SDK to your application.** For Java, add the `com.snowflake:snowpipe-streaming` dependency from [Maven Central](https://central.sonatype.com/artifact/com.snowflake/snowpipe-streaming). For Python, run [pip install snowpipe-streaming](https://pypi.org/project/snowpipe-streaming/). For Node.js, run [npm install snowpipe-streaming](https://www.npmjs.com/package/snowpipe-streaming).

1. **Open channels when your application starts, and keep them open.** Opening a channel for each request adds latency and cost. For how channels work and how many to open, see [Named Channels and exactly-once delivery](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-channels).

1. **Replace each [PutRecord](https://docs.aws.amazon.com/firehose/latest/APIReference/API_PutRecord.html) or [PutRecordBatch](https://docs.aws.amazon.com/firehose/latest/APIReference/API_PutRecordBatch.html) call with an append to the channel.** Pass each record as a native object (for example, a Python dictionary or Java Map), not a JSON string. Map record fields to table columns to match the data loading option you recorded in Stage 1. Pass an offset token that increases with each row, such as a sequence number from your application.

1. **Confirm committed rows.** Use the latest committed offset token that the SDK returns to confirm which rows Snowflake committed. After a restart, resume from that offset token so that rows are not lost or written twice.

   The following Python example replaces a Firehose `PutRecord` call:

   ```python
   # Before: Firehose
   # firehose.put_record(DeliveryStreamName="my-stream", Record={"Data": json.dumps(event)})
   
   # After: Snowpipe Streaming SDK
   from snowflake.ingest.streaming import StreamingIngestClient
   
   client = StreamingIngestClient.from_table(
       client_name="my-app",
       db_name="MY_DATABASE", schema_name="MY_SCHEMA", table_name="MY_TABLE",
       profile_json="profile.json",   # user, account, url, private_key_file, role
   )
   channel, status = client.open_channel("my-app-channel-1")
   
   def send(event, seq):
       channel.append_row(event, str(seq))   # event is a dict, seq increases per row
   
   # On shutdown
   channel.close()
   client.close()
   ```

1. **Move transformation logic.** If your Firehose stream [invokes a Lambda function to transform data](https://docs.aws.amazon.com/firehose/latest/dev/data-transformation.html), move that logic into your application before the append call.

For Lambda functions and other short-lived compute, use the Snowpipe Streaming REST API instead of the SDK. See [Tutorial: Get started with the Snowpipe Streaming REST API](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-rest-tutorial) and [Snowpipe Streaming REST API endpoints](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-rest-api).

### If an Amazon Kinesis Data Streams (KDS) stream is your Firehose source
<a name="firehose-snowflake-migrate-kds"></a>

**Before you start: check the capacity mode.** KDS data delivery to S3 and to S3 Tables requires a stream in on-demand capacity mode. Check the mode in the KDS console, or run [aws kinesis describe-stream-summary](https://docs.aws.amazon.com/cli/latest/reference/kinesis/describe-stream-summary.html). If the stream uses provisioned mode, switch it to on-demand in the console or with the [UpdateStreamMode](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_UpdateStreamMode.html) API. See [Choose the right mode to stream in](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html).

```
aws kinesis describe-stream-summary --stream-name my-stream \
    --query 'StreamDescriptionSummary.StreamModeDetails'
aws kinesis update-stream-mode \
    --stream-arn arn:aws:kinesis:us-east-1:123456789012:stream/my-stream \
    --stream-mode-details StreamMode=ON_DEMAND
```

**KDS data delivery to an S3 bucket, with Snowpipe auto-ingest.** For the full walkthroughs, see [Getting started with S3 general purpose delivery](https://docs.aws.amazon.com/streams/latest/dev/data-delivery-s3-getting-started.html) and [Automate Snowpipe for Amazon S3](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3).

1. **Create the destination.** Create an [S3 general purpose bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html) in the same AWS Region as your stream, and a second S3 location for the dead-letter queue. Create an [IAM service execution role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html) that allows KDS to write to the bucket.

1. **Create the data delivery.** In the KDS console, open your stream and create a data delivery with the bucket as the destination. Or call the [CreateChannel](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_CreateChannel.html) API. Records are delivered in their original format.

   ```json
   {
     "ChannelName": "my-stream-to-s3",
     "StreamConfigurationList": [
       {
         "StreamARN": "arn:aws:kinesis:us-east-1:123456789012:stream/my-stream",
         "RecordConfiguration": { "RecordFormatType": "JSON" }
       }
     ],
     "S3DestinationConfiguration": {
       "DataFreshnessInSeconds": 300,
       "StorageConfiguration": {
         "BucketARN": "arn:aws:s3:::my-delivery-bucket",
         "ExpectedBucketOwner": "123456789012",
         "CompressionType": "GZIP"
       },
       "DeadLetterQueueS3Configuration": {
         "BucketARN": "arn:aws:s3:::my-dlq-bucket",
         "ExpectedBucketOwner": "123456789012"
       }
     },
     "ServiceExecutionRoleARN": "arn:aws:iam::123456789012:role/my-kds-delivery-role"
   }
   ```

1. **Give Snowflake read access to the bucket.** In Snowflake, create a storage integration that uses an IAM role with read access to the bucket, then update the role's trust policy with the IAM user and external ID that Snowflake returns. See [Configure a Snowflake storage integration to access Amazon S3](https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration).

1. **Create the stage and pipe.** Create an [external stage](https://docs.snowflake.com/en/sql-reference/sql/create-stage) for the bucket, and a [pipe with AUTO\_INGEST = TRUE](https://docs.snowflake.com/en/sql-reference/sql/create-pipe) that copies new files into your table.

   ```sql
   CREATE STAGE MY_DATABASE.MY_SCHEMA.my_stage
     URL = 's3://my-delivery-bucket/'
     STORAGE_INTEGRATION = my_s3_integration;
   
   CREATE PIPE MY_DATABASE.MY_SCHEMA.my_pipe
     AUTO_INGEST = TRUE
     AS
     COPY INTO MY_DATABASE.MY_SCHEMA.MY_TABLE
       FROM @MY_DATABASE.MY_SCHEMA.my_stage
       FILE_FORMAT = (TYPE = 'JSON')
       MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;
   
   DESC PIPE MY_DATABASE.MY_SCHEMA.my_pipe;   -- copy the notification_channel value (SQS queue ARN)
   ```

1. **Turn on S3 event notifications.** In the Amazon S3 console, open the bucket, choose Properties, then Event notifications, and create a notification for all object create events. Set the destination to the SQS queue ARN from the `notification_channel` column. For how event notifications work and the console steps, see [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html), [Enabling and configuring event notifications using the Amazon S3 console](https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-to-enable-disable-notification-intro.html), and the Configure event notifications section of [Automate Snowpipe for Amazon S3](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3).

1. **Handle duplicates and transformations.** KDS data delivery delivers records from each shard exactly once, but if your producers retry writes to the stream, the same record can appear twice. If your table needs unique rows, remove duplicates with a [MERGE](https://docs.snowflake.com/en/sql-reference/sql/merge) statement on a record key. Data delivery does not transform records. Move any Firehose transformation logic to your producers, or into Snowflake after load.

**KDS data delivery to S3 Tables.** Use this alternative if you want your data in Apache Iceberg tables on AWS that Snowflake and other query engines can read. See [Streaming tables and S3 delivery for Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/data-delivery.html).

1. **Register your schema.** Register the schema of your records in [AWS Glue Schema Registry](https://docs.aws.amazon.com/glue/latest/dg/schema-registry.html).

1. **Create the destination.** Create an [S3 table bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-buckets-create.html) in the same AWS account and Region as your stream, an S3 bucket for the dead-letter queue (required for this destination), and an IAM service execution role for KDS. Enable the AWS analytics services integration on the table bucket.

1. **Create the data delivery.** In the KDS console, create a data delivery with the table bucket as the destination, or call the [CreateChannel](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_CreateChannel.html) API with S3TablesDestinationConfiguration, the table bucket ARN, namespace, and table name, and the schema ARN from AWS Glue Schema Registry.

1. **Grant Snowflake access in Lake Formation.**

   1. Register your table buckets with Lake Formation

      ```
      aws lakeformation register-resource --resource-arn arn:aws:s3tables:us-east-1:123456789012:bucket/* --with-federation --with-privileged-access
      ```

   1. In the Lake Formation console, turn on **Allow external engines to access data in Amazon S3 locations with full table access**.

   1. Grant the IAM role that Snowflake uses DESCRIBE on the table bucket catalog (123456789012:s3tablescatalog/my-table-bucket), DESCRIBE on the namespace, and SELECT and DESCRIBE on the tables.

1. **Connect Snowflake to the tables.** In Snowflake, create a catalog integration for the AWS Glue Iceberg REST endpoint, then create an Iceberg table in Snowflake for each streaming table. See [Configure a catalog integration for AWS Glue Iceberg REST](https://docs.snowflake.com/en/user-guide/tables-iceberg-configure-catalog-integration-rest-glue) and [CREATE ICEBERG TABLE (Iceberg REST catalog)](https://docs.snowflake.com/en/sql-reference/sql/create-iceberg-table-rest).

   ```sql
   CREATE CATALOG INTEGRATION glue_rest_catalog_int
     CATALOG_SOURCE = ICEBERG_REST
     TABLE_FORMAT = ICEBERG
     CATALOG_NAMESPACE = 'my_namespace'
     REST_CONFIG = (
       CATALOG_URI = 'https://glue.us-east-1.amazonaws.com/iceberg'
       CATALOG_API_TYPE = AWS_GLUE
       CATALOG_NAME = '123456789012:s3tablescatalog/my-table-bucket'
       ACCESS_DELEGATION_MODE = VENDED_CREDENTIALS )
     REST_AUTHENTICATION = (
       TYPE = SIGV4
       SIGV4_IAM_ROLE = 'arn:aws:iam::123456789012:role/my-snowflake-glue-role'
       SIGV4_SIGNING_REGION = 'us-east-1' )
     ENABLED = TRUE;
   ```

1. **Update downstream queries.** Point queries, views, and jobs at the Iceberg tables. Your historical data stays in your existing Snowflake tables. To query both, create a view that combines them. Snowflake reads these tables but does not write to them.

**Lambda with the Snowpipe Streaming REST API.** See [Process Amazon Kinesis Data Streams records with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-create.html) and [Tutorial: Get started with the Snowpipe Streaming REST API](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-rest-tutorial).

1. **Store the private key.** Set up key-pair authentication as described in step 1 of the Snowpipe Streaming SDK section, then store the private key in [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/create_secret.html).

1. **Create the Lambda function.** The function reads the key from Secrets Manager, generates a JSON Web Token (JWT), and exchanges it for a scoped token for your account's ingest host. Cache the token outside the handler so warm invocations reuse it. For each batch, decode each Kinesis record from base64, apply your transformation logic, and send the records as newline-delimited JSON (NDJSON) to the table's Elastic Channel endpoint. Keep each request under 4 MB, and compress it with gzip or zstd. Pass a request ID with each batch, and reuse it with an incremented retry count when you retry the batch. Move logic from your current Firehose transformation function into this function. Give the function's execution role the [AWSLambdaKinesisExecutionRole](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSLambdaKinesisExecutionRole.html) managed policy and read access to the secret.

1. **Create the event source mapping.** Create an [event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-create.html) from your stream to the function, so that Lambda reads from the stream and invokes the function. Set the batch size and batching window to meet your latency target. By default, Lambda runs one invocation per shard. To raise throughput, set the parallelization factor up to 10. See [Lambda parameters for Kinesis Data Streams event source mappings](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-parameters.html).

1. **Configure error handling.** Turn on partial batch responses so that the function retries only the records that failed, split batches on error, and set a maximum retry count. To avoid losing records that still fail after retries, configure the event source mapping to send details about the failed batch to an Amazon SQS queue, Amazon SNS topic, or Amazon S3 bucket. See [Configuring partial batch response](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-batchfailurereporting.html) and [Retain discarded batch records](https://docs.aws.amazon.com/lambda/latest/dg/kinesis-on-failure-destination.html).

   ```
   aws lambda create-event-source-mapping \
       --function-name my-snowflake-writer \
       --event-source-arn arn:aws:kinesis:us-east-1:123456789012:stream/my-stream \
       --starting-position LATEST \
       --batch-size 500 --maximum-batching-window-in-seconds 5 \
       --parallelization-factor 2 \
       --function-response-types ReportBatchItemFailures \
       --bisect-batch-on-function-error \
       --maximum-retry-attempts 5 \
       --destination-config '{"OnFailure":{"Destination":"arn:aws:sqs:us-east-1:123456789012:my-failed-batches"}}'
   ```

**KCL application with the Snowpipe Streaming SDK.** See [Use Kinesis Client Library](https://docs.aws.amazon.com/streams/latest/dev/kcl.html) and [Develop consumers with KCL in Java](https://docs.aws.amazon.com/streams/latest/dev/develop-kcl-consumers-java.html).

1. **Build the consumer.** Build a [KCL 3.x](https://github.com/awslabs/amazon-kinesis-client) consumer in Java. When KCL assigns a shard to a worker, open a Snowpipe Streaming channel for that shard, and append each record with the shard's sequence number as the offset token. Move logic from your current Firehose transformation function into the consumer.

1. **Checkpoint after commit.** Checkpoint each shard in KCL only after Snowflake confirms the commit through the offset token. This order prevents data loss when a worker restarts.

1. **Handle failed records.** Send records that fail to a dead-letter queue that you manage, such as an S3 bucket or an Amazon SQS queue.

1. **Run the consumer.** Run it as an Amazon ECS service on [AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html). Grant the task role read access to the stream, and access to Amazon CloudWatch and to the Amazon DynamoDB tables that KCL creates for leases and metadata.

1. **Scale the consumer.** Configure [Amazon ECS service auto scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html) on the stream's GetRecords.IteratorAgeMilliseconds metric. Each shard goes to one worker, so tasks beyond your shard count stay idle.

**Snowflake Openflow Connector for Amazon Kinesis Data Streams.** See [Openflow Connector for Amazon Kinesis Data Streams](https://docs.snowflake.com/en/user-guide/data-integration/openflow/connectors/kinesis/about) and [Set up Openflow Connector for Amazon Kinesis Data Streams](https://docs.snowflake.com/en/user-guide/data-integration/openflow/connectors/kinesis/setup).

1. **Set up Openflow.** In Snowflake, set up an Openflow deployment, either [bring your own cloud (BYOC)](https://docs.snowflake.com/en/user-guide/data-integration/openflow/setup-openflow-byoc) or [Snowflake-managed](https://docs.snowflake.com/en/user-guide/data-integration/openflow/setup-openflow-spcs), and create a runtime. The connector does not scale automatically, so set the node size and node count for your peak throughput. One connector reads from one stream.

1. **Grant AWS access.** In AWS, create an IAM user for the connector with read access to the stream (kinesis:DescribeStream, kinesis:GetRecords, kinesis:GetShardIterator, kinesis:ListShards, and related actions), and access to the DynamoDB table that the connector uses for checkpoints. The [setup guide](https://docs.snowflake.com/en/user-guide/data-integration/openflow/connectors/kinesis/setup) lists the full IAM policy. For Snowflake-managed deployments, allow the required Kinesis and DynamoDB domains.

1. **Configure the connector.** Add the Kinesis connector to the runtime. Set the stream name, AWS Region, credentials, and the destination database, schema, and table. These must already exist in Snowflake.

1. **Handle failures and transformations.** Configure the dead-letter queue. Move logic from your current Firehose transformation function into connector transformations, or into Snowflake after load.

1. **Start and monitor.** Enable all controller services, start the connector, and monitor its consumer lag. If the connector stops for longer than the stream's retention period, it does not load expired records.

### If an AWS or Amazon service writes to Firehose
<a name="firehose-snowflake-migrate-service"></a>

Find your service below and complete its steps. Keep the Firehose target in place until Stage 3, so that both pipelines run in parallel.

**EventBridge rules, EventBridge Pipes, and AWS IoT Core rules**

1. **Create a KDS stream** in on-demand capacity mode.

1. **Build the alternative on the stream.** Follow the steps in If a KDS stream is your Firehose source.

1. **Add the stream as a target next to the Firehose target.**

   1. **EventBridge rule:** A rule allows up to five targets. Set the target input path to $.detail, so that each record contains only your event data. See [Kinesis stream target](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-custom-bus-target-kinesis.html).

   1. **EventBridge pipe:** A pipe has one target, so create a second pipe from the same source. This works for Kinesis and DynamoDB stream sources. For an Amazon SQS source, two pipes share the messages, so a second pipe does not give you a parallel run. Set an input template on the target so that each record contains only your event data. See [Amazon EventBridge Pipes](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes.html).

   1. **AWS IoT rule:** A rule accepts more than one action. See [Kinesis Data Streams rule action](https://docs.aws.amazon.com/iot/latest/developerguide/kinesis-rule-action.html).

The following example adds a KDS stream target to an EventBridge rule. Omit --event-bus-name if the rule is on the default event bus.

```
aws events put-targets --rule my-rule --event-bus-name my-bus --targets '[{
    "Id": "kds-target",
    "Arn": "arn:aws:kinesis:us-east-1:123456789012:stream/my-stream",
    "RoleArn": "arn:aws:iam::123456789012:role/my-eventbridge-kinesis-role",
    "InputPath": "$.detail",
    "KinesisParameters": { "PartitionKeyPath": "$.id" } }]'
```

**Amazon CloudWatch Logs subscription filters**

1. **Create an Firehose stream with an Amazon S3 destination,** and turn on decompression of CloudWatch Logs records. See [Decompress CloudWatch Logs](https://docs.aws.amazon.com/firehose/latest/dev/writing-with-cloudwatch-logs-decompression.html).

1. **Set up Snowpipe auto-ingest** on its bucket (steps 3 to 5 of KDS data delivery to an S3 bucket).

1. **Add a subscription filter for the new stream next to the existing one.** A log group allows up to five subscription filters. See [Log group-level subscription filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html).

To transform records in flight, subscribe a Lambda function instead. The function decompresses the records and calls the Snowpipe Streaming REST API.

```
aws logs put-subscription-filter \
    --log-group-name my-log-group \
    --filter-name to-s3-stream \
    --filter-pattern "" \
    --destination-arn arn:aws:firehose:us-east-1:123456789012:deliverystream/my-s3-stream \
    --role-arn arn:aws:iam::123456789012:role/my-cwl-firehose-role
```

**Amazon SNS**

1. **Create a Lambda function that calls the Snowpipe Streaming REST API.** Follow steps 1 and 2 of Lambda with the Snowpipe Streaming REST API, but have the function read records from the SNS message instead of from a Kinesis record.

1. **Subscribe the function to the topic next to the Firehose subscription.** SNS topics accept more than one subscription. See [Subscribe an endpoint to a topic](https://docs.aws.amazon.com/sns/latest/dg/sns-create-subscribe-endpoint-to-topic.html) and [Invoking Lambda functions with Amazon SNS notifications](https://docs.aws.amazon.com/lambda/latest/dg/with-sns.html).

To skip writing code, subscribe an Firehose stream with an Amazon S3 destination instead, and turn on raw message delivery for the subscription. Then set up Snowpipe auto-ingest on its bucket (steps 3 to 5 of KDS data delivery to an S3 bucket). Without raw message delivery, each record is an SNS envelope, and the columns do not load.

**Amazon SES**

1. **Add an EventBridge event destination** to your SES configuration set.

1. **Follow the steps for EventBridge rules** above.

**Amazon Marketing Stream**

1. **Migrate to [Stream v2](https://advertising.amazon.com/API/docs/en-us/guides/amazon-marketing-stream/v2/migrate-from-v1)**, which delivers reporting datasets to your S3 bucket. Run v2 alongside v1 until you validate the data. Version 1 shuts off on June 30, 2027.

1. **Set up Snowpipe auto-ingest** on the v2 bucket with FILE\_FORMAT = (TYPE = 'PARQUET').

**Amazon API Gateway REST API access logging**

1. **Create a [Firehose stream with an Amazon S3 destination](https://docs.aws.amazon.com/firehose/latest/dev/create-destination.html).** The stream name must start with amazon-apigateway-.

1. **Set up Snowpipe auto-ingest** on its bucket (steps 3 to 5 of KDS data delivery to an S3 bucket).

1. **Point the stage's access logging at the new stream.** A stage has one access log destination, so you switch to the new stream instead of running both in parallel.

## Stage 3: Validate and cut over
<a name="firehose-snowflake-migrate-stage3"></a>

1. **Run both pipelines and validate.** Run both pipelines for a period of time that is representative of your workload, including your daily traffic peak. For Direct PUT, have your application write to both Firehose and the new pipeline. Compare record counts, latency, and dead-letter or error output between the two pipelines.

1. **Cut over.** If you validated with a staging table, point the new pipeline at your production table. For Direct PUT, deploy the application change that removes the Firehose API calls. For AWS or Amazon service sources, remove the Firehose target. For KDS stream sources, your producers do not change.

1. **Delete the Firehose stream with the Snowflake destination, and recover failed records.** Delete the stream in the Firehose console or run the AWS CLI [delete-delivery-stream](https://docs.aws.amazon.com/cli/latest/reference/firehose/delete-delivery-stream.html) command. Deleting the stream does not delete its S3 backup bucket. Check the bucket for records that failed delivery and load them into Snowflake.