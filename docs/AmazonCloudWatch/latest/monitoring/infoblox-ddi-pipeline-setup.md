

# CloudWatch pipelines configuration for Infoblox DDI

The Infoblox DDI setup on AWS reads log data from Amazon S3 buckets using Amazon SQS notifications for new object events.

## YAML configuration
<a name="infoblox-ddi-yaml-configuration"></a>

Replace each `<<value>>` placeholder with your own value. The `<<...>>` markers must not appear in your final configuration.

```yaml
pipeline:
  source:
    s3:
      aws:
        region: <<region>>
        sts_role_arn: <<arn:aws:iam::<account-id>:role/<role-name>>>
      compression: gzip
      codec:
        newline:
      data_source_name: infoblox_ddi
      notification_type: sqs
      sqs:
        queue_url: <<https://sqs.<region>.amazonaws.com/<account-id>/<queue-name>>>
  processor:
    - ocsf:
        version: "1.5"
        mapping_version: 1.5.0
        schema:
          infoblox_ddi: null
  sink:
    - cloudwatch_logs:
        log_group: <</aws/cloudwatch/pipelines/infoblox-ddi>>
```

## Source parameters
<a name="infoblox-ddi-source-parameters"></a>Parameters

`notification_type` (required)  
Specifies the notification mechanism. Must be `sqs` to use Amazon SQS for Amazon S3 event notifications.

`data_source_name` (required)  
Identifies the data source. Value: `infoblox_ddi`.

`aws.region` (required)  
The AWS Region where the Amazon S3 bucket and Amazon SQS queue are located.

`aws.sts_role_arn` (required)  
The ARN of the IAM role to assume for accessing Amazon S3 and Amazon SQS resources.

`codec` (required)  
Codec configuration for parsing Amazon S3 objects. Value: `newline`.

`compression` (optional)  
Compression type of Amazon S3 objects. Valid values: `none`, `gzip`, `snappy`, `zstd`, `automatic`. Default: `none`. Set this to `gzip` (or `automatic`) to match the Fluent Bit gzip output shown in this topic.

`sqs.queue_url` (required)  
The complete Amazon SQS queue URL that receives Amazon S3 bucket notifications.

## Sink parameters
<a name="infoblox-ddi-sink-parameters"></a>

The sink delivers processed events to a CloudWatch Logs log group. Set `log_group` to the name of your destination log group, for example, `/aws/cloudwatch/pipelines/infoblox-ddi`. For complete configuration options, see the [CloudWatch Logs sink](pipeline-sinks.md#cloudwatch-logs-sink).

## Processor parameters
<a name="infoblox-ddi-processor-parameters"></a>

The processor transforms ingested events into OCSF format using the `infoblox_ddi` schema key. Set `schema.infoblox_ddi` to `null`. The presence of the key activates the Infoblox DDI schema mapping. Set `version` to `"1.5"` and `mapping_version` to `1.5.0`. For the full parameter reference, see the [OCSF processor](parser-processors.md#ocsf-processor).

## Known platform limitations
<a name="infoblox-ddi-limitations"></a>


| Limitation | Details | Impact | 
| --- | --- | --- | 
| No native Amazon S3 export | Infoblox NIOS does not natively export logs to Amazon S3. It requires syslog forwarding and Fluent Bit. | You must deploy and manage a syslog receiver with Fluent Bit for log delivery. | 
| DNS query logging not enabled by default | You must explicitly enable DNS query and response logging for each DNS view in Grid DNS Properties. | DNS query events don't appear until you enable logging for each view. | 
| UDP syslog packet loss | UDP transport can lose packets under enterprise DNS load (5,000–50,000\+ queries per second). | TCP or TLS transport is strongly recommended to prevent data loss. | 
| High DNS query volume | Full DNS query and response logging can generate very high volume (5,000–50,000\+ queries per second in large enterprises). | This can increase Amazon S3 storage costs and pipeline processing load. | 
| Single syslog stream | All three syslog categories (Audit, DNS, and DHCP) are delivered as a single syslog stream. | Events are differentiated by parsing logic, not by separate streams. | 

## Troubleshooting
<a name="infoblox-ddi-troubleshooting"></a>


| Error | Likely cause | Resolution or connector behavior | 
| --- | --- | --- | 
| No data appears in the log group. | The pipeline resource policy was not added within 5 minutes of pipeline creation. | Delete and recreate the pipeline, and then immediately add the CloudWatch Logs resource policy. | 
| Amazon S3 objects are not processed. | Amazon SQS event notifications are not configured. | Verify that the Amazon S3 bucket sends "Object Create" event notifications to the Amazon SQS queue. | 
| Parse errors in logs | The codec or compression setting is incorrect. | Verify that the codec (newline) and compression (gzip) values match the format of the log files that Fluent Bit uploads. | 
| No DNS query events | DNS query logging is not enabled on NIOS. | Enable DNS query and response logging for each DNS view in Grid DNS Properties > Logging. | 
| Missing syslog events | UDP transport is used under high DNS load. | Switch the NIOS syslog transport from UDP to TCP or TCP\+TLS for reliable delivery. | 
| Fluent Bit upload failures | The IAM permissions or bucket policy are incorrect. | Verify that the IAM user or role that Fluent Bit uses has s3:PutObject permission on the target bucket. | 

### No events from specific NIOS Grid members
<a name="infoblox-ddi-troubleshooting-grid-members"></a>
+ Verify that each Grid member has the syslog remote target configured. You can apply syslog settings at the Grid level or for each member.
+ Check the NIOS **Monitoring** > **Syslog** tab on the specific member to confirm delivery.
+ Make sure that firewall rules allow network connectivity between the Grid member and the syslog receiver host.

### Only Audit events appear, with no DNS or DHCP events
<a name="infoblox-ddi-troubleshooting-audit-only"></a>
+ Confirm that all three syslog categories (Audit, DNS, and DHCP) are enabled for the remote target.
+ For DNS events, verify that DNS query and response logging is enabled for each DNS view in **Grid DNS Properties** > **Logging**.
+ DHCP events require active DHCP lease activity on the network.

### Duplicate events in CloudWatch Logs
<a name="infoblox-ddi-troubleshooting-duplicates"></a>
+ Make sure that only one Fluent Bit instance tails the same log files.
+ Verify that the Fluent Bit checkpoint database (the `DB` parameter) persists across restarts.
+ Check that Amazon S3 event notifications are not configured on multiple queues.