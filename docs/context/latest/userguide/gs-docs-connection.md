

# Step 1: Look at the document connection

 AWS Context reads documents through a connection to an Amazon Bedrock managed knowledge base. When it ingests a document, it uses an ontology to decide which kinds of entities to extract, such as products, workflows, and observations.

 **To look at the document connection** 

1. Open the AWS Context console, and choose **Agent context** in the navigation pane.

1. Choose **agent-context-sample**, and then choose the **Connections** tab.

1. Find the connection `agent-context-sample-managed-knowledgebase`.

   This connection uses two built-in ontologies: **Enterprise** and **Business Process**. The AWS Glue Data Catalog connection uses the **Data** ontology instead, because it maps tables and columns rather than extracting entities from text.