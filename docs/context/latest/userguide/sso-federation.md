

# Secure federated access to AWS Context

When your users sign in through a corporate identity provider (IdP), such as Okta or Microsoft Entra ID, they reach AWS Context through IAM federation. Each user federates into an IAM role through a SAML or OIDC identity provider that has TIP turned on. The role session then carries the user’s identity to AWS Context.

This section covers how to connect your IdP to AWS and the security controls to apply. For instructions on turning on TIP and connecting the federated sessions to AWS Context, see [SSO federation through corporate IdPs](identity-sso-federation.md).

**Topics**
+ [Okta](sso-okta.md)
+ [Microsoft Entra ID](sso-entra.md)
+ [Security controls for federated access](sso-security-controls.md)