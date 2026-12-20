

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Security model and parent instance trust assumptions

Isolated and confidential pods run your workload inside a Nitro Sandbox, which provides hardware-enforced isolation from the parent instance. However, the parent instance still controls resources that the sandbox depends on: CPU, memory, network, and storage. This page describes what the parent instance can and cannot do, and what assumptions your workload code should make.

## Trust boundary and supported inputs
<a name="sandboxing-trust-boundary"></a>

Isolated and confidential pods treat the Nitro Sandbox as the security boundary. The feature is designed to run untrusted container images. The binaries, libraries, and scripts that execute inside the container can come from an untrusted source, and the sandbox contains them so a compromised workload cannot reach the parent instance or other pods. It is not designed to run untrusted pod specs. `hostPath` volumes resolve against the sandbox’s own filesystem, not the parent instance’s filesystem, so a pod cannot use them to read or write files on the parent instance.

The pod spec and the Cedar policy generated from it are trusted inputs. This includes the container image references, command and args, environment variables, volumes and mounts, `securityContext`, and resource requests and limits.

**Restrict pod spec authorship**  
Restrict who can create or modify pods that use the `isolated-sandbox` or `confidential-sandbox` runtime class with Kubernetes RBAC and admission control. An actor who can author a pod spec chooses the image, the mounts, and (in isolated mode) the container admission fields. Treat pod spec submission as a privileged operation.

## The guest workload is outside the confidentiality boundary
<a name="sandboxing-workload-boundary"></a>

Confidential mode protects the workload’s data from the parent instance. It does not protect that data from the workload itself. A workload running inside a confidential sandbox can defeat its own confidentiality protections in ways the runtime cannot prevent. For example:
+ Writing secrets to stdout or stderr when `ReadLogs` is permitted, or to any file the parent instance can otherwise read.
+ Writing plaintext secrets to an Amazon EFS volume. The parent instance can mount the same filesystem directly with its own IAM identity.
+ Writing plaintext to an Amazon EBS volume mounted through the EBS CSI driver. EBS volumes are attached as raw virtio-blk devices and the parent instance can read their contents directly.
+ Sending secrets to an attacker-controlled endpoint over the network. TLS hides the traffic from the parent instance, but the destination receives the plaintext.
+ Loading and executing untrusted code at runtime (for example, `curl | sh`, a plugin downloaded on start, or a user-supplied script) that then exfiltrates data.

**Audit responsibility**  
When you use confidential mode to protect sensitive data, you are responsible for auditing the container images, application code, and any runtime-loaded extensions that will handle that data.

## Why external attestation verification is required
<a name="sandboxing-external-attestation"></a>

The Cedar policy is authored by the cluster administrator and delivered to the sandbox as a pod annotation. The Nitro Sandbox measures the policy into Platform Configuration Register 17 (PCR17), but measurement alone is passive: no component inside the sandbox or on the parent instance verifies the measurement against an expected value. The trust loop is closed only when an external service checks the attestation document before releasing secrets. AWS KMS serves this role.

