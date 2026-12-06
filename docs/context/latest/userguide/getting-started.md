

# Getting started with AWS Context

To see how AWS Context works, build an Agent Context from sample data. AWS Context creates the sample for you: a small online store with orders, products, and customers in the AWS Glue Data Catalog, plus a store policy and customer support chats in an Amazon Bedrock managed knowledge base. You don’t need to connect any data of your own.

The three tutorials in this chapter build on each other. Complete them in order.

1.  [Tutorial: Create a sample Agent Context and ask your first question](gs-tutorial-sample.md) – Create the sample, look at the entities that AWS Context built from it, and ask a question in the console.

1.  [Tutorial: Explore the documents in the sample Agent Context](gs-tutorial-documents.md) – See what AWS Context extracted from the store policy and support chats, and ask questions that the documents answer.

1.  [Tutorial: Query the sample Agent Context over MCP](gs-tutorial-mcp.md) – Connect a Model Context Protocol (MCP) client to the Agent Context, ask a question from your agent, and examine how AWS Context built the answer.

When you’re ready to use your own data, see [Connecting data sources](connecting-data-sources.md).

**Note**  
The sample creates resources in your account that you pay for until you delete them. To delete them, see [Clean up](gs-cleanup.md).

**Topics**
+ [Tutorial: Create a sample Agent Context and ask your first question](gs-tutorial-sample.md)
+ [Tutorial: Explore the documents in the sample Agent Context](gs-tutorial-documents.md)
+ [Tutorial: Query the sample Agent Context over MCP](gs-tutorial-mcp.md)