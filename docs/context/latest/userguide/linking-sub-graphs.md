

# Linking sub-graphs

Each data mapping produces its own sub-graph. *Linking* is how AWS Context joins those sub-graphs into one consolidated graph, so that an agent can follow a relationship from data that came from one source to data that came from another. Linking connects nodes that already exist through the ontology types they share; it does not read source content to produce new nodes, which is what extraction does.

**Topics**
+ [Unstructured to unstructured linking through shared ontology types](linking-unstructured-to-unstructured.md)
+ [Structured to unstructured linking through schema types](linking-structured-to-unstructured.md)
+ [Examples with a customer and an order](linking-examples.md)
+ [What linking does not do](what-linking-does-not-do.md)