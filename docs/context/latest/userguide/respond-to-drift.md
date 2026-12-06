

# Respond to data drift

Data drift is the gap that opens when an upstream source changes (a renamed column, a new table, a restructured knowledge base) and an Agent Context no longer matches it. AWS Context re-syncs the changed source, and entity resolution and grounding propose changes over the new data, but some drift still needs a curator to re-induce an ontology or change a mapping.

**Topics**
+ [Drift signals and notifications](drift-signals.md)
+ [Re-induce an ontology](drift-reinduce-ontology.md)
+ [Review the changes and update the mapping](drift-diff-remap.md)