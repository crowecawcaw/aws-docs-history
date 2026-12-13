

# Mail Manager logging

Mail Manager logging provides detailed visibility into your Mail Manager operations. The logging functionality tracks message flow from initial receipt at ingress endpoints through message processing based on your configured rule sets and rules.

Mail Manager offers logging for the following resources:
+ Ingress endpoints
+ Rule sets

Mail Manager delivers logs using the Amazon CloudWatch Logs service and the logs can be delivered to any of the following destinations: *CloudWatch Logs*, *Amazon S3*, or *Amazon Data Firehose*.

You can use the logs to gain additional insight into the flow of your received messages as Mail Manager processes them.

The following sections describe the fields of the logs for each resource and log type.

**Topics**
+ [Setting up Mail Manager log delivery](#setting-up-log-delivery)
+ [Ingress endpoint logs – `APPLICATION_LOGS`](#ingress-endpoint-logs-app)
+ [Ingress endpoint logs – `TRAFFIC_POLICY_DEBUG_LOGS`](#ingress-endpoint-logs-traffic)
+ [Rule set logs – `APPLICATION_LOGS`](#rule-set-logs)

## Setting up Mail Manager log delivery
<a name="setting-up-log-delivery"></a>

A working log delivery consists of three elements:
+ **DeliverySource** – A logical object that represents the resource that sends the logs—either an ingress endpoint or a rule set.
+ **DeliveryDestination** – A logical object that represents the actual delivery destination (CloudWatch Logs, S3, or Firehose).
+ **Delivery** – Connects a delivery source to a delivery destination.

This section will explain how to create these objects along with the necessary permissions required to use Mail Manager logging.

### Prerequisites
<a name="logging-prerequisites"></a>

Before setting up Mail Manager logging, ensure that:

1. You have created either an [Ingress endpoint](eb-ingress.md) or a [Rule set](eb-rules.md).

1. You have the necessary CloudWatch Logs and SES Mail Manager permissions to vend logs from your Mail Manager resources to their delivery destinations.

#### Required permissions
<a name="logging-permissions"></a>

You'll need to setup the vended logs permissions as explained in the [Logging that requires additional permissions [V2]](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-and-resource-policy.html#AWS-vended-logs-permissions-V2) section of the *Amazon CloudWatch Logs User Guide* and apply the permissions that correspond to your delivery destination: 
+ [Logs sent to CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-and-resource-policy.html#AWS-logs-infrastructure-V2-CloudWatchLogs)
+ [Logs sent to Amazon S3](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-and-resource-policy.html#AWS-logs-infrastructure-V2-S3)
+ [Logs sent to Firehose](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-and-resource-policy.html#AWS-logs-infrastructure-V2-Firehose)

In addition, Mail Manager requires the following user permissions to configure log delivery:
+ `ses:AllowVendedLogDeliveryForResource` – Required to allow Mail Manager to vend the logs on your behalf to CloudWatch Logs for your specific resources as shown in the example:

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "AllowSesMailManagerLogDelivery",
            "Effect": "Allow",
            "Action": [
                "ses:AllowVendedLogDeliveryForResource"
            ],
            "Resource": [
            "arn:aws:ses:{{us-east-1}}:{{111122223333}}:mailmanager-ingress-point/inp-xxxxx",
            "arn:aws:ses:{{us-east-1}}:{{111122223333}}:mailmanager-rule-set/rs-xxxx"
            ]
        }
    ]
}
```

------

### Enabling logging in the SES console
<a name="enable-logging-console"></a>

To enable logging for Mail Manager resources using the console:

1. Open the SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the navigation pane under **Mail Manager**, choose either **Ingress endpoints** or **Rule sets** and select the specific resource you wish to enable for logging.

1. On the details page of the resource, expand **Add log delivery** and choose delivery to either **CloudWatch Logs**, **S3**, or **Firehose**.

1. In the **Add delivery to** dialogue box for the destination you chose, follow the prompts to configure log delivery options specific to the destination type.

1. (Optional) Expand **Additional settings** to customize fields of the record, output format, field delimiter, and other parameters specific to the destination type. 

### Enabling logging using the CloudWatch Logs API
<a name="enable-logging-api"></a>

To enable logging for Mail Manager resources using the CloudWatch Logs API, you will need to:

1. Create a DeliverySource with [`PutDeliverySource`](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutDeliverySource.html).

1. Create a DeliveryDestination with [`PutDeliveryDestination`](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutDeliveryDestination.html).

1. Create a Delivery by pairing exactly one delivery source and one delivery destination by using [`CreateDelivery`](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_CreateDelivery.html).

You can view examples of IAM role and permissions policies with all the required permissions for your specific logging destination in the [Logging that requires additional permissions [V2]](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-and-resource-policy.html#AWS-vended-logs-permissions-V2) section of the *Amazon CloudWatch Logs User Guide*, and follow the IAM role and permissions policy examples for your logging destination, including allowing updates to your specific logging destination resource, such as *CloudWatch Logs*, *S3*, or *Firehose*.

**Note**  
When creating a DeliverySource, the [`resourceArn`](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutDeliverySource.html#API_PutDeliverySource_RequestSyntax) can be an Ingress endpoint ARN or a Rule set ARN. Depending on the DeliverySource, the [`logType`](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutDeliverySource.html#API_PutDeliverySource_RequestSyntax) can be as follows:  
**Ingress endpoint ARN** – `APPLICATION_LOGS` or `TRAFFIC_POLICY_DEBUG_LOGS`
**Rule set ARN** – `APPLICATION_LOGS`

## Ingress endpoint logs – `APPLICATION_LOGS`
<a name="ingress-endpoint-logs-app"></a>

The logs are generated per message.

```
{
  "resource_arn": "arn:aws:ses:us-east-1:1234567890:mailmanager-ingress-point/inp-xxxxx",
  "event_timestamp": 1728562395042,
  "ingress_point_type": "OPEN" | "AUTH" | "MTLS",
  "ingress_point_name": "MyIngressPoint",
  "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
  "message_size_bytes": 100000,
  "rule_set_id": "rs-xxxx",
  "sender_ip_address": "1.2.3.4",
  "smtp_mail_from": "someone@domain.com",
  "smtp_helo": "domain.com",
  "tls_protocol": "TLSv1.2",
  "tls_cipher_suite": "TLS_AES_256_GCM_SHA384",
  "recipients": ["me@mydomain.com", "you@mydomain.com", "they@mydomain.com"],
  "ingress_point_metadata": {
       // Only applies to AUTH Ingress endpoint
       "password_version": "",
       "secrets_manager_arn": "",
       // Only applies to MTLS Ingress endpoint
       "client_certificate_details": {
           "common_names": ["mail.example.com"],
           "serial_number": "0A:DE:EB:89:42:FB:1C:67",
           "subject_alternative_names": ["mail.example.com", "smtp.example.com"],
           "issuer": "CN=Example CA,O=Example Corp,C=US",
           "not_before": "2025-01-15T00:00:00Z",
           "not_after": "2026-01-15T23:59:59Z"
       },
       "trust_store_monitoring": {
           "ca_invalid_or_near_expiry": [
               {
                   "subject": "CN=Example CA,O=Example Corp,C=US",
                   "not_before": "2023-06-01T00:00:00Z",
                   "not_after": "2025-05-15T23:59:59Z"
               },
               ...
           ],
           "crl_invalid_or_near_expiry": [
               {
                   "issuer": "CN=Example CA,O=Example Corp,C=US",
                   "this_update": "2025-03-01T00:00:00Z",
                   "next_update": "2025-04-01T00:00:00Z"
               },
               ...
           ]
       }
  }
}
```

**Note**  
Logs are created only for messages that are accepted by the ingress endpoint. An ingress endpoint that rejects all the incoming messages will not publish any application logs.

**Note**  
The `trust_store_monitoring` lists (`ca_invalid_or_near_expiry` and `crl_invalid_or_near_expiry`) each return a maximum of 10 entries. “Near expiry” means the certificate or CRL expires within 90 days.

### Example CloudWatch Logs Insights queries
<a name="ingress-endpoint-app-queries"></a>

Query messages from sender@domain.com:

```
fields @timestamp, @message, @logStream, @log
| filter smtp_mail_from like /sender@domain.com/
| sort @timestamp desc
| limit 10000
```

Query messages with size greater than 5000 bytes:

```
fields @timestamp, @message, @logStream, @log
| filter message_size_bytes > 5000
| sort @timestamp desc
| limit 10000
```

## Ingress endpoint logs – `TRAFFIC_POLICY_DEBUG_LOGS`
<a name="ingress-endpoint-logs-traffic"></a>

The logs are generated per recipient.

```
{
    "resource_arn": "arn:aws:ses:us-east-1:1234567890:mailmanager-ingress-point/inp-xxxxx",
    "event_timestamp": 1728562395042,
    "ingress_point_type": "OPEN" | "AUTH",
    "ingress_point_id": "inp-xxxx",
    "ingress_point_session_id": "xxxx",
    "traffic_policy_id": "tp-xxxx",
    "traffic_policy_evaluation": [
           // Array of policy evaluations
           {
                "action": "ALLOW" | "DENY",
                "conditions": [
                // Array of conditions
                {
                    "expression": {
                        "attribute": "RECIPIENT",
                        "operator": "CONTAINS",
                        "value": ["@domain.com", "@mydomain.com"]
                    },
                    "expressionResult": true | false
                }],
                "policyStatementMatched": true | false
            },
            // If no policy statement match then default action will be applied
            {
                "action": "ALLOW" | "DENY",
                "policyStatementMatched": true,
                "type": "DefaultAction",
                "scope": "Recipient"
            },
            // Only present if the email was too large according to the traffic policy
            {
                "action": "DENY",
                "allowedMessageSize": 41943040,
                "receivedMessageSize": 42495384,
                "scope": "Data"
            }
    ],
    "traffic_policy_verdict": "REJECT" | "ACCEPT",
    "sender_ip_address": "1.2.3.4",
    "smtp_mail_from": "someone@domain.com",
    "smtp_helo": "domain.com",
    "tls_protocol": "TLSv1.2",
    "recipient": "me@mydomain.com",
    "tls_cipher_suite": "TLS_AES_256_GCM_SHA384"
}
```

**Note**  
Logs are created for all messages that are evaluated by the traffic policy at the ingress endpoint regardless of whether they're accepted or rejected.
All recipient traffic policy evaluations belonging to the same message (within the same SMTP conversation) share a common `ingress_point_session_id`. This ID serves as a correlation identifier since the `message_id` isn't available until after message acceptance.
The `traffic_policy_evaluation` content varies based on your configuration and may terminate early once a verdict is determined.

### Example CloudWatch Logs Insights queries
<a name="ingress-endpoint-traffic-queries"></a>

Query messages from sender@domain.com:

```
fields @timestamp, @message, @logStream, @log
| filter smtp_mail_from like /sender@domain.com/
| sort @timestamp desc
| limit 10000
```

Query messages belonging to a specific `ingress_point_session_id`:

```
fields @timestamp, @message, @logStream, @log
| filter ingress_point_session_id = 'xxx'
| sort @timestamp desc
| limit 10000
```

Query messages that were rejected:

```
fields @timestamp, @message, @logStream, @log
| filter traffic_policy_verdict = 'REJECT'
| sort @timestamp desc
| limit 10000
```

## Rule set logs – `APPLICATION_LOGS`
<a name="rule-set-logs"></a>

The logs are generated per message per action. This means that a log record is generated each time a message is processed by an action in a rule in the rule set:

```
{
   "resource_arn": "arn:aws:ses:us-east-1:1234567890:mailmanager-rule-set/rs-xxxx",
   "event_timestamp": 1732298258254,
   "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
   "rule_set_name": "MyRuleSet",
   "rule_name": "MyRule",
   "rule_index": 1,
   "recipients_matched": "[\"recipient1@domain.com\",\"recipient2@domain.com\"]",
   "action_metadata": {
       "action_name": "WRITE_TO_S3" | "DROP" | "RELAY" | "DELIVER_TO_MAILBOX" | etc.,
       "action_index": 2,
       "action_status": "SUCCESS" | "FAILURE" | "IN_PROGRESS",
       "action_failure": "Access denied"
   }
}
```
+ `recipients_matched` – The recipients that were matched by the conditions of the rule for which the action is being performed. The value is a JSON-formatted string that contains an array of recipient addresses.
+ `rule_index` – The rule's order within the rule set.
+ `action_index` – The action's order within the rule.
+ `action_status` – Indicates the outcome of performing the action on the given message.
+ `action_failure` – Indicates the failure details of the action (only applies when an action fails). For instance, if the provided role does not have enough permissions to perform the action.
+ `action_context` – Additional structured details about the action. The keys vary by action type. For example, an SMTP relay action includes `relay_id` (the identifier of the relay that ran), and a write to Amazon S3 action includes `s3_bucket` and `s3_object_key` (the bucket and object key where the message was written).

In addition, if the rule conditions did not match for a message, that is, the message is not processed by the rule, a single log is published to indicated that the message has been processed by the rule set, but did not have any actions performed on it:

```
{
   "resource_arn": "arn:aws:ses:us-east-1:1234567890:mailmanager-rule-set/rs-xxxx",
   "event_timestamp": 1732298258254,
   "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
   "rule_set_name": "MyRuleSet",
   "rule_name": "MyRule",
   "rule_index": 1,
   "recipients_matched": "[]"
}
```

The `action_metadata` object differs by action. The following examples show two actions in a rule.

```json
{
  "resource_arn": "arn:aws:ses:us-east-1:123456789012:mailmanager-rule-set/rs-xxxx",
  "event_timestamp": 1732298258254,
  "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
  "rule_set_name": "MyRuleSet",
  "rule_name": "MyRule",
  "rule_index": 1,
  "recipients_matched": "[\"recipient@example.com\"]",
  "action_metadata": {
      "action_name": "ADD_HEADER",
      "action_index": 1,
      "action_status": "SUCCESS"
  }
}
```

```json
{
  "resource_arn": "arn:aws:ses:us-east-1:123456789012:mailmanager-rule-set/rs-xxxx",
  "event_timestamp": 1732298258254,
  "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
  "rule_set_name": "MyRuleSet",
  "rule_name": "MyRule",
  "rule_index": 1,
  "recipients_matched": "[\"recipient@example.com\"]",
  "action_metadata": {
      "action_name": "WRITE_TO_S3",
      "action_index": 2,
      "action_status": "SUCCESS",
      "action_context": {
          "s3_bucket": "amzn-s3-demo-bucket",
          "s3_object_key": "my-prefix/0000llcki1jmushh817gr586f963a5inhkvnh81"
      }
  }
}
```

### SMTP relay action logs
<a name="rule-set-logs-relay"></a>

Most actions finish as soon as they run.

When Amazon SES accepts a Simple Mail Transfer Protocol (SMTP) relay send, Mail Manager writes an `IN_PROGRESS` record and pauses the rule. It waits for a final destination response for every selected recipient. It then writes a final `SUCCESS` or `FAILURE` record and resumes the rule.

If the send fails before Amazon SES accepts it, Mail Manager writes only one `FAILURE` record. There is no `IN_PROGRESS` record.

This can occur in the following cases:
+ The relay does not exist.
+ The recipient domain is unverified for an unauthenticated relay.
+ The message is malformed.

In this record, `action_failure` is plain text that states the error.

The final record after `IN_PROGRESS` shows one of these results:
+ `SUCCESS` – The destination accepted every recipient.
+ `FAILURE` – The destination rejected one or more recipients. `action_failure` is a JSON-formatted string that maps each rejected recipient to its SMTP response.

The final delivery record includes `relay_id` in `action_context`.

The following examples show the possible SMTP relay action log states:

Failed before sending  
Amazon SES rejected the message before it started sending, so no `IN_PROGRESS` record was written.  

```json
{
  "resource_arn": "arn:aws:ses:us-east-1:123456789012:mailmanager-rule-set/rs-xxxx",
  "event_timestamp": 1732298258254,
  "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
  "rule_set_name": "MyRuleSet",
  "rule_name": "MyRule",
  "rule_index": 1,
  "recipients_matched": "[\"recipient1@example.com\",\"recipient2@example.com\"]",
  "action_metadata": {
      "action_name": "RELAY",
      "action_index": 1,
      "action_status": "FAILURE",
      "action_failure": "Relay rejects for malformed message"
  }
}
```

In progress  
Mail Manager has sent the message and is waiting for the responses from the destination.  

```json
{
  "resource_arn": "arn:aws:ses:us-east-1:123456789012:mailmanager-rule-set/rs-xxxx",
  "event_timestamp": 1732298258254,
  "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
  "rule_set_name": "MyRuleSet",
  "rule_name": "MyRule",
  "rule_index": 1,
  "recipients_matched": "[\"recipient1@example.com\",\"recipient2@example.com\"]",
  "action_metadata": {
      "action_name": "RELAY",
      "action_index": 1,
      "action_status": "IN_PROGRESS"
  }
}
```

Successful  
The destination accepted both recipients, `recipient1@example.com` and `recipient2@example.com`.  

```json
{
  "resource_arn": "arn:aws:ses:us-east-1:123456789012:mailmanager-rule-set/rs-xxxx",
  "event_timestamp": 1732298259000,
  "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
  "rule_set_name": "MyRuleSet",
  "rule_name": "MyRule",
  "rule_index": 1,
  "recipients_matched": "[\"recipient1@example.com\",\"recipient2@example.com\"]",
  "action_metadata": {
      "action_name": "RELAY",
      "action_index": 1,
      "action_status": "SUCCESS",
      "action_context": {
          "relay_id": "rl-xxxx"
      }
  }
}
```

Failed  
The destination rejected `recipient2@example.com`. `action_failure` is a JSON-formatted string that maps the rejected recipient to the SMTP response. `recipient1@example.com` is not listed in `action_failure`, so it was delivered.  

```json
{
  "resource_arn": "arn:aws:ses:us-east-1:123456789012:mailmanager-rule-set/rs-xxxx",
  "event_timestamp": 1732298259000,
  "message_id": "0000llcki1jmushh817gr586f963a5inhkvnh81",
  "rule_set_name": "MyRuleSet",
  "rule_name": "MyRule",
  "rule_index": 1,
  "recipients_matched": "[\"recipient1@example.com\",\"recipient2@example.com\"]",
  "action_metadata": {
      "action_name": "RELAY",
      "action_index": 1,
      "action_status": "FAILURE",
      "action_failure": "{\"recipient2@example.com\":\"smtp; 550 5.1.1 user unknown\"}",
      "action_context": {
          "relay_id": "rl-xxxx"
      }
  }
}
```

### Example CloudWatch Logs Insights queries
<a name="rule-set-queries"></a>

Query for a specific message-id (shows the message flow through the rule set):

```
fields @timestamp, @message, @logStream, @log
| filter message_id = 'message-id-123'
| sort @timestamp desc
| limit 10000
```

Query for failed WRITE\_TO\_S3 actions:

```
fields @timestamp, @message, @logStream, @log
| filter action_metadata.action_name = 'WRITE_TO_S3'
    and action_metadata.action_status = 'FAILURE'
| sort @timestamp desc
| limit 10000
```

Query for messages that did not get processed by the second rule of a rule set (the message did not meet the rule's conditions):

```
fields @timestamp, @message, @logStream, @log
| filter recipients_matched = '[]'
    and rule_index = 2
| sort @timestamp desc
| limit 10000
```

Query for failed SMTP relay actions, with the rejected recipients and their SMTP responses:

```
fields @timestamp, message_id, rule_set_name, action_metadata.action_failure, action_metadata.action_context.relay_id
| filter action_metadata.action_name = 'RELAY'
    and action_metadata.action_status = 'FAILURE'
| sort @timestamp desc
| limit 10000
```

Query to count failed SMTP relay actions by rule set and hour:

```
filter action_metadata.action_name = 'RELAY'
    and action_metadata.action_status = 'FAILURE'
| stats count(*) as failed_relay_actions by rule_set_name, bin(1h)
```