

# Manual edits to relationships and attributes

A curator can change an Agent Context directly when the system did not infer something, inferred it incorrectly, or when you want to add knowledge by hand. Nothing writes to an Agent Context directly: a manual edit is a change, and the curation policies govern it exactly as they govern an inferred change. This gives you a single, auditable path for every change.

In the console, you edit the graph from the Agent Context’s **Graph explorer view**. Select a node or an edge to add or edit an entity, add or edit a relationship, or remove either. Each save is a change that the curation policies decide on: it applies at once, or it waits under **Changes to review** on the **Curation** tab.

After you save, the change’s status tells you what happened:
+  **Published** – AWS Context applied the change.
+  **Pending** – AWS Context is holding the change for curator review.

A change can later reach two more statuses: suppressed, when a policy or a curator rejected it, and **Failed**, when it was approved but could not be written. Those two and **Published** are final. The **Changes** list on the **Curation** tab shows every change with its status and origin; a change you made by hand has the origin **Direct modification**.

Through the API, you make a manual edit with `CreateChangeSet`. A changeset carries a list of 1 to 1,000 operations. Each operation is a `put`, an `update`, or a `delete`, and names a node (by `nodeId`) or an edge (by `edgeId`, which holds the IDs of the edge’s two nodes in `from` and `to`). The response’s `status` is `PUBLISHED` or `PENDING`. `GetChangeSet`, `ListChangeSets`, and `ListChangeSetOperations` read changesets back.

**Topics**
+ [Add, edit, or remove a relationship](manual-edits-relationship.md)
+ [Edit entity attributes](manual-edits-attributes.md)
+ [How manual edits persist across rebuilds](manual-edits-persistence.md)