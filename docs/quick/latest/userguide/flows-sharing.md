

# Sharing a flow

Publishing a flow doesn't share it. Sharing controls who can find, install, and run a flow. You can share only a published flow, and only an owner can share it.

## Before you share
<a name="flows-before-you-share"></a>

People you share with run the flow with their own access, and they sign in to its connectors with their own accounts. If the flow uses a connector, skill, or agent that's missing from their account, the flow's Capabilities tab shows what needs action, and they can install it from there. For more information, see [Browsing and installing a flow](flows-browsing-installing.md).

## Share a flow
<a name="flows-share-steps"></a>

<a name="flows-share"></a>

**To share a flow**

1. Open the flow, and then choose **Share**.

1. Choose who to share with: specific users or groups, or your entire account.

1. Choose a role for each user or group, and then choose **Done**.

After a flow is published, you can also choose **Copy link** to copy a link to it.

## Roles
<a name="flows-sharing-roles"></a>

The following table describes the roles that you can give.


| Role | What it can do | 
| --- | --- | 
| Viewer | Find, install, and run the published version. An installed flow stays in sync with the owner's published version. Can't edit, publish, re-share, or delete the flow. | 
| Owner | Edit, publish, share, and delete the flow. | 

Administrators can also transfer ownership, and unlist flows. Administrators can also stop users from sharing with individuals or with the entire account. For more information, see [Administrator controls](flows-admin-controls.md).

## Approval requirements
<a name="flows-sharing-approval"></a>

Your administrator can require approval in two cases:
+ Approval is required before you share a flow.
+ Approval is required before you publish a new version of a flow that's already shared. In that case, choosing **Publish** sends a request for review instead of publishing.

The first time you publish a flow that has never been shared doesn't need approval.

When approval is needed, you can add notes for the approver, a priority, and the date you need it by. For more information, see [Managing approval workflows in AWS Quick](managing-approval-workflows.md).

### While a request to publish is pending
<a name="flows-approval-pending"></a>
+ The published version keeps running for everyone, including routines.
+ A flow can have only one pending request.
+ Your draft is locked until the request is approved, denied, or canceled.

### When the request is approved or denied
<a name="flows-approval-decision"></a>
+ Approved: the submitted version becomes the published version.
+ Denied: the flow shows the approver's feedback. Choose **Address feedback** to open a chat with the feedback, update the draft, and then publish again.

### Reviewing requests
<a name="flows-approval-reviewing"></a>

Approvers see requests that need their input in Mission Control. An approver can ask AWS Quick to compare the submitted version with the published version, or run the submitted version to test it.

**Important**  
When an approver tests a flow from a request to publish, the flow runs in the owner's context, so the approver doesn't get direct access to its data sources. Like every run, a test run performs each step for real, including actions such as sending email.

## Adding a flow to a plugin
<a name="flows-add-to-plugin"></a>

You can add a published flow to a plugin, together with the agents, skills, and connectors it works with. Users who install the plugin get the flow and everything it needs in one step, ready to run. For more information, see [Plugins](working-with-plugins.md).