

# Compute and memory requirements for HealthOmics tasks

HealthOmics runs your private workflow tasks in an omics instance. HealthOmics provides a variety of instance types to accommodate different types of tasks. Each instance type has a fixed memory and vCPU configuration (and fixed GPU configuration for accelerated computing instance types). The cost of using an omics instance varies depending on the instance type. For details, see the [HealthOmics Pricing](https://aws.amazon.com/healthomics/pricing/) page.

For tasks in a workflow, you specify the required memory and vCPUs in the workflow definition file. When a workflow task runs, HealthOmics allocates the smallest omics instance that accommodates the requested memory and vCPUs. For example, if a task needs 64 GiB of memory and 8 vCPUs, HealthOmics selects `omics.r.2xlarge`.

We recommend that you review the instance types and set your requested vCPUs and memory size to match the instance that best meets your needs. The task container uses the number of vCPUs and the memory size that you specify in your workflow definition file, even if the instance type has additional vCPUs and memory. 

The following list contains additional information about vCPU and memory allocation:
+ Container resource allocations are hard limits. If a task runs out of memory or attempts to use additional vCPUs , the task generates an error log and exits.
+ If you don’t specify any compute or memory requirements, HealthOmics selects **omics.c.large** and defaults to a configuration with 1 vCPU and 1 GiB of memory.
+ The minimum configuration that you can request is 1 vCPU and 1 GiB of memory. 
+ If you specify vCPUs, memory, or GPUs that exceeds the supported instance types, HealthOmics throws an error message and the workflow fails validations
+ If you specify fractional units, HealthOmics rounds up to the nearest integer.
+ HealthOmics reserves a small amount of memory (5%) for management and logging agents, so the full memory allocation might not always be available to the application in the task.
+ HealthOmics matches instance types to fit the compute and memory requirements that you specify, and may use a mix of hardware generations. For this reason, there can be some minor variances in task run times for the same task.
+ Each instance type has a default amount of ephemeral storage for `/tmp`, as listed in the tables on this page. Standard, compute-optimized, and memory-optimized instances get 16 GiB when `scratchStorageMode` is `LOCAL`, and you can request more with a `disk` directive. On accelerated-computing instances, ephemeral storage is the local NVMe storage of the instance type, and its size is fixed. For more information, see [Ephemeral storage for HealthOmics workflow tasks](workflows-ephemeral-storage.md).

These topics provide details about the instance types that HealthOmics supports. 

**Topics**
+ [Standard instance types](#workflow-task-standard-instances)
+ [Compute-optimized instances](#workflow-task-compute-optimized-instances)
+ [Memory-optimized instances](#workflow-task-memory-optimized-instances)
+ [Accelerated-computing instances](#workflow-task-accelerated-computing-instances)

**Note**  
 For standard, compute, and memory optimized instances, increase the instance bandwidth size if the instance requires a higher throughput. Amazon EC2 instances with fewer than 16 vCPUs (size 4xl and smaller) can experience throughput bursting. For more information on Amazon EC2 instance throughput, see [Amazon EC2 available instance bandwidth](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network-bandwidth.html#available-instance-bandwidth).

## Standard instance types
<a name="workflow-task-standard-instances"></a>

For standard instance types, the configurations aim for a balance of compute power and memory. 

HealthOmics supports the 32xlarge and 48xlarge instances in these regions: US West (Oregon), US East (N. Virginia), Asia Pacific (Seoul), Asia Pacific (Tokyo), and US East (Ohio).


| Instance | Number of vCPUs | Memory | Default ephemeral storage | 
| --- | --- | --- | --- | 
| omics.m.large | 2 | 8 GiB | 16 GiB | 
| omics.m.xlarge | 4 | 16 GiB | 16 GiB | 
| omics.m.2xlarge | 8 | 32 GiB | 16 GiB | 
| omics.m.4xlarge | 16 | 64 GiB | 16 GiB | 
| omics.m.8xlarge | 32 | 128 GiB | 16 GiB | 
| omics.m.12xlarge | 48 | 192 GiB | 16 GiB | 
| omics.m.16xlarge | 64 | 256 GiB | 16 GiB | 
| omics.m.24xlarge | 96 | 384 GiB | 16 GiB | 
| omics.m.32xlarge | 128 | 512 GiB | 16 GiB | 
| omics.m.48xlarge | 192 | 768 GiB | 16 GiB | 

## Compute-optimized instances
<a name="workflow-task-compute-optimized-instances"></a>

For compute-optimized instance types, the configurations have more compute power and less memory.

HealthOmics supports the 32xlarge and 48xlarge instances in these regions: US West (Oregon), US East (N. Virginia), Asia Pacific (Seoul), Asia Pacific (Tokyo), and US East (Ohio).


| Instance | Number of vCPUs | Memory | Default ephemeral storage | 
| --- | --- | --- | --- | 
| omics.c.large | 2 | 4 GiB | 16 GiB | 
| omics.c.xlarge | 4 | 8 GiB | 16 GiB | 
| omics.c.2xlarge | 8 | 16 GiB | 16 GiB | 
| omics.c.4xlarge | 16 | 32 GiB | 16 GiB | 
| omics.c.8xlarge | 32 | 64 GiB | 16 GiB | 
| omics.c.12xlarge | 48 | 96 GiB | 16 GiB | 
| omics.c.16xlarge | 64 | 128 GiB | 16 GiB | 
| omics.c.24xlarge | 96 | 192 GiB | 16 GiB | 
| omics.c.32xlarge | 128 | 256 GiB | 16 GiB | 
| omics.c.48xlarge | 192 | 384 GiB | 16 GiB | 

## Memory-optimized instances
<a name="workflow-task-memory-optimized-instances"></a>

For memory-optimized instance types, the configurations have less compute power and more memory.

HealthOmics supports the 32xlarge and 48xlarge instances in these regions: US West (Oregon), US East (N. Virginia), Asia Pacific (Seoul), Asia Pacific (Tokyo), and US East (Ohio).


| Instance | Number of vCPUs | Memory | Default ephemeral storage | 
| --- | --- | --- | --- | 
| omics.r.large | 2 | 16 GiB | 16 GiB | 
| omics.r.xlarge | 4 | 32 GiB | 16 GiB | 
| omics.r.2xlarge | 8 | 64 GiB | 16 GiB | 
| omics.r.4xlarge | 16 | 128 GiB | 16 GiB | 
| omics.r.8xlarge | 32 | 256 GiB | 16 GiB | 
| omics.r.12xlarge | 48 | 384 GiB | 16 GiB | 
| omics.r.16xlarge | 64 | 512 GiB | 16 GiB | 
| omics.r.24xlarge | 96 | 768 GiB | 16 GiB | 
| omics.r.32xlarge | 128 | 1,024 GiB | 16 GiB | 
| omics.r.48xlarge | 192 | 1,536 GiB | 16 GiB | 

## Accelerated-computing instances
<a name="workflow-task-accelerated-computing-instances"></a>

You can optionally specify GPU resources for each task in a workflow, so that HealthOmics allocates an accelerated-computing instance for the task. For information on how to specify the GPU information in the workflow definition file, see [Task accelerators in a HealthOmics workflow definition](task-accelerators.md).

If you specify a task accelerator that supports multiple instance types, HealthOmics selects the instance type based on availability. If more than one instance types are available, HealthOmics gives preference to the lower cost instance. The exception is for the nvidia-t4-a10g-l4 task accelerator which gives preference to the latest generation instance available in your region.

G4 instances aren't supported in the Israel (Tel Aviv) Region. G5 instances aren't supported in the Asia Pacific (Singapore) Region. 



**Topics**
+ [G7 and G7e instance types](#workflow-task-accelerated-accelerated-g7)
+ [G6 and G6e instance types](#workflow-task-accelerated-accelerated-g6)
+ [G4 and G5 instances](#workflow-task-accelerated-accelerated-g45)

### G7 and G7e instance types
<a name="workflow-task-accelerated-accelerated-g7"></a>

HealthOmics supports the following G7 accelerated-computing instance configurations. All omics.g7 instances use NVIDIA RTX PRO 4500 Blackwell Server Edition GPUs.

HealthOmics supports the G7 instances in these AWS Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Europe (London), and Europe (Frankfurt). HealthOmics supports the G7e instances in these Regions: US East (N. Virginia), US East (Ohio), and US West (Oregon).

G7 and G7e GPUs use the NVIDIA Blackwell architecture (compute capability 12.0). Use container images built with CUDA 12.8 or later that include kernels for this architecture. Images built only for earlier GPU architectures fail on these instances, for example with the error `no kernel image is available for execution on the device`.


| Instance | Number of vCPUs | Memory | Number of GPUs | GPU memory | Ephemeral storage | 
| --- | --- | --- | --- | --- | --- | 
| omics.g7.2xlarge | 8 | 32 GiB | 1 | 32 GiB | 440 GB | 
| omics.g7.4xlarge | 16 | 64 GiB | 1 | 32 GiB | 875 GB | 
| omics.g7.8xlarge | 32 | 128 GiB | 1 | 32 GiB | 930 GB | 
| omics.g7.12xlarge | 48 | 192 GiB | 2 | 64 GiB | 1,900 GB | 
| omics.g7.24xlarge | 96 | 384 GiB | 4 | 128 GiB | 3,800 GB | 

All omics.g7e instances use NVIDIA RTX PRO 6000 Blackwell Server Edition GPUs.


| Instance | Number of vCPUs | Memory | Number of GPUs | GPU memory | Ephemeral storage | 
| --- | --- | --- | --- | --- | --- | 
| omics.g7e.2xlarge | 8 | 64 GiB | 1 | 96 GiB | 1,900 GB | 
| omics.g7e.4xlarge | 16 | 128 GiB | 1 | 96 GiB | 1,900 GB | 
| omics.g7e.8xlarge | 32 | 256 GiB | 1 | 96 GiB | 1,900 GB | 
| omics.g7e.12xlarge | 48 | 512 GiB | 2 | 192 GiB | 3,800 GB | 
| omics.g7e.24xlarge | 96 | 1,024 GiB | 4 | 384 GiB | 7,600 GB | 

### G6 and G6e instance types
<a name="workflow-task-accelerated-accelerated-g6"></a>

HealthOmics supports the following G6 accelerated-computing instance configurations. All omics.g6 instances use Nvidia L4 GPUs.

HealthOmics supports the G6 and G6e instances in these regions: US West (Oregon), US East (N. Virginia), Asia Pacific (Seoul), Asia Pacific (Tokyo), and US East (Ohio).


| Instance | Number of vCPUs | Memory | Number of GPUs | GPU memory | Ephemeral storage | 
| --- | --- | --- | --- | --- | --- | 
| omics.g6.xlarge | 4 | 16 GiB | 1 | 24 GiB | 250 GB | 
| omics.g6.2xlarge | 8 | 32 GiB | 1 | 24 GiB | 450 GB | 
| omics.g6.4xlarge | 16 | 64 GiB | 1 | 24 GiB | 600 GB | 
| omics.g6.8xlarge | 32 | 128 GiB | 1 | 24 GiB | 900 GB | 
| omics.g6.12xlarge | 48 | 192 GiB | 4 | 96 GiB | 3,760 GB | 
| omics.g6.16xlarge | 64 | 256 GiB | 1 | 24 GiB | 1,880 GB | 
| omics.g6.24xlarge | 96 | 384 GiB | 4 | 96 GiB | 3,760 GB | 

All omics.g6e instances use Nvidia L40s GPUs.


| Instance | Number of vCPUs | Memory | Number of GPUs | GPU memory | Ephemeral storage | 
| --- | --- | --- | --- | --- | --- | 
| omics.g6e.xlarge | 4 | 32 GiB | 1 | 48 GiB | 250 GB | 
| omics.g6e.2xlarge | 8 | 64 GiB | 1 | 48 GiB | 450 GB | 
| omics.g6e.4xlarge | 16 | 128 GiB | 1 | 48 GiB | 600 GB | 
| omics.g6e.8xlarge | 32 | 256 GiB | 1 | 48 GiB | 900 GB | 
| omics.g6e.12xlarge | 48 | 384 GiB | 4 | 192 GiB | 3,800 GB | 
| omics.g6e.16xlarge | 64 | 512 GiB | 1 | 48 GiB | 1,900 GB | 
| omics.g6e.24xlarge | 96 | 768 GiB | 4 | 192 GiB | 3,800 GB | 

### G4 and G5 instances
<a name="workflow-task-accelerated-accelerated-g45"></a>

HealthOmics supports the following G4 and G5 accelerated-computing instance configurations. 

All omics.g5 instances use Nvidia Tesla A10G GPUs.


| Instance | Number of vCPUs | Memory | Number of GPUs | GPU memory | Ephemeral storage | 
| --- | --- | --- | --- | --- | --- | 
| omics.g5.xlarge | 4 | 16 GiB | 1 | 24 GiB | 250 GB | 
| omics.g5.2xlarge | 8 | 32 GiB | 1 | 24 GiB | 450 GB | 
| omics.g5.4xlarge | 16 | 64 GiB | 1 | 24 GiB | 600 GB | 
| omics.g5.8xlarge | 32 | 128 GiB | 1 | 24 GiB | 900 GB | 
| omics.g5.12xlarge | 48 | 192 GiB | 4 | 96 GiB | 3,800 GB | 
| omics.g5.16xlarge | 64 | 256 GiB | 1 | 24 GiB | 1,900 GB | 
| omics.g5.24xlarge | 96 | 384 GiB | 4 | 96 GiB | 3,800 GB | 

All omics.g4dn instances use Nvidia Tesla T4 GPUs.


| Instance | Number of vCPUs | Memory | Number of GPUs | GPU memory | Ephemeral storage | 
| --- | --- | --- | --- | --- | --- | 
| omics.g4dn.xlarge | 4 | 16 GiB | 1 | 16 GiB | 125 GB | 
| omics.g4dn.2xlarge | 8 | 32 GiB | 1 | 16 GiB | 225 GB | 
| omics.g4dn.4xlarge | 16 | 64 GiB | 1 | 16 GiB | 225 GB | 
| omics.g4dn.8xlarge | 32 | 128 GiB | 1 | 16 GiB | 900 GB | 
| omics.g4dn.12xlarge | 48 | 192 GiB | 4 | 64 GiB | 900 GB | 
| omics.g4dn.16xlarge | 64 | 256 GiB | 1 | 16 GiB | 900 GB | 