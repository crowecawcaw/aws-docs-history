

# Ontology grounding: suggested links between your ontology and your data

After AWS Context ingests a structured source, it proposes how the classes in your ontology relate to the tables and columns in that source. This is *ontology grounding*: AWS Context infers that a class such as `Customer` is instantiated by a table such as `customers`, and proposes a link between them, which you review before it reaches your agents. Grounding does not choose or change your data mappings. It adds links inside the sub-graphs your mappings built, and the table and column nodes stay as they are.

**Topics**
+ [How grounding proposals work](how-suggestions-work.md)
+ [Accept, edit, or reject a grounding proposal](accept-edit-reject-suggestion.md)
+ [Tips for improving grounding quality](tips-for-suggestion-quality.md)