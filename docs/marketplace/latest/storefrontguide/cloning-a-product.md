

# Cloning a product

Cloning creates a new software as a service (SaaS) product in your account from a product that already exists on AWS Marketplace. AWS Marketplace Storefront reads the original product's details from AWS Marketplace. The standard SaaS product form then opens with most fields already filled in. You review the details, change what you need, and submit the form to create the copy under your account. The original product is not changed. Use cloning to resell or re-list a product without entering every field again.

You can clone only SaaS products. The copy is a SaaS Contract or SaaS Subscription product, to match the original's pricing model.

## To open the clone dialog
<a name="cloning-a-product-open-clone-dialog"></a>

1. In the left menu, choose **Products**.

1. Choose **Add** (top right), then choose **Clone Existing Listing**.

The dialog always offers the **Public URL** tab. An **Authorization Code** tab also appears when that option is enabled for your environment. Use it when the product's owner has sent you a request ID and an authorization code.

## To clone from a public URL
<a name="cloning-a-product-clone-from-public-url"></a>

1. On the **Public URL** tab, fill in:
   + **Public URL** – Required. The product's AWS Marketplace page address. It must start with `https://aws.amazon.com/marketplace/pp/`. The easiest way to get it is to open the product on AWS Marketplace and copy the address from your browser.

1. Choose **Clone**. **Dismiss** closes the dialog without cloning.

## To clone with an authorization code
<a name="cloning-a-product-clone-authorization-code"></a>

1. On the **Authorization Code** tab, fill in:
   + **Request id** – Required. The numeric request ID you were sent.
   + **Authorization code** – Required. The code you were sent.

1. Choose **Clone**. The button stays unavailable until both fields are filled.

## To review and submit the copy
<a name="cloning-a-product-review-submit-copy"></a>

After **Clone submitted** appears, the SaaS product form opens pre-filled with the original's title, descriptions, highlights, categories, logo, video and support resources, and pricing dimensions. The copy's visibility starts as Limited.

1. Review the General section. Consider changing the **Title** so the copy is easy to tell apart, and check the category and end user license agreement (EULA).

1. Review the Pricing section. When you clone from a public URL, a banner reminds you: "Please review the "contract type" in the "Set Pricing" section and select the desired option before submitting this listing. Please review the category as well in the General segment". Confirm the contract type, usage unit category, dimensions, and prices.

1. Choose **Submit**. If the message **Please review all highlighted fields before submitting** appears, fix the highlighted fields first.

1. In the review dialog, choose **Clone listing**.

The message **Request submitted successfully** appears and you return to the Products list. The new product appears there after AWS Marketplace processes the request. To stop before the review dialog, choose **Cancel** on the form. Nothing is created.