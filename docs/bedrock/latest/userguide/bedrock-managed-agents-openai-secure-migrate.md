

# Secure and migrate

BMA reaches your account only through IAM roles that you create and control. A session involves three identities. The caller signs requests. The session role is the identity BMA assumes to call the model and your tools. Your execution environment runs as a third identity.

[Security and IAM](bedrock-managed-agents-openai-security.md) explains how BMA authorizes each request and how to limit what a session can change. It also covers what commands in your environment can reach and how to contain them, and how BMA protects your session data.

If you built applications on BMA's earlier bedrock-mantle endpoint, see [Migrate from the bedrock-mantle endpoint](bedrock-managed-agents-openai-migrate.md). It lists what changes, such as the endpoint, signing, IAM actions, and model IDs, and gives a checklist for moving.

To store your session content under your own AWS KMS key, see [Encrypt your data with a customer managed key](bedrock-managed-agents-openai-encryption.md). It walks through the key, the key role, the key policy, and setting the key, and lists what the key covers.

**Topics**
+ [Security and IAM](bedrock-managed-agents-openai-security.md)
+ [Migrate from the bedrock-mantle endpoint](bedrock-managed-agents-openai-migrate.md)
+ [Encrypt your data with a customer managed key](bedrock-managed-agents-openai-encryption.md)