

# Authentication options

ODBC 4.x supports the authentication types in the following topics. Set `AuthenticationType` in the DSN or connection string; its default is `IAM Credentials`. Set `AwsRegion` for every connection.

For static credentials, provide `UID` and `PWD`; use `SessionToken` for temporary credentials. To use the default credentials provider chain, explicitly set `AuthenticationType=Default Credentials`.

**Topics**
+ [Common authentication parameters](odbc-v4-driver-common-authentication-parameters.md)
+ [IAM credentials](odbc-v4-driver-iam-credentials.md)
+ [Default credentials](odbc-v4-driver-default-credentials.md)
+ [IAM profile](odbc-v4-driver-iam-profile.md)
+ [Instance profile](odbc-v4-driver-instance-profile.md)
+ [External credentials](odbc-v4-driver-external-credentials.md)
+ [AD FS](odbc-v4-driver-ad-fs.md)
+ [Azure AD](odbc-v4-driver-azure-ad.md)
+ [Browser Azure AD](odbc-v4-driver-browser-azure-ad.md)
+ [Browser SAML](odbc-v4-driver-browser-saml.md)
+ [Browser SSO OIDC](odbc-v4-driver-browser-sso-oidc.md)
+ [JWT](odbc-v4-driver-jwt.md)
+ [JWT Trusted identity propagation credentials provider](odbc-v4-driver-jwt-tip.md)
+ [Browser trusted identity propagation credentials](odbc-v4-driver-browser-oidc-tip.md)
+ [Okta](odbc-v4-driver-okta.md)
+ [Ping](odbc-v4-driver-ping.md)
+ [SageMaker IAM](odbc-v4-driver-sagemaker-iam.md)
+ [SageMaker Browser IDC](odbc-v4-driver-sagemaker-idc.md)