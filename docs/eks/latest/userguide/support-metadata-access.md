

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# AWS Support access to Amazon EKS cluster metadata

When you open an AWS Support case for Amazon Elastic Kubernetes Service (Amazon EKS), AWS Support engineers can access read-only Kubernetes object metadata from your cluster to diagnose issues. You don’t need to manually run and share `kubectl` command output, which helps resolve your support cases faster. Access is limited to your active support case.

## How it works
<a name="_how_it_works"></a>
+  **Access is scoped to active support cases only** – AWS Support can view cluster metadata only when you have an open support case. Access is tied to your support case ID.
+  **Read-only metadata fields** – AWS Support can view only a predefined set of metadata fields, described in this topic. This access is read-only.
+  **No direct cluster access** – AWS Support can’t use `kubectl`, open an interactive session, or otherwise connect to your cluster, and can’t modify your cluster or any of its resources.

## Kubernetes resources accessed
<a name="_kubernetes_resources_accessed"></a>

 AWS Support can access metadata from the following Kubernetes resource types. This list can change over time as the capability expands.

### Workload resources
<a name="_workload_resources"></a>

 AWS Support can access the following workload resource types:
+ Pods
+ Deployments
+ ReplicaSets
+ StatefulSets
+ DaemonSets

### Networking resources
<a name="_networking_resources"></a>

 AWS Support can access the following networking resource types:
+ Services
+ EndpointSlices
+ Ingresses

### Storage resources
<a name="_storage_resources"></a>

 AWS Support can access the following storage resource type:
+ PersistentVolumes

### Cluster infrastructure
<a name="_cluster_infrastructure"></a>

 AWS Support can access the following cluster infrastructure types:
+ Nodes
+ Namespaces
+ NodePools (Karpenter)

## What AWS Support can see
<a name="what_shared_aws_support_can_see"></a>

For each resource type, AWS Support can view specific metadata and status fields used for diagnostics, including:
+ Resource names, labels, and annotations. The `kubectl.kubernetes.io/last-applied-configuration` annotation is redacted and isn’t shown to AWS Support, because it can contain secrets and other sensitive data.
+ Pod status, conditions, and container states (image names, restart counts, resource requests)
+ Node conditions, capacity, and scheduling information
+ Service selectors, ports, and load balancer status
+ Storage binding status and volume configuration
+ Deployment and StatefulSet rollout status

## What AWS Support cannot access
<a name="what_shared_aws_support_cannot_access"></a>
+ Secret values or ConfigMap data contents
+ Container environment variable values
+ Application logs or container filesystem contents
+ Exec access into containers or the ability to modify cluster resources

 AWS Support can access resource metadata such as names, labels, and annotations. Sensitive content—including Secret and ConfigMap values, container environment variable values, and the redacted `kubectl.kubernetes.io/last-applied-configuration` annotation—isn’t accessible.

## Scope and limitations
<a name="_scope_and_limitations"></a>
+ Access is limited to specific predefined fields for each resource type. AWS Support can’t run arbitrary queries against your cluster.
+ This capability applies to Amazon EKS clusters whose control plane runs in an AWS Region, including clusters that use EKS Auto Mode and hybrid nodes. It isn’t available for Amazon EKS on AWS Outposts with a local control plane.