

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Using network policies with EKS Auto Mode

When you scale your application environments using Amazon Elastic Kubernetes Service (Amazon EKS), network traffic isolation becomes increasingly fundamental for preventing unauthorized access to resources inside and outside the cluster. This is especially important in a multi-tenant environment with multiple unrelated workloads running side by side in the cluster. With Kubernetes network policies, you can enhance the network security posture for your Kubernetes workloads and their integrations with cluster-external endpoints.

## Network policy types
<a name="_network_policy_types"></a>

EKS Auto Mode supports the following types of network policies:

### Layer 3 and 4 isolation
<a name="_layer_3_and_4_isolation"></a>

With standard Kubernetes network policies, you can control traffic flow at the IP address or port level within your Amazon EKS cluster.

You can use Layer 3 and 4 isolation to do the following:
+ Segment network traffic between workloads to ensure that only related applications can talk to each other.
+ Isolate tenants at the namespace level using policies to enforce network separation.

### DNS-based enforcement
<a name="_dns_based_enforcement"></a>

You typically deploy workloads in Amazon EKS that are part of a broader distributed environment, some of which have to communicate with systems and services outside the cluster (*northbound traffic*). These systems and services can be in the AWS cloud or outside AWS altogether. With DNS-based policies, you can strengthen your security posture by adopting a more stable and predictable approach for preventing unauthorized access from Pods to cluster-external resources or endpoints. This mechanism eliminates the need to manually track and allow list specific IP addresses.

By securing resources with a DNS-based approach, you also have more flexibility to update external infrastructure. You can change upstream servers and hosts without relaxing your security posture or modifying network policies. You can filter egress traffic to external endpoints using either a Fully Qualified Domain Name (FQDN), or a matching pattern for a DNS domain name. This gives you the added flexibility of extending access to multiple subdomains associated with a particular cluster-external endpoint.

You can use DNS-based enforcement to do the following:
+ Standardize on a DNS-based approach for filtering access from a Kubernetes environment to cluster-external endpoints.
+ Secure access to AWS services in a multi-tenant environment.
+ Manage network access from Pods to on-premises workloads in your hybrid cloud environments.

### Admin (or cluster-scoped) rules
<a name="_admin_or_cluster_scoped_rules"></a>

In some cases, like multi-tenant scenarios, you might have the requirement to enforce a network security standard that applies to the whole cluster. Instead of repetitively defining and maintaining a distinct policy for each namespace, you can use a single policy to centrally manage network access controls for different workloads in the cluster, irrespective of their namespace. With these types of policies, you can extend the scope of enforcement for your network filtering rules applied at layer 3, layer 4, and when using DNS rules.

You can use admin (or cluster-scoped) rules to do the following:
+ Centrally manage network access controls for all (or a subset of) workloads in your EKS cluster.
+ Define a default network security posture across the cluster.
+ Extend organizational security standards to the scope of the cluster in a more operationally efficient way.

## Getting started
<a name="_getting_started"></a>

### Prerequisites
<a name="_prerequisites"></a>
+ An Amazon EKS cluster with EKS Auto Mode enabled
+ kubectl configured to connect to your cluster

### Step 1: Enabling Network Policy Controller
<a name="_step_1_enabling_network_policy_controller"></a>

To use network policies with EKS Auto Mode, you first need to enable the Network Policy Controller by applying a ConfigMap to your cluster.

**To enable the Network Policy Controller**

