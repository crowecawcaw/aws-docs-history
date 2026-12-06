

# Amazon Data Firehose system tables schema and example queries

## Table schemas
<a name="firehose-system-tables-schema-tables"></a>

### `delivery_streams`
<a name="firehose-system-tables-schema-delivery-streams"></a>

Full name: `"s3tablescatalog/aws-catalog"."firehose"."delivery_streams"`. Partitioned by `bucket(32, id)`.

The `delivery_streams` system table contains one row for each Firehose stream in your account and Region.

The following table describes the columns of the delivery\_streams table.


| Column | Type | Required | Description | 
| --- | --- | --- | --- | 
| id | string | Yes | Unique identifier of the asset. | 
| ingestion\_time | timestamptz | Yes | Time this asset record was ingested into the system table, in UTC. | 
| update\_time | timestamptz | No | Time the asset was last updated in the AWS Glue Data Catalog, in UTC. | 
| schema\_version | string | Yes | Identifier of this system table's column layout. Changes when a column is added, removed, renamed, or retyped. | 
| created\_time | timestamptz | No | Time the resource was created, in UTC. | 
| name | string | No | The user-provided business name for the asset. | 
| description | string | No | The user-provided business description for the asset. | 
| resource\_name | string | Yes | The resource's technical name. | 
| resource\_description | string | No | The resource's technical description. | 
| delivery\_stream\_status\_enum | string | Yes | The current status of the delivery stream. This status reflects the resource lifecycle and does not indicate data delivery health. Values: Creating, CreatingFailed, Active, Deleting, DeleteFailed, Suspended. | 
| destination\_type\_enum | string | Yes | The type of destination that this delivery stream delivers records to. Values: S3, Redshift, OpenSearch, OpenSearchServerless, Splunk, HttpEndpoint, Snowflake, Iceberg. | 
| encryption\_configuration\_key\_type\_enum | string | No | Indicates the type of AWS KMS key that is used for encryption: an AWS owned key or a customer managed key. Values: AWS\_OWNED\_CMK, CUSTOMER\_MANAGED\_CMK. Null when server-side encryption is off. | 
| encryption\_configuration\_status\_enum | string | No | This is the server-side encryption (SSE) status for the Firehose stream. Value: ENABLED. Null when server-side encryption is off. | 
| source\_type\_enum | string | Yes | The type of source that feeds records into this delivery stream. Values: DirectPut, KinesisStream, Msk. | 
| kms\_key\_id | string | No | The ARN of the customer managed AWS KMS key that encrypts the Firehose stream. Null when the stream uses an AWS owned key or isn't encrypted. | 
| direct\_put\_source\_throughput\_hint\_in\_megabytes | int | No | The throughput hint set for the delivery stream, in MiB per second. It is for information only and does not change the Firehose throughput limit. | 
| kinesis\_stream\_source\_kinesis\_stream\_arn | string | No | The Amazon Resource Name (ARN) of the source Kinesis data stream. | 
| kinesis\_stream\_source\_role\_arn | string | No | The ARN of the role used by the source Kinesis data stream. | 
| msk\_source\_authentication\_connectivity\_enum | string | No | The type of connectivity that Firehose uses to connect to the Amazon MSK cluster. | 
| msk\_source\_authentication\_role\_arn | string | No | The ARN of the role that Firehose uses to access the Amazon MSK cluster. | 
| msk\_source\_msk\_cluster\_arn | string | No | The ARN of the Amazon MSK cluster. | 
| msk\_source\_read\_from\_timestamp | timestamptz | No | The start date and time in UTC for the offset position within your MSK topic from where Firehose begins to read. | 
| msk\_source\_topic\_name | string | No | The topic name within the Amazon MSK cluster. | 
| extended\_s3\_destination\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| extended\_s3\_destination\_buffering\_hints\_interval\_in\_seconds | int | No | Buffer incoming data for the specified period of time, in seconds, before delivering it to the destination. | 
| extended\_s3\_destination\_buffering\_hints\_size\_in\_megabytes | int | No | Buffer incoming data to the specified size, in MiBs, before delivering it to the destination. | 
| extended\_s3\_destination\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| extended\_s3\_destination\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| extended\_s3\_destination\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| extended\_s3\_destination\_compression\_format\_enum | string | No | The compression format. | 
| extended\_s3\_destination\_conversion\_schema\_catalog\_id | string | No | The ID of the AWS Glue Data Catalog that holds the record format conversion schema. | 
| extended\_s3\_destination\_conversion\_schema\_database\_name | string | No | The name of the AWS Glue database that holds the record format conversion schema. | 
| extended\_s3\_destination\_conversion\_schema\_region | string | No | The Region of the AWS Glue table that holds the record format conversion schema. | 
| extended\_s3\_destination\_conversion\_schema\_role\_arn | string | No | The role that Firehose uses to access the AWS Glue table that holds the record format conversion schema. | 
| extended\_s3\_destination\_conversion\_schema\_table\_name | string | No | The name of the AWS Glue table that holds the record format conversion schema. | 
| extended\_s3\_destination\_conversion\_schema\_version\_id | string | No | The version of the AWS Glue table schema used for record format conversion. | 
| extended\_s3\_destination\_custom\_time\_zone | string | No | The time zone you prefer. | 
| extended\_s3\_destination\_data\_format\_conversion\_enabled\_enum | string | No | Indicates whether record format conversion is enabled. | 
| extended\_s3\_destination\_dynamic\_partitioning\_enabled\_enum | string | No | Indicates whether dynamic partitioning is enabled. | 
| extended\_s3\_destination\_dynamic\_partitioning\_retry\_options\_duration\_in\_seconds | int | No | The period of time during which Firehose retries to deliver data to the specified destination. | 
| extended\_s3\_destination\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| extended\_s3\_destination\_file\_extension | string | No | Specify a file extension. | 
| extended\_s3\_destination\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| extended\_s3\_destination\_processing\_enabled\_enum | string | No | Indicates whether data processing is enabled. | 
| extended\_s3\_destination\_processing\_lambda\_arn | string | No | The ARN of the Lambda function that transforms records, taken from the LambdaArn parameter of the Lambda processor. This field is absent when no Lambda processor is configured. | 
| extended\_s3\_destination\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| extended\_s3\_destination\_s3\_backup\_bucket\_arn | string | No | For the Amazon S3 backup, the ARN of the S3 bucket. | 
| extended\_s3\_destination\_s3\_backup\_buffering\_hints\_interval\_in\_seconds | int | No | Buffer incoming data for the specified period of time, in seconds, before delivering it to the destination. | 
| extended\_s3\_destination\_s3\_backup\_buffering\_hints\_size\_in\_megabytes | int | No | Buffer incoming data to the specified size, in MiBs, before delivering it to the destination. | 
| extended\_s3\_destination\_s3\_backup\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| extended\_s3\_destination\_s3\_backup\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| extended\_s3\_destination\_s3\_backup\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| extended\_s3\_destination\_s3\_backup\_compression\_format\_enum | string | No | For the Amazon S3 backup, the compression format. | 
| extended\_s3\_destination\_s3\_backup\_error\_output\_prefix | string | No | For the Amazon S3 backup, a prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| extended\_s3\_destination\_s3\_backup\_mode\_enum | string | No | The Amazon S3 backup mode. | 
| extended\_s3\_destination\_s3\_backup\_prefix | string | No | For the Amazon S3 backup, the "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| extended\_s3\_destination\_s3\_backup\_role\_arn | string | No | For the Amazon S3 backup, the Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| redshift\_destination\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| redshift\_destination\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| redshift\_destination\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| redshift\_destination\_cluster\_jdbc\_url | string | No | The database connection string. | 
| redshift\_destination\_copy\_options | string | No | Optional parameters to use with the Amazon Redshift COPY command. | 
| redshift\_destination\_data\_table\_columns | string | No | A comma-separated list of column names. | 
| redshift\_destination\_data\_table\_name | string | No | The name of the target table. | 
| redshift\_destination\_processing\_enabled\_enum | string | No | Indicates whether data processing is enabled. | 
| redshift\_destination\_processing\_lambda\_arn | string | No | The ARN of the Lambda function that transforms records, taken from the LambdaArn parameter of the Lambda processor. This field is absent when no Lambda processor is configured. | 
| redshift\_destination\_retry\_options\_duration\_in\_seconds | int | No | The period of time during which Firehose retries to deliver data to the specified destination. | 
| redshift\_destination\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| redshift\_destination\_s3\_backup\_configuration\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| redshift\_destination\_s3\_backup\_configuration\_compression\_format\_enum | string | No | The compression format. | 
| redshift\_destination\_s3\_backup\_configuration\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| redshift\_destination\_s3\_backup\_configuration\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| redshift\_destination\_s3\_backup\_configuration\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| redshift\_destination\_s3\_backup\_mode\_enum | string | No | The Amazon S3 backup mode. | 
| redshift\_destination\_s3\_configuration\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| redshift\_destination\_s3\_configuration\_compression\_format\_enum | string | No | The compression format. | 
| redshift\_destination\_s3\_configuration\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| redshift\_destination\_s3\_configuration\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| redshift\_destination\_s3\_configuration\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| redshift\_destination\_secrets\_manager\_configuration\_enabled\_enum | string | No | Specifies whether you want to use the secrets manager feature. | 
| redshift\_destination\_secrets\_manager\_configuration\_role\_arn | string | No | Specifies the role that Firehose assumes when calling the Secrets Manager API operation. | 
| redshift\_destination\_secrets\_manager\_configuration\_secret\_arn | string | No | The ARN of the secret that stores your credentials. | 
| opensearch\_destination\_buffering\_hints\_interval\_in\_seconds | int | No | Buffer incoming data for the specified period of time, in seconds, before delivering it to the destination. | 
| opensearch\_destination\_buffering\_hints\_size\_in\_megabytes | int | No | Buffer incoming data to the specified size, in MiBs, before delivering it to the destination. | 
| opensearch\_destination\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| opensearch\_destination\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| opensearch\_destination\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| opensearch\_destination\_cluster\_endpoint | string | No | The endpoint to use when communicating with the cluster. | 
| opensearch\_destination\_document\_id\_options\_default\_document\_id\_format\_enum | string | No | When the FIREHOSE\_DEFAULT option is chosen, Firehose generates a unique document ID for each record based on a unique internal identifier. | 
| opensearch\_destination\_domain\_arn | string | No | The ARN of the Amazon OpenSearch Service domain. | 
| opensearch\_destination\_index\_name | string | No | The Amazon OpenSearch Service index name. | 
| opensearch\_destination\_index\_rotation\_period\_enum | string | No | The Amazon OpenSearch Service index rotation period. | 
| opensearch\_destination\_processing\_enabled\_enum | string | No | Indicates whether data processing is enabled. | 
| opensearch\_destination\_processing\_lambda\_arn | string | No | The ARN of the Lambda function that transforms records, taken from the LambdaArn parameter of the Lambda processor. This field is absent when no Lambda processor is configured. | 
| opensearch\_destination\_retry\_options\_duration\_in\_seconds | int | No | The period of time during which Firehose retries to deliver data to the specified destination. | 
| opensearch\_destination\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| opensearch\_destination\_s3\_backup\_mode\_enum | string | No | The Amazon S3 backup mode. | 
| opensearch\_destination\_s3\_configuration\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| opensearch\_destination\_s3\_configuration\_compression\_format\_enum | string | No | The compression format. | 
| opensearch\_destination\_s3\_configuration\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| opensearch\_destination\_s3\_configuration\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| opensearch\_destination\_s3\_configuration\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| opensearch\_destination\_type\_name | string | No | The Amazon OpenSearch Service type name. | 
| opensearch\_destination\_vpc\_configuration\_role\_arn | string | No | The ARN of the IAM role that the Firehose stream uses to create endpoints in the destination VPC. | 
| opensearch\_destination\_vpc\_configuration\_vpc\_id | string | No | The ID of the Amazon OpenSearch Service destination's VPC. | 
| opensearch\_serverless\_destination\_buffering\_hints\_interval\_in\_seconds | int | No | Buffer incoming data for the specified period of time, in seconds, before delivering it to the destination. | 
| opensearch\_serverless\_destination\_buffering\_hints\_size\_in\_megabytes | int | No | Buffer incoming data to the specified size, in MiBs, before delivering it to the destination. | 
| opensearch\_serverless\_destination\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| opensearch\_serverless\_destination\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| opensearch\_serverless\_destination\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| opensearch\_serverless\_destination\_collection\_endpoint | string | No | The endpoint to use when communicating with the collection in the Serverless offering for Amazon OpenSearch Service. | 
| opensearch\_serverless\_destination\_index\_name | string | No | The Serverless offering for Amazon OpenSearch Service index name. | 
| opensearch\_serverless\_destination\_processing\_enabled\_enum | string | No | Indicates whether data processing is enabled. | 
| opensearch\_serverless\_destination\_processing\_lambda\_arn | string | No | The ARN of the Lambda function that transforms records, taken from the LambdaArn parameter of the Lambda processor. This field is absent when no Lambda processor is configured. | 
| opensearch\_serverless\_destination\_retry\_options\_duration\_in\_seconds | int | No | The period of time during which Firehose retries to deliver data to the specified destination. | 
| opensearch\_serverless\_destination\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| opensearch\_serverless\_destination\_s3\_backup\_mode\_enum | string | No | The Amazon S3 backup mode. | 
| opensearch\_serverless\_destination\_s3\_configuration\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| opensearch\_serverless\_destination\_s3\_configuration\_compression\_format\_enum | string | No | The compression format. | 
| opensearch\_serverless\_destination\_s3\_configuration\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| opensearch\_serverless\_destination\_s3\_configuration\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| opensearch\_serverless\_destination\_s3\_configuration\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| opensearch\_serverless\_destination\_vpc\_configuration\_role\_arn | string | No | The ARN of the IAM role that the Firehose stream uses to create endpoints in the destination VPC. | 
| opensearch\_serverless\_destination\_vpc\_configuration\_vpc\_id | string | No | The ID of the Amazon OpenSearch Service destination's VPC. | 
| splunk\_destination\_buffering\_hints\_interval\_in\_seconds | int | No | Buffer incoming data for the specified period of time, in seconds, before delivering it to the destination. | 
| splunk\_destination\_buffering\_hints\_size\_in\_megabytes | int | No | Buffer incoming data to the specified size, in MiBs, before delivering it to the destination. | 
| splunk\_destination\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| splunk\_destination\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| splunk\_destination\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| splunk\_destination\_hec\_acknowledgment\_timeout\_in\_seconds | int | No | The amount of time that Firehose waits to receive an acknowledgment from Splunk after it sends it data. | 
| splunk\_destination\_hec\_endpoint | string | No | The HTTP Event Collector (HEC) endpoint to which Firehose sends your data. | 
| splunk\_destination\_hec\_endpoint\_type\_enum | string | No | This type can be either "Raw" or "Event.". | 
| splunk\_destination\_processing\_enabled\_enum | string | No | Indicates whether data processing is enabled. | 
| splunk\_destination\_processing\_lambda\_arn | string | No | The ARN of the Lambda function that transforms records, taken from the LambdaArn parameter of the Lambda processor. This field is absent when no Lambda processor is configured. | 
| splunk\_destination\_retry\_options\_duration\_in\_seconds | int | No | The period of time during which Firehose retries to deliver data to the specified destination. | 
| splunk\_destination\_s3\_backup\_mode\_enum | string | No | Defines how documents should be delivered to Amazon S3. | 
| splunk\_destination\_s3\_configuration\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| splunk\_destination\_s3\_configuration\_compression\_format\_enum | string | No | The compression format. | 
| splunk\_destination\_s3\_configuration\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| splunk\_destination\_s3\_configuration\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| splunk\_destination\_s3\_configuration\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| splunk\_destination\_secrets\_manager\_configuration\_enabled\_enum | string | No | Specifies whether you want to use the secrets manager feature. | 
| splunk\_destination\_secrets\_manager\_configuration\_role\_arn | string | No | Specifies the role that Firehose assumes when calling the Secrets Manager API operation. | 
| splunk\_destination\_secrets\_manager\_configuration\_secret\_arn | string | No | The ARN of the secret that stores your credentials. | 
| http\_endpoint\_destination\_buffering\_hints\_interval\_in\_seconds | int | No | Buffer incoming data for the specified period of time, in seconds, before delivering it to the destination. | 
| http\_endpoint\_destination\_buffering\_hints\_size\_in\_megabytes | int | No | Buffer incoming data to the specified size, in MiBs, before delivering it to the destination. | 
| http\_endpoint\_destination\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| http\_endpoint\_destination\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| http\_endpoint\_destination\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| http\_endpoint\_destination\_endpoint\_name | string | No | The name of the HTTP endpoint selected as the destination. | 
| http\_endpoint\_destination\_processing\_enabled\_enum | string | No | Indicates whether data processing is enabled. | 
| http\_endpoint\_destination\_processing\_lambda\_arn | string | No | The ARN of the Lambda function that transforms records, taken from the LambdaArn parameter of the Lambda processor. This field is absent when no Lambda processor is configured. | 
| http\_endpoint\_destination\_request\_configuration\_content\_encoding\_enum | string | No | Firehose uses the content encoding to compress the body of a request before sending the request to the destination. | 
| http\_endpoint\_destination\_retry\_options\_duration\_in\_seconds | int | No | The period of time during which Firehose retries to deliver data to the specified destination. | 
| http\_endpoint\_destination\_role\_arn | string | No | Firehose uses this IAM role for all the permissions that the delivery stream needs. | 
| http\_endpoint\_destination\_s3\_backup\_mode\_enum | string | No | Describes the S3 bucket backup options for the data that Firehose delivers to the HTTP endpoint destination. | 
| http\_endpoint\_destination\_s3\_configuration\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| http\_endpoint\_destination\_s3\_configuration\_compression\_format\_enum | string | No | The compression format. | 
| http\_endpoint\_destination\_s3\_configuration\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| http\_endpoint\_destination\_s3\_configuration\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| http\_endpoint\_destination\_s3\_configuration\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| http\_endpoint\_destination\_secrets\_manager\_configuration\_enabled\_enum | string | No | Specifies whether you want to use the secrets manager feature. | 
| http\_endpoint\_destination\_secrets\_manager\_configuration\_role\_arn | string | No | Specifies the role that Firehose assumes when calling the Secrets Manager API operation. | 
| http\_endpoint\_destination\_secrets\_manager\_configuration\_secret\_arn | string | No | The ARN of the secret that stores your credentials. | 
| snowflake\_destination\_buffering\_hints\_interval\_in\_seconds | int | No | Buffer incoming data for the specified period of time, in seconds, before delivering it to the destination. | 
| snowflake\_destination\_buffering\_hints\_size\_in\_megabytes | int | No | Buffer incoming data to the specified size, in MiBs, before delivering it to the destination. | 
| snowflake\_destination\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| snowflake\_destination\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| snowflake\_destination\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| snowflake\_destination\_data\_loading\_option\_enum | string | No | Choose to load JSON keys mapped to table column names or choose to split the JSON payload where content is mapped to a record content column and source metadata is mapped to a record metadata column. | 
| snowflake\_destination\_processing\_enabled\_enum | string | No | Indicates whether data processing is enabled. | 
| snowflake\_destination\_processing\_lambda\_arn | string | No | The ARN of the Lambda function that transforms records, taken from the LambdaArn parameter of the Lambda processor. This field is absent when no Lambda processor is configured. | 
| snowflake\_destination\_retry\_options\_duration\_in\_seconds | int | No | The period of time during which Firehose retries to deliver data to the specified destination. | 
| snowflake\_destination\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Snowflake role. | 
| snowflake\_destination\_s3\_backup\_mode\_enum | string | No | Choose an S3 backup mode. | 
| snowflake\_destination\_s3\_configuration\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| snowflake\_destination\_s3\_configuration\_compression\_format\_enum | string | No | The compression format. | 
| snowflake\_destination\_s3\_configuration\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| snowflake\_destination\_s3\_configuration\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| snowflake\_destination\_s3\_configuration\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 
| snowflake\_destination\_secrets\_manager\_configuration\_enabled\_enum | string | No | Specifies whether you want to use the secrets manager feature. | 
| snowflake\_destination\_secrets\_manager\_configuration\_role\_arn | string | No | Specifies the role that Firehose assumes when calling the Secrets Manager API operation. | 
| snowflake\_destination\_secrets\_manager\_configuration\_secret\_arn | string | No | The ARN of the secret that stores your credentials. | 
| snowflake\_destination\_snowflake\_role\_configuration\_enabled\_enum | string | No | Indicates whether Firehose uses a Snowflake role. | 
| iceberg\_destination\_append\_only\_enum | string | No | Describes whether all incoming data for this delivery stream will be append only (inserts only and not for updates and deletes) for Iceberg delivery. | 
| iceberg\_destination\_buffering\_hints\_interval\_in\_seconds | int | No | Buffer incoming data for the specified period of time, in seconds, before delivering it to the destination. | 
| iceberg\_destination\_buffering\_hints\_size\_in\_megabytes | int | No | Buffer incoming data to the specified size, in MiBs, before delivering it to the destination. | 
| iceberg\_destination\_catalog\_arn | string | No | Specifies the Glue catalog ARN identifier of the destination Apache Iceberg Tables. | 
| iceberg\_destination\_cloudwatch\_logging\_options\_enabled\_enum | string | No | Enables or disables CloudWatch logging. | 
| iceberg\_destination\_cloudwatch\_logging\_options\_log\_group\_name | string | No | The CloudWatch group name for logging. | 
| iceberg\_destination\_cloudwatch\_logging\_options\_log\_stream\_name | string | No | The CloudWatch log stream name for logging. | 
| iceberg\_destination\_processing\_enabled\_enum | string | No | Indicates whether data processing is enabled. | 
| iceberg\_destination\_processing\_lambda\_arn | string | No | The ARN of the Lambda function that transforms records, taken from the LambdaArn parameter of the Lambda processor. This field is absent when no Lambda processor is configured. | 
| iceberg\_destination\_retry\_options\_duration\_in\_seconds | int | No | The period of time during which Firehose retries to deliver data to the specified destination. | 
| iceberg\_destination\_role\_arn | string | No | The Amazon Resource Name (ARN) of the IAM role to be assumed by Firehose for calling Apache Iceberg Tables. | 
| iceberg\_destination\_s3\_backup\_mode\_enum | string | No | Describes how Firehose will backup records. | 
| iceberg\_destination\_s3\_configuration\_bucket\_arn | string | No | The ARN of the S3 bucket. | 
| iceberg\_destination\_s3\_configuration\_compression\_format\_enum | string | No | The compression format. | 
| iceberg\_destination\_s3\_configuration\_error\_output\_prefix | string | No | A prefix that Firehose evaluates and adds to failed records before writing them to S3. | 
| iceberg\_destination\_s3\_configuration\_prefix | string | No | The "YYYY/MM/DD/HH" time format prefix is automatically used for delivered Amazon S3 files. | 
| iceberg\_destination\_s3\_configuration\_role\_arn | string | No | The Amazon Resource Name (ARN) of the Amazon Web Services credentials. | 

## Example queries
<a name="firehose-system-tables-schema-queries"></a>

*Streams by source and destination type*

```sql
SELECT source_type_enum, destination_type_enum, count(*) AS streams
FROM "s3tablescatalog/aws-catalog"."firehose"."delivery_streams"
GROUP BY 1, 2;
```

*Streams by encryption setting*

```sql
SELECT encryption_configuration_status_enum, count(*) AS streams
FROM "s3tablescatalog/aws-catalog"."firehose"."delivery_streams"
GROUP BY 1;
```