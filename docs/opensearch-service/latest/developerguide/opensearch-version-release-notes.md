

# Version release notes for Amazon OpenSearch Service

Amazon OpenSearch Service regularly adds support for new OpenSearch versions. The release notes on this page describe the new features, enhancements, and behavior changes that each version brings to OpenSearch Service, starting with version 3.9. To upgrade your domain, see [Upgrading Amazon OpenSearch Service domains](version-migration.md).

**Versions**
+ [OpenSearch 3.9](#release-notes-opensearch-3-9)

## OpenSearch 3.9
<a name="release-notes-opensearch-3-9"></a>

Released November 23, 2026.

Amazon OpenSearch Service now supports OpenSearch version 3.9. This version includes the following features.

### New features
<a name="release-notes-opensearch-3-9-new-features"></a>

**Vector search**
+ Added support for Base64-encoded vector ingestion on `knn_vector` fields. A 768-dimension float vector shrinks from about 16 KB as a JSON array to 4 KB, which speeds up bulk ingestion. For more information, see [k-NN vector field type](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-vector/) on the OpenSearch website.
+ Added a native 16-bit floating-point `half_float` vector data type for the Faiss and Lucene engines. Indexes use about half the memory and storage of equivalent `float` indexes. For more information, see [Half-float vectors](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-memory-optimized/#half-float-vectors) on the OpenSearch website.
+ Added the `bf16` encoder for Faiss scalar quantization, which stores vectors in 16 bits and covers the full 32-bit float range. For more information, see [The bf16 encoder](https://docs.opensearch.org/latest/vector-search/optimizing-storage/faiss-scalar-quantization/#the-bf16-encoder) on the OpenSearch website.
+ Added 2-bit (16x) and 4-bit (8x) scalar quantization alongside the existing 1-bit (32x) encoding on the Faiss and Lucene engines. For more information, see [1-bit, 2-bit, and 4-bit quantization](https://docs.opensearch.org/latest/vector-search/optimizing-storage/faiss-scalar-quantization/#1-bit-2-bit-and-4-bit-quantization) on the OpenSearch website.

**Search relevance**
+ Added the `POST /_plugins/_search_relevance/judgments/{id}/_retry` API, which re-scores only the failed documents of an LLM judgment without regenerating the whole judgment. For more information, see [Using Search Relevance Workbench](https://docs.opensearch.org/latest/search-plugins/search-relevance/using-search-relevance-workbench/) on the OpenSearch website.
+ Added the `PUT /_plugins/_search_relevance/judgments/{id}` API, which edits individual document ratings on an existing LLM judgment without calling the LLM. For more information, see [Using Search Relevance Workbench](https://docs.opensearch.org/latest/search-plugins/search-relevance/using-search-relevance-workbench/) on the OpenSearch website.
+ Added the `existingJudgments` parameter to LLM judgment creation, which reuses ratings from earlier judgments for matching query and document pairs and skips repeated LLM calls. For more information, see [Using Search Relevance Workbench](https://docs.opensearch.org/latest/search-plugins/search-relevance/using-search-relevance-workbench/) on the OpenSearch website.

**Agentic AI and machine learning**
+ Added gRPC streaming for ML Commons predictions and agent execution through the `PredictModelStream` and `ExecuteAgentStream` methods, which stream responses from externally hosted models one token at a time using protocol buffers over HTTP/2. For more information, see [Execute agent stream](https://docs.opensearch.org/latest/api-reference/grpc-apis/execute-agent-stream/) on the OpenSearch website.

**Query and PPL**
+ Added the PPL commands `makeresults`, `foreach`, and `timewrap`. For more information, see [PPL commands](https://observability.opensearch.org/docs/ppl/commands/) on the OpenSearch website.
+ Added PPL query analysis. Set `"analyze": true` on a PPL request to receive an operator tree with estimated and actual row counts, time per operator, and optimization recommendations. For more information, see [Inspect Query](https://observability.opensearch.org/docs/ppl/inspect-query/) on the OpenSearch website.
+ Added the `include_metadata` parameter, which returns `_id`, `_index`, and `_score` with PPL query results. For more information, see [PPL commands](https://observability.opensearch.org/docs/ppl/commands/) on the OpenSearch website.
+ Added the SQL functions `histogram`, `date_histogram`, `RANK()`, and `DENSE_RANK()`, and the `UNION` operator. For more information, see [PPL commands](https://observability.opensearch.org/docs/ppl/commands/) on the OpenSearch website.
+ Added an opt-in partial results mode that returns fast results with a warning when a field is mapped as `text` in some indexes and `keyword` in others. For more information, see [PPL commands](https://observability.opensearch.org/docs/ppl/commands/) on the OpenSearch website.

**Scalability and resiliency**
+ Added opt-in index-level search pruning, which skips whole indexes outside a query's time range before any shard-level work starts. For more information, see [Index-level search pruning](https://docs.opensearch.org/latest/search-plugins/index-level-search-pruning/) on the OpenSearch website.
+ Added the Delete Task API (`DELETE /_tasks/{task_id}`), which removes stored completed task results. For more information, see [Tasks API](https://docs.opensearch.org/latest/api-reference/tasks/tasks/) on the OpenSearch website.

### Enhancements and updates to existing features
<a name="release-notes-opensearch-3-9-enhancements"></a>

**Vector search**
+ Improved radial search with a redesigned graph traversal. In a 10-million-vector benchmark, throughput rose by up to 2.1 times and mean recall rose from 0.85 to 0.97 compared with OpenSearch 3.7. For more information, see [Vector radial search](https://opensearch.org/blog/vector-radial-search/) on the OpenSearch blog.

**Search relevance**
+ Improved LLM-as-a-Judge in Search Relevance Workbench to work with any ML Commons connector, and to report provider timeouts and failed queries clearly. For more information, see [LLM judgment blueprints](https://docs.opensearch.org/latest/ml-commons-plugin/remote-models/supported-connectors/#llm-judgment-blueprints-for-search-relevance-workbench) on the OpenSearch website.
+ Added Mustache template variables to search configurations, such as `{{queryText}}` and custom query set fields. The legacy `%SearchText%` placeholder still works. For more information, see [Using Mustache templates](https://docs.opensearch.org/latest/search-plugins/search-relevance/search-configurations/#using-mustache-templates) on the OpenSearch website.

**Learning to Rank**
+ Added an opt-in, model-level `missing_as_zero` flag for Learning to Rank XGBoost models, which routes missing features as zero and preserves earlier scoring.

**Query and PPL**
+ Added percentage columns to the PPL `top` and `rare` commands.
+ Improved responsiveness for interactive PPL queries by running complex or slow queries on a dedicated thread pool.

**Security**
+ Made the resource sharing and access control framework generally available. The framework is disabled by default and requires fine-grained access control on the domain. To enable it, set `plugins.security.resource_sharing.enabled` to `true` and set `plugins.security.resource_sharing.protected_types` to the list of types to protect (for example, `["anomaly-detector", "ml-model"]`) with `PUT _cluster/settings`. A type is protected only when it's in that list. Alerting workflows (`alerting-workflow`) aren't a supported protected type in this release. For more information, see [Resource sharing and access control](https://docs.opensearch.org/latest/security/access-control/resources/) on the OpenSearch website.
+ Added trailing-wildcard prefix matching for workload management rule principals. For example, `username: "analyst*"` matches by prefix, and an exact value still matches exactly. For more information, see [Workload group rules](https://docs.opensearch.org/latest/tuning-your-cluster/availability-and-recovery/workload-management/workload-group-rules/) on the OpenSearch website.

### Behavior changes and deprecations
<a name="release-notes-opensearch-3-9-behavior-changes"></a>
+ Changed `plugins.query.pruning.enabled` to default to `true`. PPL and SQL queries over wildcard index patterns now skip indexes whose time range can't match the query filter before opening a point-in-time context.
+ Changed the default compression for the 16x and 8x levels to scalar quantization with 2-bit and 4-bit encodings. Check recall on new indexes that set `compression_level` without an explicit encoder.
+ Changed Learning to Rank XGBoost scoring to honor each node's missing-value direction, which changes rankings for some models. Use `missing_as_zero` to restore the previous behavior.
+ Changed SQL arithmetic so that long (BIGINT) overflow is detected instead of silently wrapping.
+ Removed the default `own_index` roles mapping from the Security plugin in open source OpenSearch. This doesn't change behavior on Amazon OpenSearch Service: the service already disables the static `own_index` role, so the mapping pointed to a role OpenSearch Service domains never had. No action needed.
+ Security REST API requests limit names and principal values (users, roles, and backend roles) and path values to 256 characters, and limit other string values in the request body, including DLS and FLS queries, to 4096 characters. Open source lets you change the 4096-character limit with `plugins.security.restapi.max_string_length`; this is a node-level setting, so it isn't configurable on Amazon OpenSearch Service domains.
+ Changed JWT authentication to reject tokens whose subject uses the reserved `plugin:` or `token:` prefix.
+ Changed hybrid queries to be blocked when used with the `dfs_query_then_fetch` search type, because they could return incorrect results.
+ Changed the neural search score ranker processor to reject unsupported combination techniques, such as `arithmetic_mean`, when you create the pipeline. Before, the failure came at search time.
+ Changed the tiered cache default partition count to 16.

For a complete list of changes in OpenSearch 3.8 and 3.9, see the [OpenSearch 3.8 release notes](https://github.com/opensearch-project/opensearch-build/blob/main/release-notes/opensearch-release-notes-3.8.0.md) and the [OpenSearch 3.9 release notes](https://github.com/opensearch-project/opensearch-build/blob/main/release-notes/opensearch-release-notes-3.9.0.md) in the OpenSearch project repository.