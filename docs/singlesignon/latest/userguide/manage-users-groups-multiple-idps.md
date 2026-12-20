

# Manage users and groups with multiple IdPs

When you connect multiple external identity providers (IdPs) to IAM Identity Center, a single IdP provisions each user and group. You can view which IdP provisioned a user or group, and you can move a user to a different IdP.

## View the identity provider for a user or group
<a name="view-user-group-source"></a>

You can view the identity provider for a user or group in the IAM Identity Center console or with the AWS CLI.

### Console
<a name="view-user-group-source-console"></a>

On the **Users** and **Groups** pages, the **Identity provider** column shows where each user or group was created or provisioned. Use it to find where to manage the user or group:
+ The name of an IdP – This IdP provisioned the user or group. Make changes in that IdP. You can't edit the user or group in the IAM Identity Center console.
+ **Identity Center directory** – The user or group was created in the IAM Identity Center console or with the Identity Store API. You can edit it in the IAM Identity Center console, or with an AWS SDK or the AWS CLI.
+ **Unknown provider** – IAM Identity Center can't match the user or group to a current IdP. This happens in either of the following cases:
  + The IdP that provisioned the user or group was removed.
  + The IdP still exists, but its automatic provisioning (SCIM) configuration isn't linked to it yet.

  You can edit the user or group in the IAM Identity Center console, or with an AWS SDK or the AWS CLI. Before you delete and reprovision a user, check each IdP's details page and make sure that its automatic provisioning configuration is linked to it.

### AWS CLI
<a name="view-user-group-source-cli"></a>

**To view the identity provider for a user**
+ Run the `describe-user` command, and then check the `ExternalIds` attribute in the response.

  ```
  aws identitystore describe-user \
      --identity-store-id d-1234567890 \
      --user-id 94482488-3041-7026-18f3-be45837cd0e4
  ```

  Example output

  ```
  {
      "UserName": "jane@example.com",
      "UserId": "94482488-3041-7026-18f3-be45837cd0e4",
      "ExternalIds": [
          {
              "Issuer": "arn:aws:identitystore::111122223333:identitystore/d-1234567890/provisioningtenant/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
              "Id": "00u1a2b3c4d5EXAMPLE"
          }
      ],
      "IdentityStoreId": "d-1234567890"
  }
  ```

Use the response to find the identity provider for the user:
+ `Issuer` contains a provisioning tenant ARN. An IdP provisioned the user. The last part of the ARN is the tenant ID. To find the IdP, open each IdP's details page in the IAM Identity Center console, and then find the SCIM endpoint that contains this tenant ID.
+ No SCIM endpoint contains the tenant ID. The IdP that provisioned the user was removed. The console shows this user as **Unknown provider**.
+ `ExternalIds` isn't in the response. The user was created in the IAM Identity Center console or with the Identity Store API. The console shows this user as **Identity Center directory**.

**To view the identity provider for a group**
+ Run the `describe-group` command with the `--group-id` parameter, and then check the `ExternalIds` attribute the same way.

For more information, see [describe-user](https://docs.aws.amazon.com/cli/latest/reference/identitystore/describe-user.html) and [describe-group](https://docs.aws.amazon.com/cli/latest/reference/identitystore/describe-group.html) in the *AWS CLI Command Reference*.

## Sign-in for users that aren't linked to an IdP
<a name="sign-in-users-not-linked"></a>

Users that show **Identity Center directory** or **Unknown provider** aren't linked to an IdP. How these users sign in depends on how sign-in starts:
+ Service provider-initiated sign-in – IAM Identity Center redirects these users to the first IdP that you added whose authentication scope is set to Do not restrict.
+ IdP-initiated sign-in – These users can sign in through any IdP whose authentication scope is set to Do not restrict.

**Note**  
If you set every IdP to Restrict, users that aren't linked to an IdP can't sign in. To link these users to an IdP, see [Move a user to a different IdP](#move-user-different-idp).

The IdP that provisioned a user isn't always the IdP that signs them in. An IdP whose authentication scope is set to Do not restrict can sign in users that another IdP provisioned. To see which IdP signed in a user, see [View which IdP signed in a user](#view-session-idp).

## View which IdP signed in a user
<a name="view-session-idp"></a>

To see which IdP signed in a user for each active session, on the **Users** page, choose the username, and then choose the **Active sessions** tab. The **Identity provider** column shows the IdP for each session. If a session comes from an IdP that you don't expect, you can end that session. For more information, see [View and end active sessions for your workforce users](end-active-sessions.md).

## Move a user to a different IdP
<a name="move-user-different-idp"></a>

IAM Identity Center doesn't move users between IdPs. An IdP can't provision a user while another IdP's user with the same username still exists. To move a user, remove the user from the current IdP, and then provision the user through the new IdP.

**Important**  
IAM Identity Center creates the moved user with a new user ID. The old user's assignments to AWS accounts and applications, and group memberships, don't carry over.

**To move a user to a different IdP**

1. In the current IdP, unassign the user from the IAM Identity Center application. The IdP deprovisions the user.

1. In the IAM Identity Center console, on the **Users** page, confirm that the user was deleted. Some IdPs deactivate the user instead of deleting it. If the user still appears, delete the user in the current IdP.

1. In the new IdP, assign the user to the IAM Identity Center application. The new IdP provisions the user.

1. In the new IdP, add the user to groups.

1. In the IAM Identity Center console, assign the user to AWS accounts and applications again.

**To link a user that isn't linked to an IdP**

1. In the IAM Identity Center console, on the **Users** page, delete the user.

1. In the IdP, assign the user to the IAM Identity Center application. The IdP provisions the user.

1. Add the user to groups and assign AWS accounts and applications, as in steps 4–5 of the previous procedure.