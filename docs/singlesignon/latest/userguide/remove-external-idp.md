

# Remove an external identity provider

If you connect multiple external IdPs, you can remove an IdP that you no longer need. Removing an IdP doesn't affect your other IdPs. You can't remove your only external IdP. To stop using external IdPs, change your identity source instead. For more information, see [Change your identity source](manage-your-identity-source-change.md).

## Before you begin
<a name="remove-idp-before-you-begin"></a>
+ Identify the users and groups that the IdP provisioned. On the **Users** and **Groups** pages, check the **Identity provider** column.
+ If those users still need access, move them to another IdP before you remove this one. For steps, see [Move a user to a different IdP](manage-users-groups-multiple-idps.md#move-user-different-idp).
+ Deprovision the remaining users and groups – In the IdP, unassign the users and groups from the IAM Identity Center application, and wait for the IdP to deprovision them. Confirm that they no longer appear on the **Users** and **Groups** pages. If you skip this step, the users and groups remain in IAM Identity Center after you remove the IdP.
+ Check the authentication scope of your other IdPs – If this IdP is the only one with its authentication scope set to Do not restrict, users that aren't connected to an IdP can't sign in after you remove it. To keep their access, provision them through one of your other IdPs before you remove this IdP. For more information, see [Configure authentication scope for an external identity provider](configure-idp-authentication-scope.md).
+ Let affected users know when they will lose access.

## What happens when you remove an IdP
<a name="remove-idp-what-happens"></a>
+ Users and groups – IAM Identity Center doesn't delete the users and groups that the IdP provisioned. These users and groups are no longer associated with an IdP. In the **Identity provider** column, they show **Unknown provider**. You can now edit or delete them in the IAM Identity Center console.

  When these users start sign-in from an application (service provider-initiated sign-in), IAM Identity Center redirects them to the first IdP that you added among those that have their authentication scope set to Do not restrict. A user can sign in only if an IdP set to Do not restrict authenticates a user with the same username. To prevent unintended access, delete these users or remove their assignments.
+ Automatic provisioning – IAM Identity Center deletes the IdP's SCIM endpoint and access tokens.
+ Sign-in – IAM Identity Center deletes the IdP's SAML configuration and certificates. Users can no longer sign in through the IdP.
+ Your instance – Your identity store ID, AWS access portal URL, and other IdPs don't change.

**Note**  
You can't undo removing an IdP. To connect the IdP again, add it as a new external IdP.  
If removing this IdP leaves only one external IdP connected, provisioning isolation turns off immediately. You can't undo this.

**To remove an external identity provider**

1. Open the [IAM Identity Center console](https://console.aws.amazon.com/singlesignon/).

1. Choose **Settings**.

1. On the **Settings** page, choose the **Identity source** tab, and then choose the IdP that you want to remove.

1. On the IdP's details page, choose **Delete provider**.

1. Review the information. In the confirmation dialog box, choose **Confirm**.

After you remove the IdP, delete the IAM Identity Center application in the IdP.