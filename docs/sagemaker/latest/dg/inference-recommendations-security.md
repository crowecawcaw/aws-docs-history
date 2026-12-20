

# Security in Amazon SageMaker AI inference optimization

Cloud security at AWS is the highest priority. As an AWS customer, you benefit from a data center and network architecture that is built to meet the requirements of the most security-sensitive organizations.

Security is a shared responsibility between AWS and you. The [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) describes this as security *of* the cloud and security *in* the cloud:
+ **Security of the cloud** – AWS is responsible for protecting the infrastructure that runs AWS services in the AWS Cloud. AWS also provides you with services that you can use securely. Third-party auditors regularly test and verify the effectiveness of our security as part of the [AWS compliance programs](https://aws.amazon.com/compliance/programs/). To learn about the compliance programs that apply to Amazon SageMaker AI, see [AWS Services in Scope by Compliance Program](https://aws.amazon.com/compliance/services-in-scope/).
+ **Security in the cloud** – Your responsibility is determined by the AWS service that you use. You are also responsible for other factors including the sensitivity of your data, your company's requirements, and applicable laws and regulations.

This documentation helps you understand how to apply the shared responsibility model when using SageMaker AI inference optimization features, including AI benchmarking jobs, AI recommendation jobs, and AI workload configurations.

## Data protection
<a name="inference-optimization-data-protection"></a>

The AWS [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) applies to data protection in Amazon SageMaker AI inference optimization. As described in this model, AWS is responsible for protecting the global infrastructure that runs all of the AWS Cloud. You are responsible for maintaining control over your content that is hosted on this infrastructure.

For data protection purposes, we recommend that you protect AWS account credentials and set up individual users with AWS IAM Identity Center or AWS Identity and Access Management (IAM). That way, each user is given only the permissions necessary to fulfill their job duties. We also recommend that you secure your data in the following ways:
+ Use multi-factor authentication (MFA) with each account.
+ Use SSL/TLS to communicate with AWS resources. We require TLS 1.2 and recommend TLS 1.3.
+ Set up API and user activity logging with AWS CloudTrail.
+ Use AWS encryption solutions, along with all default security controls within AWS services.
+ Use advanced managed security services such as Amazon Macie, which assists in discovering and securing sensitive data that is stored in Amazon S3.

We strongly recommend that you never put confidential or sensitive information, such as your customers' email addresses, into tags or free-form text fields such as a **Name** field.

### What data SageMaker AI inference optimization stores
<a name="inference-optimization-data-stored"></a>

SageMaker AI inference optimization stores the following types of data:
+ **Job metadata** – When you create AI benchmark jobs or AI recommendation jobs, the service stores job configuration metadata such as job names, status, creation timestamps, and resource configuration parameters.
+ **Workload configurations** – When you create AI workload configurations, the service stores the configuration parameters you provide, including benchmark parameters, dataset configuration, and tags.
+ **Benchmark results and recommendations** – Job outputs such as performance metrics, cost estimates, and deployment recommendations are stored as job metadata within the service.

SageMaker AI inference optimization does not store your model weights, training data, or inference results. Your model artifacts and benchmark output files remain in your Amazon S3 buckets within your AWS account.

When you create an AI recommendation job, SageMaker AI forwards your credentials to the service with the request. The service stores these forwarded credentials with the job. It does so for every AI recommendation job, whether the job runs on SageMaker AI endpoints or on a HyperPod cluster. The credentials are encrypted with AWS KMS. The service removes them when the job completes, fails or stops. For what a job on a cluster does with them, see [Caller permissions and forwarded credentials](#inference-optimization-hyperpod-caller).

### Encryption at rest
<a name="inference-optimization-encryption-rest"></a>

SageMaker AI inference optimization encrypts all stored data at rest by default. Job metadata and workload configurations are stored in Amazon DynamoDB, with encryption at rest. You do not need to take any action to enable encryption at rest.

### Encryption in transit
<a name="inference-optimization-encryption-transit"></a>

SageMaker AI inference optimization uses TLS to encrypt data in transit. Jobs on HyperPod clusters have one exception, described at the end of this section. API requests to the service are made over HTTPS using TLS 1.2 or later.

All communication between SageMaker AI inference optimization and other AWS services (such as Amazon DynamoDB, AWS Lambda, Amazon S3, and AWS Secrets Manager) uses TLS-encrypted connections.

The exception is the load generator of a job on a HyperPod cluster. It sends plain HTTP to the candidate pods inside your VPC. That traffic isn't encrypted. See [Load generator network](#inference-optimization-hyperpod-network).

### Internetwork traffic privacy
<a name="inference-optimization-traffic-privacy"></a>

SageMaker AI inference optimization API endpoints are accessible over the public internet using HTTPS. You can use VPC endpoints for SageMaker AI API to keep traffic between your VPC and the SageMaker AI API within the AWS network, without traversing the public internet.

When you provide a VPC configuration for your AI benchmark jobs, the service creates resources within your specified VPC subnets and security groups.

The service refuses a VPC configuration on a job on a HyperPod cluster. It places that job's load generator in your cluster's VPC under the security group that the onboarding stack creates.

## Identity and Access Management
<a name="inference-optimization-iam"></a>

Amazon SageMaker AI inference optimization uses AWS Identity and Access Management (IAM) to control access to its resources and operations.

### How SageMaker AI inference optimization works with IAM
<a name="inference-optimization-iam-how"></a>

SageMaker AI inference optimization is accessed through the SageMaker AI API. All API calls are authenticated and authorized using IAM.

The inference optimization APIs use the following IAM action namespace:
+ `sagemaker:CreateAIWorkloadConfig`
+ `sagemaker:DescribeAIWorkloadConfig`
+ `sagemaker:ListAIWorkloadConfigs`
+ `sagemaker:DeleteAIWorkloadConfig`
+ `sagemaker:CreateAIBenchmarkJob`
+ `sagemaker:DescribeAIBenchmarkJob`
+ `sagemaker:ListAIBenchmarkJobs`
+ `sagemaker:StopAIBenchmarkJob`
+ `sagemaker:DeleteAIBenchmarkJob`
+ `sagemaker:CreateAIRecommendationJob`
+ `sagemaker:DescribeAIRecommendationJob`
+ `sagemaker:ListAIRecommendationJobs`
+ `sagemaker:StopAIRecommendationJob`
+ `sagemaker:DeleteAIRecommendationJob`

### Execution roles
<a name="inference-optimization-execution-roles"></a>

When you create an AI benchmark job or AI recommendation job, you provide an IAM execution role (`RoleArn`). For a job on SageMaker AI endpoints, the service assumes this role to perform operations in your AWS account, such as:
+ Creating and managing SageMaker AI training jobs, endpoints, and optimization jobs
+ Reading model artifacts from Amazon S3
+ Writing benchmark results to Amazon S3
+ Accessing secrets from AWS Secrets Manager

For a job on SageMaker AI endpoints, the execution role must have a trust policy that allows the SageMaker AI service to assume it. For more information about creating SageMaker AI execution roles, see [SageMaker AI Roles](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-roles.html). A job on a HyperPod cluster uses a role that its onboarding stack creates. That role also trusts principals that belong to SageMaker AI inference optimization. See [Execution role and trust policy](#inference-optimization-hyperpod-trust). Its grants differ from the list above. See [What the execution role can do](#inference-optimization-hyperpod-role-permissions).

### Resource isolation
<a name="inference-optimization-resource-isolation"></a>

SageMaker AI inference optimization enforces account-level isolation. Each job and workload configuration is scoped to the AWS account that created it. You cannot access or modify resources belonging to another AWS account.

For a job on SageMaker AI endpoints, the service creates all SageMaker AI resources (training jobs, endpoints, optimization jobs) in your AWS account using your execution role. Your account's IAM policies and service quotas apply to them. A job on a HyperPod cluster adds its benchmark node with your forwarded credentials instead. See [Caller permissions and forwarded credentials](#inference-optimization-hyperpod-caller).

## Security for jobs on HyperPod clusters
<a name="inference-optimization-hyperpod"></a>

An AI recommendation job can benchmark on a HyperPod cluster that uses Amazon EKS for orchestration. Such a job runs its candidates on your cluster. Its load generator runs as a SageMaker AI training job attached to the cluster's VPC. Both run in your account. In this section, *the service* means SageMaker AI inference optimization. The security model differs from a job on SageMaker AI endpoints in six ways. The execution role trusts more principals. The principal that creates the job needs permissions on the cluster. The service gets Kubernetes access to the cluster. It reaches the cluster's Kubernetes API over the cluster's public endpoint. The load generator joins your VPC. A CloudFormation stack in your account sets all of this up. The following sections describe each difference and the controls that stay with you.

This section describes version 2 of the onboarding stack's template. The stack shows its version in the `TemplateVersion` output. Each grant and object that the section lists is for a stack with the `NodeBorrow` and `TrainingPlans` parameters set to `false`, their default. No job can use either option yet. Leave both set to `false`. Where either option adds a grant, the section says so. The section also says which grants the `MlflowResourceArns` and `MlflowArtifactS3Uri` parameters add. Both are empty by default.

### Cluster endpoint access
<a name="inference-optimization-hyperpod-endpoint"></a>

The service and the stack's functions connect to your cluster's Kubernetes API from outside your VPC. They use the cluster's public endpoint. The stack and the service refuse a cluster whose endpoint allows private access only. If you restrict the public endpoint to a list of CIDR blocks, that list must include the addresses that the service and the stack's functions connect from. The service doesn't publish those addresses. With a list that leaves them out, the stack or the job fails on a connection timeout. A public endpoint doesn't skip any check. IAM still authenticates each request. The RBAC described in [Kubernetes access](#inference-optimization-hyperpod-kubernetes) still limits what it may do.

### Execution role and trust policy
<a name="inference-optimization-hyperpod-trust"></a>

You create the execution role by launching the onboarding stack. Each stack covers one cluster and one namespace on it. A cluster can have several stacks, each with a namespace of its own. The stack refuses a namespace that another stack already uses. The stack names the role `AIRecExecution-{{stack-id}}`. Use its `ExecutionRoleArn` output as the job's `RoleArn`. Don't write this role by hand from the general guidance in [Execution roles](#inference-optimization-execution-roles). That guidance is for jobs on SageMaker AI endpoints.

The role's trust policy contains the following three statements:
+ `SageMakerRunsTheBenchmarkJob` lets the SageMaker AI service principal, `sagemaker.amazonaws.com`, assume the role. SageMaker AI assumes it to run the load generator as a training job. It also assumes it to run the optimization jobs that the role starts. The `aws:SourceAccount` condition holds it to your account. The statement has no `aws:SourceArn` condition. So any principal in your account that can pass the role to SageMaker AI can have SageMaker AI run code as the role, for example in a training job. See [Controls that stay with you](#inference-optimization-hyperpod-controls).
+ A statement for cluster access lets one IAM role that belongs to the service assume your role to reach your cluster. You can tell it from the other two statements by its condition. It uses `ArnEquals` on `aws:PrincipalArn` with that one role's ARN. The principal is the root of the service's account. The condition admits no other principal in the account.
+ `BenchmarkingServiceAssumesTheRole` lets the service's benchmarking component assume the role to start and stop the load generator. Its `aws:PrincipalArn` condition admits only roles under one IAM path in the service's account. The service's benchmarking roles use that path. The condition in your trust policy shows it.

The two statements for the service's own principals carry two more conditions. The `sts:ExternalId` condition must equal your account ID. The service presents the ID of the account that created the job. A caller can't choose that value. A job created in another account therefore can't use your role. The ID is not a secret. It protects you because the service sets it from the authenticated request. Don't remove this condition. The `sts:RoleSessionName` condition admits only the session names that each principal uses. The service's sessions start with `recjob-`. The benchmarking component's sessions start with `AIBenchmarkJob-`. Some of the role's grants use the same names in `aws:userid` conditions. The rest reach every session on the role. The next section says which grants are which. The role's optimization policy also holds grants for two sessions of SageMaker AI's optimization service, `SageMakerNeoSession` and `CreateCompilationSession`. SageMaker AI assumes the role through `SageMakerRunsTheBenchmarkJob`, which has no session-name condition. The trust policy therefore doesn't pin those two names. The service also refuses a job whose `RoleArn` is in another account than the job.

IAM Access Analyzer reports the execution role as reachable from an external account. That finding comes from the two statements for the service's own principals. It is expected for this role. Before you archive it, check that the trust policy still holds the three statements and the conditions that this section describes.

### What the execution role can do
<a name="inference-optimization-hyperpod-role-permissions"></a>

The stack attaches three managed policies to the role. Their names end in `-ClusterJob`, `-Reads` and `-Optimization`. It also adds three inline policies. The following list gives each group of grants with its resource scope. The stack's template holds the exact documents. Several grants cover every resource of a type in your account. The list says so where they do.

Each item also says which sessions on the role the grant reaches. Some grants carry an `aws:userid` condition on a session name. Each of those reaches only the sessions that it names. A grant marked *every session* has no such condition. It reaches every session on the role. That includes a training job that any principal who can pass the role to SageMaker AI starts with it.
+ **Clusters.** Describe any HyperPod cluster or Amazon EKS cluster in your account. Describe and list the nodes of any HyperPod cluster. These reads aren't limited to the onboarded cluster. With the `TrainingPlans` option, the role can also describe any training plan in your account. Every session.
+ **Node release.** Delete nodes of the onboarded cluster. Cleanup session only.
+ **Access entries.** Describe any Amazon EKS access entry in your account in the Region. List the access policies associated with any entry. Delete the execution role's own entry. Tag and untag it. Disassociate an access policy from it. These three grants apply only to an entry that carries the service's tag. The grants match both the tag's key and its value. The service adds that tag when it creates the entry. The grants don't check who added it. To see the tag, call `eks:ListTagsForResource` on the entry. Every session.
+ **Amazon S3 reads.** Read objects under every prefix that you give the stack. Read objects in the SageMaker AI JumpStart caches. List every key in the dataset bucket. Every session.
+ **Model bucket checks.** List every key name in each bucket that holds one of your `ModelS3Uris` prefixes, with no prefix limit. Before a kernel tuning optimization job starts, SageMaker AI checks the model's bucket this way. The optimization jobs' `SageMakerNeoSession` session only. Read the Region of each of those buckets. Every session.
+ **Adapter model packages.** Describe any SageMaker AI model package in your account, in any Region. The service uses this grant for adapters that a job names in `AdapterSource.ModelPackageArns`. See [Get recommendations for models with LoRA adapters](generative-ai-inference-recommendations-adapters.md). The service's sessions only.
+ **MLflow tracking.** Only with the `MlflowResourceArns` parameter. Call the MLflow API of the MLflow Apps that the parameter names. Describe those Apps. Make any `sagemaker-mlflow` call on any resource, except on an MLflow tracking server. A statement in the policy denies those calls on every tracking server. With the `MlflowArtifactS3Uri` parameter, the role can also put objects under that prefix and abort multipart uploads there. The bucket must be owned by your account. The stack refuses an artifact prefix that overlaps the output prefix, a model prefix or the dataset prefix. One of the service's sessions creates the job's runs in the App. The load generator logs its own runs there and uploads their artifacts. Every session. See [Track inference recommendation and benchmark results with MLflow](generative-ai-inference-recommendations-mlflow.md).
+ **Amazon S3 writes.** The role has five write grants under the output prefix.
  + Write benchmark output. The grant covers every key under the output prefix that has a path segment named `benchmark`. Every session.
  + Write optimization output. Every session.
  + Write deployment files. One of the service's sessions only.
  + Write the files that the candidate pods load. The service writes them under a fixed prefix of its own inside the output prefix. The resources of these statements in the execution role's policy show the prefix. The role denies writes and deletes there to every other session. The service's sessions only.
  + Delete intermediate speculative decoding files. One of the service's sessions only.

  The benchmark output grant also reaches a job's deployment files in two cases. One is a job named `benchmark`. The other is an `S3OutputLocation` with a path segment named `benchmark`. In either case, every session on the role can overwrite that job's deployment files.
+ **Keys.** Decrypt and generate data keys with any AWS KMS key whose key policy admits the role. The role can use a key only through Amazon S3. Every session.
+ **Training jobs.** Create any training job in your account in the Region. Describe or stop any training job there. The benchmarking component's sessions use this grant to run the load generator. The optimization jobs' own sessions use it too. Those sessions only. One of the service's sessions can also stop training jobs whose names start with `ai-rec-` in any Region.
+ **Models.** Create or delete any SageMaker AI model in your account in the Region. Describe any such model. The service uses this grant for the target model of speculative decoding. The service's sessions only. The optimization jobs' sessions can also create and describe models.
+ **Optimization jobs.** Create optimization jobs in your account in the Region. Describe or stop them. The service's sessions only.
+ **Passing the role.** Pass the execution role itself to SageMaker AI for the load generator's training job and for optimization jobs. The benchmarking component's sessions, the service's sessions and the optimization jobs' sessions only. A deny on passing this role must exempt the role itself. See [Controls that stay with you](#inference-optimization-hyperpod-controls).
+ **Network.** Create network interfaces in any subnet of the cluster's VPC, under any security group in that VPC. Delete network interfaces in that VPC. Create permissions on them. Delete any network interface permission in your account. Describe network interfaces and subnets in your account. Describe security groups, VPCs and DHCP options there. With the `TrainingPlans` option, the role can also describe route tables in your account. Every session.
+ **Images.** Get an Amazon ECR authorization token. Pull images from any Amazon ECR repository in the Region, in any account. Every session.
+ **Lineage and registration.** Create and describe lineage artifacts and actions. List artifacts. Register the recommendation as a model package. The service's sessions only.
+ **Checks.** Simulate the execution role's policies. Simulate the pods' role's policies. Simulate the policies of any role in your account whose name ends in one fixed suffix. The service uses that suffix for a role that reads model weights. The grant's resource in the execution role's policy shows the suffix. Read service quotas and Amazon CloudWatch metric statistics. List and describe Amazon EKS add-ons. The service's sessions only.
+ **Self and tag reads.** Read the execution role itself to learn its onboarding version. List tags on any Amazon EKS resource. Every session.

The role grants neither `UpdateCluster` nor `BatchAddClusterNodes`. It doesn't grant `eks:CreateAccessEntry` either. It grants `BatchDeleteClusterNodes` only to the cleanup session. The service makes all four calls with the caller's credentials. The cleanup session also releases nodes in some cases. The next section describes the four calls and those cases. The service opens its other sessions that reach your cluster with a session policy. That session policy denies all four calls. The deny is in the session policy, not in the role's policies.

The benchmark pods don't run as the execution role. They run as a second role that the stack creates, named for the execution role with the suffix `-Pods`. Only one Kubernetes service account can assume it. The stack creates that service account in your namespace. Every candidate pod runs as it. The trust policy of the pods' role names that service account in your namespace. The pods get the role through the cluster's IAM OIDC identity provider. If your account has no provider for the cluster's issuer, the stack creates one.

Each bucket that you give the stack must be owned by your account. The role can list every key in the dataset bucket. Use a bucket that holds only datasets. The optimization jobs' `SageMakerNeoSession` session can also list every key name in each model bucket. That includes the keys of other data that shares the bucket. That session reads objects only where the Amazon S3 read grants allow.

### Caller permissions and forwarded credentials
<a name="inference-optimization-hyperpod-caller"></a>

When you call `CreateAIRecommendationJob`, SageMaker AI forwards your credentials to the service with the request. These forwarded credentials are also called a *forward access session* (FAS). The service makes four calls with them:
+ `UpdateCluster`, to create the benchmark instance group
+ `BatchAddClusterNodes`, to add the benchmark node
+ `BatchDeleteClusterNodes`, to release it
+ `eks:CreateAccessEntry`, to give the execution role access to the cluster

IAM evaluates each of these calls against your permissions. A principal that can create a job but can't change the cluster therefore can't have the service change it either. The service stores the forwarded credentials encrypted with the job, as it does for every AI recommendation job. It stops using them 11 hours after you create the job. The execution role's cleanup session releases the node when the job can't use them, for example after the 11 hours. The service's cleanup of leftover nodes signs with that session first. It then tries the stored forwarded credentials while they are usable.

The stack creates a caller policy. Attach it to each principal that creates jobs on the cluster. The `CallerRoleNames` parameter attaches it for you. If you sign in through IAM Identity Center, add the policy named by the `CallerPolicyName` output to your permission set. The policy allows the following:
+ The AI recommendation job and AI workload configuration actions on every job and workload configuration of your account. A principal with one stack's caller policy can describe, stop or delete any job in the account, including jobs on other clusters.
+ `iam:PassRole` on the execution role, to SageMaker AI only.
+ `UpdateCluster`, `BatchAddClusterNodes` and `BatchDeleteClusterNodes` on the one cluster, through an AWS service only.
+ `eks:DescribeCluster` on the cluster's Amazon EKS cluster.
+ `iam:PassRole` on the instance groups' roles, to SageMaker AI only, through an AWS service only.
+ `eks:CreateAccessEntry` for the execution role only, through an AWS service only. The entry must be of type `STANDARD`. It must not carry a Kubernetes group other than the service's group. That group has the same fixed name on every cluster. The entry must not set a username.
+ `eks:TagResource` on the execution role's access entry, through an AWS service only.
+ With the `TrainingPlans` option, `UpdateCluster` on every training plan of your account in the Region, through an AWS service only. A caller can then have the service put any of those plans' capacity on the cluster.

The grants marked *through an AWS service only* carry the condition `aws:ViaAWSService` set to `true`. That condition refuses your own direct calls to these APIs. It doesn't refuse an AWS service that calls onward with your credentials. One example is CloudFormation used without a service role. The template's own parameter text also names Step Functions and, possibly, AWS Cloud Control API. With such a service, a listed caller can make any `UpdateCluster`, `BatchAddClusterNodes` or `BatchDeleteClusterNodes` call on the cluster. With the `TrainingPlans` option, that also covers the `UpdateCluster` grant on training plans. None of this is limited to the calls that a job makes. To close the CloudFormation path, require a service role for these callers. For example, deny them `cloudformation:CreateStack`, `cloudformation:UpdateStack` and `cloudformation:CreateChangeSet` when the request has no `cloudformation:RoleArn` value. Give the service role none of the cluster actions. That deny closes the CloudFormation path only. It doesn't reach the other services. Grant the caller policy only to principals that you would trust to make these cluster calls directly.

### Node scaling
<a name="inference-optimization-hyperpod-capacity"></a>

A job adds nodes only to its benchmark instance group. It adds one node and releases it when the job ends. A job that borrows an idle node through the `NodeBorrow` option adds no node. It taints and labels one of your nodes instead, as [Kubernetes access](#inference-optimization-hyperpod-kubernetes) describes. HyperPod authorizes `UpdateCluster`, `BatchAddClusterNodes` and `BatchDeleteClusterNodes` on the cluster, not on an instance group. IAM therefore can't hold these grants below the cluster. A principal with the caller policy can change any instance group of the cluster through these calls. The execution role's cleanup session can delete any node of the cluster. Before each call, the service checks the target node and instance group against the job's benchmark group. It stops the job if a check fails. That check is the service's own. IAM doesn't enforce it. Grant the caller policy only to principals that you trust to change the cluster's capacity.

The `TrainingPlans` option is for jobs that take their benchmark node from a training plan. No job can request it yet. Once a job can, it creates its benchmark instance group on the plan. It sets the group's instance count through `UpdateCluster` instead of adding a node with `BatchAddClusterNodes`. Don't set the option back to `false` while such a job runs. The job then can't set its group back to zero instances.

`UpdateCluster` passes the role of the instance group that it creates. The caller policy names the roles that the stack read from the cluster when you created the stack. After you add an instance group with a new role, update the stack with a new `ClusterRevision` value.

### Kubernetes access
<a name="inference-optimization-hyperpod-kubernetes"></a>

The service reaches the Kubernetes API as the execution role. It signs a token for your one cluster from the role's session. The cluster sees your role as the caller. The service uses no identity of its own inside the cluster.

The execution role's access entry carries one Kubernetes group. That is the service's group. The entry has no Amazon EKS access policy. To see the group's name, call `eks:DescribeAccessEntry` on the entry. The name is in `kubernetesGroups`. The service creates the entry. It adds its tag key to the entry. It refuses an entry for the role that it didn't create. It also refuses an entry that carries another group or an associated access policy. It refuses a username other than the one that Amazon EKS derives for the role. The cluster's RBAC decides what the group may do. The stack binds the group to two objects. The `NodeBorrow` option adds a third.
+ A Role in your namespace. It allows create, patch, get and delete on Deployments. It allows create, patch and delete on Services. It allows list on EndpointSlices and Events. It allows get on Kueue LocalQueues.
+ A ClusterRole. It allows get and list on nodes. It allows list on pods in every namespace. It allows get on PriorityClasses and Kueue WorkloadPriorityClasses.
+ With the `NodeBorrow` option, a second ClusterRole. It allows get and patch on every node of the cluster.

None of these objects grants a read of Secrets through the API. None grants `exec`, `attach`, port forwarding, impersonation or RBAC changes. Without the `NodeBorrow` option, none grants a write outside your namespace. These limits apply to API calls only. A principal that can create a Deployment in your namespace can run any pod spec there. Such a pod can mount any Secret in the namespace. It can run as any service account in the namespace. Without Pod Security admission, it can also run as a privileged pod or mount a host path, which gives it the node.

The Role's Services grant doesn't limit a Service's type or spec. A principal that can create a Service in your namespace can make it of type `LoadBalancer` or `NodePort`. Either type exposes the namespace's pods outside the cluster. It can also set `spec.externalIPs`. The cluster then sends traffic for those addresses to the Service's pods, from any namespace. The service itself creates only `ClusterIP` Services without external IPs. To refuse the rest, add an admission policy in the namespace, such as a ValidatingAdmissionPolicy. For external IPs, see [Restrict external IP addresses that can be assigned to services](https://docs.aws.amazon.com/eks/latest/userguide/restrict-service-external-ip.html) in the Amazon EKS User Guide.

The `NodeBorrow` option is for jobs that benchmark on an idle node of your own instance groups. No job can request it yet. Once a job can, it adds a taint and a label to the node while it runs. It removes them afterwards. The stack applies the node grant only together with a ValidatingAdmissionPolicy that bounds it. The policy lets the service's group change only the service's own benchmark taint and run label. It lets the group change them only on a node of your instance groups, never on a benchmark group's node. It refuses every other change to a node, including other labels, taints, annotations, cordoning and spec fields. The policy needs Kubernetes 1.30 or later. On an older cluster the stack applies the rest and leaves out the node grant. Its `NodeBorrowStatus` output says why.

The node grant is cluster-wide. It binds the same group that every stack on the cluster uses. One stack with `NodeBorrow` set to `true` therefore gives it to every stack's execution role on the cluster. A stack's `NodeBorrowStatus` output reports what that stack found at its last create or update. A stack created before another stack applied the grant keeps reporting `off`. To check the cluster itself, run `kubectl get clusterrolebindings -o wide`. Look for a binding of the service's group to a ClusterRole that can patch nodes. Setting the option back to `false` doesn't remove the grant. A stack delete removes it only when no other stack remains on the cluster.

The ClusterRole lets the role read the full object of every pod and node in the cluster. A pod object includes its images, commands, arguments, environment variable values, service account and volumes. A node object includes its labels, addresses and capacity. On an onboarded cluster, don't put secrets in pod environment variables or arguments in any namespace.

The stack also adds one PriorityClass with value 0 and preemption policy `Never`. Benchmark pods run at it. The Kubernetes scheduler therefore never preempts your pods to place a benchmark pod. Kueue can still reclaim quota. See [Namespaces and queues](#inference-optimization-hyperpod-namespace).

The stack itself has a wider grant. Its RBAC function runs as a role named `AIRecRbac-{{stack-id}}`. That role holds an access entry with `AmazonEKSClusterAdminPolicy` on the whole cluster for the life of the stack. The function needs it to create and update the ClusterRoles and the bindings. A principal that can change that function or act as its role is a cluster administrator. A permissions boundary on the role doesn't limit this. The cluster administrator access comes from the access entry, which Amazon EKS evaluates. It doesn't come from the role's IAM policies. The `PermissionsBoundaryArn` parameter exists for organizations that require a boundary on every new role. It doesn't protect this path.

Protect the path by restricting every other principal instead. Use a service control policy, or permissions boundaries on those principals. Deny the following to everyone except your cluster administrators:
+ `lambda:UpdateFunctionCode` and `lambda:UpdateFunctionConfiguration` on the `AIRecRbac-*` function. A changed handler, layer or environment runs code as the role.
+ `iam:PassRole` and `iam:UpdateAssumeRolePolicy` on the `AIRecRbac-*` role.
+ `cloudformation:UpdateStack`, `cloudformation:CreateChangeSet` and `cloudformation:ExecuteChangeSet` on the onboarding stack. A changed template can change the function. A change set changes the stack as an update does.

### Namespaces and queues
<a name="inference-optimization-hyperpod-namespace"></a>

Give these jobs a namespace of their own. In a shared namespace, the Role lets the execution role change or delete any Deployment or Service there. On a cluster with task governance, follow the steps at the end of this section instead. The service and the stack refuse `default` and every name that starts with `kube-`. They also refuse a fixed list of namespaces that some add-ons use, because those hold service accounts with cluster-wide rights. The description of the stack's `Namespace` parameter gives the list. The list doesn't cover every add-on. It leaves out `kubeflow` and `mpi-operator`. The HyperPod Helm chart installs its training operators there. See [Installing packages on the Amazon EKS cluster using Helm](sagemaker-hyperpod-eks-install-packages-using-helm-chart.md). Don't onboard those namespaces. Don't onboard any other namespace that holds a service account with cluster-wide rights.

Label the namespace `pod-security.kubernetes.io/enforce=restricted`. The API server then refuses any pod in the namespace that doesn't meet the restricted Pod Security profile. The candidate pods meet it. The stack doesn't set this label for you.

A namespace doesn't isolate one team's jobs from another's on the same cluster. Every stack on a cluster binds the same group, the service's group. A principal that can assume one stack's execution role can act in another stack's namespace while its access entry exists. It can also act as that stack's pods' role. Onboard a cluster only for teams that trust each other. Otherwise, give each team its own cluster. Separate clusters don't keep one team's callers from stopping or deleting another team's jobs. The caller policy covers every job in the account, as [Caller permissions and forwarded credentials](#inference-optimization-hyperpod-caller) describes. To keep teams' jobs apart, use separate accounts.

For task governance and its teams, see [SageMaker HyperPod task governance](sagemaker-hyperpod-eks-operate-console-ui-governance.md). On a cluster with task governance, the stack doesn't create a namespace. The namespace is a team's namespace, `hyperpod-ns-{{team}}`. Create a team that only these jobs use. Then launch the stack with that team's namespace. If you onboard an existing team's namespace instead, the shared-namespace risk applies to that team. The execution role can then change or delete the team's Deployments and Services. It can also read the team's events. The restricted label then applies to every new pod of that team, not only to the candidates. The stack creates no compute quota. The candidates run in the team's LocalQueue and use the team's quota. If the team lends quota to other teams, Kueue reclaims it when the candidates need it. Kueue then evicts the other teams' borrowed workloads. To avoid this, run jobs when the team's quota isn't lent. You can also turn off lending for that team.

### Load generator network
<a name="inference-optimization-hyperpod-network"></a>

The load generator runs as a SageMaker AI training job attached to your cluster's VPC. It sends requests to the candidate pods there. The stack creates its security group once for each VPC. The stack's `LoadGeneratorSecurityGroupId` output gives the group's ID. For every other stack in the same VPC, pass that ID in the `LoadGeneratorSecurityGroupId` parameter. That applies to a second stack on the same cluster as well as to a stack for another cluster. The stack then adds only that cluster's rules. The group has no inbound rule. Its outbound rules allow the following:
+ TCP 443 to any address. The generator needs it to reach Amazon S3, the Hugging Face Hub and AWS endpoints.
+ TCP 8000 to the cluster's node security group in the VPC.

The stack doesn't add a DNS rule. A VPC that resolves names through the Amazon-provided DNS server needs none. If your VPC's DHCP options name your own DNS servers, add outbound TCP and UDP port 53 to them on the generator's group. The service doesn't check for this rule. Without it, the job fails at its first benchmark level.

The stack adds one inbound rule to the cluster's node security group. That rule admits the generator's group on TCP 8000. The service checks these rules before it adds a node. It refuses a job if the generator's group has any inbound rule. It also refuses an outbound rule outside three kinds:
+ TCP 8000 to a security group in the cluster's VPC. The check accepts any group in that VPC, not only the node group.
+ TCP 443 to any destination.
+ TCP or UDP 53 to any destination.

The service also refuses the job if the generator's group is one of the cluster's node groups or the VPC's default group. It refuses a VPC that another account shares with you through AWS RAM.

The stack's network function adds and removes these rules. It runs as a role named `AIRecNetwork-{{stack-id}}`. That role can add or remove any inbound or outbound rule on the generator's group and on the cluster's node security group for the life of the stack. A principal that can change that function or act as its role can open the cluster's nodes to any address. Deny `lambda:UpdateFunctionCode` and `lambda:UpdateFunctionConfiguration` on the `AIRecNetwork-*` function to everyone except your network administrators. Deny them `iam:PassRole` and `iam:UpdateAssumeRolePolicy` on its role too. The deny on the onboarding stack's CloudFormation actions in [Kubernetes access](#inference-optimization-hyperpod-kubernetes) covers this function as well.

The service finds the generator's group by a tag that the stack puts on it. To see the tag, describe the group. The service refuses a job when the VPC has no group with that tag or has more than one. A principal that can put the tag on another group can change which group the generator runs under. Allow only your network administrators to set or remove that tag key. For example, use a service control policy that denies `ec2:CreateTags` and `ec2:DeleteTags` with that key to every other principal. The first stack in a VPC creates the group with that tag. Exempt the principal that launches that stack, or the stack's CloudFormation service role, from the policy. Otherwise the stack fails to create the group.

Clusters in one VPC share the generator's group. The generator can therefore reach TCP 8000 on every pod of every onboarded cluster in that VPC. The generator sends plain HTTP to the candidate pod's address. The candidate's responses come back over the same connection. That traffic stays inside your VPC. It isn't encrypted.

Some serving recipes need extra Python packages. For those recipes, each candidate pod installs the packages from PyPI when it starts. The cluster's nodes then need HTTPS access to `pypi.org` and `files.pythonhosted.org`. A package's version can be a range. The pod installs the newest release in that range, without a hash check. A pod can therefore run a release that the service didn't benchmark. That code also runs in the candidate's serving container, beside your model weights and every prompt and response. If you don't accept that, deny the cluster's nodes access to `pypi.org` and `files.pythonhosted.org`. A candidate whose recipe needs extra packages then fails when it starts.

### Logging
<a name="inference-optimization-hyperpod-logging"></a>

AWS CloudTrail in your account records each `AssumeRole` of the execution role. The record names the principal that assumed the role and the session name. Sessions that the service opens start with `recjob-`. Sessions that its benchmarking component opens start with `AIBenchmarkJob-`. When the SageMaker AI service principal assumes the role, the record shows an AWS service such as `sagemaker.amazonaws.com` as the caller. Calls made in a role session appear as calls by the execution role, with the session name in the ARN.

The four calls made with forwarded credentials appear under the identity of the principal that created the job.

Some calls appear under the execution role's cleanup session. At the start of every cluster job, that session makes one `BatchDeleteClusterNodes` call for a node ID that doesn't exist. The call fails and deletes nothing. It proves that the session may release nodes on the cluster. If you alert on destructive calls, expect this failed call at each job start. The same session makes the real node release when the service can't use the forwarded credentials. The service's cleanup of leftover nodes and access entries also signs with this session first. At the end of each job, this session deletes the execution role's access entry. It leaves the entry when another job on the cluster still uses it.

Kubernetes API calls don't appear in AWS CloudTrail. To record them, turn on audit logs for the Amazon EKS control plane. The calls appear there under the execution role's mapped identity. The stack's functions write their logs to Amazon CloudWatch Logs in your account.

### When the onboarding permissions change
<a name="inference-optimization-hyperpod-changes"></a>

The stack's template has a version. The stack shows it in its `TemplateVersion` output. It also tags the execution role with `airec:onboarding` set to that version. The service publishes a new version whenever the resources or permissions that the stack creates change. To apply a new version, update the stack with the new template. The update replaces the policies, the trust policy and the namespaced RBAC objects in place. An update deletes no cluster-wide object, because another stack on the cluster may need it.

Version 2 adds the grants for adapter model packages and MLflow tracking. It also adds the model bucket checks. A stack on version 1 has none of them. On its execution role, the service refuses at start a job that names `AdapterSource.ModelPackageArns` or sets `OutputConfig.MlflowConfig`. To run such a job, update the stack to version 2. For MLflow tracking, also name the job's MLflow App in `MlflowResourceArns`. On a version 1 role, the service also doesn't start kernel tuning through an optimization job. The job's candidates then serve the default kernels.

Deleting the stack doesn't remove everything that it set up. These stay in your account:
+ The namespace. The stack never deletes it.
+ The load generator's security group. It belongs to the VPC and other stacks may use it.
+ The IAM OIDC identity provider, if the stack created it. Other roles may trust it.
+ The cluster-wide objects, while another stack remains on the cluster. They are the ClusterRoles, their bindings and the PriorityClass. With `NodeBorrow`, they also include the admission policy and its binding. The last stack's delete removes them.

The stack refuses to delete while a job's pod is in its namespace. It also refuses while a benchmark node is on the cluster. It also refuses while a node that a job borrowed still carries the job's label. It checks this once, when the delete starts.

### Data protection for jobs on HyperPod clusters
<a name="inference-optimization-hyperpod-data"></a>

The benchmark pods read model weights from your `ModelS3Uris` prefixes as the pods' role. The load generator reads the prompts from your `DatasetS3Uri` prefix if you give one. Those prompts and the model's responses to them cross the plain HTTP connection described in [Load generator network](#inference-optimization-hyperpod-network). Job output and deployment files go to your `S3OutputLocation`. With MLflow tracking, the job's runs go to the MLflow App that you name. The load generator uploads each run's artifacts under your `MlflowArtifactS3Uri` prefix. The service keeps job metadata and your forwarded credentials as described in [What data SageMaker AI inference optimization stores](#inference-optimization-data-stored).

#### Encryption at rest
<a name="inference-optimization-hyperpod-data-rest"></a>

The model weights under your `ModelS3Uris` prefixes, your datasets, job output and deployment files stay in your Amazon S3 buckets. Your bucket's encryption settings protect them at rest. The MLflow artifacts under your `MlflowArtifactS3Uri` prefix also stay in your bucket. If that bucket uses a AWS KMS key, the key must allow the execution role. The service stores your forwarded credentials encrypted with AWS KMS until the job ends.

#### Encryption in transit
<a name="inference-optimization-hyperpod-data-transit"></a>

Calls to AWS services and to the cluster's Kubernetes API use TLS. The candidate pods' package downloads from PyPI use HTTPS. The load generator's requests to the candidate pods use plain HTTP inside your VPC. See [Load generator network](#inference-optimization-hyperpod-network).

#### Key management
<a name="inference-optimization-hyperpod-data-keys"></a>

The execution role can decrypt and generate data keys with a AWS KMS key through Amazon S3 in the job's Region. The pods' role can decrypt with a key through Amazon S3. Both grants name every key in their resource. A key whose key policy lets IAM policies in your account grant its use is therefore open to both roles through Amazon S3. To keep a key from these jobs, use a key policy that doesn't delegate to IAM policies. You can also deny both roles in the key policy.

### Controls that stay with you
<a name="inference-optimization-hyperpod-controls"></a>

The following list repeats the main controls from the earlier sections:
+ Use the execution role for these jobs alone. Every principal that can assume it or pass it to SageMaker AI gets the same cluster access.
+ Allow `iam:PassRole` on the `AIRecExecution-*` roles only to the intended callers. Policies such as `AmazonSageMakerFullAccess` let a principal pass any role to SageMaker AI. Such a principal can run a training job as the execution role. Deny the pass to every other principal, for example with a service control policy. Exempt the execution role itself from that deny. The role passes itself to SageMaker AI for the load generator's training job and for optimization jobs. Without the exemption, every cluster job fails. For example, exclude principals whose `aws:PrincipalArn` matches `arn:aws:iam::111122223333:role/AIRecExecution-*`.
+ Grant the caller policy only to principals that you allow to change the cluster's capacity.
+ Require a CloudFormation service role for the callers. See [Caller permissions and forwarded credentials](#inference-optimization-hyperpod-caller).
+ Give the jobs a namespace of their own. With task governance, create a team that only these jobs use. Share a cluster only among teams that trust each other.
+ Label the jobs' namespace `pod-security.kubernetes.io/enforce=restricted`.
+ Refuse Services of type `LoadBalancer` or `NodePort` in the jobs' namespace. Refuse Services that set `spec.externalIPs` there.
+ Keep secrets out of pod environment variables and arguments on the cluster.
+ Use a dataset bucket that holds only datasets.
+ Name in `MlflowResourceArns` only the MLflow Apps that these jobs use. Every session on the execution role can reach those Apps.
+ Don't name a job `benchmark`. Don't put a path segment named `benchmark` in its `S3OutputLocation`. Review a job's deployment files before you apply them.
+ Don't onboard `kubeflow`, `mpi-operator` or any other namespace that holds a service account with cluster-wide rights.
+ Add the DNS egress rule if your VPC uses its own DNS servers.
+ Deny changes to the stack's `AIRecRbac-*` function and its role to every principal except your cluster administrators. Deny them `cloudformation:UpdateStack`, `cloudformation:CreateChangeSet` and `cloudformation:ExecuteChangeSet` on the stack too. Use a service control policy or boundaries on those principals. A boundary on the stack's own roles doesn't do this.
+ Deny changes to the stack's `AIRecNetwork-*` function and its role to every principal except your network administrators.
+ Leave `NodeBorrow` and `TrainingPlans` set to `false`. No job can use either option yet.
+ Allow only your network administrators to set or remove the load generator group's tag.
+ Keep the cluster's public endpoint reachable from the service. A private-only endpoint is refused.
+ Stop the cluster's recommendation jobs before you delete the stack.
+ Turn on AWS CloudTrail and Amazon EKS control plane audit logs.

## Security best practices
<a name="inference-optimization-best-practices"></a>

The following best practices are general guidelines and don't represent a complete security solution. Because these best practices might not be appropriate or sufficient for your environment, treat them as helpful considerations rather than prescriptions.

### Preventative best practices
<a name="inference-optimization-preventative"></a>
+ **Use least privilege for IAM policies.** Grant only the minimum permissions required for users and execution roles. In the policies that you write, avoid wildcard (`*`) actions or resources. The onboarding stack's role for jobs on HyperPod clusters has several grants on every resource of a type. See [What the execution role can do](#inference-optimization-hyperpod-role-permissions).
+ **Use separate execution roles for different workloads.** Create dedicated IAM execution roles for benchmark jobs and recommendation jobs rather than sharing a single role across all workloads.
+ **Use AWS Secrets Manager for sensitive values.** For a job on SageMaker AI endpoints, when your workload specification requires sensitive values such as Hugging Face access tokens, use the `secrets` field to reference AWS Secrets Manager secrets by ARN instead of passing them as plaintext parameters.
+ **Restrict execution role trust policies.** For a job on SageMaker AI endpoints, use `aws:SourceAccount` and `aws:SourceArn` conditions in your execution role trust policy to prevent the confused deputy problem. For a job on a HyperPod cluster, keep the `sts:ExternalId`, `sts:RoleSessionName` and `aws:PrincipalArn` conditions that the onboarding stack writes. The stack's statement for the SageMaker AI service principal carries `aws:SourceAccount` but no `aws:SourceArn`. For that statement, limit which principals can pass the role to SageMaker AI. See [Execution role and trust policy](#inference-optimization-hyperpod-trust).
+ **Apply the controls for jobs on HyperPod clusters.** Those jobs need more controls than this list holds. See [Controls that stay with you](#inference-optimization-hyperpod-controls).
+ **Scope Amazon S3 permissions to specific buckets.** Restrict `s3:GetObject` and `s3:PutObject` permissions to the specific Amazon S3 buckets and prefixes used for model artifacts and benchmark outputs.
+ **Enable Amazon S3 bucket encryption.** Ensure that the Amazon S3 buckets used for model artifacts and benchmark results have server-side encryption enabled.
+ **Use tags for access control.** Apply tags to your AI workload configurations, benchmark jobs, and recommendation jobs. You can use tag-based conditions in IAM policies to control access to specific resources.

### Detective best practices
<a name="inference-optimization-detective"></a>
+ **Enable AWS CloudTrail.** CloudTrail provides a record of all SageMaker AI API calls made in your account, including inference optimization operations.
+ **Monitor with Amazon CloudWatch.** Use Amazon CloudWatch metrics and alarms to monitor the status and performance of your benchmark and recommendation jobs.
+ **Review IAM Access Analyzer findings.** Use IAM Access Analyzer to identify IAM policies that grant overly broad access to your SageMaker AI resources.
+ **Enable Amazon S3 access logging.** Enable server access logging on Amazon S3 buckets used for model artifacts and benchmark results to track access patterns.