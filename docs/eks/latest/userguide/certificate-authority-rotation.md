

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Rotate the EKS cluster certificate authority (CA)

In public key infrastructure (PKI), a certificate authority (CA) is a trusted entity that issues and signs digital certificates. These certificates establish identity and enable encrypted communication between systems using TLS (Transport Layer Security). When a client connects to a server, the server presents a certificate signed by a CA. The client verifies the server’s certificate against the CAs it trusts before allowing the connection to proceed.

In Amazon Elastic Kubernetes Service (Amazon EKS), a CA is created for each EKS cluster at the time of cluster creation. This follows the same model as upstream Kubernetes: each EKS cluster has its own CA that signs certificates for the API server. This is what enables control plane components, worker nodes, and clients to authenticate to the API server and establish encrypted connections to the EKS cluster.

These certificate authorities (CAs) have a defined validity period. CA rotation is the process of replacing your EKS cluster’s certificate authority before it expires, ensuring your cluster remains operational and accessible. We have built-in safeguards that automatically manage this process. If you do not initiate CA rotation yourself, we will automatically append a successor CA and activate it before the outgoing CA expires, ensuring your cluster remains available.

During CA rotation, a successor CA is appended to your EKS cluster. EKS distributes the successor CA to all AWS managed components (control plane, [EKS Auto Mode](https://docs.aws.amazon.com/automode/automode.html) instances, and AWS Fargate nodes) automatically. You are responsible for updating the worker nodes that you manage (non-EKS Auto Mode, non-Fargate) and external clients (such as kubeconfig files and CI/CD pipelines) to trust the successor CA before it is activated. After the successor CA is activated, the EKS cluster transitions to signing certificates with the successor CA. The outgoing CA is then retired.

CA rotation is required for every EKS cluster because CAs have a finite validity period. The validity period depends on when the cluster’s CA was created. For more detail, see the frequently asked questions section. EKS safeguards ensure your cluster itself remains available throughout the rotation lifecycle, but a successful rotation also depends on you updating the worker nodes that you manage and external clients so they maintain connectivity after the successor CA is activated.

The APIs, console experience, notifications, and step-by-step guidance in the sections that follow are designed to support you through this process. The full scope of responsibilities is covered in the shared responsibility model section.

## How CA rotation works
<a name="_how_ca_rotation_works"></a>

CA rotation in Amazon EKS is a multi-stage process. We have automatic safeguards in place to preserve EKS cluster availability throughout the entire rotation lifecycle regardless of whether you act or not. A successful rotation, where all your components maintain connectivity, requires the steps described in the following sections.

### Stage 1: Append a successor CA
<a name="_stage_1_append_a_successor_ca"></a>

A successor CA is appended to the EKS cluster. From this point, the EKS cluster trusts both the outgoing CA and the successor CA simultaneously. Certificates continue to be issued by the outgoing CA. No disruption occurs.

You can append a successor CA yourself at any time using the AWS CLI, EKS API, Console, or infrastructure as code (IaC) such as AWS CloudFormation, as long as your cluster is in an active state. If you do not, we will automatically append one on your behalf.

The successor CA cannot be activated until AWS completes distribution to AWS managed components in EKS (Stage 2). This is the right time to start identifying the worker nodes and external clients that need to be updated. Identifying all systems that connect to your EKS cluster’s API server can take time, particularly in environments with multiple teams, CI/CD pipelines, and monitoring tools. Starting this process early gives you the most flexibility to coordinate updates on your own timeline.

### Stage 2: Distribute the successor CA
<a name="_stage_2_distribute_the_successor_ca"></a>

After the successor CA is appended, AWS updates managed components in your EKS cluster (the control plane, EKS Auto Mode instances, and AWS Fargate nodes) to recognize and trust both CAs. You can track the progress of this through the CA’s distribution status. The successor CA cannot be activated until distribution is complete.

After we have completed CA distribution to managed components, you are responsible for updating two groups: the worker nodes that you manage (non-EKS Auto Mode, non-Fargate) and external clients to trust the successor CA. This ensures they will continue to connect to the API server after the successor CA is activated. If any components are not updated before activation of the successor CA, CA rollback is available to restore connectivity while you complete the remaining updates.

### Stage 3: Activate the successor CA
<a name="_stage_3_activate_the_successor_ca"></a>

After we have completed distribution of the successor CA to all AWS managed components in EKS, the successor CA can be activated. We recommend activating the successor CA on your own timeline. Give yourself enough time to discover and update the worker nodes you manage and external clients to trust the successor CA. After activation of the successor CA, the EKS cluster issues certificates signed by the successor CA. The outgoing CA remains trusted but is no longer used for signing. A rollback window is available for a limited period after activation, allowing you to revert to the outgoing CA if needed. Rollback is covered in detail in a later section.

You can activate the successor CA yourself when you are confident the worker nodes that you manage and clients have been updated. If you do not, we will activate the successor CA automatically as the expiration deadline approaches.

### The dual trust period
<a name="_the_dual_trust_period"></a>

The time between appending a successor CA (Stage 1) and retiring the outgoing CA is called the dual trust period. During this time, the EKS cluster trusts both CAs simultaneously. This is what makes the rotation non-disruptive: components can be updated incrementally because the EKS cluster accepts certificates signed by either CA.

The dual trust period gives you time to identify and update all the worker nodes that you manage and external clients without needing to coordinate all changes simultaneously.

**Note**  
During the dual trust period, your cluster’s trust bundle contains two CAs. This is standard behavior for .pem-encoded trust bundles. Update applications that perform strict single-CA validation or CA pinning to accept multiple CAs before rotation begins.

The following diagram shows the trust bundle contents in each CA rotation phase. Before rotation, the trust bundle contains a single PEM block with the outgoing CA. During the dual trust period, it contains two PEM blocks with both the outgoing and successor CAs. After rotation, it contains a single PEM block with only the successor CA.

![Trust bundle contents across the three CA rotation phases.](https://docs.aws.amazon.com/eks/latest/userguide/images/ca-rotation-trust-bundle-phases.png)


It is important to understand how activation of the successor CA affects connectivity. When a client connects to the API server, it verifies the server’s identity by checking that the server’s certificate was signed by a CA it trusts.

After the successor CA is activated, the API server presents its certificate signed by the successor CA. Clients that have updated their trust bundle to include the successor CA will verify successfully and connect as normal. Clients that have not updated their trust bundle will not recognize the server’s certificate and will not be able to establish a connection.

The following diagram shows the TLS connection flow after successor CA activation. A connecting component initiates a TLS connection to the API server, and the API server presents a certificate signed by the successor CA. If the client’s trust bundle contains the successor CA, the connection succeeds; if it does not, the TLS handshake is rejected.

![TLS connection flow after successor CA activation.](https://docs.aws.amazon.com/eks/latest/userguide/images/ca-rotation-tls-connection-flow.png)


This is why updating worker nodes and external clients before activation of the successor CA is important: they need the successor CA in their trust bundle to verify the API server’s identity and connect. The dual trust period and CA rollback provide you time and a safety net to complete this.

The following diagram shows the three stages of CA rotation. In Stage 1 (Append), the successor CA is added and the cluster trusts both CAs. In Stage 2 (Distribute), AWS updates the managed components. In Stage 3 (Activate), the cluster signs with the successor CA, and rollback remains available.

![The three stages of CA rotation.](https://docs.aws.amazon.com/eks/latest/userguide/images/ca-rotation-three-stages.png)


## Shared responsibility model
<a name="_shared_responsibility_model"></a>

CA rotation in Amazon EKS follows the same shared responsibility model that applies broadly across AWS. AWS is responsible for the security and availability of the cloud infrastructure, and you are responsible for the security and configuration of your workloads within it. For more information about how shared responsibility applies to Amazon EKS, see the [EKS security best practices](https://docs.aws.amazon.com/eks/latest/best-practices/security.html).

In the context of CA rotation, this means:

### AWS is responsible for
<a name="shared_aws_is_responsible_for"></a>
+ Updating the EKS cluster control plane to trust and issue certificates from the successor CA
+ Updating EKS Auto Mode nodes to trust the successor CA
+ Updating AWS Fargate nodes to trust the successor CA
+ Ensuring the successor CA cannot be activated until distribution to AWS managed components in EKS is complete
+ Preserving EKS cluster availability throughout the rotation lifecycle
+ Notifying you at each stage of the rotation process
+ Automatically initiating rotation if you have not acted before your CA approaches expiration

### You are responsible for
<a name="_you_are_responsible_for"></a>
+ Updating your external clients (developer workstations, CI/CD pipelines, monitoring tools, automation) to trust the successor CA
+ Updating your worker nodes (managed node groups, Karpenter-controlled nodes, self-managed nodes, hybrid nodes) to trust the successor CA
+ Activating the successor CA when you are confident your components have been updated

We cannot perform these actions on your behalf. External clients exist outside the AWS operational boundary. Worker nodes that are not managed by EKS Auto Mode or Fargate have their CA trust configuration set at launch time or through bootstrap processes that only you control. This is consistent with how TLS trust works: the client holds its own trust store, and only the client’s administrator can update it.

The sections that follow expand on each side: what AWS does for you, and what you need to do along with step-by-step guidance on how to do it.

![Shared responsibility model for CA rotation: what the service manages versus what you manage.](https://docs.aws.amazon.com/eks/latest/userguide/images/ca-rotation-shared-responsibility.png)


## What AWS does for you
<a name="what_shared_aws_does_for_you"></a>

 AWS manages the following throughout the CA rotation lifecycle for your EKS cluster:

### Automatic CA creation
<a name="_automatic_ca_creation"></a>

If you do not append a successor CA on your own timeline, we will automatically append one as your EKS cluster’s outgoing CA approaches expiration. This ensures the rotation process begins with enough time for you to discover and update your clients before the expiration deadline.

### Control plane updates
<a name="_control_plane_updates"></a>

We automatically update the EKS cluster control plane to trust the successor CA. After activation of the successor CA, the control plane issues certificates signed by the successor CA. No action is required from you for the control plane.

### EKS Auto Mode and Fargate updates
<a name="_eks_auto_mode_and_fargate_updates"></a>

We automatically update EKS Auto Mode nodes and Fargate pods to trust the successor CA. These components are fully managed by us and require no action from you during CA rotation.

### EKS Capabilities updates
<a name="_eks_capabilities_updates"></a>

We automatically update EKS Capabilities (AWS Controllers for Kubernetes (ACK), Argo CD, and kro (Kube Resource Orchestrator)) to trust the successor CA. These managed resources communicate with your cluster’s API server and are updated as part of the CA distribution process. No action is required from you for the managed resources in EKS Capabilities. For more information, see [EKS Capabilities](https://docs.aws.amazon.com/capabilities/capabilities.html).

### Distribution status tracking
<a name="_distribution_status_tracking"></a>

As we update managed components in your EKS cluster, you can monitor progress through the CA’s distribution status. This tells you whether we have completed our side of the rotation. The successor CA cannot be activated until distribution is complete.

### Worker node readiness tracking
<a name="_worker_node_readiness_tracking"></a>

Cluster insights include a CA rotation worker node status insight that shows whether your worker nodes are ready for activation of the successor CA. It reports on EKS Auto Mode nodes, Fargate, and managed node groups that use an Amazon EKS-optimized AMI, and it includes a recommended action. For more information, see [CA rotation insights](cluster-insights.md#cluster-insights-ca-rotation).

### Built-in safeguards
<a name="_built_in_safeguards"></a>

We have built-in safeguards to protect your EKS cluster during rotation:
+ The successor CA cannot be activated until distribution to all AWS managed components in EKS is complete
+ An AWS-appended successor CA cannot be deleted while it is the only successor on the cluster. This safeguard ensures your cluster always has a valid CA path to prevent expiry. After a successor CA has been activated, the outgoing CA can be deleted.
+ A customer-appended successor CA cannot be deleted after it reaches the two-year mark before CA expiration. After this point, the CA is protected from deletion to ensure your cluster always has a successor CA in place as expiration approaches.
+ We will automatically activate the successor CA if the expiration deadline approaches and you have not activated it yourself

These safeguards ensure that EKS cluster availability is preserved throughout the rotation lifecycle regardless of whether you act or not.

### Notifications
<a name="_notifications"></a>

We notify you at each stage of the CA rotation lifecycle. Notifications are delivered through AWS Health, Cluster Insights, and email. Each notification tells you what happened, what action (if any) is required from you, and where your EKS cluster is in the rotation timeline.


| Notification | When | What it means | 
| --- | --- | --- | 
| CA expiry reminder | 2.5 years before CA expiration | Your EKS cluster’s CA has a defined expiry date. Plan for rotation. | 
| Successor CA appended | When you or AWS appends a successor CA (auto-append at 2 years before expiration) | The rotation process has started. AWS is distributing the successor CA to managed components. | 
| Distribution complete | Shortly after append (varies by cluster) |  AWS has completed its side. You can now update the worker nodes that you manage and external clients. | 
| Activation warning | 60 days before auto-activation | We will activate the successor CA soon. Update your components if you have not already. | 
| Successor CA activated | When you or AWS activates (auto-activation at 6 months before expiration) | The EKS cluster is now issuing certificates from the successor CA. | 
| Final auto-activation (if rolled back) | 45 days before expiration |  AWS activates the successor CA. No CA rollback available. | 

**Note**  
Clusters created in 2018–2019 have a different notification timeline. These clusters will receive automated notifications on an adjusted schedule.

You can also configure your own notifications using Amazon EventBridge to integrate CA rotation events into your existing monitoring and alerting workflows.

## What you need to do (and why)
<a name="_what_you_need_to_do_and_why"></a>

A successful CA rotation requires you to update the components that AWS cannot reach on your behalf. These fall into two categories:

### External clients
<a name="_external_clients"></a>

Any system that connects to your EKS cluster’s API server from outside the cluster. This includes developer workstations, CI/CD pipelines (Jenkins, GitHub Actions, GitLab, Argo CD), monitoring and observability tools, automation scripts, and any application that uses a kubeconfig to communicate with the API server.

These systems each maintain their own trust configuration. When the successor CA is activated, the API server presents certificates signed by the successor CA. Updating these clients to trust the successor CA before activation of the successor CA ensures they maintain connectivity. If a client is missed, CA rollback can restore access while you complete the update.

### Worker nodes (non-EKS Auto Mode, non-Fargate)
<a name="_worker_nodes_non_eks_auto_mode_non_fargate"></a>

Worker nodes that are not managed by EKS Auto Mode or Fargate have their CA trust configuration set at launch time or through the kubelet bootstrap process. These nodes need to be refreshed so they trust the successor CA. The action required depends on the type of worker node:

#### Managed node groups
<a name="_managed_node_groups"></a>

Perform a node group version update, which triggers a rolling replacement of nodes. New nodes bootstrap with the updated CA trust configuration automatically.

#### Karpenter-controlled nodes
<a name="_karpenter_controlled_nodes"></a>

If drift detection is enabled, Karpenter will cycle nodes within its configured drift window and new nodes will pick up the successor CA without manual action. If drift detection is disabled or set to a long window, treat these nodes the same as self-managed nodes.

#### Self-managed nodes
<a name="_self_managed_nodes"></a>

Replace nodes so they bootstrap with the updated CA trust configuration. This typically involves updating the launch template with the updated CA data and triggering a rolling replacement through your Auto Scaling group.

#### Hybrid nodes
<a name="_hybrid_nodes"></a>

Update the trust configuration on each hybrid node to include the successor CA. The specific process depends on how your hybrid nodes were bootstrapped and how their trust configuration is managed.

To check whether your managed node groups that use an Amazon EKS-optimized AMI are ready, use the CA rotation worker node status insight. The insight doesn’t report on the other worker node types in this section. For more information, see [CA rotation insights](cluster-insights.md#cluster-insights-ca-rotation). Detailed step-by-step guidance for updating each type is provided in a later section.

We provide CA rollback as a safety net if any worker nodes are missed. However, updating all worker nodes before activation of the successor CA avoids connectivity interruptions entirely. Nodes not updated before the successor CA is activated will lose connectivity to the EKS cluster’s API server until they are replaced or CA rollback is performed.

### Why only you can do this
<a name="_why_only_you_can_do_this"></a>

External clients exist outside the AWS operational boundary. A CI/CD pipeline running in your corporate network, a developer’s laptop, a monitoring tool hosted on premises: AWS has no mechanism to reach into these systems and update their trust configuration.

Non-EKS Auto Mode worker nodes have their trust configuration controlled through launch templates, user data scripts, or bootstrap processes that you own. Updating them requires either replacing the nodes or modifying their configuration, both of which are actions within your infrastructure.

This is a constraint of the TLS trust model used by Kubernetes today. There is no protocol-level mechanism for the API server to query whether a client has updated its trust bundle. The server can only present its certificate when a client connects. If the client trusts the CA that signed it, the connection succeeds. If not, it fails. There is no pre-activation verification path that would allow AWS to confirm readiness of your components on your behalf.

### When to start
<a name="_when_to_start"></a>

Start identifying your external clients as early as possible. This is the most time-consuming part of CA rotation, particularly in environments with multiple teams that independently deploy workloads to the EKS cluster. The earlier you begin client discovery, the more time you have to coordinate updates across teams without pressure.

Detailed guidance on how to update each type of client and worker node is provided in the sections that follow.

## Prerequisites
<a name="_prerequisites"></a>

Before starting CA rotation, confirm the following:
+  ** AWS CLI:** Version 2.x or later. CA rotation APIs are available in the latest AWS CLI. Run `aws --version` to check.
+  **Console access:** CA rotation is available in the Amazon EKS console for supported Regions.
+  **Region availability:** CA rotation is available in all AWS commercial Regions where Amazon EKS is supported.

No additional IAM permissions are required beyond those needed to manage your EKS cluster. If you can call EKS APIs for your EKS cluster today, you can perform CA rotation.

## Getting started
<a name="_getting_started"></a>

You can perform CA rotation using the AWS CLI or the Amazon EKS console. Ensure you are running AWS CLI version 2.x or later (`aws --version` to check).

### Using the AWS CLI
<a name="using_the_shared_aws_cli"></a>

The following walkthrough covers the end-to-end CA rotation process using the AWS CLI and EKS APIs.

#### Step 1: Check your active CA
<a name="_step_1_check_your_active_ca"></a>

View the active certificate authority on your EKS cluster.

```bash
aws eks list-certificate-authorities --cluster-name my-cluster --region us-west-2
```

Expected output:

```json
{
    "certificateAuthorities": [
        {
            "id": "a1b2c3d4-5678-90ab-cdef-example11111",
            "createdAt": "2024-01-15T10:30:00-07:00",
            "createdBy": "EKS",
            "activatedAt": "2024-01-15T10:30:00-07:00",
            "activatedBy": "EKS",
            "signingStatus": "IN_USE",
            "distributionStatus": "COMPLETE"
        }
    ]
}
```

This shows the CA that was created when your EKS cluster was created. It is currently in use (signing certificates) and distribution is complete (all AWS managed components in EKS trust it).

#### Step 2: View CA details and expiration
<a name="_step_2_view_ca_details_and_expiration"></a>

```bash
aws eks describe-certificate-authority --cluster-name my-cluster --certificate-authority-id a1b2c3d4-5678-90ab-cdef-example11111 --region us-west-2
```

Expected output:

```json
{
    "certificateAuthority": {
        "id": "a1b2c3d4-5678-90ab-cdef-example11111",
        "createdAt": "2024-01-15T10:30:00-07:00",
        "createdBy": "EKS",
        "activatedAt": "2024-01-15T10:30:00-07:00",
        "activatedBy": "EKS",
        "signingStatus": "IN_USE",
        "distributionStatus": "COMPLETE",
        "validity": {
            "notBefore": "2024-01-15T10:30:00-07:00",
            "notAfter": "2029-01-14T10:30:00-07:00"
        },
        "rollbackAvailable": false
    }
}
```

The `validity` block shows when the CA was created (`notBefore`) and when it expires (`notAfter`). `rollbackAvailable` indicates whether you can revert to a previous CA after activation of the successor CA. For the initial CA created with your EKS cluster, this will be `false` because there is no previous CA to revert to.

**Note**  
The `scheduledEvents` block (containing `firstAutoActivation` and `finalAutoActivation`) appears on the successor CA, not the outgoing CA. These fields show when we will automatically activate the successor CA if you have not done so yourself. You will see these fields when you describe the successor CA after appending it.

#### Step 3: Append a successor CA
<a name="_step_3_append_a_successor_ca"></a>

```bash
aws eks create-certificate-authority --cluster-name my-cluster --region us-west-2
```

This appends a successor CA to your EKS cluster. The response includes an `updateId` you can use to track progress.

#### Step 4: Track the update
<a name="_step_4_track_the_update"></a>

```bash
aws eks describe-update --name my-cluster --update-id a1b2c3d4-update-id --region us-west-2
```

Wait until the update status is `Successful`.

**Note**  
If the update status shows `UPDATE_FAILED` and the successor CA’s `distributionStatus` shows `FAILED`, the CA creation did not succeed. Delete the failed CA using `aws eks delete-certificate-authority` and create a new one. For AWS-initiated auto-rotations, AWS automatically detects and cleans up failed CAs before appending a new successor, so no customer action is required in that scenario.

#### Step 5: Verify distribution status
<a name="_step_5_verify_distribution_status"></a>

```bash
aws eks list-certificate-authorities --cluster-name my-cluster --region us-west-2
```

You should now see two CAs. The successor CA will have `signingStatus: NOT_USED` and `distributionStatus` will progress from `IN_PROGRESS` to `COMPLETE` after AWS has updated all managed components in your EKS cluster.

Do not proceed until the successor CA’s distribution status is `COMPLETE`.

#### Step 6: Update your kubeconfig
<a name="_step_6_update_your_kubeconfig"></a>

```bash
aws eks update-kubeconfig --name my-cluster --region us-west-2
```

This updates your local kubeconfig to trust both CAs. After this, your kubectl commands will continue to work after the successor CA is activated.

#### Step 7: Update the worker nodes that you manage and external clients
<a name="_step_7_update_the_worker_nodes_that_you_manage_and_external_clients"></a>

This is covered in detail in the next section. After all the worker nodes that you manage and external clients have been updated to trust the successor CA, proceed to activation.

Before you activate the successor CA, check the CA rotation worker node status insight to confirm that the managed node groups it reports on are ready. For more information, see [View cluster insights](view-cluster-insights.md).

#### Step 8: Activate the successor CA
<a name="_step_8_activate_the_successor_ca"></a>

```bash
aws eks activate-certificate-authority --cluster-name my-cluster --certificate-authority-id <successor-ca-id> --region us-west-2
```

After activation of the successor CA, your EKS cluster issues certificates signed by the successor CA. Verify connectivity to confirm all components are working as expected.

### Using the Amazon EKS console
<a name="_using_the_amazon_eks_console"></a>

The Amazon EKS console provides a guided experience for CA rotation. You can view your CA status, append a successor CA, monitor distribution progress, and activate the successor CA directly from the console.

The following image shows the certificate authority details view in the Amazon EKS console during an active rotation. The active CA and successor CA are both displayed with their signing status, expiration date, and days until expiration.

![Amazon EKS console certificate authority details showing the active and successor CA side by side.](https://docs.aws.amazon.com/eks/latest/userguide/images/ca-rotation-console-ca-details.png)


The following image shows the rotation progress view in the Amazon EKS console. Each step of the rotation process is displayed with its current state, including append, distribution, updating worker nodes and external clients, activation, and deletion of the outgoing CA.

![Amazon EKS console rotation progress view showing each CA rotation step and its status.](https://docs.aws.amazon.com/eks/latest/userguide/images/ca-rotation-console-rotation-progress.png)


In addition to the per-cluster rotation progress view, the Amazon EKS console provides a cluster CA dashboard for monitoring rotation across your entire fleet. From a single view, the dashboard shows:
+ All clusters across your regions and accounts, with the CA rotation status of each.
+ Clusters whose CAs are approaching expiration, so that you can prioritize them.
+ Upcoming automated rotation events, so that you can plan ahead.

![The Amazon EKS console cluster CA dashboard.](https://docs.aws.amazon.com/eks/latest/userguide/images/ca-rotation-cluster-dashboard.png)


## Updating your Kubernetes clients
<a name="_updating_your_kubernetes_clients"></a>

**Important**  
During the dual trust period, your cluster’s trust bundle contains two CA certificates. The combined size of two base64-encoded CAs is approximately 2.8 KB (or approximately 1.9 KB with gzip compression). For worker nodes where custom user data is provided in EC2 launch templates, verify that your total user data size does not exceed the [EC2 user data limit of 16 KB](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html). If your existing user data is close to this limit, consider compressing your user data content using gzip to reduce size.

After the successor CA has been appended and AWS has completed distribution to managed components in your EKS cluster (`distributionStatus: COMPLETE`), you need to update your own components to trust the successor CA. A "client" in this context is any system that connects to your EKS cluster’s API server. This includes your local kubectl configuration, CI/CD pipelines, monitoring tools, automation scripts, and your worker nodes.

The updated CA data for your EKS cluster (which now contains both the current and successor CAs) can be retrieved using:

```bash
aws eks describe-cluster --name my-cluster --region us-west-2 --query 'cluster.certificateAuthority.data' --output text
```

Use this value to update the trust configuration of each client type in the following subsections.

### Kubeconfig (developer workstations, CI/CD pipelines, automation)
<a name="_kubeconfig_developer_workstations_cicd_pipelines_automation"></a>

Run the following to update your local kubeconfig:

```bash
aws eks update-kubeconfig --name my-cluster --region us-west-2
```

This automatically retrieves the latest CA data and updates your kubeconfig. Any system that uses this kubeconfig will trust both CAs.

For CI/CD pipelines and automation that generate their own kubeconfig (for example, using the EKS APIs directly or storing kubeconfig as a secret), update the `certificate-authority-data` field with the value retrieved from `describe-cluster`.

### Managed node groups
<a name="_managed_node_groups_2"></a>

Perform a node group version update to trigger a rolling replacement of nodes:

```bash
aws eks update-nodegroup-version --cluster-name my-cluster --nodegroup-name my-nodegroup --region us-west-2
```

New nodes bootstrap with the updated CA data automatically. The rolling replacement ensures nodes are replaced one at a time without disrupting running workloads.

If you manage your node groups through Terraform or CloudFormation, CA rotation does not create drift in your IaC state. The CA lifecycle is managed through dedicated EKS APIs that are separate from your cluster resource configuration. For more detail on how CA rotation interacts with infrastructure as code, see the Infrastructure as code section.

#### Custom launch template with a custom AMI
<a name="_custom_launch_template_with_a_custom_ami"></a>

If your node group is deployed with a custom AMI, AWS does not merge user data. You are responsible for supplying the correct bootstrap configuration, including the updated CA trust bundle. CA rotation does not update your user data for you, and a node without the successor CA fails to join the cluster.

1. Retrieve the updated CA data (the combined trust bundle containing both the outgoing and successor CAs):

   ```bash
   aws eks describe-cluster --name my-cluster --region us-west-2 --query 'cluster.certificateAuthority.data' --output text
   ```

1. Update the CA data in your launch template user data. The way you specify the CA data depends on your operating system and bootstrap mechanism, and matches how you originally provided it. For more information about customizing managed nodes, see [Customize managed nodes with launch templates](https://docs.aws.amazon.com/eks/latest/userguide/launch-templates.html).

1. Create a new version of your launch template with the updated user data, then update the node group to that launch template version. This recycles the nodes so they bootstrap with the successor CA:

   ```bash
   aws eks update-nodegroup-version --cluster-name my-cluster --nodegroup-name my-nodegroup --launch-template id=<lt-id>,version=<new-version> --region us-west-2
   ```

   For more information about updating a node group to a new launch template version, see [Update a managed node group for your cluster](https://docs.aws.amazon.com/eks/latest/userguide/update-managed-node-group.html).

#### Verify nodes are running on the updated launch template
<a name="_verify_nodes_are_running_on_the_updated_launch_template"></a>

Before proceeding to activation, confirm that all nodes in your managed node group are running on the latest launch template version. This version must contain the updated CA trust bundle.

1. Get the launch template for the node group. If `describe-nodegroup` returns a `launchTemplate` field, use it directly:

   ```bash
   aws eks describe-nodegroup --cluster-name my-cluster --nodegroup-name my-nodegroup --region us-west-2 --query 'nodegroup.launchTemplate'
   ```

   If it does not return a `launchTemplate` field, AWS manages the launch template internally. Find it through the Auto Scaling group instead:

   ```bash
   ASG=$(aws eks describe-nodegroup --cluster-name my-cluster --nodegroup-name my-nodegroup --region us-west-2 --query 'nodegroup.resources.autoScalingGroups[0].name' --output text)
   aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names "$ASG" --region us-west-2 --query 'AutoScalingGroups[0].{LaunchTemplate: LaunchTemplate, MixedInstancesPolicy: MixedInstancesPolicy.LaunchTemplate.LaunchTemplateSpecification}'
   ```
**Note**  
The launch template might be under `LaunchTemplate` or `MixedInstancesPolicy` depending on the Auto Scaling group configuration.

1. Decode the launch template user data. Use the launch template ID and version from the previous step. Confirm that the CA data in the user data matches the combined trust bundle returned by `describe-cluster`. The field that holds the CA data depends on your operating system and bootstrap mechanism:

   ```bash
   aws ec2 describe-launch-template-versions --launch-template-id <lt-id> --versions <version> --region us-west-2 --query 'LaunchTemplateVersions[0].LaunchTemplateData.UserData' --output text | base64 --decode
   ```

1. Confirm that all worker nodes are running on the latest launch template version after the upgrade. Describe the Auto Scaling group for the node group. Compare each instance’s launch template version to the group’s current launch template version. Every `InService` instance must be on the current version. The rolling replacement drains instances in a `Terminating` state. You can ignore these instances:

   ```bash
   ASG=$(aws eks describe-nodegroup --cluster-name my-cluster --nodegroup-name my-nodegroup --region us-west-2 --query 'nodegroup.resources.autoScalingGroups[0].name' --output text)
   aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names "$ASG" --region us-west-2 --query 'AutoScalingGroups[0].Instances[].{InstanceId: InstanceId, LifecycleState: LifecycleState, LaunchTemplateVersion: LaunchTemplate.Version}' --output table
   ```

1. Confirm that the replacement nodes are healthy. Every node in the node group must be `Ready`, which confirms that the kubelet established a connection to the API server using the updated CA trust bundle:

   ```bash
   kubectl get nodes -l eks.amazonaws.com/nodegroup=my-nodegroup
   ```

### Karpenter-controlled nodes
<a name="_karpenter_controlled_nodes_2"></a>

If drift detection is enabled in your Karpenter NodePool, Karpenter will automatically detect that nodes are running with outdated CA data and cycle them within its configured disruption window. New nodes will pick up the successor CA without manual action.

Verify drift detection is enabled in your NodePool configuration:

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 0s
    budgets:
      - nodes: "10%"
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
```

If `disruption` is configured with a consolidation policy, drift detection is active by default. Karpenter will replace nodes that have drifted from their desired state, which includes CA data changes.

If drift detection is enabled, verify that your disruption budget allows all Karpenter-controlled nodes to be replaced before the successor CA activation date. If the budget is too restrictive (for example, a narrow maintenance window with a low replacement percentage), not all nodes might be replaced in time.

If drift detection is disabled or your disruption budgets restrict replacements to a window that exceeds your rotation timeline, you can manually trigger node replacement by cordoning and draining nodes:

```bash
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
```

Karpenter will provision a replacement node that bootstraps with the updated CA data.

### Self-managed nodes
<a name="_self_managed_nodes_2"></a>

For self-managed nodes, you need to update the CA data in the launch template or user data script that your nodes use during bootstrap:

1. Retrieve the updated CA data:

   ```bash
   aws eks describe-cluster --name my-cluster --region us-west-2 --query 'cluster.certificateAuthority.data' --output text
   ```

1. Update your launch template (or user data) with the updated CA data value.

1. Trigger a rolling replacement of nodes through your Auto Scaling group (for example, instance refresh).

New nodes will bootstrap with the updated CA data and trust both the current and successor CAs.

### AWS Fargate pods (EKS Fargate launch type)
<a name="shared_aws_fargate_pods_eks_fargate_launch_type"></a>

 AWS Fargate pods in your EKS cluster work differently from other EKS data plane launch modes (managed node groups, self-managed nodes, Karpenter-controlled nodes).

When a pod connects to the API server, two things happen: the pod authenticates itself using its service account token (proving its identity to the API server), and the pod verifies the API server’s identity by checking that the server’s certificate was signed by a CA it trusts. The CA data stored in the pod’s environment is what makes this verification possible. If the API server starts presenting certificates signed by a successor CA that the pod does not trust, the pod will reject the connection.

In other EKS data plane launch modes (managed node groups, self-managed nodes, Karpenter-controlled nodes), the CA data lives on the node. When you replace the node, the new node bootstraps with the updated CA data. Pods scheduled onto that new node receive the updated CA data, allowing them to verify the API server regardless of which CA signed its certificate.

In Fargate, each pod runs in its own dedicated compute environment with its own kubelet process. This kubelet bootstraps with the CA data at the time the pod is created. There is no shared node underneath, and you do not have direct access to the underlying compute.

 **No customer action is required for AWS Fargate nodes in EKS during CA rotation.** AWS naturally recycles pods in Fargate nodes through its patching process. After a successor CA is appended, pre-existing Fargate pods are recycled as part of this process. They will trust the successor CA without any action from you. Since AWS appends the successor CA well ahead of any AWS-initiated CA activation timeline in EKS, Fargate pods will have been recycled and trust the successor CA by the time AWS activates the successor CA. There is a built-in safeguard that prevents activation of the successor CA until Fargate pods have finished recycling.

This means both managed data plane options (EKS Auto Mode and Fargate) for an EKS cluster have the same user experience for CA rotation: no customer action is required for your worker nodes. You are still responsible for updating any external clients that connect to the API server.

This is an edge case. Given the rotation timeline (successor CA appended years before expiration), the natural patching cycle will complete well before activation of the successor CA in the vast majority of scenarios. The safeguard exists as a preventive measure for the unlikely case where you attempt early activation.

### External clients (monitoring tools, third-party integrations)
<a name="_external_clients_monitoring_tools_third_party_integrations"></a>

Any application or tool that connects to your EKS cluster’s API server using a kubeconfig or certificate trust configuration needs to be updated with the updated CA data. This includes:
+ Monitoring and observability tools (Datadog, Prometheus, Grafana agents)
+ GitOps controllers running outside the cluster (Argo CD, Flux)
+ Custom automation or scripts that call the Kubernetes API
+ Any system that stores `certificate-authority-data` as a static value

For each of these, replace the stored CA data with the updated value from `describe-cluster`.

### How to verify a client has been updated
<a name="_how_to_verify_a_client_has_been_updated"></a>

After updating a client, confirm it can still communicate with the API server:

```bash
kubectl get nodes
```

If the command succeeds, your kubeconfig trusts the active CA data. After activation of the successor CA, run the same command to confirm continued connectivity.

## Infrastructure as code
<a name="_infrastructure_as_code"></a>

You can perform CA rotation alongside your existing infrastructure as code (IaC) without creating drift or requiring changes to your IaC configurations.

### Why CA rotation does not affect your IaC state
<a name="_why_ca_rotation_does_not_affect_your_iac_state"></a>

The CA lifecycle is managed through dedicated EKS APIs (`create-certificate-authority`, `activate-certificate-authority`, `delete-certificate-authority`) that are entirely separate from the EKS cluster resource configuration. Whether CA rotation is initiated by you, or automatically by AWS, no property tracked by your IaC tooling on the EKS cluster resource is modified.

This means:
+ Applying or updating your IaC stack after a CA has been appended or activated will not detect drift or attempt to reconcile the CA state
+ CA rotation operations initiated through CLI or Console do not conflict with IaC-managed cluster resources

The `certificateAuthority.data` field returned by `describe-cluster` is a read-only output. It reflects the current combined trust bundle (both CAs during the dual trust period) but is not a configurable property. IaC tools do not track it as something to reconcile.

Attribution fields (`createdBy`, `activatedBy`) on each CA record allow you to distinguish between operations you initiated and operations AWS initiated automatically, which supports audit and change management workflows.

### Using CloudFormation with CA rotation
<a name="_using_cloudformation_with_ca_rotation"></a>

CA rotation can be triggered through CloudFormation using a WriteOnly property on the `AWS::EKS::Cluster` resource. This property triggers activation but is not stored in the stack’s state, so subsequent stack updates without it do not attempt to revert or deactivate.

```yaml
# Phase 1: Add to existing stack that manages your cluster
Resources:
    NewCA:
        Type: AWS::EKS::CertificateAuthority
        Properties:
            ClusterName: my-cluster

    MyCluster:
        Type: AWS::EKS::Cluster
        Properties:
            Name: my-cluster
```

This first stack update appends a successor CA to your cluster. Wait for the successor CA’s distribution status to reach `COMPLETE` before proceeding.

```yaml
# Phase 2: After distribution completes, update your existing Cluster resource to activate
Resources:
    NewCA:
        Type: AWS::EKS::CertificateAuthority
        Properties:
            ClusterName: my-cluster

    # Update your existing Cluster resource to activate
    MyCluster:
        Type: AWS::EKS::Cluster
        Properties:
            Name: my-cluster
            ActiveCertificateAuthorityId: !GetAtt NewCA.Id
```

This second stack update triggers activation of the successor CA. Because `ActiveCertificateAuthorityId` is a WriteOnly property, it is not returned on read and CloudFormation will not detect drift if the active CA changes outside of CloudFormation (for example, through auto-activation by AWS).

Important: The CA rotation CloudFormation integration follows a different pattern than typical CloudFormation resources. A certificate authority in EKS is not an independent resource with its own ARN. It exists as part of the cluster’s certificate lifecycle and is authorized through the cluster itself, similar to how an IAM role policy is authorized through its parent role (`AWS::IAM::RolePolicy`) or an EIP association is authorized through its instance (`AWS::EC2::EIPAssociation`). Customers managing CA rotation through CloudFormation should be aware of this distinction.

### Managed node groups and IaC
<a name="_managed_node_groups_and_iac"></a>

Performing a node group version update to refresh nodes with the updated CA trust configuration is an operational action. New nodes automatically bootstrap with the active CA trust data from the cluster. If your IaC templates do not hardcode CA data in launch templates or user data, no template changes are required.

## CA rollback
<a name="_ca_rollback"></a>

After activating a successor CA, you can rollback to the previous CA if you discover connectivity issues with the worker nodes that you manage (non-EKS Auto Mode, non-Fargate) or external clients. Rolling back re-activates the previous CA as the signing authority for your EKS cluster.

### When CA rollback is available
<a name="_when_ca_rollback_is_available"></a>

CA rollback is available after CA activation as long as:
+ The CA activation was either customer-initiated or the first automatic activation by AWS (approximately 6 months before the outgoing CA’s expiration)
+ The rollback window has not expired

You can check whether CA rollback is available at any time using the `rollbackAvailable` field returned by `describe-certificate-authority`:

```bash
aws eks describe-certificate-authority --cluster-name my-cluster --certificate-authority-id <ca-id> --region us-west-2
```

```json
{
    "certificateAuthority": {
        "id": "a1b2c3d4-5678-90ab-cdef-example22222",
        "signingStatus": "IN_USE",
        "distributionStatus": "COMPLETE",
        "rollbackAvailable": true
    }
}
```

### When CA rollback is not available
<a name="_when_ca_rollback_is_not_available"></a>

CA rollback is not available after final auto-activation. If AWS activates the successor CA for the final time (45 days before CA expiration), the rotation must proceed forward. Final auto-activation only occurs if the first auto-activation was previously rolled back. It exists as a last resort safeguard to ensure the EKS cluster does not reach CA expiration without a valid CA in place.

### How to rollback
<a name="_how_to_rollback"></a>

To rollback, re-activate the previous CA:

```bash
aws eks activate-certificate-authority --cluster-name my-cluster --certificate-authority-id <previous-ca-id> --region us-west-2
```

### What happens during CA rollback
<a name="_what_happens_during_ca_rollback"></a>
+ The previous CA resumes signing certificates for the EKS cluster
+ The successor CA remains in the trust bundle (both CAs are still trusted)
+ Worker nodes and clients that were already updated to trust the successor CA will continue to work (they trust both CAs)
+ Worker nodes and clients that had not yet been updated will resume normal operation (the API server is presenting certificates signed by the CA they already trust)
+ Kubelet processes on worker nodes will automatically reconnect through their built-in retry loop

### When to consider CA rollback
<a name="_when_to_consider_ca_rollback"></a>

CA rollback is a safety mechanism for situations where successor CA activation reveals a connectivity issue you did not catch beforehand:
+ An external client that was not identified during the update phase loses connectivity after successor CA activation
+ A monitoring or observability tool fails to validate the new certificate
+ A CI/CD pipeline breaks because it uses a hardcoded certificate trust configuration

After rolling back, you retain the full dual trust period to identify and fix the issue before re-activating the successor CA.

## Recovery without CA rollback
<a name="_recovery_without_ca_rollback"></a>

If you activate the successor CA before updating your managed node groups and the CA rollback window is no longer available (for example, after the final auto-activation deadline), you can recover by performing a rolling update on the affected node groups. However, the initial rolling update attempt will fail because disconnected nodes cannot receive pod eviction commands from the API server.

### Recovery steps
<a name="_recovery_steps"></a>

1. Identify nodes that are NotReady:

   ```bash
   kubectl get nodes
   ```

1. List pods on each NotReady node:

   ```bash
   kubectl get pods --all-namespaces --field-selector spec.nodeName=<node-name>
   ```

1. Force delete all pods on each NotReady node:

   ```bash
   kubectl delete pod --force --grace-period=0 -n <namespace> <pod-name>
   ```

1. Retry the rolling update:

   ```bash
   aws eks update-nodegroup-version --cluster-name <cluster> --nodegroup-name <nodegroup> --region <region>
   ```

1. Verify nodes recover:

   ```bash
   kubectl get nodes
   ```

**Important**  
Force deleting pods terminates workloads ungracefully. Data loss is possible for stateful workloads. The containers might continue running on the disconnected instance until it is terminated by the Auto Scaling group. This is a last resort for when the CA rollback window is no longer available.

## Considerations and limitations
<a name="_considerations_and_limitations"></a>

### Regional availability
<a name="_regional_availability"></a>

CA rotation is available in all AWS commercial Regions where Amazon EKS is supported.

### Maximum two CAs
<a name="_maximum_two_cas"></a>

An EKS cluster can have at most two CAs at any time: the active CA and one successor. You cannot append a second successor CA until the previous rotation is complete.

### No certificate revocation
<a name="_no_certificate_revocation"></a>

CA rotation does not support revoking individual certificates. This is consistent with upstream Kubernetes, which does not implement certificate revocation (CRL or OCSP). Rotation replaces the entire CA, which naturally invalidates all certificates signed by the outgoing CA after it is removed from the trust bundle.

### AWS-appended CAs cannot be deleted
<a name="shared_aws_appended_cas_cannot_be_deleted"></a>

If AWS automatically appended a successor CA, you cannot delete it. This safeguard ensures the rotation process cannot be interrupted by accidental deletion. Customer-appended CAs can be deleted as long as they are not the active signing CA.

### CA validity period
<a name="_ca_validity_period"></a>

The original CA created with your cluster has a 10-year validity period. Successor CAs created through the rotation process have 5-year validity periods. All future CAs for your cluster will follow the 5-year validity period. Check your CA’s expiration using `describe-certificate-authority`.

### EC2 user data size during dual trust
<a name="_ec2_user_data_size_during_dual_trust"></a>

During the dual trust period, your cluster’s trust bundle increases in size due to containing two CA certificates (approximately 2.8 KB combined, or approximately 1.9 KB with gzip compression). For worker nodes where custom user data is provided in EC2 launch templates, verify that your total user data size does not exceed the [EC2 user data limit of 16 KB](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html). If your existing user data is close to this limit, the addition of a second CA might cause launch template creation to fail and prevent new nodes from being provisioned. Consider compressing your user data content using gzip to reduce size.

### Version upgrades during CA rotation
<a name="_version_upgrades_during_ca_rotation"></a>

EKS cluster version upgrades and CA rotation are independent operations. However, you cannot perform both simultaneously. If a CA rotation operation is in progress, a version upgrade will be rejected until the CA operation completes, and vice versa.

### Bring Your Own CA (BYOCA)
<a name="_bring_your_own_ca_byoca"></a>

Using your own AWS Private CA to back your EKS cluster’s certificates is not currently supported.

## Frequently asked questions
<a name="_frequently_asked_questions"></a>

### How do I get started with CA rotation?
<a name="_how_do_i_get_started_with_ca_rotation"></a>

To get started, run `aws eks list-certificate-authorities --cluster-name my-cluster` to view your active CA and its expiration. If you are ready to begin rotation, run `aws eks create-certificate-authority --cluster-name my-cluster` to append a successor CA. The full step-by-step process is covered in the Getting Started section. You can also perform CA rotation through the Amazon EKS console.

### Is there any cost associated with CA rotation?
<a name="_is_there_any_cost_associated_with_ca_rotation"></a>

No. CA rotation is available at no additional cost for all EKS clusters.

### What happens if I don’t rotate my CA before it expires?
<a name="_what_happens_if_i_dont_rotate_my_ca_before_it_expires"></a>

We have automatic safeguards that prevent your EKS cluster from reaching CA expiration without a valid CA in place. If you do not initiate CA rotation yourself, we will automatically append and activate a successor CA before expiration, ensuring your cluster remains available.

However, a successful rotation also requires you to update the worker nodes that you manage (non-EKS Auto Mode, non-Fargate) and external clients to trust the successor CA. If these components are not updated before the successor CA is activated, they will lose connectivity to the API server.

In Kubernetes, if a CA is not rotated before it expires, all certificates signed by that CA become invalid. The API server can no longer be reached by any client, and the cluster becomes unavailable.

### How much time do I have to complete CA rotation?
<a name="_how_much_time_do_i_have_to_complete_ca_rotation"></a>

The overall time to complete CA rotation depends on both AWS automated safeguards and your own update process.

 AWS provides definitive timelines for what it manages. A successor CA is appended approximately 2 years before your outgoing CA expires. If you do not activate the successor CA yourself, we will auto-activate it approximately 6 months before expiration. If you rollback after auto-activation, we will perform a final auto-activation 45 days before expiration. These safeguards ensure your EKS cluster remains available regardless of whether you act.

A successful CA rotation also depends on you updating the worker nodes that you manage (non-EKS Auto Mode, non-Fargate) and external clients to trust the successor CA before activation of the successor CA. How long this takes depends on your data plane’s worker node configuration, your external client footprint, and how long it takes for you to perform discovery and updates of these components.

### Does CA rotation cause downtime for my cluster?
<a name="_does_ca_rotation_cause_downtime_for_my_cluster"></a>

No. Your EKS cluster remains available throughout the entire CA rotation lifecycle. The control plane continues to serve requests at every stage. During the dual trust period, both the outgoing and successor CAs are trusted simultaneously, allowing components to be updated incrementally without interruption to cluster operations. If you rolled back to the previous CA due to discovering client-side issues, AWS performs a final roll forward approximately 45 days prior to the outgoing CA’s expiration as a safeguard.

It is important to distinguish between the EKS cluster (control plane) and your data plane components. The control plane is fully managed by AWS and remains available throughout rotation.

For EKS Auto Mode and Fargate, AWS updates worker nodes automatically. There is no risk of connectivity loss for your worker nodes in these data plane launch modes. You are still responsible for updating any external clients that connect to the API server.

For managed node groups, self-managed nodes, Karpenter-controlled instances (without drift detection enabled), and hybrid nodes, you are responsible for replacing or updating those nodes before activation of the successor CA. If they are not replaced, those nodes will lose connectivity to the control plane after the successor CA is activated, even though the control plane itself remains fully operational.

### Will my workloads be disrupted during CA rotation?
<a name="_will_my_workloads_be_disrupted_during_ca_rotation"></a>

Running workloads (pods) are not disrupted by CA rotation itself. Pods communicate with each other through the cluster network, which is not affected by a CA change. The CA is used for communication between components and the API server, not for pod-to-pod traffic.

If your worker nodes need to be replaced as part of updating them to trust the successor CA (for example, managed node groups performing a rolling update, or Karpenter replacing drifted nodes), pods on those nodes will be rescheduled as part of the normal node replacement process. This is standard Kubernetes behavior during node replacement, not a side effect of CA rotation. Ensure you have Pod Disruption Budgets (PDBs) configured for critical workloads to control how pods are evicted during node replacements.

### When will my cluster’s CA expire?
<a name="_when_will_my_clusters_ca_expire"></a>

You can check when your cluster’s CA expires using the AWS CLI, EKS APIs, or the Amazon EKS console. For example, you can run the following:

```bash
aws eks describe-certificate-authority --cluster-name my-cluster --certificate-authority-id <ca-id> --region us-west-2 --query 'certificateAuthority.validity.notAfter'
```

You can find your CA’s ID by running `aws eks list-certificate-authorities --cluster-name my-cluster`.

### What is the validity period of my cluster’s CA?
<a name="_what_is_the_validity_period_of_my_clusters_ca"></a>

The original CA created with your cluster has a 10-year validity period. Successor CAs created through the rotation process have 5-year validity periods. All future CAs for your cluster will follow the 5-year validity period. You can check your CA’s expiration using `describe-certificate-authority`.

### Can I initiate a CA rotation myself before AWS does it automatically?
<a name="can_i_initiate_a_ca_rotation_myself_before_shared_aws_does_it_automatically"></a>

Yes. You can append a successor CA at any time using `aws eks create-certificate-authority --cluster-name my-cluster`. You do not need to wait for AWS to initiate rotation. Starting early gives you more time to identify and update your worker nodes and external clients on your own schedule.

### Can I rollback after activating a successor CA?
<a name="_can_i_rollback_after_activating_a_successor_ca"></a>

Yes, CA rollback is available after activation of the successor CA as long as the rollback window has not expired. CA rollback re-activates the previous CA as the signing authority. It is not available after final auto-activation (45 days before CA expiration). You can check the `rollbackAvailable` field on your CA using `describe-certificate-authority`. See the CA Rollback section for details.

### How do I know when it’s safe to activate the successor CA?
<a name="_how_do_i_know_when_its_safe_to_activate_the_successor_ca"></a>

It is safe to activate the successor CA when all the worker nodes that you manage (non-EKS Auto Mode, non-Fargate) and external clients have been updated to trust the successor CA. You can verify this by confirming that each client can successfully communicate with the API server using the updated trust configuration. AWS does not provide a single indicator that all clients are ready, as it cannot see into your external systems. Start the discovery process early to give yourself time to identify all clients.

### How do I monitor CA rotation progress across multiple clusters?
<a name="_how_do_i_monitor_ca_rotation_progress_across_multiple_clusters"></a>

You can accomplish this programmatically using the AWS CLI or EKS API. Use `aws eks list-certificate-authorities` for each cluster. The following fields provide situational awareness for fleet-level monitoring:
+  `signingStatus`: indicates whether a CA is actively signing certificates (`NOT_USED`, `ACTIVATING`, `IN_USE`)
+  `distributionStatus`: indicates whether AWS has completed distributing the CA to managed components (`IN_PROGRESS`, `COMPLETE`, `FAILED`, `DELETING`)
+  `rollbackAvailable`: indicates whether CA rollback is available after activation of the successor CA
+  `createdBy` / `activatedBy`: distinguishes between customer-initiated and AWS-initiated operations (`CUSTOMER`, `EKS`)
+  `scheduledEvents.firstAutoActivation` / `scheduledEvents.finalAutoActivation`: shows upcoming AWS auto-activation dates

The following example script checks CA rotation status across a list of clusters:

```bash
#!/bin/bash
CLUSTERS=("cluster-1" "cluster-2" "cluster-3")
REGION="us-west-2"

for CLUSTER in "${CLUSTERS[@]}"; do
  echo "--- $CLUSTER ---"
  aws eks list-certificate-authorities \
    --cluster-name "$CLUSTER" \
    --region "$REGION" \
    --query 'certificateAuthorities[].{Id:id,Signing:signingStatus,Distribution:distributionStatus,Expiry:validity.notAfter}' \
    --output table
done
```

You can extend this to cover multiple regions and accounts, and filter for clusters that have a successor CA appended, are awaiting your action, or are approaching auto-activation deadlines.

Notifications are also delivered per-cluster through AWS Health and email at each stage of the rotation lifecycle.

### What happens if I activate the successor CA before updating all my clients?
<a name="_what_happens_if_i_activate_the_successor_ca_before_updating_all_my_clients"></a>

Any client that has not been updated to trust the successor CA will lose connectivity to the EKS cluster. After activation of the successor CA, the API server presents certificates signed by the successor CA. Clients that do not trust it will fail their TLS verification and be unable to connect. If this happens, you can rollback to the previous CA (if the rollback window is still available) to restore connectivity while you fix the remaining clients.

### What happens if I miss the CA expiration deadline?
<a name="_what_happens_if_i_miss_the_ca_expiration_deadline"></a>

 AWS prevents this from happening. Automatic safeguards ensure your EKS cluster does not reach CA expiration without a valid CA in place. We will append a successor CA if you have not done so, and will auto-activate it approximately 6 months before expiration. If you rolled back after the first auto-activation, AWS performs a final roll forward 45 days before expiration. Your cluster will remain available.

However, if the worker nodes that you manage (non-EKS Auto Mode, non-Fargate) and external clients have not been updated to trust the successor CA by the time auto-activation occurs, those components will lose connectivity to the API server.

### Can I lose access to my cluster during CA rotation?
<a name="_can_i_lose_access_to_my_cluster_during_ca_rotation"></a>

Your EKS cluster (control plane) remains available throughout the entire CA rotation lifecycle. AWS safeguards ensure the cluster itself does not become unavailable.

However, individual clients you manage can lose access if they are not updated to trust the successor CA before activation of the successor CA. For example, if your kubeconfig, CI/CD pipeline, or monitoring tool still references only the outgoing CA, those clients will be unable to connect after the successor CA is activated. If this happens, CA rollback can restore access while you update the affected clients.

### Do I need to restart my pods?
<a name="_do_i_need_to_restart_my_pods"></a>

Running workload pods are not directly affected by CA rotation. The kubelet on each node handles API server communication, so workload pods will continue to run without interruption as long as your nodes are updated. However, in-cluster controllers and operators that use client-go to communicate with the API server might need to be restarted after activation of the successor CA, as client-go does not dynamically re-read the CA trust bundle. For AWS Fargate nodes specifically, AWS handles the update automatically through the natural pod recycling process.

### Will my trust bundle change during rotation?
<a name="_will_my_trust_bundle_change_during_rotation"></a>

Yes. During CA rotation, your cluster’s trust bundle will contain two certificate authorities simultaneously: the outgoing CA and the successor CA. This is expected behavior during the dual trust period and is how the rotation process maintains connectivity for all components.

Applications and clients should be configured to trust a CA bundle rather than pin to a single CA certificate. CA pinning (strict validation against a single CA) is not recommended, as it will cause failures when the trust bundle is updated. This applies to any client-side TLS configuration that connects to your EKS cluster’s API server.

### Why is my notification timeline different from what this documentation describes?
<a name="_why_is_my_notification_timeline_different_from_what_this_documentation_describes"></a>

If your cluster was created in 2018–2019, your cluster will receive automated notifications on an adjusted timeline. Your first notification will include the relevant dates and next steps specific to your cluster. The standard notification milestones are calculated relative to your cluster’s CA expiration date. For clusters in this range, those calculated dates precede the availability of this feature, so an adjusted schedule is applied.