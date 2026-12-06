

# What you get

With AWS Context, you get an agent context and three ways for agents to use it, from a managed loop that answers a question end to end to low-level tools that your harness controls directly:
+  **Agent context** – The resource that holds the context graph, which AWS Context builds from your connected databases, documents, and applications and updates as those sources change. AWS Context extracts and enriches entities and relationships automatically. Curation policies decide which changes AWS Context applies directly and which go to your team for review.
+  **Agentic retrieval** – For natural-language questions, agents call `AgenticRetrieve`. It runs a managed loop that searches and traverses the agent context. When a question needs the data itself, it queries the underlying sources, and it can return a grounded answer with citations. It works with unstructured sources, such as documents, and with supported structured sources, such as databases.
+  **Context graph search and traversal** – `SearchAgentContext` finds the entities that are relevant to a request, and `TraverseAgentContext` follows relationships from a result to connected entities. The graph already stores those relationships, so agents can answer questions that span systems without rebuilding joins when the query runs.
+  **Data query** – Low-level tools that query your data sources directly. One set of MCP tools covers structured sources, such as databases, and unstructured sources, such as knowledge bases, so you don’t configure a separate connection for each source. For structured sources, one query can join and aggregate data across sources without moving it.

Any MCP-compatible agent can connect to the agent context, including agents built with Amazon Bedrock AgentCore, Amazon EKS, AWS Quick, Strands Agents, Claude Code, and Kiro.