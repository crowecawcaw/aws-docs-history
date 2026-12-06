

# Creating marketplace products

In AWS Marketplace Storefront, you create the products that your buyers see on the **Products** page. To start, choose **Products** on the left menu. Choose **Add**, and then select a product type. This page describes the software as a service (SaaS) form, with SaaS Subscription as the example. SaaS Contract uses the same form with different pricing.

A SaaS Subscription product is pay-as-you-go. Buyers subscribe at no charge and then pay monthly for the usage that your software reports to AWS. There is no fixed term. A SaaS Contract product instead charges buyers up front for a fixed term (monthly, 1, 2, or 3 years). It can also add pay-as-you-go usage fees.

The form has these collapsible sections: **General**, **Pricing**, **Onboarding Page**, and **Notifications**. The following sections describe their fields.

## To start from a template
<a name="creating-a-saas-listing-start-from-template"></a>

The **Search Template** box at the top of the form loads a template you saved earlier and fills in the whole form. To save the current form as a template, choose **Save template** (the form must be valid first) and enter a name. With a template selected the button becomes **Update template**. The message **Template saved successfully** confirms the save.

## General section
<a name="creating-a-saas-listing-general-section"></a>
+ **SKU** – Optional. Your own product ID for internal reference.
+ **Vendor** – Optional. A vendor name for internal reference.
+ **Website** – Optional. The vendor's website.
+ **Title** – Required. The product name buyers see.
+ **Product Description** – Required. The full description.
+ **Short Product Description** – Required. A summary shown in search results.
+ **Product Logo URL** – Required. A link to your publicly reachable logo image. The URL must start with `http://`, `https://`, or `ftp://` and contain `aws`, as an Amazon S3 URL does. Otherwise, you see "URL is not a valid S3 URL". If the image can't be loaded, you see "The URL is not a valid image or is inaccessible".
+ **Product Video Link** – Optional. Shown as "See product video" on the product page.
+ **EULA** – Required. Choose **Use Standard Contract for AWS Marketplace** or **Use your own EULA** for the end user license agreement (EULA). Your own EULA adds a required **EULA URL** field. You can use PDF and TXT files.
+ **Highlight 1** – Required. **Highlight 2** and **Highlight 3** are optional. Write short sentences about key features.
+ **Product Category 1** – Required. **Product Category 2** and **Product Category 3** are optional. These are AWS Marketplace categories. The grayed-out entries are group headings, and you can't select them.
+ **Search Keywords** – Required. Up to 5 keywords separated by commas, using letters, numbers, spaces, and apostrophes.
+ **Resource Name 1-3** and **Resource URL 1-3** – Optional links to product sheets or white papers. A name and its URL go together.
+ **Support Offered** – Select **Yes** or **No**. **Yes** adds a required **Support Description** field.
+ **Refund Policy** – Required, even if the policy is "no refunds".
+ **SaaS registration page option** – Required. Where buyers land after they subscribe. With **AWS Marketplace Storefront Hosted**, AWS Marketplace Storefront makes the registration page for you and fills in the **SaaS URL**, which you can't edit. With **Self Hosted**, you enter your own registration URL in **SaaS URL**.

## Pricing section
<a name="creating-a-saas-listing-pricing-section"></a>

Choose the pricing **Category** (the unit of measure) and define at least one pricing dimension with a **Display Name**, **API identifier**, and **Description**. On a new SaaS Subscription product the rate is fixed at the USD $0.00000001 test price. For the full rules, see [Product pricing and dimensions](product-pricing-dimensions.md).

## Onboarding Page section
<a name="creating-a-saas-listing-onboarding-page-section"></a>

These fields are always on the registration page that AWS Marketplace Storefront hosts, and you can't change them: **Company Name**, **Contact Full Name**, and **Contact Email** (all required for the buyer). **Contact Number** is included but optional, and you can edit or delete it. Choose **\+ Add Field** to add your own fields, each with a **Field Name**, a **Field Type** (**Number**, **Text**, or **Email**), and a **Required** checkbox.

## Notifications section
<a name="creating-a-saas-listing-notifications-section"></a>

Choose an existing notification for the account, leave it unset, or create a new one.

## To submit the product
<a name="creating-a-saas-listing-submit-product"></a>

1. Choose **Submit**. If the message **Please review all highlighted fields before submitting** appears, correct the highlighted fields, and then submit again.

1. In the review dialog, check the details and choose **Create Listing**.

The message **Request submitted successfully** appears and you return to the Products list. **Cancel** leaves the form without saving.

## After you submit the product
<a name="creating-a-saas-listing-happens-after-submit"></a>

AWS Marketplace Storefront sends the product, its dimensions, and a public offer to AWS Marketplace. AWS Marketplace usually processes the request within a few minutes. The product's status in the Products list shows the progress:
+ **Publishing** – AWS Marketplace is still processing the request. Actions on the product are unavailable while it processes.
+ **Listed** – The product was created. Its visibility starts as Limited.
+ **Listing Failed** – AWS Marketplace couldn't process the request. To see why, open the product and read the saved reason.