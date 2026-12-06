

# Pass user identity through to Context

When a consumer such as AWS Quick or an Amazon Bedrock AgentCore agent calls AWS Context on behalf of a user, the user’s identity is carried through to the retrieval request. AWS Context then scopes the answer to that user’s permissions: the request inherits the user’s IAM and AWS Lake Formation permissions, so the user sees only the context they are authorized to see.

For how identity-scoped access is enforced across identity providers, and how to configure it, see [Governing access](governing-access.md).