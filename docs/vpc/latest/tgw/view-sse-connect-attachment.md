

# View AWS Transit Gateway SSE connect attachments

View your SSE connect attachments to check their state and route table association, or to find attachments that are waiting for you to accept or reject them. You view SSE connect attachments in the same way as other transit gateway attachments.

**To view your SSE connect attachments using the console**

1. Open the Amazon VPC console at [https://console.aws.amazon.com/vpc/](https://console.aws.amazon.com/vpc/).

1. In the navigation pane, choose **Transit Gateways**.

1. Choose **Transit gateway attachments**.

1. In the **Resource type** column, look for **SSE Connect**. These are the SSE connect attachments.

1. Select an attachment to view its details.

You can also view your SSE connect attachments with the AWS CLI.

**To view your SSE connect attachments using the AWS CLI**

1. To list your SSE connect attachments, run the following AWS CLI [describe-transit-gateway-attachments](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-transit-gateway-attachments.html) command with a filter for resource type `sse-connect`.

   ```bash
   aws ec2 describe-transit-gateway-attachments \
     --filters Name=resource-type,Values=sse-connect
   ```

1. (Optional) To view only the attachments that are waiting for you to accept or reject them, add a filter for the `pendingAcceptance` state.

   ```bash
   aws ec2 describe-transit-gateway-attachments \
     --filters Name=resource-type,Values=sse-connect Name=state,Values=pendingAcceptance
   ```

The SSE connect owner can also view the attachments from the SSE connect. The output includes both the SSE connect attachment ID (`sse-connect-tgw-attach-…`) and the transit gateway attachment ID (`tgw-attach-…`). In the following commands, replace the example values in italics with your own.

**To view SSE connect attachments from the SSE connect using the AWS CLI**

1. To list the attachments for an SSE connect, run the following AWS CLI [list-sse-connect-transit-gateway-attachments](https://docs.aws.amazon.com/cli/latest/reference/networkmanager/list-sse-connect-transit-gateway-attachments.html) command.

   ```bash
   aws networkmanager list-sse-connect-transit-gateway-attachments \
     --sse-connect-id {{sse-connect-1234567890abcdef0}}
   ```

1. (Optional) To view a single attachment, run the following AWS CLI [get-sse-connect-transit-gateway-attachment](https://docs.aws.amazon.com/cli/latest/reference/networkmanager/get-sse-connect-transit-gateway-attachment.html) command.

   ```bash
   aws networkmanager get-sse-connect-transit-gateway-attachment \
     --sse-connect-transit-gateway-attachment-id {{sse-connect-tgw-attach-1234567890abcdef0}}
   ```