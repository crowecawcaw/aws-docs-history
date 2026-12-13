

# Ingesting structured data for analytics and observability

Use intelligent ingestion to make structured records searchable in your Amazon OpenSearch Serverless (OpenSearch Serverless) NextGen collection without building or operating an ingestion pipeline. Intelligent ingestion reads structured objects from a supported data source, applies the transformations that you select, optionally generates vector embeddings for text fields, and indexes the results.

**Topics**
+ [Common use cases](#serverless-intelligent-ingestion-structured-use-cases)
+ [How structured data processing works](#serverless-intelligent-ingestion-structured-processing)
+ [Connecting a data source](#serverless-intelligent-ingestion-structured-sources)
+ [Creating the ingestion](#serverless-intelligent-ingestion-structured-create)
+ [Limitations for structured data](#serverless-intelligent-ingestion-structured-limitations)

## Common use cases
<a name="serverless-intelligent-ingestion-structured-use-cases"></a>

Structured ingestion supports search and analytics workloads such as the following:


| Use case | Example data | Typical pattern | 
| --- | --- | --- | 
| Analytics | Clickstream events, business transactions, product catalogs, and other application records exported as JSON | One-time job for historical data, stream for new data | 
| Observability | Application logs and events that services deliver to the data source | Backfill then stream | 
| Security analytics | Audit records and security findings exported for investigation | Backfill then stream | 
| Semantic search over records | Records with descriptive text fields, such as support tickets or product descriptions | One-time job or stream, with embeddings enabled | 

For migrations, backfills, and proofs of concept, run a one-time ingestion job. You can also schedule a job to run on a regular, repeating basis for recurring loads. For data that continues to arrive, such as logs and events, create an ingestion stream so the index stays synchronized with the source. For more information about the patterns, see [Ingestion patterns](serverless-intelligent-ingestion.md#serverless-intelligent-ingestion-modes).

## How structured data processing works
<a name="serverless-intelligent-ingestion-structured-processing"></a>

For supported structured formats, intelligent ingestion performs the following processing:

1. **Record reading** – Reads records from JSON, newline-delimited JSON (NDJSON), and JSON array objects.

1. **Transformation** – Applies supported field and document transformations that you select when you configure the ingestion.

1. **Embedding generation (optional)** – Generates vector embeddings for configured text fields, so you can run semantic queries in addition to keyword queries and aggregations.

1. **Indexing** – Indexes the transformed documents and associated vectors into the target index in your collection.

## Connecting a data source
<a name="serverless-intelligent-ingestion-structured-sources"></a>

Structured ingestion reads from a data source that you configure when you create the ingestion job or stream. Intelligent ingestion supports the following data sources for structured data:

### Amazon S3
<a name="serverless-intelligent-ingestion-structured-s3"></a>

Ingest structured objects from an Amazon Simple Storage Service (Amazon S3) bucket, optionally limited to a key prefix. Amazon S3 works well as a staging area for analytics and observability data: many AWS services and log shippers already deliver logs, events, and exports to Amazon S3, and intelligent ingestion can process the objects as they arrive.
+ For a one-time job, intelligent ingestion scans the bucket and processes the matching objects.
+ For a stream, configure Amazon S3 event notifications to send new-object events to an Amazon Simple Queue Service (Amazon SQS) queue, and intelligent ingestion processes the objects as the notifications arrive.

For source setup, including the required permissions and event notification configuration, see [Setting up Amazon S3 sources](serverless-intelligent-ingestion-s3.md).

## Creating the ingestion
<a name="serverless-intelligent-ingestion-structured-create"></a>

**To ingest structured data (console)**

1. Sign in to the [OpenSearch Service console](https://console.aws.amazon.com/aos/home#opensearch/collections) and open the collection.

1. On the **Ingestion** tab, choose **Create ingestion job**, and then select **One-time job**, **Continuous streaming**, or **Backfill then stream**.

1. Configure the data source, select the transformations to apply, optionally enable embedding generation for text fields, and specify the destination index.

1. Validate the configuration, review the settings, and create the job or stream.

You can also create the ingestion with the AWS CLI. For the commands to create and monitor jobs and streams, see [Running an ingestion job](serverless-intelligent-ingestion-s3.md#serverless-intelligent-ingestion-s3-jobs-run) and [Creating an ingestion stream](serverless-intelligent-ingestion-s3.md#serverless-intelligent-ingestion-s3-streams-run).

After ingestion starts, query the target index to verify the results. Use the index for keyword search, aggregations, and dashboards, or run semantic queries if you enabled embedding generation.

## Limitations for structured data
<a name="serverless-intelligent-ingestion-structured-limitations"></a>

Structured ingestion has the following limitations:
+ Supported structured formats are limited to JSON, NDJSON, and JSON array.
+ Source objects must be uncompressed.