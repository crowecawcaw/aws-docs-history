

# Building knowledge bases with intelligent ingestion

Use intelligent ingestion to turn a document repository into a knowledge base that powers semantic search and retrieval augmented generation (RAG) applications. Intelligent ingestion reads documents such as PDFs from Amazon Simple Storage Service (Amazon S3), parses them, describes the images that they contain, divides the content into retrieval-sized chunks, generates vector embeddings, and indexes the results in your Amazon OpenSearch Serverless (OpenSearch Serverless) NextGen collection.

Knowledge base content comes from an Amazon S3 bucket. Point intelligent ingestion at the bucket, and run a one-time ingestion job to load an existing document set, or create an ingestion stream to keep the knowledge base synchronized as documents are added.

**Topics**
+ [How document processing works](#serverless-intelligent-ingestion-kb-processing)
+ [Step 1: Prepare your documents in Amazon S3](#serverless-intelligent-ingestion-kb-documents)
+ [Step 2: Create an index with embeddings enabled](#serverless-intelligent-ingestion-kb-index)
+ [Step 3: Configure permissions](#serverless-intelligent-ingestion-kb-permissions)
+ [Step 4: Ingest the documents](#serverless-intelligent-ingestion-kb-create)
+ [Step 5: Search your knowledge base](#serverless-intelligent-ingestion-kb-fields)
+ [Limitations for document ingestion](#serverless-intelligent-ingestion-kb-limitations)

## How document processing works
<a name="serverless-intelligent-ingestion-kb-processing"></a>

For supported document formats, intelligent ingestion performs the following processing:

1. **Parsing** – Extracts text from PDF, Word, Markdown, and plain text documents, and preserves useful document organization such as headings, reading order, and tables.

1. **Image understanding** – Uses a vision-language model to generate text descriptions of supported images found in documents, such as charts, diagrams, screenshots, and photographs. For more information, see [Image understanding](#serverless-intelligent-ingestion-kb-images).

1. **Chunking** – Divides the extracted content into chunks sized for retrieval, and indexes each chunk as a separate document.

1. **Embedding generation** – Generates a sparse embedding for each chunk by using automatic semantic enrichment, so that your applications can run semantic queries against the content. You enable the embeddings on the target index before you ingest, as described in [Step 2: Create an index with embeddings enabled](#serverless-intelligent-ingestion-kb-index).

1. **Indexing** – Writes the text, embeddings, and source metadata to the target index. Each chunk retains metadata that identifies the original Amazon S3 object, so your application can cite its sources.

### Image understanding
<a name="serverless-intelligent-ingestion-kb-images"></a>

In AWS Regions that support image understanding, intelligent ingestion uses a vision-language model to generate text descriptions of supported images found in documents. Intelligent ingestion indexes the generated descriptions with the surrounding document content. This helps search and retrieval applications find information that appears only in charts, diagrams, screenshots, or photographs.

Intelligent ingestion uses image understanding only for documents that contain images selected for processing.

**Important**  
Model inference charges are separate from ingestion and document-processing charges.

## Step 1: Prepare your documents in Amazon S3
<a name="serverless-intelligent-ingestion-kb-documents"></a>

Place the documents in an Amazon S3 bucket, and optionally organize them under a key prefix that you can use to limit the objects to ingest. Intelligent ingestion supports the following document formats for knowledge base use cases:
+ PDF
+ Word
+ Markdown
+ Plain text

Documents must be uncompressed. A single document can be no larger than 60 MB and no more than 150 pages. For more information, see [Limitations for document ingestion](#serverless-intelligent-ingestion-kb-limitations).

## Step 2: Create an index with embeddings enabled
<a name="serverless-intelligent-ingestion-kb-index"></a>

Intelligent ingestion generates sparse embeddings by using automatic semantic enrichment. To generate the embeddings, the target index must have semantic enrichment enabled on the `text` field, which is where intelligent ingestion writes the extracted content. Create the index before you run the ingestion job or stream.

**Important**  
If the index doesn't exist when ingestion starts, intelligent ingestion creates it without semantic enrichment, and the extracted content is indexed without sparse embeddings. To get embeddings, always create the index in advance with semantic enrichment enabled.

Automatic semantic enrichment requires additional permissions beyond the ingestion permissions. To configure these permissions, and for more information about semantic enrichment, see [Automatic semantic enrichment for Serverless](serverless-semantic-enrichment.md).

The following AWS CLI command creates an index with semantic enrichment enabled on the `text` field. Replace the {{placeholder values}} with your own information:

```sh
aws opensearchserverless create-index \
    --id {{collection-id}} \
    --index-name {{my-index}} \
    --index-schema '{
      "mappings": {
        "properties": {
          "text": {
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
+ {{collection-id}} – The ID of the target OpenSearch Serverless NextGen collection.
+ {{my-index}} – The index where intelligent ingestion writes the processed data.
+ {{region}} – The AWS Region of the collection.

Set `language_options` to `english` for English content or `multi-lingual` for other supported languages. For the list of supported languages, see [Languages supported](serverless-semantic-enrichment.md#serverless-semantic-enrichment-languages).

## Step 3: Configure permissions
<a name="serverless-intelligent-ingestion-kb-permissions"></a>

The permissions depend on whether you run a one-time ingestion job or create an ingestion stream:
+ For a one-time job, the identity that creates the job provides the access to the source bucket and the target index. Configure the permissions described in [Ingestion jobs](serverless-intelligent-ingestion-s3.md#serverless-intelligent-ingestion-s3-jobs).
+ For an ingestion stream, the service assumes a dedicated ingestion role to read from the source and write to the index. Configure the role and permissions described in [Ingestion streams](serverless-intelligent-ingestion-s3.md#serverless-intelligent-ingestion-s3-streams). Streams also require Amazon S3 event notifications on the source bucket.

Because the target index uses semantic enrichment, intelligent ingestion writes the documents through an ingest pipeline that invokes a managed machine learning (ML) model to generate the embeddings. The identity that writes the documents — the caller identity for a one-time job, or the ingestion role for a stream — therefore needs collection and model permissions in the data access policy, in addition to the index permissions.

Add the following rules to the data access policy for that identity. Replace the {{placeholder values}} with your own information:

```json
[
  {
    "Rules": [
      {
        "ResourceType": "collection",
        "Resource": [
          "collection/{{collection-name}}"
        ],
        "Permission": [
          "aoss:CreateCollectionItems",
          "aoss:DescribeCollectionItems"
        ]
      },
      {
        "ResourceType": "model",
        "Resource": [
          "model/{{collection-name}}/*"
        ],
        "Permission": [
          "aoss:CreateMLResource",
          "aoss:ExecuteMLResource"
        ]
      }
    ],
    "Principal": [
      "arn:aws:iam::{{111122223333}}:role/{{role-name}}"
    ]
  }
]
```

The `aoss:CreateMLResource` permission allows creating the managed model resources, and `aoss:ExecuteMLResource` allows invoking the model during ingestion.

**Important**  
Without the model permissions, ingestion fails silently: the job or stream finishes with every object counted in `objectsFailed`, the failure index isn't created, and no error message is reported. If ingestion into a semantic enrichment index reports failed objects but no failure index exists, check these permissions first.

For more information about automatic semantic enrichment, see [Automatic semantic enrichment for Serverless](serverless-semantic-enrichment.md).

## Step 4: Ingest the documents
<a name="serverless-intelligent-ingestion-kb-create"></a>

Choose the ingestion pattern that matches your knowledge base:
+ **One-time job** – Load an existing document set once, such as for a proof of concept or a static corpus.
+ **Backfill then stream** – Load the existing documents, and then keep the knowledge base synchronized as new documents arrive. This is the most common pattern for a living knowledge base.
+ **Continuous streaming** – Start from an empty location and ingest documents as they arrive.

**To ingest documents (console)**

1. Sign in to the [OpenSearch Service console](https://console.aws.amazon.com/aos/home#opensearch/collections) and open the collection.

1. On the **Ingestion** tab, choose **Create ingestion job**, and then select **One-time job**, **Continuous streaming**, or **Backfill then stream**.

1. Configure the Amazon S3 source, select document processing, and specify the index that you created in step 2 as the destination.

1. Validate the configuration, review the settings, and create the job or stream.

You can also create the ingestion with the AWS CLI. For the commands to create and monitor jobs and streams, see [Running an ingestion job](serverless-intelligent-ingestion-s3.md#serverless-intelligent-ingestion-s3-jobs-run) and [Creating an ingestion stream](serverless-intelligent-ingestion-s3.md#serverless-intelligent-ingestion-s3-streams-run).

## Step 5: Search your knowledge base
<a name="serverless-intelligent-ingestion-kb-fields"></a>

Intelligent ingestion divides each source document into chunks and indexes each chunk as a separate document. Each indexed document contains the following fields:
+ `text` – The text content extracted from the chunk. When semantic enrichment is enabled on this field, the service generates a sparse embedding for the chunk during ingestion.
+ `text_embedding` – The sparse embedding that semantic enrichment generates from the `text` field. The embedding maps expanded terms to their significance weights. Semantic enrichment stores the embedding for each enriched field in a companion `{{field}}_embedding` field.
+ `headings` – The document headings that apply to the chunk, which preserve the position of the chunk in the document structure.
+ `ingestionSource` – Source metadata that identifies the original Amazon S3 object, including the full object URI (`s3_uri`) and the bucket name (`s3_bucket`). Use this metadata to cite sources in RAG applications.

The following example shows an indexed document that intelligent ingestion created from a PDF document. The `text_embedding` field is truncated for readability:

```json
{
  "_index": "my-index",
  "_id": "04f19ce9-66d3-314f-9b4c-2ab3dfe00b3c",
  "_source": {
    "text": "ANNUAL REPORT PURSUANT TO SECTION 13 OR 15(d) OF THE SECURITIES EXCHANGE ACT OF 1934\nFor the fiscal year ended December 31, 2023 ...",
    "headings": [
      "FORM 10-K"
    ],
    "text_embedding": {
      "annual": 0.5791626,
      "report": 0.7689024,
      "securities": 0.5554248,
      "fiscal": 0.43134204,
      "exchange": 0.52630055
    },
    "ingestionSource": {
      "s3_uri": "s3://amzn-s3-demo-bucket/documents/annual-report.pdf",
      "s3_bucket": "amzn-s3-demo-bucket"
    }
  }
}
```

After ingestion completes, you can query the knowledge base the same way as any other OpenSearch Serverless index, using an OpenSearch client or signed HTTP requests. To reach the index, the collection must match a network policy, and your identity needs the `aoss:ReadDocument` permission on the index in the collection's data access policy. For how to connect to a collection, see [Collection endpoints for Amazon OpenSearch Serverless](serverless-collection-endpoints.md) and [Signing HTTP requests with other clients](serverless-clients.md#serverless-signing).

Run semantic queries against the enriched `text` field. The following example request body searches the knowledge base with a natural-language question. Because the field is enriched, the query is semantically expanded, and the results include related content rather than only exact keyword matches:

```json
GET {{my-index}}/_search
{
  "query": {
    "match": {
      "text": "{{How do I roll back a failed deployment?}}"
    }
  },
  "_source": ["text", "headings", "ingestionSource"]
}
```

The request returns the matching chunks as search hits, each with the same fields as the example document shown earlier in this section, ranked by relevance. Use the `ingestionSource` fields in the results to cite the source documents in your application. For more query examples, see [Automatic semantic enrichment for Serverless](serverless-semantic-enrichment.md).

## Limitations for document ingestion
<a name="serverless-intelligent-ingestion-kb-limitations"></a>

Document ingestion for knowledge base use cases has the following limitations:
+ Supported document types are limited to PDF, Word, plain text, and Markdown.
+ Documents must be uncompressed.
+ For vector-embedding generation, a single document can be no larger than 60 MB and no more than 150 pages.