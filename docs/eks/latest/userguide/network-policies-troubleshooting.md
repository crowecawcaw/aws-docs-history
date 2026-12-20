

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Troubleshooting Kubernetes network policies for Amazon EKS

This is the troubleshooting guide for the network policy feature of the Amazon VPC CNI.

This guide covers:
+ Install information, CRD and RBAC permissions [New `policyendpoints` CRD and permissions](#network-policies-troubleshooting-permissions) 
+ Logs to examine when diagnosing network policy problems [Network policy logs](#network-policies-troubleshooting-flowlogs) 
+ Running the eBPF SDK collection of tools to troubleshoot
+ Known issues and solutions [Known issues and solutions](#network-policies-troubleshooting-known-issues) 

**Note**  
Network policies apply to pods that a controller creates and to pods that you create directly. Pods in the same namespace whose names are the same before the last hyphen share network policy rules. For more information, see [A network policy applies to pods that it doesn’t select](#network-policies-troubleshooting-standalone-pods). For more limitations of the network policies in the VPC CNI, see [Considerations](cni-network-policy.md#cni-network-policy-considerations).

You can troubleshoot and investigate network connections that use network policies by reading the [Network policy logs](#network-policies-troubleshooting-flowlogs) and by running tools from the [eBPF SDK](#network-policies-ebpf-sdk).

## New `policyendpoints` CRD and permissions
<a name="network-policies-troubleshooting-permissions"></a>
+ CRD: `policyendpoints.networking.k8s.aws` 
+ Kubernetes API: `apiservice` called `v1.networking.k8s.io` 
+ Kubernetes resource: `Kind: NetworkPolicy` 
+ RBAC: `ClusterRole` called `aws-node` (VPC CNI), `ClusterRole` called `eks:network-policy-controller` (network policy controller in EKS cluster control plane)

For network policy, the VPC CNI creates a new `CustomResourceDefinition` (CRD) called `policyendpoints.networking.k8s.aws`. The VPC CNI must have permissions to create the CRD and create CustomResources (CR) of this and the other CRD installed by the VPC CNI (`eniconfigs.crd.k8s.amazonaws.com`). Both of the CRDs are available in the [`crds.yaml` file](https://github.com/aws/amazon-vpc-cni-k8s/blob/master/charts/aws-vpc-cni/crds/customresourcedefinition.yaml) on GitHub. Specifically, the VPC CNI must have "get", "list", and "watch" verb permissions for `policyendpoints`.

The Kubernetes *Network Policy* is part of the `apiservice` called `v1.networking.k8s.io`, and this is `apiversion: networking.k8s.io/v1` in your policy YAML files. The VPC CNI `DaemonSet` must have permissions to use this part of the Kubernetes API.

The VPC CNI permissions are in a `ClusterRole` called `aws-node`. Note that `ClusterRole` objects aren’t grouped in namespaces. The following shows the `aws-node` of a cluster:

```bash
kubectl get clusterrole aws-node -o yaml
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  labels:
    app.kubernetes.io/instance: aws-vpc-cni
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: aws-node
    app.kubernetes.io/version: v1.19.4
    helm.sh/chart: aws-vpc-cni-1.19.4
    k8s-app: aws-node
  name: aws-node
rules:
- apiGroups:
  - crd.k8s.amazonaws.com
  resources:
  - eniconfigs
  verbs:
  - list
  - watch
  - get
- apiGroups:
  - ""
  resources:
  - namespaces
  verbs:
  - list
  - watch
  - get
- apiGroups:
  - ""
  resources:
  - pods
  verbs:
  - list
  - watch
  - get
- apiGroups:
  - ""
  resources:
  - nodes
  verbs:
  - list
  - watch
  - get
- apiGroups:
  - ""
  - events.k8s.io
  resources:
  - events
  verbs:
  - create
  - patch
  - list
- apiGroups:
  - networking.k8s.aws
  resources:
  - policyendpoints
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - networking.k8s.aws
  resources:
  - policyendpoints/status
  verbs:
  - get
- apiGroups:
  - vpcresources.k8s.aws
  resources:
  - cninodes
  verbs:
  - get
  - list
  - watch
  - patch
```

Also, a new controller runs in the control plane of each EKS cluster. The controller uses the permissions of the `ClusterRole` called `eks:network-policy-controller`. The following shows the `eks:network-policy-controller` of a cluster:

```bash
kubectl get clusterrole eks:network-policy-controller -o yaml
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  labels:
    app.kubernetes.io/name: amazon-network-policy-controller-k8s
  name: eks:network-policy-controller
rules:
- apiGroups:
  - ""
  resources:
  - namespaces
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - ""
  resources:
  - pods
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - ""
  resources:
  - services
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - networking.k8s.aws
  resources:
  - policyendpoints
  verbs:
  - create
  - delete
  - get
  - list
  - patch
  - update
  - watch
- apiGroups:
  - networking.k8s.aws
  resources:
  - policyendpoints/finalizers
  verbs:
  - update
- apiGroups:
  - networking.k8s.aws
  resources:
  - policyendpoints/status
  verbs:
  - get
  - patch
  - update
- apiGroups:
  - networking.k8s.io
  resources:
  - networkpolicies
  verbs:
  - get
  - list
  - patch
  - update
  - watch
```

## Network policy logs
<a name="network-policies-troubleshooting-flowlogs"></a>

Each decision by the VPC CNI whether connections are allowed or denied by a network policy is logged in *flow logs*. The network policy logs on each node include the flow logs for every pod that has a network policy. Network policy logs are stored at `/var/log/aws-routed-eni/network-policy-agent.log`. The following example is from a `network-policy-agent.log` file:

```bash
{"level":"info","timestamp":"2023-05-30T16:05:32.573Z","logger":"ebpf-client","msg":"Flow Info: ","Src
IP":"192.168.87.155","Src Port":38971,"Dest IP":"64.6.160","Dest
Port":53,"Proto":"UDP","Verdict":"ACCEPT"}
```

Network policy logs are disabled by default. To enable the network policy logs, follow these steps:

**Note**  
Network policy logs require an additional 1 vCPU for the `aws-network-policy-agent` container in the VPC CNI `aws-node` `DaemonSet` manifest.

### Amazon EKS add-on
<a name="cni-network-policy-flowlogs-addon"></a>

 ** AWS Management Console **   

1. Open the [Amazon EKS console](https://console.aws.amazon.com/eks/home#/clusters).

1. In the left navigation pane, select **Clusters**, and then select the name of the cluster that you want to configure the Amazon VPC CNI add-on for.

1. In the left navigation pane, choose **Add-ons**.

1. Select the box in the top right of the add-on box and then choose **Edit**.

1. On the **Configure {{Amazon VPC CNI}} ** page:

   1. Select a `v1.14.0-eksbuild.3` or later version in the **Version** dropdown list.

   1. Expand the **Optional configuration settings**.

   1. Enter the top-level JSON key `"nodeAgent":` and value is an object with a key `"enablePolicyEventLogs":` and value of `"true"` in **Configuration values**. The resulting text must be a valid JSON object. The following example shows network policy and the network policy logs are enabled, and the network policy logs are sent to CloudWatch Logs:

      ```json
      {
          "enableNetworkPolicy": "true",
          "nodeAgent": {
              "enablePolicyEventLogs": "true"
          }
      }
      ```

The following screenshot shows an example of this scenario.

![<shared id="consolelong"/> showing the VPC CNI add-on with network policy and CloudWatch Logs in the optional configuration.](https://docs.aws.amazon.com/eks/latest/userguide/images/console-cni-config-network-policy-logs.png)


 AWS CLI  

1. Run the following AWS CLI command. Replace `my-cluster` with the name of your cluster and replace the IAM role ARN with the role that you are using.

   ```shell
   aws eks update-addon --cluster-name my-cluster --addon-name vpc-cni --addon-version v1.14.0-eksbuild.3 \
       --service-account-role-arn arn:aws:iam::123456789012:role/AmazonEKSVPCCNIRole \
       --resolve-conflicts PRESERVE --configuration-values '{"nodeAgent": {"enablePolicyEventLogs": "true"}}'
   ```

### Self-managed add-on
<a name="cni-network-policy-flowlogs-selfmanaged"></a>

Helm  
If you have installed the Amazon VPC CNI plugin for Kubernetes through `helm`, you can update the configuration to write the network policy logs.  

1. Run the following command to enable network policy.

   ```shell
   helm upgrade --set nodeAgent.enablePolicyEventLogs=true aws-vpc-cni --namespace kube-system eks/aws-vpc-cni
   ```

kubectl  
If you have installed the Amazon VPC CNI plugin for Kubernetes through `kubectl`, you can update the configuration to write the network policy logs.  

1. Open the `aws-node` `DaemonSet` in your editor.

   ```bash
   kubectl edit daemonset -n kube-system aws-node
   ```

1. Replace the `false` with `true` in the command argument `--enable-policy-event-logs=false` in the `args:` in the `aws-network-policy-agent` container in the VPC CNI `aws-node` `DaemonSet` manifest.

   ```yaml
        - args:
           - --enable-policy-event-logs=true
   ```

### Log only denied connections
<a name="cni-network-policy-flowlogs-deny-only"></a>

To log only the connections that a network policy denies, set `enablePolicyEventLogs` to `deny-only`. The following table shows the accepted values.


| Value | Behavior | 
| --- | --- | 
|  `false` (default) | No policy decision logs. | 
|  `true`  | Logs `ACCEPT` and `DENY` verdicts. | 
|  `deny-only`  | Logs `DENY` verdicts only. The network policy agent doesn’t emit `ACCEPT` events, so there are no `ACCEPT` entries in `network-policy-agent.log` and no `ACCEPT` events in CloudWatch Logs. | 

 `deny-only` requires Amazon VPC CNI add-on version `v1.23.4-eksbuild.1` or later, which includes network policy agent `v1.6.0`. If you manage the node agent yourself, use network policy agent `v1.6.0` or later.

 AWS CLI  

```shell
aws eks update-addon --cluster-name my-cluster --addon-name vpc-cni \
    --resolve-conflicts PRESERVE --configuration-values '{"nodeAgent": {"enablePolicyEventLogs": "deny-only"}}'
```

Helm  

```shell
helm upgrade --set nodeAgent.enablePolicyEventLogs=deny-only aws-vpc-cni --namespace kube-system eks/aws-vpc-cni
```

kubectl  

```yaml
     - args:
        - --enable-policy-event-logs=deny-only
```

### Send network policy logs to Amazon CloudWatch Logs
<a name="network-policies-cloudwatchlogs"></a>

You can monitor the network policy logs using services such as Amazon CloudWatch Logs. You can use the following methods to send the network policy logs to CloudWatch Logs.

For EKS clusters, the policy logs will be located under `/aws/eks/{{cluster-name}}/cluster/` and for self-managed K8S clusters, the logs will be placed under `/aws/k8s-cluster/cluster/`.

#### Send network policy logs with Amazon VPC CNI plugin for Kubernetes
<a name="network-policies-cwl-agent"></a>

If you enable network policy, a second container is added to the `aws-node` pods for a *node agent*. This node agent can send the network policy logs to CloudWatch Logs.

**Note**  
Only the network policy logs are sent by the node agent. Other logs made by the VPC CNI aren’t included.

##### Prerequisites
<a name="cni-network-policy-cwl-agent-prereqs"></a>
+ Add the following permissions as a stanza or separate policy to the IAM role that you are using for the VPC CNI.

  ```json
  {
      "Version":"2012-10-17",		 	 	 
      "Statement": [
          {
              "Sid": "VisualEditor0",
              "Effect": "Allow",
              "Action": [
                  "logs:DescribeLogGroups",
                  "logs:CreateLogGroup",
                  "logs:CreateLogStream",
                  "logs:PutLogEvents"
              ],
              "Resource": "*"
          }
      ]
  }
  ```

##### Amazon EKS add-on
<a name="cni-network-policy-cwl-agent-addon"></a>

 ** AWS Management Console **   

1. Open the [Amazon EKS console](https://console.aws.amazon.com/eks/home#/clusters).

1. In the left navigation pane, select **Clusters**, and then select the name of the cluster that you want to configure the Amazon VPC CNI add-on for.

1. In the left navigation pane, choose **Add-ons**.

1. Select the box in the top right of the add-on box and then choose **Edit**.

1. On the **Configure {{Amazon VPC CNI}} ** page:

   1. Select a `v1.14.0-eksbuild.3` or later version in the **Version** dropdown list.

   1. Expand the **Optional configuration settings**.

   1. Enter the top-level JSON key `"nodeAgent":` and value is an object with a key `"enableCloudWatchLogs":` and value of `"true"` in **Configuration values**. The resulting text must be a valid JSON object. The following example shows network policy and the network policy logs are enabled, and the logs are sent to CloudWatch Logs:

      ```json
      {
          "enableNetworkPolicy": "true",
          "nodeAgent": {
              "enablePolicyEventLogs": "true",
              "enableCloudWatchLogs": "true",
          }
      }
      ```
The following screenshot shows an example of this scenario.

![<shared id="consolelong"/> showing the VPC CNI add-on with network policy and CloudWatch Logs in the optional configuration.](https://docs.aws.amazon.com/eks/latest/userguide/images/console-cni-config-network-policy-logs-cwl.png)


 ** AWS CLI**   

1. Run the following AWS CLI command. Replace `my-cluster` with the name of your cluster and replace the IAM role ARN with the role that you are using.

   ```shell
   aws eks update-addon --cluster-name my-cluster --addon-name vpc-cni --addon-version v1.14.0-eksbuild.3 \
       --service-account-role-arn arn:aws:iam::123456789012:role/AmazonEKSVPCCNIRole \
       --resolve-conflicts PRESERVE --configuration-values '{"nodeAgent": {"enablePolicyEventLogs": "true", "enableCloudWatchLogs": "true"}}'
   ```

##### Self-managed add-on
<a name="cni-network-policy-cwl-agent-selfmanaged"></a>

 **Helm**   
If you have installed the Amazon VPC CNI plugin for Kubernetes through `helm`, you can update the configuration to send network policy logs to CloudWatch Logs.  

1. Run the following command to enable network policy logs and send them to CloudWatch Logs.

   ```shell
   helm upgrade --set nodeAgent.enablePolicyEventLogs=true --set nodeAgent.enableCloudWatchLogs=true aws-vpc-cni --namespace kube-system eks/aws-vpc-cni
   ```

 **kubectl**   

1. Open the `aws-node` `DaemonSet` in your editor.

   ```bash
   kubectl edit daemonset -n kube-system aws-node
   ```

1. Replace the `false` with `true` in two command arguments `--enable-policy-event-logs=false` and `--enable-cloudwatch-logs=false` in the `args:` in the `aws-network-policy-agent` container in the VPC CNI `aws-node` `DaemonSet` manifest.

   ```yaml
        - args:
           - --enable-policy-event-logs=true
           - --enable-cloudwatch-logs=true
   ```

#### Send network policy logs with a Fluent Bit `DaemonSet`
<a name="network-policies-cwl-fluentbit"></a>

If you are using Fluent Bit in a `DaemonSet` to send logs from your nodes, you can add configuration to include the network policy logs from network policies. You can use the following example configuration:

```toml
    [INPUT]
        Name              tail
        Tag               eksnp.*
        Path              /var/log/aws-routed-eni/network-policy-agent*.log
        Parser            json
        DB                /var/log/aws-routed-eni/flb_npagent.db
        Mem_Buf_Limit     5MB
        Skip_Long_Lines   On
        Refresh_Interval  10
```

## Included eBPF SDK
<a name="network-policies-ebpf-sdk"></a>

The Amazon VPC CNI plugin for Kubernetes installs eBPF SDK collection of tools on the nodes. You can use the eBPF SDK tools to identify issues with network policies. For example, the following command lists the programs that are running on the node.

```bash
sudo /opt/cni/bin/aws-eks-na-cli ebpf progs
```

To run this command, you can use any method to connect to the node.

## Known issues and solutions
<a name="network-policies-troubleshooting-known-issues"></a>

The following sections describe known issues with the Amazon VPC CNI network policy feature and their solutions.

### Network policy logs generated despite enable-policy-event-logs set to false
<a name="network-policies-troubleshooting-policy-event-logs"></a>

 **Issue**: EKS VPC CNI is generating network policy logs even when the `enable-policy-event-logs` setting is set to `false`.

 **Solution**: The `enable-policy-event-logs` setting only controls the policy "decision" logs (set to `false` they are off, and with `deny-only` only `DENY` verdicts are logged), but it won’t disable all Network Policy agent logging. This behavior is documented in the [aws-network-policy-agent README](https://github.com/aws/aws-network-policy-agent/) on GitHub. To completely disable logging, you might need to adjust other logging configurations.

### Denied connections use up the instance connection tracking allowance
<a name="network-policies-troubleshooting-tcp-reset-on-deny"></a>

 **Issue**: A large number of connection attempts that a network policy denies, for example through a Network Load Balancer, causes `conntrack_allowance_exceeded` on the instance. By default, the network policy agent drops a denied TCP connection attempt silently, and EC2 keeps the connection’s tracking state for about two minutes on both the client’s and the server’s instance.

 **Solution**: Turn on `enableTcpResetOnDeny` (agent flag `--enable-tcp-reset-on-deny`). The network policy agent then answers a denied TCP connection attempt (SYN) with a TCP reset (RST) instead of dropping it. The client sees "connection refused" at once instead of a timeout, and EC2 can free the connection’s tracking state on both instances at once. Only the initial SYN is answered. Other denied packets are still dropped. The setting is `false` by default.

A reset tells the sender that the address exists and that a network policy blocks it, which a silent drop doesn’t. Turn on this setting only where the denied traffic comes from inside your own network, such as internal services. Leave it off where pods are reachable from the internet or from other networks that you don’t control.

This setting requires Amazon VPC CNI add-on version `v1.23.4-eksbuild.1` or later, which includes network policy agent `v1.6.0`. If you manage the node agent yourself, use network policy agent `v1.6.0` or later.

 AWS CLI  

```shell
aws eks update-addon --cluster-name my-cluster --addon-name vpc-cni \
    --resolve-conflicts PRESERVE --configuration-values '{"nodeAgent": {"enableTcpResetOnDeny": "true"}}'
```

Helm  

```shell
helm upgrade --set nodeAgent.enableTcpResetOnDeny=true aws-vpc-cni --namespace kube-system eks/aws-vpc-cni
```

kubectl  

```yaml
     - args:
        - --enable-tcp-reset-on-deny=true
```

### Network policy map cleanup issues
<a name="network-policies-troubleshooting-map-cleanup"></a>

 **Issue**: Problems with network `policyendpoint` still existing and not being cleaned up after pods are deleted.

 **Solution**: This issue was caused by a problem with the VPC CNI add-on version 1.19.3-eksbuild.1. Update to a newer version of the VPC CNI add-on to resolve this issue.

### Network policies aren’t applied
<a name="network-policies-troubleshooting-policyendpoint"></a>

 **Issue**: Network policy feature is enabled in the Amazon VPC CNI plugin, but network policies are not being applied correctly.

If you make a network policy `kind: NetworkPolicy` and it doesn’t affect the pod, check that the policyendpoint object was created in the same namespace as the pod. If there aren’t `policyendpoint` objects in the namespaces, the network policy controller (part of the EKS cluster) was unable to create network policy rules for the network policy agent (part of the VPC CNI) to apply.

 **Solution**: The solution is to fix the permissions of the VPC CNI (`ClusterRole` : `aws-node`) and the network policy controller (`ClusterRole` : `eks:network-policy-controller`) and to allow these actions in any policy enforcement tool such as Kyverno. Ensure that Kyverno policies are not blocking the creation of `policyendpoint` objects. See previous section for the necessary permissions in [New `policyendpoints` CRD and permissions](#network-policies-troubleshooting-permissions).

### Pods don’t return to default deny state after policy deletion in strict mode
<a name="network-policies-troubleshooting-strict-mode-fallback"></a>

 **Issue**: When network policies are enabled in strict mode, pods start with a default deny policy. After policies are applied, traffic is allowed to the specified endpoints. However, when policies are deleted, the pod doesn’t return to the default deny state and instead goes to a default allow state.

 **Solution**: This issue was fixed in the VPC CNI release 1.19.3, which included the network policy agent 1.2.0 release. After the fix, with strict mode enabled, once policies are removed, the pod will fall back to the default deny state as expected.

### Security Groups for Pods startup latency
<a name="network-policies-troubleshooting-sgfp-latency"></a>

 **Issue**: When using the Security Groups for Pods feature in EKS, there is increased pod startup latency.

 **Solution**: The latency is due to rate limiting in the resource controller from API throttling on the `CreateNetworkInterface` API, which the VPC resource controller uses to create branch ENIs for the pods. Check your account’s API limits for this operation and consider requesting a limit increase if needed.

### FailedScheduling due to insufficient vpc.amazonaws.com/pod-eni
<a name="network-policies-troubleshooting-insufficient-pod-eni"></a>

 **Issue**: Pods fail to schedule with the error: `FailedScheduling 2m53s (x28 over 137m) default-scheduler 0/5 nodes are available: 5 Insufficient vpc.amazonaws.com/pod-eni. preemption: 0/5 nodes are available: 5 No preemption victims found for incoming pod.` 

 **Solution**: As with the previous issue, assigning Security Groups to pods increases pod scheduling latency and it can increase beyond the CNI threshold for time to add each ENI, causing failures to start pods. This is expected behavior when using Security Groups for Pods. Consider the scheduling implications when designing your workload architecture.

### IPAM connectivity issues and segmentation faults
<a name="network-policies-troubleshooting-systemd-udev"></a>

 **Issue**: Multiple errors occur including IPAM connectivity issues, throttling requests, and segmentation faults:
+  `Checking for IPAM connectivity …​` 
+  `Throttling request took 1.047064274s` 
+  `Retrying waiting for IPAM-D` 
+  `panic: runtime error: invalid memory address or nil pointer dereference` 

 **Solution**: This issue occurs if you install `systemd-udev` on AL2023, as the file is re-written with a breaking policy. This can happen when updating to a different `releasever` that has an updated package or manually updating the package itself. Avoid installing or updating `systemd-udev` on AL2023 nodes.

### Failed to find device by name error
<a name="network-policies-troubleshooting-device-not-found"></a>

 **Issue**: Error message: `{"level":"error","ts":"2025-02-05T20:27:18.669Z","caller":"ebpf/bpf_client.go:578","msg":"failed to find device by name eni9ea69618bf0: %!w(netlink.LinkNotFoundError={0xc000115310})"}` 

 **Solution**: This issue has been identified and fixed in the latest versions of the Amazon VPC CNI network policy agent (v1.2.0). Update to the latest version of the VPC CNI to resolve this issue.

### CVE vulnerabilities in Multus CNI image
<a name="network-policies-troubleshooting-cve-multus"></a>

 **Issue**: Enhanced EKS ImageScan CVE Report identifies vulnerabilities in the Multus CNI image version v4.1.4-eksbuild.2\_thick.

 **Solution**: Update to the new version of the Multus CNI image and the new Network Policy Controller image, which have no vulnerabilities. The scanner can be updated to address the vulnerabilities found in the previous version.

### Flow Info DENY verdicts in logs
<a name="network-policies-troubleshooting-flow-info-deny"></a>

 **Issue**: Network policy logs show DENY verdicts: `{"level":"info","ts":"2024-11-25T13:34:24.808Z","logger":"ebpf-client","caller":"events/events.go:193","msg":"Flow Info: ","Src IP":"","Src Port":9096,"Dest IP":"","Dest Port":56830,"Proto":"TCP","Verdict":"DENY"}` 

 **Solution**: This issue has been resolved in the new version of the Network Policy Controller. Update to the latest EKS platform version to resolve logging issues.

### Pod-to-pod communication issues after migrating from Calico
<a name="network-policies-troubleshooting-calico-migration"></a>

 **Issue**: After upgrading an EKS cluster to version 1.30 and switching from Calico to Amazon VPC CNI for network policy, pod-to-pod communication fails when network policies are applied. Communication is restored when network policies are deleted.

 **Solution**: The network policy agent in the VPC CNI can’t have as many ports specified as Calico does. Instead, use port ranges in the network policies. The maximum number of unique combinations of ports for each protocol in each `ingress:` or `egress:` selector in a network policy is 24. Use port ranges to reduce the number of unique ports and avoid this limitation.

### A network policy applies to pods that it doesn’t select
<a name="network-policies-troubleshooting-standalone-pods"></a>

 **Issue**: A pod is blocked or allowed by a network policy that doesn’t select it.

 **Solution**: The network policy agent identifies a pod by its namespace and the part of its name before the last hyphen (`-`). Pods on the same node that share this identifier share one set of network policy rules. The agent applies the rules of every policy that selects any of these pods to all of them. For example, a pod named `db-debug` that you create directly shares the identifier `db` with the pod `db-0` of a StatefulSet named `db`. A policy that selects only `db-debug` also applies to `db-0`. The shared rules can remain on the other pods after you delete the selected pod.

To give each pod only the policies that select it, make the part of each pod name before the last hyphen unique in its namespace. You can also create the pods with a controller such as a Deployment. For more information, see [Considerations](cni-network-policy.md#cni-network-policy-considerations) and [aws-network-policy-agent issue \#327](https://github.com/aws/aws-network-policy-agent/issues/327) on GitHub.