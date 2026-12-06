

# Examples with a customer and an order

The following illustrative examples show how shared ontology types link sub-graphs. They use generic business concepts, not data from any specific organization.
+  *Linking a customer table to customer references in documents* – Suppose a catalog connection ingests a customer table as structured nodes, and a knowledge base connection extracts customer references from support documents. If both mappings use an ontology that defines a `Customer` class, AWS Context can link the structured customer nodes to the extracted customer entities through `Customer`. An agent can then start from a customer row in the catalog and traverse to the documents that mention that customer.
+  *Linking an order across sources* – Suppose one mapping ingests an order table and another extracts order references from fulfillment documents, and both use an ontology with an `Order` class and a `places` relationship type from `Customer` to `Order`. AWS Context links the order data from each source through `Order`, so an agent can follow a customer to the orders they placed and on to the documents about those orders, across the structured and unstructured sources.