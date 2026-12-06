

# Unstructured sources

 AWS Context connects to documents and to application content, such as Salesforce records, through Amazon Bedrock Managed Knowledge Bases. You set up the knowledge base and its data sources in Amazon Bedrock. Then you create a `BEDROCK_KNOWLEDGE_BASE` connection to the knowledge base in AWS Context and bind the connection into an Agent Context. AWS Context runs ontology-guided extraction over the content that the knowledge base sends, and copies each document’s access control list (ACL) onto the nodes that it builds from the document.

This section covers only the settings that AWS Context needs. For how to create a managed knowledge base, connect its data sources, and sync them, see [Build a managed knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-build-managed.html) in the *Amazon Bedrock User Guide*.

**Topics**
+ [Choose how queries read the knowledge base](unstructured-query-access.md)
+ [Connect a managed knowledge base to AWS Context](unstructured-connect-kb.md)
+ [Document ACLs from your connectors](unstructured-acls.md)
+ [SharePoint and OneDrive](unstructured-sharepoint-onedrive.md)
+ [Google Drive](unstructured-google-drive.md)
+ [Amazon S3 with optional metadata](unstructured-s3.md)
+ [Confluence](unstructured-confluence.md)
+ [Web](unstructured-web.md)
+ [Salesforce](unstructured-salesforce.md)
+ [ServiceNow](unstructured-servicenow.md)
+ [Zendesk](unstructured-zendesk.md)
+ [Box](unstructured-box.md)
+ [Dropbox](unstructured-dropbox.md)
+ [Other sources through the custom connector](unstructured-custom.md)
+ [Supported file types and size limits](unstructured-file-types.md)
+ [Known limitations](unstructured-limitations.md)