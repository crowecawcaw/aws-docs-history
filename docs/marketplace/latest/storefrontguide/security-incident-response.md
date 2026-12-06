

# Incident response in AWS Marketplace Storefront

If you think that someone misused your AWS Marketplace Storefront organization, act quickly. You can do these things yourself:
+ Remove the person from your organization. See [To remove a user](managing-team-members.md#managing-team-members-remove-user).
+ Revoke any API key that might be exposed. Revoking stops the key right away. See [To rotate, revoke, or delete a key](api-keys.md#api-keys-rotate-revoke-delete-key).
+ Take a storefront offline. See [To disable a storefront](storefronts-creating-deploying.md#deployment-disable).
+ Turn off or change single sign-on. See [To change, turn off, or delete the configuration](setting-up-sso.md#setting-up-sso-change-turn-off-delete-configuration).
+ Delete the stack that made the role in an AWS account. Without the role, AWS Marketplace Storefront can't use the account. See [Account statuses](connecting-your-account.md#connecting-your-account-account-statuses-mean).

For help, contact AWS Marketplace Storefront support. For more information, see [Getting support for AWS Marketplace Storefront](getting-support-storefront.md). To report a security issue, see [AWS Vulnerability Reporting](https://aws.amazon.com/security/vulnerability-reporting/).