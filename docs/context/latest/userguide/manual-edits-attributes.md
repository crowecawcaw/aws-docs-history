

# Edit entity attributes

To correct or enrich an entity’s attributes, select the entity in the **Graph explorer view**, choose **Edit entity**, and change or add attributes. Editing changes the attributes you touch and leaves the others alone. Use the same action to correct an attribute that was ingested or inferred wrongly. As with any change, the curation policies decide whether the edit applies at once or is held for review.

Through the API, this is an `update` operation on the node, with the attributes in `properties` (up to 50 entries in one operation). Each value is wrapped in the member that names its type, such as `stringValue` or `longValue`. For a worked example, see [Manage instructions with the API](retrieval-instructions.md#retrieval-instructions-api).