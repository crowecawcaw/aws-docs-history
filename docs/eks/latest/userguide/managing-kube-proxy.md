

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Managing `kube-proxy` in Amazon EKS clusters

**Tip**  
With Amazon EKS Auto Mode, you don’t need to install or upgrade networking add-ons. Auto Mode includes Pod networking and load balancing capabilities.  
For more information, see [Automate cluster infrastructure with EKS Auto Mode](automode.md).

Amazon Elastic Kubernetes Service (Amazon EKS) recommends adding the Amazon EKS type of the add-on to your cluster instead of using the self-managed type of the add-on. If you’re not familiar with the difference between the types, see [Amazon EKS add-ons](eks-add-ons.md). For more information about adding an Amazon EKS add-on to your cluster, see [Create an Amazon EKS add-on](creating-an-add-on.md). If you’re unable to use the Amazon EKS add-on, submit an issue about why you can’t to the [Containers roadmap GitHub repository](https://github.com/aws/containers-roadmap/issues).

The `kube-proxy` add-on is deployed on each Amazon EC2 node in your Amazon EKS cluster. It maintains network rules on your nodes and enables network communication to your Pods. The add-on isn’t deployed to Fargate nodes in your cluster. For more information, see [kube-proxy](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/) in the Kubernetes documentation.

## `kube-proxy` versions
<a name="kube-proxy-versions"></a>

The following list shows the latest version of the Amazon EKS add-on type for each Kubernetes version:
+ Kubernetes version 1.37 – `kube-proxy` version v1.37.0-eksbuild.51
+ Kubernetes version 1.36 – `kube-proxy` version v1.36.0-eksbuild.77
+ Kubernetes version 1.35 – `kube-proxy` version v1.35.3-eksbuild.81
+ Kubernetes version 1.34 – `kube-proxy` version v1.34.6-eksbuild.81
+ Kubernetes version 1.33 – `kube-proxy` version v1.33.10-eksbuild.81
+ Kubernetes version 1.32 – `kube-proxy` version v1.32.13-eksbuild.84

**Note**  
If you’re self-managing this add-on, the versions in the preceding list might not be the same as the available self-managed versions.

## `kube-proxy` container image
<a name="managing-kube-proxy-images"></a>

The `kube-proxy` container image is based on a [minimal base image](https://gallery.ecr.aws/eks-distro-build-tooling/eks-distro-minimal-base-iptables) maintained by Amazon EKS Distro, which contains minimal packages and doesn’t have shells. For more information, see [Amazon EKS Distro](https://distro.eks.amazonaws.com/).

The following list shows the latest available self-managed `kube-proxy` container image version for each Amazon EKS cluster version:
+ Amazon EKS cluster version 1.37 – `kube-proxy` container image v1.37.0-eksbuild.39
+ Amazon EKS cluster version 1.36 – `kube-proxy` container image v1.36.0-eksbuild.65
+ Amazon EKS cluster version 1.35 – `kube-proxy` container image v1.35.3-eksbuild.69
+ Amazon EKS cluster version 1.34 – `kube-proxy` container image v1.34.6-eksbuild.69
+ Amazon EKS cluster version 1.33 – `kube-proxy` container image v1.33.10-minimal-eksbuild.69
+ Amazon EKS cluster version 1.32 – `kube-proxy` container image v1.32.13-minimal-eksbuild.72

When you [update an Amazon EKS add-on type](updating-an-add-on.md), you specify a valid Amazon EKS add-on version, which might not be a version listed in this table. This is because [Amazon EKS add-on](workloads-add-ons-available-eks.md#add-ons-kube-proxy) versions don’t always match container image versions specified when updating the self-managed type of this add-on. When you update the self-managed type of this add-on, you specify a valid container image version listed in this table.