

# Setting up Amazon S3 sources

Intelligent ingestion reads structured data and unstructured documents from Amazon Simple Storage Service (Amazon S3), processes their content, and indexes the results in your Amazon OpenSearch Serverless (OpenSearch Serverless) NextGen collection. This topic explains how intelligent ingestion works with Amazon S3, the permissions that ingestion jobs and streams require, and how to create and manage them. For the processing that applies to your content, see [Building knowledge bases with intelligent ingestion](serverless-intelligent-ingestion-knowledge-bases.md) and [Ingesting structured data for analytics and observability](serverless-intelligent-ingestion-structured.md).

**Note**  
The intelligent ingestion commands in this topic, such as `create-ingestion-job` and `create-ingestion-stream`, require a recent version of the AWS CLI. If your installed AWS CLI doesn't recognize these commands, update to the latest version. For more information, see [Installing or updating the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) in the *AWS CLI User Guide*.

**Topics**
+ [How it works](#serverless-intelligent-ingestion-s3-how-it-works)
+ [Availability](#serverless-intelligent-ingestion-s3-availability)
+ [Ingestion jobs](#serverless-intelligent-ingestion-s3-jobs)
+ [Permissions for semantic enrichment destinations](#serverless-intelligent-ingestion-s3-enrichment)
+ [Ingestion streams](#serverless-intelligent-ingestion-s3-streams)
+ [Limitations for ingesting from Amazon S3](#serverless-intelligent-ingestion-s3-limitations)

## How it works
<a name="serverless-intelligent-ingestion-s3-how-it-works"></a>

When you configure intelligent ingestion, you specify a source and a destination. Intelligent ingestion then applies the appropriate processing based on the content:

1. **Source** – An Amazon S3 bucket and, optionally, a key prefix that identifies the objects to ingest. Continuous ingestion also uses an Amazon Simple Queue Service (Amazon SQS) queue to receive Amazon S3 event notifications.

1. **Processing** – The operations that intelligent ingestion applies to your content. Depending on the content, these operations can include parsing, image understanding, chunking, and embedding generation.

1. **Destination** – The OpenSearch Serverless NextGen collection and index where intelligent ingestion writes the processed data.

Intelligent ingestion then performs the applicable stages of the following workflow:

1. Discovers objects in the configured Amazon S3 location.

1. Identifies the supported content type and selects the appropriate processing path.

1. Parses and chunks unstructured objects, such as PDF and Word documents, runs image understanding for images that they contain, and then processes the resulting structured data.

1. Processes structured content, generates vector embeddings, and indexes the results into the OpenSearch Serverless NextGen collection.

1. Writes the processed content, vectors, and source metadata to the target index.

Monitor the ingestion status and the number of objects scanned, indexed, and failed from the Amazon OpenSearch Service console.

## Availability
<a name="serverless-intelligent-ingestion-s3-availability"></a>

With intelligent ingestion, you can use Amazon S3 as a source and OpenSearch Serverless NextGen collections as destinations. You can place the source bucket in the same AWS account as the collection or in another AWS account. Cross-account sources require an AWS Identity and Access Management (IAM) role and resource policies that grant access to the source resources.

For continuous ingestion, configure Amazon S3 event notifications to send supported object events to an Amazon SQS queue. Intelligent ingestion currently doesn't support OpenSearch Serverless Classic collections or OpenSearch Service managed domains as destinations.

## Ingestion jobs
<a name="serverless-intelligent-ingestion-s3-jobs"></a>

Run a one-time ingestion job to load or reload an existing Amazon S3 dataset into your OpenSearch Serverless NextGen collection. An ingestion job scans the configured bucket, and optionally a key prefix, processes the supported objects that it finds, and then completes.

An ingestion job doesn't use a separate ingestion role. The identity that creates the job provides the access to the source bucket and the target index. Before you create a job, configure that identity's IAM permissions and grant it access in the collection's data access policy as described in the following sections.

### Job caller permissions
<a name="serverless-intelligent-ingestion-s3-jobs-caller"></a>

Grant the IAM identity that creates and manages ingestion jobs the following permissions policy. The policy allows the identity to call the ingestion job APIs on the collection, access the collection's data plane, and read the source Amazon S3 bucket. Replace the {{placeholder values}} with your own information:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "IngestionJobApis",
      "Effect": "Allow",
      "Action": [
        "aoss:CreateIngestionJob",
        "aoss:GetIngestionJob",
        "aoss:ListIngestionJobs",
        "aoss:CancelIngestionJob"
      ],
      "Resource": [
        "arn:aws:aoss:{{region}}:{{111122223333}}:collection/{{collection-id}}",
        "arn:aws:aoss:{{region}}:{{111122223333}}:collection/{{collection-id}}/*"
      ]
    },
    {
      "Sid": "CollectionDataPlane",
      "Effect": "Allow",
      "Action": "aoss:APIAccessAll",
      "Resource": "arn:aws:aoss:{{region}}:{{111122223333}}:collection/{{collection-id}}"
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
+ {{111122223333}} – Your AWS account ID.
+ {{collection-id}} – The ID of the target OpenSearch Serverless NextGen collection.
+ {{amzn-s3-demo-bucket}} – The name of the source Amazon S3 bucket.

### Job access policy
<a name="serverless-intelligent-ingestion-s3-jobs-dap"></a>

In addition to the IAM permissions, the caller identity must be listed as a principal in a data access policy on the collection. The policy must allow the identity to create and write to the target index. The following data access policy rules grant the minimum index permissions that an ingestion job requires, plus `aoss:ReadDocument` so that you can query the target index to verify the results. Replace the {{placeholder values}} with your own information:

```json
[
  {
    "Rules": [
      {
        "ResourceType": "index",
        "Resource": [
          "index/{{collection-name}}/{{index-name}}*"
        ],
        "Permission": [
          "aoss:CreateIndex",
          "aoss:DescribeIndex",
          "aoss:UpdateIndex",
          "aoss:WriteDocument",
          "aoss:ReadDocument"
        ]
      }
    ],
    "Principal": [
      "arn:aws:iam::{{111122223333}}:role/{{caller-role-name}}"
    ]
  }
]
```

Scope the index resource to cover both the target index and the failure index. Intelligent ingestion writes documents that fail processing to a failure index named `{{index-name}}-ingestion-failures`.

If the target index uses automatic semantic enrichment, the caller identity needs additional collection and model permissions. For more information, see [Permissions for semantic enrichment destinations](#serverless-intelligent-ingestion-s3-enrichment).

### Running an ingestion job
<a name="serverless-intelligent-ingestion-s3-jobs-run"></a>

You can create an ingestion job from the OpenSearch Service console or with the AWS Command Line Interface (AWS CLI). Before you begin, configure the caller permissions and the data access policy described in the preceding sections.

**To create an ingestion job (console)**

1. Sign in to the [OpenSearch Service console](https://console.aws.amazon.com/aos/home#opensearch/collections).

1. Open the collection.

1. On the **Ingestion** tab, choose **Create ingestion job**.

1. Select **One-time job**, and then configure the source, processing behavior, and destination index.

The new job appears on the **Ingestion** tab and starts processing immediately.

Alternatively, the following AWS CLI command creates the ingestion job. Specify the source bucket by its ARN, and optionally a key prefix that limits the objects to scan. For more information about this operation, see [CreateIngestionJob](https://docs.aws.amazon.com/opensearch-service/latest/ServerlessAPIReference/API_CreateIngestionJob.html). Replace the {{placeholder values}} with your own information:

```sh
aws opensearchserverless create-ingestion-job \
    --collection-id {{collection-id}} \
    --ingestion-job-name {{my-ingestion-job}} \
    --index-name {{my-index}} \
    --source '{"s3":{"bucket":"arn:aws:s3:::{{amzn-s3-demo-bucket}}","bucketOwnerAccountId":"{{111122223333}}","keyPrefix":"{{data/}}"}}' \
    --region {{region}}
```

This command includes the following placeholders:
+ {{collection-id}} – The ID of the target OpenSearch Serverless NextGen collection.
+ {{my-ingestion-job}} – A name that you choose for the job.
+ {{my-index}} – The index where intelligent ingestion writes the processed data.
+ {{amzn-s3-demo-bucket}} – The name of the source Amazon S3 bucket.
+ {{111122223333}} – The AWS account ID of the bucket owner.
+ {{data/}} – An optional key prefix that limits the objects to scan.
+ {{region}} – The AWS Region of the collection.

The job starts immediately and runs until it processes the matching objects. Depending on the number and size of the objects, the job can take several minutes or longer to complete. To monitor its progress, run the following AWS CLI command with the `ingestionJobId` value from the create response. For more information about this operation, see [GetIngestionJob](https://docs.aws.amazon.com/opensearch-service/latest/ServerlessAPIReference/API_GetIngestionJob.html). The job status changes to `COMPLETED` when processing finishes:

```sh
aws opensearchserverless get-ingestion-job \
    --collection-id {{collection-id}} \
    --ingestion-job-id {{ingestion-job-id}} \
    --region {{region}}
```

After the job completes, query the target index to verify the results.

## Permissions for semantic enrichment destinations
<a name="serverless-intelligent-ingestion-s3-enrichment"></a>

When the target index has automatic semantic enrichment enabled, such as for a knowledge base, the identity that writes the documents — the caller identity for an ingestion job, or the ingestion role for an ingestion stream — needs collection and model permissions in the data access policy, in addition to the index permissions described in the preceding sections. For these permissions, see [Step 3: Configure permissions](serverless-intelligent-ingestion-knowledge-bases.md#serverless-intelligent-ingestion-kb-permissions) in the knowledge base use case documentation.

## Ingestion streams
<a name="serverless-intelligent-ingestion-s3-streams"></a>

Create an ingestion stream to keep your index synchronized as new Amazon S3 objects arrive. A stream reads Amazon S3 event notifications from an Amazon Simple Queue Service (Amazon SQS) queue and processes the new objects continuously. Before you create a stream, configure Amazon S3 event notifications on the source bucket to send supported object events to an Amazon SQS queue.

Unlike an ingestion job, an ingestion stream uses a dedicated IAM ingestion role. You pass this role when you create the stream, and intelligent ingestion assumes it to read from the queue and the bucket and to write to the target index. You configure two identities for a stream: the ingestion role that the service assumes, and the caller identity that creates the stream and passes the role.

### Configuring Amazon S3 event notifications
<a name="serverless-intelligent-ingestion-s3-streams-events"></a>

An ingestion stream reads object-created events (`s3:ObjectCreated:*`) from an Amazon SQS queue. Before you create the stream, create a standard Amazon SQS queue in the same AWS Region as the bucket, allow Amazon S3 to send messages to it, and configure the bucket to send object-created events to the queue.

Attach the following access policy to the queue. The policy allows Amazon S3 to send event notifications for the source bucket to the queue. Replace the {{placeholder values}} with your own information:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:{{region}}:{{111122223333}}:{{queue-name}}",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::{{amzn-s3-demo-bucket}}" },
        "StringEquals": { "aws:SourceAccount": "{{111122223333}}" }
      }
    }
  ]
}
```

Then configure the event notifications on the bucket. The following AWS CLI command sends all object-created events to the queue. The optional prefix filter limits the notifications to the objects that the stream ingests — if you use one, match it to the key prefix that you configure on the stream:

```sh
aws s3api put-bucket-notification-configuration \
    --bucket {{amzn-s3-demo-bucket}} \
    --notification-configuration '{
      "QueueConfigurations": [
        {
          "QueueArn": "arn:aws:sqs:{{region}}:{{111122223333}}:{{queue-name}}",
          "Events": ["s3:ObjectCreated:*"],
          "Filter": {
            "Key": {
              "FilterRules": [
                { "Name": "prefix", "Value": "{{data/}}" }
              ]
            }
          }
        }
      ]
    }' \
    --region {{region}}
```

For more information about Amazon S3 event notifications, see [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html) in the *Amazon S3 User Guide*.

### Stream ingestion role
<a name="serverless-intelligent-ingestion-s3-streams-role"></a>

The ingestion role must trust the intelligent ingestion service so the service can assume it. Attach the following trust policy to the ingestion role. The `aws:SourceArn` condition provides confused-deputy protection by limiting the role to ingestion streams in your collection. Replace the {{placeholder values}} with your own information:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "aoss.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "ArnLike": {
          "aws:SourceArn": "arn:aws:aoss:{{region}}:{{111122223333}}:collection/{{collection-id}}/ingestion-stream/*"
        }
      }
    }
  ]
}
```

This trust policy includes the following placeholders:
+ {{region}} – The AWS Region of the collection.
+ {{111122223333}} – Your AWS account ID.
+ {{collection-id}} – The ID of the target OpenSearch Serverless NextGen collection.

Grant the ingestion role the following permissions policy. The policy allows the role to receive and delete messages from the Amazon SQS queue, read the source Amazon S3 bucket, and access the collection's data plane. Replace the {{placeholder values}} with your own information:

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
    },
    {
      "Sid": "CollectionDataPlane",
      "Effect": "Allow",
      "Action": "aoss:APIAccessAll",
      "Resource": "arn:aws:aoss:{{region}}:{{111122223333}}:collection/{{collection-id}}"
    }
  ]
}
```

This permissions policy includes the following additional placeholders:
+ {{queue-name}} – The name of the Amazon SQS queue that receives the Amazon S3 event notifications.
+ {{amzn-s3-demo-bucket}} – The name of the source Amazon S3 bucket.

### Stream caller permissions
<a name="serverless-intelligent-ingestion-s3-streams-caller"></a>

Grant the IAM identity that creates and manages ingestion streams the following permissions policy. The policy allows the identity to call the ingestion stream APIs on the collection and to pass the ingestion role to the service. Replace the {{placeholder values}} with your own information:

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
        "aoss:CreateIngestionStream",
        "aoss:GetIngestionStream",
        "aoss:ListIngestionStreams",
        "aoss:DeleteIngestionStream"
      ],
      "Resource": [
        "arn:aws:aoss:{{region}}:{{111122223333}}:collection/{{collection-id}}",
        "arn:aws:aoss:{{region}}:{{111122223333}}:collection/{{collection-id}}/*"
      ]
    }
  ]
}
```

This permissions policy includes the following placeholders:
+ {{111122223333}} – Your AWS account ID.
+ {{ingestion-role-name}} – The name of the ingestion role that the service assumes.
+ {{collection-id}} – The ID of the target OpenSearch Serverless NextGen collection.

### Stream access policy
<a name="serverless-intelligent-ingestion-s3-streams-dap"></a>

The ingestion role must also be listed as a principal in a data access policy on the collection. Because the service assumes the ingestion role to write documents, grant the index permissions to the ingestion role, not to the caller identity. The following data access policy rules grant the minimum index permissions that an ingestion stream requires. Replace the {{placeholder values}} with your own information:

```json
[
  {
    "Rules": [
      {
        "ResourceType": "index",
        "Resource": [
          "index/{{collection-name}}/{{index-name}}*"
        ],
        "Permission": [
          "aoss:CreateIndex",
          "aoss:DescribeIndex",
          "aoss:UpdateIndex",
          "aoss:WriteDocument"
        ]
      }
    ],
    "Principal": [
      "arn:aws:iam::{{111122223333}}:role/{{ingestion-role-name}}"
    ]
  }
]
```

Scope the index resource to cover both the target index and the failure index. Intelligent ingestion writes documents that fail processing to a failure index named `{{index-name}}-ingestion-failures`.

This rule grants access to the ingestion role only. To query the target index yourself and verify the results, also add a rule that grants your own caller identity `aoss:ReadDocument` on the index.

If the target index uses automatic semantic enrichment, the ingestion role needs additional collection and model permissions. For more information, see [Permissions for semantic enrichment destinations](#serverless-intelligent-ingestion-s3-enrichment).

### Creating an ingestion stream
<a name="serverless-intelligent-ingestion-s3-streams-run"></a>

You can create an ingestion stream from the OpenSearch Service console or with the AWS CLI. Before you begin, configure the ingestion role, caller permissions, data access policy, and Amazon S3 event notifications described in the preceding sections.

**Important**  
Create the data access policy several minutes before you create the stream, and allow it to finish propagating. With **Backfill then stream**, the initial scan of existing objects starts seconds after stream creation and runs only once — it doesn't retry objects that fail. If the scan runs before the policy has propagated, the stream reports a `DESTINATION_ACCESS_DENIED` alert with every existing object counted as failed. There is no command to re-run the scan; to recover, delete the stream and create a new one with a different name.

**To create an ingestion stream (console)**

1. Sign in to the [OpenSearch Service console](https://console.aws.amazon.com/aos/home#opensearch/collections).

1. Open the collection.

1. On the **Ingestion** tab, create a stream by using **Continuous streaming**.

1. (Optional) To also process the objects that already exist in the Amazon S3 location, use **Backfill then stream** instead.

The new stream appears on the **Ingestion** tab with a status of **Active**.

Alternatively, the following AWS CLI command creates the ingestion stream. Specify the Amazon SQS queue that receives the Amazon S3 event notifications and the ingestion role that the service assumes. For more information about this operation, see [CreateIngestionStream](https://docs.aws.amazon.com/opensearch-service/latest/ServerlessAPIReference/API_CreateIngestionStream.html). Replace the {{placeholder values}} with your own information:

```sh
aws opensearchserverless create-ingestion-stream \
    --collection-id {{collection-id}} \
    --ingestion-stream-name {{my-ingestion-stream}} \
    --index-name {{my-index}} \
    --role-arn arn:aws:iam::{{111122223333}}:role/{{ingestion-role-name}} \
    --source '{"s3":{"sqsArn":"arn:aws:sqs:{{region}}:{{111122223333}}:{{queue-name}}"}}' \
    --region {{region}}
```

This command includes the following placeholders:
+ {{collection-id}} – The ID of the target OpenSearch Serverless NextGen collection.
+ {{my-ingestion-stream}} – A name that you choose for the stream.
+ {{my-index}} – The index where intelligent ingestion writes the processed data.
+ {{111122223333}} – Your AWS account ID.
+ {{ingestion-role-name}} – The name of the ingestion role that the service assumes.
+ {{queue-name}} – The name of the Amazon SQS queue that receives the Amazon S3 event notifications.
+ {{region}} – The AWS Region of the collection.

The preceding command creates a **Continuous streaming** stream that processes only new objects. To create a **Backfill then stream** stream, which also ingests the objects that already exist in the bucket, add a `buckets` entry to the source with `initialScan` set to `ENABLED`:

```sh
aws opensearchserverless create-ingestion-stream \
    --collection-id {{collection-id}} \
    --ingestion-stream-name {{my-ingestion-stream}} \
    --index-name {{my-index}} \
    --role-arn arn:aws:iam::{{111122223333}}:role/{{ingestion-role-name}} \
    --source '{"s3":{"sqsArn":"arn:aws:sqs:{{region}}:{{111122223333}}:{{queue-name}}","buckets":[{"bucket":"arn:aws:s3:::{{amzn-s3-demo-bucket}}","bucketOwnerAccountId":"{{111122223333}}","initialScan":"ENABLED"}]}}' \
    --region {{region}}
```

The `initialScan` setting performs a one-time scan of the objects that already exist in the bucket, and the stream then continues processing new-object notifications from the queue. Specify the bucket by its ARN in the `bucket` field.

The stream becomes active and processes new objects as their event notifications arrive on the queue. To monitor the stream, run the following AWS CLI command with the `ingestionStreamId` value from the create response. For more information about this operation, see [GetIngestionStream](https://docs.aws.amazon.com/opensearch-service/latest/ServerlessAPIReference/API_GetIngestionStream.html). The response includes the stream status and the count of objects discovered, ingested, and failed:

```sh
aws opensearchserverless get-ingestion-stream \
    --collection-id {{collection-id}} \
    --ingestion-stream-id {{ingestion-stream-id}} \
    --region {{region}}
```

### Deleting an ingestion stream
<a name="serverless-intelligent-ingestion-s3-streams-delete"></a>

An ingestion stream continues to run until you delete it. Ingestion jobs don't require cleanup, because a job completes and stops ingestion after it processes the data. To stop a job before it completes, cancel it with the `cancel-ingestion-job` command. For more information about that operation, see [CancelIngestionJob](https://docs.aws.amazon.com/opensearch-service/latest/ServerlessAPIReference/API_CancelIngestionJob.html). When you no longer need a stream, delete it to stop processing and avoid incurring further charges.

To delete an ingestion stream from the console, open the collection, and then on the **Ingestion** tab, select the stream and delete it. Alternatively, the following AWS CLI command deletes the ingestion stream. For more information about this operation, see [DeleteIngestionStream](https://docs.aws.amazon.com/opensearch-service/latest/ServerlessAPIReference/API_DeleteIngestionStream.html). Replace the {{placeholder values}} with your own information:

```sh
aws opensearchserverless delete-ingestion-stream \
    --collection-id {{collection-id}} \
    --ingestion-stream-id {{ingestion-stream-id}} \
    --region {{region}}
```

Deleting a stream stops ingestion of new objects. It doesn't delete the data that the stream already wrote to the index, the Amazon SQS queue, or the source Amazon S3 bucket.

**Note**  
A deleted stream remains visible in `list-ingestion-streams` output with a `DELETED` status for approximately 24 hours, and its name stays reserved for that same period. To re-create a stream sooner, use a different name.

## Limitations for ingesting from Amazon S3
<a name="serverless-intelligent-ingestion-s3-limitations"></a>

Intelligent ingestion from Amazon S3 has the following limitations:
+ Source objects must be uncompressed.
+ Supported content formats and size limits depend on the use case. For more information, see [Limitations for document ingestion](serverless-intelligent-ingestion-knowledge-bases.md#serverless-intelligent-ingestion-kb-limitations) and [Limitations for structured data](serverless-intelligent-ingestion-structured.md#serverless-intelligent-ingestion-structured-limitations).