

# Step 2: Explore a document and its entities

In this step, you see the entities that AWS Context extracted from the store policy.

 **To explore a document** 

1. Choose the **Entities** tab.

1. In **Search entities by name or filter by property**, enter `store_policy`, and then choose `documents/store_policy.md`.

   The panel shows the document’s details. Its **Type** is **Document**, and its **Properties** include the knowledge base that it came from, its source URI, and when AWS Context received it.

1. Expand **Relationships**.

   The relationships show the entities that AWS Context extracted from the policy. For example, the workflows *modify pending orders* and *exchange delivered orders* are related to the store policy document (`RELATED_TO`).

1. Choose one of the workflows to see its details and the document that it came from.

1. Return to the **Entities** list, and search for `chat`.

   Each support chat is its own document. Some chats are linked to products that AWS Context extracted from them, such as the products that a customer asked about.

**Note**  
In the sample, entities extracted from documents are related to the documents that they came from, not directly to tables. AWS Context brings tables and documents together when it answers a question, as you see in [Step 4](gs-docs-both.md).