

# Components of a log

Each Elemental Inference application log record is a JSON object. By default, a record includes the following fields:

`resource_arn`  
The ARN of the feed that generated the record.

`event_timestamp`  
The time the event occurred, in Unix epoch time (milliseconds).

`log_level`  
The severity of the record. Values are `INFO`, `WARN`, and `ERROR`.

`message`  
A readable description of the event.

`detail`  
Optional. Additional structured context for the event, such as a related resource or an error code. This field can be empty or absent.

To choose the fields when you create a delivery, list them in the `recordFields` parameter of [CreateDelivery](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_CreateDelivery.html). This list replaces the default list rather than adding to it, so it must include the mandatory fields: `resource_arn`, `event_timestamp`, `log_level`, and `message`. Of the default fields, only `detail` is optional. You can also list the following optional fields:

`timestamp`  
A time in Unix epoch time (milliseconds), formatted as a string rather than as a number like `event_timestamp`.

`resource_id`  
The ID of the feed.

`resource_type`  
The type of the resource, which is `feed`.

For example, the following AWS CLI command creates a delivery whose records include the default fields and the three optional fields:

```
aws logs create-delivery \
  --delivery-source-name {{my-feed-delivery-source}} \
  --delivery-destination-arn {{delivery-destination-arn}} \
  --record-fields resource_arn event_timestamp log_level message detail timestamp resource_id resource_type
```

If you list only the three optional fields, CreateDelivery fails with a `ValidationException` error that says `Mandatory record fields are missing`.

To see the fields that you can choose for each type of destination, and which of them are mandatory, call [DescribeConfigurationTemplates](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_DescribeConfigurationTemplates.html) for the `elemental-inference` service.

The following example shows an `ERROR` record that Elemental Inference emitted for a feed.

```json
{
  "resource_arn": "arn:aws:elemental-inference:us-west-2:111122223333:feed/abc123example",
  "event_timestamp": 1786646699596,
  "log_level": "ERROR",
  "message": "Access denied reading the template object. Verify that the access role has s3:GetObject on this URI. Continuing without templates.",
  "detail": {
    "template_uri": "s3://amzn-s3-demo-bucket/templates/example-template.json",
    "error_code": "TEMPLATE_READ_ACCESS_DENIED"
  }
}
```