

# CloudWatch pipelines configuration for Forescout NAC

The Forescout NAC setup on AWS reads log data from Amazon S3 buckets using Amazon SQS notifications for new object events.

## YAML configuration
<a name="forescout-nac-yaml-configuration"></a>

Replace each `<<value>>` placeholder with your own value. The `<<...>>` markers must not appear in your final configuration.

```yaml
pipeline:
  source:
    s3:
      data_source_name: forescout_nac
      notification_type: sqs
      compression: gzip
      codec:
        newline:
      sqs:
        queue_url: <<https://sqs.<region>.amazonaws.com/<account-id>/<queue-name>>>
      aws:
        region: <<region>>
        sts_role_arn: <<arn:aws:iam::<account-id>:role/<role-name>>>
  processor:
    - ocsf:
        version: "1.5"
        mapping_version: 1.5.0
        schema:
          forescout_nac: null
  sink:
    - cloudwatch_logs:
        log_group: <</aws/cloudwatch/pipelines/forescout-nac>>
```

## Source parameters
<a name="forescout-nac-source-parameters"></a>Parameters

`notification_type` (required)  
Specifies the notification mechanism. Must be `sqs`.

`data_source_name` (required)  
Identifies the data source. Must be `forescout_nac`.

`aws.region` (required)  
The AWS Region where the Amazon S3 bucket and Amazon SQS queue are located.

`aws.sts_role_arn` (required)  
The ARN of the IAM role to assume for accessing Amazon S3 and Amazon SQS.

`codec` (required)  
Codec configuration for parsing Amazon S3 objects. Use `newline` for headerless syslog, which has one event per line.

`compression` (optional)  
Compression type of Amazon S3 objects. Valid values: `none`, `gzip`, `snappy`, `zstd`, `automatic`. Default: `none`. Set this to `gzip` (or `automatic`) to match the Fluent Bit gzip output shown in this topic.

`sqs.queue_url` (required)  
The Amazon SQS queue URL that receives Amazon S3 event notifications.

## Sink parameters
<a name="forescout-nac-sink-parameters"></a>

The sink delivers processed events to a CloudWatch Logs log group. Set `log_group` to the name of your destination log group, for example, `/aws/cloudwatch/pipelines/forescout-nac`. For complete configuration options, see the [CloudWatch Logs sink](pipeline-sinks.md#cloudwatch-logs-sink).

## Processor parameters
<a name="forescout-nac-processor-parameters"></a>

The processor transforms ingested events into OCSF format using the `forescout_nac` schema key. Set `schema.forescout_nac` to `null`. The presence of the key activates the Forescout NAC schema mapping. Set `version` to `"1.5"` and `mapping_version` to `1.5.0`. For the full parameter reference, see the [OCSF processor](parser-processors.md#ocsf-processor).

## Known platform limitations
<a name="forescout-nac-limitations"></a>


| Limitation | Details | Impact | 
| --- | --- | --- | 
| No native Amazon S3 export | Forescout NAC doesn't natively export logs to Amazon S3. It requires syslog forwarding, a collector, and Fluent Bit. | You must deploy and manage a syslog receiver with Fluent Bit for log delivery. | 
| Headerless syslog format | Forescout emits syslog without a <PRI> prefix. The parser doesn't support RFC 5424 or BSD priority headers. | Enabling a standard syslog header causes parse failures. | 
| Unrecognized events pass through | Syslog lines that don't match a known event pattern are classified as generic and forwarded without OCSF transformation. | Custom or unmapped events arrive in their original format. | 

## Troubleshooting
<a name="forescout-nac-troubleshooting"></a>


| Error | Likely cause | Resolution or connector behavior | 
| --- | --- | --- | 
| No data appears in the log group. | The CloudWatch Logs resource policy was not added within 5 minutes of pipeline creation. | Delete and recreate the pipeline, and then immediately add the CloudWatch Logs resource policy. | 
| Amazon S3 objects are not processed. | Amazon SQS event notifications are not configured. | Verify that the Amazon S3 bucket has s3:ObjectCreated:\* event notifications that point to the Amazon SQS queue. | 
| Parse errors in logs | The codec or compression setting doesn't match the files. | Make sure that codec: newline and compression: gzip match the actual Fluent Bit output format. | 
| Logs never reach Amazon S3 | The Fluent Bit Tag and Match values don't match. | Make the [INPUT] Tag and [OUTPUT] Match values identical, for example, forescout-nac.\*. | 
| Malformed or rejected events | Syslog is sent with an RFC 5424 or BSD <PRI> header. | Configure Forescout to emit the headerless format <ISO8601\_TIMESTAMP> <HOSTNAME> <APP[PID]>: <MESSAGE\_BODY>. | 
| Missing events under load | UDP transport is used. | Switch the Forescout syslog transport from UDP to TCP or TCP\+TLS. | 
| Fluent Bit upload failures | The IAM permissions or bucket policy are incorrect. | Verify that the IAM identity that Fluent Bit uses has s3:PutObject permission on the target bucket and prefix. | 

### Only some event types appear
<a name="forescout-nac-troubleshooting-event-types"></a>
+ Confirm that all required event categories (User Operations, Application Status, and Policy Configuration) are enabled in the Forescout Syslog Plugin configuration.

### Duplicate events in CloudWatch Logs
<a name="forescout-nac-troubleshooting-duplicates"></a>
+ Make sure that only one Fluent Bit instance tails the same log files.
+ Verify that the Fluent Bit checkpoint database (the `DB` parameter) persists across restarts.
+ Confirm that Amazon S3 event notifications are not delivered to multiple queues.