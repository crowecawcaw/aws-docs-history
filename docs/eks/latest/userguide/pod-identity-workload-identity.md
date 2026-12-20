

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Giving Amazon EKS workloads a verifiable identity with IAM for agents

**Note**  
IAM for agents is in preview release for Amazon EKS and is subject to change. It is available in all commercial AWS Regions except Middle East (Bahrain) (`me-south-1`) and Middle East (UAE) (`me-central-1`).

Amazon Elastic Kubernetes Service (Amazon EKS) is a platform where customers run a diverse set of workloads, often as microservices in a widely distributed environment. These workloads rarely operate in isolation. They communicate with one another and integrate with other services, both within AWS and beyond the boundaries of AWS. Consider agents that communicate with each other or reach external Model Context Protocol (MCP) servers, or workloads running in a service mesh. For many businesses, the pace of innovation keeps pushing these environments toward greater distribution. As they expand in this way, it becomes increasingly important to preserve a security posture in which workloads remain identifiable as they interact with each other and with external components.

By giving each workload a verifiable identity, you can establish a domain of trust whose members are workloads that Amazon EKS has attested against characteristics it can verify. After it is attested, a workload receives an identity along with a digital document, for example an X.509 certificate or a JWT token. The document carries that identity into the workload’s communications, whether with other workloads in the trust domain or with external systems that expect identification before they process a request. Because the identity is granular and verifiable, and tied to a specific workload, the actions that workload takes can be attributed back to it, which strengthens a team’s security posture and supports auditability. These actions already surface in AWS CloudTrail today when workloads use EKS Pod Identity. With workload identity, the workload’s SPIFFE ID also appears, so what you see in CloudTrail is tied to the identity that acted.

The same identity strengthens authorization. Access control is most effective when it answers two questions together: *who* is making a request and *what* they are allowed to do. A policy on its own answers *what* can be accessed. It is more effective when the *who* it applies to is a specific workload whose identity has been verified, rather than a coarser or less certain notion of the caller. Workload identity supplies that granular, verified *who*, so a policy can be written and enforced against a specific workload. Pairing the two, an attested identity and a policy scoped to it, gives a defense-in-depth model where access to a resource depends both on *who* the workload is and on *what* that identity is permitted to do.

