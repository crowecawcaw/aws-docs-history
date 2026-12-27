

# Request throttling for the Amazon ECS API

Amazon Elastic Container Service throttles all API requests for each AWS account on a per-Region basis. We do this to ensure consistent performance and fair usage of the service for all Amazon ECS customers. Throttling ensures that calls to the Amazon ECS API do not exceed the maximum allowed API request quotas for both Amazon ECS and the other AWS services that it integrates with. API calls are subject to the request quotas whether they originate from:
+ A third-party application
+ A command line tool
+ The Amazon ECS console

If you exceed an API throttling quota, you get the `ThrottlingException` error code.

```
An error occurred (ThrottlingException) when calling the DescribeClusters operation (reached max retries: 4): Rate exceeded.
com.amazonaws.services.ecs.model.AmazonECSException: Rate exceeded (Service: AmazonECS; Status Code: 400; Error
Code: ThrottlingException; Request ID: 5ed90669-e454-464d-9b2f-6523bc86f537; Proxy: null)
```

## How throttling Is applied
<a name="throttling-how"></a>

Amazon ECS uses the [token bucket algorithm](https://en.wikipedia.org/wiki/Token_bucket) to implement API throttling. With this algorithm, your account has a *bucket* that holds a specific number of *tokens*. The number of tokens in the bucket represents your throttling quota at any given second.

Amazon ECS examines the rate of API request submissions for all Amazon ECS APIs in your account, per Region, and applies two types of API throttling quotas: *sustained* and *burst*. The sustained rate is the average number of API requests allowed per second over time for an operation. The burst rate is the maximum number of API requests allowed in any one second. With burst, you can periodically make a higher number of API requests than the sustained rate. Following which, Amazon ECS throttles subsequent API requests until the rate of API requests allowed over time stabilizes to the sustained rate. In the token bucket algorithm, the *bucket maximum capacity* signifies the burst rate and the *bucket refill rate* is the sustained rate. We will use these terms to provide you an illustration of Amazon ECS API request throttling in the following example.

You are throttled on the number of API requests you make and each request removes one token from the token bucket. For example, the bucket size for *Cluster read actions*, such as the `DescribeClusters` API, is 50 tokens, so you can make up to 50 `DescribeClusters` requests in one second. If you exceed 50 requests in a second, you are throttled and the remaining requests within that second fail.

Buckets automatically refill at a set rate. If the bucket is below its maximum capacity, a set number of tokens is added back to it every second until it reaches its maximum capacity. If the bucket is full when refill tokens arrive, they are discarded. The bucket cannot hold more than its maximum number of tokens. For example, the bucket size for *Cluster read actions*, such as the `DescribeClusters` API, is 50 tokens, and the refill rate is 20 tokens per second. If you make 50 `DescribeClusters` API requests in a second, the bucket is immediately reduced to zero tokens. The bucket is then refilled by 20 tokens every second, until it reaches its maximum capacity of 50 tokens. This means that the previously empty bucket reaches its maximum capacity after 2.5 seconds.

You do not need to wait for the bucket to be completely full before you can make API requests. You can use tokens as they are added to the bucket. If you immediately use the refill tokens, the bucket does not reach its maximum capacity. For example, the bucket size for *Cluster read actions*, such as the `DescribeClusters` API, is 50 tokens, and the refill rate is 20 tokens per second. If you deplete the bucket by making 50 API requests in a second, you can continue to make 20 API requests per second. The bucket can refill to the maximum capacity only if you make fewer than 20 API requests per second.

## Request Token Bucket Sizes and Refill Rates
<a name="throttling-quotas"></a>

For request rate limiting purposes, API actions are grouped into categories. All API actions in a category share the same token bucket. For instance, `DescribeClusters` and `ListClusters` APIs share the *Cluster read actions* bucket, for which capacity is 50 and refill rate is 20. This means that the cumulative number of API requests for all *Cluster read actions* is throttled by the same burst rate quota of 50 API requests. Thus, you can make 25 `DescribeClusters` and 25 `ListClusters` API requests in one second, or 30 `DescribeClusters` and 20 `ListClusters`, or 50 `DescribeClusters` and 0 `ListClusters`, or 0 `DescribeClusters` and 50 `ListClusters`, but you cannot make 50 `DescribeClusters` and 50 `ListClusters` requests at the same time. Sustained rate is similarly applied cumulatively to all API requests within a bucket.

The following table shows the bucket capacity (or burst) and refill rate (or sustained) for all AWS Regions. All API action categories enforce rate quotas for each AWS account on a per-Region basis.


| API action category | Actions | Bucket maximum capacity (or Burst rate) | Bucket refill rate (or Sustained rate) | Burst rate quota code | Sustained rate quota code | Adjustable | 
| --- | --- | --- | --- | --- | --- | --- | 
| Cluster modify actions |  +   `CreateCluster` <br />+   `DeleteCluster` <br />+   `PutClusterCapacityProviders` <br />+   `UpdateCluster` <br />+   `UpdateClusterSettings`   | 20 | 1 | L-62DC78F9 | L-D5AA0F33 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-62DC78F9), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-D5AA0F33)) | 
| Cluster read actions |  +   `DescribeClusters` <br />+   `ListClusters`   | 50 | 20 | L-35D944A8 | L-43D4E76A | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-35D944A8), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-43D4E76A)) | 
| Task definition modify actions |  +   `DeregisterTaskDefinition` <br />+   `RegisterDaemonTaskDefinition` <br />+   `RegisterTaskDefinition`   | 20 | 1 | L-CDF9F16B | L-1E6DEB89 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-CDF9F16B), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-1E6DEB89)) | 
| Task definition read actions |  +   `DescribeDaemonTaskDefinition` <br />+   `DescribeTaskDefinition` <br />+   `ListDaemonTaskDefinitions` <br />+   `ListTaskDefinitions` <br />+   `ListTaskDefinitionFamilies`   | 50 | 20 | L-924E3D47 | L-538D7426 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-924E3D47), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-538D7426)) | 
| Task definition deletion actions |  +  `DeleteDaemonTaskDefinition` <br />+  `DeleteTaskDefinitions`   | 5 | 1 | L-9383BF97 | L-29793C9D | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-9383BF97), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-29793C9D)) | 
| Capacity provider modify actions |  +   `CreateCapacityProvider` <br />+   `DeleteCapacityProvider` <br />+   `UpdateCapacityProvider`   | 10 | 1 | L-3E3D55FE | L-A9E5EB0F | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-3E3D55FE), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-A9E5EB0F)) | 
| Capacity provider read actions |  +   `DescribeCapacityProviders`   | 50 | 20 | L-5A5FEADE | L-42E25F2A | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-5A5FEADE), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-42E25F2A)) | 
| Tag modify actions |  +   `TagResource` <br />+   `UntagResource`   | 20 | 10 | L-678F155F | L-8F66404D | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-678F155F), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-8F66404D)) | 
| Tag read actions |  +   `ListTagsForResource`   | 50 | 20 | L-B4EF2B3D | L-9440138C | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-B4EF2B3D), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-9440138C)) | 
| Setting modify actions |  +   `DeleteAccountSetting` <br />+   `PutAccountSetting` <br />+   `PutAccountSettingDefault`   | 10 | 1 | L-D95BCB5D | L-40D1D4C5 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-D95BCB5D), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-40D1D4C5)) | 
| Setting read actions |  +   `ListAccountSettings`   | 50 | 20 | L-3CA4FC4A | L-CA95243C | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-3CA4FC4A), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-CA95243C)) | 
| Cluster resource modify actions |  +  `DeleteAttributes` <br />+  `DeregisterContainerInstance` <br />+  `ExecuteCommand` <br />+  `PutAttributes` <br />+  `RunTask`<sup>[1](#note-1)</sup> <br />+  `StartTask` <br />+  `StopTask` <br />+  `UpdateContainerAgent` <br />+  `UpdateContainerInstancesState`   | 100 | 40 | L-3B4FAC68 | L-C3AEE9D2 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-3B4FAC68), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-C3AEE9D2)) | 
| Cluster resource read actions |  +  `DescribeContainerInstances` <br />+  `DescribeTasks` <br />+  `ListAttributes` <br />+  `ListContainerInstances` <br />+  `ListTasks`   | 100 | 20 | L-281CBA4C | L-80627E8A | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-281CBA4C), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-80627E8A)) | 
| Agent modify actions |  +  `RegisterContainerInstance` <br />+  `SubmitAttachmentStateChanges` <br />+  `SubmitContainerStateChange` <br />+  `SubmitTaskStateChange`   | 200 | 120 | L-886BDC21 | L-553993D4 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-886BDC21), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-553993D4)) | 
| Service modify actions |  +  `CreateDaemon` <br />+  `CreateExpressGatewayService` <br />+  `CreateService` <br />+  `DeleteDaemon` <br />+  `DeleteExpressGatewayService` <br />+  `DeleteService` <br />+  `UpdateDaemon` <br />+  `UpdateExpressGatewayService` <br />+  `UpdateService`   | 50 | 5 | L-AA0D4951 | L-C5297B3A | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-AA0D4951), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-C5297B3A)) | 
| Service read actions |  +  `DescribeDaemon` <br />+  `DescribeExpressGatewayService` <br />+  `DescribeServices` <br />+  `DescribeTaskSets` <br />+  `ListDaemons` <br />+  `ListServices`   | 100 | 20 | L-22AE4B75 | L-321A0372 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-22AE4B75), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-321A0372)) | 
| Task set modify actions |  +  `CreateTaskSet` <br />+  `DeleteTaskSet` <br />+  `UpdateServicePrimaryTaskSet` <br />+  `UpdateTaskSet`   | 100 | 20 | L-B45594D8 | L-4C90BDD4 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-B45594D8), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-4C90BDD4)) | 
| Service deployment read actions |  +  `DescribeDaemonDeployments` <br />+  `DescribeDaemonRevisions` <br />+  `DescribeServiceDeployments` <br />+  `DescribeServiceRevisions` <br />+  `ListDaemonDeployments` <br />+  `ListServiceDeployments`   | 50 | 20 | L-A2AA9478 | L-A2DBEAC1 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-A2AA9478), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-A2DBEAC1)) | 
| Service deployment write actions |  +  `ContinueServiceDeployment` <br />+  `StopServiceDeployment`   | 20 | 1 | L-39D814E5 | L-2B85401A | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-39D814E5), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-2B85401A)) | 
| Task protection read actions |  +  `GetTaskProtection`   | 200 | 80 | L-660A3A36 | L-A8AC1C0F | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-660A3A36), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-A8AC1C0F)) | 
| Task protection write actions |  +  `UpdateTaskProtection`   | 200 | 80 | L-A04BC52C | L-C26103FB | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-A04BC52C), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-C26103FB)) | 
| Cluster service resource read actions |  +  `ListServicesByNamespace`   | 10 | 1 | L-424FFC53 | L-64FE0575 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-424FFC53), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-64FE0575)) | 
| Gateway modify actions |  +  `AssociateGatewayWithCluster` <br />+  `CreateGateway` <br />+  `DeleteGateway` <br />+  `DisassociateGatewayFromCluster` <br />+  `UpdateGateway`   | 20 | 1 | L-14F99796 | L-55805EE8 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-14F99796), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-55805EE8)) | 
| Gateway read actions |  +  `DescribeGateway` <br />+  `DescribeGatewayResources` <br />+  `DescribeGatewayRoute` <br />+  `ListGatewayClusterAssociations` <br />+  `ListGatewayRoutes` <br />+  `ListGateways`   | 50 | 20 | L-76BF46E3 | L-440526B0 | Yes ([Burst](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-76BF46E3), [Sustained](https://console.aws.amazon.com/servicequotas/home/services/ecs/quotas/L-440526B0)) | 

<a name="note-1"></a><sup>1</sup> AWS Fargate additionally throttles Amazon ECS `RunTask` API to the rates listed [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/throttling.html) in the *Amazon ECS Developer Guide*.

To open a quota in the Service Quotas console, choose *Burst* or *Sustained* in the *Adjustable* column. To view a quota with the AWS CLI, use its code from the *Burst rate quota code* or *Sustained rate quota code* column.

To list the API rate quotas that apply to your account, run the following command. Quotas apply per Region, so add `--region` to check a Region other than your default.

```
aws service-quotas list-service-quotas \
    --service-code ecs \
    --query "Quotas[?contains(QuotaName, 'rate of')].{Name:QuotaName,Code:QuotaCode,Value:Value}" \
    --output table
```

To get a single quota, run the following command with its quota code. For example, `L-62DC78F9` is the burst rate of cluster modify actions.

```
aws service-quotas get-service-quota \
    --service-code ecs \
    --quota-code {{L-62DC78F9}}
```

`DiscoverPollEndpoint` is used only by the Amazon ECS container agent. It has its own bucket, with a maximum capacity of 100 and a refill rate of 20, and isn't listed in Service Quotas.

## Adjusting API throttling quotas
<a name="throttling-increase"></a>

You can request an increase for API throttling quotas for your AWS account in each Region. To request an increase, use the Service Quotas console or the `request-service-quota-increase` AWS CLI command. For more information, see [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) in the *Service Quotas User Guide*. If you can't request a quota in Service Quotas, contact the [AWS Support Center](https://console.aws.amazon.com/support/home#/).

If you contact AWS Support, include the following information in your request. To find the throttled actions and when throttling occurred, see [Monitor throttling](operating-at-scale-dealing-with-throttles.md#monitoring-throttling).
+ Your use case, especially if you request a value significantly higher than your current quota
+ Each API action that is throttled
+ The burst and sustained rates that you need
+ The Region
+ Timestamps of when you observed throttling
+ How your application retries throttled requests, for example with exponential backoff. For more information, see [Handling API throttling](#handling-throttling).

## Calls that AWS services make in your account
<a name="throttling-aws-services"></a>

If you use other AWS services to manage Amazon ECS resources, their calls count toward your account's quotas. For example, if you use CloudFormation to create or update Amazon ECS resources in your stack, those calls use your quotas.

The following AWS services call some Amazon ECS read actions in your account through a service-linked role. These calls have their own limits. They don't use your account's quotas, and raising your quotas doesn't change their limits. The following table lists these services and the API action categories they call.


| Service | API action categories | 
| --- | --- | 
| AWS Trusted Advisor | Cluster read actions, Task definition read actions, Cluster resource read actions | 
| AWS Resource Explorer | Cluster read actions, Task definition read actions, Cluster resource read actions | 

These services retry throttled requests, so throttled calls don't affect your own requests. In CloudTrail, these calls show the service in `userIdentity.invokedBy`. For how to find throttled calls in CloudTrail, see [Monitor throttling](operating-at-scale-dealing-with-throttles.md#monitoring-throttling).

## Handling API throttling
<a name="handling-throttling"></a>

You can implement an error retry and exponential back-off strategy to avoid the impact of throttling errors on your workloads. If you use AWS SDK, the automatic retry logic is already built-in and configurable. You can refer to the following resources for more details:
+ [Error retries and exponential backoff in AWS](https://docs.aws.amazon.com/general/latest/gr/api-retries.html) in the AWS General Reference Guide
+ [Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) blog post
+ [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) article in the Amazon Builder’s Library

Retries and back-off help your application recover from throttling, but they do not reduce the number of API requests you make. If you are consistently throttled, the most effective remedy is to lower your request rate at the source. Consider the following practices before requesting a quota increase:
+ **Spread out scheduled work.** Avoid running batch jobs, deployments, or polling loops for many resources at the same instant (for example, on the same cron minute). Distribute the work across a wider time window and add jitter to start times so that requests do not arrive as a single burst.
+ **Poll less frequently and react to events.** Instead of repeatedly calling `Describe` and `List` actions to detect change, lengthen your polling interval or subscribe to Amazon ECS state changes through Amazon EventBridge and react to changes as they happen.
+ **Cache and reuse results.** Cache the responses of read actions such as `DescribeTasks` and `ListTasks` and reuse them across your application, rather than calling the API for every task or on every request.
+ **Batch your requests.** Where an API accepts multiple resources in a single call (for example, passing multiple task IDs to `DescribeTasks`), use it instead of making one request per resource.
+ **Retrieve task metadata locally.** For information about a running task, use the [task metadata endpoint](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-metadata-endpoint-v4.html) from inside the task instead of calling `DescribeTasks`.

Request-rate quotas protect service performance and fair usage across customers. If you have applied these practices and still require a higher request rate for a legitimate workload, you can request an increase as described in [Adjusting API throttling quotas](#throttling-increase).