

# Manage SSE connects

## Create an SSE connect
<a name="sse-connect-working-with-create"></a>

For the console procedure, see [Step 1: Create an SSE connect](sse-connect-getting-started.md#sse-connect-getting-started-create). To create an SSE connect programmatically, use `CreateSseConnect`. Specify the SSE provider, license model, and the Regions where SSE connect peers with the provider.

## Link an SSE provider account
<a name="sse-connect-working-with-link-account"></a>

Account linking associates your AWS account with your account or tenant at the SSE provider. Complete account linking before adding an attachment.

1. Access the Network Manager console at [https://console.aws.amazon.com/networkmanager/home/](https://console.aws.amazon.com/networkmanager/home), and then choose **SSE connects**.

1. Choose the SSE connect.

1. In the **SSE provider** section, choose **Link account**.

1. Sign in to the provider's console and follow the provider's instructions. Enter the AWS account ID that owns the SSE connect when prompted.

1. If the provider sends a temporary access request, review and approve it in the AWS Management Console before it expires.

1. Return to the SSE connect details page and wait for **Link status** to show **Linked**.

## View SSE connects
<a name="sse-connect-working-with-view"></a>

1. Access the Network Manager console at [https://console.aws.amazon.com/networkmanager/home/](https://console.aws.amazon.com/networkmanager/home), and then choose **SSE connects**.

1. Choose an SSE connect ID.

1. Review its state, link status, Regions, peer health, and attachments.

To retrieve this information programmatically, use `ListSseConnects`, `GetSseConnect`, and `GetSseConnectRoutes`.

## SSE connect states and link status
<a name="sse-connect-working-with-status"></a>

The SSE connect state and provider link status are separate.


| SSE connect state | Description | 
| --- | --- | 
| CREATING | The SSE connect is being created. | 
| AVAILABLE | The SSE connect is available for use. | 
| UPDATING | An update is in progress. | 
| FAILED | The operation did not complete. | 
| DELETING | The SSE connect is being deleted. | 
| DELETED | The SSE connect was deleted. | 


| Link status | Description | 
| --- | --- | 
| NOT\_LINKED | The SSE connect is not linked to an account with the SSE provider. | 
| PENDING | Account linking is in progress. | 
| LINKED | Account linking is complete. | 

## Update an SSE connect
<a name="sse-connect-working-with-update"></a>

You can update the description and Regions. You cannot change the SSE provider.

1. Access the Network Manager console, choose **SSE connects**, and then choose the SSE connect.

1. Choose **Edit**.

1. Update the description or Regions, and then choose **Save changes**.

To update an SSE connect programmatically, use `UpdateSseConnect`.

## Manage tags for an SSE connect
<a name="sse-connect-working-with-tags"></a>

Add tags when you create an SSE connect or manage them from the **Tags** tab. To manage tags programmatically, use `TagResource`, `UntagResource`, and `ListTagsForResource`.

## Delete an SSE connect
<a name="sse-connect-working-with-delete"></a>

Before deleting an SSE connect, update the transit gateway route tables or Cloud WAN core network policy so that traffic no longer uses its attachments. Then delete every attachment.

**Important**  
Deleting an SSE connect does not cancel your subscription with the SSE provider.

For attachment deletion steps, see [Delete an AWS Transit Gateway SSE connect attachment](https://docs.aws.amazon.com/vpc/latest/tgw/delete-sse-connect-attachment.html) and [Delete a AWS Cloud WAN core network attachment](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-attachments-deleting.html).

1. Access the Network Manager console, choose **SSE connects**, and then choose the SSE connect.

1. Verify that no attachments remain.

1. Choose **Delete**, and then confirm the deletion.

To delete an SSE connect programmatically, use `DeleteSseConnect`.

## Manage an SSE provider subscription
<a name="sse-connect-working-with-subscriptions"></a>
+ For an AWS Marketplace subscription, provider charges are billed through AWS Marketplace. See [Managing subscriptions in AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-managing-subscriptions.html).
+ For BYOS, the provider bills you under your existing agreement.
+ Deleting an SSE connect does not cancel the provider subscription. For an AWS Marketplace subscription, see [Canceling product subscriptions](https://docs.aws.amazon.com/marketplace/latest/buyerguide/cancel-subscription.html).
+ AWS promotional credits that apply to eligible SSE connect charges do not apply to provider charges billed through AWS Marketplace.