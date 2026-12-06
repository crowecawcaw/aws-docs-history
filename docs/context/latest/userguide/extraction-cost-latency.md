

# Cost and latency considerations for extraction

Structured ingestion and unstructured extraction do different amounts of work, which affects how long a build takes:
+ Structured ingestion is deterministic schema ingestion and does not run extraction, so it is generally faster and more predictable.
+ Unstructured extraction analyzes source text to infer entities and relationships, so it does more work per unit of content and takes longer, especially for large sources.

To limit the work extraction does, filter a knowledge base mapping to the content you need. The mapping’s data filters limit documents by file type, tags, creation or modification date, and size (see [Create a data mapping](create-a-data-mapping.md)).