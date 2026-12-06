

# What is AWS Context and how it works

Agents are far more accurate when they understand your data and your business. But that knowledge is spread across databases, documents, applications, and people. AWS Context connects to these sources where they already live. It builds a context graph that maps your business: what your terms mean, how your numbers are calculated, and which rules apply. Agents use this context to find and interpret relevant information for tasks spanning different systems and business functions. Expert corrections and agent feedback help improve the context graph, so knowledge gained in one task can benefit other agents. You decide what agents can access and which changes need review. Every answer shows its sources.

You create an Agent Context and connect it to your sources. AWS Context doesn’t move your data out of its source systems. It indexes your metadata and documents and builds the Agent Context from them. When an answer needs the data itself, it queries the source directly.

Agents reach the Agent Context through Model Context Protocol (MCP) tools and APIs, so agents built with Amazon Bedrock AgentCore, AWS Quick, or any MCP-compatible framework can use it. Agents can search the graph, follow relationships across systems, get answers that cite their sources, and query supported data sources directly.

The Agent Context improves with use. Your experts correct what AWS Context infers. With the feedback loop, agents also propose new knowledge from the tasks they finish. Curation policies decide whether AWS Context applies each change, sends it to an expert for review, or discards it. Once a change is applied, it is available to every agent that uses the same Agent Context.

 AWS Context is identity-aware and governed. Identity-aware means that AWS Context scopes every request to the permissions of the requesting user or agent, so an agent receives context only for data that the caller is authorized to see. Governed means that every proposed change goes through a curation policy, which applies the change, sends it for review, or discards it before any agent can use it, and that every answer traces back to the sources, relationships, and paths that produced it.

To get started, connect your sources and create an Agent Context in the AWS Management Console. If you’re new to AWS Context, see [How AWS Context works](how-it-works-architecture.md) and [Getting started](getting-started.md).

**Topics**
+ [Overview and value proposition](what-is-overview.md)
+ [Key resources and concepts](what-is-concepts.md)
+ [Architecture](how-it-works-architecture.md)
+ [How AWS Context relates to other AWS services](how-it-works-related.md)
+ [Use cases](what-is-use-cases.md)
+ [Region availability](what-is-regions.md)