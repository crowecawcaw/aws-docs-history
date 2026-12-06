

# Grounding structured data in an ontology

With structured data grounding, agents can find your tables by the business concepts that the tables contain. Grounding links the tables and columns in your AWS Glue Data Catalog to the classes and properties of a custom ontology. For example, grounding can propose linking a table named `orders` to the ontology’s `Order` class, and its `order_date` column to the class’s `orderDate` property.

To ground your tables, associate a published custom ontology with an [Agent Context](what-is-key-resources.md#what-is-agent-context). The Agent Context must map an AWS Glue Data Catalog connection. AWS Context then proposes links from each table to a class in that ontology, and from the table’s columns to the class’s properties.

Each proposed set of links arrives as a [curation proposal](review-proposals.md) in the curation queue. The curation queue is the list of proposed changes that wait for your decision. Under the default curation policy, AWS Context doesn’t link anything until you approve the proposal. On the AWS Context console, the queue is on the **Curation** tab of your Agent Context.

**Topics**
+ [How structured data grounding works](ontology-grounding-how-it-works.md)
+ [Prerequisites for structured data grounding](ontology-grounding-prerequisites.md)
+ [Start grounding by associating an ontology](ontology-grounding-start.md)
+ [Review and edit grounding proposals](ontology-grounding-review.md)
+ [What triggers grounding](ontology-grounding-updates.md)
+ [Turn grounding off and on](ontology-grounding-turn-off.md)
+ [Troubleshoot structured data grounding](ontology-grounding-troubleshoot.md)