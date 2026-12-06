

# Unstructured ingestion: ontology-guided extraction

Unstructured sources, such as the documents in an Amazon Bedrock knowledge base, have no schema, so AWS Context runs *extraction* over their text. Extraction reads the content and pulls out entities and the relationships between them as instances of the classes and relationship types in the mapping’s ontologies. Because the ontologies tell extraction what to look for, what it finds lands in the sub-graph as typed nodes and edges, not as raw text. In the curation queue, a change from extraction shows **Extraction** as its origin.

Extraction runs on knowledge base connections only. It is not linking. Extraction reads source content to produce new nodes and edges; linking connects nodes that already exist across sub-graphs (see [Linking sub-graphs](linking-sub-graphs.md)).