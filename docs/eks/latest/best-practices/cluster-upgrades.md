

# Best practices for cluster upgrades

**Note**  
 [Explore](https://awsworkshop.io/eks?trk=4a9b4147-2490-4c63-bc9f-f8a84b122c8c&sc_channel=el) best practices through Amazon EKS workshops.

This topic describes how to plan and execute an Amazon Elastic Kubernetes Service (Amazon EKS) cluster upgrade strategy. It also describes how to upgrade self-managed nodes, managed node groups, Karpenter nodes, and Fargate nodes. It does not include guidance on EKS Anywhere, self-managed Kubernetes, AWS Outposts, or AWS Local Zones.

## Cluster upgrade overview for Amazon EKS
<a name="overview"></a>

A Kubernetes version encompasses both the control plane and the data plane. To make sure that your cluster operates smoothly, we recommend that both the control plane and the data plane run the same [Kubernetes minor version](https://kubernetes.io/releases/version-skew-policy/#supported-versions), such as 1.24. Although AWS manages and upgrades the control plane, updating the worker nodes in the data plane is your responsibility.

A Kubernetes version has two components:
+  **Control plane** – The version of the control plane is determined by the Kubernetes API server. In Amazon EKS clusters, AWS takes care of managing this component. You can initiate control plane upgrades through the AWS API.
+  **Data plane** – The data plane version is associated with the Kubelet versions running on your individual nodes. It’s possible to have nodes in the same cluster running different versions. You can check the versions of all nodes by running `kubectl get nodes`.

### Application of the shared responsibility model to cluster upgrades
<a name="understand-how-the-shared-responsibility-model-applies-to-cluster-upgrades"></a>

You are responsible for initiating upgrade for both cluster control plane as well as the data plane. For more information, see [Initiate a cluster upgrade](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html). When you initiate a cluster upgrade, AWS manages upgrading the cluster control plane. You are responsible for upgrading the data plane, including Fargate pods and [add-ons](#upgrade-addons). You must validate and plan upgrades for workloads running on your cluster to make sure that their availability and operations are not impacted after cluster upgrade.

### Cluster upgrade strategies
<a name="upgrade-clusters-in-place"></a>

Amazon EKS supports two broad upgrade strategies: an in-place upgrade, described here, and a blue/green cluster replacement.

Amazon EKS supports an in-place cluster upgrade strategy. This maintains cluster resources and keeps cluster configuration consistent (for example, API endpoint, OpenID Connect (OIDC), elastic network interfaces (ENIs), load balancers). This is less disruptive for cluster users, and it will use the existing workloads and resources in the cluster without requiring you to redeploy workloads or migrate external resources (for example, DNS, storage).

When performing an in-place cluster upgrade, it is important to note that only one minor version upgrade can be executed at a time (for example, from 1.24 to 1.25).

This means that if you need to update multiple versions, a series of sequential upgrades is required. Sequential upgrades are more complicated to plan and carry a higher risk of downtime. In this situation, see [Evaluating the Blue/Green upgrade strategy](#bluegreen).

## Cluster upgrade process summary
<a name="cluster-upgrade-process-summary"></a>

<a name="upgrade-your-control-plane-and-data-plane-in-sequence"></a>To upgrade a cluster, you do the following:

1. Review the Kubernetes and Amazon EKS release notes. For more information, see [Creating an upgrade checklist](#usedocs).

1. (Optional) Create a backup of the cluster. For more information, see [Backing up the cluster before upgrading](#backup-the-cluster-before-upgrading).

1. Identify and remediate deprecated and removed API usage in your workloads. For more information, see [Identifying and remediating removed API usage](#identify-and-remediate-removed-api-usage-before-upgrading-the-control-plane).

1. Make sure that managed node groups, if used, are on the same Kubernetes version as the control plane. EKS managed node groups and nodes created by EKS Fargate profiles support two minor version skew between the control plane and data plane for Kubernetes version 1.27 and earlier. Starting 1.28 and later, EKS managed node groups and nodes created by EKS Fargate profiles support three minor version skew between control plane and data plane. For example, if your Amazon EKS control plane version is 1.28, you can safely use kubelet versions as old as 1.25. If your Amazon EKS version is 1.27, the oldest kubelet version you can use is 1.25. For more information, see [Confirming version compatibility with existing nodes and the control plane](#node-compatibility).

1. Upgrade the cluster control plane using the AWS console or CLI. For more information, see [Updating an existing cluster to a new Kubernetes version](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html) in the *Amazon EKS User Guide*.

1. Review add-on compatibility. Upgrade your Kubernetes add-ons and custom controllers, as required. For more information, see [Upgrading add-ons and components using the Kubernetes API](#upgrade-addons).

1. Update `kubectl`. For more information, see [Setting up kubectl and eksctl](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html) in the *Amazon EKS User Guide*.

1. Upgrade the cluster data plane. Upgrade your nodes to the same Kubernetes minor version as your upgraded cluster. For more information, see [Update a managed node group for your cluster](https://docs.aws.amazon.com/eks/latest/userguide/update-managed-node-group.html).

**Note**  
If your cluster uses EKS Auto Mode, you don’t need to upgrade your cluster data plane. After you upgrade the control plane, EKS Auto Mode marks the existing nodes as drifted and incrementally replaces them with nodes that run the new Kubernetes version. NodePool disruption budgets and pod disruption budgets can delay the replacement, but they don’t prevent it. Monitor the replacement to verify that it meets your operational requirements. For more information, see [Updating the Kubernetes version of an EKS Auto Mode cluster](https://docs.aws.amazon.com/eks/latest/userguide/auto-upgrade.html).

## Planning and preparing for an upgrade
<a name="planning-and-preparing-for-an-upgrade"></a>

If you’re planning to upgrade your Kubernetes version in Amazon EKS, put the following policies, tools, and procedures in place before you start an upgrade:
+  **Understand deprecation policies** – Gain a deep understanding of how the [Kubernetes deprecation policy](https://kubernetes.io/docs/reference/using-api/deprecation-policy/) works. Be aware of any upcoming changes that might affect your existing applications. Newer versions of Kubernetes often phase out certain APIs and features, potentially causing issues for running applications.
+  **Review the Kubernetes change log** – Thoroughly review the [Kubernetes change log](https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG) alongside [Amazon EKS Kubernetes versions](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) to understand any possible impact to your cluster, such as breaking changes that might affect your workloads.
+  **Assess cluster add-on compatibility** – Amazon EKS doesn’t automatically update an add-on when new versions are released or after you update your cluster to a new Kubernetes minor version. Review [Updating an add-on](https://docs.aws.amazon.com/eks/latest/userguide/managing-add-ons.html#updating-an-add-on) to understand the compatibility of any existing cluster add-ons with the cluster version you intend to upgrade to.
+  **Enable control plane logging** – Enable [control plane logging](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html) to capture logs, errors, or issues that can arise during the upgrade process. Consider reviewing these logs for any anomalies. Test cluster upgrades in a non-production environment or integrate automated tests into your continuous integration workflow to assess version compatibility with your applications, controllers, and custom integrations.
+  **Explore `eksctl` for cluster management** – Consider using [eksctl](https://eksctl.io/) to manage your EKS cluster. You can use it to update the control plane, manage add-ons, and handle worker node updates by default. For more information, see the [eksctl cluster upgrade documentation](https://eksctl.io/usage/cluster-upgrade/).
+  **Opt for EKS Auto Mode or managed node groups** – Streamline and automate worker node upgrades by using [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html) or [EKS managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html). These options simplify the process and reduce manual intervention.
+  **Use the `kubectl` convert plugin** – Use the [kubectl convert plugin](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-kubectl-convert-plugin) to facilitate the conversion of Kubernetes manifest files between different API versions. This can help make sure that your configurations remain compatible with the new Kubernetes version.

### Keeping your cluster up to date
<a name="keep-your-cluster-up-to-date"></a>

Staying current with Kubernetes updates is paramount for a secure and efficient Amazon EKS environment, reflecting the shared responsibility model in Amazon EKS. By integrating these strategies into your operational workflow, you’re positioning yourself to maintain up-to-date, secure clusters that take full advantage of the latest features and improvements. Tactics:
+  **Supported version policy** – Aligned with the Kubernetes community, Amazon EKS typically provides three active Kubernetes versions. A Kubernetes minor version is under standard support in Amazon EKS for the first 14 months after it’s released. After a version is past the end of standard support date, it enters extended support for the next 12 months. Amazon EKS issues deprecation notices at least 60 days before a version reaches its end of standard support date. For more information, see [Understanding the Kubernetes version lifecycle on Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) in the *Amazon EKS User Guide*.
+  **Auto-upgrade policy** – We strongly recommend staying in sync with Kubernetes updates in your EKS cluster. A Kubernetes version has a 26-month lifecycle: 14 months of standard support plus 12 months of extended support. After that, Amazon EKS automatically upgrades clusters on that version to the next version. Note that you can [disable extended support](https://docs.aws.amazon.com/eks/latest/userguide/disable-extended-support.html). Failure to proactively upgrade before a version’s end-of-life triggers an automatic upgrade, which can disrupt your workloads and systems. For more information, see [Amazon EKS version FAQs](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html#version-faqs) in the *Amazon EKS User Guide*.
+  **Create upgrade runbooks** – Establish a well-documented process for managing upgrades. As part of your proactive approach, develop runbooks and specialized tools tailored to your upgrade process. This not only enhances your preparedness but also simplifies complex transitions. Make it a standard practice to upgrade your clusters at least once a year. This practice aligns you with ongoing technological advancements, thereby boosting the efficiency and security of your environment.

### Reviewing the Amazon EKS release calendar
<a name="review-the-eks-release-calendar"></a>

Review the [Amazon EKS Kubernetes release calendar](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html#kubernetes-release-calendar) to learn when new versions are coming and when support for specific versions ends. Generally, Amazon EKS releases three minor versions of Kubernetes annually, and each minor version is supported for about 14 months. Additionally, review the upstream [Kubernetes release history](https://kubernetes.io/releases/) on the Kubernetes website.

### Creating an upgrade checklist
<a name="usedocs"></a>

The Amazon EKS Kubernetes [version documentation](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) includes a detailed list of changes for each version. Build a checklist for each upgrade. For specific Amazon EKS version upgrade guidance, review the documentation for notable changes and considerations for each version:
+  [Reviewing release notes for Kubernetes versions on standard support](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions-standard.html) 
+  [Reviewing release notes for Kubernetes versions on extended support](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions-extended.html) 

### Verifying basic Amazon EKS requirements
<a name="verify-basic-eks-requirements-before-upgrading"></a>

AWS requires certain resources in your account to complete the upgrade process. If these resources aren’t present, the cluster cannot be upgraded. A control plane upgrade requires the following resources:
+  **Available IP addresses** – Amazon EKS requires up to five available IP addresses from the subnets you specified when you created the cluster in order to update the cluster. If not, update your cluster configuration to include new cluster subnets prior to performing the version update.
+  **EKS IAM role** – The control plane AWS Identity and Access Management (IAM) role must still be present in the account with the necessary permissions.
+  **Encryption key access** – If your cluster has secret encryption enabled, then make sure that the cluster IAM role has permission to use the AWS Key Management Service (AWS KMS) key.

#### Verifying available IP addresses
<a name="upgrades-ips"></a>

Amazon EKS requires up to five available IP addresses from the subnets that you specified when you created your cluster.

**Tip**  
You can use the [VPC CNI Metrics Helper](https://github.com/aws/amazon-vpc-cni-k8s/blob/master/cmd/cni-metrics-helper/README.md) on the GitHub website to create a CloudWatch dashboard for VPC metrics.

**To verify that your subnets have enough IP addresses**

1. Verify that your subnets have enough IP addresses to upgrade the cluster by running the following command:

   ```
   CLUSTER=<cluster-name>
   aws ec2 describe-subnets --subnet-ids \
     $(aws eks describe-cluster --name ${CLUSTER} \
     --query 'cluster.resourcesVpcConfig.subnetIds' \
     --output text) \
     --query 'Subnets[*].[SubnetId,AvailabilityZone,AvailableIpAddressCount]' \
     --output table
   ```

   The command returns output similar to the following:

   ```
   ----------------------------------------------------
   |                  DescribeSubnets                 |
   +---------------------------+--------------+-------+
   |  subnet-0123456789abcdef0 |  us-east-1a  |  8184 |
   |  subnet-0123456789abcdef1 |  us-east-1b  |  8153 |
   |  subnet-0abcdef1234567890 |  us-east-1a  |  8120 |
   |  subnet-0abcdef1234567891 |  us-east-1b  |  8184 |
   +---------------------------+--------------+-------+
   ```

1. If you are running out of IP addresses in the subnets you specified during cluster creation, update your cluster subnets with the `UpdateClusterConfig` API before you begin the version upgrade. Make sure the new subnets:
   + Belong to the same set of Availability Zones selected during cluster creation
   + Belong to the same VPC provided during cluster creation

1. (Optional) If the IP addresses in the existing VPC CIDR block run out, associate additional CIDR blocks with your cluster VPC to expand your IP address pool. You can introduce additional private IP ranges (RFC 1918) or, if necessary, public IP ranges (non-RFC 1918). Add the new VPC CIDR blocks and allow the VPC refresh to complete before Amazon EKS can use the new CIDR, then update the subnets based on the new CIDR blocks.

#### Verifying the EKS IAM role
<a name="verify-eks-iam-role"></a>

**To verify that the IAM role is available and has the correct assume role policy in your account**

1. Enter the following commands:

   ```
   CLUSTER=<cluster-name>
   ROLE_ARN=$(aws eks describe-cluster --name ${CLUSTER} \
     --query 'cluster.roleArn' --output text)
   aws iam get-role --role-name ${ROLE_ARN##*/} \
     --query 'Role.AssumeRolePolicyDocument'
   ```

   The command returns an assume role policy document similar to the following:

   ```json
   {
       "Version": "2012-10-17",		 	 	 
       "Statement": [
           {
               "Effect": "Allow",
               "Principal": {
                   "Service": "eks.amazonaws.com"
               },
               "Action": "sts:AssumeRole"
           }
       ]
   }
   ```

### Confirming version compatibility with existing nodes and the control plane
<a name="node-compatibility"></a>

Before proceeding with a Kubernetes upgrade in Amazon EKS, it’s vital to make sure that your managed node groups, self-managed nodes, and the control plane are compatible. Compatibility is determined by the Kubernetes version you are using, and it varies based on different scenarios. Tactics:
+  **Kubernetes v1.28 or later** – Starting from Kubernetes version 1.28 and onwards, there’s a more lenient version policy for core components. Specifically, the supported skew between the Kubernetes API server and the kubelet has been extended by one minor version, going from n-2 to n-3. For example, if your Amazon EKS control plane version is 1.28, you can safely use kubelet versions as old as 1.25. This version skew is supported across [AWS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html), [managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html), and [self-managed nodes](https://docs.aws.amazon.com/eks/latest/userguide/worker.html). We highly recommend keeping your [Amazon Machine Image (AMI)](https://docs.aws.amazon.com/eks/latest/userguide/eks-optimized-amis.html) versions up-to-date for security reasons. Older kubelet versions might pose security risks from potential Common Vulnerabilities and Exposures (CVEs). Those risks could outweigh the benefits of running older versions.
+  **Kubernetes version earlier than 1.28** – If you are using a version older than v1.28, the supported skew between the API server and the kubelet is n-2. For example, if your Amazon EKS version is 1.27, the oldest kubelet version you can use is 1.25. This version skew is applicable across [AWS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html), [managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html), and [self-managed nodes](https://docs.aws.amazon.com/eks/latest/userguide/worker.html).

### Identifying and remediating removed API usage
<a name="identify-and-remediate-removed-api-usage-before-upgrading-the-control-plane"></a>

You should identify API usage of removed APIs before upgrading your Amazon EKS control plane. To do that we recommend using tools that can check a running cluster or static, rendered Kubernetes manifest files. Running the check against static manifest files is generally more accurate. If run against live clusters, these tools might return false positives.

A deprecated Kubernetes API does not mean the API has been removed. You should check the [Kubernetes deprecation policy](https://kubernetes.io/docs/reference/using-api/deprecation-policy/) to understand how API removal affects your workloads.

#### Cluster Insights
<a name="cluster-insights"></a>

 [Cluster Insights](https://docs.aws.amazon.com/eks/latest/userguide/cluster-insights.html) is a feature that provides findings on issues that might impact the ability to upgrade an EKS cluster to newer versions of Kubernetes. These findings are curated and managed by Amazon EKS and offer recommendations on how to remediate them. By using Cluster Insights, you can minimize the effort spent to upgrade to newer Kubernetes versions. For instructions about how to view insights of an Amazon EKS cluster, see [View cluster insights](https://docs.aws.amazon.com/eks/latest/userguide/view-cluster-insights.html) in the *Amazon EKS User Guide*.

#### Kube-no-trouble
<a name="kube-no-trouble"></a>

 [Kube-no-trouble](https://github.com/doitintl/kube-no-trouble), available on the GitHub website, is an open-source command-line utility with the command `kubent`. When you run `kubent` without any arguments it will use your current KubeConfig context and scan the cluster and print a report with what APIs will be deprecated and removed.

**To scan the cluster using Kube-no-trouble**

1. Enter the following command:

   ```
   kubent
   ```

   The following is an example output:

   ```
   4:17PM INF >>> Kube No Trouble `kubent` <<<
   4:17PM INF version 0.7.0 (git sha d1bb4e5fd6550b533b2013671aa8419d923ee042)
   4:17PM INF Initializing collectors and retrieving data
   4:17PM INF Target K8s version is 1.24.8-eks-ffeb93d
   4:l INF Retrieved 93 resources from collector name=Cluster
   4:17PM INF Retrieved 16 resources from collector name="Helm v3"
   4:17PM INF Loaded ruleset name=custom.rego.tmpl
   4:17PM INF Loaded ruleset name=deprecated-1-16.rego
   4:17PM INF Loaded ruleset name=deprecated-1-22.rego
   4:17PM INF Loaded ruleset name=deprecated-1-25.rego
   4:17PM INF Loaded ruleset name=deprecated-1-26.rego
   4:17PM INF Loaded ruleset name=deprecated-future.rego
   __________________________________________________________________________________________
   >>> Deprecated APIs removed in 1.25 <<<
   ------------------------------------------------------------------------------------------
   KIND                NAMESPACE     NAME             API_VERSION      REPLACE_WITH (SINCE)
   PodSecurityPolicy   <undefined>   eks.privileged   policy/v1beta1   <removed> (1.21.0)
   ```

You can also use `kubent` to scan static manifest files and Helm packages. We recommend running `kubent` as part of a continuous integration (CI) process to identify issues before manifests are deployed. Scanning manifests is also more accurate than scanning live clusters.

Kube-no-trouble provides a sample [Service Account and Role](https://github.com/doitintl/kube-no-trouble/blob/master/docs/k8s-sa-and-role-example.yaml) with the appropriate permissions for scanning the cluster.

#### Pluto
<a name="pluto"></a>

Another option is [pluto](https://pluto.docs.fairwinds.com/), which is similar to `kubent` because it supports scanning a live cluster, manifest files, Helm charts and has a GitHub Action you can include in your CI process.

**To scan the cluster using pluto**

1. Enter the following command:

   ```
   pluto detect-all-in-cluster
   ```

   The command prints output similar to the following:

   ```
   NAME             KIND                VERSION          REPLACEMENT   REMOVED   DEPRECATED   REPL AVAIL
   eks.privileged   PodSecurityPolicy   policy/v1beta1                 false     true         true
   ```

#### Additional monitoring resources
<a name="resources"></a>

You can also monitor for deprecated API usage directly by using Kubernetes API server metrics and control plane audit logs.

**To verify that your cluster doesn’t use deprecated APIs before the upgrade**

1. Monitor the `apiserver_requested_deprecated_apis` metric, available since Kubernetes v1.19, by running the following command:

   ```
   kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis
   ```

   The command returns output similar to the following:

   ```
   apiserver_requested_deprecated_apis{group="policy",removed_release="1.25",resource="podsecuritypolicies",subresource="",version="v1beta1"} 1
   ```

1. Monitor events in the [audit logs](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html) that have `k8s.io/deprecated` set to `true` by running the following commands:

   ```
   CLUSTER="<cluster-name>"
   QUERY_ID=$(aws logs start-query \
    --log-group-name /aws/eks/${CLUSTER}/cluster \
    --start-time $(date -u --date="-30 minutes" "+%s") # or date -v-30M "+%s" on MacOS \
    --end-time $(date "+%s") \
    --query-string 'fields @message | filter `annotations.k8s.io/deprecated`="true"' \
    --query queryId --output text)
   
   echo "Query started (query id: $QUERY_ID), please hold ..." && sleep 5 # give it some time to query
   
   aws logs get-query-results --query-id $QUERY_ID
   ```

   The command returns lines if deprecated APIs are in use, similar to the following:

   ```
   {
       "results": [
           [
               {
                   "field": "@message",
                   "value": "{\"kind\":\"Event\",\"apiVersion\":\"audit.k8s.io/v1\",\"level\":\"Request\",\"auditID\":\"a1b2c3d4-5678-90ab-cdef-EXAMPLE22222\",\"stage\":\"ResponseComplete\",\"requestURI\":\"/apis/policy/v1beta1/podsecuritypolicies?allowWatchBookmarks=true\\u0026resourceVersion=4131\\u0026timeout=9m19s\\u0026timeoutSeconds=559\\u0026watch=true\",\"verb\":\"watch\",\"user\":{\"username\":\"system:apiserver\",\"uid\":\"8aabfade-da52-47da-83b4-46b16cab30fa\",\"groups\":[\"system:masters\"]},\"sourceIPs\":[\"::1\"],\"userAgent\":\"kube-apiserver/v1.24.16 (linux/amd64) kubernetes/af930c1\",\"objectRef\":{\"resource\":\"podsecuritypolicies\",\"apiGroup\":\"policy\",\"apiVersion\":\"v1beta1\"},\"responseStatus\":{\"metadata\":{},\"code\":200},\"requestReceivedTimestamp\":\"2023-10-04T12:36:11.849075Z\",\"stageTimestamp\":\"2023-10-04T12:45:30.850483Z\",\"annotations\":{\"authorization.k8s.io/decision\":\"allow\",\"authorization.k8s.io/reason\":\"\",\"k8s.io/deprecated\":\"true\",\"k8s.io/removed-release\":\"1.25\"}}"
               },
   [...]
   ```

### Updating Kubernetes workloads with kubectl-convert
<a name="update-kubernetes-workloads-use-kubectl-convert-to-update-manifests"></a>

After you have identified what workloads and manifests need to be updated, you might need to change the resource type in your manifest files (for example, `PodSecurityPolicies` to `PodSecurityStandards`). This requires updating the resource specification and additional research depending on what resource is being replaced.

If the resource type is staying the same but API version needs to be updated you can use the `kubectl-convert` command to automatically convert your manifest files. For example, to convert an older Deployment to `apps/v1`. For more information, see [Install kubectl convert plugin](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-kubectl-convert-plugin) and [Migrate to non-deprecated APIs](https://kubernetes.io/docs/reference/using-api/deprecation-guide/#migrate-to-non-deprecated-apis) on the Kubernetes website.

### Configuring PodDisruptionBudgets and topologySpreadConstraints
<a name="configure-poddisruptionbudgets-and-topologyspreadconstraints-to-ensure-availability-of-your-workloads-while-the-data-plane-is-upgraded"></a>

Make sure that your workloads have the proper Kubernetes [PodDisruptionBudgets](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/#pod-disruption-budgets) and [topologySpreadConstraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints) to keep your workloads available while the data plane is upgraded. Not every workload requires the same level of availability so you need to validate the scale and requirements of your workload.

Make sure workloads are spread in multiple Availability Zones and on multiple hosts with topology spreads will give a higher level of confidence that workloads will migrate to the new data plane automatically without incident.

The following is an example workload that will always have 80% of replicas available and spread replicas across zones and hosts:

```
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: myapp
spec:
  minAvailable: "80%"
  selector:
    matchLabels:
      app: myapp
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 10
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - image: public.ecr.aws/eks-distro/kubernetes/pause:3.2
        name: myapp
        resources:
          requests:
            cpu: "1"
            memory: 256M
      topologySpreadConstraints:
      - labelSelector:
          matchLabels:
            app: host-zone-spread
        maxSkew: 2
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
      - labelSelector:
          matchLabels:
            app: host-zone-spread
        maxSkew: 2
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
```

 [AWS Resilience Hub](https://aws.amazon.com/resilience-hub/) has added Amazon EKS as a supported resource. Resilience Hub provides a single place to define, validate, and track the resilience of your applications so that you can avoid unnecessary downtime caused by software, infrastructure, or operational disruptions.

### Backing up the cluster before upgrading
<a name="backup-the-cluster-before-upgrading"></a>

New versions of Kubernetes introduce significant changes to your Amazon EKS cluster. You can roll back an upgrade within 7 days, but we recommend that you back up your cluster before upgrading.

You can back up your cluster with [AWS Backup](https://docs.aws.amazon.com/eks/latest/userguide/integration-backup.html), a fully managed service. You can also use [Velero](https://velero.io/), a community-supported open-source tool.

You can only create new clusters for Kubernetes versions currently supported by Amazon EKS. If the version your cluster is currently running is still supported and an upgrade fails, you can create a new cluster with the original version and restore the data plane. AWS resources, including IAM, are not included in the backup. You need to recreate these resources.

## Upgrading the control plane
<a name="upgrading-the-control-plane"></a>

After you plan and prepare, upgrade the cluster control plane first. Amazon EKS manages the control plane upgrade; you initiate it, then reconcile your add-ons and components.

### Upgrading add-ons and components using the Kubernetes API
<a name="upgrade-addons"></a>

Before you upgrade a cluster, you should understand what versions of Kubernetes components you are using. Inventory cluster components, and identify components that use the Kubernetes API directly. This includes critical cluster components such as monitoring and logging agents, cluster autoscalers, container storage drivers (for example, [EBS CSI](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html), [EFS CSI](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html)), ingress controllers, and any other workloads or add-ons that rely on the Kubernetes API directly.

**Tip**  
Critical cluster components are often installed in a `*-system` namespace.

**To identify components that use the Kubernetes API**

1. List the `*-system` namespaces in your cluster by running the following command:

   ```
   kubectl get ns | grep '-system'
   ```

1. After you identify the components that rely on the Kubernetes API, check their documentation for version compatibility and upgrade requirements. For example, see the [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.4/deploy/installation/) documentation for version compatibility. Some components might need to be upgraded or have their configuration changed before you proceed with a cluster upgrade. Some critical components to check include [CoreDNS](https://github.com/coredns/coredns), [kube-proxy](https://kubernetes.io/docs/concepts/overview/components/#kube-proxy), [VPC CNI](https://github.com/aws/amazon-vpc-cni-k8s), and storage drivers.

Clusters often contain many workloads that use the Kubernetes API and are required for workload functionality such as ingress controllers, continuous delivery systems, and monitoring tools. When you upgrade an EKS cluster, you must also upgrade your add-ons and third-party tools to make sure they are compatible.

See the following examples of common add-ons and their relevant upgrade documentation:
+  **Amazon VPC CNI** – For the recommended version of the Amazon VPC CNI add-on for each cluster version, see [Updating the Amazon VPC CNI plugin for Kubernetes self-managed add-on](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html). When installed as an Amazon EKS add-on, it can only be upgraded one minor version at a time.
+  **kube-proxy** – See [Updating the Kubernetes kube-proxy self-managed add-on](https://docs.aws.amazon.com/eks/latest/userguide/managing-kube-proxy.html).
+  **CoreDNS** – See [Updating the CoreDNS self-managed add-on](https://docs.aws.amazon.com/eks/latest/userguide/managing-coredns.html).
+  **AWS Load Balancer Controller** – The AWS Load Balancer Controller needs to be compatible with the Amazon EKS version you have deployed. See the [installation guide](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html) for more information.
+  **Amazon Elastic Block Store (Amazon EBS) Container Storage Interface (CSI) driver** – For installation and upgrade information, see [Managing the Amazon EBS CSI driver as an Amazon EKS add-on](https://docs.aws.amazon.com/eks/latest/userguide/managing-ebs-csi.html).
+  **Amazon Elastic File System (Amazon EFS) Container Storage Interface (CSI) driver** – For installation and upgrade information, see [Amazon EFS CSI driver](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html).
+  **Kubernetes Metrics Server** – For more information, see [metrics-server](https://kubernetes-sigs.github.io/metrics-server/) on GitHub.
+  **Kubernetes Cluster Autoscaler** – To upgrade the version of Kubernetes Cluster Autoscaler, change the version of the image in the deployment. The Cluster Autoscaler is tightly coupled with the Kubernetes scheduler. You will always need to upgrade it when you upgrade the cluster. Review the [GitHub releases](https://github.com/kubernetes/autoscaler/releases) to find the address of the latest release corresponding to your Kubernetes minor version.
+  **Karpenter** – For installation and upgrade information, see the [Karpenter documentation](https://karpenter.sh/docs/upgrading/) on the Karpenter website.

**Tip**  
You do not have to manually upgrade any of the capabilities of Amazon EKS Auto Mode, including the compute autoscaling, block storage, and load balancing capabilities.

### Migrating to EKS add-ons
<a name="migrate-to-eks-add-ons"></a>

Amazon EKS automatically installs add-ons such as the Amazon VPC CNI plugin for Kubernetes, `kube-proxy`, and CoreDNS for every cluster. Add-ons can be self-managed or installed as Amazon EKS add-ons. Amazon EKS add-ons is an alternate way to manage add-ons using the EKS API. For more information about the components available as Amazon EKS add-ons, see [Amazon EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html).

For instructions about how to check for existing Amazon EKS add-ons and to update them, see [Update an Amazon EKS add-on](https://docs.aws.amazon.com/eks/latest/userguide/updating-an-add-on.html) in the *Amazon EKS User Guide*.

**Important**  
EKS add-ons are not automatically upgraded during a control plane upgrade. You must initiate EKS add-on updates and select the desired version. When you select a version, keep the following in mind:  
You are responsible for selecting a compatible version from all available versions. For more information, see [add-on version compatibility](#upgrade-addons).
Amazon EKS add-ons can only be upgraded one minor version at a time.

For more information, see the [Amazon EKS add-ons advanced configuration](https://aws.amazon.com/blogs/containers/amazon-eks-add-ons-advanced-configuration/) blog post.

## Upgrading the data plane
<a name="upgrading-the-data-plane"></a>

After the control plane is upgraded, upgrade the data plane so your nodes run a compatible Kubernetes version. How you do this depends on how your nodes are managed.

### Using managed node groups or Karpenter to simplify data plane upgrades
<a name="use-managed-node-groups-or-karpenter-to-simplify-data-plane-upgrades"></a>

Managed node groups and Karpenter both simplify node upgrades, but they take different approaches.

Managed node groups automate the provisioning and lifecycle management of nodes. This means that you can create, automatically update, or terminate nodes with a single operation.

In the default configuration, Karpenter automatically creates new nodes using the latest compatible EKS-optimized AMI. As Amazon EKS releases updated EKS-optimized AMIs or the cluster is upgraded, Karpenter will automatically start using these images. Karpenter also implements [node expiry](#enable-node-expiry-for-karpenter-managed-nodes) to update nodes. Karpenter can be configured to use [custom AMIs](https://karpenter.sh/docs/concepts/nodeclasses/). If you use custom AMIs with Karpenter, you are responsible for the version of kubelet.

### Enabling node expiry for Karpenter managed nodes
<a name="enable-node-expiry-for-karpenter-managed-nodes"></a>

One way Karpenter implements node upgrades is using the concept of node expiry. This reduces the planning required for node upgrades. When you set a value for **ttlSecondsUntilExpired **in your provisioner, this activates node expiry. After nodes reach the defined age in seconds, they’re safely drained and deleted. This is true even if they’re in use, allowing you to replace nodes with newly provisioned upgraded instances. When a node is replaced, Karpenter uses the latest EKS-optimized AMIs. For more information, see [Disruption](https://karpenter.sh/docs/concepts/disruption/) on the Karpenter website.

Karpenter doesn’t automatically add jitter to this value. To prevent excessive workload disruption, define a [pod disruption budget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/), as shown in Kubernetes documentation.

If you configure **ttlSecondsUntilExpired **on a provisioner, this applies to existing nodes associated with the provisioner.

### Using the Drift feature for Karpenter managed nodes
<a name="use-drift-feature-for-karpenter-managed-nodes"></a>

The [Karpenter Drift feature](https://karpenter.sh/docs/concepts/disruption/#drift) can automatically upgrade the Karpenter-provisioned nodes to stay in-sync with the Amazon EKS control plane. Karpenter Drift currently needs to be enabled using a [feature gate](https://karpenter.sh/docs/reference/settings/#feature-gates). The Karpenter default configuration uses the latest EKS-optimized AMI for the same major and minor version as the EKS cluster’s control plane.

After an EKS cluster upgrade completes, the Karpenter Drift feature will detect that the Karpenter-provisioned nodes are using EKS-optimized AMIs for the previous cluster version and automatically cordon, drain, and replace those nodes. To support pods moving to new nodes, follow Kubernetes best practices by setting appropriate pod [resource quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) and using [pod disruption budgets](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) (PDB). Karpenter deprovisioning will pre-spin up replacement nodes based on the pod resource requests and will respect the PDBs when deprovisioning nodes.

### Using eksctl to automate upgrades for self-managed node groups
<a name="use-eksctl-to-automate-upgrades-for-self-managed-node-groups"></a>

Self managed node groups are EC2 instances that were deployed in your account and attached to the cluster outside of the Amazon EKS service. These are usually deployed and managed by some form of automation tooling. To upgrade self-managed node groups you should refer to your tools documentation.

For example, `eksctl` supports [deleting and draining self-managed nodes](https://docs.aws.amazon.com/eks/latest/eksctl/managing-nodegroups.html).

Some common tools include:
+  [eksctl](https://docs.aws.amazon.com/eks/latest/eksctl/nodegroup-upgrade.html) 
+  [kOps](https://kops.sigs.k8s.io/operations/updates_and_upgrades/) 
+  [EKS Blueprints](https://github.com/aws-ia/terraform-aws-eks-blueprints) 

### Restarting Fargate deployments after upgrading the control plane
<a name="restart-fargate-deployments-after-upgrading-the-control-plane"></a>

Because Fargate nodes aren’t upgraded in place, you redeploy the workloads running on them so that their pods move to the new Kubernetes version.

**To upgrade Fargate data plane nodes, redeploy the workloads**

1. Identify which workloads are running on Fargate nodes by listing all pods with the `-o wide` option. Any node name that begins with `fargate-` must be redeployed in the cluster.

1. Redeploy those workloads in the cluster.

## Evaluating the Blue/Green upgrade strategy
<a name="bluegreen"></a>

Some customers prefer to do a blue/green upgrade strategy. This can have benefits, but also includes downsides that should be considered.

Benefits include:
+ Possible to change multiple Amazon EKS versions at once (for example, 1.23 to 1.25)
+ Able to switch back to the old cluster
+ Creates a new cluster which can be managed with newer systems (for example, Terraform)
+ Workloads can be migrated individually

Some downsides include:
+ API endpoint and OIDC change which requires updating consumers (for example, `kubectl` and CI/CD)
+ Requires 2 clusters to be run in parallel during the migration, which can be expensive and limit region capacity
+ More coordination is needed if workloads depend on each other to be migrated together
+ Load balancers and external DNS cannot easily span multiple clusters

Although this strategy is possible to do, it is more expensive than an in-place upgrade and requires more time for coordination and workload migrations. It might be required in some situations and should be planned carefully.

With high degrees of automation and declarative systems such as GitOps, this might be easier to do. You will need to take additional precautions for stateful workloads so data is backed up and migrated to new clusters.

For more information, see the following blog posts:
+  [Kubernetes cluster upgrade: the blue-green deployment strategy](https://aws.amazon.com/blogs/containers/kubernetes-cluster-upgrade-the-blue-green-deployment-strategy/) 
+  [Blue/Green or Canary Amazon EKS clusters migration for stateless ArgoCD workloads](https://aws.amazon.com/blogs/containers/blue-green-or-canary-amazon-eks-clusters-migration-for-stateless-argocd-workloads/) 

## Preparing for version-specific changes
<a name="preparing-for-version-specific-changes"></a>

Some Kubernetes versions introduce breaking changes and feature removals that you must prepare for before upgrading. Review the changes for your target version and the guidance for specific removals.

### Tracking planned major changes in the Kubernetes project
<a name="track-planned-major-changes-in-the-kubernetes-project-think-ahead"></a>

Don’t look only at the next version. Review new versions of Kubernetes as they are released and identify major changes. For example, some applications directly used the Docker API, and support for Container Runtime Interface (CRI) for Docker (also known as Dockershim) was removed in Kubernetes `1.24`. This kind of change requires more time to prepare for.

Review all documented changes for the version that you’re upgrading to, and note any required upgrade steps. Also, note any requirements or procedures that are specific to Amazon EKS managed clusters. For more information, see the [Kubernetes changelog](https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG).

### Specific guidance on feature removals
<a name="specific-guidance-on-feature-removals"></a>

The following sections describe notable feature removals and the actions required for each.

#### Removal of Dockershim in 1.25
<a name="removal-of-dockershim-in-1-25-use-detector-for-docker-socket-dds"></a>

The EKS-optimized AMI for 1.25 no longer includes support for Dockershim. If you have a dependency on Dockershim (for example, if you are mounting the Docker socket), you will need to remove those dependencies before upgrading your worker nodes to 1.25. Find instances where you have a dependency on the Docker socket before upgrading to 1.25. We recommend using [Detector for Docker Socket (DDS)](https://github.com/aws-containers/kubectl-detector-for-docker-socket), a `kubectl` plugin.

#### Removal of PodSecurityPolicy in 1.25
<a name="removal-of-podsecuritypolicy-in-1-25-migrate-to-pod-security-standards-or-a-policy-as-code-solution"></a>

 `PodSecurityPolicy` was [deprecated in Kubernetes 1.21](https://kubernetes.io/blog/2021/04/06/podsecuritypolicy-deprecation-past-present-and-future/) and has been removed in Kubernetes 1.25. If you are using PodSecurityPolicy in your cluster, then you must migrate to the built-in Kubernetes Pod Security Standards (PSS) or to a policy-as-code solution before upgrading your cluster to version 1.25 to avoid interruptions to your workloads. For more information, see the following:
+  [Pod Security Standards (PSS) and Pod Security Admission (PSA)](https://docs.aws.amazon.com/eks/latest/best-practices/pod-security.html#_pod_security_solutions) in this guide
+  [PodSecurityPolicy Deprecation blog post](https://kubernetes.io/blog/2021/04/06/podsecuritypolicy-deprecation-past-present-and-future/) on the Kubernetes website

#### Deprecation of in-tree storage driver in 1.23
<a name="deprecation-of-in-tree-storage-driver-in-1-23-migrate-to-container-storage-interface-csi-drivers"></a>

The Container Storage Interface (CSI) was designed to help Kubernetes replace its existing, in-tree storage driver mechanisms. The Amazon EBS container storage interface (CSI) migration feature is enabled by default in Amazon EKS `1.23` and later clusters. If you have pods running on a version `1.22` or earlier cluster, then you must install the [Amazon EBS CSI driver](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) before updating your cluster to version `1.23` to avoid service interruption.

## Additional cluster upgrade tools
<a name="additional-cluster-upgrade-tools"></a>

The following tools can help you plan and validate cluster upgrades:
+  [ClowdHaus EKS Upgrade Guidance](https://clowdhaus.github.io/eksup/) – A CLI to aid in upgrading Amazon EKS clusters. It can analyze a cluster for any potential issues to remediate prior to upgrade.
+  [GoNoGo](https://github.com/FairwindsOps/GoNoGo) – An alpha-stage tool to determine the upgrade confidence of your cluster add-ons.