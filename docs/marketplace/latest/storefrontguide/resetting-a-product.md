

# Resetting a product

Reset clears recent product changes that are stuck or could not be processed. It does not remove the product from AWS Marketplace. Reset appears only for products that you created here. Unmanaged products don't offer it.

## When to use Reset
<a name="resetting-a-product-use-reset"></a>
+ A product is stuck in **Updating** or **Publishing**.
+ An update could not be processed (**Update Failed**) and you want to return to what is live on AWS Marketplace.
+ A new product request could not be processed (**Listing Failed**) and you want to remove it from your Products list.

## To reset a product
<a name="resetting-a-product-reset-product"></a>

1. Choose **Products** in the left menu and find the product.

1. Open the actions menu on the product's row and choose **Reset**. (The product's View page also offers **Reset**.)

1. Read the message in the **Confirm Reset** dialog. It describes what happens to your product.

1. Type reset in the field, then choose **Reset**.

A confirmation message appears and the product list refreshes.

## After a reset
<a name="resetting-a-product-happens-after-reset"></a>
+ A product that is live on AWS Marketplace (Public or Limited visibility) stays there. Only the changes that didn't go through are cleared.
+ A product in **Listing Failed** is removed from your Products list. Nothing was created on AWS Marketplace.

## Messages you might see
<a name="resetting-a-product-messages-may-see"></a>

If Reset can't run, a message explains why:
+ **Cannot delete listing in draft state** – Appears for draft products, which can't be reset.
+ **SaaS listing must be self-hosted or have matching fulfillment URL to be deleted** – Appears when the product's registration URL no longer matches the expected one. Contact AWS Support to resolve it.

To stop selling a product, don't use Reset: open the actions menu and choose **Update Visibility**, then set the product to Restricted.