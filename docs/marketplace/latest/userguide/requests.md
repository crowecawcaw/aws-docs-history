

# Managing your requests

When you submit a change to a product, offer, or solution, AWS Marketplace creates a request and processes it. This page explains where to find your requests and how to see what to fix when a request fails.

**Topics**
+ [Finding a request](#requests-opening)
+ [Seeing why a request failed](#requests-issues)
+ [Request status](#status)
+ [Submitting a change](#submitting)

## Finding a request
<a name="requests-opening"></a>

Where you find a product's requests depends on what the **Build** section of the AWS Partner Central navigation pane shows you:
+ **Products and services** – Choose **Products and services**, choose the product, and then choose the **Change history** tab. The navigation pane has no **Requests** item in this view.
+ A link for each product type, such as **SaaS products** or **Server products** – Under **Build**, choose **Requests**. The page lists requests for all of your products.

Offer and solution requests are listed on a tab of the offer or solution:
+ **Public offer** – Open the product, choose the **Procurement** tab, choose the link under **Offer ID** in the **Public offer** section, and then choose the **Requests log** tab. Changes such as new prices or a new refund policy appear here.
+ **Solution** – Open the solution, and then choose the **Change history** tab.

To open a request, choose its name. On a product's **Change history** tab, you can also select the request and choose **View details**.

## Seeing why a request failed
<a name="requests-issues"></a>

When a request fails, the request's page shows what to fix:
+ The **Request summary** shows the failure code and description.
+ Each change in the request has its own tab. A tab with a red count badge has issues. On that tab, the **Issues found** table lists each issue with a **Description** and a **Recommended action**.

Resolve the issues, and then submit a new request for the change.

## Request status
<a name="status"></a>

A request moves through these states:


| Status | Meaning | 
| --- | --- | 
| **Preparing** | AWS Marketplace has received your request and is validating it. | 
| **Applying** | The request passed validation and is being applied to your product. | 
| **Succeeded** | The request completed. | 
| **Failed** | The request did not complete. Your product is unchanged. | 
| **Cancelled** | The request was cancelled before it was applied. | 

A request is submitted either to apply a change or only to validate it, without applying it.

Request status is not the same as your product's visibility. A request that succeeds changes your product; it does not by itself make a product public. For product visibility, see [Creating a product in AWS Marketplace](creating-a-product.md).

## Submitting a change
<a name="submitting"></a>

You submit most changes from the product itself. Open the product, make your change, and submit it. The request then appears where [Finding a request](#requests-opening) describes.

You can also submit changes programmatically with the AWS Marketplace Catalog API. If you do, note that the `Identifier` in a change set's `Entity` must include the revision suffix, for example `prod-t6cwxyglwbs7o@6`, taken from the `EntityIdentifier` returned by `DescribeEntity`. The shorter `EntityId` returned by `ListEntities` is not accepted and produces a revision mismatch error. For more information, see the *AWS Marketplace Catalog API Reference*.