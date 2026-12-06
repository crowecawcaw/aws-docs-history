

# Mounting Amazon FSx for Lustre and Amazon FSx for OpenZFS to a HyperPod cluster

To mount an Amazon FSx for Lustre shared file system to your HyperPod cluster, set up the following.

1. Use your Amazon VPC. 

   1. For HyperPod cluster instances to communicate within your VPC, make sure that you attach the [Setting up SageMaker HyperPod with a custom Amazon VPC](sagemaker-hyperpod-prerequisites.md#sagemaker-hyperpod-prerequisites-optional-vpc) to the IAM role for SageMaker HyperPod. 

   1. In `create_cluster.json`, include the following VPC information.

      ```
      "VpcConfig": { 
          "SecurityGroupIds": [ "{{string}}" ],
          "Subnets": [ "{{string}}" ]
      }
      ```

      For more tips about setting up Amazon VPC, see [Prerequisites for using SageMaker HyperPod](sagemaker-hyperpod-prerequisites.md).

1. To finish configuring Slurm with Amazon FSx for Lustre, you can use one of the following approaches. You can find the Amazon FSx information either from the Amazon FSx for Lustre console in your account or by running the following AWS CLI command, `aws fsx describe-file-systems`.

   **Option A: API-Driven Configuration (Recommended)**

   Specify the Amazon FSx configuration directly in the CreateCluster API payload using `InstanceStorageConfigs` within each instance group. This approach supports both FSx for Lustre and FSx for OpenZFS, and allows per-instance-group FSx configuration.

   ```
   "InstanceStorageConfigs": [
       {
           "FsxLustreConfig": {
               "DnsName": "{{fs-12345678a90b01cde}}.fsx.{{us-west-2}}.amazonaws.com",
               "MountPath": "/fsx",
               "MountName": "{{1abcdefg}}"
           }
       }
   ]
   ```

   For FSx for OpenZFS, use `FsxOpenZfsConfig` instead:

   ```
   "InstanceStorageConfigs": [
       {
           "FsxOpenZfsConfig": {
               "DnsName": "{{fs-12345678a90b01cde}}.fsx.{{us-west-2}}.amazonaws.com",
               "MountPath": "/fsx-openzfs"
           }
       }
   ]
   ```

   If the FSx for Lustre file system is EFA enabled, HyperPod configures EFA for the Lustre client automatically. For more information, see [EFA for Amazon FSx for Lustre](#efa-for-fsx-lustre) in this topic.

   For more details, see [Getting started with SageMaker HyperPod using the AWS CLI](sagemaker-hyperpod-quickstart.md).

   **Option B: Legacy Configuration**

   Specify the Amazon FSx DNS name and Amazon FSx mount name in `provisioning_parameters.json` as shown in the figure in the [Base lifecycle scripts provided by HyperPod](sagemaker-hyperpod-lifecycle-best-practices-slurm-slurm-base-config.md) section.

   ```
   "fsx_dns_name": "{{fs-12345678a90b01cde}}.fsx.{{us-west-2}}.amazonaws.com",
   "fsx_mountname": "{{1abcdefg}}"
   ```

## EFA for Amazon FSx for Lustre
<a name="efa-for-fsx-lustre"></a>

When an FSx for Lustre file system is EFA enabled, HyperPod configures Elastic Fabric Adapter (EFA) for the Lustre client on your instances, so that data between the instance and the file system uses EFA instead of TCP. You don't need to run the FSx for Lustre EFA configuration scripts from your lifecycle scripts, and you don't change your `CreateCluster` or `UpdateCluster` request.

**Note**  
This feature applies to Slurm clusters that use continuous provisioning (`NodeProvisioningMode` set to `Continuous`). For more information, see [Continuous provisioning for enhanced cluster operations with Slurm](sagemaker-hyperpod-scaling-slurm.md). This feature requires clusters to run on AMIs released after November 1, 2026.

When an instance starts, HyperPod checks three things. The instance has an EFA device. The file system is EFA enabled. The file system is in the same Availability Zone as the instance. If all three conditions are met, HyperPod configures EFA and mounts the file system. HyperPod then runs a short test transfer to confirm that the traffic uses EFA. If it doesn't, HyperPod moves the mount back to TCP and reports a warning.

To ensure that HyperPod can configure EFA, make sure that:
+ The file system is created with EFA enabled.
+ The instance type has EFA and supports FSx for Lustre with EFA. Instance types without EFA mount over TCP with no warning.
+ The file system and the instance group are in the same Availability Zone.
+ The security groups of the file system and of the cluster allow all traffic between them, including EFA traffic. For example, add a rule that allows all inbound and outbound traffic from the security group to itself.
+ The execution role allows `fsx:DescribeFileSystems`, so that HyperPod can check whether the file system is EFA enabled. Without it, HyperPod mounts the file system over TCP and reports a warning. For more information, see [IAM role for SageMaker HyperPod](sagemaker-hyperpod-prerequisites-iam.md#sagemaker-hyperpod-prerequisites-iam-role-for-hyperpod).

If you set up EFA for FSx for Lustre in your lifecycle scripts, you can remove those steps. HyperPod detects that EFA is already configured and skips its own setup, so it does not override your configuration.

To verify that the instance is set up for EFA, connect to an instance and run the following commands. An EFA network with `status: up` and an `@efa` address in the list mean that the instance is set up for EFA. These commands check the instance only, not the file system. The mount itself still shows the file system address with `@tcp` in `findmnt`. That is expected, because Lustre chooses the network for each transfer.

```
sudo lnetctl net show --net efa
sudo lctl list_nids
```

To verify that traffic between the instance and the file system uses EFA, compare the send counters of the `efa` and `tcp` networks before and after you read or write a large file on the mounted file system. During a large transfer, the `efa` counter grows much faster than the `tcp` counter.

```
sudo lnetctl net show --net efa -v 4 | grep send_count
sudo lnetctl net show --net tcp -v 4 | grep send_count
```

When HyperPod can't use EFA, it mounts the file system over TCP and reports a warning. `DescribeCluster` returns the warning in `FailureMessage`, and `ListClusterEvents` returns a `Warn` event. For the events and what to do about each one, see [FSx for Lustre EFA events](sagemaker-hyperpod-cluster-events-reference.md#sagemaker-hyperpod-cluster-events-slurm-fsx-efa) in the SageMaker HyperPod cluster events reference.

### Create an EFA-enabled file system in the console
<a name="efa-for-fsx-lustre-console"></a>

When you create a cluster in the SageMaker AI console with **Custom setup**, you can have the console create a new FSx for Lustre file system with EFA enabled. The option is available for Slurm and Amazon EKS clusters. Quick setup creates a file system without EFA. To use a file system that already has EFA enabled, choose an existing file system. No other console change is needed.

1. Open the SageMaker AI console and choose **HyperPod clusters**, then **Create cluster**.

1. Choose **Custom setup**, and configure your instance groups and networking as usual.

1. In the **Storage** section, for **File system**, choose **Provision a new FSx for Lustre file system**.

1. For **Elastic Fabric Adapter (EFA)**, select **Enable EFA**. If the option isn't available and shows "This option is not available in this Region.", the console can't create FSx for Lustre Persistent 2 file systems, which EFA requires, in that Region.

1. Selecting **Enable EFA** sets **Throughput per unit of storage** to 1,000 MB/s/TiB, which gives the smallest EFA file system. You can choose a different throughput. Then set the **Storage capacity**:
   + **Slurm:** Enter a capacity that is at least the minimum for the throughput, in increments of that minimum. The hint shows "Supported sizes: X TB or increments of X TB". A different size shows "Enter at least X TB, in increments of X TB." If you change the throughput, the console moves a capacity that it set to the new minimum. It keeps a capacity that you typed and validates it.
   + **Amazon EKS:** The capacity is read-only. The console shows "HyperPod creates the file system at X TB, the minimum size for EFA at the selected throughput. Increase storage capacity in the Amazon FSx console after the cluster is created."

1. Complete the remaining steps in the wizard and choose **Create cluster**.


| Throughput (MB/s/TiB) | Minimum capacity and increment | 
| --- |--- |
| 125 | 38.4 TB | 
| 250 | 19.2 TB | 
| 500 | 9.6 TB | 
| 1,000 | 4.8 TB | 
+ You can't change EFA or the throughput after the file system is created.
+ The console creates the file system in the Availability Zone of the first standard or compute instance group. Instance groups in other Availability Zones mount it over TCP and report a warning.
+ If you let the console create the security group and the execution role, the security group allows all traffic to and from itself, and the role includes `fsx:DescribeFileSystems`. If you choose your own, make sure that the security group allows all inbound and outbound traffic from itself, and add `fsx:DescribeFileSystems` to the role.

## Create an Amazon FSx for OpenZFS file system in the console
<a name="fsx-openzfs-console"></a>

When you create a Slurm cluster in the SageMaker AI console, you can have the console create a new Amazon FSx for OpenZFS file system and mount it on your instance groups, or mount an existing one. This is separate from FSx for Lustre, and you can use both on the same cluster.

1. Open the SageMaker AI console and choose **HyperPod clusters**, then **Create cluster**, and choose the Slurm orchestrator.

1. In the **FSx for OpenZFS file system** section, choose one of the following:
   + **Provision a new FSx for OpenZFS file system**: With **Quick setup**, HyperPod uses these defaults: mount path `/home`, deployment type **Multi-AZ (HA)**, SSD storage capacity 200 GiB, and throughput capacity 160 MB/s. With **Custom setup**, you choose the following:
     + **Mount path** – The default is `/home`.
     + **Deployment type** – **Multi-AZ (HA)** or **Single-AZ 2 (HA)**.
     + **SSD storage capacity** – From 64 to 524,288 GiB. The recommended value is 500 GiB.
     + **Throughput capacity** – Choose **Recommended throughput capacity** (160 MB/s), or choose **Specify throughput capacity** and select 160, 320, 640, 1,280, 2,560, 3,840, 5,120, 7,680, or 10,240 MB/s.
   + **Choose an existing FSx for OpenZFS file system**: For **FSx for OpenZFS file system ID**, choose the file system, and enter the **Mount path**. The console adds `FsxOpenZfsConfig` with the DNS name and the mount path to every instance group. This option isn't available when you create a new VPC.
   + **None**: Don't mount an FSx for OpenZFS file system. You can provision FSx or a different file system manually after the cluster is deployed.

1. Complete the remaining steps in the wizard and choose **Create cluster**.
+ A new file system uses SSD storage with LZ4 compression and 30-day automatic backups, and it is part of the cluster's CloudFormation stack. When you delete the cluster's stack, the file system is deleted with it.
+ The file system is placed in the Availability Zone of the first compute instance group, and the root volume is mounted on every instance group at the mount path.
+ **Single-AZ 2 (HA)** is not available in some Regions, and the option shows "This option is not available in this Region."
+ **Multi-AZ (HA)** needs networking that spans at least two Availability Zones. With a single Availability Zone, the option shows "This option is not available because the cluster's networking spans only 1 Availability Zone.", and **Provision a new FSx for OpenZFS file system** is unavailable in Regions where Single-AZ 2 is not offered. You can still choose an existing file system.