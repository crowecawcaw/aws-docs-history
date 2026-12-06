

# What linking does not do

Linking joins sub-graphs through shared types, and nothing more. In particular, linking:
+  *Does not move or copy source data* – Linking adds edges between nodes that already exist in the Agent Context. It does not copy data out of a source.
+  *Is not extraction* – Linking does not read source text to produce new entities. Extraction, which runs on unstructured sources only, does that (see [Unstructured ingestion: ontology-guided extraction](unstructured-ingestion.md)).
+  *Does not merge or deduplicate nodes* – Linking connects nodes of the same type with edges; it does not collapse two nodes into one. *Entity resolution*, described next, does that.

Entity resolution finds nodes that describe the same thing, such as one customer that appears under different names in two sources. It runs in the background while the Agent Context’s **Entity resolution** setting is on, which is the default. When it finds duplicates, it proposes a merge that creates one canonical node, links each duplicate to it, and keeps the duplicates; in the curation queue, the change’s origin reads **Entity resolution**. The curation policies decide whether the merge applies at once or waits for review. You can also merge two nodes yourself from the graph (see [Manual edits to relationships and attributes](manual-edits.md)). Turning entity resolution off stops new runs but leaves existing canonical nodes in place.