This model is defined by an open standard called the *Secure Production Identity Framework for Everyone* ([SPIFFE](https://spiffe.io/)). SPIFFE establishes how a workload is given a verifiable identity and the form that identity takes. That form is known as a *SPIFFE ID*, and it is expressed as a string such as `spiffe://<trust-domain>/<workload-path-pattern>`. The identity itself is this SPIFFE ID, and it is carried in a credential such as an X.509 certificate or a JWT token. SPIFFE and its reference implementation [SPIRE](https://spiffe.io/docs/latest/spire-about/) are both graduated projects of the Cloud Native Computing Foundation (CNCF), a status that reflects their maturity and broad adoption across the industry.

IAM for agents is the AWS managed implementation of this model. It gives workloads a verifiable SPIFFE identity without requiring you to operate the underlying identity infrastructure yourself. AWS manages the control plane that issues identities, and your workloads receive their credentials through a mechanism they already have on the cluster.

On Amazon EKS, workload identity is delivered through the EKS Pod Identity agent. Amazon EKS attests each workload against the facts the cluster can prove about it, and the Pod Identity agent then delivers the workload its identity and credentials at runtime. The sections that follow describe how this works in more detail, how to enable it on your cluster, and how to use the identity it provides.

## Use cases
<a name="pod-id-wi-use-cases"></a>

Workload identity is useful whenever a workload needs a verifiable identity of its own, whether it is calling AWS, talking to another workload, or reaching a system outside the cluster. The following are the main scenarios it supports:
+  **Per-workload attribution and a single portable identity** – You can already attribute actions to a workload within AWS today using EKS Pod Identity. What workload identity adds is a single, portable identity for the workload that works the same way inside and outside AWS. An AWS Identity and Access Management (IAM) role is scoped to within AWS, whereas a SPIFFE identity is an open standard that the workload also carries beyond AWS. Without workload identity, a workload effectively has one identity model inside AWS (its IAM role) and separate arrangements for its interactions outside AWS, and you are left correlating the two. Workload identity gives the workload one verifiable identity that unifies both, so you can trace what a workload does holistically, inside AWS and out, against a single identifier. Agents are a live example: what an agent is allowed to access inside AWS and what it accesses outside can be tied to one identity. The identity is also externally verifiable through standard OIDC and X.509 mechanisms.
+  **Workload-to-workload authentication** – Let workloads prove their identity to one another before they communicate. Each workload can verify who it is talking to, so that only trusted workloads within your domain of trust establish a connection. Because each workload has a verifiable identity, this also enables mutual authentication between them, where both sides prove their identity to each other. That mutual authentication can in turn establish an encrypted channel, so the communication is not only trusted on both ends but can also be kept confidential as it crosses the network.
+  **Authentication to external systems** – Give a workload an identity that systems outside the cluster can recognize and verify. A workload can present its identity to an external system that is configured to trust it, and be authenticated without a shared secret or a long-lived credential.
+  **End-to-end auditability** – In a distributed environment with many workloads and many points of interaction, a key part of security is not only configuring beforehand which workloads are allowed to communicate, but also auditing afterward to confirm that only the right parties did. Accurate auditing depends on being able to tie activity back to who took part, which is difficult when workloads are not distinct and individually identifiable and their actions blur together under shared identities. With a verifiable identity unique to each workload, every action can be traced back to the specific workload that performed it. This gives security and audit teams a clear and accurate view of which workload did what, across the whole environment.

## How workload identities work
<a name="pod-id-wi-how-it-works"></a>

IAM for agents brings together three things: proving who a workload is, giving it an identity, and delivering that identity to the workload so it can use it. This section walks through each part.

The following diagram shows how a Pod gets its identity.

![A Pod asks the EKS Pod Identity agent for credentials, which Amazon EKS and IAM for agents issue after attestation.](https://docs.aws.amazon.com/eks/latest/userguide/images/pod-id-wi-issuance.png)


### Proving a workload with attestation
<a name="pod-id-wi-attestation"></a>

Amazon EKS is the attestation authority for the workloads in your cluster. Before a workload is given an identity, Amazon EKS first establishes who that workload is, a step called *attestation*. Rather than letting a workload claim an identity for itself, Amazon EKS derives the identity from facts it verifies about the workload from the cluster, so a workload can’t obtain an identity other than the one its attested facts produce. Attestation fixes the identity at the point it is issued; it is not a continuing binding to the running workload, and the issued credential can be held by any principal able to obtain the workload’s token. For what attestation does and does not guarantee, and the controls the binding depends on, see [Considerations and limitations](#pod-id-wi-considerations). Amazon EKS presents the attested facts to IAM for agents, which issues the identity.

Amazon EKS attests the following facts about a workload: the cluster name, the cluster ARN, the namespace, the service account, the Pod name, the Pod UID, and the name of the node that the Pod runs on. Amazon EKS attests these facts on all Kubernetes versions that Amazon EKS supports.

You can use any of these facts in a template’s attestation policy, which decides which workloads are issued an identity. All of them except the cluster ARN can also appear in the identity itself, through the template’s path pattern. The default templates build the identity from the Region, the cluster name, the namespace, and the service account. To include the Pod name, the Pod UID, or the node name in the identity, use a custom template. For more information, see [Template](#pod-id-wi-template).

After a workload has been attested, these verified facts are used to issue its identity. AWS issues an identity for the workload based on the attested facts, and the EKS Pod Identity agent delivers that identity to the workload.

A workload identity template is applied at the service account level by default. Every workload that runs under a given service account receives the same templated identity, so to get the full benefit of workload identity, give each workload its own dedicated service account. If you need an identity finer than the service account, you can use a custom template that includes the Pod name, the Pod UID, or the node name. With a dedicated service account, each workload has an identity that is truly its own, and the attribution and access control you build on top of it apply to that specific workload rather than to a group of workloads sharing a service account.

### Identification using a SPIFFE ID
<a name="pod-id-wi-identity"></a>

The identity a workload receives is a SPIFFE ID. It takes the form of a URI:

```
spiffe://<trust-domain>/<workload-path-pattern>
```

The trust domain is the root of the identity. It identifies the authority that the identity belongs to, and every identity issued under the same provider shares it. The workload path pattern distinguishes one workload from another within that trust domain. The path pattern is defined by the template and is built from the workload’s attested facts, its namespace and service account, and, depending on the template, the cluster. Because the path pattern is defined by the template, the shape of the identity is configurable, and a custom template can include finer facts, such as the Pod name.

For example, a workload in the `payments` namespace running under the `checkout-sa` service account might receive:

```
spiffe://example.prod/111122223333/us-west-2/eks/cluster-1/ns/payments/sa/checkout-sa
```

In this example, the template builds the path from the account ID, the Region, the cluster name, the namespace, and the service account, under an organization-level provider. Other templates build it differently. The same workload under an account-level provider, where the trust domain already identifies the account, might receive:

```
spiffe://default.111122223333.aws.internal/us-west-2/eks/cluster-1/ns/payments/sa/checkout-sa
```

Neither shape is fixed. The template you choose decides which facts appear in the path.

The exact shape of the path is determined by the template you choose, which is covered later in this guide. What stays constant is that the SPIFFE ID is a single, verifiable name for the workload that is recognized both within AWS and outside it.

### Delivering the identity as credentials
<a name="pod-id-wi-credentials"></a>

A workload does not present its SPIFFE ID as a bare string. It presents it through a credential that carries the identity in a verifiable form. Because IAM for agents builds on the open SPIFFE standard, these credentials are portable and not restricted to use within AWS, so an identity issued here can be consumed by any system that supports the standard.

**Note**  
A receiving system must be configured to trust the identity before it can verify a credential. For example, it needs to trust the issuer and recognize the specific workload. An identity is not accepted automatically simply because it is presented.

#### Credential forms
<a name="_credential_forms"></a>

IAM for agents delivers the identity in three credential forms, so a workload can use whichever one fits how it needs to authenticate.

##### Decorated SigV4
<a name="_decorated_sigv4"></a>

This is the default, and it is how a workload’s identity reaches AWS. SigV4 is the signing mechanism the AWS SDKs already use to call AWS. A decorated SigV4 credential is the same credential the workload uses today, with the workload’s identity context added to it. Because the identity travels on the calls the workload already makes, attribution and access control for each workload in AWS work with no change to the application and no external integration.

##### X.509-SVID
<a name="_x_509_svid"></a>

A *SPIFFE Verifiable Identity Document* (SVID) is the document a workload presents to prove its SPIFFE ID. An X.509-SVID carries the identity as an X.509 certificate, which makes it suited to mutual TLS, where two workloads present certificates to authenticate to each other and establish an encrypted connection.

##### JWT-SVID
<a name="_jwt_svid"></a>

A JWT-SVID carries the identity as a signed JSON Web Token. It suits authentication at the application layer, where a workload presents a token to a service, and is the form used to authenticate to systems outside the cluster that are configured to trust the identity.

A JWT-SVID carries these claims: `sub` (the SPIFFE ID), `aud` (the audience the workload requested), `iss` (the issuer), `iat` (the time the token was issued), `exp` (the expiration time), and `jti` (a unique token ID). Attested facts such as the cluster, namespace, and service account are not carried as separate claims.

#### How a workload obtains each credential
<a name="_how_a_workload_obtains_each_credential"></a>

The decorated SigV4 credential is delivered automatically. It is the credential the workload’s AWS SDK already uses, so no action is needed to obtain it. For an X.509-SVID or a JWT-SVID, the workload requests the credential from the EKS Pod Identity agent at runtime over a node-local socket, the SPIFFE Workload API. An application can call that socket directly with a SPIFFE library, or, more commonly, a proxy does it on the application’s behalf, for example an Envoy sidecar fetching an X.509-SVID over the Secret Discovery Service (SDS). The Pod Identity agent keeps whichever credential a workload uses current, renewing it before it expires. For how workloads use these credentials to authenticate to one another, see [Using the workload identity](pod-id-wi-using.md).

A workload can obtain a JWT-SVID in two ways, and which one to use depends on the system to which it presents the token.
+  **From the EKS Pod Identity agent** – The workload requests the JWT-SVID over the SPIFFE Workload API, typically through a SPIFFE client. The Pod Identity agent caches JWT-SVIDs for each audience and returns the cached token until it is renewed. Use this path for SPIFFE-aware destinations, such as other workloads that validate JWT-SVIDs.
+  **From AWS STS through the AWS SDK** – The workload calls the `GetWebIdentityToken` operation of AWS STS through the AWS SDK, with the token type set to `JWT_SVID`, the audience set to the system that the workload presents the token to, and a signing algorithm, `RS256` or `ES384`, that the system accepts. It receives a new JWT-SVID on every call. The SDK uses the workload’s credentials from the Pod Identity agent automatically, so there is nothing else to configure. The workload’s IAM role must allow `sts:GetWebIdentityToken`. Use this path for identity providers and SaaS applications that accept each token only once.

Each JWT-SVID includes a unique token ID in the `jti` claim. A relying party can use it to detect a replayed token, and you can use it to trace a specific token through your logs.

### Delivering the credentials with the EKS Pod Identity agent
<a name="pod-id-wi-deliverer"></a>

The component that brings this together on the cluster is the EKS Pod Identity agent. It runs on each node and is responsible for delivering a workload its identity and credentials at runtime.

When a workload needs its identity, the Pod Identity agent attests the workload, obtains the credential for it, and makes that credential available to the workload on the node. The Pod Identity agent also keeps the credentials current, renewing them before they expire, so the workload always has a valid identity without managing any long-lived secrets itself.

Because the Pod Identity agent is the same mechanism Amazon EKS already uses to deliver AWS credentials to workloads, enabling workload identity builds on something your cluster already has rather than introducing a separate identity component to run.

### Trust domains, providers, and templates
<a name="pod-id-wi-templates"></a>

Three things work together to define the identities your workloads receive. The *trust domain* is the security boundary that identities belong to. The *provider* is the authority that establishes a trust domain and signs the identities issued under it. The *template* defines the shape each identity takes within that trust domain. The sections that follow describe each one.

#### Trust domain
<a name="pod-id-wi-trust-domain"></a>

The trust domain is the security and administrative boundary that your workloads' identities belong to. It defines the scope within which those identities are trusted, within an organization or between organizations, and its name is embedded in every SPIFFE ID issued under it, as the authority component of the identity.

You define the trust domain, and you set it to a domain you own, for example `example.prod` or `payments-mesh.example.corp`. This keeps the boundary of trust under a name you control rather than one assigned to you.

#### Provider
<a name="pod-id-wi-provider"></a>

The provider is the authority for a trust domain. It establishes the trust domain and signs the identities issued under it. A provider can be scoped to suit your use case and how you want to establish your trust domain. The way identities are issued stays the same across these choices: Amazon EKS presents the workload’s attested facts, and the identity is issued under the provider you reference. What changes is the boundary of trust each provider defines, at one of two levels:
+  **Account-level** – A provider lives in a single account and issues identities for clusters in that account. How you use it is your choice. You might dedicate a provider to a single cluster when you want that cluster’s identities under their own trust domain, or use one provider across several clusters in the account when you want them to share a trust domain.
+  **Organization-level** – A provider is shared across the accounts in an organization, so workloads in many member accounts receive identities under one organization-wide trust domain. This suits cases where a central security or identity team wants to govern how identities are issued across many accounts in one place, rather than each account managing its own.

#### Template
<a name="pod-id-wi-template"></a>

The template defines how a workload’s attested facts become its SPIFFE ID, and the conditions a workload must satisfy to be issued one. Where the provider establishes and signs under the trust domain, the template sets the shape of the identity within it.

The Amazon EKS console offers a set of *default templates* that suit most workloads, producing an identity at the service-account level. The default path pattern is:

```
{aws:RequestedRegion}/eks/{ClusterName}/ns/{Namespace}/sa/{ServiceAccount}
```

Default templates are not the only option. You can create a *fully custom template* with any path pattern you choose, through the IAM console, the AWS CLI, or AWS CloudFormation. A custom template is how you render an identity finer than the service account. In a custom path pattern, you can use the cluster name, the namespace, the service account, the Pod name, the Pod UID, and the node name. The cluster ARN is available in the attestation policy only, not in the path pattern.

For example, the following path pattern gives each Pod its own identity, built from the cluster name, the namespace, and the Pod name:

```
{ClusterName}/{Namespace}/{PodName}
```

In a stored template, each key is written in full, for example `{aws:WorkloadAttestation/aws/eks/PodName}`.

Identities built from the Pod name or the Pod UID change when the Pod is replaced. A Pod receives a new UID every time it is created, and Pods in a Deployment receive new names when they are replaced, so a policy that names one of these identities exactly stops matching after a rollout. Pods in a StatefulSet keep stable names, which makes the Pod name a better fit there.

After you customize the pattern, keeping identifiers unique becomes your responsibility. The Amazon EKS console offers the default templates only. You create custom templates on the IAM side (console, CLI, or CloudFormation).

Different templates produce different identity shapes for different needs. The following examples show what each default setup renders for a workload in the `payments` namespace running under the `checkout-sa` service account.

An organization-level provider carries the account and Region in the path, so identities stay unique across every account in the organization:

```
spiffe://example.prod/111122223333/us-west-2/eks/cluster-1/ns/payments/sa/checkout-sa
```

An account-level provider is the same shape without the account in the path, because a per-account provider already implies the account:

```
spiffe://default.111122223333.aws.internal/us-west-2/eks/cluster-1/ns/payments/sa/checkout-sa
```

A mesh (Kubernetes-style) template puts the distinguishing facts into the trust domain and keeps the path to the `ns/<namespace>/sa/<service account>` convention that service meshes expect:

```
spiffe://eks-cluster-1.us-west-2.111122223333.aws.internal/ns/payments/sa/checkout-sa
```

For the mesh template, the trust domain defaults to an AWS-generated name (`eks-<cluster>.<region>.<account>.aws.internal` for a single cluster, or `<provider>.<account>.aws.internal` for a mesh spanning several clusters), but you can set it to a trust domain you choose. For example, a mesh commonly uses a domain such as `cluster.local`, which renders the identity as `spiffe://cluster.local/ns/payments/sa/checkout-sa`. The namespace-and-service-account path stays the same, and only the trust domain changes.

If your workloads run in a service mesh, see the service mesh guidance under [Using the workload identity](pod-id-wi-using.md) for how to set up and use this.

To enable workload identity on a cluster, see [Enabling workload identity on an Amazon EKS cluster](pod-id-wi-enabling.md). After workload identity is enabled, to use it from your workloads, see [Using the workload identity](pod-id-wi-using.md).

## Workload identity relationship with EKS Pod Identity and IRSA
<a name="pod-id-wi-relationship"></a>

If you already use EKS Pod Identity or IAM roles for service accounts (IRSA), workload identity does not replace them, it adds to them.

This relationship has two aspects:
+  **Who versus what** – EKS Pod Identity and IRSA give a workload an IAM *role*, which is the *what*: the permissions the workload has in AWS. Workload identity gives the workload its own verifiable SPIFFE *identity*, which is the *who*: a name that proves which workload is acting, inside AWS and beyond it. The two are complementary. The role decides what a workload can do, and the workload identity establishes who the workload is.
+  **Additive and coexisting** – Workload identity builds on EKS Pod Identity rather than alongside a separate system. It uses the same EKS Pod Identity agent and the same Pod Identity association, with workload identity enabled on top. Enabling it is additive: an association keeps providing AWS credentials exactly as before. Pods that use only Pod Identity and Pods that also have workload identity enabled can run side by side in the same cluster.

For more information about EKS Pod Identity, see [Learn how EKS Pod Identity grants pods access to AWS services](pod-identities.md). For a comparison of EKS Pod Identity and IRSA, see [Comparing EKS Pod Identity and IRSA](service-accounts.md#service-accounts-iam-compare).

## Considerations and limitations
<a name="pod-id-wi-considerations"></a>

Keep the following in mind when you plan how to use workload identity:
+  **Attestation binds an identity at issuance, not to the running workload** – Amazon EKS attests a workload’s facts when its identity is issued, which stops a workload from obtaining an identity other than its own. It does not make the credential something only that workload can ever hold. The identity is delivered as a bearer credential whose issuance depends on the workload’s EKS Pod Identity service account token, so any principal that can obtain that token can obtain the workload’s identity without being the workload. A token can be minted through Kubernetes RBAC (`create` on the `serviceaccounts/token` subresource) or read from a node through host filesystem access, and a `hostNetwork` Pod can reach the node’s credentials to the same effect. Within an account, a principal that can create or change Pod Identity associations, pass templates, or call the issuance APIs can likewise obtain identities. On Amazon EKS the strength of the binding therefore depends on your controls over these paths: service account token RBAC, node and `hostNetwork` access, the IMDS hop limit (see [Prerequisites](pod-id-wi-enabling.md#pod-id-wi-prereqs)), and the IAM and Kubernetes permissions you grant. Treat the SPIFFE ID as proof of a workload’s provenance at the point of issuance, and scope these permissions accordingly.
+  ** AWS Region availability** – IAM for agents isn’t available in the Middle East (Bahrain) (`me-south-1`) Region, Middle East (UAE) (`me-central-1`) Region, China Regions, or AWS GovCloud (US) Regions.
+  **Workload identity requires a minimum version of the Pod Identity agent** – Workload identity is delivered through the EKS Pod Identity agent, and it requires version v1.5.0-eksbuild.3 or later of the EKS Pod Identity agent add-on. Run the latest version. A cluster running an earlier version of the Pod Identity agent cannot deliver workload identities until the Pod Identity agent is upgraded. For the full setup requirements, see [Prerequisites](pod-id-wi-enabling.md#pod-id-wi-prereqs).
+  **Identity is scoped by the facts that Amazon EKS attests, not by container image** – A workload’s identity is rendered from the facts Amazon EKS attests about it, which are the cluster name, cluster ARN, namespace, service account, Pod name, Pod UID, and node name. The container image a Pod runs is not among these facts, so you cannot scope an identity or an attestation condition to a specific container image.
+  **Identities are scoped to the account of the Pod Identity association** – A workload receives an identity and credentials within the account its Pod Identity association belongs to. Assuming an IAM role in a different account through the workload identity path is not currently supported, so cross-account patterns that depend on it are not available.
+  **Identities are usable within AWS and with systems that federate to AWS, not across other cloud providers** – A workload’s identity is issued under an AWS trust domain. It can be used within AWS and presented to external systems that are configured to trust your provider, as described earlier in this guide. Federating the identity directly into another cloud provider’s identity system is not currently supported.
+  **Workload identity applies to a Pod when the Pod is created** – Enabling workload identity on a Pod Identity association, or changing its configuration, affects Pods created after the change. Existing Pods continue to run as they are until they are recreated.
+  **Istio ambient mode is not currently supported** – Workload identity integrates with Istio in sidecar mode, where each workload runs an Envoy sidecar that obtains its identity from the EKS Pod Identity agent over SDS. Istio ambient mode, where the per-node ztunnel proxy handles workload traffic, is not currently supported. To use workload identity with Istio, run the mesh in sidecar mode.
+  **JWT-SVIDs from the Pod Identity agent are cached, so use the AWS SDK for systems that accept a token only once** – The EKS Pod Identity agent caches JWT-SVIDs for each audience and returns the same token to repeated requests until it is renewed. A cached token can have been issued up to an hour before you receive it, so a relying party that requires a recently issued token, for example by checking `iat` against a short time window, can reject it. Some identity providers and SaaS applications, such as Okta, treat a token with a `jti` claim as single use and reject it if it is presented again. For these systems, get the JWT-SVID through the AWS SDK, which requests a new token from AWS STS on every call. Continue to use the Pod Identity agent for SPIFFE-aware destinations. Caching cannot be turned off, including on EKS Auto Mode.
+  **JWT-SVIDs from the Pod Identity agent are valid for 1 hour** – A JWT-SVID from the EKS Pod Identity agent has a fixed lifetime of 1 hour. Relying parties must accept tokens for that duration, and workloads must request a new token rather than reuse one past its expiry. An X.509-SVID has a default lifetime of 12 hours.
+  **Workload identity is available on EKS Auto Mode nodes, but stays inactive until you enable it** – The EKS Pod Identity agent in EKS Auto Mode supports workload identity starting with the Auto Mode AMI released on November 18, 2026. Workload identity stays inactive until you create a provider and a template and enable workload identity on a Pod Identity association. Until then, the Pod Identity agent behaves as it does without workload identity.
+  **Workload identity is not currently supported with Nitro Sandbox** – For more information about sandboxes, see [Sandboxing on Amazon EKS with isolated and confidential pods](sandboxing.md).
+  **Workload identity can’t be enabled through the add-ons API** – The `podIdentityAssociations` setting on an add-on doesn’t support workload identity. To use workload identity with an add-on’s service account, enable it on the Pod Identity association directly, using the Pod Identity association APIs through the AWS CLI or an AWS SDK.
+  **The node role needs `sts:GetTrustBundles` ** – Workload identity requires the IAM role for your nodes to allow `sts:GetTrustBundles`, in addition to the permissions in `AmazonEKSWorkerNodePolicy`. Add the permission to the role before you enable workload identity.
+  **Restarting the Pod Identity agent can cause X.509-SVIDs to be issued again** – When the Pod Identity agent restarts, for example during a rolling version upgrade, the X.509-SVIDs for running workloads can be issued again. AWS Private CA charges apply to the certificates it issues. For more information, see [AWS Private CA pricing](https://aws.amazon.com/private-ca/pricing/).

## Frequently asked questions
<a name="pod-id-wi-faq"></a>

The following answers address common questions about workload identity in Amazon EKS.

 **What is a workload identity?**   
A workload identity is a verifiable identity issued to a specific Kubernetes workload in Amazon EKS that attests who that workload is. It takes the form of a SPIFFE ID and is carried in a credential the workload presents when it communicates. An IAM role grants a workload permissions to act on AWS, and can be used by any workload that assumes it. A workload identity is different in purpose. It establishes who a workload is, it is tied to a single workload, and it is recognized both within AWS and outside it. The two work together: a workload proves its identity, and a policy decides what that identity is allowed to do.

 **How much does IAM for agents cost in Amazon EKS?**   
There is no additional charge to use IAM for agents with Amazon EKS during the preview. Standard Amazon EKS charges for your cluster still apply. If you issue X.509-SVIDs, you attach an AWS Private CA to your provider, and AWS Private CA charges for the certificate authority and the certificates it issues apply to your account. For more information, see [AWS Private CA pricing](https://aws.amazon.com/private-ca/pricing/).

 **How does workload identity differ from EKS Pod Identity and IRSA?**   
EKS Pod Identity and IRSA give a workload an IAM role, which is the *what*: the permissions it has in AWS. You can already attribute actions to a workload within AWS with Pod Identity today. What workload identity adds is a single, portable *who*: the workload’s own verifiable SPIFFE identity, which works the same way inside and outside AWS. An IAM role is scoped to within AWS, whereas a SPIFFE identity is an open standard the workload also carries beyond AWS. So instead of one identity model inside AWS and separate arrangements outside it, the workload has one identity that unifies both. They are complementary and used together. The role decides what the workload can do, and the workload identity establishes who it is.

 **Can workload identity and IAM roles coexist in one cluster?**   
Yes. Workload identity is additive to EKS Pod Identity. It uses the same Pod Identity agent and the same Pod Identity association, with workload identity enabled on top. Pods that use only Pod Identity and Pods that also have workload identity enabled can run side by side in the same cluster, and an association with workload identity enabled keeps providing AWS credentials exactly as before.

 **Do I need the Pod Identity agent, and does this change it?**   
On Amazon EKS, workload identity is delivered to your workloads through the EKS Pod Identity agent, so the Pod Identity agent must be installed on your cluster. The Pod Identity agent is how a Kubernetes workload in Amazon EKS receives its identity. It is the Amazon EKS delivery mechanism rather than a requirement of IAM for agents everywhere it is used. It builds on the same Pod Identity setup you use for AWS credentials today. Enabling workload identity on a Pod Identity association is additive. The association continues to provide AWS credentials exactly as before, and workload identity is added on top. A Pod Identity association that does not have workload identity enabled behaves as a standard Pod Identity association.

 **Do my applications need to change to use workload identity in AWS?**   
No. Within AWS, the workload’s identity is carried on the calls it already makes. The decorated SigV4 credential is the same credential the AWS SDK uses today, with the workload’s identity context added to it, so there is no change to your application code and no additional integration. You write an IAM policy that references the workload’s identity as a condition, and access is granted only when the request carries that identity.

 **Can I use workload identity for workload-to-workload authentication?**   
Yes. Workload identity gives each workload a verifiable identity that it can present to another workload so that each side can verify the other before they communicate. How you establish that mutual authentication is your choice. A workload can use its identity as an X.509-SVID for mutual TLS, or as a JWT-SVID for token-based authentication, depending on what fits your environment. What workload identity provides is the identity itself, a verifiable, short-lived credential delivered to each workload.

 **Can I integrate Istio or Envoy with this?**   
Yes. If you run Istio in sidecar mode, or run Envoy sidecars yourself, the proxy fetches its certificate from the EKS Pod Identity agent over the Secret Discovery Service (SDS) and uses it for mutual TLS. The workloads in your mesh then authenticate with the same AWS-issued identity they use elsewhere. For how to configure this, see [Using IAM for agents with Istio in Amazon EKS](pod-id-wi-istio.md) and [Using IAM for agents with self-managed Envoy sidecars in Amazon EKS](pod-id-wi-envoy.md).

 **Does workload identity work across accounts or across clouds?**   
A workload receives an identity and credentials within the account its Pod Identity association belongs to. The identity can be used within AWS and presented to external systems that are configured to trust your provider, including systems outside AWS that federate to it. Assuming an IAM role in a different account through the workload identity path, and federating the identity directly into another cloud provider’s identity system, are not currently supported.

 **Is SPIFFE the only supported identity standard?**   
Yes. Workload identity issues identities using SPIFFE, an open, vendor-neutral standard for workload identity. Because SPIFFE is an open standard, an identity issued here can be consumed by any system that supports it, within AWS and beyond.