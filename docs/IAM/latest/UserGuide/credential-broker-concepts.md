

# AWS IAM Credential Broker concepts and terminology

**Note**  
This is prerelease documentation for a service in preview release. It is subject to change.

The following terms describe how Credential Broker is organized and how it obtains credentials for your workloads. To choose a grant type for your integration, see [Choosing a flow](credential-broker.md#credential-broker-grant-types).

Credential provider pool  
The top-level Credential Broker resource. A pool groups credential providers and holds shared settings, including the encryption configuration for cached tokens and an optional association with one IAM Identity Center instance. When you associate an Identity Center instance, the pool owns a corresponding Identity Center application.  
A pool has both an ID and an ARN. The ARN ends with the pool ID.

Credential provider  
A resource that belongs to a pool. A credential provider obtains credentials from one external identity provider or authorization server, or it holds one API key. Its type (OAuth or API key) and vendor are fixed when you create it. A provider inherits the pool's encryption configuration unless it overrides that configuration with its own customer managed key.

Application  
The application that end users sign in to. The application establishes the end-user identity inside AWS and invokes your workloads.

Workload  
Your workload is the AWS compute that calls Credential Broker. It authenticates with SigV4 under its IAM role. For grants that represent an end user, the workload's session also carries the end-user identity context. In a token exchange, the workload is the actor.

End user  
The person that a token is obtained for. Credential Broker derives a stable end-user identity from the caller's session. Every authorization code token and token exchange token is bound to this identity.

Inbound and outbound identity providers  
The inbound identity provider authenticated the end user into AWS. Credential Broker does not inspect it. The service trusts only the validated identity context that IAM or Identity Center attached to the session. The outbound identity provider, or authorization server, is the provider that Credential Broker obtains tokens from. You configure it on the credential provider. The inbound and outbound providers can differ.

Managed and external secrets  
A managed secret is stored in a Secrets Manager secret that the service owns, with a value that you supplied. An external secret is a secret that you own and that the service reads.

Inherited and overridden encryption  
A credential provider either uses the pool's encryption configuration or overrides it with its own customer managed key.

Session binding  
An extra step that is unique to the brokered authorization code grant. The identity that completes the consent must match the identity that started it. Session binding prevents a confused-deputy attack. For more information, see [Understand session binding](credential-broker-session-binding.md).