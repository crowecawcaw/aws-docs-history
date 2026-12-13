

# Elastic Fabric Adapter for AI/ML and HPC workloads on Amazon EC2

An Elastic Fabric Adapter (EFA) is a network device that you can attach to your Amazon EC2 instance to accelerate Artificial Intelligence (AI), Machine Learning (ML), and High Performance Computing (HPC) applications. EFA enables you to achieve the application performance of an on-premises AI/ML or HPC cluster, with the scalability, flexibility, and elasticity provided by the AWS Cloud.

EFA provides lower and more consistent latency and higher throughput for cloud-based AI, ML, and HPC workloads. It enhances the performance of inter-instance communication that is critical for scaling AI/ML and HPC applications. It is optimized to work on the existing AWS network infrastructure and it can scale depending on application requirements.

EFA integrates with Libfabric, and it supports NVIDIA Collective Communications Library (NCCL), NVIDIA Inference Xfer Library (NIXL), and Expert Parallelism (EP) library for AI and ML applications, and Open MPI 4.1 and later and Intel MPI 2019 Update 5 and later for HPC applications. NCCL and MPI integrate with Libfabric 1.7.0 and later. NIXL integrates with Libfabric 1.21.0 and later.

EFA supports RDMA (Remote Direct Memory Access) write on most supported instance types that have Nitro version 4 and later. RDMA read is supported on all instances with Nitro version 4 and later. Accelerator Data Transfer (ADT) and Accelerator Command Initiation (ACI) are available on select Nitro v4 and later instances. ADT enables direct memory access between the EFA device and an accelerator — referred to as GPUDirect RDMA on NVIDIA GPU instances and Neuron Direct RDMA on AWS Trainium instances (via the AWS Neuron SDK). ACI enables the accelerator to initiate transfers directly — referred to as GPUDirect Async (GDA) on NVIDIA GPU instances — and is currently supported on select NVIDIA GPU instances. For more information, see [Supported instance types](#efa-instance-types).

**Topics**
+ [EFA basics](#efa-basics)
+ [Supported interfaces and libraries](#efa-mpi)
+ [Supported instance types](#efa-instance-types)
+ [Supported operating systems](#efa-os)
+ [EFA limitations](#efa-limits)
+ [EFA pricing](#efa-pricing)
+ [Get started with EFA and MPI](efa-start.md)
+ [Get started with EFA and NCCL](efa-start-nccl.md)
+ [Get started with EFA and NIXL](efa-start-nixl.md)
+ [Maximize network bandwidth](efa-acc-inst-types.md)
+ [Install EFA in container](efa-installer-containers.md)
+ [Create and attach an EFA](create-efa.md)
+ [Detach and delete an EFA](detach-efa.md)
+ [Monitor an EFA](efa-working-monitor.md)
+ [Verify the EFA installer](efa-verify.md)
+ [Release notes](efa-changelog.md)

## EFA basics
<a name="efa-basics"></a>

An EFA device can be attached to an EC2 instance in two ways:

1. Using a traditional EFA interface, also called EFA with ENA, which creates both an EFA device and an ENA device.

1. Using an EFA-only interface, which creates just the EFA device.

The EFA device provides capabilities like built-in OS-bypass and congestion control through the Scalable Reliable Datagram (SRD) protocol. The EFA device features enable low-latency, reliable transport functionality that allows EFA interface to provide better application performance for HPC and ML applications on Amazon EC2. While the ENA device offers traditional IP networking. For guidance on which instance configuration to use based on your use case, see [Maximize network bandwidth](efa-acc-inst-types.md).

![Contrasting a traditional HPC software stack with one that uses an EFA.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/images/efa_stack.png)


Traditionally, AI/ML applications use NCCL and NIXL (for disaggregated inference). HPC applications use the Message Passing Interface (MPI) to interface with the system's network transport. In the AWS cloud, this has meant that applications interface with NCCL, NIXL, or MPI, which then uses the operating system's TCP/IP stack and the ENA device driver to enable network communication between instances.

With a traditional EFA (EFA with ENA) or EFA-only interface, AI/ML applications use NCCL and NIXL (for disaggregated inference). HPC applications use MPI, to interface directly with the Libfabric API. The Libfabric API bypasses the operating system kernel and communicates directly with the EFA device to put packets on the network. This reduces overhead and enables AI/ML and HPC applications to run more efficiently.

**Note**  
Libfabric is a core component of the OpenFabrics Interfaces (OFI) framework, which defines and exports the user-space API of OFI. For more information, see the [Libfabric OpenFabrics](https://ofiwg.github.io/libfabric/) website.

### Differences between ENA, EFA, and EFA-only network interfaces
<a name="efa-differences"></a>

Amazon EC2 provides two types of network interfaces:
+ **ENA** interfaces provide all of the traditional IP networking and routing features that are required to support IP networking for a VPC. For more information, see [Enable enhanced networking with ENA on your EC2 instances](enhanced-networking-ena.md).
+ **EFA** (EFA with ENA) interfaces provide both the ENA device for IP networking and the EFA device for low-latency, high-throughput communication.
+ **EFA-only** interfaces support only the EFA device capabilities, without the ENA device for traditional IP networking.

The following table provides a comparison of ENA, EFA, and EFA-only network interfaces.


|  | ENA | EFA (EFA with ENA) | EFA-only | 
| --- | --- | --- | --- | 
| Supports IP networking functionality | Yes | Yes | No | 
| Can be assigned IPv4 or IPv6 addresses | Yes | Yes | No | 
| Can be used as primary network interface for instance | Yes | Yes | No | 
| Counts towards ENI attachment limit for instance | Yes | Yes | Yes | 
| Instance type support | Supported on all Nitro-based instances types | [Supported instance types](#efa-instance-types) | [Supported instance types](#efa-instance-types) | 
| Parameter naming in EC2 APIs | interface | efa | efa-only | 
| Field naming in EC2 console | No selection | EFA with ENA | EFA-only | 

## Supported interfaces and libraries
<a name="efa-mpi"></a>

EFAs support the following interfaces and libraries:
+ Open MPI 4.1 and later
+ Intel MPI 2019 Update 5 and later
+ NVIDIA Collective Communications Library (NCCL) 2.4.2 and later
+ NVIDIA Inference Xfer Library (NIXL) 1.0.0 and later
+ [DeepEP v2](https://github.com/amazon-contributing/DeepEP)
+ AWS Neuron SDK version 2.3 and later

## Supported instance types
<a name="efa-instance-types"></a>

All of the following instance types support EFA. Additionally, the tables indicate RDMA read, RDMA write, Accelerator Data Transfer (ADT), and Accelerator Command Initiation (ACI) support for the instance types.

------
#### [ Nitro v7 (EFA v5) ]


<table>
<thead>
  <tr><th>Instance type</th><th>RDMA read support</th><th>RDMA write support</th><th>Accelerator Data Transfer (ADT)</th><th>Accelerator Command Initiation (ACI)</th></tr>
</thead>
<tbody>
  <tr><th colspan="5">Accelerated Computing</th></tr>
  <tr><td>p7-verarubin.88xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>p7n-verarubin.88xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
</tbody>
</table>


------
#### [ Nitro v6 (EFA v4) ]


<table>
<thead>
  <tr><th>Instance type</th><th>RDMA read support</th><th>RDMA write support</th><th>Accelerator Data Transfer (ADT)</th><th>Accelerator Command Initiation (ACI)</th></tr>
</thead>
<tbody>
  <tr><th colspan="5">General Purpose</th></tr>
  <tr><td>m8a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8a.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8azn.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8azn.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gb.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gb.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gb.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gb.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gb.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gn.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gn.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gn.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gn.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gn.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8i.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8i.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8i.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8i.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8id.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8id.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8id.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8id.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8in.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8in.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8in.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8in.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8idn.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8idn.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8idn.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8idn.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8ib.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8ib.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8ib.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8ib.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8idb.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8idb.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8idb.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8idb.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m9g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m9g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m9gd.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m9gd.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Compute Optimized</th></tr>
  <tr><td>c8a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8a.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gb.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gb.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gb.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gb.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gb.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gn.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gn.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gn.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gn.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gn.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8i.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8i.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8i.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8i.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8id.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8id.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8id.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8id.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8in.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8in.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8in.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8in.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8ib.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8ib.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8ib.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8ib.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c9g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c9g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c9gd.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c9gd.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Memory Optimized</th></tr>
  <tr><td>r8a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8a.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gb.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gb.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gb.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gb.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gb.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gn.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gn.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gn.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gn.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gn.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8i.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8i.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8i.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8i.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8id.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8id.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8id.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8id.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8in.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8in.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8in.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8in.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8idn.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8idn.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8idn.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8idn.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8ib.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8ib.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8ib.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8ib.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8idb.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8idb.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8idb.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8idb.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r9g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r9g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r9gd.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r9gd.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>u8inh-48tb.516xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>x8aedz.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8aedz.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8i.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8i.64xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8i.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8i.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8i.metal-96xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x9g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x9g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x9gd.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x9gd.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Storage Optimized</th></tr>
  <tr><td>i8ge.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i8ge.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i9g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i9g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i9ge.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i9ge.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Accelerated Computing</th></tr>
  <tr><td>g7.8xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>g7.12xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>g7.24xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>g7.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>g7e.8xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g7e.12xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>g7e.24xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>g7e.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>p6-b200.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>p6-b300.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>p6e-gb200.36xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><td>p7-rubin.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>trn3.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">High Performance Computing</th></tr>
  <tr><td>hpc8a.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
</tbody>
</table>


------
#### [ Nitro v5 (EFA v3) ]


<table>
<thead>
  <tr><th>Instance type</th><th>RDMA read support</th><th>RDMA write support</th><th>Accelerator Data Transfer (ADT)</th><th>Accelerator Command Initiation (ACI)</th></tr>
</thead>
<tbody>
  <tr><th colspan="5">General Purpose</th></tr>
  <tr><td>m8g.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8g.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gd.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gd.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gd.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m8gd.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Compute Optimized</th></tr>
  <tr><td>c7gn.16xlarge</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>c7gn.metal</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>c8g.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8g.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gd.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gd.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gd.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c8gd.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Memory Optimized</th></tr>
  <tr><td>r8g.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8g.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gd.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gd.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gd.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r8gd.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8g.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8g.metal-24xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x8g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Storage Optimized</th></tr>
  <tr><td>i7ie.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i7ie.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i8g.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i8g.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Accelerated Computing</th></tr>
  <tr><td>p5en.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
  <tr><td>trn2.3xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><td>trn2.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><td>trn2u.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><th colspan="5">High Performance Computing</th></tr>
  <tr><td>hpc7g.4xlarge</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>hpc7g.8xlarge</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>hpc7g.16xlarge</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
</tbody>
</table>


------
#### [ Nitro v4 (EFA v2) ]


<table>
<thead>
  <tr><th>Instance type</th><th>RDMA read support</th><th>RDMA write support</th><th>Accelerator Data Transfer (ADT)</th><th>Accelerator Command Initiation (ACI)</th></tr>
</thead>
<tbody>
  <tr><th colspan="5">General Purpose</th></tr>
  <tr><td>m6a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6a.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6i.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6i.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6id.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6id.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6idn.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6idn.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6in.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m6in.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m7a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m7a.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m7g.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m7g.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m7gd.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m7gd.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m7i.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>m7i.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Compute Optimized</th></tr>
  <tr><td>c6a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c6a.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c6gn.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c6i.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c6i.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c6id.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c6id.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c6in.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c6in.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c7a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c7a.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c7g.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c7g.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c7gd.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c7gd.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c7i.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>c7i.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Memory Optimized</th></tr>
  <tr><td>r6a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6a.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6i.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6i.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6id.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6id.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6idn.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6idn.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6in.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r6in.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7a.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7g.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7g.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7gd.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7gd.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7i.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7i.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7iz.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>r7iz.metal-32xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>u7i-6tb.112xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>u7i-8tb.112xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>u7i-12tb.224xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>u7in-16tb.224xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>u7in-24tb.224xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>u7in-32tb.224xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>u7inh-32tb.480xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x2idn.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x2idn.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x2iedn.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>x2iedn.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Storage Optimized</th></tr>
  <tr><td>i4g.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i4i.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i4i.metal</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i7i.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i7i.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>i7i.metal-48xl</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>im4gn.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Accelerated Computing</th></tr>
  <tr><td>f2.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6.8xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6.12xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6e.8xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6e.12xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6e.16xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6e.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>g6e.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>gr6.8xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>p5.4xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>p5.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><td>p5e.48xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><td>trn1.32xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><td>trn1n.32xlarge</td><td>Yes</td><td>Yes</td><td>Yes</td><td>No</td></tr>
  <tr><th colspan="5">High Performance Computing</th></tr>
  <tr><td>hpc6a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>hpc6id.32xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>hpc7a.12xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>hpc7a.24xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>hpc7a.48xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>hpc7a.96xlarge</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td></tr>
</tbody>
</table>


------
#### [ Nitro v3 (EFA v1) ]


<table>
<thead>
  <tr><th>Instance type</th><th>RDMA read support</th><th>RDMA write support</th><th>Accelerator Data Transfer (ADT)</th><th>Accelerator Command Initiation (ACI)</th></tr>
</thead>
<tbody>
  <tr><th colspan="5">General Purpose</th></tr>
  <tr><td>m5dn.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>m5dn.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>m5n.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>m5n.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>m5zn.12xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>m5zn.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Compute Optimized</th></tr>
  <tr><td>c5n.9xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>c5n.18xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>c5n.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Memory Optimized</th></tr>
  <tr><td>r5dn.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>r5dn.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>r5n.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>r5n.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>x2iezn.12xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>x2iezn.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Storage Optimized</th></tr>
  <tr><td>i3en.12xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>i3en.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>i3en.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Accelerated Computing</th></tr>
  <tr><td>dl2q.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g4dn.8xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g4dn.12xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g4dn.16xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g4dn.metal</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g5.8xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g5.12xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g5.16xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g5.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>g5.48xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>inf1.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>p3dn.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>p4d.24xlarge</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>p4de.24xlarge</td><td>Yes</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><td>vt1.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
  <tr><th colspan="5">Previous Generation</th></tr>
  <tr><td>p3dn.24xlarge</td><td>No</td><td>No</td><td>No</td><td>No</td></tr>
</tbody>
</table>


------

**To see the available instance types that support EFAs in a specific Region**  
The available instance types vary by Region. To see the available instance types that support EFAs in a Region, use the [describe-instance-types](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-types.html) command with the `--region` parameter. Include the `--filters` parameter to scope the results to the instance types that support EFA and the `--query` parameter to scope the output to the value of `InstanceType`.

```bash
aws ec2 describe-instance-types \
    --region {{us-east-1}}  \
    --filters Name=network-info.efa-supported,Values=true \
    --query "InstanceTypes[*].[InstanceType]"  \
    --output text | sort
```

## Supported operating systems
<a name="efa-os"></a>

Operating system support differs depending on the processor type. The following table shows the supported operating systems.


| Operating system | Intel/AMD (`x86_64`) instance types | AWS Graviton (`arm64`) instance types | 
| --- | --- | --- | 
| Amazon Linux 2023 | ✓ | ✓ | 
| RHEL 8, 9, and 10 | ✓ | ✓ | 
| Debian 12 and 13 | ✓ | ✓ | 
| Rocky Linux 8 and 9 | ✓ | ✓ | 
| Ubuntu 22.04, 24.04, and 26.04 | ✓ | ✓ | 
| SUSE Linux Enterprise 15 SP2 and later | ✓ | ✓ | 

**Note**  
Some of the listed operating systems might not be supported with Intel MPI. If you are using Intel MPI, refer to the [ Intel MPI documentation](https://www.intel.com/content/www/us/en/developer/articles/system-requirements/mpi-library-system-requirements.html) to verify support for your operating system.

## EFA limitations
<a name="efa-limits"></a>

EFAs have the following limitations:
+ RDMA write is not supported with all instance types. For more information, see [Supported instance types](#efa-instance-types).
+ EFA traffic<sup>1</sup> between P4d/P4de/DL1 instances and other instance types is currently not supported.
+ [Instance types that support multiple network cards](using-eni.md#network-cards) can be configured with one EFA per network card. All other supported instance types support only one EFA per instance.
+ `c7g.16xlarge`, `m7g.16xlarge`, and `r7g.16xlarge` Dedicated Instances and Dedicated Hosts are not supported when an EFA is attached.
+ EFA traffic<sup>1</sup> can't cross Availability Zones or VPCs. This does not apply to normal IP traffic from the ENA device of an EFA interface.
+ EFA traffic<sup>1</sup> is not routable. Normal IP traffic from the ENA device of an EFA interface remains routable.
+ EFA is not supported on AWS Outposts.
+ The EFA device of an EFA (EFA with ENA) interface is supported on Windows instances only for AWS Cloud Digital Interface Software Development Kit (AWS CDI SDK) based applications. If you attach an EFA (EFA with ENA) interface to a Windows instance for non-CDI SDK based applications, it functions as an ENA interface, without the added EFA device capabilities. The EFA-only interface is not supported by AWS CDI based applications on Windows or Linux. For more information, see the [AWS Cloud Digital Interface Software Development Kit (AWS CDI SDK) User Guide](https://docs.aws.amazon.com/CDI-SDK/latest/ug/what-is.html).

<sup>1</sup>*EFA traffic* refers to the traffic transmitted through the EFA device of either an EFA (EFA with ENA) or EFA-only interface.

## EFA pricing
<a name="efa-pricing"></a>

EFA is available as an optional Amazon EC2 networking feature that you can enable on any supported instance at no additional cost.