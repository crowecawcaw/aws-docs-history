

# Unstructured path

An unstructured source contains shared business knowledge that does not fit into database tables. It can include documents, wiki pages, playbooks, support articles, and application data. These sources describe the people, products, policies, and processes that agents need to understand. Their meaning and relationships are embedded in natural-language text.

 AWS Context ingests this content and turns it into governed, retrievable business context. Managed ingestion processes documents into passages, creates embeddings, and builds a retrieval index for semantic search. This lets agents find relevant information by meaning, even when the words in a question differ from the words in a source document.

The ontology that you apply to the connection guides extraction. AWS Context identifies business entities and relationships in the content. It adds them to the Agent Context graph, where they can connect with related data from structured sources. Inferred changes pass through the curation loop before agents rely on them.

You can connect an existing Amazon Bedrock Managed Knowledge Base to an Agent Context. If you do not already have one, AWS Context provisions a managed knowledge base when you set up the unstructured source. The managed knowledge base handles document ingestion, indexing, and retrieval infrastructure.

When a user or agent asks a question, the Context retrieval agent finds relevant business context in the Agent Context. It retrieves supporting passages from the managed knowledge base and can return a grounded answer. This approach gives teams one governed place for semantic retrieval and shared business context. Agents can use the same ingestion, embeddings, retrieval index, and graph instead of operating separate retrieval pipelines.

For information about connecting and configuring unstructured sources, see [Connect a managed knowledge base to AWS Context](unstructured-connect-kb.md).