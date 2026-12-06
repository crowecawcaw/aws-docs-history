

# Review the changes and update the mapping

After a source changes, review what shifted and update how the source maps into an Agent Context:

1. In the **Changes** list, filter by the source’s connection and the **Published** status to see which entities and relationships the sync wrote.

1. Edit the affected connection mapping: its filters, its path, or the ontologies it applies (see [Edit and remove a mapping](edit-and-remove-a-mapping.md)). To change which part of the source the connection exposes, edit the connection’s data scope instead.

1. Let the sync run, then work through the resulting proposals in the review queue.

No view reports the difference between an Agent Context and its source in one place. The **Changes** list is the record of what changed.