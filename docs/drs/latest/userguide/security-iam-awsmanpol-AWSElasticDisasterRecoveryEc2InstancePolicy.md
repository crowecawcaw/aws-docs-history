

# AWS managed policy: AWSElasticDisasterRecoveryEc2InstancePolicy

This policy allows installing and using the AWS Replication Agent, which is used by AWS Elastic Disaster Recovery (AWS DRS) to recover source servers that run on EC2 (cross-Region, cross-AZ or cross-Account). An IAM role with this policy should be attached (as an EC2 Instance Profile) to the EC2 Instances. 

This policy also includes the `drs:RebindSourceServer` permission. The AWS Replication Agent uses this permission to continue replication after an Amazon EBS Multi-AZ volume failover. If your instances use Amazon EBS Multi-AZ volumes, also attach this policy to the standby instance.

 **Permissions details** 

To view the policy permission details, see [AWSElasticDisasterRecoveryEc2InstancePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSElasticDisasterRecoveryEc2InstancePolicy.html) in the AWS Managed Policy Reference Guide.