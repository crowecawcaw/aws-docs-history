

# OpenTelemetry attributes added to exported logs

The behavior on this page applies only to subscription filters whose destination is an OTLP endpoint. Subscription filters that send to an Amazon Kinesis Data Streams stream, an Amazon Data Firehose stream, or a Lambda function use the standard subscription delivery format and don't add the attributes described here. For more information, see [Log group-level subscription filters](SubscriptionFilters.md).

When a subscription filter sends log events to an OTLP endpoint, CloudWatch Logs delivers each event as an OpenTelemetry (OTLP) log record and adds resource attributes that describe where the logs came from. Your observability backend can then group, filter, and correlate the logs without extra configuration. Attribute names follow the [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/) on the OpenTelemetry website. Trace spans that a subscription filter sends to an OTLP endpoint get the same attributes.

What CloudWatch Logs adds depends on how the log events were ingested, in one of two ways. Log events that were sent to the CloudWatch Logs OTLP endpoint are already OpenTelemetry log records; CloudWatch Logs keeps their resource, scope, and attributes and adds the `aws.*` attributes described here. All other log events (for example, those sent with `PutLogEvents`, AWS service logs, and other HTTP endpoints) are first converted to OTLP log records.

## How log events are converted to OTLP log records
<a name="Subscriptions-otlp-attributes-conversion"></a>

Log events that weren't sent in OTLP format are converted as follows.


**Conversion to an OTLP log record**  

| OTLP field | Value | 
| --- | --- | 
| `body` | The original log message, unchanged, as a string. JSON messages aren't parsed. | 
| `time_unix_nano` | The event timestamp. | 
| `observed_time_unix_nano` | The time CloudWatch Logs ingested the log event. | 
| Severity, trace ID, span ID, and instrumentation scope | Not set. | 

## Log group and stream attributes
<a name="Subscriptions-otlp-attributes-loggroup"></a>

CloudWatch Logs adds the following attributes to every exported record, for both OTLP-format and converted log events. Each value is an array with one element, as the semantic conventions define.


**Log group and stream attributes**  

| Attribute | Example | 
| --- | --- | 
| `aws.log.group.names` | `["/aws/lambda/checkout"]` | 
| `aws.log.group.arns` | `["arn:aws:logs:us-east-1:111122223333:log-group:/aws/lambda/checkout"]` | 
| `aws.log.stream.names` | `["2026/10/22/[$LATEST]8f3c2a"]` | 
| `aws.log.stream.arns` | `["arn:aws:logs:us-east-1:111122223333:log-group:/aws/lambda/checkout:log-stream:2026/10/22/[$LATEST]8f3c2a"]` | 

## Cloud attributes
<a name="Subscriptions-otlp-attributes-cloud"></a>

For log events that weren't sent in OTLP format, CloudWatch Logs adds cloud attributes only when it knows the logs were produced on AWS: logs that an AWS service delivers (for example, AWS CloudTrail), and logs from Lambda functions, Amazon EC2 instances, Amazon ECS tasks, and Amazon EKS pods. Other custom logs don't get cloud attributes. For log events that were sent in OTLP format, CloudWatch Logs keeps the attributes you set, so set these yourself.


**Cloud attributes**  

| Attribute | Value | 
| --- | --- | 
| `cloud.provider` | `aws` | 
| `cloud.platform` | `aws_ec2`, `aws_ecs`, `aws_eks`, or `aws_lambda`, when known. | 
| `cloud.account.id` | The account that produced the logs (the source account for centralized logs). | 
| `cloud.region` | The Region where the logs were produced (the source Region for centralized logs). | 
| `cloud.resource_id` | The ARN of the resource that produced the logs, when known. | 

## Service, host, and container attributes
<a name="Subscriptions-otlp-attributes-service"></a>

For log events sent with `PutLogEvents`, CloudWatch Logs also adds the following attributes when the log event carries an entity that provides them. Lambda sends an entity automatically, the CloudWatch agent can send one, and you can set one with the `entity` parameter. For log events sent in OTLP format, include these as resource attributes in your own data.


**Service, host, and container attributes**  

| Attribute | Value | 
| --- | --- | 
| `service.name` | Service name. Not set when it was derived from an IAM role name. | 
| `deployment.environment.name` | Environment. Not set for platform defaults such as `ec2:default`. | 
| `host.id`, `host.name` | Amazon EC2 instance ID and host name. | 
| `faas.name` | Lambda function name. | 
| `k8s.cluster.name`, `k8s.namespace.name`, `k8s.node.name`, `k8s.pod.name` | Kubernetes cluster, namespace, node, and pod. | 
| `aws.ecs.cluster.arn`, `aws.ecs.task.arn`, `aws.ecs.task.id` | Amazon ECS cluster and task. | 

## Attributes that you already set
<a name="Subscriptions-otlp-attributes-existing"></a>

CloudWatch Logs never overwrites attributes that your records already have. Related attributes are handled as a group (`aws.log.*`, `cloud.*`, `service.*`, `deployment.*`, `host.*`, `k8s.*`, `faas.*`, and `aws.ecs.*`), and a group is added only when your resource has no attribute with that prefix. For example, if your resource has `cloud.provider` set to `gcp`, CloudWatch Logs adds no `cloud.*` attributes, but still adds `aws.log.*`.

## Example
<a name="Subscriptions-otlp-attributes-example"></a>

A Lambda function named `checkout` writes `{"level":"ERROR","msg":"payment declined"}`. The delivered record has these resource attributes.

```
aws.log.group.names  = ["/aws/lambda/checkout"]
aws.log.stream.names = ["2026/10/22/[$LATEST]8f3c2a"]
aws.log.group.arns   = ["arn:aws:logs:us-east-1:111122223333:log-group:/aws/lambda/checkout"]
aws.log.stream.arns  = ["arn:aws:logs:us-east-1:111122223333:log-group:/aws/lambda/checkout:log-stream:2026/10/22/[$LATEST]8f3c2a"]
cloud.provider       = aws
cloud.platform       = aws_lambda
cloud.account.id     = 111122223333
cloud.region         = us-east-1
service.name         = checkout
faas.name            = checkout
```

The body is the message string, unchanged. Severity isn't set from `"level":"ERROR"`.