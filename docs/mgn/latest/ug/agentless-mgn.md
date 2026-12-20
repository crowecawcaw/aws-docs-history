

# Installing the AWS Transform MGN vCenter Client for Agentless Replication on vCenter source environments

**Important**  
End of support notice: On December 15, 2027, AWS will end support for agentless replication in AWS Transform MGN. After December 15, 2027, you will no longer be able to replicate source servers with agentless replication or use the MGN vCenter Client. For more information, see [AWS Transform MGN agentless replication end of support](mgn-agentless-replication-end-of-support.md).

AWS Transform MGN allows you to perform agentless snapshot replication from your vCenter source environment into AWS. This is achieved by installing the MGN vCenter Client in your vCenter environment. MGN recommends using agent-based replication when possible, as it supports CDP (Continuous Data Protection) and provides the shortest cutover window. Agentless replication should be used when your company’s policies prevent you from installing the AWS Replication Agent on each individual server.

**Topics**
+ [AWS Transform MGN agentless replication end of support](mgn-agentless-replication-end-of-support.md)
+ [Agentless replication overview](installing-vcenter-overview-mgn.md)
+ [VMware limitations](installing-vcenter-reques-mgn.md)
+ [Generating vCenter Client IAM credentials](vcenter-credentials-mgn.md)
+ [Installing the MGN vCenter Client](installing-vcenter-appliance-mgn.md)
+ [Replicating servers from vCenter to AWS](replicating-vcenter-aws-mgn.md)
+ [Updating the vCenter or AWS Credentials](updating-vcenter-or-aws-credentials.md)
+ [Differentiating agentless and agent-based servers](differences-vcenter-aws.md)