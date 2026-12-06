

# Okta

To federate Okta users into AWS, set up the AWS Account Federation application in Okta, and create a matching SAML identity provider in IAM. For instructions on configuring SAML 2.0 for Okta, see [How to configure SAML 2.0 for Amazon Web Services](https://saml-doc.okta.com/SAML_Docs/How-to-Configure-SAML-2.0-for-Amazon-Web-Service.html) on the Okta website.

When you configure the application, choose the value that Okta sends as the user’s Subject. If you use Amazon Bedrock Managed Knowledge Bases connections, send the user’s verified email address as the Subject, or map it to the `email` runtime claim, so that it matches the names in your document access control lists (ACLs). Then turn on TIP for the identity provider, as described in [SSO federation through corporate IdPs](identity-sso-federation.md).