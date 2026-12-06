

# View an AWS Cloud WAN core network SSE connect attachment

An SSE connect attachment can't be modified after it's created. You can view its state, network function group, and edge locations using either the Network Manager console or the AWS CLI. To change the core network or the attachment's tags, delete the attachment and create a new one. See [Delete an AWS Cloud WAN core network attachment](cloudwan-attachments-deleting.md).

**Topics**
+ [View an SSE connect attachment using the console](#cloudwan-sse-attachment-view-console)
+ [View an SSE connect attachment using the command line or API](#cloudwan-sse-attachment-view-cli)

## View an SSE connect attachment using the console
<a name="cloudwan-sse-attachment-view-console"></a>

**To view an SSE connect attachment using the console**

1. Access the Network Manager console at [https://console.aws.amazon.com/networkmanager/home/](https://console.aws.amazon.com/networkmanager/home).

1. Under **Connectivity**, choose **Global networks**.

1. On the **Global networks** page, choose the global network link for the core network.

1. In the navigation pane under the name of the global network, choose **Attachments**.

1. Choose the SSE connect attachment.

1. On the **Details** tab, review the attachment state, the network function group, and the edge locations the attachment covers.

1. On the **Routes** tab, review the routes learned from and advertised to the SSE provider.

## View an SSE connect attachment using the command line or API
<a name="cloudwan-sse-attachment-view-cli"></a>

Use the command line or API to view an SSE connect attachment and its routes.

**To view an SSE connect attachment using the command line or API**
+ Use `get-sse-connect-attachment`. See [get-sse-connect-attachment](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/networkmanager/get-sse-connect-attachment.html) on the *AWS CLI Command Reference* website.
+ To view routes, use `get-sse-connect-routes`. See [get-sse-connect-routes](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/networkmanager/get-sse-connect-routes.html) on the *AWS CLI Command Reference* website.