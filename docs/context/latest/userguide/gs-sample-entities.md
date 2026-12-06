

# Step 2: Explore the entities

 AWS Context builds the Agent Context from the metadata of your sources, not from a copy of your data. In this step, you see what it built from the sample tables.

 **To explore the entities** 

1. On the **agent-context-sample** page, choose the **Entities** tab.

   The **Entities** list shows every entity in the Agent Context, with its type. For the sample, you see tables such as `customers` and `orders`, their columns, glossary terms such as **Pending order**, and documents from the knowledge base.

1. In **Search entities by name or filter by property**, enter `orders`.

   The list shows the entities that match, including the `orders` table, its table profile, and related entities from the documents.

1. Choose the `orders` entity of type **Table**.

   A panel opens with the entity’s details:
   +  **Type** – **Table**.
   +  **Ontology** – **Data**, the built-in ontology that AWS Context applies to AWS Glue Data Catalog sources.
   +  **Source** – The AWS Glue table that the entity represents.
   +  **Properties** – Metadata that AWS Context collected, such as the table description.
   +  **Relationships** – Links to other entities, such as the table’s columns (`HAS_COLUMN`) and the glossary terms that it’s tagged with (`TAGGED_WITH`).

1. Expand **Relationships**, and then choose a column or glossary term to open that entity’s details.