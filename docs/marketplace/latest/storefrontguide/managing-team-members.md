

# Organization roles and permissions

Access has 3 levels. Every member has an organization role. A member can also have roles for each account and storefront. Organization Owners manage all of these roles from the **Team** tab in the organization's settings. Only Owners see the **Team** tab. Members with other roles ask an Owner for changes.

## Organization roles
<a name="managing-team-members-organization-roles"></a>

The following table describes the organization roles.


| Role | What it means | 
| --- | --- | 
| Owner | Full control of the organization, including the Team, SSO Configuration, and Advanced tabs. Owners add, edit, and remove members, resend invitations, and assign any role. Every organization keeps at least one Owner. | 
| Admin | Manages organization settings and automatically has admin rights on every account and storefront in the organization. Admins don't see the Team tab. | 
| Viewer | A member without organization-wide admin rights. Give a Viewer access to specific accounts or storefronts with the following per-scope roles. | 

## Account and storefront roles
<a name="managing-team-members-account-storefront-roles"></a>

In organizations where per-scope roles are turned on, a member can hold roles on each account and storefront. You set these roles in the **Edit User** dialog:
+ **Account roles** – **Account Admin**, **Listing Management**, **Offer Management**, and **Reporting Management**. Selecting **Account Admin** automatically selects and locks the other three.
+ **Storefront roles** – **Storefront Admin**, **Content Editor**, and **Reporting Management**. Selecting **Storefront Admin** automatically selects and locks the other two.

Members whose organization role is Owner or Admin already have admin rights everywhere. Their cards show **Account Admin** or **Storefront Admin** selected and locked. To remove that access, change their organization role instead.

## To add a user
<a name="managing-team-members-add-user"></a>

1. On the **Team** tab, choose **Add User**.

1. In the **Add User** dialog, enter the person's **First Name**, **Last Name**, and **Email** – All required. The email must be valid and not already used by a member of this organization. Otherwise the message "Email is already in use" appears.

1. Choose the **Organization User Role**: **Owner**, **Admin**, or **Viewer** – Required, with no default.

1. Choose **Add User**. The message "User Created" confirms it, and the person appears in the Team table with the role you chose.

A new user gets an invitation email with an **Accept the invitation** button. The button opens a page where they set their password. If the organization requires two-factor authentication, they set that up next. If the person already signs in through another organization, they're added right away and keep their password.

## To change a user's organization role
<a name="managing-team-members-change-user-s-organization-role"></a>

1. On the person's row in the Team table, open the actions menu (⋮) and choose **Edit**.

1. In the **Edit User** dialog, the name and email are shown for reference and can't be changed here. Choose a new **Organization User Role**.

1. Choose **Save**. The message "User updated successfully" confirms the change.

You can't change your own role: on your own row the role field and **Save** are unavailable, and the dialog explains, "You cannot modify your own roles. Contact an administrator for role changes."

## To give account or storefront roles
<a name="managing-team-members-give-account-storefront-roles"></a>

In organizations with per-scope roles, the **Edit User** dialog has 3 tabs: **Org role**, **Accounts**, and **Storefronts**.

1. Open **Edit** on the person's row and choose the **Accounts** or **Storefronts** tab. Each account or storefront appears as its own card.

1. On a card, select the roles to grant. Selecting **Account Admin** or **Storefront Admin** selects and locks the implied roles.

1. Choose **Save** on that card. The message "Roles updated" confirms it. Each card saves separately, so save every card you change. You can't save an empty card. The message "Select at least one role before saving, or use Revoke all." explains the options.

1. To remove all of the person's roles on one account or storefront, choose **Revoke all** on that card. The message "Roles revoked" confirms it. This doesn't remove the person from the organization.

The **Save** button at the bottom of the dialog applies only to the **Org role** tab. If the organization has no accounts or storefronts yet, the tab shows "No accounts available." or "No storefronts available."

## To remove a user
<a name="managing-team-members-remove-user"></a>

1. On the person's row, open the actions menu (⋮) and choose **Delete**.

1. The confirmation dialog warns: "Are you sure you want to delete (name) user? The user will lose access and saved data linked to this user." Type **delete** to enable the **Delete** button, then choose **Delete**.

1. One of 2 messages confirms the result:
   + "User fully removed from the system." – The person belonged only to this organization, so their user account was deleted as well.
   + "User is still linked to other organizations: (names). Remove all org associations to delete completely." – The person was removed from this organization but keeps their user account and their access to the listed organizations.

You can't remove the last remaining Owner. The message "Cannot remove the last owner of the organization." explains why. Make someone else an Owner first. You can invite the same email address again later. They receive a new invitation.

## To resend an invitation
<a name="managing-team-members-resend-invitation"></a>

On the person's row, open the actions menu (⋮) and choose **Resend invitation**. The email goes out right away, with no confirmation step. The message "Invitation email sent successfully" confirms it. **Resend invitation** appears on every row, even for members who already joined. For them the invitation opens the sign-in page and nothing about their account changes. You can resend up to 5 invitations each minute across the organization.