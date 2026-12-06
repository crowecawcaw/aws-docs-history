

# Built-in ontologies

With AWS Context, you get three built-in ontologies, also called system ontologies. AWS publishes and maintains them, so an Agent Context has a working model as soon as you connect a source. You don’t need to define one yourself. Like any ontology, each built-in ontology defines entity types (classes) and the relationship types that connect them.

The following table summarizes the three built-in ontologies.


| Ontology | What it models | Connections that use it | 
| --- | --- | --- | 
|  [Data](ontology-data.md)  | Your data estate: catalogs, databases, tables, and columns, along with their business metadata and the lineage between them. |  AWS Glue Data Catalog, Snowflake, and Databricks Unity Catalog | 
|  [Enterprise](ontology-enterprise.md)  | The people, organizations, and work that your documents describe: who works where, who owns what, what was decided, and what happened. |  Amazon Bedrock Managed Knowledge Base | 
|  [Business Process](ontology-business-process.md)  | How work gets done and why: workflows, procedures, tasks, rules, and the reasoning behind decisions. |  Amazon Bedrock Managed Knowledge Base | 

When you add a connection to an Agent Context, you choose the ontologies that it uses. A structured source uses the Data ontology. For an Amazon Bedrock Managed Knowledge Base, you can pick up to 10 ontologies from a list that includes the Enterprise and Business Process ontologies as well as your own published custom ontologies.

All three built-in ontologies share a small set of common entity types, such as business concepts, metrics, question patterns, and validated SQL examples. These common types let entities from different ontologies connect in one Agent Context. Each ontology’s tables list them in the last row. The tables on these pages group types by topic to make them easier to read. The groups don’t appear in the console or the API. For example, a metric that a document defines can point to the table column that the metric is computed from.

A built-in ontology is always in the **Published** state. You can’t edit, delete, or download it. To model concepts that the built-in ontologies don’t cover, create a custom ontology. For more information, see [Bring your own ontology](ontology-byo.md) and [Induce an ontology from documents](ontology-induce.md).

In application programming interface (API) requests, you refer to the built-in ontologies by their IDs: `data`, `enterprise`, and `business-process`.

The tables on these pages use the type names that the console shows, such as `Person` and `worksFor`. API responses use the full type name instead, such as `AWS::BEDROCK_KNOWLEDGE_BASE::PERSON` and `AWS::BEDROCK_KNOWLEDGE_BASE::WORKS_FOR`.

**Topics**
+ [Data ontology](ontology-data.md)
+ [Enterprise ontology](ontology-enterprise.md)
+ [Business Process ontology](ontology-business-process.md)