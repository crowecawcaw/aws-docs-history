

# Setting up a storefront for your organization's buyers

Use this path when your organization buys software on AWS Marketplace and you want your teams to buy from a curated, governed catalog. The path is the same for a small or medium-sized business and for a large enterprise. Start with the steps you need. Add single sign-on, approval chains, and connectors as your needs grow. You don't need an AWS Marketplace seller account.

## Capabilities for buying organizations
<a name="getting-started-buyers-can-do"></a>

With a storefront, you can do the following:
+ **Curate an approved catalog** – Import products from the AWS Marketplace public catalog. Show each group of users only the products that it can buy. See [Selecting products for a storefront](storefronts-product-catalog.md#importing-products) and [Storefront groups and auto-approval](storefronts-governance.md#groups-and-auto-approval).
+ **Add Amazon Business products** – Connect your Amazon Business account to show its hardware and supplies next to AWS Marketplace products. Buyers finish those purchases with Amazon Business. See [Amazon Business connector](connector-amazon-business.md).
+ **Control who buys what** – Approve some orders right away and hold others for approval. Send approvals to an approval chain or to ServiceNow. See [Governance and approval workflows](concepts-storefront.md#governance-and-approval-workflows).
+ **Sign users in with your identity provider** – Use Security Assertion Markup Language 2.0 (SAML 2.0) or OpenID Connect (OIDC) single sign-on for the storefront. See [Setting up SSO for a storefront](sso-storefront.md).
+ **Review and accept private offers** – In a buyer account, see the private offers sent to your AWS account, accept them, and add purchase order numbers. See [Buyer accounts](buyer-accounts.md).

## Before you start
<a name="getting-started-buyers-before-start"></a>

Before you start, make sure that you have the following:
+ An AWS account that your organization uses to buy on AWS Marketplace.
+ To connect a buyer account, permission to create AWS Identity and Access Management (IAM) roles in that AWS account. You need it to deploy the AWS CloudFormation stack.
+ To add single sign-on, administrator access to your identity provider.
+ To add Amazon Business products, an Amazon Business account with access to its APIs. See [Prerequisites](connector-amazon-business.md#connector-amazon-business-prerequisites).

## To set up a storefront for your buyers
<a name="getting-started-buyers-steps"></a>

1. **Create an organization** – Sign up, create the organization, and invite your procurement and IT team from the **Team** tab. See [Organization roles and permissions](managing-team-members.md).

1. **(Optional) Connect a Buyer account** – Add your organization's AWS account with the **Account Type** set to **Buyer**. Its **Home** page summarizes offers, agreements, and renewals, and its **Offers** page lists the private offers sent to that AWS account. See [To connect a buyer account](connecting-your-account.md#connecting-your-account-connect-buyer-account) and [The buyer account Home page](buyer-accounts.md#buyer-account-home).

1. **Create a storefront** – Create the storefront that your users visit, and set up its design and header. See [Creating a storefront](storefronts-creating-deploying.md#creating-a-storefront).

1. **Select products** – On the storefront's **Selection** tab, choose the AWS Marketplace products that your teams can buy, and add them to groups. To add Amazon Business products, set up the Amazon Business connector. See [Selecting products for a storefront](storefronts-product-catalog.md#importing-products) and [Amazon Business connector](connector-amazon-business.md).

When the catalog is ready, decide who can buy and how, and then deploy the storefront:

1. **Add users and sign-in** – Under **Governance**, add users and put them in groups, or set up single sign-on so users sign in with your identity provider. See [Managing storefront users](storefronts-governance.md#user-management) and [Setting up SSO for a storefront](sso-storefront.md).

1. **Decide which orders need approval** – Create policies that approve some orders and hold others for approval. Then set up approvers and approval chains. To approve in ServiceNow, set up the ServiceNow connector. See [Approval policies](storefronts-governance.md#policies), [Setting up the approval workflow](approval-workflow.md), and [ServiceNow connector](connector-servicenow.md).

1. **Choose how users buy** – On **Checkout & Deployment**, turn on the cart, **Request Quote**, or **Buy with AWS** for each role. See [Buyer permissions reference](buyer-permissions-reference.md).

1. **Deploy** – Add at least one notification receiver, such as your procurement team's address. Choose the domain label, and turn on **Deploy your storefront**. Share the storefront's web address with your teams. See [Checkout and deployment](storefronts-creating-deploying.md#deployment).

## When your users buy
<a name="getting-started-buyers-purchases"></a>

A user finds a product and sends an order or a request. If a policy or the user's group needs approval, the order waits for the approver. The user gets an email with the result. The order then goes to your notification receivers. For more information about notification receivers, see [Notification receivers](storefronts-creating-deploying.md#deployment-notification-receivers). Your procurement team completes the purchase on AWS Marketplace or asks the seller for a private offer. When the seller sends a private offer to your AWS account, you review and accept it from your buyer account. See [To accept a private offer](buyer-accounts.md#account-types-and-navigation-accept-private-offer).

Amazon Business products follow a different path. With embedded checkout, users order them in the storefront with **Review order** and **Place order**. Without it, the **Buy** button sends the user to the same product on Amazon Business. Either way, Amazon Business invoices the purchase. See [Setting up Amazon Business checkout in the storefront](connector-amazon-business-checkout.md).

## Cleaning up
<a name="getting-started-buyers-clean-up"></a>

If you set up a storefront only to try AWS Marketplace Storefront, clean up when you're done. Then buyers can't reach the storefront, and AWS Marketplace Storefront can't use your AWS account. To clean up, complete the following steps:

1. Take the storefront offline. See [To disable a storefront](storefronts-creating-deploying.md#deployment-disable).

1. If you connected an AWS account that you no longer need, delete the AWS CloudFormation stack that you deployed in it. Deleting the stack deletes the role that AWS Marketplace Storefront uses. See [Connecting your AWS Marketplace accounts](connecting-your-account.md).

1. Remove the team members that you invited only to try it out. See [To remove a user](managing-team-members.md#managing-team-members-remove-user).

## Related topics
<a name="getting-started-buyers-related"></a>
+ [Governance and approval workflows](concepts-storefront.md#governance-and-approval-workflows)
+ [Buyer accounts](buyer-accounts.md)
+ [Amazon Business connector](connector-amazon-business.md)
+ [ServiceNow connector](connector-servicenow.md)
+ [The buyer experience](buyer-experience.md)