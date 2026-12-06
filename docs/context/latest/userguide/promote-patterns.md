

# Dev, test, and production patterns

A common pattern uses a separate Agent Context for each environment:
+ In a **development** Agent Context, author ontologies, connection mappings, and curation policies and iterate freely.
+ In a **test** Agent Context, validate against your evaluation scenarios (see [Evaluating context](evaluating-context.md)) with production-like data.
+ In a **production** Agent Context, map only the ontologies, and associate only the curation policies, that passed evaluation.

Ontologies and curation policies are top-level resources that any number of Agent Contexts can reference, so you promote a validated one by referencing its published version from the next environment: choose the ontology in the next Agent Context’s connection mappings, and attach the curation policy to it.