

# Setting up OTel Container Insights on Red Hat OpenShift on AWS (ROSA)

OTel Container Insights supports Red Hat OpenShift Service on AWS (ROSA) with hosted control planes (HCP). You deploy it with the Amazon CloudWatch Observability Helm chart. On ROSA, the CloudWatch agent sends OpenTelemetry Protocol (OTLP) metrics and logs to CloudWatch. You can query the metrics with PromQL.

Because ROSA is not an Amazon EKS cluster, you install OTel Container Insights with the Amazon CloudWatch Observability Helm chart. The Amazon CloudWatch Observability EKS add-on is available only on Amazon EKS. On ROSA, the CloudWatch agent gets its permissions from the worker node instance role. This differs from the Amazon EKS Helm path, which uses IAM roles for service accounts (IRSA) and an OpenID Connect (OIDC) provider.

This page describes OTel Container Insights. For more information about the Enhanced Container Insights (Classic) setup on ROSA, see [Setting up Container Insights on Red Hat OpenShift on AWS (ROSA)](deploy-container-insights-RedHatOpenShift.md).

The ROSA deployment is distinguished by two Helm values: `k8sMode=ROSA` and `otelContainerInsights.enabled=true`.

## Prerequisites
<a name="container-insights-eks-otel-rosa-prereqs"></a>

Before you deploy OTel Container Insights on ROSA, verify that you meet the following requirements.
+ A running ROSA cluster with hosted control planes (HCP), and the `rosa`, `oc`, and `helm` CLIs installed
+ A user with the `cluster-admin` role, for example from `rosa create admin -c {{cluster-name}}`
+ AWS credentials that can modify IAM roles in the cluster's AWS account
+ Version 8.0.0 or later of the Amazon CloudWatch Observability Helm chart, where the `otelContainerInsights` values are available

## Step 1: Grant CloudWatch permissions to the worker nodes
<a name="container-insights-eks-otel-rosa-step1"></a>

On ROSA, the agent uses the worker node instance role to authenticate to CloudWatch. Attach the `CloudWatchAgentServerPolicy` managed policy to the ROSA HCP worker role. With default account roles, that role is `ManagedOpenShift-HCP-ROSA-Worker-Role`. If you used a custom prefix, substitute your own prefix in the role name.

When you attach the managed policy to the worker node instance role, these CloudWatch permissions apply to the entire node, not only to the agent. This is a broader grant than the agent alone requires. On ROSA, the agent uses the node instance role for credentials because this path does not use IAM roles for service accounts (IRSA). To limit which workloads on the node can use these permissions, see the following security recommendation.

**To grant CloudWatch permissions to the worker nodes**
+ Attach the `CloudWatchAgentServerPolicy` managed policy to the worker role.

  ```bash
  aws iam attach-role-policy \
    --role-name ManagedOpenShift-HCP-ROSA-Worker-Role \
    --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
  ```

**Important**  
The agent authenticates through the worker node instance role by way of the instance metadata service (IMDS). Any pod that runs on these nodes and can reach IMDS can assume that role. Such a pod gains the same CloudWatch write permissions as the agent.  
To limit this exposure, we recommend that you require IMDSv2 (token-backed sessions) on the worker nodes. Also restrict the IMDSv2 hop limit so that pods that don't use host networking can't reach the node credentials. You can also block pod access to the instance metadata endpoint.

## Step 2: Install the Helm chart
<a name="container-insights-eks-otel-rosa-step2"></a>

Install the Amazon CloudWatch Observability Helm chart with OTel Container Insights enabled for ROSA.

**To install the Helm chart**

1. Add the AWS Observability Helm chart repository and update it.

   ```bash
   helm repo add aws-observability https://aws-observability.github.io/helm-charts
   helm repo update aws-observability
   ```

1. Install the chart. Replace {{cluster-name}} with the name of your ROSA cluster, and replace the example Region (`us-east-1`) with your own Region.

   ```bash
   helm install amazon-cloudwatch-observability \
     aws-observability/amazon-cloudwatch-observability \
     --namespace amazon-cloudwatch \
     --create-namespace \
     --set clusterName={{cluster-name}} \
     --set region={{us-east-1}} \
     --set k8sMode=ROSA \
     --set otelContainerInsights.enabled=true
   ```

**Important**  
Omit the `--wait` flag. The node-exporter DaemonSet does not become ready on its own until you apply the Security Context Constraints (SCC) workaround in Step 3. With `--wait`, Helm times out and marks the release `failed`, even though it created every resource.

## Step 3: Apply the node-exporter SCC workaround
<a name="container-insights-eks-otel-rosa-step3"></a>

This step is required on OpenShift. OpenShift Security Context Constraints (SCCs) block the node-exporter DaemonSet because it uses hostPath volumes and a host port. The chart creates the `cloudwatch-agent-scc` SCC. It lists only the `cloudwatch-agent` service account as a user, not the `node-exporter-service-acct` service account that runs the DaemonSet. The following manifest binds a correctly scoped Role that grants `use` on `cloudwatch-agent-scc` to `node-exporter-service-acct`.

**To apply the node-exporter SCC workaround**

