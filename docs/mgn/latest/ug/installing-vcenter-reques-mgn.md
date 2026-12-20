

# VMware limitations

**Important**  
End of support notice: On December 15, 2027, AWS will end support for agentless replication in AWS Transform MGN. After December 15, 2027, you will no longer be able to replicate source servers with agentless replication or use the MGN vCenter Client. For more information, see [AWS Transform MGN agentless replication end of support](mgn-agentless-replication-end-of-support.md).
+ MGN supports using agentless and agent-based replication for migrations from VMC on AWS.
+ MGN partially supports vMotion, Storage vMotion, and other features based on virtual machine migration (such as DRS and Storage DRS) subject to these limitations: 
  + Migrating a virtual machine to a new ESXi host or datastore after one replication run ends, and before the next replication run begins, is supported as long as the vCenter account has sufficient permissions on the destination ESXi host, datastores, and datacenter, and on the virtual machine itself at the new location. 
  + Migrating a virtual machine to a new ESXi host, datastore, and/or datacenter while a replication run is active, that is, while a virtual machine upload is in progress, is not supported. Cross vCenter vMotion is not supported for use with MGN. 
+ AWS does not provide support for migrating VMware Virtual Volumes. 