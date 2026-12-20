

# Differentiating agentless and agent-based servers

**Important**  
End of support notice: On December 15, 2027, AWS will end support for agentless replication in AWS Transform MGN. After December 15, 2027, you will no longer be able to replicate source servers with agentless replication or use the MGN vCenter Client. For more information, see [AWS Transform MGN agentless replication end of support](mgn-agentless-replication-end-of-support.md).

You can differentiate an agentless vCenter VM that's replicating through snapshot shipping and an agent-based server (from any source infrastructure) through several ways:



1. On the **Source servers** page, under the **Replication type** column, the MGN console identifies the replication type, whether it is through **Snapshot shipping** (agentless) or **Agent based**. 

1. In the server details view, under the **Migration dashboard**, agentless servers that are replicated through snapshot shipping have an additional **Lifecycle** step – **Not started.**

1. Similarly, in the server details view, under the **Migration dashboard**, the **Data replication status** box shows the **Replication type** as **Snapshot shipping**. 