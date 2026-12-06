

# View the consolidated graph

Once ingestion has run, you can review the consolidated graph to confirm that the sub-graphs built and linked as you expected, for example that a structured source and an unstructured source are connected through the ontology types they share.

Open the Agent Context’s **Graph explorer view** to browse nodes and the edges between them. Search for a node, then expand its neighbors to confirm that a structured source and an unstructured source are connected through the types they share. Through the API, `SearchAgentContext` finds a node and `TraverseAgentContext` returns its neighbors up to three hops away. See [Retrieving context](retrieving-context.md).