When you configure a KMS key policy with `kms:RecipientAttestation:PCR<PCR_ID>` conditions on PCR values, KMS validates the attestation document attached to each Decrypt request and releases the data key only if the measurements match. A modified policy produces a different PCR17 value, so KMS refuses to decrypt. For more information, see [AWS KMS condition keys for AWS Nitro Enclaves](https://docs.aws.amazon.com/kms/latest/developerguide/conditions-nitro-enclave.html).

PCR17 measures the policy. The policy pins the image for every init and app container in the pod, by digest or by required signer, along with args, environment variables, and mounts. PCR17 covers that code indirectly. The contents of ConfigMaps, Secrets, and projected volumes, and any code that the workload loads at runtime, are not measured. The sandbox extends and locks PCR17 once, so its value doesn’t change while the pod runs.

KMS releases a key to any sandbox whose PCR17 matches, not to one specific pod. Every replica of a Deployment, StatefulSet, or other controller shares one policy and therefore one PCR17 value. Every container in the pod can obtain an attestation document, so any of them, including a sidecar, can use a key gated on the pod’s PCR17. Give workloads that must not share secrets separate KMS keys, and audit every container in the pod.

Isolated sandboxes boot the same guest system image, so they present the same guest image measurements. An isolated sandbox without a policy annotation loads a built-in policy that permits everything. It measures that policy into PCR17. A KMS key policy must therefore pin both PCR17 and a measurement of the guest system image. For guest system images that EKS provides, use `PCR8:ServiceName`, as described in [Configure KMS key policies for attestation](sandboxing-confidential-setup.md#sandboxing-kms-attestation).

Changing any field that the policy pins, such as an image digest, changes PCR17, so you must update the PCR17 condition in the KMS key policy. When you use signed images, you can update an image without changing the policy. For more information, see [Image signature verification](sandboxing-confidential-setup.md#sandboxing-image-signature-verification).

Updating the guest system image doesn’t change PCR17 or `PCR8:ServiceName`, so the KMS key policy doesn’t need to change.

**Configure attestation conditions**  
Always configure `kms:RecipientAttestation:PCR17` (policy hash) and `kms:RecipientAttestation:PCR8:ServiceName` (system image signer) conditions on any KMS key that protects confidential workload data. This is the mechanism that enforces the integrity of the Cedar policy and system image against modification. Attestation without a verifier is a measurement without enforcement. For more information, see [Run a pod in confidential mode](sandboxing-confidential-setup.md).

## What the parent instance cannot do
<a name="sandboxing-parent-cannot"></a>

The AWS Nitro hypervisor and the Nitro Sandbox runtime together enforce the following:
+ The parent instance cannot read or write guest memory.
+ The parent instance cannot access CPU register state inside the sandbox.
+ The parent instance cannot forge attestation documents or NSM measurements.
+ The parent instance cannot decrypt encrypted image layers (decryption keys exist only inside the sandbox).
+ In confidential mode, the parent instance cannot read the container writable layer or `emptyDir` volumes. These are stored on an encrypted overlay (dm-crypt over dm-integrity) inside the sandbox. Authentication tags are held in guest memory rather than on the overlay disk, so the parent instance cannot roll the layer back by restoring an earlier snapshot.
+ The parent instance cannot read or modify NFS traffic between the sandbox and Amazon EFS mount targets. The guest terminates TLS to the mount target and verifies the server certificate.

## What the parent instance can do
<a name="sandboxing-parent-can"></a>

The parent instance controls the resources that the sandbox depends on. A malicious or compromised parent instance can:


| Capability | Description | 
| --- | --- | 
| Deny service | The parent instance can terminate the sandbox, starve it of CPU or memory, drop network packets, or corrupt storage. No technical mitigation can prevent denial of service. | 
| Provide false placement metadata | Region, availability zone, and availability zone ID are provided by the parent instance and can be faked. Do not make security decisions based on placement metadata. | 
| Manipulate network traffic | Network policies and security groups are enforced on the parent instance, outside the sandbox. A compromised workload inside the sandbox cannot disable them, which protects the node and the VPC from the sandbox. A compromised parent instance can still observe, delay, drop, or modify unencrypted network traffic, including DNS. The parent instance also writes the pod’s `/etc/hosts`, so it can point `localhost` at an address outside the pod. Use `127.0.0.1` rather than `localhost` for communication within the pod. Always use TLS for all sensitive communication and verify server certificates. | 
| Read or write shared NFS storage | The parent instance has network access to the VPC and its own IAM identity. It can mount any EFS filesystem that its credentials permit. TLS prevents reading traffic in flight but does not prevent out-of-band access. | 
| Provide incorrect time | The parent instance controls the guest’s clock source and proxies NTP. A malicious parent can skew time. Do not rely on wall-clock time for security decisions without additional safeguards. | 
| Deliver arbitrary content for allowed paths | The Cedar policy controls which paths the parent can write, but not the content. Treat all such configuration as untrusted. | 
| Read logs and exec I/O if policy permits | If the Cedar policy permits `ReadLogs`, `Exec`, or `WriteStdin`, the parent instance receives that data. Deny these actions if your workload processes confidential data. | 
| Obtain Pod Identity credentials | The parent instance can mint Pod Identity credentials for any pod scheduled on the node. Treat the pod identity role’s permissions as available to the parent instance. | 
| Connect to guest-bound vsock ports | Any root process on the parent instance with access to the Firecracker vsock socket can connect to ports bound inside the guest. This channel bypasses the absence of a network device. | 

## Guidelines for workload code
<a name="sandboxing-workload-guidelines"></a>

When writing code that runs inside a Nitro Sandbox in confidential mode:
+  **Use TLS for all external communication.** The parent instance can intercept unencrypted traffic. Always use HTTPS or TLS, and verify server certificates.
+  **Bake trust anchors into the image.** ConfigMaps, Secrets, and projected volumes are content the parent instance controls. Anything your workload trusts for a security decision, especially CA bundles and pinned certificates, must come from the container image, which the policy pins by digest.
+  **Use DNS-over-TLS or DNS-over-HTTPS.** The parent instance can observe DNS queries and modify responses.
+  **Do not trust placement metadata for security decisions.** Region and availability zone metadata can be faked.
+  **Use encrypted container images for confidential content.** Container image layers are visible to the parent instance unless encrypted.
+  **Use AWS KMS key ARNs, not aliases.** The sandbox derives the KMS endpoint from the ARN itself, ignoring any region metadata from the parent instance. Key aliases do not contain region information.
+  **Gate KMS access on attestation.** Use `kms:RecipientAttestation:PCR<PCR_ID>` conditions to ensure secrets are only released to workloads with the expected PCR values. Include at minimum PCR8:ServiceName (system image signing certificate) and PCR17 (policy hash).
+  **Treat the parent instance ID as visible in attestation documents.** The NSM attestation document includes a module ID in the format `i-<instance-id>-enc<enclave-id>`, so anyone who receives an attestation document can tell which EC2 instance ran the sandbox. Do not treat instance placement as confidential if you share attestation documents with third parties.
+  **Restrict logs and exec in the policy.** Log streaming and exec relay data from the sandbox to the parent instance. If your workload processes confidential data that could appear in stdout/stderr, deny logs as well.
+  **Do not rely on CSI-mounted secrets for confidentiality.** Secrets delivered by the Secrets Store CSI Driver are visible to the parent instance. Store secrets encrypted and decrypt inside your application code using a KMS key gated by attestation.
+  **Treat Pod Identity credentials as visible to the parent instance.** Follow least privilege on the pod identity role.
+  **Encrypt confidential data before writing to shared NFS storage.** EFS volumes are visible to anyone with IAM access to the filesystem. The mount uses the EFS CSI Node DaemonSet’s IAM identity, not the workload pod’s, so all pods on a node share one IAM principal. The generated policy permits any filesystem ID at a mount path. In confidential mode, write a custom permit that pins `context.file_system_id` so the parent instance cannot redirect the mount to a filesystem it controls. Do not rely on EFS access points to isolate pods on the same node from each other. For mounts with the `iam` option, the runtime signs the mount credential for the filesystem ID only, using the EFS CSI Node DaemonSet’s IAM identity that every pod on the node shares, so nothing outside the sandbox checks which access point the sandbox mounts. Mounts without the `iam` option use no credentials. A compromised pod that knows the ID of another access point on the same filesystem can mount it. To isolate pods that do not trust each other, give each its own filesystem, mount it with the `iam` option, and use a file system policy that requires IAM authorization. The runtime signs credentials for a pod only for the filesystems in that pod’s own volumes.
+  **Assume the parent instance can deny service at any time.** Design for unexpected termination. Use idempotent operations.