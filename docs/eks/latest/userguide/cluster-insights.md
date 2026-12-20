

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Prepare for Kubernetes version upgrades and troubleshoot misconfigurations with cluster insights

Amazon EKS cluster insights provide detection of issues and recommendations to resolve them to help you manage your cluster. Every Amazon EKS cluster undergoes automatic, recurring checks against an Amazon EKS curated list of insights. These *insight checks* are fully managed by Amazon EKS and offer recommendations on how to address any findings.

## Cluster insight types
<a name="cluster-insight-types"></a>
+  **Configuration insights**: Identifies misconfigurations in your EKS Hybrid Nodes setup that could impair functionality of your cluster or workloads.
+  **Upgrade insights**: Identifies issues that could impact your ability to upgrade to new versions of Kubernetes.
+  **Rollback readiness insights**: Identifies issues that could impact your ability to roll back to a previous Kubernetes version after an upgrade.
+  **CA rotation insights**: Identifies worker nodes that aren’t ready for the activation of a successor certificate authority (CA) during a CA rotation.

## Considerations
<a name="cluster-insight-considerations"></a>
+  **Frequency**: Amazon EKS refreshes cluster insights every 24 hours, or you can manually refresh them to see the latest status. For example, you can manually refresh cluster insights after addressing an issue to see if the issue was resolved.
+  **Permissions**: Amazon EKS automatically creates a cluster access entry for cluster insights in every EKS cluster. This entry gives EKS permission to view information about your cluster. Amazon EKS uses this information to generate the insights. For more information, see [AmazonEKSClusterInsightsPolicy](access-policy-permissions.md#access-policy-permissions-AmazonEKSClusterInsightsPolicy).
+  **Rollback readiness availability**: Rollback readiness insights are only available for clusters that have been upgraded within the last 7 days. After the 7-day rollback eligibility window expires, these insights are no longer generated for the cluster.
+  **CA rotation insight scope**: The CA rotation insight reports on EKS Auto Mode nodes, AWS Fargate, and managed node groups that use an Amazon EKS-optimized AMI, including node groups that use a custom launch template. It doesn’t report on managed node groups that use a custom AMI, self-managed nodes, Karpenter-controlled nodes outside of EKS Auto Mode, or Amazon EKS Hybrid Nodes.

## Use cases
<a name="cluster-insights-use-cases"></a>

Cluster insights in Amazon EKS provide automated checks to help maintain the health, reliability, and optimal configuration of your Kubernetes clusters. Below are key use cases for cluster insights, including upgrade readiness and configuration troubleshooting.

### Upgrade insights
<a name="_upgrade_insights"></a>

Upgrade insights are a specific type of insight checks within cluster insights. These checks return insights related to Kubernetes version upgrade readiness. Amazon EKS runs upgrade insight checks on every EKS cluster.

**Important**  
Amazon EKS has temporarily rolled back a feature that would require you to use a `--force` flag to upgrade your cluster when there were certain cluster insight issues. For more information, see [Temporary rollback of enforcing upgrade insights on update cluster version](https://github.com/aws/containers-roadmap/issues/2570) on GitHub.  
For more information about updating your cluster, see [Step 3: Updating the cluster control plane](update-cluster.md#update-cluster-control-plane).

Before updating your cluster Kubernetes version, you can use the **Cluster insights** tab of the **Cluster monitoring** page in the [Amazon EKS console](https://console.aws.amazon.com/eks/home#/clusters). If your cluster has identified issues, review them and make appropriate fixes. The issues include links to Amazon EKS and Kubernetes documentation. After fixing the issue, refresh cluster insights on-demand to fetch the latest insights. If all issues have been resolved, [update your cluster](update-cluster.md).

Amazon EKS returns insights related to Kubernetes version upgrade readiness. Upgrade insights identify possible issues that could impact Kubernetes cluster upgrades. This minimizes the effort that administrators spend preparing for upgrades and increases the reliability of applications on newer Kubernetes versions. Clusters are automatically scanned by Amazon EKS against a list of possible Kubernetes version upgrade impacting issues. Amazon EKS frequently updates the list of insight checks based on reviews of changes made in each Kubernetes version release.

**CRD version deprecation not detected**  
The deprecated API checks in upgrade insights evaluate usage of built-in Kubernetes APIs. They don’t currently detect usage of deprecated custom resource versions that a CustomResourceDefinition (CRD) defines. This applies even when the CRD marks a version as deprecated. Before you upgrade, review the CRDs installed on your cluster separately. For more information about custom resources and version deprecation, see [Custom resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) and [Version deprecation](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definition-versioning/#version-deprecation) in the Kubernetes documentation.

Amazon EKS upgrade insights speed up the testing and verification process for new versions. They also allow cluster administrators and application developers to leverage the newest Kubernetes capabilities by highlighting concerns and offering remediation advice.

### Configuration insights
<a name="_configuration_insights"></a>

EKS cluster insights automatically scans Amazon EKS clusters with hybrid nodes to identify configuration issues impairing Kubernetes control plane-to-webhook communication, kubectl commands like exec and logs, and more. Configuration insights surface issues and provide remediation recommendations, accelerating the time to a fully functioning hybrid nodes setup.

### Rollback readiness insights
<a name="_rollback_readiness_insights"></a>

Rollback readiness insights are a specific type of insight checks within cluster insights. These checks return insights related to Kubernetes version rollback readiness. Amazon EKS runs rollback readiness insight checks on clusters that have been upgraded within the last 7 days. Rollback readiness insights are point-in-time checks—they reflect the cluster state at the time of evaluation, not continuously.

After upgrading your cluster Kubernetes version, you can use the **Cluster insights** tab of the **Cluster monitoring** page in the Amazon EKS console to review rollback readiness insights in the **Rollback readiness insights** group. If your cluster has identified issues, review them and make appropriate fixes. The issues include links to Amazon EKS and Kubernetes documentation. After fixing the issue, refresh cluster insights on-demand to fetch the latest insights. If all issues have been resolved, you can proceed with the rollback.

Amazon EKS returns insights related to Kubernetes version rollback readiness under the `ROLLBACK_READINESS` category. Rollback readiness insights identify possible issues that could impact a Kubernetes cluster version rollback. This minimizes the effort that administrators spend preparing for rollbacks and increases the reliability of reverting to a previous version. Clusters are automatically scanned by Amazon EKS against a list of possible rollback-impacting issues, including API usage compatibility (which covers incompatibility checks during API version graduation where a previous API version is removed, new resources that do not exist in the desired version, and new field or enum changes), cluster health, kubelet and kube-proxy version skew, EKS managed add-on compatibility, and for Auto Mode clusters, disruption budget and annotation checks.

**Note**  
Rollback readiness insights only check EKS-managed add-on versions. For self-managed add-ons, or if you have overridden the version of a managed add-on outside of the EKS add-on lifecycle, insights do not detect version incompatibilities. You are responsible for validating compatibility of those add-ons with the target version before rolling back.

Insights with ERROR or UNKNOWN status block the rollback until the issue is resolved. You can use the `--force` flag to bypass insight checks if you choose to proceed at your own risk. Insights with WARNING status are advisory and do not prevent rollback. For more information, see [Roll back a cluster to a previous Kubernetes version](rollback-cluster.md).

### CA rotation insights
<a name="cluster-insights-ca-rotation"></a>

During a CA rotation, you update the worker nodes that you manage so that they trust the successor CA before it’s activated. Worker nodes that don’t trust the successor CA lose connectivity to the cluster API server after activation. The **CA rotation worker node status** insight shows whether your worker nodes are ready, along with a recommended action. In the Amazon EKS console, it appears on the **CA rotation insight** tab. In the EKS API, its category is `CA_ROTATION`. For more information about CA rotation, see [Rotate the EKS cluster certificate authority (CA)](certificate-authority-rotation.md).

 AWS updates EKS Auto Mode nodes and AWS Fargate automatically during CA distribution, so they always report a passing status. For managed node groups that use an Amazon EKS-optimized AMI, the insight reports whether each node group has been replaced since the successor CA was distributed. The following table shows how the insight reports on each worker node type.


| Worker node type | What the insight reports | 
| --- | --- | 
| EKS Auto Mode nodes | Always passing. AWS updates these nodes. | 
|  AWS Fargate | Always passing. AWS updates Fargate. | 
| Managed node groups that use an Amazon EKS-optimized AMI, with or without a custom launch template | Whether each node group has been replaced to trust the successor CA. | 
| Managed node groups that use a custom AMI | The insight doesn’t report on these nodes. | 
| Self-managed nodes | The insight doesn’t report on these nodes. | 
| Karpenter-controlled nodes outside of EKS Auto Mode | The insight doesn’t report on these nodes. | 
| Amazon EKS Hybrid Nodes | The insight doesn’t report on these nodes. | 

A passing status covers only the worker node types that the insight reports on. For the other types, update the nodes by following the steps in [Rotate the EKS cluster certificate authority (CA)](certificate-authority-rotation.md).

The CA rotation insight uses the following statuses:
+  **Passing**: No action is required. Either no CA rotation on your cluster requires action, or the worker nodes that the insight reports on are ready.
+  **Warning**: A successor CA is scheduled for activation, and one or more managed node groups haven’t been replaced to trust it. Replace those node groups before the activation date.
+  **Error**: A managed node group wasn’t replaced before the successor CA was activated. Nodes in the group can’t communicate with the cluster API server. Perform a rolling update of the node group to restore connectivity.
+  **Unknown**: Amazon EKS can’t determine the status. Refresh the insight later, or contact AWS Support.

To view the CA rotation insight in the Amazon EKS console, choose the **CA rotation insight** tab on the observability dashboard. For more information, see [View CA rotation insights (Console)](view-cluster-insights.md#view-ca-rotation-insights-console).

## Get started
<a name="_get_started"></a>

To see the list of insight checks performed and any relevant issues that Amazon EKS has identified, you can use the AWS Management Console, the AWS CLI, AWS SDKs, and Amazon EKS `ListInsights` API operation. To get started, see [View cluster insights](view-cluster-insights.md).