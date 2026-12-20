

# Concepts

Each subscription filter is made up of the following key elements:

**filter pattern**  
A symbolic description of how CloudWatch Logs should interpret the data in each log event, along with filtering expressions that restrict what gets delivered to the destination AWS resource. For more information about the filter pattern syntax, see [Filter pattern syntax for metric filters, subscription filters, filter log events, and Live Tail](FilterAndPatternSyntax.md).

**destination**  
Where CloudWatch Logs delivers matching log events. Each subscription filter has exactly one destination, specified as either a destination ARN for an AWS resource or an OTLP destination for an HTTPS endpoint.

**destination arn**  
The Amazon Resource Name (ARN) of the Amazon Kinesis Data Streams stream, Firehose stream, or Lambda function you want to use as the destination of the subscription feed.

**OTLP destination**  
An HTTPS endpoint that accepts OpenTelemetry Protocol (OTLP) data over HTTP, such as a third-party observability platform. You can specify a base `endpoint`, and CloudWatch Logs appends `/v1/logs` or `/v1/traces` for each signal. You can also specify a `logsEndpoint` or `tracesEndpoint`, which CloudWatch Logs uses exactly as given. If you specify both a base endpoint and a per-signal endpoint, the per-signal endpoint is used for that signal.  
CloudWatch Logs authenticates to the endpoint with a credential that you store in AWS Secrets Manager. The subscription filter stores only the ARN of the secret. You choose one of three authentication schemes: an API key, a bearer token, or HTTP basic authentication. You can also add up to 20 headers that don't carry credentials, for vendor-specific settings.  
The `emitSystemFields` parameter is not supported with OTLP destinations.

**signals**  
An OTLP destination receives two signals, logs and traces. Log events that contain OpenTelemetry spans (`@data_format` value `AWS-OTEL-TRACE-V1`) are sent to the traces URL. All other log events are sent to the logs URL. OpenTelemetry log records (`AWS-OTEL-LOG-V1`) are sent as they are, and other log events are converted to OTLP log records.  
This conversion is always on. For a log event that isn't already an OpenTelemetry log record, CloudWatch Logs writes the content of the log event as a string in the body of the OTLP log record. For the resource attributes that CloudWatch Logs adds to exported records, see [OpenTelemetry attributes added to exported logs](Subscriptions-otlp-attributes.md).  
To send only some signals, filter on the `@data_format` field, the same way you filter on other system fields. For example, `@data_format = "AWS-OTEL-TRACE-V1"` sends only spans. For the list of values, see [System fields](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/data-source-discovery-management.html#system-fields).

**role arn**  
An IAM role that grants CloudWatch Logs the necessary permissions to put data into the chosen destination. This role is not needed for Lambda destinations because CloudWatch Logs can get the necessary permissions from access control settings on the Lambda function itself. This role is not used with OTLP destinations. Instead, CloudWatch Logs reads the credential secret with permissions that you grant in the secret's resource policy and the AWS KMS key policy.  
If role manager is enabled in your account, CloudWatch attaches the role for you, and the role options described here (for example the **Create new role** button) are replaced by a **Customize** option. To use a different role, choose **Customize**. For more information about IAM role creation, see [IAM role creation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create.html) in the *IAM User Guide*.

**distribution**  
The method used to distribute log data to the destination, when the destination is a stream in Amazon Kinesis Data Streams. By default, log data is grouped by log stream. For a more even distribution, you can group log data randomly. This setting is ignored for OTLP destinations.

An OTLP destination has the following fields.


**OTLP destination fields**  

| Field | Description | 
| --- | --- | 
| `endpoint` | Base HTTPS URL for all signals. CloudWatch Logs appends `/v1/logs` or `/v1/traces`. You must specify at least one of `endpoint`, `logsEndpoint`, and `tracesEndpoint`. | 
| `logsEndpoint` | Full HTTPS URL for logs, used as given. | 
| `tracesEndpoint` | Full HTTPS URL for traces, used as given. | 
| `maxPayloadSizeInBytes` | The maximum uncompressed size of one request body, from 65,536 to 4,194,304 bytes (64 KiB to 4 MiB). The default is 1,048,576 bytes (1 MiB). The body is always gzip compressed. | 
| `headers` | Up to 20 additional headers sent with every request. A header name is 1 to 128 characters and a header value is 1 to 1,024 characters. Headers can't carry credentials; use `authentication` instead. | 
| `authentication` | Required. Exactly one of the following, each referencing a secret in AWS Secrets Manager by its ARN:<br />+  `apiKey` – sends the secret value in the header named by `headerName`. <br />+  `bearerToken` – sends `Authorization: Bearer {{secret-value}}`. <br />+  `httpBasic` – sends HTTP basic authentication with `username` and the secret value as the password.  | 

CloudWatch Logs applies the following restrictions to OTLP destinations:
+ Endpoints must use HTTPS with TLS 1.2 or later. Certificates are always validated.
+ Endpoints must use an allowed port. The allowed ports are 443 and 4318.
+ Endpoint URLs are 9 to 2,048 characters and can't contain user information, a query string, or a fragment.
+ Endpoint hosts can't be IP addresses, and can't resolve to private, loopback, link-local, or other non-public addresses.
+ Endpoints can't be CloudWatch Logs or X-Ray ingestion endpoints. For more information, see [Log recursion prevention](Subscriptions-recursion-prevention.md).
+ CloudWatch Logs doesn't follow HTTP redirects.
+ Header names in `headers` can't be names in the IANA HTTP field registry, routing or override headers (such as `X-Forwarded-For`, `Forwarded`, `X-Original-URL`, or `X-HTTP-Method-Override`), names that start with `x-amz-` or `proxy-`, the header that `authentication` produces, or known credential header names (such as `dd-api-key`). A credential header name returns an error telling you to use `authentication` instead. Header values can contain only printable ASCII characters and the tab character.

For log group-level subscriptions, the following key element is also included:

**log group name**  
The log group to associate the subscription filter with. All log events uploaded to this log group would be subject to the subscription filter, and those that match the filter are delivered to the destination service that is receiving the matching log events.

For account-level subscriptions, the following key element is also included:

**selection criteria**  
The criteria used for selecting which log groups have the account-level subscription filter applied. If you don't specify this, the account-level subscription filter is applied to all log groups in the account. This field is used to prevent infinite log loops. For more information about the infinite log loop issue, see [Log recursion prevention](Subscriptions-recursion-prevention.md).  
Selection criteria has a size limit of 25 KB.

For centralized log groups, the following key elements are also included. These elements can be used as field selection criteria to help in identifying the source of log data, allowing for more granular filtering and analysis of metrics derived from centralized logs.

**@aws.account**  
This field identifies the AWS account ID from which the log event originated. 

**@aws.region**  
This field identifies the AWS Region where the log event was generated. 

**@source.log**  
This field identifies the source log group from which the log event originated. 