

# Context customization

Context customization adds knowledge to an Agent Context that its sources do not carry: the ontology that names your business concepts, the business meaning of your tables and columns, the queries your analysts trust, and instructions for the retrieval agent. Each customization is a change, governed by the same curation policies as any other. A customization is not a connection mapping. It does not bind a source, and it does not sync.

To customize an Agent Context in the console, open it, and from **Actions**, choose **Customize context**. The first three customizations run as a *customization task*: you choose what to add, upload the files, and AWS Context reads them once, records what it adds as changes, and finishes. A task never re-runs. The Agent Context’s task list shows each task’s type and status (**Pending**, **In progress**, **Completed**, **Failed**, or **Cancelled**), how many documents it analyzed, how many changes it created, and how many of those the curation policies applied without review. You can cancel a task that has not finished.

A task that uploads a data dictionary or query examples takes 1 to 10 files, up to 10 MiB in total. The file contents are read once and not stored with the task; the task keeps only the file names, sizes, and types.

What a task adds is visible to every reader of the Agent Context.

Through the API, `StartTask` starts a task with one `inputConfiguration` member that sets its type (`IMPORT_ONTOLOGY`, `IMPORT_VERIFIED_QUERIES`, or `IMPORT_DATA_DICTIONARY`). `GetTask`, `ListTasks`, and `CancelTask` manage it. In the curation queue, a task’s changes show **Customization task** as their origin.

**Topics**
+ [Associate ontology](associate-ontology.md)
+ [Upload query examples](upload-query-examples.md)
+ [Upload data dictionaries](upload-data-dictionaries.md)
+ [Customize retrieval instructions](retrieval-instructions.md)