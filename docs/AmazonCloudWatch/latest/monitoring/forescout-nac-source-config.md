

# Source configuration for Forescout NAC

## Supported API and platform versions
<a name="forescout-nac-supported-versions"></a>


| Component | Version | Notes | 
| --- | --- | --- | 
| Forescout CounterACT and Enterprise Manager | 8.x and later | On-premises NAC appliance and Enterprise Manager | 
| Syslog format | Headerless, with no <PRI> prefix | <ISO8601\_TIMESTAMP> <HOSTNAME> <APP[PID]>: <MESSAGE\_BODY> | 
| OCSF Schema | v1.5.0 | Open Cybersecurity Schema Framework mapping | 

## Integrating with Forescout NAC
<a name="forescout-nac-integration-overview"></a>

To integrate Forescout NAC with CloudWatch Logs, you configure both the source and the pipeline. First, set up your Forescout NAC source by configuring syslog forwarding to a syslog collector, uploading to Amazon S3 with Fluent Bit, and configuring Amazon SQS to receive data notifications. Then, configure the CloudWatch pipeline to ingest the data from your source into CloudWatch Logs.

## Prerequisites
<a name="forescout-nac-prerequisites"></a>

Before you begin, make sure you have the following:
+ A deployed and operational Forescout CounterACT appliance or Enterprise Manager.
+ Administrator access to the Forescout console to configure syslog export.
+ A Linux-based syslog receiver host, such as rsyslog or syslog-ng, that is reachable from the Forescout appliance.
+ Fluent Bit installed on the syslog receiver host.
+ IAM credentials or an IAM role that permits Fluent Bit to upload logs to Amazon S3.
+ Network connectivity from the Forescout appliance to the syslog collector on the configured port, for example, TCP 514.
+ An AWS account with permissions to create and manage CloudWatch pipelines. For more information, see [API caller permissions](pipeline-iam-reference.md#api-caller-permissions).
+ An AWS account with permissions to create and manage CloudWatch Logs log groups. For more information, see [CloudWatch Logs API operations and required permissions for actions](permissions-reference-cw.md#cwl-permissions-table).

## Log forwarding
<a name="forescout-nac-log-forwarding"></a>

Forescout NAC exports security events through syslog without a standard `<PRI>` prefix. The Forescout appliance forwards logs to a syslog collector, such as rsyslog or syslog-ng, which writes them to local log files. Fluent Bit then tails those files and uploads them to Amazon S3 for ingestion by CloudWatch pipelines.

```
Forescout appliance -> Syslog (TCP/TLS) -> Syslog collector -> Log files -> Fluent Bit -> Amazon S3 -> Amazon SQS notification -> CloudWatch pipeline -> CloudWatch Logs
```

## Set up Amazon S3, Amazon SQS, Forescout, and Fluent Bit
<a name="forescout-nac-s3-sqs-setup"></a>

1. **Create an Amazon S3 bucket**
   + Create an Amazon S3 bucket to store the Forescout NAC logs.
   + Create the bucket in the same AWS Region as your CloudWatch pipeline.
   + Enable server-side encryption (SSE-S3 or SSE-KMS), and block public access.

1. **Create an Amazon SQS queue**
   + Create an Amazon SQS queue in the same AWS Region as your Amazon S3 bucket.
   + Configure the queue access policy to allow Amazon S3 to send notifications. The following step shows an example policy.

1. **Configure the Amazon SQS queue policy**

   The following example policy allows the bucket to send notifications to the queue:

   ```json
   {
     "Version": "2012-10-17",
     "Id": "AllowS3ToSQS",
     "Statement": [
       {
         "Sid": "AllowS3BucketNotification",
         "Effect": "Allow",
         "Principal": {
           "Service": "s3.amazonaws.com"
         },
         "Action": "sqs:SendMessage",
         "Resource": "arn:aws:sqs:<region>:<account-id>:<queue-name>",
         "Condition": {
           "ArnEquals": {
             "aws:SourceArn": "arn:aws:s3:::<bucket-name>"
           },
           "StringEquals": {
             "aws:SourceAccount": "<account-id>"
           }
         }
       }
     ]
   }
   ```

1. **Connect the Amazon S3 bucket to Amazon SQS**

   1. In the [Buckets page of the Amazon S3 console](https://console.aws.amazon.com/s3/buckets), select your bucket.

   1. Choose **Properties** > **Event notifications**.

   1. Create an event notification for `s3:ObjectCreated:*`.

   1. Select the Amazon SQS queue that you created.

   For more information, see [Enabling and configuring event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-event-notifications.html) in the *Amazon S3 User Guide*.

1. **Enable syslog export on Forescout CounterACT**

   1. Sign in to the Forescout console.

   1. Navigate to **Options** > **Modules** > **Core Extensions** > **Syslog Plugin**.

   1. Choose **Configure**, and enable the syslog service.

   1. Configure the syslog destination:
      + **Server Address** – The IP address of your syslog collector host.
      + **Port** – `514`, or a custom UDP or TCP port.
      + **Protocol** – TCP is recommended for reliability. UDP is supported but loses messages under load.

   1. Select the event types to export:
      + **User Operations** (login and logout events)
      + **Application Status** (appliance health events)
      + **Policy Configuration** (policy change events)

   1. Choose **Apply** to save the configuration.
**Note**  
Forescout NAC emits syslog without a `<PRI>` prefix, in the form `<ISO8601_TIMESTAMP> <HOSTNAME> <APP[PID]>: <MESSAGE_BODY>`. Don't enable an RFC 5424 or RFC 3164 (BSD) priority header. The pipeline parser expects the headerless format.

1. **Install and configure Fluent Bit**

   Install Fluent Bit on the syslog collector host. The syslog collector writes Forescout syslog to local files, and Fluent Bit tails those files and uploads them to Amazon S3. Configure AWS credentials so that Fluent Bit can upload objects to the Amazon S3 bucket. The following example policy grants Fluent Bit the permissions that it needs:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "FluentBitS3Write",
         "Effect": "Allow",
         "Action": [
           "s3:PutObject",
           "s3:GetBucketLocation",
           "s3:ListBucket",
           "s3:ListMultipartUploadParts",
           "s3:AbortMultipartUpload",
           "s3:CreateMultipartUpload",
           "s3:CompleteMultipartUpload"
         ],
         "Resource": [
           "arn:aws:s3:::<bucket-name>",
           "arn:aws:s3:::<bucket-name>/forescout-nac/*"
         ]
       }
     ]
   }
   ```

   The following example shows a Fluent Bit configuration:

   ```
   [SERVICE]
       Flush                        5
       Daemon                       Off
       Log_Level                    info
       storage.path                 /etc/fluent-bit/db/storage
       storage.sync                 normal
       storage.checksum             off
       storage.backlog.mem_limit    10M
   
   [INPUT]
       Name                         tail
       Path                         /var/logs/forescout-nac/*.log
       Tag                          forescout-nac.*
       Read_from_Head               True
       DB                           /etc/fluent-bit/db/checkpoint.db
       DB.Sync                      Normal
       storage.type                 filesystem
       Rotate_Wait                  30
       Refresh_Interval             60
   
   [OUTPUT]
       Name                         s3
       Match                        forescout-nac.*
       Bucket                       <your-bucket-name>
       Region                       <your-region>
       S3_Key_Format                /forescout-nac/%Y/%m/%d/%H/%M/%S.log.gz
       compression                  gzip
       use_put_object               On
       store_dir                    /etc/fluent-bit/db/s3
       total_file_size              1M
       log_key                      log
       upload_timeout               60
   ```

   Keep the following in mind when you configure Fluent Bit:
   + Forescout NAC log lines use the format `<ISO8601_TIMESTAMP> <HOSTNAME> <APP[PID]>: <MESSAGE_BODY>`, for example, `2026-07-10T13:31:27+05:30 forescout-214 fstool[24133]: User admin session 123 changed Dashboards. Details: Session ended...`
   + The `[INPUT]` `Tag` and the `[OUTPUT]` `Match` values must be identical (`forescout-nac.*`), or records are not routed to Amazon S3.
   + The `[OUTPUT]` section compresses uploads with `gzip`, so set the pipeline `compression` value to `gzip` or `automatic`.
   + Tune `total_file_size` and `upload_timeout` based on log volume to balance latency and efficiency.

1. **Verify end-to-end connectivity**
   + Confirm that Fluent Bit uploads log files to the Amazon S3 bucket.
   + Confirm that the Amazon SQS queue receives Amazon S3 event notifications.
   + Trigger a test event, such as signing in to the Forescout console, and verify that the log appears in Amazon S3.

## Configuring the CloudWatch pipeline
<a name="forescout-nac-integration"></a>

1. **Create the destination CloudWatch Logs log group**

   1. Open the [Log groups page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home#logsV2:log-groups).

   1. Choose **Create log group**.

   1. Choose a descriptive name, for example, `/aws/cloudwatch/pipelines/forescout-nac`.

1. **Create the source IAM role**

   Create an IAM role with the required permissions. For information about the required policies and permissions, see [CloudWatch pipelines IAM policies and permissions](pipeline-iam-reference.md).

1. **Create the CloudWatch pipeline**

   1. Open the [Pipelines page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home?#/telemetry-config:pipelines?useCase=All).

   1. Choose **Forescout NAC** as the data source.

   1. Configure the Amazon S3 bucket and Amazon SQS queue details.

   1. Select the destination log group.

   For the complete pipeline YAML configuration and parameter reference, see [CloudWatch pipelines configuration for Forescout NAC](forescout-nac-pipeline-setup.md).

1. **Add the CloudWatch Logs resource policy**

   The resource policy behavior depends on whether the log group is new or already exists:
   + **New log group (first-time use)** – The resource policy is created automatically. No action is required.
   + **Existing log group (reusing)** – If the selected log group already has a resource policy, the console displays the following warning:

     *Resource Policy Detected: The log group you selected already has a resource policy. Please verify that this policy includes permissions for pipelines to write to the destination log group. You may need to modify the existing resource policy to add the necessary permissions.*

     In this case, add the [CloudWatch Logs resource policy](pipeline-iam-reference.md#resource-policies) within 5 minutes of pipeline creation. Review and update the existing resource policy to make sure that it includes the required pipeline write permissions.
**Note**  
If you create the pipeline using the AWS CLI or API, a resource policy is never created automatically, regardless of whether the log group is new or existing. You must create the [CloudWatch Logs resource policy](pipeline-iam-reference.md#resource-policies) manually before the pipeline becomes active.

1. **Verify data flow**

   1. Upload a test event to Amazon S3, or wait for one to arrive. For example, sign in to the Forescout console.

   1. Verify that the Amazon SQS queue receives the Amazon S3 notification message.

   1. Check the destination log group for incoming events.

   1. Monitor [pipeline metrics](pipelines-metrics.md) for successful ingestion.

## Supported Open Cybersecurity Schema Framework event classes
<a name="forescout-nac-ocsf-support"></a>

This integration supports OCSF schema version v1.5.0. The pipeline classifies Forescout NAC syslog messages and maps them to the following OCSF classes.


| Event type | OCSF class | Description | 
| --- | --- | --- | 
| User Operations (Login) | Authentication (3002) | Administrator login events to the Forescout console, including successful and failed authentication attempts with source IP address, session ID, and portal or service information. | 
| User Operations (Logout) | Authentication (3002) | Administrator logout events from the Forescout console web portals and appliance console sessions. | 
| Policy Configuration | Entity Management (3004) | Administrative changes to security policies on the Forescout appliance, including policy creation, modification, and deletion with full policy details such as scope, conditions, and rules. | 
| User Operations (Policy CRUD) | Entity Management (3004) | Policy lifecycle actions (create, modify, and delete) performed in the Forescout console, including policy name, ID, and change details. | 
| Application Status | Application Lifecycle (6002) | Operational state of the Forescout CounterACT appliance, including engine readiness, connected clients, Enterprise Manager connection status, assigned hosts, and installed plugins. | 

For the definition of each class, see [OCSF Schema 1.5.0](https://schema.ocsf.io/1.5.0/) on the OCSF website.

Events that do not match any OCSF mapping transformation are automatically passed through and sent directly to the configured sink without additional processing.