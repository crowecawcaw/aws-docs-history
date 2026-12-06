

# Key concepts

The following concepts are used throughout the AWS Context documentation.

## Ingestion, extraction, and linking
<a name="ingestion-extraction-and-linking"></a>

These three terms describe how source data becomes context, and each applies at a different point:
+  **Ingestion** – Reading source data into an Agent Context, based on a connection’s configuration. Ingestion applies to every source. AWS Context ingests structured sources, such as cataloged databases, directly as database, table, and column nodes, with no extraction. For unstructured sources, extraction runs as part of ingestion. Ingestion usually runs automatically when a source changes or on a schedule, and you can also sync a connection on demand.
+  **Extraction** – Analyzing unstructured text to pull out the entities and relationships it describes. Extraction applies only to the unstructured path, such as documents and wiki pages. It is text processing: structured data already has a schema, so it doesn’t need extraction.
+  **Linking** – Connecting business concepts from an ontology, such as Customer, to the physical data that represents them, such as tables and columns or extracted entities. Linking applies to both paths. It creates relationships between nodes that already exist in the graph and doesn’t analyze text, so it is not extraction. The tables and columns remain in the graph, and the ontology concepts are added alongside them.

## Automatic graph building
<a name="automatic-graph-building"></a>

Automatic graph building is how AWS Context builds and enriches the Agent Context without manual work. After you connect your sources, AWS Context does the following:
+ Maps unstructured assets to your ontologies.
+ Discovers cross-dataset join and partial-view relationships.
+ Refines knowledge from query log signals.
+ Imputes semantic annotations and glossary terms.

Background jobs also look for contradictions, duplicate entities, and missing annotations, and they use lineage signals to favor canonical documents over stale ones.

Automatic graph building proposes each change. It doesn’t write directly to the graph. The curation policy associated with the Agent Context decides whether a proposed change is applied automatically, held for human review as a change to review, or discarded, so agents see only published, trusted knowledge.