1. Create a file named `enable-network-policy.yaml` with the following content:

   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: amazon-vpc-cni
     namespace: kube-system
   data:
     enable-network-policy-controller: "true"
   ```

1. Apply the ConfigMap to your cluster:

   ```
   kubectl apply -f enable-network-policy.yaml
   ```

### Step 2: Creating and testing network policies
<a name="_step_2_creating_and_testing_network_policies"></a>

Your EKS Auto Mode cluster is now configured to support Kubernetes network policies. You can test this with the [Stars demo of network policy for Amazon EKS](network-policy-stars-demo.md).

### Step 3: Adjusting Network Policy Agent configuration (optional)
<a name="_step_3_adjusting_network_policy_agent_configuration_optional"></a>

You can optionally create a new Node Class to change the default behavior of the Network Policy Agent on the nodes or enable the logging of Network Policy events.

**To adjust the Network Policy Agent configuration**

1. Create or edit a Node Class YAML file (such as `nodeclass-network-policy.yaml`) with the following content:

   ```yaml
   apiVersion: eks.amazonaws.com/v1
   kind: NodeClass
   metadata:
     name: network-policy-config
   spec:
     # Optional: Changes default network policy behavior
     networkPolicy: DefaultAllow
     # Optional: Enables logging for network policy events
     networkPolicyEventLogs: Enabled
     # Include other Node Class configurations as needed
   ```

   For where EKS Auto Mode writes the network policy event logs and how to read them, see [Network policy event logs](create-node-class.md#network-policy-event-logs).

1. Apply the Node Class configuration to your cluster:

   ```
   kubectl apply -f nodeclass-network-policy.yaml
   ```

1. Verify that the Node Class has been created:

   ```
   kubectl get nodeclass network-policy-config
   ```

1. Update your Node Pool to use this Node Class. For more information, see [Create a Node Pool for EKS Auto Mode](create-node-pool.md).

### Using DefaultDeny with CoreDNS
<a name="using-defaultdeny-with-coredns"></a>

When you set `networkPolicy: DefaultDeny` in your NodeClass, the default behavior for Pods with no network policy applied is to deny all traffic—including DNS queries to the CoreDNS service on port 53. In upstream Kubernetes, Pods with no network policy applied allow all traffic by default. With `DefaultDeny` mode, you must explicitly create network policies to allow desired traffic, including DNS resolution.

Create a `ClusterNetworkPolicy` to allow egress DNS traffic to CoreDNS. The policy takes effect only after you enable the Network Policy Controller in Step 1. Without it, nodes that use `DefaultDeny` still block DNS, and no policy can allow it. Choose the example that matches your cluster’s IP family.

**Important**  
Apply this policy before you set `networkPolicy: DefaultDeny` in your NodeClass. A node launched with `DefaultDeny` blocks DNS for every Pod on it that no policy allows.

**Example**  

------
#### [ IPv4 ]

```yaml
apiVersion: networking.k8s.aws/v1alpha1
kind: ClusterNetworkPolicy
metadata:
  name: allow-dns-egress
spec:
  tier: Admin
  priority: 1
  subject:
    namespaces:
      matchLabels: {} # Apply to all namespaces
  egress:
    - action: Accept
      to:
      - networks:
        - 10.100.0.10/32  
      ports:
      - portNumber:
          protocol: UDP
          port: 53
      - portNumber:
          protocol: TCP
          port: 53
      name: allow-dns
```
Replace with your cluster’s CoreDNS IP address, the `.10` address of the Service CIDR. EKS Auto Mode runs CoreDNS on each node and doesn’t create a `kube-dns` Service. For more information, see [Determining the CoreDNS IP address](#auto-net-pol-coredns-ip). Using the specific CoreDNS IP (`/32`) rather than the entire service CIDR limits port 53 access to only the DNS service.

------
#### [ IPv6 ]

```yaml
apiVersion: networking.k8s.aws/v1alpha1
kind: ClusterNetworkPolicy
metadata:
  name: allow-dns-egress
spec:
  tier: Admin
  priority: 1
  subject:
    namespaces:
      matchLabels: {} # Apply to all namespaces
  egress:
    - action: Accept
      to:
      - networks:
        - fd00:100::a/128  
      ports:
      - portNumber:
          protocol: UDP
          port: 53
      - portNumber:
          protocol: TCP
          port: 53
      name: allow-dns
