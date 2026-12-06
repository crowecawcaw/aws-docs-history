

# Unstructured to unstructured linking through shared ontology types

When two unstructured sources are mapped onto ontologies that share types, AWS Context links the entities their sub-graphs extracted as instances of the same class. For example, if a knowledge base of policies and a knowledge base of procedures are both mapped with an ontology that defines a `Rule` class, the rule entities extracted from each source can be linked as instances of `Rule`, so an agent can traverse from a procedure to the rule that governs it even though they came from different sources.