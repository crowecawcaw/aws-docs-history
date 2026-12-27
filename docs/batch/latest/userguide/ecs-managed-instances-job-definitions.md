

# Job definitions on Amazon ECS Managed Instances

AWS Batch jobs on Amazon ECS Managed Instances use the `ecsProperties` job definition format with a platform capability of `MANAGED_INSTANCES`. Amazon ECS Managed Instances jobs do not support legacy `containerProperties`.

The following list describes job definition parameters that are specific to or restricted for Amazon ECS Managed Instances jobs.

`platformCapabilities`  
Must be specified as `MANAGED_INSTANCES`.  

```json
"platformCapabilities": [ "MANAGED_INSTANCES" ]
```

`type`  
Must be specified as `container`.  

```json
"type": "container"
```

Parameters in `ecsProperties`    
`networkMode`  
Controls how the task's network is configured. This parameter only applies to Amazon ECS Managed Instances job definitions. This parameter does not apply to Fargate or Amazon EC2 platform job definitions.  
Valid values: `host` \| `awsvpc`  
When not specified, the default is `host`. With `host` mode, the container shares the host instance's network stack directly.  
With `awsvpc` mode, each task gets its own elastic network interface and a primary private IP address. Consider the following when you use `awsvpc` mode:  
+ The task network interface uses the subnets and security groups from the compute environment's `managedInstancesProvider.instanceLaunchTemplate.networkConfiguration`. You don't specify subnets or security groups in the job definition.
+ The task network interface doesn't get a public IPv4 address. Don't specify `assignPublicIp` in `networkConfiguration`. For your tasks to access the internet over IPv4, your subnets need an outbound route through a network address translation (NAT) device, such as a NAT gateway. This also applies when your instances have public IP addresses. Amazon ECS downloads images, retrieves secrets, and uploads logs through the instance's primary network interface, but your application traffic uses the task network interface. For more information about NAT gateways, see [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) in the *Amazon VPC User Guide*.
+ The instance type limits how many tasks can run on an instance, because each task uses its own network interface. ENI trunking can increase the number of tasks that an instance can run. For more information about these instance types, see [Supported instances for increased Amazon ECS container network interfaces](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/eni-trunking-supported-instance-types.html) in the *Amazon Elastic Container Service Developer Guide*.
For more information about `awsvpc` mode on Amazon ECS Managed Instances, see [Allocate a network interface for tasks on Amazon ECS Managed Instances](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/managed-instances-awsvpc-mode.html) in the *Amazon Elastic Container Service Developer Guide*.  
The following example sets the network mode to `awsvpc`:  

```json
"networkMode": "awsvpc"
```  
`runtimePlatform`  
Specifies the operating system family and CPU architecture for the task. This parameter applies to both Fargate and Amazon ECS Managed Instances job definitions. Use this to run jobs on ARM64 (AWS Graviton) instances. The valid value for `operatingSystemFamily` is `LINUX` (default). The valid values for `cpuArchitecture` are `X86_64` and `ARM64`.  

```json
"runtimePlatform": {
  "operatingSystemFamily": "LINUX",
  "cpuArchitecture": "ARM64"
}
```  
`executionRoleArn`  
The IAM role that grants the Amazon ECS container agent permission to make AWS API calls on your behalf, such as pulling container images from Amazon ECR. For more information, see [IAM Roles for Tasks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html) in the *Amazon Elastic Container Service Developer Guide*.

`resourceRequirements`  
Both memory and vCPU requirements must be specified in `resourceRequirements`. Unlike Fargate, Amazon ECS Managed Instances does not restrict which vCPU and memory combinations are valid — you can specify any values that fit within the instance types available to your compute environment. GPU resources are supported.  

```json
"resourceRequirements": [
  {"type": "MEMORY", "value": "8192"},
  {"type": "VCPU", "value": "4"},
  {"type": "GPU", "value": "1"}
]
```

Parameters supported on Amazon ECS Managed Instances but not Fargate  
The following parameters are available for Amazon ECS Managed Instances jobs but are blocked for Fargate:  
+ `privileged` — run the container with elevated privileges on the host instance.
+ `resourceRequirements` type `GPU` — request NVIDIA GPU devices.
+ `linuxParameters.devices` — expose host devices to the container.
+ `linuxParameters.tmpfs` — mount RAM-backed tmpfs filesystems.
+ `ulimits` — set resource limits (nofile, nproc, etc.) on the container.
+ `volumes` with `host.sourcePath` — bind mount host paths into the container.

Parameters not supported on Amazon ECS Managed Instances    
`fargatePlatformConfiguration`  
Not applicable for Amazon ECS Managed Instances jobs.  
Multi-node parallel (MNP) jobs  
Amazon ECS Managed Instances does not support multi-node parallel jobs. Use Amazon EC2 managed compute environments for MNP workloads.

Parameters in `logConfiguration`    
`logDriver`  
Only `awslogs`, `splunk`, and `awsfirelens` are supported for Amazon ECS Managed Instances jobs.