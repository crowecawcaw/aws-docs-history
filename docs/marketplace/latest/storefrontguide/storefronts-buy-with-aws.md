

# Buy with AWS

With Buy with AWS, buyers start a purchase on your storefront and complete it through AWS Marketplace. Use these pages to set up the Buy with AWS procurement widget, its form fields, and its currency settings.

## Configuring Buy with AWS
<a name="configuring-bwa"></a>

Buy with AWS (BWA) is the procurement widget that buyers use to start purchases from your storefront through AWS Marketplace. After you set it up, buyers can subscribe to products, accept offers, and complete their purchase without leaving the storefront.

### Prerequisites
<a name="configuring-bwa-prerequisites"></a>
+ A deployed storefront with at least one product.
+ A connected AWS Marketplace seller account, to create private offers.

### To configure Buy with AWS
<a name="configuring-bwa-configure"></a>

1. Open the storefront and choose the **Checkout & Deployment** tab.

1. In the **Buy with AWS** section, turn on the Buy with AWS (BWA) toggle.

1. Configure the following settings:

1. Choose **Save**.

#### Field configuration
<a name="configuring-bwa-fields"></a>

The default fields on the procurement request form are:
+ **AWS Account ID**
+ **Company Name**
+ **Contact Full Name**
+ **Contact Email**

You can add custom fields specific to your workflow.

#### Currency settings
<a name="configuring-bwa-currency"></a>

Choose the currencies that offers created through BWA can use:

1. In the **Currency** section, select the supported currencies.

1. Set the default currency for new offers.

#### Role-based access
<a name="configuring-bwa-roles"></a>

Storefront roles control who can manage Buy with AWS requests. A Storefront Admin manages requests, edits storefront content, and views reports. A Content Editor edits storefront content. A Reporting Management member views storefront reports. Assign these roles in the **Edit User** dialog under the **Storefronts** scope.

### BWA workflow
<a name="configuring-bwa-workflow"></a>

When a buyer initiates a purchase through BWA:

1. Buyer chooses **Buy with AWS** on a product in the storefront.

1. Buyer fills in the configured fields (AWS Account ID, Company Name, Contact Full Name, Contact Email).

1. AWS Marketplace Storefront sends the request to your team.

1. Your team creates a private offer in AWS Marketplace for the buyer.

1. Buyer receives the offer and completes acceptance through AWS Marketplace.

### Related topics
<a name="configuring-bwa-related"></a>
+ [Currency configuration](#currency-settings)
+ [Field configuration](#field-configuration)
+ [Orders, requests, and vendors](storefronts-orders-vendors.md)

## Field configuration
<a name="field-configuration"></a>

You can configure which fields appear in the Buy with AWS (BWA) procurement form that buyers fill out when requesting a purchase from your storefront.

### Default fields
<a name="field-configuration-default"></a>

The following table lists the default fields on the Buy with AWS request form.


| Name | Type | Required | 
| --- | --- | --- | 
| AWS Account ID | Text | Yes (locked) | 
| Company Name | Text | No | 
| Contact Full Name | Text | No | 
| Contact Email | Email | No | 

### To configure fields
<a name="field-configuration-configure"></a>

1. Open the storefront and choose the **Checkout & Deployment** tab.

1. In the **Buy with AWS configuration** section, on the **Storefront** tab, go to **Fields to be shown on the form**.

1. For each field, set the **Name**, **Type**, and **Required** columns.

1. To add a custom field, choose **\+ Add Field**.

1. Choose **Save**.

### Additional controls
<a name="field-configuration-additional"></a>

On the **Storefront** and **Standalone** sub-tabs, set the **Buyer subscription options**: Free Trial, Private Offer, and Public Offer. Also enter the required **Seller ID**, and choose Homepage or Product page in the **Enable Buy with AWS on location** list.

### Field display order
<a name="field-configuration-order"></a>

Fields appear in the BWA form in the order listed in the configuration. To reorder fields, drag them to the desired position.

### Buyer experience
<a name="field-configuration-experience"></a>

When a buyer chooses **Buy with AWS** on a product:

1. A form appears with the configured fields.

1. Required fields are marked with an asterisk (\*).

1. The buyer fills in the form and submits.

1. The request appears in your BWA requests queue for processing.

### Notes
<a name="field-configuration-notes"></a>
+ Changes to field configuration apply to new BWA requests only.
+ AWS Marketplace Storefront stores custom fields with the request. You can see them in the request detail view.

### Related topics
<a name="field-configuration-related"></a>
+ [Configuring Buy with AWS](#configuring-bwa)

## Currency configuration
<a name="currency-settings"></a>

The **Currency** section on the **Checkout & Deployment** tab controls whether the checkout form asks buyers which currency they want for their private offer. As with the rest of the tab, your changes take effect when you choose **Save** at the top.

### Enable Currency switch
<a name="currency-settings-enable-currency-switch"></a>
+ When it's on, the buyer's checkout form asks for a currency. You can then set **Default Currency** and **Allowed Currencies**.
+ Turned off, no currency question appears in the checkout form, and the 2 lists are locked.

### Default Currency
<a name="currency-settings-default-currency"></a>

The currency pre-selected for the buyer when the checkout form opens. The buyer can change it to any allowed currency. The default must be one of the **Allowed Currencies**.

### Allowed Currencies
<a name="currency-settings-allowed-currencies"></a>

The currencies the buyer can choose from in the checkout form. While **Enable Currency** is on, you must allow at least one currency. The available currencies are USD, EUR, GBP, AUD, and JPY.

### Currency display for buyers
<a name="currency-settings-buyer-see"></a>

When **Enable Currency** is on, the checkout form asks the buyer which currency they want to receive the private offer in. The list shows exactly the currencies that you allowed, with your default preselected. The buyer's choice is submitted with their purchase request, so your sales team knows which currency to use when preparing the private offer. When the switch is off, buyers complete checkout without choosing a currency.

## Buy with AWS requests
<a name="bwa-requests"></a>

The **BWA Requests** tab of a storefront lists the Buy with AWS requests that buyers submitted on the storefront. Use it to follow up on each request, for example by creating a private offer for the buyer. To remove a request from the list, delete it. You're asked to confirm.