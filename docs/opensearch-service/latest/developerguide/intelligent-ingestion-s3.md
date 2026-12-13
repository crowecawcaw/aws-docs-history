

# Ingesting from Amazon S3

Intelligent ingestion reads structured data from Amazon Simple Storage Service (Amazon S3), processes its content, and indexes the results in your Amazon OpenSearch Service domain. This topic explains how intelligent ingestion works with Amazon S3 and the content that it processes. For example, you can make product catalogs, application records, or exported datasets that you store in Amazon S3 searchable without building and maintaining an ingestion pipeline.

**Topics**
+ [How it works](#intelligent-ingestion-s3-how-it-works)
+ [Supported content](#intelligent-ingestion-s3-supported-content)
+ [Availability](#intelligent-ingestion-s3-availability)
+ [Ingestion jobs](#intelligent-ingestion-s3-jobs)
+ [Ingestion streams](#intelligent-ingestion-s3-streams)
+ [Limitations for ingesting from Amazon S3](#intelligent-ingestion-s3-limitations)

## How it works
<a name="intelligent-ingestion-s3-how-it-works"></a>

When you configure intelligent ingestion, you specify a source and a destination. Intelligent ingestion then applies the appropriate processing to your structured content:

Source  
An Amazon S3 bucket and, optionally, a key prefix that identifies the objects to ingest. Continuous ingestion also uses an Amazon Simple Queue Service (Amazon SQS) queue to receive Amazon S3 event notifications.

Processing  
The processing that intelligent ingestion applies to your content, such as reading structured records, applying transformations, and generating sparse vector embeddings for fields that have automatic semantic enrichment enabled.

Destination  
The OpenSearch Service domain and index where intelligent ingestion writes the processed data.

Intelligent ingestion then performs the following workflow:

1. Discovers objects in the configured Amazon S3 location.

1. Identifies the supported structured content type and reads the records.

1. Applies the configured transformations and generates sparse vector embeddings through automatic semantic enrichment on enabled fields.

1. Writes the processed documents and source metadata to the target index on the domain.

In the Amazon OpenSearch Service console or with the ingestion APIs, you can monitor the ingestion status and the number of objects that intelligent ingestion discovers, ingests, and fails to process.

## Supported content
<a name="intelligent-ingestion-s3-supported-content"></a>

Intelligent ingestion for domains processes structured data. The processing behavior depends on the source content and the options that you select.

### Structured data
<a name="intelligent-ingestion-s3-structured-data"></a>

For supported structured formats, you can use intelligent ingestion to:
+ Read records from JSON, newline-delimited JSON (NDJSON), and JSON array objects.
+ Apply supported field and document transformations.
+ Generate sparse vector embeddings for top-level text fields that have automatic semantic enrichment enabled on the target index.
+ Index the transformed documents and retain source information as metadata so applications can identify the original Amazon S3 object.

### Preparing an index for semantic enrichment
<a name="intelligent-ingestion-s3-semantic-index"></a>

To generate embeddings, create the target index with semantic enrichment enabled on the text fields before you run the ingestion job or stream. If the index doesn't exist when ingestion starts, intelligent ingestion creates it without semantic enrichment and indexes documents without embeddings.

Automatic semantic enrichment requires a domain that runs OpenSearch 2.19 or later with the latest service software update, and it needs its own permissions. For more information, see [Configuring permissions for automatic semantic enrichment](opensearch-semantic-enrichment.md#opensearch-semantic-enrichment-permissions).

The following AWS CLI command creates an index with semantic enrichment enabled on a text field. Replace the {{placeholder values}} with your own information:

```sh
aws opensearch create-index \
    --domain-name {{my-domain}} \
    --index-name {{my-index}} \
    --index-schema '{
      "mappings": {
        "properties": {
          "{{description}}": {
            "type": "text",
            "semantic_enrichment": {
              "status": "ENABLED",
              "language_options": "english"
            }
          }
        }
      }
    }' \
    --region {{region}}
```

This command includes the following placeholders:
+ {{my-domain}} – The name of the target domain.
+ {{my-index}} – The name of the index to create.
+ {{description}} – The name of the top-level text field to enrich.
+ {{region}} – The AWS Region of the domain.

Set `language_options` to `english` for English content, or to `multi-lingual` for other supported languages. For the list of supported languages, see [Languages Supported](opensearch-semantic-enrichment.md#semantic-enrichment-languages).

Semantic enrichment applies only to top-level text fields. For setup details, see [Set up an automatic semantic enrichment index for domains](opensearch-semantic-enrichment.md#semantic-enrichment-index-setup).

## Availability
<a name="intelligent-ingestion-s3-availability"></a>

With intelligent ingestion, you can use Amazon S3 as a source and Amazon OpenSearch Service domains as destinations. The destination domain must have fine-grained access control enabled. You can place the source bucket in the same AWS account as the domain or in another AWS account. For a cross-account bucket, specify the bucket owner's account ID. Grant access to the source resources with AWS Identity and Access Management (IAM) and Amazon S3 resource policies.

For continuous ingestion, configure Amazon S3 event notifications to send supported object events to an Amazon SQS queue. A single ingestion stream can ingest from up to five Amazon S3 buckets that send event notifications to the same queue.

## Ingestion jobs
<a name="intelligent-ingestion-s3-jobs"></a>

Run a one-time ingestion job to load or reload an existing Amazon S3 dataset into your OpenSearch Service domain. An ingestion job scans the configured bucket, and optionally a key prefix. It processes the supported objects that it finds, and then completes. Use a job when you want to load or refresh data on demand without setting up event notifications.

When you create an ingestion job, you don't need a separate ingestion role. Your identity provides access to the source bucket and the target index. Before you create a job, configure your IAM permissions and map your identity to a fine-grained access control role that can write to the target index, as described in the following sections.

### Job caller permissions
<a name="intelligent-ingestion-s3-jobs-caller"></a>

The following JSON policy grants the IAM identity that creates and manages ingestion jobs permission to call the ingestion job operations, such as `CreateIngestionJob`, and to read the source Amazon S3 bucket. Replace the {{placeholder values}} with your own information:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "IngestionJobApis",
      "Effect": "Allow",
      "Action": [
        "es:CreateIngestionJob",
        "es:GetIngestionJob",
        "es:ListIngestionJobs",
        "es:CancelIngestionJob"
      ],
      "Resource": "arn:aws:es:{{region}}:{{111122223333}}:domain/{{my-domain}}"
    },
    {
      "Sid": "ReadSourceBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::{{amzn-s3-demo-bucket}}",
        "arn:aws:s3:::{{amzn-s3-demo-bucket}}/*"
      ]
    }
  ]
}
```

This permissions policy includes the following placeholders:
+ {{region}} – The AWS Region of the domain.
+ {{111122223333}} – Your AWS account ID.
+ {{my-domain}} – The name of the target domain.
+ {{amzn-s3-demo-bucket}} – The name of the source Amazon S3 bucket.

### Mapping the caller to a fine-grained access control role
<a name="intelligent-ingestion-s3-jobs-fgac"></a>

In addition to the IAM permissions, the caller identity must be mapped to a fine-grained access control role that can create and write to the target index. Because intelligent ingestion is native to the domain, it writes through the domain's fine-grained access control rather than a separate access policy.

Create or select a role that grants the minimum index permissions that an ingestion job requires on the target index, and map the caller's IAM ARN to that role. At a minimum, the role needs permissions to create the index and write documents to it, including the failure index. For more information about creating roles and mapping identities, see [Fine-grained access control in Amazon OpenSearch Service](fgac.md).

Scope the role's index permissions to cover both the target index and the failure index. Intelligent ingestion writes documents that fail processing to a failure index named `{{index-name}}-ingestion-failures`.

### Running an ingestion job
<a name="intelligent-ingestion-s3-jobs-run"></a>

You can create an ingestion job from the OpenSearch Service console or with the AWS Command Line Interface (AWS CLI). Before you begin, configure the caller permissions and the fine-grained access control role mapping described in the preceding sections.

**To create an ingestion job (console)**

1. Open the Amazon OpenSearch Service console at [https://console.aws.amazon.com/aos/home](https://console.aws.amazon.com/aos/home).

1. Choose the name of the domain that you want to ingest data into.

1. On the **Ingestion** tab, choose **Create ingestion job**.

1. Choose **One-time job**.

1. Configure the job:

   1. For the source, specify the Amazon S3 bucket and, optionally, a key prefix.

   1. For processing, choose the transformations to apply.

   1. For the destination, specify the target index.

1. Review the settings, and then create the job.

The job appears on the **Ingestion** tab and starts processing immediately.

If you get an access denied error, grant your identity the required IAM permissions. Then map it to a fine-grained access control role that can write to the target index and the failure index.

Alternatively, the following AWS CLI command creates the ingestion job. Specify the source bucket, and optionally a key prefix that limits the objects to scan. Replace the {{placeholder values}} with your own information:

```sh
aws opensearch create-ingestion-job \
    --domain-name {{my-domain}} \
    --ingestion-job-name {{my-ingestion-job}} \
    --index-name {{my-index}} \
    --source '{"S3":{"Bucket":"{{amzn-s3-demo-bucket}}","BucketOwnerAccountId":"{{111122223333}}","KeyPrefix":"{{data/}}"}}' \
    --region {{region}}
```

This command includes the following placeholders:
+ {{my-domain}} – The name of the target domain.
+ {{my-ingestion-job}} – A name that you choose for the job.
+ {{my-index}} – The index where intelligent ingestion writes the processed data.
+ {{amzn-s3-demo-bucket}} – The name of the source Amazon S3 bucket.
+ {{111122223333}} – The AWS account ID of the bucket owner.
+ {{data/}} – An optional key prefix that limits the objects to scan.
+ {{region}} – The AWS Region of the domain.

The job starts immediately and runs until it processes the matching objects. Depending on the number and size of the objects, the job can take several minutes or longer to complete. To monitor its progress, run the following AWS CLI command. Use the `IngestionJobId` value from the create response. The job status changes to `COMPLETED` when processing finishes:

```sh
aws opensearch get-ingestion-job \
    --domain-name {{my-domain}} \
    --ingestion-job-id {{ingestion-job-id}} \
    --region {{region}}
```

After the job completes, query the target index to verify the results.

## Ingestion streams
<a name="intelligent-ingestion-s3-streams"></a>

Create an ingestion stream to keep your index synchronized as new Amazon S3 objects arrive. A stream reads Amazon S3 event notifications from an Amazon SQS queue and processes the new objects continuously. Before you create a stream, configure Amazon S3 event notifications on each source bucket to send supported object events to an Amazon SQS queue. A single stream can read from up to five buckets.

Unlike an ingestion job, an ingestion stream uses two identities:
+ The ingestion role, a dedicated IAM role that the service assumes to read the Amazon SQS queue and the source buckets. The ingestion role must also be mapped to a fine-grained access control role that can write to the target index.
+ The caller identity, the IAM identity that creates the stream and passes the ingestion role to the service.

### Stream ingestion role
<a name="intelligent-ingestion-s3-streams-role"></a>

The following JSON policy is the trust policy for the ingestion role, which allows the Amazon OpenSearch Service service to assume the role. The `aws:SourceArn` condition helps prevent the confused deputy problem by limiting the role to ingestion streams on your domain. Attach the trust policy to the ingestion role, and replace the {{placeholder values}} with your own information:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "opensearchservice.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringLike": {
          "aws:SourceArn": "arn:aws:es:{{region}}:{{111122223333}}:domain/{{my-domain}}/ingestion-stream/*"
        }
      }
    }
  ]
}
```

The following JSON policy grants the ingestion role permission to receive and delete messages from the Amazon SQS queue, such as `ReceiveMessage` and `DeleteMessage`. It also grants permission to read the source Amazon S3 buckets. Replace the {{placeholder values}} with your own information:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueUrl",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:{{region}}:{{111122223333}}:{{queue-name}}"
    },
    {
      "Sid": "ReadSourceBuckets",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::{{amzn-s3-demo-bucket}}",
        "arn:aws:s3:::{{amzn-s3-demo-bucket}}/*"
      ]
    }
  ]
}
```

The ingestion role must also be mapped to a fine-grained access control role that can create and write to the target index and the failure index. For more information about fine-grained access control, see [Fine-grained access control in Amazon OpenSearch Service](fgac.md).

### Stream caller permissions
<a name="intelligent-ingestion-s3-streams-caller"></a>

The following JSON policy grants the IAM identity that creates and manages ingestion streams permission to call the ingestion stream operations, such as `CreateIngestionStream`, and to pass the ingestion role to the service. Replace the {{placeholder values}} with your own information:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassIngestionRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::{{111122223333}}:role/{{ingestion-role-name}}"
    },
    {
      "Sid": "IngestionStreamApis",
      "Effect": "Allow",
      "Action": [
        "es:CreateIngestionStream",
        "es:GetIngestionStream",
        "es:ListIngestionStreams",
        "es:DeleteIngestionStream"
      ],
      "Resource": "arn:aws:es:{{region}}:{{111122223333}}:domain/{{my-domain}}"
    }
  ]
}
```

### Creating an ingestion stream
<a name="intelligent-ingestion-s3-streams-run"></a>

You can create an ingestion stream from the OpenSearch Service console or with the AWS CLI. Before you begin, configure the ingestion role, caller permissions, fine-grained access control role mapping, and Amazon S3 event notifications described in the preceding sections.

**To create an ingestion stream (console)**

1. Open the Amazon OpenSearch Service console at [https://console.aws.amazon.com/aos/home](https://console.aws.amazon.com/aos/home).

1. Choose the name of the domain that you want to ingest data into.

1. On the **Ingestion** tab, choose **Continuous streaming**.

1. For the source, specify the Amazon SQS queue that receives the Amazon S3 event notifications, and add up to five source buckets.

1. (Optional) To also process the objects that already exist in a bucket, enable an initial scan for that bucket.

1. Choose the ingestion role that the service assumes.

1. For the destination, specify the target index.

1. Review the settings, and then create the stream.

The new stream appears on the **Ingestion** tab with a status of **Active**.

If you get an access denied error, grant the ingestion role the required IAM permissions. Then map it to a fine-grained access control role that can write to the target index and the failure index.

Alternatively, the following AWS CLI command creates the ingestion stream. Specify the Amazon SQS queue that receives the Amazon S3 event notifications, the source buckets, and the ingestion role that the service assumes. The example sets `InitialScan` to `ENABLED`. With this setting, the stream processes the objects that already exist in the bucket before it processes new-object notifications. To ingest only new objects, set it to `DISABLED`. Replace the {{placeholder values}} with your own information:

```sh
aws opensearch create-ingestion-stream \
    --domain-name {{my-domain}} \
    --ingestion-stream-name {{my-ingestion-stream}} \
    --index-name {{my-index}} \
    --role-arn arn:aws:iam::{{111122223333}}:role/{{ingestion-role-name}} \
    --source '{"S3":{"SqsArn":"arn:aws:sqs:{{region}}:{{111122223333}}:{{queue-name}}","Buckets":[{"Bucket":"{{amzn-s3-demo-bucket}}","BucketOwnerAccountId":"{{111122223333}}","InitialScan":"ENABLED"}]}}' \
    --region {{region}}
```

This command includes the following placeholders:
+ {{my-domain}} – The name of the target domain.
+ {{my-ingestion-stream}} – A name that you choose for the stream.
+ {{my-index}} – The index where intelligent ingestion writes the processed data.
+ {{111122223333}} – Your AWS account ID (and the bucket owner's account ID).
+ {{ingestion-role-name}} – The name of the ingestion role that the service assumes.
+ {{queue-name}} – The name of the Amazon SQS queue that receives the Amazon S3 event notifications.
+ {{amzn-s3-demo-bucket}} – The name of a source Amazon S3 bucket. You can specify up to five buckets.
+ {{region}} – The AWS Region of the domain.

The stream becomes active and processes new objects as their event notifications arrive on the queue. To monitor the stream, run the following AWS CLI command. Use the `IngestionStreamId` value from the create response. The response includes the stream status and the count of objects discovered, ingested, and failed:

```sh
aws opensearch get-ingestion-stream \
    --domain-name {{my-domain}} \
    --ingestion-stream-id {{ingestion-stream-id}} \
    --region {{region}}
```

### Deleting an ingestion stream
<a name="intelligent-ingestion-s3-streams-delete"></a>

An ingestion stream continues to run until you delete it. Ingestion jobs don't require cleanup, because a job completes and stops ingestion after it processes the data. To stop a job before it completes, cancel it with the `cancel-ingestion-job` command. When you no longer need a stream, delete it to stop processing.

**To delete an ingestion stream (console)**

1. Open the Amazon OpenSearch Service console at [https://console.aws.amazon.com/aos/home](https://console.aws.amazon.com/aos/home).

1. Choose the name of the domain.

1. On the **Ingestion** tab, select the stream.

1. Delete the stream.

Alternatively, the following AWS CLI command deletes the ingestion stream. Replace the {{placeholder values}} with your own information:

```sh
aws opensearch delete-ingestion-stream \
    --domain-name {{my-domain}} \
    --ingestion-stream-id {{ingestion-stream-id}} \
    --region {{region}}
```

Deleting a stream stops ingestion of new objects. It doesn't delete the data that the stream already wrote to the index, the Amazon SQS queue, or the source Amazon S3 buckets.

## Limitations for ingesting from Amazon S3
<a name="intelligent-ingestion-s3-limitations"></a>

The following table describes the limitations of intelligent ingestion from Amazon S3.


| Limitation | Details | 
| --- | --- | 
| Content types | Supports structured data only. Document formats such as PDF and Word are not supported. | 
| Structured data formats | Supports only JSON, NDJSON, and JSON array | 
| Compressed objects | Supports only uncompressed objects | 
| Buckets per stream | An ingestion stream can ingest from up to five Amazon S3 buckets | 
| Access control | The destination domain must have fine-grained access control enabled | 