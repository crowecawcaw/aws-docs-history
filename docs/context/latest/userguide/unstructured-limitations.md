

# Known limitations
+ The Web Crawler connector doesn’t crawl ACLs.
+ Amazon S3 ACLs come from a file that you provide, and apply after the next sync.
+ Managed knowledge bases match users by email address, with no alias resolution. A user whose email address in the source differs from the email address that the caller propagates receives no ACL-protected content from that source.
+ Salesforce ACLs don’t cover Experience Cloud users.
+ ServiceNow permissions are checked against the source at query time only for scripted user criteria. Other permission changes apply after the next sync.
+ Content from the custom connector carries only the ACLs that you send. The knowledge base can’t check them against the source at query time.
+ For the current list of connectors and their ACL support, see [Access Control Lists awareness enablement](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-acl.html) in the *Amazon Bedrock User Guide*.