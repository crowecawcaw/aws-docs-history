

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Customize the CoreDNS Corefile on EKS Auto Mode nodes

On EKS Auto Mode nodes, CoreDNS runs as a `systemd` service (`coredns.service`) on each node instead of as a Deployment in the `kube-system` namespace. Instead of a `coredns` ConfigMap in `kube-system`, each node uses a built-in default Corefile. For an IPv4 cluster, it matches the example in [Step 1: Create the ConfigMap](#auto-coredns-configmap). The CoreDNS customization steps for standard EKS clusters don’t apply. For more information about how cluster DNS works on EKS Auto Mode nodes, see [CoreDNS considerations](auto-networking.md#dns-consider).

To change CoreDNS configuration on Auto Mode nodes, create a ConfigMap in the `kube-system` namespace that holds your Corefile, and reference it from a `NodeClass`. An agent on each node applies the Corefile when the node boots and watches the ConfigMap for changes. The agent validates each Corefile before it applies it. If the agent rejects or reverts a Corefile, the EKS node monitoring agent posts an event on the node.

## When to use a custom Corefile
<a name="_when_to_use_a_custom_corefile"></a>

Use a custom Corefile to change CoreDNS configuration that the default Corefile doesn’t cover. For example, you can add a conditional forwarder that sends one domain to an on-premises DNS server, or change the response cache time to live (TTL). Auto Mode nodes serve cluster DNS with the default Corefile until you opt in, so if the default works for your workloads, you don’t need to do anything.

The Corefile applies to every node that uses the `NodeClass` that references its ConfigMap. Nodes from other node classes, and any non-Auto Mode nodes that use the CoreDNS Deployment, are unaffected.

## Prerequisites
<a name="_prerequisites"></a>
+ An Amazon EKS Auto Mode cluster. For more information, see [Create a cluster with Amazon EKS Auto Mode](create-auto.md).
+  `kubectl` installed and configured. For more information, see [Set up to use Amazon EKS](setting-up.md).
+ A custom `NodeClass` paired with a custom `NodePool`. The built-in `general-purpose` and `system` node pools use the automatically provisioned `default` `NodeClass`, which you shouldn’t edit. For more information, see [Automate cluster infrastructure with EKS Auto Mode](automode.md), [Create a Node Class for Amazon EKS](create-node-class.md), and [Create a Node Pool for EKS Auto Mode](create-node-pool.md).
+ The cluster DNS IP address. CoreDNS on Auto Mode nodes listens on this address. For the steps to derive it from the cluster’s Service CIDR, see [Determining the CoreDNS IP address](auto-net-pol.md#auto-net-pol-coredns-ip).

## Step 1: Create the ConfigMap
<a name="auto-coredns-configmap"></a>

Create a ConfigMap in the `kube-system` namespace with your Corefile under the `Corefile` key in `data`. The agent doesn’t read `binaryData`, so a Corefile stored there counts as missing. The example is the default Corefile for an IPv4 cluster, so start from it and add your changes. Replace both instances of {{10.100.0.10}} with the CoreDNS IP address for your cluster. Keep the `kubernetes` block, including its `kubeconfig` line, because the agent rejects a Corefile without it. Also keep `health localhost:8080`. The node’s health check uses it, and CoreDNS restarts repeatedly without it. If you omit `bind`, the agent adds it for you. For the other directives the agent adds, see [Corefile requirements](#auto-coredns-requirements).

The `hosts` block maps `kube-dns.kube-system.svc.cluster.local` to the CoreDNS IP address, so that name keeps resolving on a cluster that has no `kube-dns` Service. Keep its `fallthrough` line. Without it, every other name fails to resolve. For more information, see [Corefiles that pass validation but break DNS](#auto-coredns-pitfalls).

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns-auto
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        bind {{10.100.0.10}}
        hosts {
            {{10.100.0.10}} kube-dns.kube-system.svc.cluster.local
            fallthrough
        }
        log . {
          class denial error
        }
        errors
        health localhost:8080
        ready localhost:8181
        kubernetes cluster.local in-addr.arpa ip6.arpa {
            kubeconfig /etc/kubernetes/coredns/kubeconfig
            pods insecure
            fallthrough in-addr.arpa ip6.arpa
        }
        prometheus localhost:9153
        forward . /etc/resolv.conf
        cache 30
        loop
        reload 5s 2s
        loadbalance
    }
```

Save the ConfigMap as `coredns-configmap.yaml`, and then apply it:

```bash
kubectl apply -f coredns-configmap.yaml
```

## Step 2: Point a NodeClass at the ConfigMap
<a name="auto-coredns-nodeclass"></a>

**Important**  
Create the ConfigMap before you reference it. While `configMapRef` names a ConfigMap that doesn’t exist or has an empty `Corefile` key, the `NodeClass` reports a not ready status, and node pools that use it don’t launch new nodes.

**Important**  
Setting `configMapRef` on a `NodeClass` that already has nodes replaces all of those nodes. Changing or removing it later replaces them again. For more information, see [Change or remove the ConfigMap reference](#auto-coredns-ref-change).

Set `spec.advancedNetworking.coredns.configMapRef.name` on the `NodeClass` to the name of the ConfigMap. The ConfigMap is always read from the `kube-system` namespace, so you only supply the name.

```yaml
apiVersion: eks.amazonaws.com/v1
kind: NodeClass
metadata:
  name: custom-dns
spec:
  role: MyNodeRole

  subnetSelectorTerms:
    - tags:
        Name: "private-subnet"

  securityGroupSelectorTerms:
    - tags:
        Name: "eks-cluster-sg"

  advancedNetworking:
    coredns:
      configMapRef:
        name: coredns-auto
```

Save the `NodeClass` as `nodeclass.yaml`, apply it, and then reference it from a `NodePool`. For more information, see [Create a Node Pool for EKS Auto Mode](create-node-pool.md).

```bash
kubectl apply -f nodeclass.yaml
```

After you set the field, new nodes that use the `NodeClass` start on your Corefile. Later edits to the Corefile in the ConfigMap reach running nodes without a node replacement. For more information, see [How nodes apply the Corefile](#auto-coredns-apply).

## Step 3: Confirm that the Corefile was applied
<a name="auto-coredns-verify"></a>

When the agent rejects or reverts a Corefile, the EKS node monitoring agent posts a `Warning` event on that node. A node that applies the Corefile successfully doesn’t post one. The event’s `reason` is `NetworkingReady`, its source is `eks-node-monitoring-agent`, and its message starts with the Corefile status followed by `: {{detail}} `, for example `CoreDNSCorefileValidationFailed: {{detail}} `. To list these events for all nodes, run the following command. The newest events are listed last.

```bash
kubectl get events -A --field-selector reason=NetworkingReady,involvedObject.kind=Node --sort-by=.lastTimestamp
```

To list the events for one node, replace {{node-name}} with the name of the node.

```bash
kubectl get events -A --field-selector reason=NetworkingReady,involvedObject.kind=Node,involvedObject.name={{node-name}} --sort-by=.lastTimestamp
```

These node events don’t appear in the output of `kubectl describe node`.

If neither command returns a Corefile status, the nodes haven’t reported a rejected or reverted Corefile. An earlier failure event can stay listed after you fix the Corefile, so check when the newest event was posted. For the statuses and what each one means, see [Validation failures and reverts](#auto-coredns-failures). For more information about node events, see [Node events](learn-status-conditions.md#status-node-events).

A missing or empty ConfigMap doesn’t produce a node event. Instead, the `NodeClass` reports a not ready status. For more information, see [How nodes apply the Corefile](#auto-coredns-apply).

## How nodes apply the Corefile
<a name="auto-coredns-apply"></a>

### New nodes
<a name="auto-coredns-new-nodes"></a>

A new node starts CoreDNS on your Corefile. The Corefile is passed to the node at launch, and the agent validates and applies it before CoreDNS starts. If applying it takes more than 30 seconds, CoreDNS starts on the default Corefile and the agent applies your Corefile right after. If CoreDNS refuses your Corefile at startup, the agent switches the node to the default Corefile, reports `CoreDNSCorefileRevertedToBaseline`, and doesn’t retry that Corefile until you change it. A node that launches within about a minute of an edit to the ConfigMap can start on the previous Corefile, and then the agent applies the current one right after boot.

### Running nodes
<a name="auto-coredns-running-nodes"></a>

Edits to the Corefile in the ConfigMap reach running nodes without a node replacement. The agent on each node validates and applies the change, and then checks that CoreDNS loaded the new Corefile and stayed healthy. A change usually takes effect within about 30 seconds.

### Deleting the ConfigMap
<a name="auto-coredns-delete-configmap"></a>

If you delete the ConfigMap or empty its `Corefile` key, running nodes keep serving the last Corefile that they applied and stay healthy, and no event is posted. Instead, the `NodeClass` reports a not ready status while `configMapRef` names a missing or empty ConfigMap, and node pools that use it launch no new nodes until you restore the ConfigMap or remove `configMapRef`. To see the `NodeClass` status, run the following command. Replace {{custom-dns}} with the name of your `NodeClass`.

```bash
kubectl describe nodeclass {{custom-dns}}
```

## Change or remove the ConfigMap reference
<a name="auto-coredns-ref-change"></a>

Any change to `configMapRef.name` on an existing `NodeClass` marks every node that uses it as drifted, and EKS Auto Mode replaces those nodes. This includes setting the field, removing it, and pointing it at a different ConfigMap, even one with identical content. If the new ConfigMap doesn’t exist, the `NodeClass` reports a not ready status, and EKS Auto Mode doesn’t replace nodes until you create the ConfigMap. Until a node is replaced, it keeps following the ConfigMap that it used before the change, including any edits to it.

To go back to the default Corefile, remove `configMapRef` from the `NodeClass`. The replacement nodes start on the default Corefile.

## Corefile requirements
<a name="auto-coredns-requirements"></a>

The agent validates your Corefile before it applies it. If the Corefile doesn’t meet the following requirements, the agent rejects it, and the node keeps serving the Corefile it’s already serving. The node monitoring agent then posts a `Warning` event on the node.

### Block nesting
<a name="auto-coredns-block-nesting"></a>

A server block can contain plugin blocks, but a plugin block can’t contain another block. For example, `forward . 10.0.0.1 { policy { sequential } }` is rejected.

### Server blocks
<a name="auto-coredns-server-blocks"></a>
+ The Corefile needs exactly one root zone server block (`.:53 { …​ }`) that doesn’t use `view`. CoreDNS answers every query that no other server block or view matches from this block.
+ The root zone block must contain the `kubernetes` plugin with `kubeconfig /etc/kubernetes/coredns/kubeconfig`, as in the example in [Step 1: Create the ConfigMap](#auto-coredns-configmap). CoreDNS on the node can’t reach the Kubernetes API without that kubeconfig. Other server blocks can’t contain `kubernetes`.
+ A `view` on the root zone is accepted, but the clients that it matches lose cluster DNS. For more information, see [Corefiles that pass validation but break DNS](#auto-coredns-pitfalls).

### Directives the agent adds
<a name="auto-coredns-added-directives"></a>

The agent adds the following directives if your Corefile doesn’t include them:
+  `bind` with the cluster DNS IP address, in every server block.
+  `ready localhost:8181`, `prometheus localhost:9153`, and `reload 5s 2s`, in the root zone block.

### Listen address and port
<a name="auto-coredns-listen-address"></a>
+ Every server block must serve unencrypted DNS on port `53`.
+  `bind` can list only the cluster DNS IP address. Other addresses aren’t available on every node, so the agent rejects them.

### Rules for every plugin
<a name="auto-coredns-plugin-rules"></a>
+ Link-local and AWS metadata addresses are rejected, in any encoding.
+ File paths are rejected. This includes arguments that start with `/`, `./`, or `../`, a bare `/` or `..`, and `file://` or `unix://` URLs. The only paths you can use are `/etc/kubernetes/coredns/kubeconfig`, which is the node’s own kubeconfig for CoreDNS, and `/etc/resolv.conf`.
+ Plugins and options that read a file from the node are rejected even when you give a bare file name. CoreDNS looks for that name in its working directory on the node. They’re listed in the following sections.
+ Environment placeholders such as `{$NAME}` and `{%NAME%}` are rejected. Write the value itself.
+ Validation errors for these rules give the line number of the problem and never repeat the value, so secrets such as TSIG keys don’t appear in events. TSIG keys follow the same rules, so a key that starts with `/` is rejected as a file path. Generate a new key if that happens.

### Supported plugins
<a name="auto-coredns-supported-plugins"></a>

The agent accepts the plugins compiled into the CoreDNS versions that Auto Mode ships (1.11 through 1.14), except for the following, which run commands on the node or read files from it:
+  `on`, `tls`, `sign`, `geoip`, `file`, `auto`, and `root` 
+ The `import` directive and snippets such as `(common) { log }` 
+  `dnssec` with `key file` keys. `dnssec` with `key aws_secretsmanager` keys is accepted.
+ The `credentials` option of `route53` and `clouddns` 

To serve records from the Corefile instead of `file` or `auto`, use inline `hosts` entries (with `fallthrough`) or `template`. A plugin that isn’t compiled into those versions is rejected, including one that a later CoreDNS version adds. If the CoreDNS version on the node doesn’t include a plugin that you use, CoreDNS refuses the Corefile and the agent reverts it.

The `route53` plugin, and `dnssec` with `key aws_secretsmanager` keys, authenticate as the node IAM role. They work only if you grant that role read access to the Amazon Route 53 hosted zones or AWS Secrets Manager secrets they use. Anyone who can edit the ConfigMap can then use that access, so grant only what the Corefile needs. The `hosts` plugin also serves the entries in the node’s `/etc/hosts` file, along with your inline entries.

The `debug` and `erratic` plugins are accepted, but use them with care because both can degrade DNS resolution on the node. `debug` turns off CoreDNS panic recovery, so any panic stops DNS on the node. `erratic` drops, delays, or truncates DNS queries as its parameters specify.

### Plugin restrictions
<a name="auto-coredns-plugin-restrictions"></a>

Several plugins are accepted only in a restricted form:
+  `ready`, `prometheus`, and `health` need an explicit address on a fixed port: `ready localhost:8181`, `prometheus localhost:9153`, and `health localhost:8080`. The host can be `localhost`, `127.0.0.1`, or `[::1]`, because the node checks these listeners there.
+  `pprof` needs an explicit loopback address, and `dnstap` accepts only a loopback socket.
+  `forward` and `grpc` reject the file-based `tls CERT KEY CA` form; a bare `tls` option is accepted.
+  `kubernetes` needs `kubeconfig /etc/kubernetes/coredns/kubeconfig`, rejects any other kubeconfig path, and rejects the `endpoint` and `tls` options.
+  `transfer`, `secondary`, `trace`, and `etcd` accept only literal loopback or private-range IP addresses. Hostnames are rejected, and so is `transfer to *`. The `etcd` plugin also rejects the `path` option and the file-based `tls` form.
+  `hosts` accepts only inline entries, not a file argument. `tsig` accepts only inline `secret` keys, not `secrets`. `autopath` accepts only `autopath @kubernetes`.
+  `errors` writes only to `stdout` or `stderr`.

Options that take a single value, such as `cache` `servfail`, `health` `lameduck`, the `hosts` plugin’s `ttl` and `reload` options, the `timeouts` options, and `trace` `every`, accept exactly one value.

### Value ranges
<a name="auto-coredns-value-ranges"></a>

The following table lists the limits that the node enforces.


| Setting | Allowed values | 
| --- | --- | 
|  `bufsize`  |  `512`–`4096`  | 
|  `cache` TTL | At least `1` second | 
|  `reload`  | An interval of at least 2 seconds, a jitter of at least 1 second, and an interval plus jitter of 10 seconds or less. CoreDNS caps the jitter at half the interval, and the limit uses the capped value. A bare `reload` uses the CoreDNS default of 30 seconds plus 15 seconds of jitter, so it’s rejected. Use `reload 5s 2s` instead. | 
|  `rewrite`  | Up to 32 rules in each server block | 
|  `forward`  | Up to 15 upstream servers in each `forward` directive | 
|  `acl`  | Up to 64 rules in each `acl` directive | 
|  `cache` and `dnssec` capacity | Up to 1,000,000 entries for `cache` `success` and `denial`, and for `dnssec` `cache_capacity`  | 
|  `quic`  |  `max_streams` up to `1024`, `worker_pool_size` up to `65536`  | 

Other numeric and duration options accept the same ranges as CoreDNS itself, except that negative values are always rejected. Some options that newer CoreDNS versions added are rejected until they’re reviewed for Auto Mode nodes.

The `reload` limit makes sure that CoreDNS reads a new Corefile before the agent checks that it loaded. The jitter must be at least 1 second because CoreDNS versions before 1.14.2 reject a lower jitter, including `0`.

### Size
<a name="auto-coredns-size"></a>

The Corefile must be 4096 bytes or less, and 8192 bytes or less after the agent adds the required directives. Each server block gets a `bind`, so the added size grows with the number of server blocks. A Corefile over 4096 bytes that still fits in EC2 user data leaves the `NodeClass` ready. The agent on running nodes rejects it with `CoreDNSCorefileValidationFailed`, the nodes keep their current Corefile, and new nodes start on the default Corefile. If the Corefile is so large that the node configuration no longer fits in EC2 user data, the `NodeClass` reports a not ready status with the message `Rendered node configuration exceeds the EC2 user data size limit`. Shorten the Corefile to fix either case.

## Forward queries to the Amazon DNS server
<a name="auto-coredns-upstream"></a>

The `forward . /etc/resolv.conf` line in the example already sends queries to the Amazon DNS server (Route 53 Resolver), unless your VPC’s DHCP option set names other DNS servers. On IPv6 clusters, use it to reach the Amazon DNS server, because `fd00:ec2::253` is rejected.

To forward a single zone to the Amazon DNS server by IP address, use the address at the base of your VPC’s primary IPv4 CIDR block plus two. For example, in a VPC with the CIDR block `10.0.0.0/16`, use `forward . 10.0.0.2`. For more information, see [Understanding Amazon DNS](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html) in the *Amazon VPC User Guide*.
+ The Amazon DNS server addresses `169.254.169.253` and `fd00:ec2::253` are rejected, because the agent rejects link-local and AWS metadata addresses.
+ Don’t use the base plus two address of a subnet, such as `10.0.32.2` in the subnet `10.0.32.0/19`. AWS reserves that address, but it isn’t the Amazon DNS server, and queries to it can time out.

## Corefiles that pass validation but break DNS
<a name="auto-coredns-pitfalls"></a>

The agent accepts and applies the following Corefiles without posting an event, but they stop names from resolving.
+  ** `hosts` without `fallthrough` in the root zone block** – The `hosts` plugin then answers every query that reaches the root zone block. Names that aren’t in the `hosts` block fail to resolve, including the cluster’s Service names. Always include `fallthrough` in a `hosts` block in the root zone block.
+  ** `view` on the root zone** – The `kubernetes` plugin isn’t allowed in a block that uses `view`. Clients that a root zone `view` matches can’t resolve cluster names. To answer some clients differently, put the `view` blocks on a zone of their own, such as `corp.example.com:53`.
+  **The root zone forwarded to a public resolver** – Public names resolve, but names that only the Amazon DNS server can answer don’t, such as EC2 private DNS hostnames and records in Route 53 private hosted zones. Forward only the zones that need another resolver, and keep `forward . /etc/resolv.conf` in the root zone block.
+  **A reverse zone that covers the Service CIDR** – A block such as `10.in-addr.arpa:53` answers PTR lookups for Service IP addresses instead of the `kubernetes` plugin. Use a narrower reverse zone that doesn’t include the Service CIDR.
+  **Zone names with uppercase letters or wildcards** – CoreDNS matches queries against zone names exactly as written, so a block for `EXAMPLE.ORG:53` or `*.example.org:53` never answers. Write zone names in lowercase. To serve every name under a domain, use the domain itself, for example `example.org:53`.
+  **Upstream servers that don’t answer** – The agent doesn’t check that your `forward` targets answer before it applies the Corefile. If a target is unreachable, names that go to it fail to resolve.

## Validation failures and reverts
<a name="auto-coredns-failures"></a>

Validation runs before the agent applies a Corefile, so a Corefile that fails validation never reaches the running CoreDNS service. A Corefile that the agent rejects doesn’t interrupt DNS resolution on the node.

If a Corefile passes validation but CoreDNS refuses it at reload, the agent reverts the node to the last Corefile it applied, or to the default Corefile if it hasn’t applied one. After three failed attempts, the agent stops retrying that Corefile until you change the Corefile. A Corefile that makes CoreDNS exit isn’t retried. Changes to the ConfigMap’s labels or annotations don’t start a new attempt.

CoreDNS refuses the following Corefiles, so the agent reverts them:
+ The same zone in two server blocks that don’t use `view`, or a block that uses `view` after the block for the same zone that doesn’t. A reverse zone written as a CIDR, such as `10.0.0.0/8:53`, is the same zone as `10.in-addr.arpa:53`.
+ A second `hosts`, `loop`, `grpc`, `view`, or `dnssec` in one server block.
+ A plugin name with uppercase letters, such as `Cache 30`.
+ A `forward` or `grpc` upstream that isn’t an IP address or a file, such as a hostname.
+  `forward` to the cluster DNS IP address on port `53`. That address is the node’s own CoreDNS, and the `loop` plugin stops CoreDNS when it detects the loop. The node briefly has no DNS before the revert. The `loop` plugin doesn’t always detect the loop on a reload, so the Corefile can be applied and then stop CoreDNS later.

The following table lists the Corefile statuses. For each one, the node monitoring agent posts a `Warning` event on the node, and the status is the first part of that event’s message.


| Status | Description | 
| --- | --- | 
|  `CoreDNSCorefileValidationFailed`  | The Corefile in the ConfigMap failed validation. The node keeps serving the Corefile it was already serving. | 
|  `CoreDNSCorefileReloadFailed`  | The Corefile passed validation, but the agent couldn’t confirm that CoreDNS loaded it. The agent keeps retrying. | 
|  `CoreDNSCorefileRevertedToLastApplied`  | CoreDNS refused the Corefile, and the agent rolled the node back to the last Corefile it applied successfully. | 
|  `CoreDNSCorefileRevertedToBaseline`  | CoreDNS refused the Corefile, and the agent rolled the node back to the default Corefile because it had no previously applied Corefile to fall back to. | 

A deleted or empty ConfigMap has no status event. For what happens in that case, see [How nodes apply the Corefile](#auto-coredns-apply).

None of these events mark the node as `NotReady` or trigger node repair. The node’s `NetworkingReady` condition stays `True`. A replacement node would read the same ConfigMap and reach the same result.

The events give the Corefile status, not CoreDNS’s own error message. To see why CoreDNS refused a Corefile, read the `coredns.service` log on the node. To collect it continuously, see [Monitor the EKS Auto Mode runtime](auto-runtime-monitoring.md). To collect node logs once, see [Retrieve node logs using kubectl and Amazon S3](auto-get-logs.md). In that log bundle, the `coredns.service` lines are in `journalctl.log` inside `bottlerocket/logdog/bottlerocket-logs.tar.gz`.

## Considerations
<a name="_considerations"></a>
+  **One ConfigMap per NodeClass** – Each `NodeClass` references a single ConfigMap. To run different Corefiles on different nodes, create a `NodeClass` and `NodePool` for each one and schedule workloads to them with taints, tolerations, or node selectors.
+  **Fix the Corefile in place** – Because a rejected Corefile leaves the previous Corefile serving, and a replacement node reads the same ConfigMap, correcting the ConfigMap is the way to recover. Deleting nodes doesn’t help.
+  **CoreDNS version and plugins** – The CoreDNS binary, its version, and its plugins come with the Auto Mode AMI. You can’t add plugins or change the CoreDNS version.
+  **Mixed clusters** – On a cluster with both Auto Mode and non-Auto Mode nodes, this setting only affects Auto Mode nodes. Non-Auto Mode nodes use the CoreDNS Deployment and its `coredns` ConfigMap. For more information, see [Managing CoreDNS for DNS in Amazon EKS clusters](managing-coredns.md).

## Related resources
<a name="_related_resources"></a>
+  [Create a Node Class for Amazon EKS](create-node-class.md) – Complete `NodeClass` configuration guide
+  [CoreDNS considerations](auto-networking.md#dns-consider) – How cluster DNS works on EKS Auto Mode nodes
+  [Detect node health issues with the EKS node monitoring agent](node-health-nma.md) – The EKS node monitoring agent
+  [Monitor the EKS Auto Mode runtime](auto-runtime-monitoring.md) – Collect CoreDNS logs and metrics from Auto Mode nodes
+  [Retrieve node logs using kubectl and Amazon S3](auto-get-logs.md) – Retrieve node logs once with `kubectl` and Amazon S3
+  [Using CoreDNS for Service Discovery](https://kubernetes.io/docs/tasks/administer-cluster/coredns/) in the Kubernetes documentation