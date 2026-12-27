

# Automatic semantic enrichment for Serverless

Semantic search finds conceptually related results rather than exact keyword matches. Automatic semantic enrichment manages the machine learning (ML) model infrastructure and search engine integration for you. Automatic semantic enrichment is available for the Search, Time Series, and Vector search collection types.

## Model details and performance benchmarks
<a name="serverless-semantic-enrichment-model-detail"></a>

 Although this feature handles the technical complexities behind the scenes without exposing the underlying model, the following model description and benchmark results help you make informed decisions about feature adoption in your critical workloads.

 Automatic semantic enrichment uses a service-managed, pre-trained sparse model that works effectively without requiring custom fine-tuning. The model analyzes the fields you specify, expanding them into sparse vectors based on learned associations from diverse training data. The expanded terms and their significance weights are stored in native Lucene index format for efficient retrieval. We’ve optimized this process using [document-only mode](https://docs.opensearch.org/docs/latest/vector-search/ai-search/neural-sparse-with-pipelines/#step-1a-choose-the-search-mode), where encoding happens only during data ingestion. Search queries are tokenized rather than processed through the sparse model, making the solution both cost-effective and performant. 

 Performance validation during feature development used the [MS MARCO](https://huggingface.co/datasets/BeIR/msmarco) passage retrieval dataset, featuring passages averaging 334 characters. For relevance scoring, the metric used was average Normalized Discounted Cumulative Gain (NDCG) for the first 10 search results (ndcg@10) on the [BEIR](https://github.com/beir-cellar/beir) benchmark for English content and average ndcg@10 on MIRACL for multilingual content. Latency assessment used client-side, 90th-percentile (p90) measurements and search response p90 [took values.](https://github.com/beir-cellar/beir) These benchmarks provide baseline performance indicators for both search relevance and response times. The following are the key benchmark numbers: 
+ English language - Relevance improvement of 20% over lexical search. It also lowered P90 search latency by 7.7% over lexical search (BM25 is 26 ms, and automatic semantic enrichment is 24 ms).
+ Multi-lingual - Relevance improvement of 105% over lexical search, whereas P90 search latency increased by 38.4% over lexical search (BM25 is 26 ms, and automatic semantic enrichment is 36 ms).

Given the unique nature of each workload, you can evaluate this feature in your development environment using your own benchmarking criteria before making implementation decisions.

## Languages supported
<a name="serverless-semantic-enrichment-languages"></a>

The feature supports English. In addition, the model also supports Arabic, Bengali, Chinese, Finnish, French, Hindi, Indonesian, Japanese, Korean, Persian, Russian, Spanish, Swahili, and Telugu.

## Set up an automatic semantic enrichment index for serverless collections
<a name="serverless-semantic-enrichment-index-setup"></a>

You can set up an index with automatic semantic enrichment enabled for your text fields through the console, APIs, and CloudFormation templates during new index creation. To enable it for an existing index, you must recreate the index with automatic semantic enrichment enabled for text fields. 

With the AWS console, you can create an index with automatic semantic enrichment fields. After you select a collection, you can find the **Create index** button at the top of the console. After you choose **Create index**, the console provides options to define automatic semantic enrichment fields. In one index, you can have combinations of automatic semantic enrichment for English and multilingual, as well as lexical fields.

![Create index page showing index name field, semantic enrichment fields, and lexical search fields.](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/images/ase-console-exp-serverless.png)


To create an automatic semantic enrichment index using the AWS Command Line Interface (AWS CLI), use the create-index command: 

```json
aws opensearchserverless create-index \
--id [collection_id] \
--index-name [index_name] \
--index-schema [index_body] \
```

 In the following example index-schema, the `title_semantic` field has a field type set to `text` and has parameter `semantic_enrichment` set to status `ENABLED`. Setting the `semantic_enrichment` parameter enables automatic semantic enrichment on the `title_semantic` field. You can use the `language_options` field to specify either `english` or `multi-lingual`. 

```json
    aws opensearchserverless create-index \
    --id XXXXXXXXX \
    --index-name 'product-catalog' \
    --index-schema '{
    "mappings": {
        "properties": {
            "product_id": {
                "type": "keyword"
            },
            "title_semantic": {
                "type": "text",
                "semantic_enrichment": {
                    "status": "ENABLED",
                    "language_options": "english"
                }
            },
            "title_non_semantic": {
                "type": "text"
            }
        }
    }
}'
```

To describe the created index, use the following command:

```json
aws opensearchserverless get-index \
--id [collection_id] \
--index-name [index_name] \
```

You can also use CloudFormation templates (Type:AWS::OpenSearchServerless::CollectionIndex) to create semantic search during collection provisioning as well as after the collection is created.

## Update an existing index
<a name="serverless-semantic-enrichment-update-index"></a>

You can update an existing index to add new semantic enrichment fields, enable or disable semantic enrichment on existing fields, or add non-semantic text fields. Use the `update-index` command and provide only the fields you want to change in the `index-schema`. Fields not included in the request are left unchanged.

**Note**  
Index `settings` cannot be updated. If you include a `settings` block in the request, the operation returns a validation error. To change index settings, you must delete and recreate the index.

To update an index using the AWS CLI, use the `update-index` command:

```json
aws opensearchserverless update-index \
--id [collection_id] \
--index-name [index_name] \
--index-schema [index_body]
```

### Add a new semantic enrichment field
<a name="serverless-semantic-enrichment-update-add-field"></a>

You can add a new `text` field with semantic enrichment enabled to an existing index. The service automatically sets up the required ML model, ingest pipeline, and search pipeline. New documents indexed after the update are enriched automatically.

**Important**  
Existing documents are not backfilled. To populate the semantic enrichment field on existing documents, you must re-ingest them after the update. Until re-ingested, existing documents will not benefit from semantic search on the new field.

```json
aws opensearchserverless update-index \
--id my-collection-id \
--index-name product-catalog \
--index-schema '{
    "mappings": {
        "properties": {
            "description": {
                "type": "text",
                "semantic_enrichment": {
                    "status": "ENABLED",
                    "language_options": "english"
                }
            }
        }
    }
}'
```

### Disable semantic enrichment on a field
<a name="serverless-semantic-enrichment-update-disable-field"></a>

To disable semantic enrichment on a field that currently has it enabled, set `status` to `DISABLED`. The field is removed from the ingest and search pipelines. The underlying text field and its embedding field remain in the index but are no longer enriched.

```json
aws opensearchserverless update-index \
--id my-collection-id \
--index-name product-catalog \
--index-schema '{
    "mappings": {
        "properties": {
            "title_semantic": {
                "type": "text",
                "semantic_enrichment": {
                    "status": "DISABLED"
                }
            }
        }
    }
}'
```

### Update limitations
<a name="serverless-semantic-enrichment-update-limitations"></a>

The following operations are not supported by `update-index` and require you to delete and recreate the index:
+ **Changing `language_options`** on a field that currently has semantic enrichment enabled. Disable the field first, then re-enable it with the new language option.
+ **Updating nested fields.** Semantic enrichment is only supported on top-level `text` fields.
+ **Updating index `settings`.**

**Note**  
If the index has a custom ingest or search pipeline that was not created by automatic semantic enrichment, the update operation is blocked. Remove the custom pipeline before adding semantic enrichment fields.

## Data ingestion and search
<a name="serverless-semantic-enrichment-data-ingest"></a>

After you create an index with automatic semantic enrichment enabled, the feature works automatically during data ingestion process, no additional configuration required.

Data ingestion: When you add documents to your index, the system automatically:
+ Analyzes the text fields you designated for semantic enrichment
+ Generates semantic encodings using OpenSearch Service managed sparse model
+ Stores these enriched representations alongside your original data

This process uses OpenSearch's built-in ML connectors and ingest pipelines, which are created and managed automatically behind the scenes.

**Note**  
Because ingestion invokes the managed model, the identity that writes documents needs the `aoss:ExecuteMLResource` permission in addition to document write permissions. For more information, see [Configuring permissions for automatic semantic enrichment](#serverless-semantic-enrichment-permissions).

Search: The semantic enrichment data is already indexed, so queries run efficiently without invoking the ML model again. This means you get improved search relevance with no additional search latency overhead.

**Note**  
Queries such as `match` against a field with semantic enrichment enabled return semantically related results, not only exact keyword matches. If you need to verify that a specific document or exact phrase was indexed, use a query type that isn't semantically expanded, such as `match_phrase` or `term`.

## Configuring permissions for automatic semantic enrichment
<a name="serverless-semantic-enrichment-permissions"></a>

Before creating an automated semantic enrichment index, you must configure the required permissions. This section explains the permissions needed and how to set them up.

### IAM policy permissions
<a name="iam-policy-permissions"></a>

Use the following AWS Identity and Access Management (IAM) policy to grant the necessary permissions for working with automatic semantic enrichment:

------
#### [ JSON ]

****  

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "AutomaticSemanticEnrichmentPermissions",
            "Effect": "Allow",
            "Action": [
                "aoss:CreateIndex",
                "aoss:GetIndex",
                "aoss:UpdateIndex",
                "aoss:DeleteIndex",
                "aoss:APIAccessAll"
            ],
            "Resource": "*"
        }
    ]
}
```

------

**Key permissions**  
+ The `aoss:*Index` permissions enable index management
+ The `aoss:APIAccessAll` permission allows OpenSearch API operations
+ To restrict permissions to a specific collection, replace `"Resource": "*"` with the collection's ARN

### Configure data access permissions
<a name="serverless-collection-permissions-data-network"></a>

To set up an index for automatic semantic enrichment, you must have appropriate data access policies that grant permission to access index, pipeline, and model collection resources. For more information about data access policies, see [Data access control for Amazon OpenSearch Serverless](serverless-data-access.md). For the procedure to configure a data access policy, see [Creating data access policies (console)](serverless-data-access.md#serverless-data-access-console).

#### Data access permissions
<a name="serverless-collection-data-access-permissions"></a>

```json
[
    {
        "Description": "Create index permission",
        "Rules": [
            {
                "ResourceType": "index",
                "Resource": ["index/{{collection_name}}/*"],
                "Permission": [
                  "aoss:CreateIndex", 
                  "aoss:DescribeIndex",
                  "aoss:UpdateIndex",
                  "aoss:DeleteIndex"
                ]
            }
        ],
        "Principal": [
            "arn:aws:iam::{{account_id}}:role/{{role_name}}"
        ]
    },
    {
        "Description": "Create pipeline permission",
        "Rules": [
            {
                "ResourceType": "collection",
                "Resource": ["collection/{{collection_name}}"],
                "Permission": [
                  "aoss:CreateCollectionItems",
                  "aoss:DescribeCollectionItems"
                ]
            }
        ],
        "Principal": [
            "arn:aws:iam::{{account_id}}:role/{{role_name}}"
        ]
    },
    {
        "Description": "Create model permission",
        "Rules": [
            {
                "ResourceType": "model",
                "Resource": ["model/{{collection_name}}/*"],
                "Permission": [
                  "aoss:CreateMLResource",
                  "aoss:ExecuteMLResource"
                ]
            }
        ],
        "Principal": [
            "arn:aws:iam::{{account_id}}:role/{{role_name}}"
        ]
    }
]
```

The model permissions serve different purposes:
+ `aoss:CreateMLResource` allows creating the managed model resources when you set up a semantic enrichment index.
+ `aoss:ExecuteMLResource` allows invoking the managed model to generate semantic encodings when documents are ingested.

**Important**  
Without `aoss:ExecuteMLResource`, writes to an index with semantic enrichment enabled fail with an HTTP 403 (Forbidden) error, because the ingest pipeline can't invoke the model that generates the semantic encodings.

#### Network access permissions
<a name="serverless-collection-network-access-permissions"></a>

To allow service APIs to access private collections, you must configure network policies that permit the required access between the service API and the collection. For more information about network policies, see [Network access for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-network.html) .

```
[
   {
      "Description":"Enable automatic semantic enrichment in a private collection",
      "Rules":[
         {
            "ResourceType":"collection",
            "Resource":[
               "collection/{{collection_name}}"
            ]
         }
      ],
      "AllowFromPublic":false,
      "SourceServices":[
         "aoss.amazonaws.com"
      ]
   }
]
```

To create the network policy with the AWS CLI, pass the policy document to the `create-security-policy` command:

```
aws opensearchserverless create-security-policy \
  --name {{policy name}} \
  --type network \
  --policy '[
    {
      "Description": "Enable automatic semantic enrichment in a private collection",
      "Rules": [
        {
          "ResourceType": "collection",
          "Resource": [
            "collection/{{collection_name}}"
          ]
        }
      ],
      "AllowFromPublic": false,
      "SourceServices": [
        "aoss.amazonaws.com"
      ]
    }
  ]'
