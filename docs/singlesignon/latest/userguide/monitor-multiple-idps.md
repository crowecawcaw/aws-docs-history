

# Monitor multiple external identity providers

When you connect more than one external identity provider (IdP) to IAM Identity Center, check each IdP regularly so that your users can keep signing in and being provisioned. You can use the IAM Identity Center console to check the health of each IdP, and AWS CloudTrail to see which IdP authenticated a sign-in or made a provisioning request.

## IdP health status
<a name="monitor-idp-health"></a>

On the **Identity source** tab, the **Identity providers** table shows a status icon next to the name of any IdP that needs attention. To see details, choose the icon. The icon appears in the following cases:
+ The SAML certificate or automatic provisioning credentials expire soon. Rotate them before they expire.
+ The IdP wasn't fully set up when you added it. Delete the IdP and add it again. Then provision the affected users through the IdP again.

## Logging with CloudTrail
<a name="logging-multiple-idps"></a>

AWS CloudTrail records which IdP authenticated each sign-in and which IdP made each provisioning request. To view these events, open **Event history** in the AWS CloudTrail console in the Region of your IAM Identity Center instance, and filter by **Event source** `signin.amazonaws.com`.
+ Find the IdP that authenticated a sign-in – In the `CredentialVerification` event, `IdentityProviderId` identifies the IdP. To match the ID to an IdP, open each IdP's details page in the IAM Identity Center console and compare it with the ID shown there.
+ See the full sign-in sequence – Find the `UserAuthentication` event that has the same `AuthWorkflowID`.
+ Find the IdP that made a provisioning request – SCIM events show which IdP's provisioning configuration made each request.

For more information, see [Understanding IAM Identity Center sign-in events](understanding-sign-in-events.md) and [Logging IAM Identity Center API calls with AWS CloudTrail](logging-using-cloudtrail.md).