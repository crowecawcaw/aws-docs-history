

# Adding or removing backup appliance nodes

You can scale an appliance between its minimum node count and 24 nodes. The minimum is 3 nodes for a node fault tolerance of 1, or 6 nodes for a node fault tolerance of 2.

## Adding a node
<a name="appliance-nodes-add"></a>

To add a node to an existing appliance, get a new activation token and the appliance image in the AWS Backup console or with `GetActivationCredentials`. The response includes the image (an AMI ID for in-cloud nodes, or a pre-signed URL to download the OVA for on-premises nodes) and a new activation token for the node.

If you already have an active activation token and the current appliance image, you can repeat the deploy steps for the new node. Otherwise, get a new image and activation token first.

A new node must run the same software version as the appliance. Adding a node whose version does not match the appliance fails.

Discovered nodes enter the `PENDING_VERIFICATION` status, and you must verify each node before it joins the appliance.

If a node fails to join the cluster, for example because its IP address isn't in the appliance's subnet, AWS adds a notification to that node. The notification isn't cleared automatically. AWS also reports the failure through failure metrics.

The node stays in the `FAILED` state so that you can investigate the cause. To clear it, delete the node, fix the problem, and deploy a new node.

## Removing a node
<a name="appliance-nodes-remove"></a>

You can remove a node to reduce the number of nodes in an appliance.

**To remove a node**

1. Remove the node in the AWS Backup console or with `DeleteNode`.

1. AWS deletes the node from the appliance.

1. Clean up the underlying VM or Amazon EC2 instance in your environment.

When you remove a node, the appliance moves the data stored on that node to its other nodes. If none of the appliance's nodes can be reached, removing a node can't complete.

If you delete the VM or Amazon EC2 instance directly without removing the node first, the node remains in an offline state. It is not deleted, and the appliance can't move that node's data to its other nodes. You can remove the offline node afterward.

## Node mix
<a name="appliance-nodes-mix"></a>

Nodes of different sizes (*heterogeneous nodes*) are allowed, but a mixed cluster might affect performance.