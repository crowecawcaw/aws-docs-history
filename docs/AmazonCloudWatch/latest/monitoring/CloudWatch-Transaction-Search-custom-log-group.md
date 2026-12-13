

# Sending spans to your own log group

The X-Ray OTLP traces endpoint accepts spans from any OpenTelemetry SDK or Collector. Add the `x-aws-log-group` and `x-aws-log-stream` headers to each request, and X-Ray writes the spans to that log stream in that log group. You don't need to enable Transaction Search first.

This differs from the `aws/spans` log group that Transaction Search uses in the following ways:
+ **No account setup.** The headers work whether or not Transaction Search is enabled. Requests without the headers behave as before.
+ **X-Ray writes with your identity.** X-Ray writes the spans with the permissions of the role or user that you use to send the OTLP request.
+ **You choose the log group per request.** Different applications or teams can send spans to different log groups, so that you can control access, retention, and encryption for each log group separately.

## Getting complete traces
<a name="CloudWatch-Transaction-Search-custom-log-group-complete-traces"></a>

X-Ray stores the spans that you send to the OTLP endpoint in your log group, in OpenTelemetry format. Segments that X-Ray receives through the `PutTraceSegments` API stay in X-Ray. The X-Ray SDKs and the X-Ray daemon send segments. AWS services that send trace data for you, such as Lambda with active tracing, also send segments.

If a trace passes through a service that sends segments, part of the trace is in your log group and part is in X-Ray. The trace then looks incomplete. This can happen even if all your own code uses OpenTelemetry. An upstream or downstream service, or an AWS service in the request path, might still send segments.

To keep every trace in one place, enable Transaction Search and send spans without the log group headers. X-Ray then stores all spans and segments for the account in the `aws/spans` log group. Requests that include the headers still go to the log group that you name, even when Transaction Search is enabled. For more information, see [Enable transaction search](Enable-TransactionSearch.md).

## Supported Regions
<a name="CloudWatch-Transaction-Search-custom-log-group-regions"></a>

Sending spans to your own log group, and the 20 MB request size of the OTLP traces endpoint, are available in the following AWS Regions:
+ Africa (Cape Town)
+ Asia Pacific (Hong Kong)
+ Asia Pacific (Tokyo)
+ Asia Pacific (Seoul)
+ Asia Pacific (Osaka)
+ Asia Pacific (Mumbai)
+ Asia Pacific (Hyderabad)
+ Asia Pacific (Singapore)
+ Asia Pacific (Sydney)
+ Asia Pacific (Jakarta)
+ Asia Pacific (Melbourne)
+ Asia Pacific (Malaysia)
+ Asia Pacific (Thailand)
+ Canada (Central)
+ Canada West (Calgary)
+ Europe (Frankfurt)
+ Europe (Zurich)
+ Europe (Stockholm)
+ Europe (Milan)
+ Europe (Spain)
+ Europe (Ireland)
+ Europe (London)
+ Europe (Paris)
+ Israel (Tel Aviv)
+ South America (São Paulo)
+ US East (N. Virginia)
+ US East (Ohio)
+ US West (N. California)
+ US West (Oregon)

## Prerequisites
<a name="CloudWatch-Transaction-Search-custom-log-group-prereqs"></a>
+ **Create the log group first.** X-Ray doesn't create the log group. If the log group doesn't exist, the OTLP endpoint rejects the request with an HTTP 400 error. If the log stream doesn't exist, X-Ray can create it for you.
+ **Grant write permissions to the identity that sends the spans.** In addition to the permission to send spans to the OTLP traces endpoint (`xray:PutTraceSegments`), the IAM role or user that signs the request needs the `logs:PutLogEvents` permission on the log group. To have X-Ray create the log stream when it doesn't exist, the identity also needs the `logs:CreateLogStream` permission.

The following example policy allows an identity to send spans to the OTLP traces endpoint and to write them to the `my-spans` log group.

```json
{
    "Version": "2012-10-17", 		 	 	 
    "Statement": [
        {
            "Sid": "SendSpansToXRay",
            "Effect": "Allow",
            "Action": "xray:PutTraceSegments",
            "Resource": "*"
        },
        {
            "Sid": "WriteSpansToMyLogGroup",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": [
                "arn:aws:logs:{{us-east-1}}:{{111122223333}}:log-group:{{my-spans}}",
                "arn:aws:logs:{{us-east-1}}:{{111122223333}}:log-group:{{my-spans}}:*"
            ]
        }
    ]
}
```

If you create the log streams yourself, you can remove `logs:CreateLogStream` from the policy.

In the example, replace `{{us-east-1}}` with your Region, `{{111122223333}}` with your account ID, and `{{my-spans}}` with the name of your log group.

## Set the log group and log stream headers
<a name="CloudWatch-Transaction-Search-custom-log-group-headers"></a>

Add both headers to every request that you send to the OTLP traces endpoint (`https://xray.{{region}}.amazonaws.com/v1/traces`).


