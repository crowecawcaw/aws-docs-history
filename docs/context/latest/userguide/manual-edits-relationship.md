

# Add, edit, or remove a relationship

To change a relationship between two entities, select one of the entities in the **Graph explorer view**:
+ To add a relationship, choose **Add relationship**, choose the other entity and the relationship type, and save. Both entities must already exist, or be added in the same change.
+ To change a relationship’s attributes, select the relationship and choose **Edit relationship**.
+ To remove a relationship, select it and choose **Remove relationship**.

If the curation policies hold the change, it appears under **Changes to review** (see [Review proposals and quality signals](review-proposals.md)).

Through the API, a relationship is an edge operation in a changeset: a `put`, an `update`, or a `delete`. Each identifies the edge by `edgeId`, which holds the IDs of the two nodes in `from` and `to`, and gives the relationship type in the `edgeType` property.