

# Configuring access to knowledge bases in AWS Quick

With knowledge base access, people can create knowledge bases from your organization's content, such as an Amazon S3 bucket, Google Drive, Microsoft OneDrive, or Microsoft SharePoint Online. Agents, chat, and spaces answer from these knowledge bases. A *data access integration* holds the authentication for a third-party service, and each knowledge base that uses it selects specific content. For Google Drive, Microsoft OneDrive, and Microsoft SharePoint Online, you can set up service credentials once instead of having each user sign in. Quick can then sync each document's access control list (ACL), so that people see answers only from documents that they can open.

For information about how people create and use knowledge bases, see [Knowledge bases](knowledge-base-integrations.md). To bring an existing Amazon Q Business index or an Amazon Bedrock managed knowledge base, see [Bring Your Own Amazon Q Business Index (BYOI)](quick-byoa.md) and [Bring your own Amazon Bedrock managed knowledge base](quick-byo-bedrock-kb.md).

**Topics**
+ [Data access integrations](data-access-integrations.md)
+ [Configuring access to Amazon S3 for knowledge bases](configuring-access-to-amazon-s3-for-knowledge-bases.md)
+ [Configuring access to Google Drive](configuring-access-to-google-drive.md)
+ [Configuring access to Microsoft OneDrive](configuring-access-to-microsoft-onedrive.md)
+ [Configuring access to Microsoft SharePoint Online](configuring-access-to-microsoft-sharepoint-online.md)