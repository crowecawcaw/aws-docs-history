

# Concepts

These concepts explain how automated offers and storefront governance work.

## Automated offers
<a name="automated-offers"></a>

When a buyer orders on your storefront, an automated offer creates an AWS Marketplace private offer for that buyer. Each automated offer is a matching rule. It links storefront products to pairs of an offer template and a buyer group.

### How automated offers work
<a name="automated-offers-automated-offers-work"></a>

1. A buyer in a linked buyer group orders a linked product. The buyer gives their AWS account ID.

1. AWS Marketplace Storefront creates the private offer for that buyer's account from the offer template. No one has to do it by hand.

### Key concepts
<a name="automated-offers-key-concepts-2"></a>

The following table defines the key concepts in AWS Marketplace Storefront.


| Concept | Description | 
| --- | --- | 
| Offer template | Sets the product, pricing, end user license agreement (EULA), and expiry of the offers that are created. For more information about templates, see [Private offer templates](private-offer-templates.md). | 
| Buyer group | Decides which buyers get which template. For more information about buyer groups, see [Storefront groups and auto-approval](storefronts-governance.md#groups-and-auto-approval). | 
| Matching rule | Links products to template and group pairs. The rule itself has no discount, minimum spend, or expiry of its own. | 

For more information about creating an automated offer, see [Setting up automated offers](storefronts-governance.md#configuring-automated-offers).

## Governance and approval workflows
<a name="governance-and-approval-workflows"></a>

Governance controls who can buy on a storefront and which products they see. It also controls how their orders are approved. Each storefront has its own governance settings.

### Governance components
<a name="governance-and-approval-workflows-governance-components-2"></a>

The following table describes the parts of storefront governance.


| Component | Purpose | 
| --- | --- | 
| Users | The buyers who can sign in to the storefront, their group, and whether their orders need approval. For more information about storefront users, see [Managing storefront users](storefronts-governance.md#user-management). | 
| Groups | Collections of buyers that decide which products they see, whether they see prices, and where approval requests go. For more information about groups, see [Storefront groups and auto-approval](storefronts-governance.md#groups-and-auto-approval). | 
| Segments | Named lists of users, groups, products, or vendors that policies use. For more information about segments, see [Segments](storefronts-governance.md#segments). | 
| Policies | Rules that approve matching orders or hold them for approval. They're checked in order. For more information about policies, see [Approval policies](storefronts-governance.md#policies). | 
| Approvers and approval chains | The approvers and approval chains that a Require Approval policy routes to. For more information about approval chains, see [Setting up the approval workflow](approval-workflow.md). | 
| Approval history | The record of every approval request and its status. For more information about approval history, see [Setting up the approval workflow](approval-workflow.md). | 

### How orders are approved
<a name="governance-and-approval-workflows-orders-approved"></a>

1. A signed-in buyer submits an order.

1. AWS Marketplace Storefront checks the enabled policies from priority 1 down. The first policy whose segments match the order decides what happens.

1. An **Auto Approve** policy approves the order right away.

1. A **Require Approval** policy routes the order to an approval chain or to ServiceNow.

1. If no policy matches, the order follows the storefront's usual approval flow.