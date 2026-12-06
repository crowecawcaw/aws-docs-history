

# Architecture

 AWS Context sits between the agents that consume context and the data stores that hold it. It connects to your sources where they live, builds an Agent Context from their metadata and content, and serves relevant context to agents through a set of interfaces.

An Agent Context is a graph. AWS Context represents the things in your business as *nodes* and the connections between them as typed, directional *edges*. Data nodes represent physical source objects such as tables, columns, and documents; ontology type nodes represent the business concepts that an ontology defines. The sections that follow describe how a source becomes part of that graph and what keeps the graph accurate over time.

**Note**  
Your data stays in your sources. AWS Context connects to your sources where they live rather than copying your data into a separate store. The Agent Context stores a graph of metadata and extracted knowledge, while your records and documents remain in the systems that own them.

**Topics**
+ [Architecture layers and end-to-end flow](how-it-works-architecture-flow.md)