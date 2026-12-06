

# Security best practices for AWS Marketplace Storefront

Use these practices to keep your organization safe. They're general tips, not a full security plan.

## Preventative security best practices
<a name="security-best-practices-preventative"></a>

These help stop unwanted access:
+ Require two-factor authentication for every member.
+ Sign members in with single sign-on (SSO) through your identity provider (IdP). Then you manage access in one place.
+ Give each member only the access that they need. Use account roles and storefront roles instead of the Admin organization role.
+ Give each API key only the resource types and access that its integration needs. Set the shortest expiry that works.
+ Store client secrets and webhook secrets in a secrets manager. Never put them in code or in shared files.
+ Set a notification secret for each webhook URL. Then check each delivery.
+ Limit what guests can see and do on each storefront. Require approval for the orders that need it.
+ Each role that you create for a marketplace account has a trust policy. Keep the `sts:ExternalId` condition in it.

## Detective security best practices
<a name="security-best-practices-detective"></a>

These help you find problems early:
+ Check the Team tab for members and roles that you no longer need.
+ Check your API keys. Revoke the keys that you no longer use.
+ Check your alerts and the Notification Center often.
+ Check the Approval History tab and the connector audit logs.
+ Check AWS CloudTrail in each connected AWS account for calls made with the role.