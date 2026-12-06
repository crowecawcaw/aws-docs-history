

# Governance

With governance in AWS Marketplace Storefront, you control who can buy what, and which orders need approval. You use buyer groups, policies, and segments.

**Topics**
+ [Storefront groups and auto-approval](#groups-and-auto-approval)
+ [Approval policies](#policies)
+ [Setting up the approval workflow](approval-workflow.md)
+ [Segments](#segments)
+ [Setting up automated offers](#configuring-automated-offers)
+ [Managing storefront users](#user-management)
+ [Buyer permissions reference](buyer-permissions-reference.md)

## Storefront groups and auto-approval
<a name="groups-and-auto-approval"></a>

The **Groups** tab under **Governance** is where you manage the storefront's groups. A group is a set of products that a specific set of buyers sees. Buyers in a group see only that group's products on the storefront. You assign products to groups on the **Selection** tab. The table shows each group's **Name**, **Admin Email**, **Description**, **Status**, and **Pricing**, and labels the built-in groups with a chip.

### To add a group
<a name="groups-and-auto-approval-add-group"></a>

1. Choose **Add Group** and fill in the form:
   + **Name** – Required. "Public" and "Private" are reserved for the built-in groups.
   + **Admin Email** – Required. The group's administrator address, where order approval requests are sent for users in the group who have **Approval Required** turned on. For more information about this setting, see [Managing storefront users](#user-management).
   + **Description** – Required. What the group is for.
   + **Pricing** – **Show** or **Hide**: whether buyers in this group see product pricing on the storefront. New groups start with **Hide**, so turn it to **Show** if you want the group's buyers to see prices.
   + **Status** – **Active** or **Inactive**.

1. Choose **Add Group**.

If your organization can use custom group email messages, the form also offers a **Custom Email** option. With it, the group's email messages come from one of your verified custom addresses instead of the default sender. For more information about custom senders, see [Custom email sender for storefront groups](custom-email-sender.md). If you don't have one yet, the form says: "No verified custom emails available. Add a custom email under Checkout & Deployment → Notification receivers and verify it, then it will appear here."

### To edit or delete a group
<a name="groups-and-auto-approval-edit-delete-group"></a>

Each row's actions menu has **Edit** and **Delete**. Deleting asks you to type **delete** to confirm.

You can't delete these 2 kinds of groups:
+ **Built-in groups** – The delete action is unavailable for the **Default** (Public), **Private**, and **Auto-approval** groups, with a note such as "(Can not delete Default Group)". The names of the Public and Private groups also can't be changed.
+ **Groups used by an Automated Offer** – You can't delete the group. The delete action explains why: "This group cannot be deleted, it is used on Storefront Automated Offers." Remove the group from the automated offer first.

### Auto-Approval Settings
<a name="groups-and-auto-approval-auto-approval-settings"></a>

The **Auto-Approval Settings** panel controls what happens when someone requests access to the storefront:
+ **Enable Auto-Approval** – Turn on the switch to approve access requests from trusted email domains on their own. You then don't approve each request by hand.
+ **Trusted Email Domains** – Add the domains that you trust, such as `company.com`, up to 20. While auto-approval is on, you must add at least one, or you see "Please add at least one domain." To remove a domain, delete its chip.
+ Choose **Save Settings** to apply your changes.

When a buyer requests access with an email address from a trusted domain, AWS Marketplace Storefront approves the request and adds the buyer to the storefront's auto-approval group. The storefront's notification receivers get an email for each auto-approved request, with the subject "Auto-approved access to the storefront (name) - (contact name)". Requests from other domains wait for manual approval as usual. For more information about notification receivers, see [Notification receivers](storefronts-creating-deploying.md#deployment-notification-receivers).

## Approval policies
<a name="policies"></a>

A policy is a rule that runs when a signed-in buyer sends an order. Policies are checked in priority order. The first enabled policy whose segments match the order decides what happens. An **Auto Approve** policy approves the order right away, and a **Require Approval** policy sends it for approval. For more information about approvals, see [Setting up the approval workflow](approval-workflow.md). If no policy matches, the order follows the storefront's usual approval flow.

To work with policies, open the storefront's **Governance** page and choose the **Policies** tab. Each policy is a card showing its **Priority**, name, action, and an **Enabled** or **Disabled** chip, with view, edit, and delete icons and a drag handle. **Search** filters the cards, **Refresh** reloads them, and choosing a card opens a read-only details panel.

### To create a policy
<a name="policies-create-policy"></a>

1. Choose **Create**. The **Create Policy** dialog opens with the enable switch next to the title turned on. Turn it off to save the policy as disabled.

1. Enter a **Name** – Required.

1. Choose the **Action** – Required. **Auto Approve** approves matching orders right away. **Require Approval** sends matching orders for approval. When available, it adds **Route approval to**, where you choose **Approval chain** or **ServiceNow**. For more information about approvals, see [Setting up the approval workflow](approval-workflow.md).

1. Under **Which segments will this apply to?**, select at least one segment. If you don't, the message "At least one segment is required" appears.

1. (Optional) Use **Add a message (Optional)** to record a note for your reference.

1. Choose **Create**. The message "Policy created successfully" confirms it.

### To manage policies
<a name="policies-manage-policies"></a>
+ **Edit** – Choose the pencil icon, change the settings or the enable switch, then choose **Save**. The message "Policy updated successfully" confirms the change.
+ **Change priority** – Clear the search box, then drag a card by its handle to a new position. The order saves automatically. Priority 1 is checked first, so put your most specific policies at the top. Dragging is unavailable while a search filter is active.
+ **Delete** – Choose the trash icon and type **delete** to confirm. The message "Policy deleted successfully" confirms it. If you might need the policy again, turn it off with the enable switch instead of deleting it.

### When a buyer submits an order
<a name="policies-happens-buyer-submits-order"></a>

1. The enabled policies are checked from Priority 1 down. A policy matches when any one of its segment conditions matches the order.

1. For an **Auto Approve** policy, a product or vendor segment matches only when it covers every product in the order. So a cart that it only partly covers isn't approved on its own.

1. The first policy that matches decides. An order that's approved right away goes straight on. An order that needs approval goes to the policy's approval chain or to ServiceNow. The buyer gets the standard "Order Approved" email, and the group admin gets the "Order Automatically Approved" email.

1. If no policy matches, the order follows the storefront's usual approval flow.

Changes to a segment apply immediately to every policy that uses it.

## Segments
<a name="segments"></a>

A segment is a named list of users, groups, products, vendors, or catalogs. Approval policies use segments to decide which orders they apply to, so you build segments first and then reference them from policies.

To work with segments, open the storefront's **Governance** page and choose the **Segments** tab. The list shows each segment's **Name**, **Type**, and **Item Count**. **Search** filters the list, and **Refresh** reloads it. Choosing a row opens a read-only details panel. Each row's actions menu (⋮) has **Edit** and **Delete**.

### To create a segment
<a name="segments-create-segment"></a>

1. Choose **Create**. The **Create Segment** dialog opens.

1. Enter a **Name** – Required, and it must be unique on this storefront. Otherwise the message "A segment with this name already exists for the storefront." appears.

1. Choose a **Type** – Required: **User**, **Group**, **Product**, **Vendor**, or **Catalog**. You can't change the type after the segment is created.

1. Add **Items** – At least one is required. How you add them depends on the type:
   + **User** – Select the storefront's users by email.
   + **Group** – Select from the storefront's groups.
   + **Product** – Search and select products.
   + **Vendor** – Enter a vendor name and press Enter. Vendor items are free text rather than a picker, so enter each name as it appears on the product.
   + **Catalog** – Select one or more catalogs from the picker, for example **Amazon Web Services**, **My Listings**, or **Custom**. Only the catalogs available on this storefront are offered.

1. Choose **Create**. The message "Segment created successfully" confirms it.

### To edit or delete a segment
<a name="segments-edit-delete-segment"></a>
+ **Edit** – Change the name or items, then choose **Save**. The type can't be changed. The message "Segment updated successfully" confirms the change, and it applies immediately to every policy that uses the segment.
+ **Delete** – The **Delete Segment** dialog warns "Are you sure you want to delete segment "(name)"? This action cannot be undone." To confirm, type **delete**. The message "Segment deleted successfully" confirms it. You can't delete a segment that a policy uses. The message "Segment is referenced by existing policies and cannot be deleted." explains why. Remove it from the policy first.

### How a segment matches an order
<a name="segments-segment-match-order"></a>
+ A **User** segment matches when the buyer is in the list, and a **Group** segment matches when the buyer's group is in the list.
+ **Product** and **Vendor** segments are checked against the products in the order. For an auto-approval policy, every product in the order must be covered by the segment. Vendor names match case-insensitively against each product's vendor.
+ A **Catalog** segment is checked against the catalog that each product in the order comes from. A marketplace product counts under its marketplace's catalog, a product from your own listings counts under **My Listings**, and a bundle counts under **Custom**. For an auto-approval policy, every product in the order must fall under one of the listed catalogs.

## Setting up automated offers
<a name="configuring-automated-offers"></a>

An automated offer creates AWS Marketplace private offers for buyers on its own. You link one or more of the storefront's products to pairs of an offer template and a buyer group. For more information about offer templates, see [To use a template in an automated offer](private-offer-templates.md#private-offer-templates-use-template-automated-offer). A buyer in one of those groups orders those products and gives their AWS account ID. AWS Marketplace Storefront then creates the private offer from the template for that buyer's account, with no manual step. An automated offer is only a matching rule. The product, pricing, end user license agreement (EULA), and expiry all come from the offer template. The rule itself has no discount percentage, minimum spend, or expiry of its own.

To work with automated offers, open the storefront and choose **Automated Offers** in the menu.

### Before you begin
<a name="configuring-automated-offers-before-begin"></a>
+ **Products** – The products to automate must be on the storefront.
+ **Offer templates** – Create the private offer templates to use (**Offers**, then the **Offer Templates** tab). Only Single Product templates are offered. The template sets everything about the offers that are created.
+ **Buyer groups** – Set up the buyer groups (**Governance**, then **Groups**) that decide which buyers get which template.

### Automated Offers list
<a name="configuring-automated-offers-automated-offers-list"></a>

The list shows each rule's **Name**, **Status** (**Active** or **Inactive**), **Created Date**, and **Updated Date**, with an actions menu (⋮) holding **Edit** and **Delete**. **Search** filters the list, **Refresh** reloads it, **Export** downloads it, and **Add** opens the create dialog.

### To create an automated offer
<a name="configuring-automated-offers-create-automated-offer"></a>

1. Choose **Add**. The **Create Automated Offer** dialog opens with the activation switch next to the title turned on. Turn it off to save the rule as inactive. While the switch is off, the other fields can't be edited.

1. Enter a **Name** – Required.

1. Under **Select products**, choose one or more products. At least one is required. Both AWS Marketplace listings and the storefront's custom listings can be selected.

1. In the **Offer template** and **Buyer group** row, choose the private offer template and one or more buyer groups that receive it. To give different groups different templates, choose the add icon to insert another row. The remove icon deletes a row, and at least one row must remain. You can use each template in only one row. If you try again, you see "Each template can only be selected once." Each group can appear only once across all rows. If you try again, you see "Each group can only be selected once."

1. Choose **Create**. The message "Automated offer created successfully" confirms it.

### To edit, pause, or delete an automated offer
<a name="configuring-automated-offers-edit-pause-delete-automated-offer"></a>
+ **Edit** – In the row's actions menu (⋮), choose **Edit**. Change the fields, or turn off the activation switch to pause the rule. Then choose **Update**. The button becomes available after you change something. The message "Automated offer updated successfully" confirms the change.
+ **Delete** – In the actions menu, choose **Delete**. The dialog asks "Are you sure you want to delete this record?" To confirm, type **delete me**. The message "Automated offer deleted successfully" confirms it. Private offers that were already created from the rule stay on AWS Marketplace.

### When a buyer orders
<a name="configuring-automated-offers-happens-buyer-orders"></a>

1. The buyer adds the products to the cart and goes to checkout. Because the products carry an automated offer, the purchase request requires the buyer's 12-digit AWS account ID.

1. When the buyer submits, the order appears on the storefront's **Orders** tab. AWS Marketplace Storefront finds the matching rule from the buyer's group and the products in the order.

1. AWS Marketplace Storefront creates a private offer on AWS Marketplace for the buyer's AWS account from the offer template. The offer name includes the storefront order ID, and the offer carries the template's EULA documents.

1. The new offer appears on the **Offers** tab of the seller account that owns the template, where the buyer's acceptance shows up like any other private offer, and the template's **Last Used** date is updated.

## Managing storefront users
<a name="user-management"></a>

The **Governance** page controls who can buy on a storefront and how their orders are approved. To open it, open the storefront and choose **Governance** on the menu. It has up to 4 tabs, as described in the following table.


| Tab | What it manages | 
| --- | --- | 
| Users | The buyers who can sign in to the storefront: their details, group, status, and whether their orders need approval. For more information about storefront users, see [Managing storefront users](#user-management). | 
| Groups | Collections of buyers that decide which products they see, whether they see prices, where approval requests go, and how access requests are auto-approved. For more information about groups, see [Storefront groups and auto-approval](#groups-and-auto-approval). | 
| Segments | Named lists of users, groups, products, or vendors, used by policies. Appears when purchase approval controls are turned on. For more information about segments, see [Segments](#segments). | 
| Policies | Rules that automatically approve matching orders, checked in priority order. Appears when purchase approval controls are turned on. For more information about policies, see [Approval policies](#policies). | 

The pieces fit together like this. Users belong to groups, which shape what each buyer sees. Segments group users, groups, products, or vendors into reusable lists. Policies use those segments to decide which orders are approved automatically. An order that no policy approves follows the storefront's standard approval flow, driven by the buyer's **Approval Required** setting and their group's **Admin Email**.

### The Users tab
<a name="user-management-users-tab"></a>

The table shows each user's title, name, email, company, status (**Active** or **Inactive**), **Group**, and **Invite Status**: a new user shows **Pending** until they open their invitation link and set a password. Then it shows **Onboarded**.

#### To add a user
<a name="user-management-add-user"></a>

1. Choose **Add User**.

1. Fill in the form. All fields are required:
   + **Title**, **First Name**, **Last Name**, **Company** – The user's details.
   + **Email** – Must not already be used by another user on this storefront ("Email not available"), and it can't be changed later.
   + **Group** – The group the user belongs to, which controls which products they see. The storefront's default group is pre-selected. Choose another group to give the user that group's catalog instead.
   + **Status** – **Active** or **Inactive**.
   + **Approval Required** – Select this checkbox to hold the user's orders for approval. For more information about this setting, see [Approval Required setting](#user-management-approval-required).

1. Choose **Add User**. The user receives an invitation email.

#### Approval Required setting
<a name="user-management-approval-required"></a>

When **Approval Required** is selected, AWS Marketplace Storefront holds each order that the buyer sends. An approval request email with approve and decline links goes to the **Admin Email** of the user's group. An approved order goes on as usual. The order email goes to the storefront's notification receivers and the matching vendors, and the buyer learns that the order was approved. A declined order stops, and the buyer learns that it was declined. When the check box is clear, and no approval policy holds the order, checkout finishes right away.

The approval step depends on the group's **Admin Email**. When the group has no real address (the default no-reply address), or the group's address is the same as the buyer's own email, the order isn't held and completes directly.

#### To manage existing users
<a name="user-management-manage-existing-users"></a>

Each row's actions menu has:
+ **Edit** – Change the user's details, group, status, or **Approval Required** setting. You can't change the email.
+ **Delete** – Remove the user. To confirm, type **delete**. The message "User Deleted" confirms it.
+ **Send Reset Password Link** – Email messages the user a link to reset their password.
+ **Resend invitation** – Sends the invitation email again, for users still in **Pending** status.