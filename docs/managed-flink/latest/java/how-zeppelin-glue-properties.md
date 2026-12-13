

# Table properties

In addition to data fields, your AWS Glue tables provide other information to your Studio notebook using table properties. Managed Service for Apache Flink uses the following AWS Glue table properties:
+ [Define Apache Flink time values](#how-zeppelin-glue-timestamp): These properties define how Managed Service for Apache Flink emits Apache Flink internal data processing time values.
+ [Use Flink connector and format properties](#how-zeppelin-glue-connector): These properties provide information about your data streams.

To add a property to an AWS Glue table, do the following:

1. Sign in to the AWS Management Console and open the AWS Glue console at [https://console.aws.amazon.com/glue/](https://console.aws.amazon.com/glue/).

1. From the list of tables, choose the table that your application uses to store its data connection information. Choose **Action**, **Edit table details**.

1. Under **Table Properties**, enter **managed-flink.proctime** for **key** and **user\_action\_time** for **Value**.

## Define Apache Flink time values
<a name="how-zeppelin-glue-timestamp"></a>

Apache Flink provides time values that describe when stream processing events occured, such as [ Processing Time](https://nightlies.apache.org/flink/flink-docs-release-1.15/dev/table/streaming/time_attributes.html#processing-time) and [ Event Time](https://nightlies.apache.org/flink/flink-docs-release-1.15/dev/table/streaming/time_attributes.html#event-time). To include these values in your application output, you define properties on your AWS Glue table that tell the Managed Service for Apache Flink runtime to emit these values into the specified fields. 

The keys and values you use in your table properties are as follows:


<table>
<thead>
  <tr><th>Timestamp Type</th><th>Key</th><th>Value</th></tr>
</thead>
<tbody>
  <tr><td><a href="https://nightlies.apache.org/flink/flink-docs-release-1.15/dev/table/streaming/time_attributes.html#processing-time"> Processing Time</a></td><td>managed-flink.proctime</td><td>The column name that AWS Glue will use to expose the value. This column name does not correspond to an existing table column.</td></tr>
  <tr><td rowspan="2"><a href="https://nightlies.apache.org/flink/flink-docs-release-1.15/dev/table/streaming/time_attributes.html#event-time"> Event Time</a></td><td>managed-flink.rowtime</td><td>The column name that AWS Glue will use to expose the value. This column name corresponds to an existing table column.</td></tr>
  <tr><td>managed-flink.watermark.{{column_name}}.milliseconds</td><td>The watermark interval in milliseconds</td></tr>
</tbody>
</table>


## Use Flink connector and format properties
<a name="how-zeppelin-glue-connector"></a>

You provide information about your data sources to your application's Flink connectors using AWS Glue table properties. Some examples of the properties that Managed Service for Apache Flink uses for connectors are as follows:


<table>
<thead>
  <tr><th>Connector Type</th><th>Key</th><th>Value</th></tr>
</thead>
<tbody>
  <tr><td rowspan="2"><a href="https://nightlies.apache.org/flink/flink-docs-release-1.15/dev/table/connectors/kafka.html#connector-options"> Kafka</a></td><td><code>format</code></td><td>The format used to deserialize and serialize Kafka messages, e.g. <code>json</code> or <code>csv</code>.</td></tr>
  <tr><td><code>scan.startup.mode</code></td><td>The startup mode for the Kafka consumer, e.g. <code>earliest-offset</code> or <code>timestamp</code>.</td></tr>
  <tr><td rowspan="2"><a href="https://ci.apache.org/projects/flink/flink-docs-release-1.12/dev/table/connectors/kinesis.html#connector-options"> Kinesis</a></td><td><code>format</code></td><td>The format used to deserialize and serialize Kinesis data stream records, e.g. <code>json</code> or <code>csv</code>.</td></tr>
  <tr><td><code>aws.region</code></td><td>The AWS region where the stream is defined. </td></tr>
  <tr><td rowspan="2"><a href="https://ci.apache.org/projects/flink/flink-docs-release-1.12/dev/table/connectors/filesystem.html"> S3 (Filesystem)</a></td><td>format</td><td>The format used to deserialize and serialize files, e.g. <code>json</code> or <code>csv</code>.</td></tr>
  <tr><td><code>path</code></td><td>The Amazon S3 path, e.g. <code>s3://mybucket/</code>.</td></tr>
</tbody>
</table>


For more information about other connectors besides Kinesis and Apache Kafka, see your connector's documentation.