```
Replace with your cluster’s CoreDNS IPv6 address, the Service CIDR’s network address with `a` appended. EKS Auto Mode runs CoreDNS on each node and doesn’t create a `kube-dns` Service. For more information, see [Determining the CoreDNS IP address](#auto-net-pol-coredns-ip). Using the specific CoreDNS IP (`/128`) rather than the entire service CIDR limits port 53 access to only the DNS service.

------

**Note**  
On IPv6 clusters, network policies don’t filter a Pod’s IPv4 egress. Pods on an IPv6 cluster also have an IPv4 interface for egress to IPv4 destinations. After a policy selects a Pod, such as this DNS policy, the Pod’s IPv4 egress isn’t restricted.

## How it works
<a name="_how_it_works"></a>

### DNS-based network policy
<a name="_dns_based_network_policy"></a>

The following diagrams show how traffic flows when you apply a DNS-based policy in EKS Auto Mode:

![Workflow when a DNS-based policy is applied in EKS Auto Mode.](https://docs.aws.amazon.com/eks/latest/userguide/images/apply-dns-policy-1.png)


![Workflow when a DNS-based policy is applied in EKS Auto Mode.](https://docs.aws.amazon.com/eks/latest/userguide/images/apply-dns-policy-2.png)


The diagrams show the following traffic flow steps:

1. The platform team applies a DNS-based policy to the EKS cluster.

1. The Network Policy Controller monitors the creation of policies within the cluster and reconciles policy endpoints. In this use case, the network policy controller instructs the node agent to track DNS responses for the allow-listed domains in the created policy. You allow-list domain names by using the FQDN or a domain name pattern defined in the Kubernetes resource configuration.

1. Workload A attempts to resolve the IP for a cluster-external endpoint. The DNS request first goes through a proxy that checks the requested domain name against the allow list applied through the network policy.

1. The proxy forwards the DNS request to CoreDNS whether or not the domain name is on the allow list. The proxy doesn’t block DNS requests, so don’t rely on DNS-based rules to filter DNS queries.

1. CoreDNS in turn sends the request to the upstream DNS server set in your VPC’s DHCP options set to get the list of IP addresses behind the domain name. By default, this is the Amazon Route 53 Resolver.

1. The DNS response returns the resolved IPs with their time to live (TTL). If the domain name is on the allow list, the proxy writes these IPs to an eBPF map, which the next step uses for IP layer enforcement. The proxy doesn’t write IPs for other domain names to the map.

1. The eBPF probes attached to the Pod `veth` interface then filter egress traffic from Workload A to the cluster-external endpoint based on the rules in place. This ensures Pods can only send cluster-external traffic to the IPs of allow-listed domains. The TTL from the upstream DNS server determines how long these IPs stay valid.

#### Using the Application Network Policy
<a name="_using_the_application_network_policy"></a>

The `ApplicationNetworkPolicy` combines the capabilities of standard Kubernetes network policies with DNS-based filtering at a namespace level using a single Custom Resource Definition (CRD). Therefore, the `ApplicationNetworkPolicy` can be used for:

1. Defining restrictions at layers 3 and 4 of the network stack using IP blocks and port numbers.

1. Defining rules that operate at layer 7 of the network stack so you can filter traffic based on FQDNs.

**Important**  
DNS-based rules defined using the `ApplicationNetworkPolicy` are only applicable to workloads running in EC2 instances launched by EKS Auto Mode. `ApplicationNetworkPolicy` supports all fields of the standard Kubernetes `NetworkPolicy`, with an additional FQDN filter for egress rules.

**Warning**  
Do not use the same name for an `ApplicationNetworkPolicy` and a `NetworkPolicy` within the same namespace. If the names collide, the resulting `PolicyEndpoints` objects might not reflect either policy correctly. Both resources are accepted without error, making this issue difficult to diagnose.  
To resolve a naming conflict, rename either the `ApplicationNetworkPolicy` or the `NetworkPolicy` so they are unique within the namespace, then verify that the corresponding `PolicyEndpoints` objects are updated correctly.

#### Example – ApplicationNetworkPolicy for on-premises egress
<a name="_example_applicationnetworkpolicy_for_on_premises_egress"></a>

You have a workload in your EKS Auto Mode cluster that needs to communicate with an application on-premises which is behind a load balancer with a DNS name. You could achieve this using the following network policy:

```yaml
apiVersion: networking.k8s.aws/v1alpha1
kind: ApplicationNetworkPolicy
metadata:
  name: my-onprem-app-egress
  namespace: galaxy
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock: { cidr: 10.100.0.10/32 }
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
  - to:
    - domainNames:
      - "myapp.example.com"
    ports:
    - protocol: TCP
      port: 8080
