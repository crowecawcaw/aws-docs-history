

# Get started with Amazon VPC SSE connect

This tutorial creates an SSE connect, links it to your account with your SSE provider, and attaches it to your transit gateway or Cloud WAN core network.

## Prerequisites
<a name="sse-connect-getting-started-prerequisites"></a>
+ An AWS account with permissions to use Network Manager and AWS Marketplace.
+ An account with an SSE provider supported by SSE connect, or permission to subscribe through AWS Marketplace.
+ A transit gateway or a Cloud WAN core network. A transit gateway must have encryption support, 1:1 NAT, and policy-based routing disabled.
+ Non-overlapping CIDR ranges for the networks that you connect to the same SSE connect.

## Step 1: Create an SSE connect
<a name="sse-connect-getting-started-create"></a>

1. Access the Network Manager console at [https://console.aws.amazon.com/networkmanager/home/](https://console.aws.amazon.com/networkmanager/home).

1. In the navigation pane, choose **SSE connects**, and then choose **Create SSE connect**.

1. For **Name** and **Description**, enter values to identify the SSE connect.

1. For **SSE provider**, choose your provider.

1. For **Subscription option**, choose one of the following:
   + **AWS Marketplace subscription**: Complete the subscription in the AWS Marketplace panel. SSE providers are listed in AWS Marketplace under the Amazon VPC SSE connect product type.
   + **Bring your own subscription (BYOS)**: Use an existing subscription where the provider supports BYOS.

1. Choose at least two Regions where SSE connect peers with your provider.

1. Review the settings, and then choose **Create SSE connect**.

## Step 2: Link your SSE provider account
<a name="sse-connect-getting-started-link"></a>

1. On the SSE connect details page, choose **Link account**.

1. Sign in to the SSE provider's console and follow the provider's instructions. When prompted, enter the ID of the AWS account that owns the SSE connect.

1. If the provider sends a temporary access request, review and approve it in the AWS Management Console before it expires.

1. Return to Network Manager and wait for the SSE connect to show the following status.

State: **Available**  
The SSE connect is created and ready for attachments.

Link status: **Linked**  
Your AWS account is linked to your account with the SSE provider.

Peer health: **Healthy**  
The connection between SSE connect and the SSE provider is up in that Region. Peer health is shown for each Region.

## Step 3: Attach your transit gateway or Cloud WAN core network
<a name="sse-connect-getting-started-create-attachment"></a>

Create an SSE connect attachment to your network, and then route the traffic that should use your SSE provider through it. Follow the guide for your network:
+ Transit gateway: [Create an AWS Transit Gateway SSE connect attachment](https://docs.aws.amazon.com/vpc/latest/tgw/create-sse-connect-attachment.html) and [Route traffic through an AWS Transit Gateway SSE connect attachment](https://docs.aws.amazon.com/vpc/latest/tgw/route-traffic-sse-connect-attachment.html).
+ Cloud WAN core network: [Create an SSE connect attachment in AWS Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment-add.html) and [SSE connect attachments in AWS Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html).

After the attachment is available, SSE connect advertises default routes to your network, and traffic that matches them goes to your SSE provider.