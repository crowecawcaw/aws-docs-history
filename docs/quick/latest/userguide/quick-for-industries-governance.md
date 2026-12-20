

# Governing Quick for industries

Administrators can govern Quick for industries with the custom permissions they already use for agents, skills, connectors, flows, and plugins. When a user installs a template, Quick creates each part in the user's account, as the user and with the user's own permissions. After the install, each part is the user's own asset, which they own, edit, and share like one they built themselves. The custom permissions that apply to the user apply to those parts too.

Use the following controls to decide what your users can install and share.


**Controls for template parts**  

| To control | See | 
| --- | --- | 
| Who can use and create agents | [Admin controls for agents](share-manage-agents.md#admin-controls-agents) | 
| Who can use and share skills | [Administrator controls](working-with-skills.md#skill-admin-controls) | 
| Which connectors users can create, use, and share | [Connectors](managing-custom-permissions.md#custom-permissions-connectors) | 
| Who can use and share flows | [Administrator controls](flows-admin-controls.md) | 
| Who can use and share plugins | [Administrator controls](working-with-plugins.md#plugin-admin-controls) | 
| All AI capabilities, including ones Quick releases later | [Restricting capability categories with Deny by Default](restricting-capability-categories-with-deny-by-default.md) | 
| Which users, groups, or roles a profile applies to | [Creating a custom permissions profile in AWS Quick](creating-custom-permissions-profile.md) | 

Keep the following in mind when you set custom permissions for templates:
+ Quick for industries doesn't have a custom permission of its own. You can't allow or deny template installs as one decision, and you can't allow or deny the specific agents, skills, or connectors in a template. Custom permissions apply to each capability as a whole. For example, if you deny skills, the user can't install any template that includes skills.
+ Each built-in connector has its own permission. A template that uses three built-in connectors needs the permission for each of them.
+ A plugin holds agents, skills, and connectors. Each part needs its own permission in addition to the permission for plugins.
+ If a user is missing a permission that a template needs, the install can stop partway.

For how custom permissions work and how Quick resolves them across the account, role, group, and user levels, see [Managing custom permissions in AWS Quick](managing-custom-permissions.md).

## Permission errors
<a name="quick-for-industries-governance-errors"></a>

When a custom permission stops part of a template, the user sees a message that says your organization turned something off, or that an administrator is needed. The user can send the message to you so that you can check which permission to change. For other errors, see [Troubleshooting Quick for industries](quick-for-industries-troubleshooting.md).