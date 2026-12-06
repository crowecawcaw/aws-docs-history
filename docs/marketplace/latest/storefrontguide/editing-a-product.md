

# Editing a product

Use **Edit** to change a software as a service (SaaS) product that is already on AWS Marketplace. You can change its title, description, logo, end user license agreement (EULA), refund policy, pricing, onboarding page fields, or notification. AWS Marketplace Storefront sends your changes to AWS Marketplace as an update request. The product shows **Updating** until AWS Marketplace processes the request. AWS Marketplace handles one update request per product at a time.

## To open a product for editing
<a name="editing-a-product-open-product-editing"></a>

1. Choose **Products** in the left menu and find the product. The SaaS tab or the search box narrows the list.

1. Check that its status is **Listed**.

1. Open the actions menu on the product's row and choose **Edit**.

**Edit** is unavailable while the product is in the **Updating**, **Migrating**, **Listing Failed**, **Mismatched URL**, or **Draft Failed** state. If you open the Edit page while an update is still processing, a notice asks you to wait, usually 15–20 minutes, until the status returns to **Listed**.

The form opens with the product's current values filled in. It has the same sections as when you create a product: **General**, **Pricing**, **Onboarding Page**, and **Notifications**.

## Fields you can change
<a name="editing-a-product-change"></a>

Everything in the General section is editable: the same fields as when creating the product. The Onboarding Page section works as it does when creating: **Company Name**, **Contact Full Name**, and **Contact Email** stay fixed. You can edit, add, or remove **Contact Number** and your custom fields. You can also switch the notification.

In the Pricing section, AWS Marketplace does not allow some settings to change after a product is published, so they are locked on the Edit page:
+ The **Category** (usage unit category) and, for a contract, **Choose the contract type you want to offer** are locked.
+ Contract durations that you already offer are locked. You can select more durations.
+ On an existing contract dimension: **Name**, **Description**, and the prices (**Price / monthly**, **Price / 1 year**, **Price / 2 years**, **Price / 3 years**) are editable. The **API identifier**, the usage check box, and the delete icon are locked.
+ On an existing subscription dimension, you can edit **Description** and **Rate**. **Display Name** and the **API identifier** are locked.
+ On an existing usage fee: the display name, description, and price are editable. The API identifier and delete are locked.
+ You can add new dimensions and usage fees, up to 24 of each. Rows you add during the edit show a green border and are fully editable.
+ The **Allow-list test accounts** list is editable: enter 12-digit AWS account IDs, separated by commas. The account you create the request with is allowed by default.

## To submit the changes
<a name="editing-a-product-submit-changes"></a>

1. Choose **Submit**. If the message **Please review all highlighted fields before submitting** appears, the page scrolls to the first section with an error. Correct the marked fields and submit again.

1. The review dialog shows your values read-only, with a notice that the request can't be edited after it's submitted. Close the dialog if you need to change anything.

1. Choose **Update Listing**.

The message **Request submitted successfully** appears and you return to the Products list. **Cancel** leaves the form without saving.

## After you submit your changes
<a name="editing-a-product-happens-after-submit"></a>
+ **Updating** – AWS Marketplace is processing the update request. This usually takes 15–20 minutes.
+ **Listed** – The change was accepted and the product shows your new values.
+ **Update Failed** – AWS Marketplace could not process the change. The details are saved on the product.