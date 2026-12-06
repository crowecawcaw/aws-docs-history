

# Other sources through the custom connector

For a source that has no connector, send documents and their ACLs to the knowledge base through the custom connector. For the steps, see [Custom](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-ds-custom.html) in the *Amazon Bedrock User Guide*.

Documents from the custom connector carry only the ACLs that you send. The knowledge base can’t check them against the source at query time, so an ACL change applies only after you send the document again.