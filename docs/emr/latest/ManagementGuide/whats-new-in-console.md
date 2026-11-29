

# Managing Amazon EMR clusters with the console

The console offers an updated interface that provides you with an intuitive way to manage your Amazon EMR environment and gives you convenient access to documentation, product information, and other resources.

## Console capabilities
<a name="whats-new-which-console"></a>

The Amazon EMR console is available at the following URL:
+ **Console URL** – [https://console.aws.amazon.com/emr](https://console.aws.amazon.com/emr)

The following table lists the main Amazon EMR console components status.


| Amazon EMR console component | Console | 
| --- | --- | 
| EMR Studio | ✔ | 
| Create and manage clusters | ✔ | 
| Block public access | ✔ | 
| Monitor Amazon CloudWatch Events | ✔ | 
| Security configurations | ✔ | 
| Virtual clusters (Amazon EMR on EKS)  | ✔ | 
| View and manage your Amazon Virtual Private Cloud subnets1 | ✔ | 
| Notebooks<sup>2</sup> | ✔  | 

<sup>1</sup> In the console, you can view and manage your Amazon VPC subnets within the **Networking** section when you create a cluster.

<sup>2</sup> EMR Notebooks are available as EMR Studio Workspaces in the console. The **Create Workspace** button in the console lets you create new notebooks. To access or create Workspaces, EMR Notebooks users need additional IAM role permissions. For more information, see [Amazon EMR Notebooks are Amazon EMR Studio Workspaces in the console](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-managed-notebooks-migration.html) and [Amazon EMR console](https://docs.aws.amazon.com/emr/latest/ManagementGuide/whats-new-in-console.html).

## Summary of differences
<a name="console-diff"></a>

This section outlines the capabilities of the Amazon EMR console experience. These capabilities fall into the following categories: 
+ [Cluster compatibility in the console](#whats-new-cluster-compatibility)
+ [Creating clusters](#console-diff-cluster-create)
+ [Viewing or editing cluster details](#console-diff-cluster-details)
+ [Viewing and searching for clusters](#console-diff-cluster-list)
+ [Differences when you work with security configurations](#console-diff-security)

### Cluster compatibility in the console
<a name="whats-new-cluster-compatibility"></a>

In some cases, a cluster that you created might not be compatible with the console. The following list describes compatibility requirements for the Amazon EMR console.
+ The console supports clusters created in Amazon EMR releases 5.20.1 and later.
+ You can clone clusters that use automatic scaling in the console, but you can only create new clusters if you want to manually scale them or use managed scaling. 

To create and work with clusters of release 5.20.1 and earlier, you can use the AWS Command Line Interface (AWS CLI) or the AWS SDK.

### Creating clusters
<a name="console-diff-cluster-create"></a>


| Capability | Console | 
| --- | --- | 
| Terminology: Amazon EMR cluster node types | Primary, core, task | 
| [Amazon EMR supported releases](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-release-components.html)<sup>1</sup> | Amazon EMR release 5.20.1 and later | 
| [Quickly launching a cluster](emr-launch-with-quick-options.md) | Use the **Create cluster** button under the **Summary** panel. Your cluster name can't contain the characters <, >, $, \|, or ` (backtick). | 
| [Configuring a Spot provisioning timeout](emr-provisioning-timeout.md) | Define a timeout period for provisioning instances for each fleet in your cluster. | 
|  [Service roles and Amazon EC2 instance profile role](emr-iam-roles.md#emr-iam-roles-summary) | The console doesn't create default roles; you must create roles with the [IAM Console](https://console.aws.amazon.com/iam/) or select an already-created IAM role | 
| [Cluster visibility](emr-managed-policy-fullaccess-v2.md) | From within the Amazon EMR console, you can't make a cluster visible to all users; your IAM policy determines cluster access | 
| [Networking - configure private subnets](emr-plan-vpc-subnet.md) | You must configure Amazon S3 endpoints and NAT gateways from their respective [Amazon S3](https://console.aws.amazon.com/s3/) and [Amazon VPC](https://console.aws.amazon.com/vpc/) consoles | 
| [EMR File System consistent view (EMRFS CV)](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-plan-consistent-view.html) | With the release of Amazon S3 strong read-after-write consistency on December 1, 2020, you don't need to use EMRFS CV with your EMR clusters | 
| [Debugging](emr-plan-debugging.md) | You can debug jobs using the Application UI interface on the cluster details page | 

<sup>1</sup> You can't create or edit clusters using releases earlier than Amazon EMR 5.20.1 in the console, but any existing clusters created using releases earlier than 5.20.1 will continue to work. To create and edit clusters with Amazon EMR releases earlier than 5.20.1, use the API or CLI. You can view all clusters using the console, but clusters created earlier than 5.20.1 might not be compatible with newer features.

### Viewing and searching for clusters
<a name="console-diff-cluster-list"></a>

The following table highlights how you can use the Amazon EMR console to view and search for clusters.

**Note**  
Applying a data filter to the cluster list queries the entire database. But when you enter a text string into the search box, the search only applies to the results that the list has loaded client side.


| Capability | Console | 
| --- | --- | 
| Viewing cluster details | You can select the **Cluster ID** to view exhaustive cluster details like configuration options, persistent application UIs, and logs. | 
| Searching for clusters | Use a single search field to enter text search queries and to create and apply data filters like "Status = Any active status".  | 
| Finding failed clusters | To search for failed clusters, apply the filter **Status** = **Terminated with errors**. | 

### Viewing or editing cluster details
<a name="console-diff-cluster-details"></a>


| Capability | Console | 
| --- | --- | 
| Viewing the instances in your instance groups and instance fleets, along with scaling, provisioning, resizing, and termination options | View instance options and details in the **Instances** tab. View termination options in the **Properties** tab. | 
| Viewing app UIs, logs, and configurations<br />([Apache Spark](https://aws.amazon.com/emr/features/spark/) UI, Spark History service, Apache Tez UI, YARN timeline server)  | View cluster configurations in the **Configurations** tab. Launch a live, persistent, application UI to see the logs for an application from the **Applications** tab.  | 
| Exporting a cluster to CLI | Option available from cluster detail and list view Actions menus as "View command for cloning cluster" | 

### Differences when you work with security configurations
<a name="console-diff-security"></a>


| Capability | Console | 
| --- | --- | 
| Cloning security configurations | ✔ | 
| [Federated governance using Trino and Apache Ranger ](https://aws.amazon.com/blogs/big-data/enable-federated-governance-using-trino-and-apache-ranger-on-amazon-emr/) | ✔ | 
| [Using a runtime role to submit work to a cluster](emr-steps-runtime-roles.md)<sup>1</sup> | ✔ | 
| [Authorizing access to EMR File System (EMRFS) data](emr-emrfs-iam-roles.md) | Amazon S3 access points | 
| AWS Lake Formation access controls | Runtime roles  | 

<sup>1</sup> To pass a role during step submission, your cluster must use a security configuration with an IAM permissions policy attached so that the user can pass only the approved roles and your jobs can access Amazon EMR resources. For more information, see [Runtime roles for Amazon EMR steps](emr-steps-runtime-roles.md).