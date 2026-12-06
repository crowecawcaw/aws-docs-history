

 Amazon Redshift will no longer support the use of Python UDFs after June 30, 2026. We will start enforcing it in phases. For more information on the details of Python end of life and migration options, see the [ blog post ](https://aws.amazon.com/blogs/big-data/amazon-redshift-python-user-defined-functions-will-reach-end-of-support-after-june-30-2026/) that was published on June 30, 2025. 

# Identity management

Choose an identity-management option based on how your users authenticate and how you manage their database identities.
+ [Workforce identity with Trusted Identity Propagation for IAM](redshift-iam-access-control-tip.md) uses your existing SAML or OIDC identity provider through IAM roles while Amazon Redshift identifies each IdP user.
+ [Single sign-on with AWS IAM Identity Center](redshift-iam-access-control-idp-connect.md) connects Amazon Redshift directly to IAM Identity Center and manages access through an Amazon Redshift application.
+ [Native identity provider (IdP) federation for Amazon Redshift](redshift-iam-access-control-native-idp.md) registers an identity provider directly with Amazon Redshift and authenticates users with IdP tokens.
+ [Using IAM authentication to generate database user credentials](generating-user-credentials.md) uses IAM authentication to generate temporary credentials for an Amazon Redshift user.