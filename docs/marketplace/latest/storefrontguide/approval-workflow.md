

# Setting up the approval workflow

The approval workflow sends a storefront order for approval before it goes ahead. A **Require Approval** policy routes each matching order to an approval chain of email approvers. It can also route the order to your ServiceNow instance. You follow every request on the **Approval History** tab.

When the approval workflow is available for your organization, the storefront's **Governance** page shows the **Approvers & Routing** and **Approval History** tabs. Policies also offer the **Require Approval** action.

## How the approval workflow works
<a name="approval-workflow-approval-workflow-works"></a>

1. A signed-in buyer submits an order.

1. The enabled policies are checked in priority order. The first policy whose segments match the order decides what happens.

1. If the policy's action is **Require Approval**, the order goes to the policy's routing target:
   + **Approval chain**: the approvers on level 1 of the chain get an email. The email has an approval link. Any one approver on a level advances the request to the next level. Level 1 is the entry level, and the highest level approves last.
   + **ServiceNow**: AWS Marketplace Storefront sends the order to ServiceNow for approval. The storefront sends no approval email messages. The request appears on the **Approval History** tab as **Delegated to ServiceNow**.

1. If an approver rejects the request, its status changes to **Rejected**.

## Before you begin
<a name="approval-workflow-before-begin"></a>
+ Create the segments that your policies use. For more information about segments, see [Segments](storefronts-governance.md#segments).
+ To route approvals to ServiceNow, connect the ServiceNow connector first. For more information about the ServiceNow connector, see [ServiceNow connector](connector-servicenow.md).

## To add an email approver
<a name="approval-workflow-add-email-approver"></a>

1. Open the storefront, choose **Governance**, and then choose the **Approvers & Routing** tab.

1. On the **Email Approvers** sub-tab, choose **Create**.

1. Enter the **Approver Name**, up to 150 characters, and the **Email**.

1. Choose **Create**.

To change an approver, choose the approver, and then choose **Edit**. If you change the email address, any pending request for this approver is sent again to the new address.

## To create an approval chain
<a name="approval-workflow-create-approval-chain"></a>

1. On the **Approvers & Routing** tab, choose the **Approval Chains** sub-tab. Then choose **Create**.

1. Enter a **Name**, up to 100 characters. You can also enter a **Description (Optional)**, up to 500 characters.

1. For each level, optionally enter a level name, and then choose its approvers. A level can have up to 10 approvers, and any one of them advances the level.

1. To add another level, choose **Add level**. A chain can have up to 6 levels.

1. Choose **Create**. The message "Approval chain created successfully" confirms it.

A chain needs at least one email approver. If you have none yet, add one on the **Email Approvers** sub-tab first.

## To archive or delete an approval chain
<a name="approval-workflow-archive-delete-approval-chain"></a>

1. On the **Approval Chains** sub-tab, choose the chain to open its details.

1. Choose **Archive** or **Delete**.

Archiving removes the chain from the list of chains that a policy can select. Approval requests that are already running on the chain still finish. To use an archived chain again, choose **Unarchive**. You can archive a chain that a policy or an approval request uses, but you can't delete it.

## To require approval in a policy
<a name="approval-workflow-require-approval-policy"></a>

1. On the **Policies** tab, create or edit a policy. For more information about policies, see [Approval policies](storefronts-governance.md#policies).

1. For **Action**, choose **Require Approval**.

1. For **Route approval to**, choose **Approval chain** or **ServiceNow**. For more information about ServiceNow, see [ServiceNow connector](connector-servicenow.md).

1. If you chose **Approval chain**, choose the chain under **Approval chain**. Only active chains are listed.

1. Under **Which segments will this apply to?**, select at least one segment.

1. Choose **Create**, or **Save** if you are editing the policy.

**ServiceNow** is listed only when your organization has a connected ServiceNow connector. If there is no routing target, the dialog asks you to set up an approval chain on the **Approvers & Routing** tab first.

## To track approval requests
<a name="approval-workflow-track-approval-requests"></a>

Choose the **Approval History** tab. Each request shows one of the following statuses.


| Status | What it means | 
| --- | --- | 
| Auto Approved | An Auto Approve policy approved the order. | 
| Pending Approval | The request is waiting on the approvers of its current level. | 
| Approved | The last level of the chain approved the request. | 
| Rejected | An approver rejected the request. | 
| Delegated to ServiceNow | The request was sent to ServiceNow and is tracked there. | 

Choose a request to see its details, including the **Order ID**, **Buyer**, **Policy triggered**, **Routing**, **Approval Chain**, **Current Level**, and **Status**. The timeline shows each level as **Approved**, **Rejected**, **Pending**, or **Not yet reached**. If the approval link for the current level has expired, you can issue new links. Then email that level's approvers again.

## Related topics
<a name="approval-workflow-related"></a>
+ [Segments](storefronts-governance.md#segments)
+ [ServiceNow connector](connector-servicenow.md)
+ [Approval policies](storefronts-governance.md#policies)
+ [Governance](storefronts-governance.md)