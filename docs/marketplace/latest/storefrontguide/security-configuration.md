

# Configuration and vulnerability analysis in AWS Marketplace Storefront

AWS runs AWS Marketplace Storefront. You don't install, update, or patch it. You're responsible for the settings that you control. Check these settings often:
+ Team members and their roles. Remove people who no longer need access. See [Organization roles and permissions](managing-team-members.md).
+ Two-factor authentication. Keep it on for all members. See [Two-factor authentication](security-settings.md).
+ Single sign-on. Check who your identity provider lets in. See [Setting up SSO for your organization](setting-up-sso.md) and [Setting up SSO for a storefront](sso-storefront.md).
+ API keys. Revoke the keys that you don't use, and check when each one expires. See [Managing API keys](api-keys.md).
+ Webhook secrets. Change a secret if you think that someone else saw it. See [Verifying webhook signatures](webhook-signatures.md).
+ Connected AWS accounts. Check that you still need each one and its role. See [Connecting your AWS Marketplace accounts](connecting-your-account.md).