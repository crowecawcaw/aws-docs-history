

# AWS Transform MGN agentless replication end of support

**Important**  
End of support notice: On December 15, 2027, AWS will end support for agentless replication in AWS Transform MGN. After December 15, 2027, you will no longer be able to replicate source servers with agentless replication or use the MGN vCenter Client.

After careful consideration, we decided to end support for agentless replication in AWS Transform MGN, effective December 15, 2027. Agentless replication is no longer available for new deployments. We recommend that you migrate your agentless source servers to agent-based replication before December 15, 2027.

This change applies only to agentless snapshot replication from vCenter, which uses the MGN vCenter Client. AWS Transform MGN and agent-based replication with the AWS Replication Agent aren't affected.

Until December 15, 2027, you can continue to replicate your existing agentless source servers. You can't set up agentless replication for new deployments. After December 15, 2027, you will no longer be able to replicate source servers with agentless replication or use the MGN vCenter Client.

## Why we recommend agent-based replication
<a name="mgn-agentless-end-of-support-why-agent-based"></a>

We recommend agent-based replication for all migrations. Agent-based replication installs the AWS Replication Agent in the guest operating system and performs continuous, block-level replication, keeping your source servers in sync with AWS in near real time. Because changes replicate as they occur rather than at scheduled snapshot intervals, there is no waiting for snapshots to sync. This keeps your recovery point low, reduces the data synchronized at cutover, and results in shorter launch times and more predictable cutover windows measured in minutes.

Agent-based replication also avoids creating VMware snapshots on your production datastores, so it does not affect source disk performance during the migration. It is supported for both VMware and non-VMware source environments, so you can use a single, consistent replication method across a mixed fleet. To install the agent across many source servers at scale, use the MGN connector instead of installing on each server manually.

Agentless replication is no longer available for new deployments. For new source servers, install the AWS Replication Agent, either manually or with the MGN connector, and adopt agent-based replication as your default method for new migration waves.