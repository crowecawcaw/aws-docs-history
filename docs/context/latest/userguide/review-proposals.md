

# Review proposals and quality signals

When the curation policies hold a change instead of applying it, the change appears under **Changes to review** on the Agent Context’s **Curation** tab. A curator decides whether an inferred or submitted change is accurate enough to reach your agents.

A held change is **Pending review** until a curator decides it, then **Approved** or **Rejected**. It is **Failed** if it was approved but could not be written, superseded if a newer change for the same content replaced it, and archived if the connection that produced it was removed from the Agent Context. A change can also leave the queue on its own: a curation policy with automatic rejection turned on rejects it when the time you set runs out, and the change shows when that will happen.

Open a change to see what it adds, edits, or removes, then choose **Approve** or **Reject**. Before approving, you can choose **Edit proposal** to drop relationships you do not want to publish. For what you can edit, see [Accept, edit, or reject a grounding proposal](accept-edit-reject-suggestion.md).

Approving a change publishes it. If the publish fails, for example because an associated ontology was deleted, the change ends **Failed**.

Most held changes come from background work: entity resolution merges duplicate entities, ontology grounding links your ontology’s classes to the tables that instantiate them, and trace analysis derives skills and instructions from recorded agent sessions. The curation policies govern these changes like any other. A skill from the feedback loop can show as unverified, which means that AWS Context didn’t evaluate it before it proposed it (see [How trace analysis evaluates learnings](feedback-how-it-works.md#feedback-evaluation)). Customization tasks are another source (see [Context customization](context-customization.md)).

Through the API, `ListCurationProposals` lists the proposals in one status (`PENDING_REVIEW` for the queue), and `GetCurationProposal` reads one. `AcceptCurationProposal` and `RejectCurationProposal` take the proposal’s `revisionId`, so a decision made on a stale view is refused. `UpdateChangeSet` edits a held changeset and gives the proposal a new `revisionId`.

**Topics**
+ [Review queue](review-queue.md)
+ [Provenance indicators](review-confidence-provenance.md)
+ [Bulk accept and reject](review-bulk.md)