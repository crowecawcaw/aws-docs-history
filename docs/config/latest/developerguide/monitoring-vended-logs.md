

# Delivering configuration items to Amazon CloudWatch Logs

You can deliver the configuration items that AWS Config records to a Amazon CloudWatch Logs log group. AWS Config sends each configuration item as a log event shortly after it records the change, so you can search, filter, and analyze configuration changes with Amazon CloudWatch Logs features such as Logs Insights, metric filters, and subscription filters. This delivery uses Amazon CloudWatch Logs vended logs (standard Amazon CloudWatch Logs vended log rates apply). For more information, see [Enable logging from AWS services](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-and-resource-policy.html) in the *Amazon CloudWatch Logs User Guide*.

**Important**  
Log delivery isn't retroactive. You receive only the configuration items that AWS Config records after you set up the delivery.
Configuration items larger than 1 MB aren't delivered to the log group, and the log group doesn't show that an item was skipped. These configuration items are still available from the AWS Config delivery channel and the AWS Config API.

**Topics**
+ [Supported recorders, log types, and destinations](#monitoring-vended-logs-supported)
+ [Permissions](#monitoring-vended-logs-permissions)
+ [Setting up log delivery](#monitoring-vended-logs-setup)
+ [Log format](#monitoring-vended-logs-format)

## Supported recorders, log types, and destinations
<a name="monitoring-vended-logs-supported"></a>
+ **Recorders** – Log delivery is supported for the customer managed configuration recorder. Configuration items are delivered for the resource types that your customer managed configuration recorder records. Resource types that only a service-linked configuration recorder records aren't delivered. For more information about recorder types, see [Configuration Recorder](config-concepts.md#config-recorder).
+ **Log type** – Specify `AWS_CONFIG_CONFIGURATION_ITEM_LOGS` as the `logType` when you create a delivery source.
+ **Destination** – Amazon CloudWatch Logs log groups. Amazon S3 and Amazon Data Firehose aren't supported as destinations for this log type. To deliver configuration items to Amazon S3, use the AWS Config delivery channel.

## Permissions
<a name="monitoring-vended-logs-permissions"></a>

The IAM principal that sets up the delivery needs the Amazon CloudWatch Logs permissions described in [Enable logging from AWS services](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-and-resource-policy.html), and permission to allow log delivery for the configuration recorder. The following example policy statement grants the AWS Config permission.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowConfigLogDelivery",
            "Effect": "Allow",
            "Action": "config:AllowVendedLogDeliveryForResource",
            "Resource": "arn:aws:config:us-east-1:111122223333:configuration-recorder/default/abcdefghijklmnop"
        }
    ]
}
```

## Setting up log delivery
<a name="monitoring-vended-logs-setup"></a>

To deliver configuration items to a log group, you call three Amazon CloudWatch Logs API operations: [PutDeliverySource](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutDeliverySource.html), [PutDeliveryDestination](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutDeliveryDestination.html), and [CreateDelivery](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_CreateDelivery.html). Delivery is per Region. To receive configuration items from more than one Region, set up a delivery in each Region.

1. Find the ARN of your customer managed configuration recorder.

   ```bash
   aws configservice describe-configuration-recorders \
       --query 'ConfigurationRecorders[].arn'
   ```

1. Create a delivery source for the recorder. For `resource-arn`, specify the recorder ARN.

   ```bash
   aws logs put-delivery-source \
       --name my-config-ci-delivery-source \
       --resource-arn arn:aws:config:us-east-1:111122223333:configuration-recorder/default/abcdefghijklmnop \
       --log-type AWS_CONFIG_CONFIGURATION_ITEM_LOGS
   ```

1. Create a delivery destination for the log group.

   ```bash
   aws logs put-delivery-destination \
       --name my-config-ci-delivery-destination \
       --delivery-destination-configuration destinationResourceArn=arn:aws:logs:us-east-1:111122223333:log-group:/aws/vendedlogs/config/configuration-items
   ```

1. Connect the delivery source to the delivery destination. For `delivery-destination-arn`, specify the ARN that the previous step returned.

   ```bash
   aws logs create-delivery \
       --delivery-source-name my-config-ci-delivery-source \
       --delivery-destination-arn arn:aws:logs:us-east-1:111122223333:delivery-destination:my-config-ci-delivery-destination
   ```

1. Verify the delivery. Run `aws logs describe-deliveries` to list the deliveries in the account. After AWS Config records a change, new log streams appear in the log group.

## Log format
<a name="monitoring-vended-logs-format"></a>

Each log event is one configuration item in JSON, with the same fields as the configuration items in the configuration history files that AWS Config delivers to Amazon S3. For a description of the fields, see [ConfigurationItem](https://docs.aws.amazon.com/config/latest/APIReference/API_ConfigurationItem.html) in the *AWS Config API Reference*. Some field names in the log events differ from the API names: the log events use `configurationItemVersion`, `awsAccountId`, `ARN`, and `configurationStateMd5Hash` instead of `version`, `accountId`, `arn`, and `configurationItemMD5Hash`, and each relationship uses `name` instead of `relationshipName`. AWS Config writes the events to log streams named `aws_config_configuration_item_logs/{{recorder-name}}/{{recorder-id}}`.

The following is an example log event.

```json
{
    "relatedEvents": [],
    "relationships": [
        {
            "resourceId": "i-0123456789abcdef0",
            "resourceType": "AWS::EC2::Instance",
            "name": "Is attached to Instance"
        }
    ],
    "configuration": {
        "availabilityZone": "us-east-1b",
        "encrypted": true,
        "size": 150,
        "state": "in-use",
        "volumeId": "vol-0123456789abcdef0",
        "volumeType": "gp3"
    },
    "supplementaryConfiguration": {},
    "tags": {},
    "configurationItemVersion": "1.3",
    "configurationItemCaptureTime": "2026-11-16T09:27:13.269Z",
    "configurationStateId": 1794821233269,
    "awsAccountId": "111122223333",
    "configurationItemStatus": "ResourceDiscovered",
    "resourceType": "AWS::EC2::Volume",
    "resourceId": "vol-0123456789abcdef0",
    "ARN": "arn:aws:ec2:us-east-1:111122223333:volume/vol-0123456789abcdef0",
    "awsRegion": "us-east-1",
    "availabilityZone": "us-east-1b",
    "configurationStateMd5Hash": "",
    "resourceCreationTime": "2026-11-16T09:26:42.003Z"
}
```