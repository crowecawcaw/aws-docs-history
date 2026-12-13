

# Configuring IAM federation for AWS Quick

**Note**  
IAM identity federation doesn't support syncing identity provider groups with AWS Quick.

With IAM federation, you manage users in your enterprise identity provider (IdP), and AWS Identity and Access Management (IAM) authenticates them when they sign in to Quick. Your IdP can use Security Assertion Markup Language 2.0 (SAML 2.0) or OpenID Connect (OIDC). Examples include Microsoft Active Directory Federation Services, Okta, and Ping One Federation Server. Users sign in with their existing credentials, and you control who has access from your IdP. AWS Quick supports IAM federation in both Standard and Enterprise editions.

For new accounts, we recommend IAM Identity Center instead. For the differences between the methods, see [Choosing an identity method in AWS Quick](choosing-an-identity-method.md).

Sign-in can start from your IdP portal or from Quick, and each flow has its own setup.

With IAM federation, you can also pass each signed-in user's identity to supported AWS services, so those services can apply that user's own permissions and record the user in AWS CloudTrail. For more information, see [Trusted identity propagation in AWS Quick](trusted-identity-propagation.md). For setup, see [Step 6 (recommended): Configure trusted identity propagation](setting-up-saml-identity-provider.md#external-identity-providers-tip).

**Topics**
+ [IdP-initiated sign-in for AWS Quick](idp-initiated-sign-in.md)
+ [Setting up a SAML identity provider for AWS Quick](setting-up-saml-identity-provider.md)
+ [Setting up Quick-initiated sign-in](setting-up-quick-initiated-sign-in.md)
+ [Configuring email syncing for federated users in AWS Quick](configuring-email-syncing-for-federated-users.md)
+ [Tutorial: Setting up IAM federation with Okta](tutorial-setting-up-iam-federation-with-okta.md)