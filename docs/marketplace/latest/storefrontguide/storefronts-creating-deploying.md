

# Creating and deploying storefronts

In AWS Marketplace Storefront, you create, clone, deploy, and link storefronts to publish your catalog to buyers.

## Creating a storefront
<a name="creating-a-storefront"></a>

Create a storefront to publish a catalog of AWS Marketplace products for your buyers. Each storefront is a branded web page. Buyers use it to browse, compare, and buy products through AWS Marketplace.

### Prerequisites
<a name="creating-a-storefront-prerequisites"></a>
+ An active AWS Marketplace Storefront organization.
+ (Optional) A connected AWS Marketplace seller account. You don't need one to create a storefront. With one, you can add your own products to the storefront and create private offers for buyers.
+ Owner or Admin role in your organization.

### To create a storefront
<a name="creating-a-storefront-create"></a>

1. In the navigation pane, choose **Accounts & Storefronts**.

1. Choose **Create storefront**.

1. Enter a **Name** for the storefront.

1. (Optional) Turn on **Use GenAI to build storefront** to generate initial content automatically.

1. Choose **Create**.

   The new storefront starts as a draft. You can now set up its design, products, tags, and deployment settings.

### Next steps
<a name="creating-a-storefront-next-steps"></a>

After you create a storefront, you usually do the following:
+ [Configure the design and layout](storefronts-design-layout.md).
+ [Import products to your storefront catalog](storefronts-product-catalog.md#importing-products).
+ [Set up tags and filters for navigation](storefronts-product-catalog.md#managing-tags).
+ [Configure Buy with AWS for procurement](storefronts-buy-with-aws.md).
+ [Deploy the storefront](#deployment-deploy-storefront).

### Related topics
<a name="creating-a-storefront-related"></a>
+ [Cloning a storefront](#cloning-a-storefront)
+ [Layout types](storefronts-design-layout.md#layout-types)

## Cloning a storefront
<a name="cloning-a-storefront"></a>

Cloning creates a new storefront with the same setup as an existing one. You don't set everything up again. The clone dialog offers 2 outcomes. You can clone directly to a new storefront, or create a template to clone storefronts from later.

### To clone a storefront
<a name="cloning-a-storefront-clone-storefront"></a>

1. On the storefronts page, open the actions menu of the storefront you want to copy and choose **Clone**.

1. In the dialog, under **What would you like to do?**, choose one:
   + **Clone storefront** – Creates a new storefront right away.
   + **Create a storefront template** – Saves the configuration as a template in your organization's template library. Template names must be unique in your organization.

1. Enter the new **Storefront Name** (or **Template Name**) and confirm. The new storefront appears on the storefronts page shortly after.

### To clone a storefront from a template
<a name="cloning-a-storefront-clone-storefront-from-template"></a>

1. Go to your organization's **Settings**, then open the **Storefront Template** tab.

1. Choose the template that you want to clone from.

1. In the **Clone Storefront from Template** dialog, enter the new **Storefront Name** (prefilled with the template name followed by "-Clone") and choose **Clone**.

For information about creating, sharing, importing, and deleting templates, see [Storefront templates](storefront-templates.md).

### Copied settings
<a name="cloning-a-storefront-copied"></a>
+ Layout type and design configuration.
+ Color theme and branding.
+ Product selections.
+ Tag structure and filters.
+ Product linking (related product relations).
+ Vendor settings.
+ Checkout & Deployment settings: the checkout experience, buyer-side toggles, currency, and notification receivers.
+ From Governance, only the groups.

### Settings that aren't copied
<a name="cloning-a-storefront-not-copied"></a>
+ **Deployment status and web address** – The clone always starts undeployed, with its own new address. You deploy it yourself.
+ **Users** – Buyers and their accounts stay with the original storefront.
+ **Orders** – Order history isn't carried over.
+ **SSO configuration** – Set up single sign-on (SSO) again on the new storefront.
+ **Governance segments and policies** – Only groups are copied.

### Templates compared with direct clones
<a name="cloning-a-storefront-template-different-from-direct-clone"></a>

A template carries slightly less than a direct clone:
+ My Listings and custom listings are not copied into a template. A direct storefront clone copies both.

## Checkout and deployment
<a name="deployment"></a>

The **Checkout & Deployment** tab controls whether the storefront is live and its web address. It also controls who gets its transaction email messages and the buyer-side settings. Your changes on this tab take effect when you choose **Save** at the top of the tab. For the buyer-facing role toggles, see [Buyer permissions reference](buyer-permissions-reference.md). For the header controls, see [Storefront header and custom CTAs](storefronts-design-layout.md#storefront-header-ctas). For the currency settings, see [Currency configuration](storefronts-buy-with-aws.md#currency-settings).

### To deploy the storefront
<a name="deployment-deploy-storefront"></a>

The **Deploy your storefront** switch turns the storefront on or off for buyers:
+ When the toggle is on, the storefront is live at its web address.
+ When the toggle is off, no one can reach the storefront, even visitors who have the link. Opening its address shows that the storefront isn't available. Storefront previews also work only while the storefront is deployed.

Deployment and notification receivers (see [Notification receivers](#deployment-notification-receivers)) depend on each other:
+ **Deploying needs at least one receiver.** Deploying without one shows "Cannot deploy storefront without notification receivers. Please add at least one notification receiver before deploying."
+ **A deployed storefront keeps its last receiver.** You can't delete the last remaining receiver. If you try, you see "Cannot delete the last notification receiver from a deployed storefront. Please undeploy the storefront first." To remove it, turn off deployment first.

### The domain label
<a name="deployment-domain-label"></a>

The **Domain label** field sets the first part of the storefront's default web address. The label is always lowercase, and as you type, availability is checked: "Domain is available" or "Domain is not available" appears next to the field. If you leave the label empty, a label is generated for you when you save.

You can change the label only while the storefront isn't deployed. After the storefront is deployed, the field is locked. To change it, turn off deployment first.

Next to the domain settings, 3 buttons work with the storefront's address. **Open link** opens the storefront in a new tab. **Copy link** copies the address. **Share link** opens your device's share menu.

### Notification receivers
<a name="deployment-notification-receivers"></a>

Notification receivers are the people who get the storefront's transaction email messages, such as checkout notifications. Each receiver has an owner name and an email address, and each row has edit and delete buttons.

#### Custom email: sending from your own domain
<a name="deployment-custom-email-sending-from-own"></a>

When you add a receiver, you can mark it as a custom email. The storefront then sends its notification email messages from an address on your own company domain. It no longer uses the default sender. To set it up:

1. Enter the company name and the **From Email** address on the domain you want to send from.

1. AWS Marketplace Storefront sends a verification email to that address. Until the address is verified, the receiver shows "Pending verification - click Check Status to refresh". When you edit the receiver, it offers 2 buttons. **Check Status** reports "Owner verified successfully" or "Owner verification is in Progress". **Resend verification** sends the verification email again. After the address is verified, the status changes to "Email verified".

A verified custom sender address is also what the **Custom Email** option on the Governance Groups tab offers, so verify the address here first (see [Custom email sender for storefront groups](custom-email-sender.md)).

### Storefront states
<a name="deployment-states"></a>


| State | Description | 
| --- | --- | 
| Draft | Storefront is being configured. Not accessible to buyers. | 
| Deployed | Storefront is live and accessible at its URL. | 
| Disabled | Storefront was previously deployed but is now taken offline. | 

### Buy with AWS toggles
<a name="deployment-bwa-toggles"></a>

On the **Checkout & Deployment** tab, the **Buy with AWS** toggle enables Buy with AWS for the storefront. The **Buy with AWS banner** toggle controls whether the Buy with AWS banner is displayed. New storefronts start with Buy with AWS off and the Buy with AWS banner on.

For more information about Buy with AWS, see [Buy with AWS](storefronts-buy-with-aws.md).

### Buy on Amazon Business button
<a name="deployment-ab-buy-button"></a>

If an Amazon Business connector is bound to the storefront, the **Checkout & Deployment** tab shows 2 more controls. They are the **Buy on Amazon Business button** toggle and the **Buy on Amazon button label** field. The label can be up to 40 characters. If you leave it empty, the button uses *Buy on Amazon*. For more information about the Buy button, see [Adding Amazon Business products and the Buy button](connector-amazon-business-products.md).

When embedded checkout is turned on for the connector, the tab also shows the **Buy now button** toggle and the **Buy now button label** field. For more information about the Buy now button, see [Setting up Amazon Business checkout in the storefront](connector-amazon-business-checkout.md).

### To disable a storefront
<a name="deployment-disable"></a>

1. Open the storefront and choose the **Checkout & Deployment** tab.

1. Turn off the **Deploy your storefront** toggle, then choose **Save**.

1. The storefront is taken offline. Buyers who visit the URL see an unavailable message.

You can re-deploy a disabled storefront at any time without losing configuration.

### Updating a live storefront
<a name="deployment-updating"></a>

Changes made to a deployed storefront (design, products, tags) take effect immediately after saving. There is no separate re-deploy step. Buyers see updates as soon as you save them.

## Storefront linking
<a name="linking-and-embedding"></a>

The **Linking** tab creates relations between the products on a storefront. A listing relation connects 2 products that go well together, for example a product and its add-on, so that each one promotes the other to buyers.

**What buyers see:** when a buyer adds a product to their cart, any products linked to it appear in a **Suggested Products** card. The card is on the cart page, next to the cart summary. The buyer can choose a suggestion to open its details page and add it to the cart too.

### To link 2 products
<a name="linking-and-embedding-link-two-products"></a>

1. On the **Linking** tab, choose **Add new link**.

1. In the **Linking listings** dialog, select the 2 products that you want to relate. You can select only products that are already selected for this storefront.

1. Choose **Link**.

Links work in both directions: whichever of the 2 products the buyer adds to the cart, the other one is suggested. A product can be linked to several others.

### To remove a link
<a name="linking-and-embedding-remove-link"></a>

On the **Linking** tab, choose a product on the left to see its linked products under **Listings linked to main**. Then use the unlink action on the product you want to remove. Removing a link only stops the suggestion. It doesn't remove either product from the storefront.

Links are specific to each storefront, so linking products on one storefront doesn't affect your other storefronts.