```

At the Kubernetes network level, this would allow egress from any Pods in the *galaxy* namespace labeled with `role: backend` to connect to the domain name **myapp.example.com** on TCP port 8080 and to CoreDNS on port 53. In addition, you would need to set up the network connectivity for egress traffic from your VPC to your corporate data center.

![Workload in EKS Auto Mode communicating with applications on-premises.](https://docs.aws.amazon.com/eks/latest/userguide/images/eks-auto-to-on-prem.png)


### Determining the CoreDNS IP address
<a name="auto-net-pol-coredns-ip"></a>

For your application to resolve DNS, it must be allowed to communicate with CoreDNS, which runs locally on each EKS Auto Mode instance. The CoreDNS IP address is derived from the Service CIDR range configured for the cluster, and it remains fixed for the lifetime of the cluster. You can therefore determine it once and reference it directly in your network policies.

**To determine the CoreDNS IP address**

1. Retrieve the Service CIDR for your cluster. Replace {{my-cluster}} with the name of your cluster.

   For IPv4 clusters:

   ```bash
   aws eks describe-cluster --name my-cluster --query 'cluster.kubernetesNetworkConfig.serviceIpv4Cidr' --output text
   ```

   For IPv6 clusters:

   ```bash
   aws eks describe-cluster --name my-cluster --query 'cluster.kubernetesNetworkConfig.serviceIpv6Cidr' --output text
   ```

1. Derive the CoreDNS IP address from the Service CIDR:
   +  **IPv4** – Use the `.10` address of the CIDR. For example, `10.100.0.0/16` becomes `10.100.0.10/32`.
   +  **IPv6** – Append `a` to the network address. For example, `fd12:3456:789a::/108` becomes `fd12:3456:789a::a/128`.

### Admin (or cluster) network policy
<a name="_admin_or_cluster_network_policy"></a>

Admin, or cluster-scoped, policies apply across namespaces and are evaluated before namespace-scoped policies.

#### Using the Cluster Network Policy
<a name="_using_the_cluster_network_policy"></a>

When using a `ClusterNetworkPolicy`, the Admin tier policies are evaluated first and cannot be overridden. When the Admin tier policies have been evaluated, the standard namespace scoped policies are used to execute the applied network segmentation rules. This can be accomplished by using either `ApplicationNetworkPolicy` or `NetworkPolicy`. Lastly, the Baseline tier rules that define the default network restrictions for cluster workloads will be enforced. These Baseline tier rules **can** be overridden by the namespace scoped policies if needed.

![Evaluation order for network policies in EKS Auto Mode.](https://docs.aws.amazon.com/eks/latest/userguide/images/evaluation-order.png)


#### Example – ClusterNetworkPolicy for namespace isolation
<a name="_example_clusternetworkpolicy_for_namespace_isolation"></a>

You have an application in your cluster that you want to isolate from other tenant workloads. You can explicitly block cluster traffic from other namespaces to prevent network access to the sensitive workload namespace.

Use the following configuration:

```yaml
apiVersion: networking.k8s.aws/v1alpha1
kind: ClusterNetworkPolicy
metadata:
  name: protect-sensitive-workload
spec:
  tier: Admin
  priority: 10
  subject:
    namespaces:
      matchLabels:
        kubernetes.io/metadata.name: earth
  ingress:
    - action: Deny
      from:
      - namespaces:
          matchLabels: {} # Match all namespaces.
      name: select-all-deny-all