1. Save the following manifest to a file named `node-exporter-scc-rbac.yaml`.

   ```yaml
   # Allow the chart's node-exporter DaemonSet to use cloudwatch-agent-scc.
   # The amazon-cloudwatch-observability chart creates cloudwatch-agent-scc but
   # only lists the cloudwatch-agent service account as a user. When
   # otelContainerInsights.enabled=true, the node-exporter DaemonSet runs as
   # node-exporter-service-acct and is rejected by every SCC.
   apiVersion: rbac.authorization.k8s.io/v1
   kind: Role
   metadata:
     name: use-cloudwatch-agent-scc
     namespace: amazon-cloudwatch
   rules:
     - apiGroups: ["security.openshift.io"]
       resources: ["securitycontextconstraints"]
       resourceNames: ["cloudwatch-agent-scc"]
       verbs: ["use"]
   ---
   apiVersion: rbac.authorization.k8s.io/v1
   kind: RoleBinding
   metadata:
     name: node-exporter-use-cloudwatch-agent-scc
     namespace: amazon-cloudwatch
   roleRef:
     apiGroup: rbac.authorization.k8s.io
     kind: Role
     name: use-cloudwatch-agent-scc
   subjects:
     - kind: ServiceAccount
       name: node-exporter-service-acct
       namespace: amazon-cloudwatch
   ```

1. Apply the manifest.

   ```bash
   oc apply -f node-exporter-scc-rbac.yaml
   ```

1. Restart the node-exporter DaemonSet so that its pods are admitted under the SCC.

   ```bash
   oc rollout restart ds/node-exporter -n amazon-cloudwatch
   ```

1. Wait for the rollout to finish.

   ```bash
   oc rollout status ds/node-exporter -n amazon-cloudwatch
   ```

## Step 4: Verify the installation
<a name="container-insights-eks-otel-rosa-step4"></a>

Confirm that the agent pods are running and that the agent sends metrics to CloudWatch.

**To verify the installation**

1. Confirm that every pod shows `Running` status and the expected SCC.

   ```bash
   oc get pods -n amazon-cloudwatch \
     -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,SCC:.metadata.annotations.openshift\\.io/scc
   ```

   The agent, cluster scraper, Fluent Bit, and node-exporter pods are admitted under `cloudwatch-agent-scc`. The operator and kube-state-metrics pods run under `restricted-v2`.

1. Confirm that the agent exports OTLP metrics.

   ```bash
   oc logs -n amazon-cloudwatch ds/cloudwatch-agent | grep -E 'otlphttp/cw_k8s_ci_v0_metrics_dest'
   ```

   Matching log lines confirm that the agent is exporting OTLP metrics.

1. Confirm that metrics appear in the `ContainerInsights` namespace. Replace the example Region (`us-east-1`) with your own Region, and replace {{cluster-name}} with the name of your ROSA cluster.

   ```bash
   aws cloudwatch list-metrics \
     --region {{us-east-1}} \
     --namespace ContainerInsights \
     --dimensions Name=ClusterName,Value={{cluster-name}} \
     --recently-active PT3H \
     --query 'Metrics[].MetricName' \
     --output text
   ```

   The command returns the metric names published to the `ContainerInsights` namespace for your cluster.

When these checks pass, OTel Container Insights is running on your ROSA cluster and sending metrics and logs to CloudWatch.

**Log groups created**

The setup creates the following log groups, where {{cluster-name}} is the name of your ROSA cluster:
+ `/aws/containerinsights/{{cluster-name}}/application`
+ `/aws/containerinsights/{{cluster-name}}/performance`
+ `/aws/otel/containerinsights/{{cluster-name}}/application`

## Known issues and workarounds
<a name="container-insights-eks-otel-rosa-known-issues"></a>

Be aware of the following known issues when you deploy OTel Container Insights on ROSA.

### SCC ClusterRole uses the wrong API group
<a name="container-insights-eks-otel-rosa-ki-scc-clusterrole"></a>

The chart creates a ClusterRole named `system:openshift:scc:cloudwatch-agent-scc` that uses the empty API group (`""`) instead of `security.openshift.io`, and it sets no `resourceNames`. As a result, running `oc adm policy add-scc-to-user cloudwatch-agent-scc` for this SCC is a no-op: it reports success but grants nothing. Use the scoped Role binding in Step 3 instead.

If you already ran `oc adm policy add-scc-to-user`, delete the ineffective binding.

```bash
oc delete rolebinding system:openshift:scc:cloudwatch-agent-scc -n amazon-cloudwatch
```

### OTLP endpoint rejects Summary datapoints
<a name="container-insights-eks-otel-rosa-ki-summary"></a>

The CloudWatch OTLP metrics endpoint rejects OpenTelemetry Summary-type datapoints, and the agent logs periodic partial-success warnings. Other metric types in the same batch are still accepted. Any Summary metrics from scraped sources are dropped. This behavior is not specific to ROSA.

### CRI parse errors on empty log lines
<a name="container-insights-eks-otel-rosa-ki-cri"></a>

The agent logs CRI parse errors for empty log lines from some OpenShift system pods, for example `kube-multus`. Only those empty lines are skipped, and other logs are unaffected.

### Transient SCC race at install
<a name="container-insights-eks-otel-rosa-ki-scc-race"></a>

Right after you run `helm install`, Fluent Bit might briefly log `FailedCreate` SCC events, because the DaemonSet can be created before the SCC exists. The DaemonSet controller retries, and the pods are admitted once the SCC exists. No action is needed.