

# Continuing replication after an Amazon EBS Multi-AZ volume failover

With Amazon Elastic Block Store (Amazon EBS) Multi-AZ volumes, you can fail over the volumes of an Amazon Elastic Compute Cloud (Amazon EC2) instance to a standby instance. The standby instance is in another Availability Zone in the same AWS Region. After the failover, AWS Elastic Disaster Recovery continues to replicate the same source server from the standby instance.

You do not need to reinstall the agent or add a new source server. The source server keeps its ID, tags, launch settings, and recovery points.

Replication continues on the standby instance if the root volume and the volumes that hold agent files are attached to it. Otherwise, replication does not continue. For more information about causes and fixes, see [Replication does not continue after an Amazon EBS Multi-AZ failover](ebs-multi-az-replication-not-continuing.md).

AWS Elastic Disaster Recovery supports Amazon EBS Multi-AZ volumes in the commercial AWS Regions where both AWS Elastic Disaster Recovery and Amazon EBS Multi-AZ volumes are available.

**Note**  
This feature is different from [Cross Availability Zone recovery](failback-failover-cross-availability-zone-failback.md). With cross Availability Zone recovery, AWS Elastic Disaster Recovery launches a recovery instance in another Availability Zone. With Amazon EBS Multi-AZ volumes, your own instance continues to run in another Availability Zone. AWS Elastic Disaster Recovery continues to replicate it.

**Topics**
+ [Understanding what happens after a failover](ebs-multi-az-how-it-works.md)
+ [Requirements for Amazon EBS Multi-AZ volumes](ebs-multi-az-requirements.md)
+ [Preparing Windows instances that use EC2Launch v1](ebs-multi-az-windows-ec2launch.md)
+ [Installing the agent with Multi-AZ support](ebs-multi-az-installing.md)
+ [Checking Multi-AZ support](ebs-multi-az-checking.md)
+ [Failing over and checking the source server](ebs-multi-az-failing-over.md)