```

## Considerations
<a name="_considerations"></a>

### Understanding policy evaluation order
<a name="understand-policy-evaluation-order"></a>

The network policy capabilities supported in Amazon EKS are evaluated in a specific order to ensure predictable and secure traffic management. Therefore, it’s important to understand the evaluation flow to design an effective network security posture for your environment.

Amazon EKS evaluates network policies in the following order:

1.  **Admin tier policies (evaluated first)** – All Admin tier ClusterNetworkPolicies are evaluated before any other policies. Within the Admin tier, policies are processed in priority order (lowest priority number first). The action type determines what happens next.
   +  **Deny action (highest precedence)** – When an Admin policy with a Deny action matches traffic, that traffic is immediately blocked regardless of any other policies. No further ClusterNetworkPolicy or NetworkPolicy rules are processed. This ensures that organization-wide security controls cannot be overridden by namespace-level policies.
   +  **Accept action** – After Deny rules are evaluated, Admin policies with Accept actions are processed in priority order (lowest priority number first). When an Accept action matches, the traffic is accepted and no further policy evaluation occurs. These policies can grant access across multiple namespaces based on label selectors, providing centralized control over which workloads can access specific resources.
   +  **Pass action** – Pass actions in Admin tier policies delegate decision-making to lower tiers. When traffic matches a Pass rule, evaluation skips all remaining Admin tier rules for that traffic and proceeds directly to the NetworkPolicy tier. This allows administrators to explicitly delegate control for certain traffic patterns to application teams. For example, you might use Pass rules to delegate intra-namespace traffic management to namespace administrators while maintaining strict controls over external access.

1.  **Network policy tier** – If no Admin tier policy matches with Deny or Accept, or if a Pass action was matched, namespace-scoped ApplicationNetworkPolicy and traditional NetworkPolicy resources are evaluated next. These policies provide fine-grained control within individual namespaces and are managed by application teams. Namespace-scoped policies cannot override an Admin policy’s Deny or Accept decision. For traffic that an Admin policy passes or doesn’t match, the namespace-scoped policies decide whether to allow it.

1.  **Baseline tier Admin policies** – If no Admin or namespace-scoped policies match the traffic, Baseline tier ClusterNetworkPolicies are evaluated. These provide default security postures that can be overridden by namespace-scoped policies, allowing administrators to set organization-wide defaults while giving teams flexibility to customize as needed. Baseline policies are evaluated in priority order (lowest priority number first).

1.  **Default deny (if no policies match)** – This deny-by-default behavior ensures that only explicitly permitted connections are allowed, maintaining a strong security posture.

### Applying the principle of least privilege
<a name="_applying_the_principle_of_least_privilege"></a>

To apply the principle of least privilege, follow these practices:
+  **Start with restrictive policies and gradually add permissions as needed** – Begin by implementing deny-by-default policies at the cluster level, then incrementally add allow rules as you validate legitimate connectivity requirements. This approach forces teams to explicitly justify each external connection, creating a more secure and auditable environment.
+  **Regularly audit and remove unused policy rules** – Network policies can accumulate over time as applications evolve, leaving behind obsolete rules that unnecessarily expand your attack surface. Implement a regular review process to identify and remove policy rules that are no longer needed, ensuring your security posture remains tight and maintainable.
+  **Use specific domain names rather than broad patterns when possible** – Although wildcard patterns like `*.amazonaws.com` provide convenience, they also grant access to a wide range of services. Whenever feasible, specify exact domain names like `s3.us-west-2.amazonaws.com` to limit access to only the specific services your applications require, reducing the risk of lateral movement if a workload is compromised.

### Using DNS-based policies in Amazon EKS
<a name="_using_dns_based_policies_in_amazon_eks"></a>

Consider the following when you use DNS-based policies in Amazon EKS:
+ DNS-based rules defined using the `ApplicationNetworkPolicy` are only applicable to workloads running in EC2 instances launched by EKS Auto Mode. If you are running a mixed mode cluster (consisting of both EKS Auto and non-EKS Auto worker nodes), your DNS-based rules are only effective in the EKS Auto Mode worker nodes (EC2 managed instances).
+ DNS-based rules control which IP addresses your Pods can connect to. They don’t block DNS queries. Your Pods can still resolve domain names that aren’t on the allow list, so DNS itself can be used as a data channel, for example by encoding data in query names or by reading TXT record answers. If your VPC uses the Amazon Route 53 Resolver, you can filter DNS queries with Route 53 Resolver DNS Firewall. For more information, see [Interaction with Amazon Route 53 DNS Firewall](#auto-net-pol-dns-firewall).

### Validating your DNS policies
<a name="_validating_your_dns_policies"></a>

To validate your DNS policies, follow these practices:
+  **Use staging clusters that mirror production network topology for testing** – Your staging environment should replicate the network architecture, external dependencies, and connectivity patterns of production to ensure accurate policy testing. This includes matching VPC configurations, DNS resolution behavior, and access to the same external services your production workloads require.
+  **Implement automated testing for critical network paths** – Build automated tests that validate connectivity to essential external services as part of your CI/CD pipeline. These tests should verify that legitimate traffic flows are permitted while unauthorized connections are blocked, providing continuous validation that your network policies maintain the correct security posture as your infrastructure evolves.
+  **Monitor application behavior after policy changes** – After deploying new or modified network policies to production, closely monitor application logs, error rates, and performance metrics to quickly identify any connectivity issues. Establish clear rollback procedures so you can rapidly revert policy changes if they cause unexpected application behavior or service disruptions.

### Interaction with Amazon Route 53 DNS Firewall
<a name="auto-net-pol-dns-firewall"></a>

Amazon EKS Admin and Network policies are evaluated first at the Pod level when traffic is initiated. If an Amazon EKS network policy allows egress to a specific domain, the Pod then performs a DNS query that reaches the Route 53 Resolver. At this point, Route 53 DNS Firewall rules are evaluated. If DNS Firewall blocks the domain query, DNS resolution fails and the connection cannot be established, even though the Amazon EKS network policy allowed it. This creates complementary security layers: Amazon EKS DNS-based network policies provide Pod-level egress control for application-specific access requirements and multi-tenant security boundaries, while DNS Firewall provides VPC-wide protection against known malicious domains and enforces organization-wide blocklists.