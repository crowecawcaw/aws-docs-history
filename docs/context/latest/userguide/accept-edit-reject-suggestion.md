

# Accept, edit, or reject a grounding proposal

For each grounding proposal, you decide whether and how to apply it. Open the Agent Context’s **Curation** tab and choose the change under **Changes to review**.
+  *Approve* – Apply the proposed links. Choose **Approve**.
+  *Edit* – Remove the links you do not want, then approve. Choose **Edit proposal** and clear the relationships to drop. A column link can be removed on its own, but removing a table’s link also removes every column link under that table, and at least one link must remain.
+  *Reject* – Discard the proposal. Choose **Reject**. To drop every link in a proposal, reject it; you cannot edit it down to nothing.

A rejected proposal is final. For the review workflow, see [Review proposals and quality signals](review-proposals.md).

Through the API, `AcceptCurationProposal` and `RejectCurationProposal` take the proposal’s `revisionId`. To edit, call `UpdateChangeSet` with the changeset’s current `changeSetVersion` (from `GetChangeSet`) and the operations to remove, copied unchanged from `ListChangeSetOperations`. Each edit gives the proposal a new `revisionId`, so read it again before you accept.