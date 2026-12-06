

# Create an SSE connect attachment for an AWS Cloud WAN core network

You can create an SSE connect attachment using either the Network Manager console or the AWS CLI. Create the attachment before you change your core network policy; it carries no traffic until a segment has a `send-to` action for the network function group that contains it. Add the tags that your attachment policy matches when you create the attachment. For more information about SSE connect attachments and Cloud WAN, see [SSE connect attachments](cloudwan-sse-attachment.md).

**Topics**
+ [Create an SSE connect attachment using the console](#cloudwan-sse-attachment-add-console)
+ [Create an SSE connect attachment using the command line or API](#cloudwan-sse-attachment-add-cli)

## Create an SSE connect attachment using the console
<a name="cloudwan-sse-attachment-add-console"></a>

The following steps create an SSE connect attachment for a core network using the console.

**To create an SSE connect attachment using the console**

1. Access the Network Manager console at [https://console.aws.amazon.com/networkmanager/home/](https://console.aws.amazon.com/networkmanager/home).

1. Under **Connectivity**, choose **SSE connects**.

1. Choose the SSE connect that you want to attach to your core network.

1. Choose **Attachments**, and then choose **Add attachment**.

1. For **Network type**, choose **Cloud WAN core network**.

1. Choose the core network to attach.

1. In the **Tags** section, add the **Key** and **Value** tags that your attachment policy uses to place the attachment in a network function group. You can add multiple tags by choosing **Add tag**, or remove any tag by choosing **Remove tag**.
**Important**  
Tags are evaluated when the attachment is created, and the attachment can't be modified afterward. An attachment created without the tag that your attachment policy rule matches won't join the network function group, and no traffic will reach the provider.

1. Choose **Add attachment**.

The attachment moves from **Creating** to **Available**. Creation includes provisioning in every AWS Region the attachment covers, and can take several minutes.

## Create an SSE connect attachment using the command line or API
<a name="cloudwan-sse-attachment-add-cli"></a>

Use the command line or API to create an SSE connect attachment. You don't pass an AWS Region or an edge location. The response lists the edge locations that the attachment covers.

**To create an SSE connect attachment using the command line or API**
+ Use `create-sse-connect-attachment`. See [create-sse-connect-attachment](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/networkmanager/create-sse-connect-attachment.html) on the *AWS CLI Command Reference* website.