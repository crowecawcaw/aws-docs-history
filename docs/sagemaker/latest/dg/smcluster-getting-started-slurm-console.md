

# Getting started with SageMaker HyperPod using the SageMaker AI console

The following tutorial demonstrates how to create a new SageMaker HyperPod cluster and set it up with Slurm through the SageMaker AI console UI. Following the tutorial, you'll create a HyperPod cluster with three Slurm nodes, `my-controller-group`, `my-login-group`, and `worker-group-1`.

**Note**  
HyperPod now supports creating Slurm clusters without lifecycle scripts. You can create a fully functional cluster using AMI-based configuration, extend it with an extension script, or continue using custom lifecycle scripts for full control.

**Topics**
+ [Create cluster](#smcluster-getting-started-slurm-console-create-cluster-page)
+ [Deploy resources](#smcluster-getting-started-slurm-console-create-cluster-deploy)
+ [Delete the cluster and clean resources](#smcluster-getting-started-slurm-console-delete-cluster-and-clean)

## Create cluster
<a name="smcluster-getting-started-slurm-console-create-cluster-page"></a>

To navigate to the **SageMaker HyperPod Clusters** page and choose **Slurm** orchestration, follow these steps.

1. Open the Amazon SageMaker AI console at [https://console.aws.amazon.com/sagemaker/](https://console.aws.amazon.com/sagemaker/).

1. Choose **HyperPod Clusters** in the left navigation pane and then **Cluster Management**.

1. On the **SageMaker HyperPod Clusters** page, choose **Create HyperPod cluster**. 

1. On the **Create HyperPod cluster** drop-down, choose **Orchestrated by Slurm**.

1. On the Slurm cluster creation page, you will see two options. Choose the option that best fits your needs.

   1. **Quick setup** - To get started immediately with default settings, choose **Quick setup**. With this option, SageMaker AI will create new resources such as VPC, subnets, security groups, Amazon S3 bucket, IAM role, and FSx for Lustre in the process of creating your cluster.

   1. **Custom setup** - To integrate with existing AWS resources or have specific networking, security, or storage requirements, choose **Custom setup**. With this option, you can choose to use the existing resources or create new ones, and you can customize the configuration that best fits your needs.

## Quick setup
<a name="smcluster-getting-started-slurm-console-create-cluster-default"></a>

On the **Quick setup** section, follow these steps to create your HyperPod cluster with Slurm orchestration.

### General settings
<a name="smcluster-getting-started-slurm-console-create-cluster-default-general"></a>

Specify a name for the new cluster. You can’t change the name after the cluster is created.

### Instance groups
<a name="smcluster-getting-started-slurm-console-create-cluster-default-instance-groups"></a>

To add an instance group, choose **Add group**. Each instance group can be configured differently, and you can create a heterogeneous cluster that consists of multiple instance groups with various instance types. To deploy a cluster, you must add at least one instance group for Controller and Compute group types.

**Important**  
You can add one instance group at a time. To create multiple instance groups, repeat the process for each instance group.

Follow these steps to add an instance group.

1. For **Instance group type**, choose a type for your instance group. For this tutorial, choose **Controller (head)** for `my-controller-group`, **Login** for `my-login-group`, and **Compute (worker)** for `worker-group-1`.

1. For **Name**, specify a name for the instance group. For this tutorial, create three instance groups named `my-controller-group`, `my-login-group`, and `worker-group-1`.

1.  For **Instance capacity**, choose either on-demand capacity or a training plan to reserve your compute resources.

1. For **Instance type**, choose the instance for the instance group. For this tutorial, select `ml.c5.xlarge` for `my-controller-group`, `ml.m5.4xlarge` for `my-login-group`, and `ml.trn1.32xlarge` for `worker-group-1`. 
**Important**  
Ensure that you choose an instance type with sufficient quotas and enough unassigned IP addresses for your account. To view or request additional quotas, see [SageMaker HyperPod quotas](sagemaker-hyperpod-prerequisites.md#sagemaker-hyperpod-prerequisites-quotas).

1. For **Instance quantity**, specify an integer not exceeding the instance quota for cluster usage. For this tutorial, enter **1** for all three groups.

1. For **Target Availability Zone**, choose the Availability Zone where your instances will be provisioned. The Availability Zone should correspond to the location of your accelerated compute capacity.

1. For **Additional storage volume per instance (GB) - optional**, specify an integer between 1 and 16384 to set the size of an additional Elastic Block Store (EBS) volume in gigabytes (GB). The EBS volume is attached to each instance of the instance group. The default mount path for the additional EBS volume is `/opt/sagemaker`. After the cluster is successfully created, you can SSH into the cluster instances (nodes) and verify if the EBS volume is mounted correctly by running the `df -h` command. Attaching an additional EBS volume provides stable, off-instance, and independently persisting storage, as described in the [Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) section in the *Amazon Elastic Block Store User Guide*.

1. Choose **Add instance group**.

### Quick setup defaults
<a name="smcluster-getting-started-slurm-console-create-cluster-default-settings"></a>

This section lists all the default settings for your cluster creation, including all the new AWS resources that will be created during the cluster creation process. Review the default settings.

**Note**  
Quick setup uses AMI-based configuration. HyperPod automatically configures instances with Slurm and essential packages using an AMI-based configuration with no required scripts or Amazon S3 bucket. Quick setup doesn't let you override the lifecycle configuration for an individual instance group. To override it for an instance group, to add an extension script, or to use your own lifecycle scripts, choose Custom setup and see [Lifecycle configuration - optional](#smcluster-getting-started-slurm-console-create-cluster-custom-lifecycle). After the cluster is created, you can change the lifecycle configuration of an instance group when you edit the cluster.

## Custom setup
<a name="smcluster-getting-started-slurm-console-create-cluster-custom"></a>

On the **Custom setup** section, follow these steps to create your HyperPod cluster with Slurm orchestration.

### General settings
<a name="smcluster-getting-started-slurm-console-create-cluster-custom-general"></a>

Specify a name for the new cluster. You can’t change the name after the cluster is created.

For **Instance recovery**, choose **Automatic - *recommended*** or **None**.

### Networking
<a name="smcluster-getting-started-slurm-console-create-cluster-custom-network"></a>

Configure your network settings for the cluster creation. These settings can't be changed after the cluster is created.

1. For **VPC**, choose your own VPC if you already have one that gives SageMaker AI access to your VPC. To create a new VPC, follow the instructions at [Create a VPC](https://docs.aws.amazon.com/vpc/latest/userguide/create-vpc.html) in the *Amazon Virtual Private Cloud User Guide*. You can leave it as **None** to use the default SageMaker AI VPC.

1. For **VPC IPv4 CIDR block**, enter the starting IP of your VPC.

1. For **Availability Zones**, choose the Availability Zones (AZ) where HyperPod will create subnets for your cluster. Choose AZs that match the location of your accelerated compute capacity.

1. For **Security groups**, create a security group or choose up to five security groups configured with rules to allow inter-resource communication within the VPC.

### Instance groups
<a name="smcluster-getting-started-slurm-console-create-cluster-custom-instance-groups"></a>

To add an instance group, choose **Add group**. Each instance group can be configured differently, and you can create a heterogeneous cluster that consists of multiple instance groups with various instance types. To deploy a cluster, you must add at least one instance group.

**Important**  
You can add one instance group at a time. To create multiple instance groups, repeat the process for each instance group.

Follow these steps to add an instance group.

1. For **Instance group type**, choose a type for your instance group. For this tutorial, choose **Controller (head)** for `my-controller-group`, **Login** for `my-login-group`, and **Compute (worker)** for `worker-group-1`.

1. For **Name**, specify a name for the instance group. For this tutorial, create three instance groups named `my-controller-group`, `my-login-group`, and `worker-group-1`.

1.  For **Instance capacity**, choose either on-demand capacity or a training plan to reserve your compute resources.

1. For **Instance type**, choose the instance for the instance group. For this tutorial, select `ml.c5.xlarge` for `my-controller-group`, `ml.m5.4xlarge` for `my-login-group`, and `ml.trn1.32xlarge` for `worker-group-1`. 
**Important**  
Ensure that you choose an instance type with sufficient quotas and enough unassigned IP addresses for your account. To view or request additional quotas, see [SageMaker HyperPod quotas](sagemaker-hyperpod-prerequisites.md#sagemaker-hyperpod-prerequisites-quotas).

1. For **Instance quantity**, specify an integer not exceeding the instance quota for cluster usage. For this tutorial, enter **1** for all three groups.

1. For **Target Availability Zone**, choose the Availability Zone where your instances will be provisioned. The Availability Zone should correspond to the location of your accelerated compute capacity.

1. For **Additional storage volume per instance (GB) - optional**, specify an integer between 1 and 16384 to set the size of an additional Elastic Block Store (EBS) volume in gigabytes (GB). The EBS volume is attached to each instance of the instance group. The default mount path for the additional EBS volume is `/opt/sagemaker`. After the cluster is successfully created, you can SSH into the cluster instances (nodes) and verify if the EBS volume is mounted correctly by running the `df -h` command. Attaching an additional EBS volume provides stable, off-instance, and independently persisting storage, as described in the [Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) section in the *Amazon Elastic Block Store User Guide*.

1. For **Slurm partition name** (Compute groups only), enter the Slurm partition name for this compute instance group. Partitions act as logical queues that organize how jobs are scheduled across different sets of nodes.

1. (Optional) To use a different lifecycle configuration for this instance group, turn on **Override lifecycle configuration**, and choose **AMI-based configuration** or **Custom lifecycle scripts**. Instance groups that don't override use the lifecycle configuration that you chose for the cluster.

1. Choose **Add instance group**.

### Lifecycle configuration - optional
<a name="smcluster-getting-started-slurm-console-create-cluster-custom-lifecycle"></a>

Configure how nodes in your cluster are provisioned. Your choice affects Amazon S3 bucket requirements, internet access needs, and provisioning complexity. HyperPod supports two node lifecycle configuration options, each offering a different level of control over the provisioning process.

1. For **Lifecycle configuration**, choose one of the following options to control how nodes are provisioned in your cluster:
   + **AMI-based configuration** — HyperPod configures nodes automatically using AMI-based configuration. Slurm daemons, Docker, Enroot, Pyxis, Slurm accounting with MariaDB, SSH key generation and propagation, log rotation, and home directory setup are all configured without any scripts or Amazon S3 bucket. All software is pre-packaged in the AMI, so no internet access is required during provisioning. This is the simplest path for new clusters. You can add an optional extension script. This is the default.
   + **Custom lifecycle scripts** — Your scripts control the entire instance provisioning sequence, including when Slurm starts. This corresponds to the `OnCreate` path in the API. HyperPod does not run AMI-based configuration when this option is selected. You provide the entrypoint script. For the sample scripts, see [Base lifecycle scripts provided by HyperPod](sagemaker-hyperpod-lifecycle-best-practices-slurm-slurm-base-config.md).

   The following table summarizes the two options:


<table>
<thead>
  <tr><th>Option</th><th>What HyperPod does</th><th>Amazon S3 bucket needed?</th><th>Internet access needed?</th></tr>
</thead>
<tbody>
  <tr><td><b>AMI-based configuration</b></td><td>Configures nodes automatically with Slurm and essential packages</td><td>No</td><td>No</td></tr>
  <tr><td><b>Custom lifecycle scripts</b></td><td>Runs your scripts from Amazon S3; you own the full provisioning sequence</td><td>Yes</td><td>Depends on your scripts</td></tr>
</tbody>
</table>


1. For **Extension script file in S3 - *optional*** (appears when you choose **AMI-based configuration** under **Lifecycle configuration**), enter the Amazon S3 URI of your extension script. The extension script allows you to provision additional optional capabilities, such as Amazon S3 bucket mounting, on top of default configurations without managing the entire set of lifecycle scripts. To set up observability and user management, use [Cluster extensions for SageMaker HyperPod Slurm clusters](sagemaker-hyperpod-slurm-extensions.md) instead.

   Enter the full Amazon S3 URI to the entry point script, for example:

   ```
   s3://DOC-EXAMPLE-BUCKET/extensions/run_extensions.sh
   ```

   HyperPod downloads the entire folder where the entry point script resides. Structure your Amazon S3 folder so that all supporting files are in the same directory as the entry point script.
**Note**  
In the API, this corresponds to specifying `OnInitComplete` in `LifeCycleConfig` with `SourceS3Uri`. The console combines these into a single Amazon S3 URI field pointing directly to the entry point script.
**Tip**  
For ready-to-use extension scripts, see the [Extensions folder](https://github.com/awslabs/awsome-distributed-training/tree/main/1.architectures/5.sagemaker-hyperpod/Extensions) in the Awsome Distributed Training repository. The `run_extensions.sh` script orchestrates multiple capabilities with simple boolean toggles to enable or disable each one.

1. For **Entrypoint script file in S3** (appears when you choose **Custom lifecycle scripts**), enter the Amazon S3 URI of your entrypoint script, for example `s3://DOC-EXAMPLE-BUCKET/lifecycle-scripts/on_create.sh`.

**Note**  
Optional node lifecycle configuration is supported only for Slurm-orchestrated clusters. Amazon EKS-orchestrated clusters continue to require lifecycle scripts on every instance group.

**Note**  
The **AMI-based configuration** option with an extension script and the **Custom lifecycle scripts** option are mutually exclusive. You cannot combine AMI-based configuration with extension script and custom lifecycle scripts on the same instance group. In the API, this means `OnCreate` and `OnInitComplete` cannot be specified together.

### Permissions
<a name="smcluster-getting-started-slurm-console-create-cluster-custom-permissions"></a>

Choose or create an IAM role that allows HyperPod to run and access necessary AWS resources on your behalf.

### Storage
<a name="smcluster-getting-started-slurm-console-create-cluster-custom-storage"></a>

Configure the FSx for Lustre file system to be provisioned on the HyperPod cluster. FSx configuration is optional for cluster creation but recommended for production ML workloads.

1. For **File system**, choose an existing FSx for Lustre file system, to create a new FSx for Lustre file system, or don't provision an FSx for Lustre file system.

1. For **Throughput per unit of storage**, choose the throughput that will be available per TiB of provisioned storage.

1. For **Storage capacity**, enter a capacity value in TB.

1. For **Data compression type**, choose **LZ4** to enable data compression.

1. For **Lustre version**, view the value that's recommended for the new file systems.

**Note**  
When using AMI-based configuration (choosing **AMI-based configuration** under **Lifecycle configuration**) or an extension script, HyperPod handles FSx for Lustre mounting automatically. When using custom lifecycle scripts, your scripts are responsible for mounting the filesystem.

### Tags - optional
<a name="smcluster-getting-started-slurm-console-create-cluster-tags"></a>

For **Tags - *optional***, add key and value pairs to the new cluster and manage the cluster as an AWS resource. To learn more, see [Tagging your AWS resources](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html).

## Deploy resources
<a name="smcluster-getting-started-slurm-console-create-cluster-deploy"></a>

After you complete the cluster configurations using either **Quick setup** or **Custom setup**, choose the following option to start resource provisioning and cluster creation.
+  **Submit** - SageMaker AI will start provisioning the default configuration resources and creating the cluster. 
+ **Download CloudFormation template parameters** - You will download the configuration parameter JSON file and run AWS CLI command to deploy the CloudFormation stack to provision the configuration resources and creating the cluster. You can edit the downloaded parameter JSON file if needed. If you choose this option, see more instructions in [Creating SageMaker HyperPod clusters using CloudFormation templates](smcluster-getting-started-slurm-console-create-cluster-cfn.md).

## Delete the cluster and clean resources
<a name="smcluster-getting-started-slurm-console-delete-cluster-and-clean"></a>

After you have successfully tested creating a SageMaker HyperPod cluster, it continues running in the `InService` state until you delete the cluster. We recommend that you delete any clusters created using on-demand SageMaker AI instances when not in use to avoid incurring continued service charges based on on-demand pricing. In this tutorial, you have created a cluster that consists of two instance groups. One of them uses a C5 instance, so make sure you delete the cluster by following the instructions at [Delete a SageMaker HyperPod cluster](sagemaker-hyperpod-operate-slurm-console-ui.md#sagemaker-hyperpod-operate-slurm-console-ui-delete-cluster).

However, if you have created a cluster with reserved compute capacity, the status of the clusters does not affect service billing.

If you used **Custom lifecycle scripts**, go to the Amazon S3 bucket you used during cluster creation and remove the lifecycle script files.

If you used **AMI-based configuration** without an extension script, no Amazon S3 cleanup is needed for lifecycle scripts.

If you used **AMI-based configuration** with an extension script, clean up the extension script files from the Amazon S3 bucket you specified.

With AMI-based configuration (and with Quick setup), the console still creates an Amazon S3 bucket that holds the cluster's CloudFormation template, even though you provide no scripts. The bucket is deleted with the CloudFormation stack, so you don't need to clean it up. If you provide your own bucket (for an extension script or custom lifecycle scripts), the console writes the template to your bucket instead and removes it when the stack is deleted.

If you have tested running any workloads on the cluster, make sure if you have uploaded any data or if your job saved any artifacts to different S3 buckets or file system services such as Amazon FSx for Lustre and Amazon Elastic File System. To prevent any incurring charges, delete all artifacts and data from the storage or file system.