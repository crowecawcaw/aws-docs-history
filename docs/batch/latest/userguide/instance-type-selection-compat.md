

# Instance type compatibility

Check that the instance types you list work with your *AMI*, architecture, subnets, and Capacity Reservations. Check the following considerations before you create or update a compute environment.

AMI and operating system  
Use an AMI that supports the architecture and GPUs of your instance types. Instance types built on the AWS Nitro System use the Elastic Network Adapter (ENA) for enhanced networking. They also expose storage volumes as NVMe block devices. Check that a custom AMI meets the [Nitro instance requirements](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html#nitro-requirements) in the *Amazon EC2 Instance Types* guide. For more information, see [EC2 configurations](ec2-configurations.md), [AMI selection order](ami-selection-order.md), and [Use a GPU workload AMI](batch-gpu-ami.md).

CPU architecture  
For Linux instances with AWS Graviton processors, use an AMI with 64-bit ARM architecture. Choose an AMI that matches the architecture of your instance types. For more information, see [Nitro instance requirements](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html#nitro-requirements) in the *Amazon EC2 Instance Types* guide and [Tutorial: Create a managed compute environment using Amazon EC2 resources](create-compute-environment-managed-ec2.md).

Subnets and Availability Zones  
Amazon EC2 does not offer every instance type in every Availability Zone. Choose subnets in Availability Zones that offer your instance types. To list the instance types that an Availability Zone offers, use the [describe-instance-type-offerings](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-type-offerings.html) command. For more information, see [Find an Amazon EC2 instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-discovery.html) in the *Amazon EC2 User Guide* and [Jobs stuck in RUNNABLE due to misconfiguration](job_stuck_in_runnable_misconfiguration.md).

On-Demand Capacity Reservations  
An open Capacity Reservation applies to compute environment instances that have the same instance type, platform, Availability Zone, and tenancy as the reservation. A targeted Capacity Reservation also requires that the instance explicitly targets the reservation. To use a targeted Capacity Reservation, specify the reservation or a Capacity Reservation resource group in the launch template for your compute environment. For more information, see [Create a Capacity Reservation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-reservations-using.html) in the *Amazon EC2 User Guide* and [Use Amazon EC2 launch templates with AWS Batch](launch-templates.md).

Size and quotas  
Amazon EC2 quotas limit the number of vCPUs that you can provision for On-Demand Instances in an AWS Region. A launch that exceeds a quota fails. Compare the vCPUs of the instance types that you list with your quotas. For more information, see [Amazon EC2 service quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-resource-limits.html) in the *Amazon EC2 User Guide* and [Amazon EC2 instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html) in the *Amazon EC2 Instance Types* guide.

Launch time  
In most cases, a bare metal instance can take up to 20 minutes or more to become available over the network. This time starts when the instance enters the running state. For more information, see [Bare metal instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html) in the *Amazon EC2 Instance Types* guide.

Networking features  
Support for Elastic Fabric Adapter (EFA) depends on the instance type. For more information, see [Elastic Fabric Adapter](efa.md) and [Supported instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html#efa-instance-types) in the *Amazon EC2 User Guide*.

For more information about launch templates, allocation strategies, multi-node parallel jobs, and Spot Instances, see [Use Amazon EC2 launch templates with AWS Batch](launch-templates.md), [Instance type allocation strategies for AWS Batch](allocation-strategies.md), [Compute environment considerations for MNP with AWS Batch](mnp-ce.md), and [Tutorial: Create a managed compute environment using Amazon EC2 resources](create-compute-environment-managed-ec2.md).