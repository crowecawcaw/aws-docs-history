

# ServiceNow

Connect ServiceNow through the ServiceNow connector of a managed knowledge base. For the steps, see [ServiceNow](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-ds-servicenow.html) in the *Amazon Bedrock User Guide*.

The ServiceNow connector crawls ACLs with OAuth 2.0 authentication. The knowledge base checks permissions against ServiceNow at query time only for scripted user criteria. Other permission changes apply after the next sync.