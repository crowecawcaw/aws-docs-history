

# Transaction Search

Transaction Search is an interactive analytics experience you can use to get complete visibility of your application transaction spans. Spans are the fundamental units of operation in a distributed trace and represent specific actions or tasks in an application or system. Every span records details about a particular segment of the transaction. These details include start and end times, duration, and associated metadata, which can include business attributes like customer IDs and order IDs. Spans are arranged in a parent-child hierarchy. This heirarchy forms a complete trace mapping the flow of a transaction across different components or services. 

For more information, see [Transaction Search](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Transaction-Search.html).

You can send spans to the OpenTelemetry Protocol (OTLP) traces endpoint without Transaction Search. To do this, add the `x-aws-log-group` and `x-aws-log-stream` headers to each request. If some services in a trace send X-Ray segments, enable Transaction Search and send spans without the log group headers to keep the trace in one place. For more information, see [Sending spans to your own log group](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Transaction-Search-custom-log-group.html) in the *Amazon CloudWatch User Guide*.