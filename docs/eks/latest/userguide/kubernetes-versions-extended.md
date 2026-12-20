

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Reviewing release notes for Kubernetes versions on extended support

Amazon Elastic Kubernetes Service (Amazon EKS) supports Kubernetes versions longer than they are supported upstream, with standard support for Kubernetes minor versions for 14 months from the time they are released in Amazon EKS, and extended support for Kubernetes minor versions for an additional 12 months of support (26 total months for each version).

This topic gives important changes to be aware of for each Kubernetes version in extended support. When upgrading, carefully review the changes that have occurred between the old and new versions for your cluster.

**Note**  
If you roll back from a version under standard support to a version under extended support, extended support charges resume for that cluster.

## Kubernetes 1.34
<a name="kubernetes-1-34"></a>

Kubernetes `1.34` is now available in Amazon EKS. For more information about Kubernetes `1.34`, see the [official release announcement](https://kubernetes.io/blog/2025/08/27/kubernetes-v1-34-release/).

**Important**  
Containerd updated to 2.1 in Version 1.34 for launch.  
If you experience any issues after upgrade, check the [containerd 2.1 release notes](https://github.com/containerd/containerd/releases/tag/v2.1.0).
 AWS is not releasing an EKS-optimized Amazon Linux 2 AMI for Kubernetes 1.34.  
 AWS encourages you to migrate to Amazon Linux 2023. Learn how to [Upgrade from Amazon Linux 2 to Amazon Linux 2023](al2023.md).
For more information, see [Amazon Linux 2 AMI deprecation](#al2-ami-deprecation).
Kubernetes support for [AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/) remains stable and generally available. Starting with Kubernetes version `1.34`, AppArmor profiles specified in the Pod or container `securityContext` are no longer copied to the deprecated `container.apparmor.security.beta.kubernetes.io/` annotations. If your workloads or tooling read these annotations, update them to read the `appArmorProfile` field in the `securityContext` instead.
VolumeAttributesClass (VAC) graduates to generally available (GA) in Kubernetes 1.34, migrating from the beta API (`storage.k8s.io/v1beta1`) to the stable API (`storage.k8s.io/v1`).  
If you use the EBS CSI driver with AWS-managed sidecar containers (from [CSI Components](https://gallery.ecr.aws/csi-components) on the ECR Gallery), volume modification continues to work on Amazon EKS 1.31-1.33 clusters. AWS will patch the sidecars to support beta VAC APIs until the end of Amazon EKS 1.33 standard support (July 29, 2026).
If you self-manage your CSI sidecar containers, you might need to pin to older sidecar versions on pre-1.34 clusters to maintain VAC functionality.
To use GA VolumeAttributesClass features (such as modification rollback), upgrade to Amazon EKS 1.34 or later.
External JWT Signer for Service Account Tokens is promoted to beta. When using external signers, the --service-account-extend-token-expiration flag is no longer fully respected. The API server enforces the minimum expiration between the desired extension (1 year) and the external signer’s limit (24 hours).  
Amazon EKS recommends using [bound service account tokens](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/#bound-service-account-tokens), which are automatically mounted and rotated by Kubernetes.
+  **Dynamic Resource Allocation (DRA) Core APIs (GA)** – Dynamic Resource Allocation has graduated to stable, enabling efficient management of specialized hardware like GPUs through standardized allocation interfaces—simplifying resource management for hardware accelerators and improving utilization of specialized resources.
+  **Projected ServiceAccount Tokens for Kubelet (Beta)** – This enhancement improves security by using short-lived credentials for container image pulls instead of long-lived secrets—reducing the risk of credential exposure and strengthening the overall security posture of your clusters.
+  **Pod-level Resource Requests and Limits (Beta)** – This feature simplifies resource management by allowing shared resource pools for multi-container Pods—enabling more efficient resource allocation and utilization for complex applications with multiple containers.
+  **Mutable CSI Node Allocatable Count (Beta)** – The `MutableCSINodeAllocatableCount` feature gate is enabled by default in Amazon EKS 1.34, making the CSINode max attachable volume count attribute mutable and introducing a mechanism to update it dynamically based on user configuration at the CSI driver level. These updates can be triggered either by periodic intervals or by failure detection, enhancing the reliability of stateful Pod scheduling by addressing mismatches between reported and actual attachment capacity on nodes.
  + For more information, see [Kubernetes v1.34: Mutable CSI Node Allocatable Count](https://kubernetes.io/blog/2025/09/11/kubernetes-v1-34-mutable-csi-node-allocatable-count/) on the *Kubernetes Blog*.
+  **Deprecation Notice—cgroup driver configuration** – Manual cgroup driver configuration is being deprecated in favor of automatic detection.
  +  **Customer impact** – If you currently set the `--cgroup-driver` flag manually in your kubelet configuration, you should prepare to remove this configuration.
  +  **Required action** – Plan to update node bootstrap scripts and custom AMI configurations to remove manual cgroup driver settings before the feature is removed in a future Kubernetes release.
  + For more information, see the [cgroup driver documentation](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/configure-cgroup-driver/).

For the complete Kubernetes `1.34` changelog, see [CHANGELOG-1.34.md](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.34.md) on GitHub.

## Kubernetes 1.33
<a name="kubernetes-1-33"></a>

Kubernetes `1.33` is now available in Amazon EKS. For more information about Kubernetes `1.33`, see the [official release announcement](https://kubernetes.io/blog/2025/04/23/kubernetes-v1-33-release/).

**Important**  
The Dynamic Resource Allocation *beta* Kubernetes API is enabled.  
This beta API improves the experience of scheduling and monitoring workloads that require resources such as GPUs.
The beta API is defined by the Kubernetes community, and might change in future versions of Kubernetes.
Carefully review [Feature stages](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/#feature-stages) in the Kubernetes documentation to understand the implications of using beta APIs.
 AWS is not releasing an EKS-optimized Amazon Linux 2 AMI for Kubernetes 1.33.  
 AWS encourages you to migrate to Amazon Linux 2023. Learn how to [Upgrade from Amazon Linux 2 to Amazon Linux 2023](al2023.md).
For more information, see [Amazon Linux 2 AMI deprecation](#al2-ami-deprecation).
Amazon EKS updated containerd from 1.7 to 2.1 in the Amazon EKS optimized Amazon Linux 2023 AMIs, starting with [AMI release v20251016](https://github.com/awslabs/amazon-eks-ami/releases/tag/v20251016).  
The containerd 2.0 release removes or deprecates some features and configuration settings that containerd 1.7 supports. If you experience issues after you update your AMIs, see the [containerd 2.0 documentation](https://github.com/containerd/containerd/blob/v2.1.0/docs/containerd-2.0.md) and the [containerd 2.1 release notes](https://github.com/containerd/containerd/releases/tag/v2.1.0).
+  **In-Place Pod Resource Resize (Beta)** – Kubernetes 1.33 promotes in-place resource resize to beta. This allows dynamic updates to CPU and memory resources for existing Pods without restarts, enabling vertical scaling of stateful workloads with zero downtime.
+  **Sidecar Containers Now Stable** – Sidecar containers have graduated to stable. They are implemented as special init containers with `restartPolicy: Always` that start before application containers, run throughout the Pod lifecycle, and support probes for operational state signaling.
  + For more information, see [Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) in the *Kubernetes Documentation*.
+  **Endpoints API Deprecation** – The Endpoints API is now officially deprecated and will return warnings when accessed—migrate workloads and scripts to use the EndpointSlices API instead, which supports modern features like dual-stack networking and handles multiple EndpointSlices per Service.
  + For more information, see [Kubernetes v1.33: Continuing the transition from Endpoints to EndpointSlice](https://kubernetes.io/blog/2025/04/24/endpoints-deprecation/) on the *Kubernetes Blog*.
+  **Elastic Fabric Adapter Support** – The default security group for Amazon EKS clusters now supports Elastic Fabric Adapter (EFA) traffic. The default security group has a new outbound rule that allows EFA traffic with the destination of the same security group. This allows EFA traffic within the cluster.
  + For more information, see [Elastic Fabric Adapter for AI/ML and HPC workloads on Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html) in the *Amazon Elastic Compute Cloud User Guide*.

For the complete Kubernetes `1.33` changelog, see [CHANGELOG-1.33.md](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.33.md) on GitHub.

## Kubernetes 1.32
<a name="kubernetes-1-32"></a>

Kubernetes `1.32` is now available in Amazon EKS. For more information about Kubernetes `1.32`, see the [official release announcement](https://kubernetes.io/blog/2024/12/11/kubernetes-v1-32-release/).

**Important**  
The `flowcontrol.apiserver.k8s.io/v1beta3` API version of FlowSchema and PriorityLevelConfiguration has been removed in version `1.32`. If you are using these APIs, you must update your configurations to use the latest supported version before upgrading.
ServiceAccount `metadata.annotations[kubernetes.io/enforce-mountable-secrets]` has been deprecated in version `1.32` and will be removed in a future Kubernetes minor version release. To isolate access to mounted secrets, use separate namespaces.
Kubernetes version `1.32` is the last version for which Amazon EKS will release Amazon Linux 2 (AL2) AMIs. From version `1.33` onwards, Amazon EKS will continue to release Amazon Linux 2023 (AL2023) and Bottlerocket based AMIs.
Amazon EKS updated containerd from 1.7 to 2.1 in the Amazon EKS optimized Amazon Linux 2023 AMIs, starting with [AMI release v20251023](https://github.com/awslabs/amazon-eks-ami/releases/tag/v20251023).  
The containerd 2.0 release removes or deprecates some features and configuration settings that containerd 1.7 supports. If you experience issues after you update your AMIs, see the [containerd 2.0 documentation](https://github.com/containerd/containerd/blob/v2.1.0/docs/containerd-2.0.md) and the [containerd 2.1 release notes](https://github.com/containerd/containerd/releases/tag/v2.1.0).
The Amazon Linux 2 AMIs stay on containerd 1.7.
+ The Memory Manager feature has graduated to Generally Available (GA) status in Kubernetes version `1.32`. This enhancement provides more efficient and predictable memory allocation for containerized applications, particularly beneficial for workloads with specific memory requirements.
+ PersistentVolumeClaims (PVCs) created by StatefulSets now include automatic cleanup functionality. When PVCs are no longer needed, they will be automatically deleted while maintaining data persistence during StatefulSet updates and node maintenance operations. This feature simplifies storage management and helps prevent orphaned PVCs in your cluster.
+ Custom Resource Field Selector functionality has been introduced, allowing you to add field selectors to custom resources. This feature provides the same filtering capabilities available for built-in Kubernetes objects to custom resources, enabling more precise and efficient resource filtering and promoting better API design practices.

For the complete Kubernetes `1.32` changelog, see [CHANGELOG-1.32.md](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.32.md) on GitHub.

### Anonymous authentication changes
<a name="_anonymous_authentication_changes"></a>

Starting with Amazon EKS `1.32`, anonymous authentication is restricted to the following API server health check endpoints:
+  `/healthz` 
+  `/livez` 
+  `/readyz` 

Requests to any other endpoint using the `system:unauthenticated` user will receive a `401 Unauthorized` HTTP response. This security enhancement helps prevent unintended cluster access that could occur due to misconfigured RBAC policies.

**Note**  
The `public-info-viewer` RBAC role continues to apply for the preceding health check endpoints.

### Amazon Linux 2 AMI deprecation
<a name="al2-ami-deprecation"></a>

Kubernetes version `1.32` is the last version for which Amazon EKS released AL2 AMIs. From version `1.33` onwards, Amazon EKS will continue to release AL2023 and Bottlerocket based AMIs. For more information, see [Guide to EKS AL2 & AL2-Accelerated AMIs transition features](eks-ami-deprecation-faqs.md).