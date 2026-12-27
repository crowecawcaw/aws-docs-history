

# Example – Create and update a compute environment with bare metal instance types

The following request creates a managed compute environment. The compute environment can launch the virtualized instance types of the `c5` family and the `c5.metal` bare metal instance type. For more information about the request, see [CreateComputeEnvironment](https://docs.aws.amazon.com/batch/latest/APIReference/API_CreateComputeEnvironment.html) in the *AWS Batch API Reference*. Replace the placeholder values with your own.

```json
{
     "computeEnvironmentName": "{{my-metal-ce}}",
     "type": "MANAGED",
     "state": "ENABLED",
     "computeResources": {
         "type": "EC2",
         "allocationStrategy": "BEST_FIT_PROGRESSIVE",
         "minvCpus": 0,
         "maxvCpus": 384,
         "instanceTypes": ["c5", "c5.metal"],
         "subnets": ["{{subnet-a1b2c3d4}}"],
         "securityGroupIds": ["{{sg-a1b2c3d4}}"],
         "instanceRole": "arn:aws:iam::{{111122223333}}:instance-profile/{{ecsInstanceRole}}"
     }
 }
```

{{my-metal-ce}}  
The name of your compute environment.

{{subnet-a1b2c3d4}}  
The ID of a subnet in an Availability Zone that offers your instance types.

{{sg-a1b2c3d4}}  
The ID of a security group for your instances.

{{111122223333}}  
Your AWS account ID.

{{ecsInstanceRole}}  
The name of the instance profile for your Amazon ECS container instances.

The response contains the name and ARN of the compute environment.

```json
{
     "computeEnvironmentName": "my-metal-ce",
     "computeEnvironmentArn": "arn:aws:batch:us-east-1:111122223333:compute-environment/my-metal-ce"
 }
```

The following command changes the instance types of an existing compute environment. Changing `instanceTypes` starts an infrastructure update. For more information about infrastructure updates, see [Perform infrastructure updates](infrastructure-updates.md). Replace {{my-metal-ce}} with your compute environment name.

```sh
$ aws batch update-compute-environment \
     --compute-environment {{my-metal-ce}} \
     --compute-resources instanceTypes=c5,c5.metal
```

To use bare metal instance types, follow these recommendations:

1. List bare metal instance types by name, either on their own or together with their instance family, as in the preceding examples.

1. Before you list a bare metal instance type, check that your subnets are in Availability Zones that offer it. For more information about Availability Zone checks, see [Instance type compatibility](instance-type-selection-compat.md).