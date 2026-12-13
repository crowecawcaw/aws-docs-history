

# Overview of Amazon OpenSearch Service intelligent ingestion

Amazon OpenSearch Service intelligent ingestion is a native, on-demand capability that makes structured data from supported data sources searchable in your OpenSearch Service domains. You choose a data source, such as Amazon Simple Storage Service (Amazon S3), select how to process the data, and specify a target index on your domain. Intelligent ingestion discovers the source objects, processes their content, and indexes the results for you.

Intelligent ingestion processes structured data. For supported structured formats, it can apply transformations and generate sparse vector embeddings through automatic semantic enrichment before it indexes the documents. For more information about automatic semantic enrichment, see [Automatic semantic enrichment for Amazon OpenSearch Service](opensearch-semantic-enrichment.md).

Intelligent ingestion is native to your OpenSearch Service domain, so it doesn't require a separate ingestion pipeline or additional infrastructure, and it scales processing with your workload. For a managed pipeline that you configure and operate yourself, see [Overview of Amazon OpenSearch Ingestion](ingestion.md).

**Supported data sources**

Before you configure ingestion, confirm that your source is supported. Intelligent ingestion supports the following data sources:
+ [Ingesting from Amazon S3](intelligent-ingestion-s3.md)

**Topics**
+ [Getting started with intelligent ingestion](#intelligent-ingestion-getting-started)
+ [Benefits of intelligent ingestion](#intelligent-ingestion-benefits)
+ [Comparison with OpenSearch Ingestion](#intelligent-ingestion-comparison)
+ [Ingestion patterns](#intelligent-ingestion-modes)
+ [Intelligent ingestion pricing](#intelligent-ingestion-pricing)
+ [Supported AWS Regions](#intelligent-ingestion-regions)
+ [Limitations](#intelligent-ingestion-limitations)
+ [Ingesting from Amazon S3](intelligent-ingestion-s3.md)
+ [Security in intelligent ingestion](intelligent-ingestion-security.md)

## Getting started with intelligent ingestion
<a name="intelligent-ingestion-getting-started"></a>

Intelligent ingestion makes structured data from Amazon S3 searchable in your domain without a custom pipeline. Use an ingestion job to load an existing dataset from Amazon S3 into your domain without building a custom pipeline. This topic walks you through creating your first ingestion job and verifying the results.

Before you begin, you need an AWS account, an Amazon OpenSearch Service domain with fine-grained access control enabled, and an AWS Identity and Access Management (IAM) identity with permissions to call the ingestion APIs and access the source. For more information, see [Ingesting from Amazon S3](intelligent-ingestion-s3.md).

**To prepare the prerequisites**

1. Prepare a supported data source, such as an Amazon S3 bucket, that contains your structured data.

1. Create or select an OpenSearch Service domain with fine-grained access control enabled.

1. Grant your IAM identity the permissions to create ingestion jobs and to access the source, and map the identity to a fine-grained access control role that can write to the target index, as described in [Ingestion jobs](intelligent-ingestion-s3.md#intelligent-ingestion-s3-jobs). Ingestion streams additionally use a dedicated ingestion role that the service assumes.

**To create and monitor the ingestion job**

1. In the OpenSearch Service console, choose the name of the domain that you want to ingest data into, and then choose the **Ingestion** tab.

1. Choose **Create ingestion job**, and then choose **One-time job**.

1. Configure the job:

   1. For the source, specify the Amazon S3 bucket and, optionally, a key prefix.

   1. For processing, choose the transformations to apply.

   1. For the destination, specify the target index.

1. Validate the configuration, review the settings, and create the job.

1. Monitor the job until processing completes, and then query the target index to verify the results.

When the job finishes, its status changes to `COMPLETED` and the target index contains the ingested documents.

You don't need to clean up an ingestion job. After a job ingests all of the data, it completes on its own and stops ingestion. To stop a job before it completes, cancel it with the `cancel-ingestion-job` command. Documents that the job indexed before the cancellation remain in the index.

To keep an index synchronized as new data arrives, create an ingestion stream. For information about source-specific setup, such as configuring event notifications, see [Ingesting from Amazon S3](intelligent-ingestion-s3.md). Unlike a job, an ingestion stream continues to run until you delete it. When you no longer need a stream, delete it with the `delete-ingestion-stream` command to stop processing.

To avoid ongoing charges, delete the resources that you created for this walkthrough.

**To clean up resources**

1. Delete the target index and its failure index (`{{index-name}}-ingestion-failures`).

1. If you created an ingestion stream, delete it. For instructions, see [Deleting an ingestion stream](intelligent-ingestion-s3.md#intelligent-ingestion-s3-streams-delete).

1. If you created the domain only for this walkthrough, delete the domain.

For more information, see the following topics:
+ [Ingesting from Amazon S3](intelligent-ingestion-s3.md)

## Benefits of intelligent ingestion
<a name="intelligent-ingestion-benefits"></a>

Intelligent ingestion provides the following benefits:

Ingest data without managing a separate pipeline  
Start from your OpenSearch Service domain and choose a data source such as Amazon S3. Intelligent ingestion provisions and scales the processing required to ingest the data.

Process structured content  
Ingest supported structured formats such as JSON, NDJSON, and JSON array, apply transformations, and index the results.

Prepare data for semantic search  
Generate sparse embeddings during ingestion for text fields that have automatic semantic enrichment enabled on the target index.

Choose a one-time job or continuous ingestion  
Run a one-time ingestion job for an existing dataset, or create an ingestion stream that processes new objects as they arrive.

Manage ingestion from your domain  
Configure and monitor ingestion from the same domain where you search the data, with access governed by the domain's fine-grained access control.

## Comparison with OpenSearch Ingestion
<a name="intelligent-ingestion-comparison"></a>

Intelligent ingestion and Amazon OpenSearch Ingestion are complementary capabilities. Choose the option that matches your source data and the amount of pipeline control that you need.

The following table compares intelligent ingestion with OpenSearch Ingestion.


| Consideration | Intelligent ingestion | OpenSearch Ingestion | 
| --- | --- | --- | 
| Primary use case | Make structured data from your sources searchable on a domain | Stream and transform operational data such as logs, metrics, and traces | 
| Ease of use | Native domain feature with no infrastructure to manage; ready to use from your domain | Create and manage the ingestion pipeline as a standalone AWS resource, with more customization | 
| Configuration model | Configure ingestion from the destination domain | Create and manage a separate ingestion pipeline | 
| Processing model | Select managed transformations for structured data | Define a Data Prepper pipeline with supported sources, processors, and sinks | 
| Ingestion patterns | One-time job, or a stream with optional initial scan of existing objects | Long-running streaming pipelines and supported pull-based sources | 
| Capacity management | Processing scales with the domain and the active work | Configure minimum and maximum pipeline capacity | 

Use intelligent ingestion when your data is in a supported source, such as Amazon S3, and you want the shortest managed path from source content to a searchable index on your domain. Use OpenSearch Ingestion when you need Data Prepper pipeline configuration, broader operational telemetry integrations, or more direct control over a streaming transformation pipeline.

## Ingestion patterns
<a name="intelligent-ingestion-modes"></a>

Intelligent ingestion provides ingestion jobs for finite datasets and ingestion streams for data that continues to arrive.

The following table describes the intelligent ingestion patterns.


| Pattern | Resource | Use when | Behavior | 
| --- | --- | --- | --- | 
| One-time job | Ingestion job | You need to load or reload a fixed dataset | Scans the configured source location, processes the existing objects, and completes | 
| Continuous stream | Ingestion stream | You are starting with an empty or new source location | Ingests Amazon S3 event notifications as objects arrive (InitialScan disabled) | 
| Backfill then stream | Ingestion stream | You have a source location that contains existing objects and continues to receive new objects | Scans the existing objects first, and then continues processing new-object notifications (InitialScan enabled) | 

Use an ingestion job for migrations, backfills, proofs of concept, and other one-time loads. Use an ingestion stream for datasets that must remain synchronized with the source. For a stream, enable `InitialScan` on a bucket to process the objects that already exist before the stream begins processing new-object notifications.

## Intelligent ingestion pricing
<a name="intelligent-ingestion-pricing"></a>

Intelligent ingestion charges for the processing that your workload uses. Depending on your configuration and content, charges can include:
+ Ingestion processing used to read, transform, and index data.
+ Automatic semantic enrichment usage, billed in Semantic Search OCUs, when the target index has semantic enrichment enabled.

Charges for the destination domain, including instances, storage, and search, are separate from intelligent ingestion charges. Ingestion jobs stop consuming ingestion processing after they complete. Ingestion streams consume processing resources when they process available work.

For more information about current rates and regional pricing, see [Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/).

## Supported AWS Regions
<a name="intelligent-ingestion-regions"></a>

Intelligent ingestion is available in a subset of the AWS Regions where Amazon OpenSearch Service is available. Supported content types and processing options can also vary by Region.

Intelligent ingestion is available in the following AWS Regions:
+ US East (N. Virginia) (`us-east-1`)
+ US East (Ohio) (`us-east-2`)
+ US West (Oregon) (`us-west-2`)
+ Europe (Ireland) (`eu-west-1`)
+ Europe (Frankfurt) (`eu-central-1`)
+ Europe (Stockholm) (`eu-north-1`)
+ Asia Pacific (Tokyo) (`ap-northeast-1`)

For more information about Region availability, see [Amazon OpenSearch Service endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/opensearch-service.html) in the *AWS General Reference*.

## Limitations
<a name="intelligent-ingestion-limitations"></a>

Intelligent ingestion has the following limitations:
+ The destination domain must have fine-grained access control enabled.
+ Each account supports a maximum number of ingestion jobs and ingestion streams. These are soft limits that you can increase by requesting a quota increase in Service Quotas.