```

**To configure network access permissions for a private collection**

1. Sign in to the OpenSearch Service console at [https://console.aws.amazon.com/aos/home](https://console.aws.amazon.com/aos/home).

1. In the left navigation pane, choose **Network policies**. Then do one of the following:
   + Choose an existing policy name and choose **Edit**
   + Choose **Create network policy** and configure the policy details

1. In the **Access type** area, choose **Private (recommended)**, and then select **AWS service private access**.

1. In the search field, choose **Service**, and then choose **aoss.amazonaws.com**.

1. In the **Resource type** area, select the **Enable access to OpenSearch endpoint** checkbox.

1. For **Search collection(s), or input specific prefix term(s)**, in the search field, select **Collection Name**. Then enter or select the name of the collections to associate with the network policy.

1. Choose **Create** for a new network policy or **Update** for an existing network policy.

## Supported AWS Regions
<a name="serverless-semantic-enrichment-supported-regions"></a>

Automatic semantic enrichment for OpenSearch Serverless is available in the following AWS Regions:
+ US East (N. Virginia)
+ US East (Ohio)
+ US West (N. California)
+ US West (Oregon)
+ Asia Pacific (Mumbai)
+ Asia Pacific (Singapore)
+ Asia Pacific (Sydney)
+ Asia Pacific (Tokyo)
+ Asia Pacific (Seoul)
+ Canada (Central)
+ Europe (Frankfurt)
+ Europe (Ireland)
+ Europe (London)
+ Europe (Paris)
+ Europe (Stockholm)
+ Europe (Spain)
+ South America (São Paulo)

## Query rewrites
<a name="serverless-collection-query-rewrite"></a>

Automatic semantic enrichment automatically converts your existing “match” queries to semantic search queries without requiring query modifications. If a match query is part of a compound query, the system traverses your query structure, finds match queries, and replaces them with neural sparse queries. Currently, the feature only supports replacing “match” queries, whether it’s a standalone query or part of a compound query. “multi\_match” is not supported. In addition, the feature supports all compound queries to replace their nested match queries. Compound queries include: bool, boosting, constant\_score, dis\_max, function\_score, and hybrid. 

## Limitations of automatic semantic enrichment
<a name="serverless-collection-ase-limitation"></a>

Automatic semantic search is most effective when applied to small-to-medium sized fields containing natural language content, such as movie titles, product descriptions, reviews, and summaries. Although semantic search enhances relevance for most use cases, it might not be optimal for certain scenarios. Consider the following limitations when deciding whether to implement automatic semantic enrichment for your specific use case. 
+ Very long documents – The current sparse model processes only the first 8,192 tokens of each document for English. For multilingual documents, it’s 512 tokens. For lengthy articles, consider implementing document chunking to ensure complete content processing.
+ Log analysis workloads – Semantic enrichment significantly increases index size, which might be unnecessary for log analysis where exact matching typically suffices. The additional semantic context rarely improves log search effectiveness enough to justify the increased storage requirements. 
+ Automatic semantic enrichment is not compatible with the Derived Source feature. 

## Pricing
<a name="serverless-collection-ase-pricing"></a>

Amazon OpenSearch Service bills automatic semantic enrichment based on OpenSearch Compute Units (OCUs) consumed during sparse vector generation at indexing time. You're charged only for actual usage during indexing for the text fields where you enabled automatic semantic enrichment. One Semantic Search OCU can process 11.1 million tokens for English content. To process 2.4 billion tokens, you'd need about 216 Semantic Search OCU-hours (2.4 billion / 11.10 million). With a price of $0.24 per Semantic Search OCU-hour, the cost for processing 10 GB of data for automatic semantic search would be $51 (216 OCU-hours x $0.24/OCU-hour). There are no additional Semantic Search OCU charges during search operations or for data storage.

You can monitor this consumption using the Amazon CloudWatch metric `SemanticSearchOCU`. For specific details about model token limits, volume throughput per OCU, and an example of a sample calculation, visit [OpenSearch Service Pricing](https://aws.amazon.com/opensearch-service/pricing/).

## Choosing between automatic semantic enrichment and the semantic field
<a name="serverless-semantic-enrichment-vs-semantic-field"></a>

OpenSearch Serverless offers two ways to set up semantic search that generate embeddings for you: automatic semantic enrichment and the `semantic` field type. The following table compares them.


| Category | Automatic semantic enrichment | `semantic` field | 
| --- | --- | --- | 
| Model | A service-managed sparse model. You don't create or manage a model. | A remote dense or sparse model that you connect to and register. | 
| Setup | Enable semantic\_enrichment on a text field in the console, the AWS CLI, or CloudFormation. | Create a connector, register the model with a model configuration, and map a field as semantic. | 
| Queries | Your existing match queries are rewritten automatically. | Use a neural query on the field. | 
| Collections | Search, Time Series, and Vector search collections. | Search, Time Series, and Vector search collections with a sparse model. Vector search collections with a dense model. | 
| Cost | Semantic Search OCUs consumed at indexing time. | Your model provider's charges for each model call at indexing and search time. | 

Choose automatic semantic enrichment if you want semantic search without managing a model. Choose the `semantic` field if you want to use your own model, including a dense embedding model. For more information, see [Semantic field](serverless-configure-neural-search.md#serverless-configure-neural-search-semantic-field).