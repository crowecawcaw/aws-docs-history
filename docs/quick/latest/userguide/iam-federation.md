

# IAM federation


|  | 
| --- |
|    Applies to: Enterprise Edition and Standard Edition  | 


|  | 
| --- |
|    Intended audience:  System administrators  | 

**Important**  
AWS Quick recommends that you integrate new AWS Quick subscriptions with IAM Identity Center for identity management. This IAM identity federation user guide is provided as a reference for existing account configurations. For more information on integrating your AWS Quick account with IAM Identity Center, see [Configure your AWS Quick account with IAM Identity Center](https://docs.aws.amazon.com/quicksight/latest/user/sec-identity-management-identity-center.html).

**Note**  
IAM identity federation doesn't support syncing identity provider groups with AWS Quick.

AWS Quick supports identity federation in both Standard and Enterprise editions. When you use federated users, you can manage users with your enterprise identity provider (IdP) and use AWS Identity and Access Management (IAM) to authenticate users when they sign in to Quick. You can use a third-party identity provider that supports Security Assertion Markup Language 2.0 (SAML 2.0) to provide an onboarding flow for your AWS Quick users. Such identity providers include Microsoft Active Directory Federation Services, Okta, and Ping One Federation Server. With identity federation, your users get one-click access to their AWS Quick applications using their existing identity credentials. You also have the security benefit of identity authentication by your identity provider. You can control which users have access to AWS Quick using your existing identity provider. 

With IAM federation, you can also pass each signed-in user's identity to supported AWS services, so those services can apply that user's own permissions and record the user in AWS CloudTrail. For more information, see [Trusted identity propagation in AWS Quick](trusted-identity-propagation.md). For setup, see [Step 6 (recommended): Configure trusted identity propagation](external-identity-providers-setting-up-saml.md#external-identity-providers-tip).

**Topics**
+ [Initiating sign-on from the identity provider (IdP)](federated-identities-idp-to-sp.md)
+ [Setting up IdP federation using IAM and AWS Quick](external-identity-providers-setting-up-saml.md)
+ [Initiating sign-on from Quick](federated-identities-sp-to-idp.md)
+ [Setting up service provider–initiated federation with Quick Enterprise edition](setup-quicksight-to-idp.md)
+ [Configuring email syncing for federated users in Quick](jit-email-syncing.md)
+ [Tutorial: AWS Quick and IAM identity federation](tutorial-okta-quicksight.md)