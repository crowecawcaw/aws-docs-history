

# Fault actions and parameters

Each fault action in a custom test template is an AWS FIS action. For a description of each action and its parameters, see [AWS FIS actions reference](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html).

Each action has a name that is unique in the template. The name can be up to 64 characters and can't contain spaces. Other actions use this name to start after it. Each AWS FIS action can appear only once in a template, except `aws:fis:wait`. An action can have up to 60 parameters.

**Targets are chosen for you**

You don't choose targets for an action. Each AWS FIS action targets one resource type, so choosing the action chooses the type. At the start of each run, the action targets every resource of that type that the next generation of Resilience Hub discovered in your service, in the Region being impaired. For Single AZ tests, the action targets only the resources in the chosen Availability Zone. If an action has no matching resources in your service, it's skipped.

**Supported fault actions for each test boundary**

Custom test templates support only the AWS FIS actions in the following table. The table shows which test boundaries each action is available for in the console. The console shows only the actions for the test boundary you chose.

With the API, the next generation of Resilience Hub rejects a Single AZ template that contains an action it can't scope to one Availability Zone.


| Fault action | Single AZ | Single Region | Multi-Region | 
| --- | --- | --- | --- | 
| aws:dynamodb:global-table-pause-replication | No | Yes | Yes | 
| aws:ebs:pause-volume-io | Yes | No | No | 
| aws:ebs:volume-io-latency | Yes | No | No | 
| aws:ec2:asg-insufficient-instance-capacity-error | Yes | No | No | 
| aws:ec2:reboot-instances | Yes | Yes | Yes | 
| aws:ec2:stop-instances | Yes | Yes | Yes | 
| aws:ec2:terminate-instances | Yes | Yes | Yes | 
| aws:ecs:stop-task | No | Yes | Yes | 
| aws:ecs:task-cpu-stress | No | Yes | Yes | 
| aws:ecs:task-io-stress | No | Yes | Yes | 
| aws:ecs:task-kill-process | No | Yes | Yes | 
| aws:ecs:task-network-blackhole-port | No | Yes | Yes | 
| aws:ecs:task-network-latency | No | Yes | Yes | 
| aws:ecs:task-network-packet-loss | No | Yes | Yes | 
| aws:elasticache:replicationgroup-interrupt-az-power | Yes | No | No | 
| aws:fis:inject-api-internal-error | No | Yes | Yes | 
| aws:fis:inject-api-throttle-error | No | Yes | Yes | 
| aws:fis:inject-api-unavailable-error | No | Yes | Yes | 
| aws:fis:wait | Yes | Yes | Yes | 
| aws:memorydb:multi-region-cluster-pause-replication | No | Yes | Yes | 
| aws:network:disrupt-vpc-endpoint | No | Yes | Yes | 
| aws:network:transit-gateway-disrupt-cross-region-connectivity | No | No | Yes | 
| aws:rds:failover-db-cluster | Yes | Yes | Yes | 
| aws:s3:bucket-pause-replication | No | No | Yes | 
| aws:ssm:send-command | Yes | Yes | Yes | 
| aws:ssm:start-automation-execution | Yes | Yes | Yes | 

The test boundary decides where an action can run:
+ Single AZ needs an action that the next generation of Resilience Hub can scope to one Availability Zone, such as actions on Amazon EC2 instances, Amazon EBS volumes, Amazon RDS clusters, and ElastiCache replication groups.
+ Actions that need an Availability Zone parameter, such as `aws:ebs:pause-volume-io`, are available only for Single AZ.
+ Actions that need a destination Region, such as `aws:s3:bucket-pause-replication`, are available only for Multi-Region.

Other AWS FIS actions aren't supported in custom test templates. The following lists the actions that you might expect to use, and why they aren't supported:
+ Actions that target Amazon EKS pods aren't supported, such as `aws:eks:pod-delete` and `aws:eks:pod-cpu-stress`, because they need a separate action for each cluster and namespace, and a custom test template defines each action only once.
+ Actions that target subnets aren't supported, such as `aws:network:disrupt-connectivity` and `aws:network:route-table-disrupt-cross-region-connectivity`, because they need a separate action for each VPC, and a custom test template defines each action only once.
+ Actions that the next generation of Resilience Hub can't scope to a test boundary aren't supported, such as `aws:arc:start-zonal-autoshift` and `aws:ec2:api-insufficient-instance-capacity-error`.
+ Actions that aren't available for custom test templates aren't supported, such as `aws:cloudwatch:assert-alarm-state` and `aws:rds:reboot-db-instances`.

**Parameters**

You write each action's parameters in the template, using the parameter names that the AWS FIS action accepts. Every test created from the template uses the same values, so the template works the same way for every service. Keep the following in mind:
+ **Durations are in whole minutes.** Set each action's duration as a number of minutes, such as `10`, up to 720 minutes (12 hours). Most actions take their duration in the `duration` parameter. The following actions use a different parameter:
  + `aws:ec2:stop-instances` – `startInstancesAfterDuration`
  + `aws:ssm:start-automation-execution` – `maxDuration`
+ **Don't set the Region or Availability Zone.** The template doesn't name a location, so it can be used by services in any Region. If you set the `region` parameter or an Availability Zone parameter, the next generation of Resilience Hub removes it. At the start of each run, it fills these parameters in from the test's location: the Availability Zone for Single AZ tests, and the recovery Region for actions that take a `region` parameter in Multi-Region tests.

**SSM documents**

The `aws:ssm:send-command` and `aws:ssm:start-automation-execution` actions run an SSM document. Set the document in the `documentIdentifier` parameter, not `documentArn`:
+ **AWS FIS documents** – For `aws:ssm:send-command`, enter the name of an AWS FIS document, such as `AWSFIS-Run-CPU-Stress`. AWS FIS documents exist in every Region, and each run uses the default version of the document in the Region where the test runs. You can't set `documentVersion` for an AWS FIS document. To pin a version, copy the document into your account and use your copy.
+ **Your own documents** – Enter the document ARN. You can set `documentVersion`. The document must be in the same Region as the test. If it isn't, the next generation of Resilience Hub rejects the test when you create or update it. A document owned by another account must be shared with the account that runs the test.

In the console, you can choose a document from a list or enter its ARN. After you choose a document, the console shows a field for each of the document's parameters, applies the document's default values, and checks the type of each value. Optional parameters are grouped under **Optional document parameters**.

The `aws:ssm:start-automation-execution` action runs only in the account that runs the test, even in a multi-account test. If the runbook needs to act in another account, it must assume a role in that account itself.