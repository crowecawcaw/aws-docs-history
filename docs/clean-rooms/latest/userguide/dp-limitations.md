

# Limitations of AWS Clean Rooms Differential Privacy

AWS Clean Rooms Differential Privacy doesn't address the following situations:

1. AWS Clean Rooms Differential Privacy only supports queries with Amazon S3-backed AWS Glue tables. It doesn't support queries with Snowflake, Amazon Athena, or Databricks tables.

1. AWS Clean Rooms Differential Privacy doesn't address timing attacks. For example, these attacks are possible in scenarios where an individual user contributes a large number of rows and adding or removing this user significantly changes the query computation time.

1. AWS Clean Rooms Differential Privacy doesn't guarantee differential privacy when a SQL query can result in overflow or invalid cast errors at run time because of the use of certain SQL constructs. 

   The following table is a list of some, but not all, SQL constructs that might produce run-time errors. Consider verifying these constructs in analysis templates. We recommend that you approve analysis templates that minimize the chances of such run-time errors and periodically review query logs to determine if the queries align with the collaboration agreement.

   The following SQL constructs are vulnerable to overflow errors:


<table>
<thead>
  <tr><th>Category</th><th>SQL constructs vulnerable to overflow errors  in the Spark SQL analytics engine</th></tr>
</thead>
<tbody>
  <tr><td>Aggregate functions</td><td> <ul><li> AVG </li><li> SUM/SUM_DISTINCT </li></ul> </td></tr>
  <tr><td>Data type formatting functions</td><td> <ul><li> TO_TIMESTAMP </li><li> TO_DATE </li></ul> </td></tr>
  <tr><td>Date and time functions</td><td> <ul><li> ADD_MONTHS </li><li> DATEADD </li><li> DATEDIFF </li></ul> </td></tr>
  <tr><td>Math functions</td><td> <ul><li> +, -, *, / </li><li> POWER </li></ul> </td></tr>
  <tr><td>String functions</td><td> <ul><li> || </li><li> CONCAT </li><li> REPEAT </li></ul> </td></tr>
  <tr><td>Window functions</td><td> <ul><li> AVG </li><li> SUM </li></ul> </td></tr>
</tbody>
</table>


1. The CAST data type formatting function is vulnerable to invalid cast errors.

   You can configure [CloudWatch to create a metric filter for a log group](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CreateMetricFilterProcedure.html) and then [create a CloudWatch alarm](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Alarm-On-Logs.html) on that metric filter to receive alerts if a potential overflow or cast error was encountered. 

   Specifically, you should monitor for the error codes `CastError`, `OverflowError`, `ConversionError`. The presence of these error codes indicates a potential side-channel attack, but might indicate an erroneous SQL query.

   For more information, see [Analysis logging in AWS Clean Rooms](query-logs.md).