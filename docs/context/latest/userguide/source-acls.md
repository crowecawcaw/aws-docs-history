

# Source ACLs

A *source ACL* is the access control list that a connected system keeps for an item: who may read a document in a knowledge base, or who may read a table behind a catalog. AWS Context does not replace those lists with its own. For an unstructured source, it copies each document’s ACL onto the nodes built from that document and filters by it at query time. For a structured source, it records no ACL and leaves enforcement to the source when a query reads data. This section covers both, and the limits of each.

Source ACLs control who can read the data behind a source at query time. For how AWS Context learns who is asking, see [End-user identity propagation](identity-propagation.md).

**Topics**
+ [Unstructured sources: ACLs attached at ingestion](source-acls-unstructured-ingestion.md)
+ [Unstructured sources: ACLs on content from multiple documents](source-acls-unstructured-multiple-documents.md)
+ [Unstructured sources: syncing ACL changes](source-acls-unstructured-sync.md)
+ [AWS-native structured sources: AWS Lake Formation enforcement at query time](source-acls-structured-lake-formation.md)
+ [AWS-native structured sources: metadata vs. data access](source-acls-structured-metadata-vs-data.md)
+ [Snowflake and Databricks: per-user enforcement at the source](source-acls-third-party-enforcement.md)
+ [Snowflake and Databricks: identity mapping](source-acls-third-party-identity-mapping.md)
+ [ACLs on content you write](source-acls-curator-and-trace.md)
+ [Limitations by source and release stage](source-acls-limitations.md)