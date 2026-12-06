

# Document ACLs from your connectors

 AWS Context applies a document’s ACL only if the knowledge base crawled one. When a data source doesn’t crawl ACLs, the knowledge base sends its documents as public, and every caller that can query the Agent Context can receive the content extracted from them. For how AWS Context records and enforces ACLs, see [Source ACLs](source-acls.md).

The knowledge base crawls each source with the credentials that you configure on the connector, not as each user, so the crawl is connection-level. Access for each user comes from the ACLs that the crawl collects. Whether a data source crawls ACLs depends on the connector and on the authentication type that you choose for it. The topics that follow list the requirement for each connector. For the full list, see [Access Control Lists awareness enablement](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-acl.html) in the *Amazon Bedrock User Guide*.

The knowledge base matches users by email address, with no alias resolution. The identity that the caller propagates to AWS Context must carry the same email address that the source uses. For how to set this up, see [End-user identity propagation](identity-propagation.md).