

# Getting started with Search

Amazon ElastiCache for Valkey supports real-time full-text, exact-match (tag), numeric range, vector, and hybrid searches. It offers a high-performance search engine optimized for AI-driven / Search / Analytics / Recommendation System related workloads, delivering latency as low as microseconds. ElastiCache for Valkey provides the lowest latency vector search with the highest throughput and best price-performance at 95%\+ recall rate among popular vector databases on AWS. ElastiCache for Valkey provides capabilities to index, search, and update billions of high-dimensional vector embeddings from popular providers like Amazon Bedrock, Amazon SageMaker, Anthropic or OpenAI for fast search and retrieval with up to 99% recall. Vector search for Amazon ElastiCache is ideal for use cases where peak performance, consistency and scalability are the most important selection criteria. This includes semantic caching, AI agent memory, retrieval-augmented generation, real-time recommendations, personalization, and anomaly detection.

You can use search on node-based clusters with Valkey 8.2 or later and on ElastiCache Serverless caches with Valkey 9.0 or 9.1. For more information, see [Search features and limits](search-features-limits.md).

For a detailed description of the supported commands, examples and configuration options, see the [Command Reference](SupportedCommands.md#SupportedCommandsSearch).

You can learn more about the Search feature and related concepts at [Valkey Search documentation](https://valkey.io/topics/search/).

**Note**  
To build search workflows with AI agents, visit the [Agent tools for ElastiCache](AgentTools.md) page to install the ElastiCache Skill and Valkey MCP server. They provide the knowledge as well as tools to manage indexes, generate vector embeddings, and a unified search tool for setting up search workflows.

**Topics**
+ [Search features in Valkey 9.2 and later](#search-valkey-9.2-features)
+ [Search features and limits](search-features-limits.md)
+ [Choosing the appropriate configuration](choosing-configuration.md)
+ [Search write throttling](Durability.SearchThrottling.md)

## Search features in Valkey 9.2 and later
<a name="search-valkey-9.2-features"></a>

ElastiCache for Valkey 9.2 and later uses Valkey Search 1.3, which adds the following features on node-based clusters. For the full syntax, see the linked command pages on the Valkey.io website.
+ **Hybrid score fusion:** The [FT.HYBRID](https://valkey.io/commands/ft.hybrid/) command runs a text, tag, or numeric query and a vector similarity search over one index, ranks each result list, and fuses them into one ranked list.
+ **Relevance scoring:** Full-text results are ranked by relevance with BM25STD scoring. For more information, see [Valkey search scoring](https://valkey.io/topics/search-scoring/) on the Valkey.io website.
+ **Cursors:** The `WITHCURSOR` option of `FT.SEARCH`, `FT.AGGREGATE`, and `FT.HYBRID` returns a cursor for paging through large result sets. Use [FT.CURSOR READ](https://valkey.io/commands/ft.cursor/) to read more results and `FT.CURSOR DEL` to delete the cursor.
+ **FLOAT16 and BFLOAT16 vectors:** The `FLOAT16` and `BFLOAT16` vector types of [FT.CREATE](https://valkey.io/commands/ft.create/) use about half the memory per vector of `FLOAT32`, for FLAT and HNSW indexes.
+ **Vector range queries:** `VECTOR_RANGE` queries in `FT.SEARCH` and `FT.AGGREGATE` return the documents whose vector is within a given distance of the query vector. For more information, see [Valkey search query syntax](https://valkey.io/topics/search-query/) on the Valkey.io website.
+ **Multi-language full-text search:** The `LANGUAGE` option of [FT.CREATE](https://valkey.io/commands/ft.create/) indexes text fields in one of 12 languages: Arabic, Dutch, English, French, German, Indonesian, Italian, Portuguese, Russian, Spanish, Swedish, and Turkish.
+ **New aggregation reducers:** `FT.AGGREGATE` adds the `TOLIST`, `FIRST_VALUE`, `RANDOM_SAMPLE`, `COUNT_DISTINCTISH`, and `QUANTILE` reducers. For more information, see [Getting started with data aggregations](aggregations.md).