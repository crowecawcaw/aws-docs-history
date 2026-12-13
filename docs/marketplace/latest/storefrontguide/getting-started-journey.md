

# Setting up a storefront to sell

If you're a new Storefront Admin, start here. This page lists what to do, in order, from signing up to a storefront that buyers can visit. Steps 2 to 7 link to the pages with the details. If your organization uses a storefront to buy rather than to sell, follow [Setting up a storefront for your organization's buyers](getting-started-buyers.md) instead.

Before you start, make sure you have the following:
+ To connect a seller account, an AWS account that's registered as an AWS Marketplace seller. For paid products, the account also needs tax and banking details in AWS Partner Central. For more information about seller accounts, see [Connecting your AWS Marketplace accounts](connecting-your-account.md).
+ The 12-digit AWS account ID of each account you plan to connect, and console access to deploy the AWS CloudFormation stack.

Then follow these steps:

1. **Sign up and onboard** – Create your user account and complete onboarding. If you got an invitation email, see [Setting up your organization from an invitation](getting-started-invitation.md).

1. **Create an organization** – Your organization is your workspace. It holds your team, accounts, and storefronts. Invite people from the **Team** tab, and give each one an organization role. For more information about roles, see [Organization roles and permissions](managing-team-members.md).

1. **Connect a marketplace account** – Add a seller account in the **Add your marketplace account** wizard. The wizard connects your AWS account through a role that you deploy with AWS CloudFormation. If you're only trying AWS Marketplace Storefront, delete the stack when you're done (see [Cleaning up](#getting-started-journey-clean-up)). A seller account must already be registered as an AWS Marketplace seller. If your organization only buys, add a buyer account instead. For more information about accounts, see [Account setup](marketplace-account-setup.md) and [Account types and navigation](account-types-and-navigation.md).

1. **Create a storefront** – Create the storefront that buyers visit, and set up its design and header. For more information about creating a storefront, see [Creating and deploying storefronts](storefronts-creating-deploying.md).

1. **Select products** – On the storefront's **Selection** tab, choose which of your products appear to buyers, and organize them with tags and groups. For more information about choosing products, see [Selecting products for a storefront](storefronts-product-catalog.md#importing-products).

1. **Configure who can buy and how** – Under **Governance**, set up buyer users and groups. Use segments and policies to decide which orders are approved right away. Control buyer actions (cart, quotes, requests) with the role toggles on **Checkout & Deployment**. For more information about governance and permissions, see [Governance](storefronts-governance.md) and [Buyer permissions reference](buyer-permissions-reference.md).

1. **Deploy** – Add at least one notification receiver, choose the storefront's domain label, and turn on **Deploy your storefront**. The storefront is now live at its web address, ready to share with buyers. For more information about deployment, see [Checkout and deployment](storefronts-creating-deploying.md#deployment).

From there, you sell through private offers. Create them yourself on the **Offers** page, reuse offer templates, or let automated offers create them for buyers at checkout. For more information about private offers, see [Creating a private offer](marketplace-offers-agreements.md#creating-offers), [Private offer templates](private-offer-templates.md), and [Setting up automated offers](storefronts-governance.md#configuring-automated-offers).

## Cleaning up
<a name="getting-started-journey-clean-up"></a>

If you set up a storefront only to try AWS Marketplace Storefront, clean up when you're done. Then buyers can't reach the storefront, and AWS Marketplace Storefront can't use your AWS account. To clean up, complete the following steps:

1. Take the storefront offline. For more information about taking a storefront offline, see [To disable a storefront](storefronts-creating-deploying.md#deployment-disable).

1. If you connected an AWS account that you no longer need, delete the AWS CloudFormation stack that you deployed in it. Deleting the stack deletes the role that AWS Marketplace Storefront uses. For more information about the stack, see [Connecting your AWS Marketplace accounts](connecting-your-account.md).

1. Remove the team members that you invited only to try it out. For more information about removing a user, see [To remove a user](managing-team-members.md#managing-team-members-remove-user).

## Related topics
<a name="getting-started-journey-related"></a>
+ [Organization roles and permissions](managing-team-members.md)
+ [Selecting products for a storefront](storefronts-product-catalog.md#importing-products)
+ [Checkout and deployment](storefronts-creating-deploying.md#deployment)
+ [Creating a private offer](marketplace-offers-agreements.md#creating-offers)
+ [Connecting your AWS Marketplace accounts](connecting-your-account.md)