| Header | Value | 
| --- | --- | 
| `x-aws-log-group` | The name of the log group. Up to 512 characters. Valid characters are a–z, A–Z, 0–9, period (.), hyphen (-), underscore (\_), forward slash (/), and number sign (\#). You can't use `aws/spans`. | 
| `x-aws-log-stream` | The name of the log stream. Up to 512 characters. The name can't contain a colon (:) or an asterisk (\*). | 

You must send both headers or neither. If you send only one of them, or a value that isn't valid, the OTLP endpoint rejects the request with an HTTP 400 error.

**Example: OpenTelemetry Collector**  
The following example configures the `otlphttp` exporter of an OpenTelemetry Collector to send spans to the `my-spans` log group.

```yaml
extensions:
  sigv4auth/traces:
    region: {{us-east-1}}
    service: xray

exporters:
  otlphttp/traces:
    traces_endpoint: https://xray.{{us-east-1}}.amazonaws.com/v1/traces
    auth:
      authenticator: sigv4auth/traces
    headers:
      x-aws-log-group: {{my-spans}}
      x-aws-log-stream: {{my-service}}
```

**Example: OpenTelemetry SDK and AWS Distro for OpenTelemetry**  
If your application exports spans directly, set the headers with the standard `OTEL_EXPORTER_OTLP_TRACES_HEADERS` environment variable.

```
OTEL_EXPORTER_OTLP_TRACES_HEADERS=x-aws-log-group={{my-spans}},x-aws-log-stream={{my-service}}
```

## Use Application Signals with your log group
<a name="CloudWatch-Transaction-Search-custom-log-group-appsignals"></a>

CloudWatch Application Signals works with spans that you send to your own log group. Application Signals writes the metadata that it generates from these spans to the same log group. You aren't charged for ingesting this Application Signals metadata.

## Query your spans
<a name="CloudWatch-Transaction-Search-custom-log-group-query"></a>

Spans in your log group have the same format as spans in the `aws/spans` log group, so you can query them with CloudWatch Logs Insights in the same way. For example queries, see [Searching and analyzing spans](CloudWatch-Transaction-Search-search-analyze-spans.md).
+ To query the spans in one log group, select that log group.
+ To query spans across all your log groups, including `aws/spans`, select all log groups and add `filterIndex @data_format = "AWS-OTEL-TRACE-V1"` to the query. `@data_format` is a default field index for log groups in the Standard log class, and `filterIndex` scans only the log events that have this value, so the query skips log events that aren't spans. For more information, see [filterIndex](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-FilterIndex.html) in the *CloudWatch Logs User Guide*.

The following example query returns the 20 most recent spans across all your log groups, and shows which log group each span is in.

```
fields @timestamp, @log, name, traceId, durationNano
| filterIndex @data_format = "AWS-OTEL-TRACE-V1"
| sort @timestamp desc
| limit 20
```

## Index spans from your log group as trace summaries
<a name="CloudWatch-Transaction-Search-custom-log-group-indexing"></a>

X-Ray can index a percentage of the spans in your log group as trace summaries, the same way that it indexes spans from the `aws/spans` log group.
+ If Transaction Search is enabled in the account, you don't need to do anything else.
+ If Transaction Search isn't enabled, add an X-Ray resource policy that allows CloudWatch Logs to index spans from your log group. Use [`PutResourcePolicy`](https://docs.aws.amazon.com/xray/latest/api/API_PutResourcePolicy.html).

The following example X-Ray resource policy allows CloudWatch Logs to index spans from the `my-spans` log group. The policy needs both statements. Without the `xray:GetIndexingRules` statement, CloudWatch Logs can't read your indexing percentage, and it doesn't index any spans.

```json
{
    "Version": "2012-10-17", 		 	 	 
    "Statement": [
        {
            "Sid": "IndexSpansFromMyLogGroup",
            "Effect": "Allow",
            "Principal": {
                "Service": "logs.amazonaws.com"
            },
            "Action": "xray:PutSpansForIndexing",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:SourceAccount": "{{111122223333}}"
                },
                "ArnLike": {
                    "aws:SourceArn": "arn:aws:logs:{{us-east-1}}:{{111122223333}}:log-group:{{my-spans}}:*"
                }
            }
        },
        {
            "Sid": "ReadIndexingRules",
            "Effect": "Allow",
            "Principal": {
                "Service": "logs.amazonaws.com"
            },
            "Action": "xray:GetIndexingRules",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:SourceAccount": "{{111122223333}}"
                },
                "ArnLike": {
                    "aws:SourceArn": "arn:aws:logs:{{us-east-1}}:{{111122223333}}:*"
                }
            }
        }
    ]
}
```

In the example, replace `{{us-east-1}}` with your Region, `{{111122223333}}` with your account ID, and `{{my-spans}}` with the name of your log group. To index spans from more than one log group, use a wildcard in the log group name, or list one `aws:SourceArn` for each log group.

To add the policy with the AWS CLI, save it to a file, and then run the following command.

```
aws xray put-resource-policy --policy-name {{IndexSpansFromMyLogGroup}} --policy-document file://{{policy.json}}
```

The indexing percentage is an account-level setting. It applies to spans in the `aws/spans` log group and in your own log groups. To change it, use [`UpdateIndexingRule`](https://docs.aws.amazon.com/xray/latest/api/API_UpdateIndexingRule.html) to update the `Default` rule.

```
aws xray update-indexing-rule --name "Default" --rule '{"Probabilistic": {"DesiredSamplingPercentage": {{number}}}}'
```

## Request size
<a name="CloudWatch-Transaction-Search-custom-log-group-limits"></a>

In the supported Regions, the OTLP traces endpoint accepts requests up to 20 MB after the payload is decompressed. For the other limits of the OTLP traces endpoint, see [OTLP Endpoints](CloudWatch-OTLPEndpoint.md).