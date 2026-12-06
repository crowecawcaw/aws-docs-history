

# Microsoft Entra ID

To federate Microsoft Entra ID users into AWS, add the AWS application from the Microsoft Entra application gallery, and create a matching SAML identity provider in IAM. For instructions on configuring Microsoft Entra SSO, see [Microsoft Entra SSO integration with AWS Single-Account Access](https://learn.microsoft.com/en-us/entra/identity/saas-apps/amazon-web-service-tutorial) on the Microsoft Learn website.

When you configure the application, choose the claim that Microsoft Entra ID sends as the user’s Subject. If you use Amazon Bedrock Managed Knowledge Bases connections, send the user’s verified email address as the Subject, or map it to the `email` runtime claim, so that it matches the names in your document access control lists (ACLs). Then turn on TIP for the identity provider, as described in [SSO federation through corporate IdPs](identity-sso-federation.md).

For information about other IdPs, see [Integrating third-party SAML solution providers with AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_saml_3rd-party.html) in the * IAM User Guide*.