

# Identity and access management for AWS Marketplace Storefront

AWS Marketplace Storefront controls who can sign in to your organization and what each person can do there. It also controls which buyers can use each storefront. It also uses an AWS Identity and Access Management (IAM) role to work with your AWS accounts.

**Topics**
+ [Signing in to your organization](#security-iam-sign-in)
+ [Roles and permissions](#security-iam-roles)
+ [Storefront buyers](#security-iam-buyers)
+ [API keys](#security-iam-api-keys)
+ [Access to your AWS accounts](#security-iam-aws-accounts)
+ [Two-factor authentication](security-settings.md)
+ [Setting up SSO for your organization](setting-up-sso.md)
+ [Managing API keys](api-keys.md)

## Signing in to your organization
<a name="security-iam-sign-in"></a>

Team members sign in with an email address and a password. Two-factor authentication (2FA) adds a second step: a 6-digit code from an authenticator app. If your organization has 2FA, an Owner can require it for all members. For more information, see [Two-factor authentication](security-settings.md).

Members can also sign in with your company's identity provider (IdP). To set this up, use single sign-on (SSO) with Okta or Microsoft Entra ID. For more information, see [Setting up SSO for your organization](setting-up-sso.md).

## Roles and permissions
<a name="security-iam-roles"></a>

Every member has an organization role, such as Owner or Admin. You can also give account roles and storefront roles. Then each person gets only the access that they need. Only Owners see the Team tab, where you set roles. For more information, see [Organization roles and permissions](managing-team-members.md).

## Storefront buyers
<a name="security-iam-buyers"></a>

Buyers sign in to a storefront separately from your team. Storefront Admins decide whether guests can browse and which buyers can sign in. They also decide what each group of buyers can see and buy.

Buyers can also sign in through your IdP with Security Assertion Markup Language (SAML) 2.0 or OpenID Connect (OIDC). For more information, see [Setting up SSO for a storefront](sso-storefront.md), [Managing storefront users](storefronts-governance.md#user-management), and [Buyer permissions reference](buyer-permissions-reference.md).

## API keys
<a name="security-iam-api-keys"></a>

Integrations call the AWS Marketplace Storefront API with API keys. Each key has a Client ID, a client secret, access to the resource types that you choose, and an expiry date. Owners and Admins of your organization manage keys. They can rotate or revoke a key at any time. For more information, see [Managing API keys](api-keys.md).

## Access to your AWS accounts
<a name="security-iam-aws-accounts"></a>

When you connect a marketplace account, you deploy an AWS CloudFormation stack in that AWS account. The stack creates an IAM role that AWS Marketplace Storefront uses to work with AWS Marketplace for you.

The role trusts AWS Marketplace Storefront only when a call includes the External ID for your organization and that AWS account. For more information, see [Connecting your AWS Marketplace accounts](connecting-your-account.md) and [Cross-service confused deputy prevention](security-confused-deputy.md).