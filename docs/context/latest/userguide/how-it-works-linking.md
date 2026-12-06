

# Linking

Linking connects the structured and unstructured sub-graphs into one consolidated graph. The connective tissue is the ontology: when a business concept in an ontology describes both a column in a structured source and an entity extracted from a document, AWS Context creates edges that tie those representations to the shared ontology type. For example, a `Customer` ontology type can link a customer table from a catalog to customer references found in support documents, so an agent can traverse from one to the other.

Linking is not extraction. Extraction reads unstructured text to discover entities and relationships; linking creates edges between nodes that already exist, based on the ontology types they share. Because linking runs over the sub-graphs that both paths produce, the ontology you apply through a data mapping determines how well sources connect.