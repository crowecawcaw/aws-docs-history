

# Source configuration for Infoblox DDI

## Supported API and platform versions
<a name="infoblox-ddi-supported-versions"></a>


| Component | Version | Notes | 
| --- | --- | --- | 
| Infoblox NIOS | 8.5\+ | On-premises DDI platform with Grid architecture | 
| Syslog (RFC 3164) | Standard | DNS, DHCP, and Audit log delivery over TCP or TLS | 
| OCSF Schema | v1.5.0 | Open Cybersecurity Schema Framework mapping | 

## Prerequisites
<a name="infoblox-ddi-prerequisites"></a>

Before you begin, make sure you have the following:
+ An active Infoblox NIOS Grid deployment (physical Trinzic, virtual vNIOS, or cloud image).
+ Grid Manager administrative access to configure syslog remote targets.
+ A Linux-based syslog receiver host, such as rsyslog or syslog-ng, that is accessible from the NIOS Grid.
+ Fluent Bit installed on the syslog receiver host.
+ Network connectivity from NIOS Grid members to the syslog receiver host on the configured port, for example, TCP 514.
+ An AWS account with permissions to create and manage CloudWatch pipelines. For more information, see [API caller permissions](pipeline-iam-reference.md#api-caller-permissions).
+ An AWS account with permissions to create and manage CloudWatch Logs log groups. For more information, see [CloudWatch Logs API operations and required permissions for actions](permissions-reference-cw.md#cwl-permissions-table).

## Configure Infoblox NIOS, Fluent Bit, Amazon S3, and Amazon SQS
<a name="infoblox-ddi-product-configuration"></a>

1. **Configure the NIOS syslog remote target**

   1. In the Infoblox Grid Manager, navigate to **Grid** > **Properties** > **Monitoring** > **Syslog**.

   1. Add a new external syslog server with the following settings:
      + **Name** – A descriptive name, for example, `S3_Log_Collector`.
      + **Address** – The syslog receiver host IP address or FQDN.
      + **Transport** – `TCP` or `TCP+TLS`. These are recommended for reliability. UDP is supported but loses messages under load.
      + **Port** – The syslog receiver port, for example, `514`.
      + **Facility** – `LOCAL6` (default). You can configure `LOCAL0` through `LOCAL7`.

   1. Select **Log to External Syslog Servers**, and enable **Copy Audit Log Message to Syslog**.

1. **Assign syslog categories**

   1. Enable the following log categories for the remote target:
      + **Audit** – Captures administrator authentication, user management, RBAC, API authentication, DNS, DHCP, and IPAM configuration changes, and Grid changes.
      + **DNS** – Captures DNS security events, such as RPZ blocks, NXDOMAIN responses, and threat detections, and DNS query and response logs.
      + **DHCP** – Captures DHCP lease assignment and renewal events.

   1. For each category, make sure that the remote syslog target is selected.
**Note**  
You must explicitly enable DNS query and response logging for each DNS view in **Grid DNS Properties** > **Logging**.

1. **Install and configure Fluent Bit on the syslog receiver host**

   Install Fluent Bit on the host that receives syslog from NIOS. Configure Fluent Bit to tail the syslog log files and upload them to Amazon S3. The following example shows a Fluent Bit configuration:

   ```
   ########################################
   # SERVICE SECTION
   ########################################
   [SERVICE]
       Flush                        5
       Daemon                       Off
       Log_Level                    info
       storage.path                 /etc/fluent-bit/db/storage
       storage.sync                 normal
       storage.checksum             off
       storage.backlog.mem_limit    10M
   
   ########################################
   # INPUT SECTION
   ########################################
   [INPUT]
       Name                         tail
       Path                         /var/logs/<infoblox-ddi-ip-address>/*.log
       Tag                          infoblox-ddi.*
       Read_from_Head               True
       DB                           /etc/fluent-bit/db/checkpoint.db
       DB.Sync                      Normal
       storage.type                 filesystem
       Rotate_Wait                  30
       Refresh_Interval             60
   
   ########################################
   # OUTPUT SECTION
   ########################################
   [OUTPUT]
       Name                         s3
       Match                        infoblox-ddi.*
       Bucket                       <your-bucket-name>
       Region                       <your-region>
       S3_Key_Format                /infoblox-ddi/%Y/%m/%d/%H/%M/%S.log.gz
       compression                  gzip
       use_put_object               On
       store_dir                    /etc/fluent-bit/db/s3
       total_file_size              1M
       log_key                      log
       upload_timeout               60
   ```

1. **Create an Amazon S3 bucket**

   Create an Amazon S3 bucket in your desired AWS Region to receive Infoblox DDI logs. Apply a bucket policy that restricts access to the IAM user or role that Fluent Bit uses.

1. **Configure Amazon S3 event notifications to Amazon SQS**

   Create an Amazon SQS queue in the same AWS Region as the Amazon S3 bucket. Configure the Amazon S3 bucket to send "Object Create" event notifications to the Amazon SQS queue.

1. **Verify syslog delivery**

   1. Check the NIOS **Monitoring** > **Syslog** tab to confirm log delivery to the remote target.

   1. Verify that log files appear on the syslog receiver host.

   1. Confirm that Fluent Bit uploads objects to the Amazon S3 bucket.

## Integrating with Infoblox DDI
<a name="infoblox-ddi-integration"></a>

1. **Create the destination CloudWatch Logs log group**

   1. Open the [Log groups page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home#logsV2:log-groups).

   1. Choose **Create log group**.

   1. Choose a descriptive name, for example, `/aws/cloudwatch/pipelines/infoblox-ddi`.

1. **Create the source IAM role**

   Create an IAM role with the required permissions. For information about the required policies and permissions, see [CloudWatch pipelines IAM policies and permissions](pipeline-iam-reference.md).

1. **Create the CloudWatch pipeline**

   1. Open the [Pipelines page of the CloudWatch console](https://console.aws.amazon.com/cloudwatch/home?#/telemetry-config:pipelines?useCase=All).

   1. Choose **Infoblox DDI** as the data source.

   1. Configure the Amazon S3 bucket and Amazon SQS queue details.

   1. Select the destination log group.

   For the complete pipeline YAML configuration and parameter reference, see [CloudWatch pipelines configuration for Infoblox DDI](infoblox-ddi-pipeline-setup.md).

1. **Add the CloudWatch Logs resource policy**

   The resource policy behavior depends on whether the log group is new or already exists:
   + **New log group (first-time use)** – The resource policy is created automatically. No action is required.
   + **Existing log group (reusing)** – If the selected log group already has a resource policy, the console displays the following warning:

     *Resource Policy Detected: The log group you selected already has a resource policy. Please verify that this policy includes permissions for pipelines to write to the destination log group. You may need to modify the existing resource policy to add the necessary permissions.*

     In this case, add the [CloudWatch Logs resource policy](pipeline-iam-reference.md#resource-policies) within 5 minutes of pipeline creation. Review and update the existing resource policy to make sure that it includes the required pipeline write permissions.
**Note**  
If you create the pipeline using the AWS CLI or API, a resource policy is never created automatically, regardless of whether the log group is new or existing. You must create the [CloudWatch Logs resource policy](pipeline-iam-reference.md#resource-policies) manually before the pipeline becomes active.

1. **Verify data flow**

   1. Upload a test event to Amazon S3, or wait for one to arrive.

   1. Verify that Amazon SQS receives the notification message.

   1. Check the destination log group for incoming events.

   1. Monitor [pipeline metrics](pipelines-metrics.md) for successful ingestion.

## Data flow
<a name="infoblox-ddi-data-flow"></a>

```
Infoblox NIOS Grid -> Syslog (TCP/TLS) -> Syslog receiver -> Log files -> Fluent Bit -> Amazon S3 -> Amazon SQS notification -> CloudWatch pipeline -> CloudWatch Logs
```

## Supported Open Cybersecurity Schema Framework event classes
<a name="infoblox-ddi-ocsf-support"></a>

This integration supports OCSF schema version v1.5.0. Events are categorized by syslog category (Audit, DNS, and DHCP) and mapped to the corresponding OCSF classes.


| Event type | OCSF class | Description | 
| --- | --- | --- | 
| DNS Queries | DNS Activity (4003) | DNS queries with client IP address, port, query name, type, and server IP address | 
| DNS Responses | DNS Activity (4003) | DNS responses with response code and answer data | 
| DNS Query Errors | DNS Activity (4003) | DNS query failures (REFUSED or SERVFAIL) that indicate security-relevant failures | 
| DNS Configuration | DNS Activity (4003) | DNS server configuration loading and reloading events | 
| DNS Database | DNS Activity (4003) | Zone database operations, such as zone load and dump | 
| DNS Network | DNS Activity (4003) | DNS server network interface binding and unbinding | 
| DNS General | DNS Activity (4003) | DNS server start and stop events and operational statistics | 
| DNS Zone Transfer | Detection Finding (2004) | DNS zone transfer in and out events | 
| DHCP Lease Events | DHCP Activity (4004) | DHCP protocol events, including lease assignment, renewal, and release (DISCOVER, REQUEST, ACK, RELEASE, and NAK) | 
| DHCP Config Validation | DHCP Activity (4004) | DHCP server configuration validation events | 
| Admin Authentication (SSH/Console) | Authentication (3002) | SSH and console authentication with user, source IP address, port, and method | 
| Admin Authentication (GUI/API) | Authentication (3002) | GUI and API login and logout with user, IP address, authentication method, and admin group | 
| IPAM Network Changes | Entity Management (3004) | Administrator create, modify, and delete operations on network and subnet objects | 
| IPAM Fixed Address | Entity Management (3004) | Administrator create, modify, and delete operations on host record, fixed address, and reserved range objects | 
| Grid Infrastructure Changes | Account Change (3001) | Infrastructure entity configuration changes, such as member settings and service changes | 
| ATP/Threat Protection | Detection Finding (2004) | Advanced Threat Protection engine events, RPZ blocks, and malware detections | 

For the definition of each class, see [OCSF Schema 1.5.0](https://schema.ocsf.io/1.5.0/) on the OCSF website.

Events that do not match any OCSF mapping transformation are automatically passed through and sent directly to the configured sink without additional processing. This includes NTP, kernel, syslog-ng, watchdog, and other operational events that lack security relevance.