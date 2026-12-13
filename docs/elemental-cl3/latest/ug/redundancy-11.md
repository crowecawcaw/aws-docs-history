

# 1-to-1 redundancy

## Setup
<a name="redundancy-11-setup"></a>

The redundancy group contains one pair of nodes that are both active. You designate one node as the primary node, and the other as the secondary node.

With a 1-to-1 redundancy group, you work with each multiple program transport stream (MPTS) and each single program transport stream (SPTS) channel only on the primary node. For more information about SPTS channels, see [Creating a profile for an SPTS channel](step-b-create-a-profile-for-mpts-channels.md).

You save the SPTS channel or MPTS on the primary node, and you get an identical copy on the secondary node. You don't create or change the copy. Conductor Live creates the copy and applies each change that you make on the primary node.

When you start the SPTS channel or MPTS on the primary node, the copy on the secondary node also starts. In this way, the two nodes are both *hot.*

**Important**  
You get a copy on the secondary node only for MPTSes and SPTS channels. You don't get a copy of any other channel. For example, you don't get a copy of a channel that delivers only RTMP, SRT, or HLS outputs. You can run those channels only on the node that you assign them to.

This diagram is an example of a 1-to-1 redundancy group for Elemental Live nodes. The same design applies to Elemental Statmux nodes.

![Two live active nodes connected vertically in a 1-to-1 redundancy group configuration.](https://docs.aws.amazon.com/elemental-cl3/latest/ug/images/Live_resil_node_1-1.png)


## What happens in a failure
<a name="redundancy-11-failure"></a>

If one of the nodes fails, the result depends on the type of channel:
+ **SPTS channels and MPTSes** – The other node continues to process them. There is a delay of a few seconds before the output resumes.
+ **Other channels** – These channels run on only one node, so the other node can't take over for them. If their node fails, the channels stop with an error and there is no output.

To protect these other channels against node failure, use an N-to-M redundancy group or a 1-to-1 Plus redundancy group. For more information about these redundancy groups, see [N-to-M redundancy](redundancy-n-m.md) and [1-to-1 Plus redundancy](redundancy-11-plus.md).

This diagram illustrates the change in the group after one node fails. This diagram is for Elemental Live but the same pattern applies to Elemental Statmux.

![Two nodes in a group: one failed node shown in gray, one live active node shown in green.](https://docs.aws.amazon.com/elemental-cl3/latest/ug/images/Live_resil_node_1-1-failed.png)


## Considerations
<a name="redundancy-11-considerations"></a>
+ The two nodes must have identical capabilities.
+ You should have a policy in place for recovering after a node failure. Decide whether you will immediately try to get the failed node back into production. 
+ When you get a failed node back into production, you must restart each channel or MPTS that was running on that node. You will then be back to a redundant setup for the nodes.