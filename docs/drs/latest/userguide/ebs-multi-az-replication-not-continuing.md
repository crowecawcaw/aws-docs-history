

# Replication does not continue after an Amazon EBS Multi-AZ failover

After an Amazon Elastic Block Store (Amazon EBS) Multi-AZ volume failover, replication continues when the standby instance starts and the AWS Replication Agent connects to AWS Elastic Disaster Recovery. The source server might still show the source instance, or replication might not continue. If so, check the following causes in order:
+ **The standby instance has no instance profile, or its policy does not allow `drs:RebindSourceServer`.** Attach an instance profile with the [AWSElasticDisasterRecoveryEc2InstancePolicy](security-iam-awsmanpol-AWSElasticDisasterRecoveryEc2InstancePolicy.md) managed policy to the standby instance, and then restart it.
+ **The standby instance uses Windows with EC2Launch v1, and you did not schedule EC2Launch v1 before the failover.** For more information, see [If you failed over before you scheduled EC2Launch v1](ebs-multi-az-windows-ec2launch-missed.md).
+ **The root volume or a volume that holds agent files has not failed over.** Fail over that volume, and then restart the standby instance. For more information about the volumes that hold agent files, see [Requirements for Amazon EBS Multi-AZ volumes](ebs-multi-az-requirements.md).
+ **The standby instance is in the same Availability Zone as the source server.** Replication continues only on an instance in another Availability Zone.
+ **The root volume or a volume that holds agent files is no longer an Amazon EBS Multi-AZ volume, or Multi-Attach is turned on for it.** For more information, see [Requirements for Amazon EBS Multi-AZ volumes](ebs-multi-az-requirements.md).
+ **AWS Elastic Disaster Recovery registered the source server without Multi-AZ support.** For example, you installed the agent before you set up Amazon EBS Multi-AZ volumes. To check Multi-AZ support, see [Checking Multi-AZ support](ebs-multi-az-checking.md). Install the agent again with `--multi-az-enabled-volumes`.
+ **The standby instance is already registered as another source server.** Disconnect and delete that source server, and then restart the standby instance.

The agent log on the standby instance shows the reason. To find the agent log, see [Check agent status and logs](agent-diagnostics.md#agent-log-locations).

**Topics**
+ [If you failed over before you scheduled EC2Launch v1](ebs-multi-az-windows-ec2launch-missed.md)