

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Updating the Kubernetes version of an EKS Auto Mode cluster

This topic explains how to update the Kubernetes version of your Amazon EKS Auto Mode cluster. EKS Auto Mode simplifies the version update process by coordinating control plane updates with node replacements. It maintains workload availability by respecting the disruption budgets that you set.

When upgrading an EKS Auto Mode cluster, many components that traditionally required manual updates are now managed as part of the service. Understanding the automated aspects of the upgrade process and your responsibilities helps ensure a smooth version transition for your cluster.

## Learning about updates with EKS Auto Mode
<a name="learn-about-updates-with-eks-auto-mode"></a>

After you initiate a control plane upgrade, EKS Auto Mode upgrades the nodes in your cluster. Each Kubernetes version uses a different EKS Auto Mode AMI. When the control plane upgrade completes, EKS Auto Mode marks the existing nodes as drifted and replaces them with new nodes. The new nodes have the corresponding new Kubernetes version.

EKS Auto Mode replaces drifted nodes within the disruption controls of each node pool:
+  *NodePool disruption budgets* (`spec.disruption.budgets`) limit how many nodes EKS Auto Mode replaces at the same time. A budget can delay replacement but can’t prevent it. EKS Auto Mode still replaces a node when it reaches its `expireAfter` value, and NodePool disruption budgets don’t apply to that replacement. You can set budgets only on node pools that you create. The built-in `general-purpose` and `system` node pools use a budget of 10% of nodes, which you can’t change.
+  *Pod disruption budgets* delay the eviction of Pods from a node that is being replaced, up to the node’s `terminationGracePeriod`. When the grace period ends, EKS Auto Mode deletes the remaining Pods. The default grace period is 24 hours.
+ The maximum node lifetime is 21 days. EKS Auto Mode terminates a node at that age without waiting for NodePool disruption budgets or pod disruption budgets.

For how each control affects node replacement, see [Disruption controls](rollback-automode.md#automode-disruption-controls). For how to configure budgets, `expireAfter`, and `terminationGracePeriod`, see [Create a Node Pool for EKS Auto Mode](create-node-pool.md).

Additionally, you no longer need to update components like:
+ Amazon VPC CNI
+  AWS Load Balancer Controller
+ CoreDNS
+  `kube-proxy` 
+ Karpenter
+  AWS EBS CSI driver

EKS Auto Mode replaces these components with service functionality.

You are still responsible for updating:
+ Apps and workloads deployed to your cluster.
+ Self-managed add-ons and controllers.
+ Amazon EKS add-ons. For more information, see [Update an Amazon EKS add-on](updating-an-add-on.md).

For information about planning and strategizing a cluster upgrade, see [Best Practices for Cluster Upgrades](https://docs.aws.amazon.com/eks/latest/best-practices/cluster-upgrades.html) in the *EKS Best Practices Guide*.

## Starting a cluster update
<a name="start-cluster-update"></a>

To start a cluster update, see [Updating an existing cluster to a new Kubernetes version](update-cluster.md).