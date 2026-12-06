

# Review, edit, and publish a draft

A successful induction gives you a draft ontology. A language model wrote the draft from your documents, so review the draft before you publish it. You can’t use a draft in an Agent Context, or as a template ontology, until you publish it. Publishing is final. After you publish, you can’t edit the draft or change the ontology back to a draft.

**Topics**
+ [The draft review workflow](#ontology-review-workflow)
+ [What an induced draft contains](ontology-draft-contents.md)
+ [Review a draft ontology](ontology-draft-review.md)
+ [Edit a draft ontology](ontology-draft-edit.md)
+ [Fix validation issues](ontology-fix-validation-errors.md)
+ [Publish a draft ontology](ontology-draft-publish.md)
+ [Troubleshoot ontology induction](ontology-induce-troubleshoot.md)

## The draft review workflow
<a name="ontology-review-workflow"></a>

To turn a draft into an ontology that you can use, follow these steps:

1.  **Understand the draft.** Learn what an induced draft contains and why some terms might be missing. See [What an induced draft contains](ontology-draft-contents.md).

1.  **Review the draft.** Check its classes, attributes, and relationships against your business. See [Review a draft ontology](ontology-draft-review.md).

1.  **Edit the draft.** Add, change, or delete terms until the draft describes your business. See [Edit a draft ontology](ontology-draft-edit.md).

1.  **Fix validation issues.** Correct any problems that AWS Context finds when it checks the draft. See [Fix validation issues](ontology-fix-validation-errors.md).

1.  **Publish the draft.** Make the ontology final so that you can use it. See [Publish a draft ontology](ontology-draft-publish.md).

If a step fails, see [Troubleshoot ontology induction](ontology-induce-troubleshoot.md).

Only an induced ontology has a draft. An ontology that you bring with [`CreateOntology`](https://docs.aws.amazon.com/context/latest/APIReference/API_CreateOntology.html) has the status `PUBLISHED` as soon as AWS Context accepts it. For information about how to bring your own ontology, see [Bring your own ontology](ontology-byo.md).