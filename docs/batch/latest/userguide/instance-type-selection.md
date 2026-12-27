

# Instance type selection

In managed compute environments, you list one or more Amazon EC2 instance types and instance families that AWS Batch can launch in the [instanceTypes](https://docs.aws.amazon.com/batch/latest/APIReference/API_ComputeResource.html#Batch-Type-ComputeResource-instanceTypes) parameter of `computeResources`. AWS Batch selects instance types from this list that best fit the jobs in your job queues. For more information about how AWS Batch uses the list, see [Instance type allocation strategies for AWS Batch](allocation-strategies.md).

**Note**  
This section covers managed Amazon EC2 compute environments. For Amazon ECS Managed Instances compute environments, see [Amazon ECS Managed Instances compute environments](ecs_managed_instances.md).

**Topics**
+ [Specify instance types and families](instance-type-selection-specify.md)
+ [Use bare metal instance types](instance-type-selection-metal.md)
+ [Instance type compatibility](instance-type-selection-compat.md)