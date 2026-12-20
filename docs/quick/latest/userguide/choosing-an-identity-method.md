

# Choosing an identity method in AWS Quick

With an *identity method*, you choose how people sign in to Quick and where you create their users and groups. You choose it when you sign up, and you can't change it after you create your account. Choose from the following methods, listed in the order that we recommend:
+ **AWS IAM Identity Center** – People sign in with the workforce identities in IAM Identity Center, and you manage users and groups there. We recommend IAM Identity Center for new accounts. For setup, see [Configuring IAM Identity Center for AWS Quick](configuring-iam-identity-center.md).
+ **IAM federation** – People sign in through your SAML 2.0 or OpenID Connect identity provider, and IAM roles authenticate them. For setup, see [Configuring IAM federation for AWS Quick](configuring-iam-federation.md).
+ **Quick-managed users and groups** – You create users and groups in Quick, and people sign in with a Quick user name and password. At sign-up, this method and IAM federation are one option. For instructions on inviting and managing these users, see [Managing access for AWS Quick and IAM users](managing-access-for-aws-quick-and-iam-users.md).
+ **Microsoft Active Directory** – People sign in with their directory credentials, and you manage users and groups in Active Directory. For setup, see [Connecting Microsoft Active Directory to AWS Quick](connecting-microsoft-active-directory.md).

**Note**  
In the following AWS Regions, AWS Quick accounts can only use [IAM Identity Center](configuring-iam-identity-center.md) for identity and access management:  
`af-south-1` Africa (Cape Town)
`ap-southeast-3` Asia Pacific (Jakarta)
`ap-southeast-5` Asia Pacific (Malaysia)
`eu-south-1` Europe (Milan)
`eu-south-2` Europe (Spain)
`eu-central-2` Europe (Zurich)
`il-central-1` Israel (Tel Aviv)
`me-central-1` Middle East (UAE)

## Using multi-factor authentication
<a name="multi-factor-authentication"></a>

You can use multi-factor authentication (MFA) with Quick through AWS Identity and Access Management (IAM). You can also use it through Active Directory Connector (AD Connector) or [AWS Directory Service](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html) for Microsoft Active Directory. That service is also known as AWS Managed Microsoft Active Directory. If you use an external identity provider (IdP), AWS doesn't need to have any information about MFA, because MFA is part of the authentication that the IdP handles.

For more information, see the following:
+ [Using multi-factor authentication (MFA) in AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) in the IAM User Guide
+ [Enable Multi-Factor Authentication for AWS Managed Microsoft AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/mfa_ad.html) in the AWS Directory Service Administration Guide
+ [Enable Multi-Factor Authentication for AD Connector](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ad_connector_mfa.html) in the AWS Directory Service Administration Guide

For MFA with the AWS CLI and the AWS Quick API, see the following:
+ [How do I use an MFA token to authenticate access to my AWS resources through the AWS CLI](https://aws.amazon.com/premiumsupport/knowledge-center/authenticate-mfa-cli/) in the [AWS Knowledge Center](https://aws.amazon.com/premiumsupport/knowledge-center/)
+ [Configuring MFA-protected API access](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_configure-api-require.html) in the IAM User Guide