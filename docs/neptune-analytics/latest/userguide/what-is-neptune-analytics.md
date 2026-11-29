

# What is Neptune Analytics?

Neptune Analytics is a graph database built to run complex analytical queries that touch large portions of a graph. You can use Neptune Analytics to answer questions about how your data connects, such as the following:
+ Detect fraud rings and other groups of connected accounts, devices, and transactions.
+ Find communities and clusters in a network.
+ Rank entities by influence and centrality.
+ Compute shortest paths and check reachability between entities.
+ Resolve records that refer to the same person or entity.
+ Combine vector similarity with graph context, for example in GraphRAG applications.

Neptune Analytics keeps your entire graph in memory, so queries that touch most of the graph return in seconds. Graph algorithms such as PageRank and community detection run inside the database, so you don't export data to a separate processing framework. Vector search runs within graph traversals. With one openCypher query, you can find similar items and then follow their connections.

Neptune Analytics is built for work that needs fast iteration over a whole graph:
+ **Investigation**: Follow connections from a suspicious account, device, or alert to find related activity.
+ **Exploration**: Run ad hoc queries and algorithms to learn the structure of an unfamiliar dataset.
+ **Data science**: Compute graph features, algorithm results, and embeddings, then refine them in quick cycles.

Neptune Analytics complements [Amazon Neptune Database](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html), which serves high-throughput transactional graph workloads. To run intensive analysis, load data into Neptune Analytics from a Neptune Database graph or snapshot, or from graph data stored in Amazon S3.

You can run Neptune Analytics as a provisioned graph or as a Neptune Graph Session, and both use the same engine. Provisioned graphs keep dedicated compute always available, while graph sessions run compute only while working and stop automatically when idle. To choose a type for your workload, see [Choosing a graph type: provisioned graphs and Neptune Graph Sessions](gettingStarted-graph-types.md).

You can get started by [creating a new Neptune Analytics graph](create-graph-using-console.md) and loading data into it in a number of ways.

**Topics**
+ [Neptune Analytics Features](neptune-analytics-features.md)
+ [When to use Neptune Analytics and when to use Neptune Database](neptune-analytics-vs-neptune-database.md)