

# Step 1: Create the sample Agent Context

You create the sample from the **Overview** page of the AWS Context console. AWS Context sets up the sample data, the connections, and the Agent Context for you.

 **To create the sample Agent Context** 

1. Open the AWS Context console at https://console.aws.amazon.com/context/.

1. In the navigation pane, choose **Overview**.

1. Under **Quick create**, in **Try agent context with sample data**, choose **Create context with sample data**.

   Setup starts right away. AWS Context opens the new Agent Context, **agent-context-sample**, with the status **Creating** and the message **Ingesting data into the sample context**.

1. Wait for setup to finish. It usually takes a few minutes. When the message **Data ingestion for "agent-context-sample" is complete** appears, the status changes to **Active**.

On the Agent Context’s **Details** tab, the **Summary** shows the Agent Context’s ARN, Region, and the number of entities and relationships. On the **Connections** tab, you can see the two connections that the sample created:
+  `agent-context-sample-data-catalog` – An AWS Glue Data Catalog connection to the database `agent_context_sample_database`. It uses the built-in **Data** ontology.
+  `agent-context-sample-managed-knowledgebase` – A connection to the Amazon Bedrock managed knowledge base that holds the sample documents. It uses the built-in **Enterprise** and **Business Process** ontologies to extract entities from them.