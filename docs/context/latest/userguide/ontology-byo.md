

# Bring your own ontology

If your organization already maintains an ontology, you can upload it to AWS Context instead of starting from a built-in ontology. Upload an OWL ontology file in Turtle format (`.ttl`). AWS Context checks the file, stores it, and derives from it the classes, properties, and relationships that an Agent Context uses. If the checks pass, AWS Context publishes the ontology. There’s no draft to review.

Upload an ontology when you have one of the following:
+ An ontology that you author in a tool such as Protégé.
+ A standard vocabulary, such as schema.org or an industry model, that you want to use as it is or with your own additions.

If your business doesn’t have a formal ontology definition, you can use ontology induction to draft one from your documents. For more information, see [Induce an ontology from documents](ontology-induce.md).

**Topics**
+ [Supported ontology file format](ontology-formal-files.md)
+ [Prepare your ontology file](ontology-prepare-file.md)
+ [How business rules are used](ontology-business-rules-preserved.md)
+ [Upload an ontology](ontology-upload-validate.md)
+ [Errors and warnings after an upload](ontology-byo-issues.md)
+ [Limits for an uploaded ontology](ontology-byo-limits.md)
+ [Change an uploaded ontology](ontology-byo-change.md)