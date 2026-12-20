

# Access control list (ACL) support

Amazon Bedrock managed knowledge bases with ACL-enabled data source connectors support document-level access control. When a user queries the knowledge base, AWS Quick automatically passes the user's identity to Amazon Bedrock. Amazon Bedrock then filters retrieval results so that users only see documents they are authorized to access in the original data source.

No additional configuration is required in AWS Quick to enable ACL support. The access control rules are configured on the Amazon Bedrock managed knowledge base data source connectors. See [Connect a data source](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-connect-ds.html) in the *Amazon Bedrock User Guide*.

## Trusted identity propagation
<a name="byo-bedrock-kb-tip"></a>

AWS Quick uses trusted identity propagation (TIP) to propagate the signed-in user's identity on requests to Amazon Bedrock.

Amazon Bedrock uses either the propagated TIP identity or the email in the request's `userContext` (the default `API_INPUT_ONLY` mode), depending on the knowledge base's user context mode (the `userContextModeForRetrieval` setting). For Amazon Bedrock to use the TIP identity, set this mode to an identity-enhanced session mode in Amazon Bedrock. Because AWS Quick sends both the TIP identity and the `userContext` email on every request, switching an existing knowledge base between modes requires no change in AWS Quick. For more information about the user context mode, see [Identity settings for connected knowledge bases](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-byo-fmkb.html#kb-managed-byo-fmkb-identity) in the *Amazon Bedrock User Guide*.

For IAM Identity Center users, an administrator must enable the **Simplified experience for trusted identity propagation** setting so that AWS Quick can propagate the identity through TIP. For more information, see [Simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html) and [Enable the simplified experience](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-enabling.html) in the *IAM Identity Center User Guide*.