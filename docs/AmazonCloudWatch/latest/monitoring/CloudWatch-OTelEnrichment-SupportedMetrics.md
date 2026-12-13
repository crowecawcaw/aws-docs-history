

# Supported AWS resources and metrics for OpenTelemetry enrichment

When you enable OTel enrichment, CloudWatch republishes selected metrics from the following AWS services as OpenTelemetry time series. Each CloudWatch namespace maps to an OpenTelemetry instrumentation scope named `cloudwatch.aws/{{service}}` — for example, the `AWS/EC2` namespace maps to the scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.

Depending on the resource, enriched metrics can also carry the following resource context:
+ `cloud.resource_id` — the resource ARN, added when the metric can be resolved to a specific resource.
+ `tag.*` — the resource's AWS tags, added when the resource is supported for [Using resource tags for telemetry](UsingResourceTagsForTelemetry.md).

The following tables list, per namespace, the supported resources and their enriched metrics. For each metric, the OpenTelemetry metric name matches the CloudWatch metric name unless a rewritten name is shown, and the instrument type is either `Sum` or `Histogram`. The metric's CloudWatch dimensions are emitted verbatim as OpenTelemetry data point attributes (the attribute key is the dimension name); the *Data point attributes* column lists the dimension sets each metric is published with.

**Topics**
+ [AWS/AIDevOps](#otel-enrichment-ns-aws-aidevops)
+ [AWS/AOSS](#otel-enrichment-ns-aws-aoss)
+ [AWS/ApiGateway](#otel-enrichment-ns-aws-apigateway)
+ [AWS/AppFlow](#otel-enrichment-ns-aws-appflow)
+ [AWS/AppStream](#otel-enrichment-ns-aws-appstream)
+ [AWS/AppSync](#otel-enrichment-ns-aws-appsync)
+ [AWS/ApplicationELB](#otel-enrichment-ns-aws-applicationelb)
+ [AWS/Athena](#otel-enrichment-ns-aws-athena)
+ [AWS/AutoScaling](#otel-enrichment-ns-aws-autoscaling)
+ [AWS/Backup](#otel-enrichment-ns-aws-backup)
+ [AWS/Bedrock](#otel-enrichment-ns-aws-bedrock)
+ [AWS/Bedrock-AgentCore](#otel-enrichment-ns-aws-bedrock-agentcore)
+ [AWS/Bedrock/KnowledgeBases](#otel-enrichment-ns-aws-bedrock-knowledgebases)
+ [AWS/BedrockMantle](#otel-enrichment-ns-aws-bedrockmantle)
+ [AWS/ClientVPN](#otel-enrichment-ns-aws-clientvpn)
+ [AWS/CloudFront](#otel-enrichment-ns-aws-cloudfront)
+ [AWS/CloudHSM](#otel-enrichment-ns-aws-cloudhsm)
+ [AWS/CloudWatch/MetricStreams](#otel-enrichment-ns-aws-cloudwatch-metricstreams)
+ [AWS/CodeGuruProfiler](#otel-enrichment-ns-aws-codeguruprofiler)
+ [AWS/Cognito](#otel-enrichment-ns-aws-cognito)
+ [AWS/Connect](#otel-enrichment-ns-aws-connect)
+ [AWS/DAX](#otel-enrichment-ns-aws-dax)
+ [AWS/DX](#otel-enrichment-ns-aws-dx)
+ [AWS/DataSync](#otel-enrichment-ns-aws-datasync)
+ [AWS/DocDB](#otel-enrichment-ns-aws-docdb)
+ [AWS/DocDB-Elastic](#otel-enrichment-ns-aws-docdb-elastic)
+ [AWS/DynamoDB](#otel-enrichment-ns-aws-dynamodb)
+ [AWS/EBS](#otel-enrichment-ns-aws-ebs)
+ [AWS/EC2](#otel-enrichment-ns-aws-ec2)
+ [AWS/EC2CapacityReservations](#otel-enrichment-ns-aws-ec2capacityreservations)
+ [AWS/ECS](#otel-enrichment-ns-aws-ecs)
+ [AWS/EFS](#otel-enrichment-ns-aws-efs)
+ [AWS/EKS](#otel-enrichment-ns-aws-eks)
+ [AWS/ELB](#otel-enrichment-ns-aws-elb)
+ [AWS/EMRServerless](#otel-enrichment-ns-aws-emrserverless)
+ [AWS/ES](#otel-enrichment-ns-aws-es)
+ [AWS/ElastiCache](#otel-enrichment-ns-aws-elasticache)
+ [AWS/ElasticBeanstalk](#otel-enrichment-ns-aws-elasticbeanstalk)
+ [AWS/ElasticMapReduce](#otel-enrichment-ns-aws-elasticmapreduce)
+ [AWS/EventBridge/Pipes](#otel-enrichment-ns-aws-eventbridge-pipes)
+ [AWS/Events](#otel-enrichment-ns-aws-events)
+ [AWS/FSx](#otel-enrichment-ns-aws-fsx)
+ [AWS/Firehose](#otel-enrichment-ns-aws-firehose)
+ [AWS/FraudDetector](#otel-enrichment-ns-aws-frauddetector)
+ [AWS/GameLift](#otel-enrichment-ns-aws-gamelift)
+ [AWS/GatewayELB](#otel-enrichment-ns-aws-gatewayelb)
+ [AWS/GlobalAccelerator](#otel-enrichment-ns-aws-globalaccelerator)
+ [AWS/IVSChat](#otel-enrichment-ns-aws-ivschat)
+ [AWS/IoT](#otel-enrichment-ns-aws-iot)
+ [AWS/KMS](#otel-enrichment-ns-aws-kms)
+ [AWS/Kafka](#otel-enrichment-ns-aws-kafka)
+ [AWS/Kendra](#otel-enrichment-ns-aws-kendra)
+ [AWS/Kinesis](#otel-enrichment-ns-aws-kinesis)
+ [AWS/KinesisAnalytics](#otel-enrichment-ns-aws-kinesisanalytics)
+ [AWS/Lambda](#otel-enrichment-ns-aws-lambda)
+ [AWS/M2](#otel-enrichment-ns-aws-m2)
+ [AWS/MWAA](#otel-enrichment-ns-aws-mwaa)
+ [AWS/MediaTailor](#otel-enrichment-ns-aws-mediatailor)
+ [AWS/MemoryDB](#otel-enrichment-ns-aws-memorydb)
+ [AWS/NATGateway](#otel-enrichment-ns-aws-natgateway)
+ [AWS/Neptune](#otel-enrichment-ns-aws-neptune)
+ [AWS/NetworkELB](#otel-enrichment-ns-aws-networkelb)
+ [AWS/NetworkFirewall](#otel-enrichment-ns-aws-networkfirewall)
+ [AWS/NetworkFlowMonitor](#otel-enrichment-ns-aws-networkflowmonitor)
+ [AWS/Observability Admin](#otel-enrichment-ns-aws-observability-admin)
+ [AWS/Pinpoint](#otel-enrichment-ns-aws-pinpoint)
+ [AWS/PrivateLinkEndpoints](#otel-enrichment-ns-aws-privatelinkendpoints)
+ [AWS/PrivateLinkServices](#otel-enrichment-ns-aws-privatelinkservices)
+ [AWS/Prometheus](#otel-enrichment-ns-aws-prometheus)
+ [AWS/RDS](#otel-enrichment-ns-aws-rds)
+ [AWS/RUM](#otel-enrichment-ns-aws-rum)
+ [AWS/Redshift](#otel-enrichment-ns-aws-redshift)
+ [AWS/Redshift-Serverless](#otel-enrichment-ns-aws-redshift-serverless)
+ [AWS/Route53](#otel-enrichment-ns-aws-route53)
+ [AWS/Route53Resolver](#otel-enrichment-ns-aws-route53resolver)
+ [AWS/S3](#otel-enrichment-ns-aws-s3)
+ [AWS/S3/Tables](#otel-enrichment-ns-aws-s3-tables)
+ [AWS/SNS](#otel-enrichment-ns-aws-sns)
+ [AWS/SQS](#otel-enrichment-ns-aws-sqs)
+ [AWS/SWF](#otel-enrichment-ns-aws-swf)
+ [AWS/SageMaker](#otel-enrichment-ns-aws-sagemaker)
+ [AWS/Scheduler](#otel-enrichment-ns-aws-scheduler)
+ [AWS/StorageGateway](#otel-enrichment-ns-aws-storagegateway)
+ [AWS/Transfer](#otel-enrichment-ns-aws-transfer)
+ [AWS/TransitGateway](#otel-enrichment-ns-aws-transitgateway)
+ [AWS/VPN](#otel-enrichment-ns-aws-vpn)
+ [AWS/VpcLattice](#otel-enrichment-ns-aws-vpclattice)
+ [AWS/WorkSpaces](#otel-enrichment-ns-aws-workspaces)
+ [CloudWatchSynthetics](#otel-enrichment-ns-cloudwatchsynthetics)
+ [Glue](#otel-enrichment-ns-glue)
+ [Glue Data Quality](#otel-enrichment-ns-glue-data-quality)

## AWS/AIDevOps
<a name="otel-enrichment-ns-aws-aidevops"></a>

The `AWS/AIDevOps` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/aidevops`. All enriched instruments use Delta temporality.
+ [AWS::DevOpsAgent::AgentSpace](#otel-enrichment-aws-aidevops-aws-devopsagent-agentspace)

### AWS::DevOpsAgent::AgentSpace
<a name="otel-enrichment-aws-aidevops-aws-devopsagent-agentspace"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ConsumedChatRequests | ConsumedChatRequests | Sum | AgentSpaceUUID | 
| ConsumedCodeChangeRiskAnalysisTime | ConsumedCodeChangeRiskAnalysisTime | Histogram | AgentSpaceUUID | 
| ConsumedEvaluationTime | ConsumedEvaluationTime | Histogram | AgentSpaceUUID | 
| ConsumedInvestigationTime | ConsumedInvestigationTime | Histogram | AgentSpaceUUID | 
| ConsumedOnDemandTime | ConsumedOnDemandTime | Histogram | AgentSpaceUUID | 
| ConsumedReleaseAPITestingTime | ConsumedReleaseAPITestingTime | Histogram | AgentSpaceUUID | 
| ConsumedReleaseReadinessReviewTime | ConsumedReleaseReadinessReviewTime | Histogram | AgentSpaceUUID | 
| ConsumedReleaseShepherdTime | ConsumedReleaseShepherdTime | Histogram | AgentSpaceUUID | 
| ConsumedReleaseUITestingTime | ConsumedReleaseUITestingTime | Histogram | AgentSpaceUUID | 
| TopologyCompletionCount | TopologyCompletionCount | Sum | AgentSpaceUUID | 

## AWS/AOSS
<a name="otel-enrichment-ns-aws-aoss"></a>

The `AWS/AOSS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/aoss`. All enriched instruments use Delta temporality.
+ [AWS::OpenSearchServerless::Collection](#otel-enrichment-aws-aoss-aws-opensearchserverless-collection)
+ [AWS::OpenSearchServerless::CollectionGroup](#otel-enrichment-aws-aoss-aws-opensearchserverless-collectiongroup)

### AWS::OpenSearchServerless::Collection
<a name="otel-enrichment-aws-aoss-aws-opensearchserverless-collection"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 2xx | 2xx | Sum | ClientId, CollectionId, CollectionName | 
| 3xx | 3xx | Sum | ClientId, CollectionId, CollectionName | 
| 4xx | 4xx | Sum | ClientId, CollectionId, CollectionName | 
| 5xx | 5xx | Sum | ClientId, CollectionId, CollectionName | 
| ActiveCollection | ActiveCollection | Histogram | ClientId, CollectionId, CollectionName | 
| ActiveCollection-Shadow | ActiveCollection-Shadow | Histogram | ClientId, CollectionId, CollectionName | 
| AutoOptimizeJob | AutoOptimizeJob | Sum | ClientId, CollectionId, CollectionName | 
| IngestionDataRate-Shadow | IngestionDataRate-Shadow | Sum | ClientId, CollectionId, CollectionName | 
| IngestionDocumentErrors-Shadow | IngestionDocumentErrors-Shadow | Sum | ClientId, CollectionId, CollectionName | 
| IngestionDocumentRate-Shadow | IngestionDocumentRate-Shadow | Sum | ClientId, CollectionId, CollectionName | 
| IngestionRequestErrors | IngestionRequestErrors | Sum | ClientId, CollectionId, CollectionName | 
| IngestionRequestErrors-Shadow | IngestionRequestErrors-Shadow | Sum | ClientId, CollectionId, CollectionName | 
| IngestionRequestLatency | IngestionRequestLatency | Histogram | ClientId, CollectionId, CollectionName | 
| IngestionRequestRate | IngestionRequestRate | Histogram | ClientId, CollectionId, CollectionName | 
| IngestionRequestRate-Shadow | IngestionRequestRate-Shadow | Histogram | ClientId, CollectionId, CollectionName | 
| IngestionRequestSuccess | IngestionRequestSuccess | Sum | ClientId, CollectionId, CollectionName | 
| IngestionRequestSuccess-Shadow | IngestionRequestSuccess-Shadow | Sum | ClientId, CollectionId, CollectionName | 
| KNNRemoteIndexBuildFailureCount | KNNRemoteIndexBuildFailureCount | Sum | ClientId, CollectionId, CollectionName | 
| KNNRemoteIndexBuildSuccessCount | KNNRemoteIndexBuildSuccessCount | Sum | ClientId, CollectionId, CollectionName | 
| KNNRemoteIndexBuildTime | KNNRemoteIndexBuildTime | Histogram | ClientId, CollectionId, CollectionName | 
| SearchRequestErrors-Shadow | SearchRequestErrors-Shadow | Sum | ClientId, CollectionId, CollectionName | 
| SearchRequestLatency | SearchRequestLatency | Histogram | ClientId, CollectionId, CollectionName | 
| SearchRequestRate | SearchRequestRate | Histogram | ClientId, CollectionId, CollectionName | 
| SearchRequestRate-Shadow | SearchRequestRate-Shadow | Histogram | ClientId, CollectionId, CollectionName | 
| SemanticSearchOCU | SemanticSearchOCU | Histogram | ClientId, CollectionId, CollectionName | 

### AWS::OpenSearchServerless::CollectionGroup
<a name="otel-enrichment-aws-aoss-aws-opensearchserverless-collectiongroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| IndexingOCU | IndexingOCU | Histogram | ClientId, CollectionGroupId, CollectionGroupName | 
| SearchOCU | SearchOCU | Histogram | ClientId, CollectionGroupId, CollectionGroupName | 

## AWS/ApiGateway
<a name="otel-enrichment-ns-aws-apigateway"></a>

The `AWS/ApiGateway` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/apigateway`. All enriched instruments use Delta temporality.
+ [AWS::ApiGateway::Stage](#otel-enrichment-aws-apigateway-aws-apigateway-stage)
+ [`stage`](#otel-enrichment-aws-apigateway-stage)

### AWS::ApiGateway::Stage
<a name="otel-enrichment-aws-apigateway-aws-apigateway-stage"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 4XXError | 4XXError | Sum | ApiName, Stage | 
| 4XXError | 4XXErrorByMethod | Sum | ApiName, Method, Resource, Stage | 
| 5XXError | 5XXError | Sum | ApiName, Stage | 
| 5XXError | 5XXErrorByMethod | Sum | ApiName, Method, Resource, Stage | 
| CacheHitCount | CacheHitCount | Sum | ApiName, Stage | 
| CacheHitCount | CacheHitCountByMethod | Sum | ApiName, Method, Resource, Stage | 
| CacheMissCount | CacheMissCount | Sum | ApiName, Stage | 
| CacheMissCount | CacheMissCountByMethod | Sum | ApiName, Method, Resource, Stage | 
| Count | Count | Sum | ApiName, Stage | 
| Count | CountByMethod | Sum | ApiName, Method, Resource, Stage | 
| IntegrationLatency | IntegrationLatency | Histogram | ApiName, Stage | 
| IntegrationLatency | IntegrationLatencyByMethod | Histogram | ApiName, Method, Resource, Stage | 
| Latency | Latency | Histogram | ApiName, Stage | 
| Latency | LatencyByMethod | Histogram | ApiName, Method, Resource, Stage | 

### `stage`
<a name="otel-enrichment-aws-apigateway-stage"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 4xx | 4xx | Sum | ApiId, Stage | 
| 5xx | 5xx | Sum | ApiId, Stage | 
| ClientError | ClientError | Sum | ApiId, Stage | 
| ConnectCount | ConnectCount | Sum | ApiId, Stage | 
| Count | Count | Sum | ApiId, Stage | 
| DataProcessed | DataProcessed | Histogram | ApiId, Stage | 
| ExecutionError | ExecutionError | Sum | ApiId, Stage | 
| IntegrationError | IntegrationError | Sum | ApiId, Stage | 
| IntegrationLatency | IntegrationLatency | Histogram | ApiId, Stage | 
| Latency | Latency | Histogram | ApiId, Stage | 
| MessageCount | MessageCount | Sum | ApiId, Stage | 

## AWS/AppFlow
<a name="otel-enrichment-ns-aws-appflow"></a>

The `AWS/AppFlow` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/appflow`. All enriched instruments use Delta temporality.
+ [AWS::AppFlow::Flow](#otel-enrichment-aws-appflow-aws-appflow-flow)

### AWS::AppFlow::Flow
<a name="otel-enrichment-aws-appflow-aws-appflow-flow"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| FlowExecutionRecordsProcessed | FlowExecutionRecordsProcessed | Sum | FlowName | 
| FlowExecutionTime | FlowExecutionTime | Histogram | FlowName | 
| FlowExecutionsFailed | FlowExecutionsFailed | Sum | FlowName | 
| FlowExecutionsStarted | FlowExecutionsStarted | Sum | FlowName | 
| FlowExecutionsSucceeded | FlowExecutionsSucceeded | Sum | FlowName | 

## AWS/AppStream
<a name="otel-enrichment-ns-aws-appstream"></a>

The `AWS/AppStream` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/appstream`. All enriched instruments use Delta temporality.
+ [`fleet`](#otel-enrichment-aws-appstream-fleet)

### `fleet`
<a name="otel-enrichment-aws-appstream-fleet"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveUserSessionCapacity | ActiveUserSessionCapacity | Histogram | Fleet | 
| ActualCapacity | ActualCapacity | Histogram | Fleet | 
| ActualUserSessionCapacity | ActualUserSessionCapacity | Histogram | Fleet | 
| AvailableCapacity | AvailableCapacity | Histogram | Fleet | 
| AvailableUserSessionCapacity | AvailableUserSessionCapacity | Histogram | Fleet | 
| CapacityUtilization | CapacityUtilization | Histogram | Fleet | 
| DesiredCapacity | DesiredCapacity | Histogram | Fleet | 
| DesiredUserSessionCapacity | DesiredUserSessionCapacity | Histogram | Fleet | 
| InUseCapacity | InUseCapacity | Histogram | Fleet | 
| InsufficientCapacityError | InsufficientCapacityError | Sum | Fleet | 
| InsufficientConcurrencyLimitError | InsufficientConcurrencyLimitError | Sum | Fleet | 
| PendingCapacity | PendingCapacity | Histogram | Fleet | 
| PendingUserSessionCapacity | PendingUserSessionCapacity | Histogram | Fleet | 
| ReservedCapacity | ReservedCapacity | Histogram | Fleet | 
| RunningCapacity | RunningCapacity | Histogram | Fleet | 
| RunningUserSessionCapacity | RunningUserSessionCapacity | Histogram | Fleet | 

## AWS/AppSync
<a name="otel-enrichment-ns-aws-appsync"></a>

The `AWS/AppSync` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/appsync`. All enriched instruments use Delta temporality.
+ [AWS::AppSync::GraphQLApi](#otel-enrichment-aws-appsync-aws-appsync-graphqlapi)

### AWS::AppSync::GraphQLApi
<a name="otel-enrichment-aws-appsync-aws-appsync-graphqlapi"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 4XXError | 4XXError | Sum | GraphQLAPIId | 
| 5XXError | 5XXError | Sum | GraphQLAPIId | 
| ActiveConnections | ActiveConnections | Histogram | GraphQLAPIId | 
| ActiveSubscriptions | ActiveSubscriptions | Histogram | GraphQLAPIId | 
| CacheHit | CacheHit | Sum | GraphQLAPIId, Resolver | 
| CacheMiss | CacheMiss | Sum | GraphQLAPIId, Resolver | 
| ConnectClientError | ConnectClientError | Sum | GraphQLAPIId | 
| ConnectRequests | ConnectRequests | Sum | GraphQLAPIId | 
| ConnectServerError | ConnectServerError | Sum | GraphQLAPIId | 
| ConnectSuccess | ConnectSuccess | Sum | GraphQLAPIId | 
| ConnectionDuration | ConnectionDuration | Histogram | GraphQLAPIId | 
| DisconnectClientError | DisconnectClientError | Sum | GraphQLAPIId | 
| DisconnectServerError | DisconnectServerError | Sum | GraphQLAPIId | 
| DisconnectSuccess | DisconnectSuccess | Sum | GraphQLAPIId | 
| InboundMessageDelayed | InboundMessageDelayed | Sum | GraphQLAPIId | 
| InboundMessageDropped | InboundMessageDropped | Sum | GraphQLAPIId | 
| InboundMessageError | InboundMessageError | Sum | GraphQLAPIId | 
| InboundMessageFailure | InboundMessageFailure | Sum | GraphQLAPIId | 
| InboundMessageSuccess | InboundMessageSuccess | Sum | GraphQLAPIId | 
| InvalidationRequestDropped | InvalidationRequestDropped | Sum | GraphQLAPIId | 
| InvalidationRequestError | InvalidationRequestError | Sum | GraphQLAPIId | 
| InvalidationRequestFailure | InvalidationRequestFailure | Sum | GraphQLAPIId | 
| InvalidationRequestSuccess | InvalidationRequestSuccess | Sum | GraphQLAPIId | 
| InvalidationSuccess | InvalidationSuccess | Sum | GraphQLAPIId | 
| OutboundMessages | OutboundMessages | Sum | GraphQLAPIId | 
| PublishDataMessageClientError | PublishDataMessageClientError | Sum | GraphQLAPIId | 
| PublishDataMessageServerError | PublishDataMessageServerError | Sum | GraphQLAPIId | 
| PublishDataMessageSize | PublishDataMessageSize | Histogram | GraphQLAPIId | 
| PublishDataMessageSuccess | PublishDataMessageSuccess | Sum | GraphQLAPIId | 
| SubscribeClientError | SubscribeClientError | Sum | GraphQLAPIId | 
| SubscribeServerError | SubscribeServerError | Sum | GraphQLAPIId | 
| SubscribeSuccess | SubscribeSuccess | Sum | GraphQLAPIId | 
| UnsubscribeClientError | UnsubscribeClientError | Sum | GraphQLAPIId | 
| UnsubscribeServerError | UnsubscribeServerError | Sum | GraphQLAPIId | 
| UnsubscribeSuccess | UnsubscribeSuccess | Sum | GraphQLAPIId | 

## AWS/ApplicationELB
<a name="otel-enrichment-ns-aws-applicationelb"></a>

The `AWS/ApplicationELB` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/elasticloadbalancing`. All enriched instruments use Delta temporality.
+ [AWS::ElasticLoadBalancingV2::LoadBalancer](#otel-enrichment-aws-applicationelb-aws-elasticloadbalancingv2-loadbalancer)
+ [AWS::ElasticLoadBalancingV2::TargetGroup](#otel-enrichment-aws-applicationelb-aws-elasticloadbalancingv2-targetgroup)

### AWS::ElasticLoadBalancingV2::LoadBalancer
<a name="otel-enrichment-aws-applicationelb-aws-elasticloadbalancingv2-loadbalancer"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveConnectionCount | ActiveConnectionCount | Histogram | AvailabilityZone, LoadBalancer | 
| ActiveZonalShiftHostCount | ActiveZonalShiftHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| AnomalousHostCount | AnomalousHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| AppCookieNonStickinessCount | AppCookieNonStickinessCount | Sum | LoadBalancer | 
| ClientTLSNegotiationErrorCount | ClientTLSNegotiationErrorCount | Sum | AvailabilityZone, LoadBalancer | 
| ConsumedLCUs | ConsumedLCUs | Histogram | LoadBalancer | 
| DesyncMitigationMode\_NonCompliant\_Request\_Count | DesyncMitigationMode\_NonCompliant\_Request\_Count | Sum | AvailabilityZone, LoadBalancer | 
| DroppedInvalidHeaderRequestCount | DroppedInvalidHeaderRequestCount | Sum | AvailabilityZone, LoadBalancer | 
| ELBAuthError | ELBAuthError | Sum | AvailabilityZone, LoadBalancer | 
| ELBAuthFailure | ELBAuthFailure | Sum | AvailabilityZone, LoadBalancer | 
| ELBAuthLatency | ELBAuthLatency | Histogram | AvailabilityZone, LoadBalancer | 
| ELBAuthRefreshTokenSuccess | ELBAuthRefreshTokenSuccess | Sum | AvailabilityZone, LoadBalancer | 
| ELBAuthSuccess | ELBAuthSuccess | Sum | AvailabilityZone, LoadBalancer | 
| ELBAuthUserClaimsSizeExceeded | ELBAuthUserClaimsSizeExceeded | Sum | AvailabilityZone, LoadBalancer | 
| ExcessiveLowReputationPackets | ExcessiveLowReputationPackets | Sum | LoadBalancer | 
| ForwardedInvalidHeaderRequestCount | ForwardedInvalidHeaderRequestCount | Sum | AvailabilityZone, LoadBalancer | 
| GrpcRequestCount | GrpcRequestCount | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| HTTPCode\_ELB\_3XX\_Count | HTTPCode\_ELB\_3XX\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTPCode\_ELB\_4XX\_Count | HTTPCode\_ELB\_4XX\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTPCode\_ELB\_500\_Count | HTTPCode\_ELB\_500\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTPCode\_ELB\_502\_Count | HTTPCode\_ELB\_502\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTPCode\_ELB\_503\_Count | HTTPCode\_ELB\_503\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTPCode\_ELB\_504\_Count | HTTPCode\_ELB\_504\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTPCode\_ELB\_5XX\_Count | HTTPCode\_ELB\_5XX\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTPCode\_Target\_2XX\_Count | HTTPCode\_Target\_2XX\_Count | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| HTTPCode\_Target\_3XX\_Count | HTTPCode\_Target\_3XX\_Count | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| HTTPCode\_Target\_4XX\_Count | HTTPCode\_Target\_4XX\_Count | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| HTTPCode\_Target\_5XX\_Count | HTTPCode\_Target\_5XX\_Count | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| HTTP\_Fixed\_Response\_Count | HTTP\_Fixed\_Response\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTP\_Redirect\_Count | HTTP\_Redirect\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HTTP\_Redirect\_Url\_Limit\_Exceeded\_Count | HTTP\_Redirect\_Url\_Limit\_Exceeded\_Count | Sum | AvailabilityZone, LoadBalancer | 
| HealthyHostCount | HealthyHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| HealthyStateDNS | HealthyStateDNS | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| HealthyStateRouting | HealthyStateRouting | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| IPv6ProcessedBytes | IPv6ProcessedBytes | Sum | AvailabilityZone, LoadBalancer | 
| IPv6RequestCount | IPv6RequestCount | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| LambdaTargetProcessedBytes | LambdaTargetProcessedBytes | Sum | LoadBalancer | 
| LowReputationPacketsDropped | LowReputationPacketsDropped | Sum | AvailabilityZone, LoadBalancer | 
| LowReputationRequestsDenied | LowReputationRequestsDenied | Sum | AvailabilityZone, LoadBalancer | 
| MitigatedHostCount | MitigatedHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| NewConnectionCount | NewConnectionCount | Sum | AvailabilityZone, LoadBalancer | 
| NonStickyRequestCount | NonStickyRequestCount | Sum | AvailabilityZone, LoadBalancer | 
| PeakLCUs | PeakLCUs | Histogram | LoadBalancer | 
| ProcessedBytes | ProcessedBytes | Sum | AvailabilityZone, LoadBalancer | 
| RejectedConnectionCount | RejectedConnectionCount | Sum | AvailabilityZone, LoadBalancer | 
| RequestCount | RequestCount | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| RequestCountPerTarget | RequestCountPerTarget | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| ReservedLCUs | ReservedLCUs | Histogram | LoadBalancer | 
| RuleEvaluations | RuleEvaluations | Sum | LoadBalancer | 
| TargetConnectionErrorCount | TargetConnectionErrorCount | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| TargetControlActiveChannelCount | TargetControlActiveChannelCount | Histogram | AvailabilityZone, LoadBalancer | 
| TargetControlChannelErrorCount | TargetControlChannelErrorCount | Sum | AvailabilityZone, LoadBalancer | 
| TargetControlNewChannelCount | TargetControlNewChannelCount | Sum | AvailabilityZone, LoadBalancer | 
| TargetControlProcessedBytes | TargetControlProcessedBytes | Sum | AvailabilityZone, LoadBalancer | 
| TargetControlRequestCount | TargetControlRequestCount | Sum | AvailabilityZone, LoadBalancer | 
| TargetControlRequestRejectCount | TargetControlRequestRejectCount | Sum | AvailabilityZone, LoadBalancer | 
| TargetControlWorkQueueLength | TargetControlWorkQueueLength | Histogram | AvailabilityZone, LoadBalancer | 
| TargetResponseTime | TargetResponseTime | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| TargetTLSNegotiationErrorCount | TargetTLSNegotiationErrorCount | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| UnHealthyHostCount | UnHealthyHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| UnhealthyRoutingRequestCount | UnhealthyRoutingRequestCount | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| UnhealthyStateDNS | UnhealthyStateDNS | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| UnhealthyStateRouting | UnhealthyStateRouting | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 

### AWS::ElasticLoadBalancingV2::TargetGroup
<a name="otel-enrichment-aws-applicationelb-aws-elasticloadbalancingv2-targetgroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| LambdaInternalError | LambdaInternalError | Sum | TargetGroup | 
| LambdaUserError | LambdaUserError | Sum | TargetGroup | 

## AWS/Athena
<a name="otel-enrichment-ns-aws-athena"></a>

The `AWS/Athena` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/athena`. All enriched instruments use Delta temporality.
+ [AWS::Athena::CapacityReservation](#otel-enrichment-aws-athena-aws-athena-capacityreservation)
+ [AWS::Athena::WorkGroup](#otel-enrichment-aws-athena-aws-athena-workgroup)

### AWS::Athena::CapacityReservation
<a name="otel-enrichment-aws-athena-aws-athena-capacityreservation"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| DPUAllocated | DPUAllocated | Histogram | Capacity Reservation | 
| DPUConsumed | DPUConsumed | Histogram | Capacity Reservation, WorkGroup | 

### AWS::Athena::WorkGroup
<a name="otel-enrichment-aws-athena-aws-athena-workgroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| DPUCount | DPUCount | Histogram | QueryState, QueryType, WorkGroup | 
| EngineExecutionTime | EngineExecutionTime | Histogram | QueryState, QueryType, WorkGroup | 
| ProcessedBytes | ProcessedBytes | Histogram | QueryState, QueryType, WorkGroup | 
| QueryPlanningTime | QueryPlanningTime | Histogram | QueryState, QueryType, WorkGroup | 
| QueryQueueTime | QueryQueueTime | Histogram | QueryState, QueryType, WorkGroup | 
| ServicePreProcessingTime | ServicePreProcessingTime | Histogram | QueryState, QueryType, WorkGroup | 
| ServiceProcessingTime | ServiceProcessingTime | Histogram | QueryState, QueryType, WorkGroup | 
| TotalExecutionTime | TotalExecutionTime | Histogram | QueryState, QueryType, WorkGroup | 

## AWS/AutoScaling
<a name="otel-enrichment-ns-aws-autoscaling"></a>

The `AWS/AutoScaling` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/autoscaling`. All enriched instruments use Delta temporality.
+ [AWS::AutoScaling::AutoScalingGroup](#otel-enrichment-aws-autoscaling-aws-autoscaling-autoscalinggroup)

### AWS::AutoScaling::AutoScalingGroup
<a name="otel-enrichment-aws-autoscaling-aws-autoscaling-autoscalinggroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| GroupAndWarmPoolDesiredCapacity | GroupAndWarmPoolDesiredCapacity | Histogram | AutoScalingGroupName | 
| GroupAndWarmPoolTotalCapacity | GroupAndWarmPoolTotalCapacity | Histogram | AutoScalingGroupName | 
| GroupDesiredCapacity | GroupDesiredCapacity | Histogram | AutoScalingGroupName | 
| GroupInServiceCapacity | GroupInServiceCapacity | Histogram | AutoScalingGroupName | 
| GroupInServiceInstances | GroupInServiceInstances | Histogram | AutoScalingGroupName | 
| GroupMaxSize | GroupMaxSize | Histogram | AutoScalingGroupName | 
| GroupMinSize | GroupMinSize | Histogram | AutoScalingGroupName | 
| GroupPendingCapacity | GroupPendingCapacity | Histogram | AutoScalingGroupName | 
| GroupPendingInstances | GroupPendingInstances | Histogram | AutoScalingGroupName | 
| GroupStandbyCapacity | GroupStandbyCapacity | Histogram | AutoScalingGroupName | 
| GroupStandbyInstances | GroupStandbyInstances | Histogram | AutoScalingGroupName | 
| GroupTerminatingCapacity | GroupTerminatingCapacity | Histogram | AutoScalingGroupName | 
| GroupTerminatingInstances | GroupTerminatingInstances | Histogram | AutoScalingGroupName | 
| GroupTerminatingRetainedCapacity | GroupTerminatingRetainedCapacity | Histogram | AutoScalingGroupName | 
| GroupTerminatingRetainedInstances | GroupTerminatingRetainedInstances | Histogram | AutoScalingGroupName | 
| GroupTotalCapacity | GroupTotalCapacity | Histogram | AutoScalingGroupName | 
| GroupTotalInstances | GroupTotalInstances | Histogram | AutoScalingGroupName | 
| PredictiveScalingCapacityForecast | PredictiveScalingCapacityForecast | Histogram | AutoScalingGroupName, PolicyName | 
| PredictiveScalingLoadForecast | PredictiveScalingLoadForecast | Histogram | AutoScalingGroupName, PairIndex, PolicyName | 
| PredictiveScalingMetricPairCorrelation | PredictiveScalingMetricPairCorrelation | Histogram | AutoScalingGroupName, PairIndex, PolicyName | 
| WarmPoolDesiredCapacity | WarmPoolDesiredCapacity | Histogram | AutoScalingGroupName | 
| WarmPoolMinSize | WarmPoolMinSize | Histogram | AutoScalingGroupName | 
| WarmPoolPendingCapacity | WarmPoolPendingCapacity | Histogram | AutoScalingGroupName | 
| WarmPoolPendingRetainedCapacity | WarmPoolPendingRetainedCapacity | Histogram | AutoScalingGroupName | 
| WarmPoolTerminatingCapacity | WarmPoolTerminatingCapacity | Histogram | AutoScalingGroupName | 
| WarmPoolTerminatingRetainedCapacity | WarmPoolTerminatingRetainedCapacity | Histogram | AutoScalingGroupName | 
| WarmPoolTotalCapacity | WarmPoolTotalCapacity | Histogram | AutoScalingGroupName | 
| WarmPoolWarmedCapacity | WarmPoolWarmedCapacity | Histogram | AutoScalingGroupName | 

## AWS/Backup
<a name="otel-enrichment-ns-aws-backup"></a>

The `AWS/Backup` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/backup`. All enriched instruments use Delta temporality.
+ [AWS::Backup::BackupVault](#otel-enrichment-aws-backup-aws-backup-backupvault)

### AWS::Backup::BackupVault
<a name="otel-enrichment-aws-backup-aws-backup-backupvault"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| NumberOfBackupJobsCompleted | NumberOfBackupJobsCompleted | Sum | BackupVaultName, ResourceType | 
| NumberOfBackupJobsCreated | NumberOfBackupJobsCreated | Sum | BackupVaultName, ResourceType | 
| NumberOfBackupJobsExpired | NumberOfBackupJobsExpired | Sum | BackupVaultName, ResourceType | 
| NumberOfBackupJobsFailed | NumberOfBackupJobsFailed | Sum | BackupVaultName, ResourceType | 
| NumberOfBackupJobsPartial | NumberOfBackupJobsPartial | Sum | BackupVaultName, ResourceType | 
| NumberOfBackupJobsPending | NumberOfBackupJobsPending | Histogram | BackupVaultName, ResourceType | 
| NumberOfBackupJobsRunning | NumberOfBackupJobsRunning | Histogram | BackupVaultName, ResourceType | 
| NumberOfCopyJobsCompleted | NumberOfCopyJobsCompleted | Sum | BackupVaultName, ResourceType | 
| NumberOfCopyJobsCreated | NumberOfCopyJobsCreated | Sum | BackupVaultName, ResourceType | 
| NumberOfCopyJobsFailed | NumberOfCopyJobsFailed | Sum | BackupVaultName, ResourceType | 
| NumberOfCopyJobsRunning | NumberOfCopyJobsRunning | Histogram | BackupVaultName, ResourceType | 
| NumberOfRecoveryPointsCold | NumberOfRecoveryPointsCold | Histogram | BackupVaultName, ResourceType | 
| NumberOfRecoveryPointsCompleted | NumberOfRecoveryPointsCompleted | Sum | BackupVaultName, ResourceType | 
| NumberOfRecoveryPointsCreating | NumberOfRecoveryPointsCreating | Histogram | BackupVaultName, ResourceType | 
| NumberOfRecoveryPointsDeleting | NumberOfRecoveryPointsDeleting | Histogram | BackupVaultName, ResourceType | 
| NumberOfRecoveryPointsExpired | NumberOfRecoveryPointsExpired | Histogram | BackupVaultName, ResourceType | 
| NumberOfRecoveryPointsPartial | NumberOfRecoveryPointsPartial | Histogram | BackupVaultName, ResourceType | 
| NumberOfRestoreJobsCompleted | NumberOfRestoreJobsCompleted | Sum | BackupVaultName, ResourceType | 
| NumberOfRestoreJobsFailed | NumberOfRestoreJobsFailed | Sum | BackupVaultName, ResourceType | 
| NumberOfRestoreJobsPending | NumberOfRestoreJobsPending | Histogram | BackupVaultName, ResourceType | 
| NumberOfRestoreJobsRunning | NumberOfRestoreJobsRunning | Histogram | BackupVaultName, ResourceType | 

## AWS/Bedrock
<a name="otel-enrichment-ns-aws-bedrock"></a>

The `AWS/Bedrock` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/bedrock`. All enriched instruments use Delta temporality.
+ [`model`](#otel-enrichment-aws-bedrock-model)

### `model`
<a name="otel-enrichment-aws-bedrock-model"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CacheReadInputTokens | CacheReadInputTokens | Sum | ModelId | 
| CacheWriteInputTokens | CacheWriteInputTokens | Sum | ModelId | 
| EstimatedTPMQuotaUsage | EstimatedTPMQuotaUsage | Histogram | ModelId | 
| InputTokenCount | InputTokenCount | Sum | ModelId | 
| InvocationClientErrors | InvocationClientErrors | Sum | ModelId | 
| InvocationLatency | InvocationLatency | Histogram | ModelId | 
| InvocationServerErrors | InvocationServerErrors | Sum | ModelId | 
| InvocationThrottles | InvocationThrottles | Sum | ModelId | 
| Invocations | Invocations | Sum | ModelId | 
| LegacyModelInvocations | LegacyModelInvocations | Sum | ModelId | 
| OutputImageCount | OutputImageCount | Sum | BucketedStepSize, ImageSize, ModelId | 
| OutputTokenCount | OutputTokenCount | Sum | ModelId | 
| TimeToFirstToken | TimeToFirstToken | Histogram | ModelId | 

## AWS/Bedrock-AgentCore
<a name="otel-enrichment-ns-aws-bedrock-agentcore"></a>

The `AWS/Bedrock-AgentCore` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/bedrock-agentcore`. All enriched instruments use Delta temporality.
+ [AWS::BedrockAgentCore::BrowserCustom](#otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-browsercustom)
+ [AWS::BedrockAgentCore::CodeInterpreterCustom](#otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-codeinterpretercustom)
+ [AWS::BedrockAgentCore::Gateway](#otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-gateway)
+ [AWS::BedrockAgentCore::Memory](#otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-memory)
+ [AWS::BedrockAgentCore::PaymentManager](#otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-paymentmanager)
+ [AWS::BedrockAgentCore::PolicyEngine](#otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-policyengine)
+ [AWS::BedrockAgentCore::Runtime](#otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-runtime)
+ [AWS::BedrockAgentCore::WorkloadIdentity](#otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-workloadidentity)
+ [`browser`](#otel-enrichment-aws-bedrock-agentcore-browser)
+ [`code-interpreter`](#otel-enrichment-aws-bedrock-agentcore-code-interpreter)

### AWS::BedrockAgentCore::BrowserCustom
<a name="otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-browsercustom"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CPUUsed-vCPUHours | CPUUsed-vCPUHoursForBrowser | Sum | Resource, Service | 
| Duration | DurationForBrowser | Histogram | Operation, Resource | 
| Errors | ErrorsForBrowser | Sum | Operation, Resource | 
| Errors | ErrorsForBrowserByTool | Sum | Operation, Resource, ToolName | 
| Invocations | InvocationsForBrowser | Sum | Operation, Resource | 
| Invocations | InvocationsForBrowserByTool | Sum | Operation, Resource, ToolName | 
| Latency | LatencyForBrowser | Histogram | Operation, Resource | 
| Latency | LatencyForBrowserByTool | Histogram | Operation, Resource, ToolName | 
| MemoryUsed-GBHours | MemoryUsed-GBHoursForBrowser | Sum | Resource, Service | 
| SystemErrors | SystemErrorsForBrowser | Sum | Operation, Resource | 
| SystemErrors | SystemErrorsForBrowserByTool | Sum | Operation, Resource, ToolName | 
| TakeOverCount | TakeOverCountForBrowser | Sum | Operation, Resource | 
| TakeOverReleaseCount | TakeOverReleaseCountForBrowser | Sum | Operation, Resource | 
| Throttles | ThrottlesForBrowser | Sum | Operation, Resource | 
| Throttles | ThrottlesForBrowserByTool | Sum | Operation, Resource, ToolName | 
| UserErrors | UserErrorsForBrowser | Sum | Operation, Resource | 
| UserErrors | UserErrorsForBrowserByTool | Sum | Operation, Resource, ToolName | 

### AWS::BedrockAgentCore::CodeInterpreterCustom
<a name="otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-codeinterpretercustom"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CPUUsed-vCPUHours | CPUUsed-vCPUHoursForCodeInterpreter | Sum | Resource, Service | 
| Duration | DurationForCodeInterpreter | Histogram | Operation, Resource | 
| Errors | ErrorsForCodeInterpreter | Sum | Operation, Resource | 
| Errors | ErrorsForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 
| Invocations | InvocationsForCodeInterpreter | Sum | Operation, Resource | 
| Invocations | InvocationsForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 
| Latency | LatencyForCodeInterpreter | Histogram | Operation, Resource | 
| Latency | LatencyForCodeInterpreterByTool | Histogram | Operation, Resource, ToolName | 
| MemoryUsed-GBHours | MemoryUsed-GBHoursForCodeInterpreter | Sum | Resource, Service | 
| SystemErrors | SystemErrorsForCodeInterpreter | Sum | Operation, Resource | 
| SystemErrors | SystemErrorsForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 
| Throttles | ThrottlesForCodeInterpreter | Sum | Operation, Resource | 
| Throttles | ThrottlesForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 
| UserErrors | UserErrorsForCodeInterpreter | Sum | Operation, Resource | 
| UserErrors | UserErrorsForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 

### AWS::BedrockAgentCore::Gateway
<a name="otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-gateway"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AllowDecisions | AllowDecisionsForGatewayPolicy | Sum | OperationName, TargetResource | 
| DenyDecisions | DenyDecisionsForGatewayPolicy | Sum | OperationName, TargetResource | 
| DeterminingPolicies | DeterminingPoliciesForGatewayPolicy | Histogram | OperationName, TargetResource | 
| Duration | DurationForGateway | Histogram | Operation, Protocol, Resource | 
| Duration | DurationForGatewayByMethod | Histogram | Method, Operation, Protocol, Resource | 
| Duration | DurationForGatewayByTool | Histogram | Method, Name, Operation, Protocol, Resource | 
| EarliestCertificateDaysToExpiry | EarliestCertificateDaysToExpiry | Histogram | Operation, Protocol, Resource | 
| GuardrailLatency | GuardrailLatencyForGatewayPolicy | Histogram | OperationName, TargetResource | 
| InboundAuthorizationFailure | InboundAuthorizationFailureForGateway | Sum | ExceptionType, ResourceId | 
| InboundAuthorizationSuccess | InboundAuthorizationSuccessForGateway | Sum | ResourceId | 
| Invocations | InvocationsForGateway | Sum | Operation, Protocol, Resource | 
| Invocations | InvocationsForGatewayByMethod | Sum | Method, Operation, Protocol, Resource | 
| Invocations | InvocationsForGatewayByTool | Sum | Method, Name, Operation, Protocol, Resource | 
| Invocations | InvocationsForGatewayPolicy | Sum | OperationName, TargetResource | 
| Latency | LatencyForGateway | Histogram | Operation, Protocol, Resource | 
| Latency | LatencyForGatewayByMethod | Histogram | Method, Operation, Protocol, Resource | 
| Latency | LatencyForGatewayByTool | Histogram | Method, Name, Operation, Protocol, Resource | 
| Latency | LatencyForGatewayPolicy | Histogram | OperationName, TargetResource | 
| LogOnlyDecisionFlips | LogOnlyDecisionFlipsForGatewayPolicy | Sum | OperationName, TargetResource | 
| LogOnlyMatches | LogOnlyMatchesForGatewayPolicy | Sum | OperationName, TargetResource | 
| MismatchErrors | MismatchErrorsForGatewayPolicy | Sum | OperationName, TargetResource | 
| MismatchErrors | MismatchErrorsForGatewayPolicyByEnforcementMode | Sum | OperationName, PolicyEnforcementMode, TargetResource | 
| NoDeterminingPolicies | NoDeterminingPoliciesForGatewayPolicy | Sum | OperationName, TargetResource | 
| SuppressOutputs | SuppressOutputsForGatewayPolicy | Sum | OperationName, TargetResource | 
| SystemErrors | SystemErrorsForGateway | Sum | Operation, Protocol, Resource | 
| SystemErrors | SystemErrorsForGatewayByMethod | Sum | Method, Operation, Protocol, Resource | 
| SystemErrors | SystemErrorsForGatewayByTool | Sum | Method, Name, Operation, Protocol, Resource | 
| SystemErrors | SystemErrorsForGatewayPolicy | Sum | OperationName, TargetResource | 
| TargetExecutionTime | TargetExecutionTimeForGateway | Histogram | Operation, Protocol, Resource | 
| TargetExecutionTime | TargetExecutionTimeForGatewayByMethod | Histogram | Method, Operation, Protocol, Resource | 
| TargetExecutionTime | TargetExecutionTimeForGatewayByTool | Histogram | Method, Name, Operation, Protocol, Resource | 
| TargetType.API\_GATEWAY | TargetType.API\_GATEWAY | Sum | Operation, Protocol, Resource | 
| TargetType.CONNECTOR | TargetType.CONNECTOR | Sum | Operation, Protocol, Resource | 
| TargetType.LAMBDA | TargetType.LAMBDA | Sum | Operation, Protocol, Resource | 
| TargetType.MCP | TargetType.MCP | Sum | Operation, Protocol, Resource | 
| TargetType.OPENAPI | TargetType.OPENAPI | Sum | Operation, Protocol, Resource | 
| TargetType.SMITHY | TargetType.SMITHY | Sum | Operation, Protocol, Resource | 
| TemporalLatency | TemporalLatencyForGatewayPolicy | Histogram | OperationName, TargetResource | 
| Throttles | ThrottlesForGateway | Sum | Operation, Protocol, Resource | 
| Throttles | ThrottlesForGatewayByMethod | Sum | Method, Operation, Protocol, Resource | 
| Throttles | ThrottlesForGatewayByTool | Sum | Method, Name, Operation, Protocol, Resource | 
| TotalMismatchedPolicies | TotalMismatchedPoliciesForGatewayPolicy | Histogram | OperationName, TargetResource | 
| UserErrors | UserErrorsForGateway | Sum | Operation, Protocol, Resource | 
| UserErrors | UserErrorsForGatewayByMethod | Sum | Method, Operation, Protocol, Resource | 
| UserErrors | UserErrorsForGatewayByTool | Sum | Method, Name, Operation, Protocol, Resource | 
| UserErrors | UserErrorsForGatewayPolicy | Sum | OperationName, TargetResource | 
| WafBlocks | WafBlocks | Sum | Operation, Protocol, Resource | 
| WafFailCloses | WafFailCloses | Sum | Operation, Protocol, Resource | 
| WafFailOpens | WafFailOpens | Sum | Operation, Protocol, Resource | 

### AWS::BedrockAgentCore::Memory
<a name="otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-memory"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CreationCount | CreationCountForMemory | Sum | ItemType, Resource | 
| Errors | ErrorsForMemory | Sum | Operation, Resource | 
| FailedExtraction | FailedExtractionForMemoryByStrategy | Sum | Operation, Resource, StrategyId, StrategyType | 
| InputTokenUsage | InputTokenUsageForMemory | Sum | Operation, Resource | 
| InputTokenUsage | InputTokenUsageForMemoryByStrategy | Sum | Operation, Resource, StrategyId, StrategyType | 
| InputTokenUsage | InputTokenUsageForMemoryByStrategyType | Sum | Operation, Resource, StrategyType | 
| Invocations | InvocationsForMemory | Sum | Operation, Resource | 
| Invocations | InvocationsForMemoryByStrategy | Sum | Operation, Resource, StrategyId, StrategyType | 
| Latency | LatencyForMemory | Histogram | Operation, Resource | 
| Latency | LatencyForMemoryByStrategy | Histogram | Operation, Resource, StrategyId, StrategyType | 
| NamespaceResolutionFailure | NamespaceResolutionFailureForMemoryByStrategy | Sum | Operation, Resource, StrategyId, StrategyType | 
| OutputTokenUsage | OutputTokenUsageForMemory | Sum | Operation, Resource | 
| OutputTokenUsage | OutputTokenUsageForMemoryByStrategy | Sum | Operation, Resource, StrategyId, StrategyType | 
| OutputTokenUsage | OutputTokenUsageForMemoryByStrategyType | Sum | Operation, Resource, StrategyType | 
| StreamPublishingFailure | StreamPublishingFailureForMemory | Sum | Operation, Resource | 
| StreamPublishingSuccess | StreamPublishingSuccessForMemory | Sum | Operation, Resource | 
| StreamUserError | StreamUserErrorForMemory | Sum | Operation, Resource | 
| SystemErrors | SystemErrorsForMemory | Sum | Operation, Resource | 
| SystemErrors | SystemErrorsForMemoryByStrategy | Sum | Operation, Resource, StrategyId, StrategyType | 
| Throttles | ThrottlesForMemory | Sum | Operation, Resource | 
| TokenCount | TokenCountForMemory | Sum | Operation, Resource | 
| TokenCount | TokenCountForMemoryByStrategy | Sum | Operation, Resource, StrategyId, StrategyType | 
| UserErrors | UserErrorsForMemory | Sum | Operation, Resource | 
| UserErrors | UserErrorsForMemoryByStrategy | Sum | Operation, Resource, StrategyId, StrategyType | 

### AWS::BedrockAgentCore::PaymentManager
<a name="otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-paymentmanager"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BuyerApprovalCount | BuyerApprovalCountForPaymentManager | Sum | AgentName, BuyerApprovalStatus, CaptureStrategy, Operation, PaymentConnectorId, PaymentManagerId | 
| OperationFailure | OperationFailureForPaymentManagerByAgent | Sum | AgentName, Operation, PaymentManagerId | 
| OperationFailure | OperationFailureForPaymentManagerByConnector | Sum | AgentName, Operation, PaymentConnectorId, PaymentManagerId | 
| OperationLatency | OperationLatencyForPaymentManagerByAgent | Histogram | AgentName, Operation, PaymentManagerId | 
| OperationLatency | OperationLatencyForPaymentManagerByConnector | Histogram | AgentName, Operation, PaymentConnectorId, PaymentManagerId | 
| OperationSuccess | OperationSuccessForPaymentManagerByAgent | Sum | AgentName, Operation, PaymentManagerId | 
| OperationSuccess | OperationSuccessForPaymentManagerByConnector | Sum | AgentName, Operation, PaymentConnectorId, PaymentManagerId | 
| PaymentIntentCount | PaymentIntentCountForPaymentManager | Sum | AgentName, CaptureStrategy, ConnectorType, Operation, PaymentConnectorId, PaymentIntentStatus, PaymentManagerId | 
| SpendAmount | SpendAmountForPaymentManager | Sum | AgentName, Currency, Operation, PaymentConnectorId, PaymentManagerId | 
| Throttles | ThrottlesForPaymentManagerByAgent | Sum | AgentName, Operation, PaymentManagerId | 
| TransactionCount | TransactionCountForPaymentManager | Sum | AgentName, CaptureStrategy, ConnectorType, Operation, PaymentConnectorId, PaymentManagerId | 
| UserErrors | UserErrorsForPaymentManagerByAgent | Sum | AgentName, Operation, PaymentManagerId | 
| UserErrors | UserErrorsForPaymentManagerByConnector | Sum | AgentName, Operation, PaymentConnectorId, PaymentManagerId | 

### AWS::BedrockAgentCore::PolicyEngine
<a name="otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-policyengine"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AllowDecisions | AllowDecisionsForPolicyEngine | Sum | OperationName, PolicyEngine | 
| AllowDecisions | AllowDecisionsForPolicyEngineByMode | Sum | Mode, OperationName, PolicyEngine | 
| ConfidenceScore | ConfidenceScoreForPolicyEngineByEnforcementMode | Histogram | OperationName, PolicyEnforcementMode, PolicyEngine | 
| ConfidenceThreshold | ConfidenceThresholdForPolicyEngineByEnforcementMode | Histogram | OperationName, PolicyEnforcementMode, PolicyEngine | 
| DenyDecisions | DenyDecisionsForPolicyEngine | Sum | OperationName, PolicyEngine | 
| DenyDecisions | DenyDecisionsForPolicyEngineByMode | Sum | Mode, OperationName, PolicyEngine | 
| DeterminingPolicies | DeterminingPoliciesForPolicyEngine | Histogram | OperationName, PolicyEngine | 
| LogOnlyDecisionFlips | LogOnlyDecisionFlipsForPolicyEngine | Sum | OperationName, PolicyEngine | 
| LogOnlyMatches | LogOnlyMatchesForPolicyEngine | Sum | OperationName, PolicyEngine | 
| NoDeterminingPolicies | NoDeterminingPoliciesForPolicyEngine | Sum | OperationName, PolicyEngine | 
| SuppressOutputs | SuppressOutputsForPolicyEngine | Sum | OperationName, PolicyEngine | 
| TotalMismatchedPolicies | TotalMismatchedPoliciesForPolicyEngine | Histogram | OperationName, PolicyEngine | 

### AWS::BedrockAgentCore::Runtime
<a name="otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-runtime"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveStreamingConnections | ActiveStreamingConnectionsForRuntime | Histogram | Operation, Resource | 
| CPUUsed-vCPUHours | CPUUsed-vCPUHoursForRuntime | Sum | Resource, Service | 
| CPUUsed-vCPUHours | CPUUsed-vCPUHoursForRuntimeByEndpoint | Sum | Name, Resource, Service | 
| Errors | ErrorsForRuntime | Sum | Operation, Resource | 
| Errors | ErrorsForRuntimeByComputeType | Sum | ComputeType, Name, Operation, Resource | 
| Errors | ErrorsForRuntimeByEndpoint | Sum | Name, Operation, Resource | 
| InboundAuthorizationFailure | InboundAuthorizationFailureForRuntime | Sum | ExceptionType, ResourceId | 
| InboundAuthorizationSuccess | InboundAuthorizationSuccessForRuntime | Sum | ResourceId | 
| InboundStreamingBytesProcessed | InboundStreamingBytesProcessedForRuntime | Sum | Operation, Resource | 
| Invocations | InvocationsForRuntime | Sum | Operation, Resource | 
| Invocations | InvocationsForRuntimeByComputeType | Sum | ComputeType, Name, Operation, Resource | 
| Invocations | InvocationsForRuntimeByEndpoint | Sum | Name, Operation, Resource | 
| Latency | LatencyForRuntime | Histogram | Operation, Resource | 
| Latency | LatencyForRuntimeByComputeType | Histogram | ComputeType, Name, Operation, Resource | 
| Latency | LatencyForRuntimeByEndpoint | Histogram | Name, Operation, Resource | 
| MemoryUsed-GBHours | MemoryUsed-GBHoursForRuntime | Sum | Resource, Service | 
| MemoryUsed-GBHours | MemoryUsed-GBHoursForRuntimeByEndpoint | Sum | Name, Resource, Service | 
| OutboundStreamingBytesProcessed | OutboundStreamingBytesProcessedForRuntime | Sum | Operation, Resource | 
| OverheadLatency | OverheadLatencyForRuntime | Histogram | Operation, Resource | 
| OverheadLatency | OverheadLatencyForRuntimeByEndpoint | Histogram | Name, Operation, Resource | 
| Sessions | SessionsForRuntime | Sum | Operation, Resource | 
| Sessions | SessionsForRuntimeByComputeType | Sum | ComputeType, Name, Operation, Resource | 
| Sessions | SessionsForRuntimeByEndpoint | Sum | Name, Operation, Resource | 
| SystemErrors | SystemErrorsForRuntime | Sum | Operation, Resource | 
| SystemErrors | SystemErrorsForRuntimeByComputeType | Sum | ComputeType, Name, Operation, Resource | 
| SystemErrors | SystemErrorsForRuntimeByEndpoint | Sum | Name, Operation, Resource | 
| Throttles | ThrottlesForRuntime | Sum | Operation, Resource | 
| Throttles | ThrottlesForRuntimeByComputeType | Sum | ComputeType, Name, Operation, Resource | 
| Throttles | ThrottlesForRuntimeByEndpoint | Sum | Name, Operation, Resource | 
| UserErrors | UserErrorsForRuntime | Sum | Operation, Resource | 
| UserErrors | UserErrorsForRuntimeByComputeType | Sum | ComputeType, Name, Operation, Resource | 
| UserErrors | UserErrorsForRuntimeByEndpoint | Sum | Name, Operation, Resource | 

### AWS::BedrockAgentCore::WorkloadIdentity
<a name="otel-enrichment-aws-bedrock-agentcore-aws-bedrockagentcore-workloadidentity"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ApiKeyFetchFailures | ApiKeyFetchFailures | Sum | ExceptionType, ProviderName, TokenVault, WorkloadIdentity, WorkloadIdentityDirectory | 
| ApiKeyFetchSuccess | ApiKeyFetchSuccess | Sum | ProviderName, TokenVault, WorkloadIdentity, WorkloadIdentityDirectory | 
| ApiKeyFetchThrottles | ApiKeyFetchThrottles | Sum | ProviderName, TokenVault, WorkloadIdentity, WorkloadIdentityDirectory | 
| PaymentTokenFetchFailures | PaymentTokenFetchFailures | Sum | ExceptionType, ProviderName, TokenVault, WorkloadIdentity, WorkloadIdentityDirectory | 
| PaymentTokenFetchSuccess | PaymentTokenFetchSuccess | Sum | ProviderName, TokenVault, WorkloadIdentity, WorkloadIdentityDirectory | 
| PaymentTokenFetchThrottles | PaymentTokenFetchThrottles | Sum | ProviderName, TokenVault, WorkloadIdentity, WorkloadIdentityDirectory | 
| ResourceAccessTokenFetchFailures | ResourceAccessTokenFetchFailures | Sum | ExceptionType, ProviderName, TokenVault, Type, WorkloadIdentity, WorkloadIdentityDirectory | 
| ResourceAccessTokenFetchSuccess | ResourceAccessTokenFetchSuccess | Sum | ProviderName, TokenVault, Type, WorkloadIdentity, WorkloadIdentityDirectory | 
| ResourceAccessTokenFetchThrottles | ResourceAccessTokenFetchThrottles | Sum | ProviderName, TokenVault, Type, WorkloadIdentity, WorkloadIdentityDirectory | 
| WorkloadAccessTokenFetchFailures | WorkloadAccessTokenFetchFailures | Sum | ExceptionType, WorkloadIdentity, WorkloadIdentityDirectory | 
| WorkloadAccessTokenFetchSuccess | WorkloadAccessTokenFetchSuccess | Sum | WorkloadIdentity, WorkloadIdentityDirectory | 
| WorkloadAccessTokenFetchThrottles | WorkloadAccessTokenFetchThrottles | Sum | WorkloadIdentity, WorkloadIdentityDirectory | 

### `browser`
<a name="otel-enrichment-aws-bedrock-agentcore-browser"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CPUUsed-vCPUHours | CPUUsed-vCPUHoursForBrowser | Sum | Resource, Service | 
| Duration | DurationForBrowser | Histogram | Operation, Resource | 
| Errors | ErrorsForBrowser | Sum | Operation, Resource | 
| Errors | ErrorsForBrowserByTool | Sum | Operation, Resource, ToolName | 
| Invocations | InvocationsForBrowser | Sum | Operation, Resource | 
| Invocations | InvocationsForBrowserByTool | Sum | Operation, Resource, ToolName | 
| Latency | LatencyForBrowser | Histogram | Operation, Resource | 
| Latency | LatencyForBrowserByTool | Histogram | Operation, Resource, ToolName | 
| MemoryUsed-GBHours | MemoryUsed-GBHoursForBrowser | Sum | Resource, Service | 
| SystemErrors | SystemErrorsForBrowser | Sum | Operation, Resource | 
| SystemErrors | SystemErrorsForBrowserByTool | Sum | Operation, Resource, ToolName | 
| TakeOverCount | TakeOverCountForBrowser | Sum | Operation, Resource | 
| TakeOverReleaseCount | TakeOverReleaseCountForBrowser | Sum | Operation, Resource | 
| Throttles | ThrottlesForBrowser | Sum | Operation, Resource | 
| Throttles | ThrottlesForBrowserByTool | Sum | Operation, Resource, ToolName | 
| UserErrors | UserErrorsForBrowser | Sum | Operation, Resource | 
| UserErrors | UserErrorsForBrowserByTool | Sum | Operation, Resource, ToolName | 

### `code-interpreter`
<a name="otel-enrichment-aws-bedrock-agentcore-code-interpreter"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CPUUsed-vCPUHours | CPUUsed-vCPUHoursForCodeInterpreter | Sum | Resource, Service | 
| Duration | DurationForCodeInterpreter | Histogram | Operation, Resource | 
| Errors | ErrorsForCodeInterpreter | Sum | Operation, Resource | 
| Errors | ErrorsForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 
| Invocations | InvocationsForCodeInterpreter | Sum | Operation, Resource | 
| Invocations | InvocationsForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 
| Latency | LatencyForCodeInterpreter | Histogram | Operation, Resource | 
| Latency | LatencyForCodeInterpreterByTool | Histogram | Operation, Resource, ToolName | 
| MemoryUsed-GBHours | MemoryUsed-GBHoursForCodeInterpreter | Sum | Resource, Service | 
| SystemErrors | SystemErrorsForCodeInterpreter | Sum | Operation, Resource | 
| SystemErrors | SystemErrorsForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 
| Throttles | ThrottlesForCodeInterpreter | Sum | Operation, Resource | 
| Throttles | ThrottlesForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 
| UserErrors | UserErrorsForCodeInterpreter | Sum | Operation, Resource | 
| UserErrors | UserErrorsForCodeInterpreterByTool | Sum | Operation, Resource, ToolName | 

## AWS/Bedrock/KnowledgeBases
<a name="otel-enrichment-ns-aws-bedrock-knowledgebases"></a>

The `AWS/Bedrock/KnowledgeBases` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/bedrock`. All enriched instruments use Delta temporality.
+ [AWS::Bedrock::KnowledgeBase](#otel-enrichment-aws-bedrock-knowledgebases-aws-bedrock-knowledgebase)

### AWS::Bedrock::KnowledgeBase
<a name="otel-enrichment-aws-bedrock-knowledgebases-aws-bedrock-knowledgebase"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ClientErrors | ClientErrorsForKnowledgeBase | Sum | KnowledgeBaseId, Operation | 
| Invocations | InvocationsForKnowledgeBase | Sum | KnowledgeBaseId, Operation | 
| ServerErrors | ServerErrorsForKnowledgeBase | Sum | KnowledgeBaseId, Operation | 
| Throttles | ThrottlesForKnowledgeBase | Sum | KnowledgeBaseId, Operation | 

## AWS/BedrockMantle
<a name="otel-enrichment-ns-aws-bedrockmantle"></a>

The `AWS/BedrockMantle` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/bedrock-mantle`. All enriched instruments use Delta temporality.
+ [AWS::BedrockMantle::Project](#otel-enrichment-aws-bedrockmantle-aws-bedrockmantle-project)

### AWS::BedrockMantle::Project
<a name="otel-enrichment-aws-bedrockmantle-aws-bedrockmantle-project"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| InferenceClientErrors | InferenceClientErrors | Sum | Model, Project | 
| Inferences | Inferences | Sum | Model, Project | 
| InputTokens | InputTokens | Histogram | Model, Project | 
| OutputTokens | OutputTokens | Histogram | Model, Project | 
| TotalInputTokens | TotalInputTokens | Sum | Project | 
| TotalOutputTokens | TotalOutputTokens | Sum | Project | 

## AWS/ClientVPN
<a name="otel-enrichment-ns-aws-clientvpn"></a>

The `AWS/ClientVPN` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::ClientVpnEndpoint](#otel-enrichment-aws-clientvpn-aws-ec2-clientvpnendpoint)

### AWS::EC2::ClientVpnEndpoint
<a name="otel-enrichment-aws-clientvpn-aws-ec2-clientvpnendpoint"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveConnectionsCount | ActiveConnectionsCount | Histogram | Endpoint | 
| AuthenticationFailures | AuthenticationFailures | Sum | Endpoint | 
| ClientConnectHandlerDeniedConnections | ClientConnectHandlerDeniedConnections | Sum | Endpoint | 
| ClientConnectHandlerFailedServiceErrors | ClientConnectHandlerFailedServiceErrors | Sum | Endpoint | 
| ClientConnectHandlerInvalidResponses | ClientConnectHandlerInvalidResponses | Sum | Endpoint | 
| ClientConnectHandlerOtherExecutionErrors | ClientConnectHandlerOtherExecutionErrors | Sum | Endpoint | 
| ClientConnectHandlerThrottlingErrors | ClientConnectHandlerThrottlingErrors | Sum | Endpoint | 
| ClientConnectHandlerTimeouts | ClientConnectHandlerTimeouts | Sum | Endpoint | 
| CrlDaysToExpiry | CrlDaysToExpiry | Histogram | Endpoint | 
| EgressBytes | EgressBytes | Sum | Endpoint | 
| EgressPackets | EgressPackets | Sum | Endpoint | 
| IngressBytes | IngressBytes | Sum | Endpoint | 
| IngressPackets | IngressPackets | Sum | Endpoint | 
| SelfServicePortalClientConfigurationDownloads | SelfServicePortalClientConfigurationDownloads | Sum | Endpoint | 
| ZeroHealthItemsCount | ZeroHealthItemsCount | Histogram | Endpoint | 

## AWS/CloudFront
<a name="otel-enrichment-ns-aws-cloudfront"></a>

The `AWS/CloudFront` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/cloudfront`. All enriched instruments use Delta temporality.
+ [AWS::CloudFront::Distribution](#otel-enrichment-aws-cloudfront-aws-cloudfront-distribution)
+ [AWS::CloudFront::Function](#otel-enrichment-aws-cloudfront-aws-cloudfront-function)

### AWS::CloudFront::Distribution
<a name="otel-enrichment-aws-cloudfront-aws-cloudfront-distribution"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 401ErrorRate | 401ErrorRate | Histogram | DistributionId, Region | 
| 403ErrorRate | 403ErrorRate | Histogram | DistributionId, Region | 
| 404ErrorRate | 404ErrorRate | Histogram | DistributionId, Region | 
| 4xxErrorRate | 4xxErrorRate | Histogram | DistributionId, Region | 
| 502ErrorRate | 502ErrorRate | Histogram | DistributionId, Region | 
| 503ErrorRate | 503ErrorRate | Histogram | DistributionId, Region | 
| 504ErrorRate | 504ErrorRate | Histogram | DistributionId, Region | 
| 5xxErrorRate | 5xxErrorRate | Histogram | DistributionId, Region | 
| BytesDownloaded | BytesDownloaded | Sum | DistributionId, Region | 
| BytesUploaded | BytesUploaded | Sum | DistributionId, Region | 
| CacheHitRate | CacheHitRate | Histogram | DistributionId, Region | 
| LambdaExecutionError | LambdaExecutionError | Sum | DistributionId, Region | 
| LambdaLimitExceededError | LambdaLimitExceededError | Sum | DistributionId, Region | 
| LambdaValidationError | LambdaValidationError | Sum | DistributionId, Region | 
| OriginLatency | OriginLatency | Histogram | DistributionId, Region | 
| Requests | Requests | Sum | DistributionId, Region | 
| TotalErrorRate | TotalErrorRate | Histogram | DistributionId, Region | 

### AWS::CloudFront::Function
<a name="otel-enrichment-aws-cloudfront-aws-cloudfront-function"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| FunctionComputeUtilization | FunctionComputeUtilization | Histogram | DistributionId, FunctionName, Region | 
| FunctionExecutionErrors | FunctionExecutionErrors | Sum | DistributionId, FunctionName, Region | 
| FunctionInvocations | FunctionInvocations | Sum | DistributionId, FunctionName, Region | 
| FunctionThrottles | FunctionThrottles | Sum | DistributionId, FunctionName, Region | 
| FunctionValidationErrors | FunctionValidationErrors | Sum | DistributionId, FunctionName, Region | 
| KvsReadErrors | KvsReadErrors | Sum | DistributionId, FunctionName, Region | 
| KvsReadRequests | KvsReadRequests | Sum | DistributionId, FunctionName, Region | 

## AWS/CloudHSM
<a name="otel-enrichment-ns-aws-cloudhsm"></a>

The `AWS/CloudHSM` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/cloudhsm`. All enriched instruments use Delta temporality.
+ [AWS::CloudHSM::Cluster](#otel-enrichment-aws-cloudhsm-aws-cloudhsm-cluster)

### AWS::CloudHSM::Cluster
<a name="otel-enrichment-aws-cloudhsm-aws-cloudhsm-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| HsmKeysSessionOccupied | HsmKeysSessionOccupied | Histogram | ClusterId, HsmId | 
| HsmKeysTokenOccupied | HsmKeysTokenOccupied | Histogram | ClusterId, HsmId | 
| HsmSessionCount | HsmSessionCount | Histogram | ClusterId, HsmId | 
| HsmSslCtxsOccupied | HsmSslCtxsOccupied | Histogram | ClusterId, HsmId | 
| HsmTemperature | HsmTemperature | Histogram | ClusterId, HsmId | 
| HsmUnhealthy | HsmUnhealthy | Histogram | ClusterId, HsmId | 
| HsmUsersAvailable | HsmUsersAvailable | Histogram | ClusterId, HsmId | 
| HsmUsersMax | HsmUsersMax | Histogram | ClusterId, HsmId | 
| InterfaceEth2OctetsInput | InterfaceEth2OctetsInput | Histogram | ClusterId, HsmId | 
| InterfaceEth2OctetsOutput | InterfaceEth2OctetsOutput | Histogram | ClusterId, HsmId | 

## AWS/CloudWatch/MetricStreams
<a name="otel-enrichment-ns-aws-cloudwatch-metricstreams"></a>

The `AWS/CloudWatch/MetricStreams` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/cloudwatch`. All enriched instruments use Delta temporality.
+ [AWS::CloudWatch::MetricStream](#otel-enrichment-aws-cloudwatch-metricstreams-aws-cloudwatch-metricstream)

### AWS::CloudWatch::MetricStream
<a name="otel-enrichment-aws-cloudwatch-metricstreams-aws-cloudwatch-metricstream"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| MetricUpdate | MetricUpdate | Sum | MetricStreamName | 
| PublishErrorRate | PublishErrorRate | Histogram | MetricStreamName | 
| TotalMetricUpdate | TotalMetricUpdate | Sum | MetricStreamName | 

## AWS/CodeGuruProfiler
<a name="otel-enrichment-ns-aws-codeguruprofiler"></a>

The `AWS/CodeGuruProfiler` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/codeguru-profiler`. All enriched instruments use Delta temporality.
+ [AWS::CodeGuruProfiler::ProfilingGroup](#otel-enrichment-aws-codeguruprofiler-aws-codeguruprofiler-profilinggroup)

### AWS::CodeGuruProfiler::ProfilingGroup
<a name="otel-enrichment-aws-codeguruprofiler-aws-codeguruprofiler-profilinggroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| Recommendations | Recommendations | Histogram | ProfilingGroupName | 

## AWS/Cognito
<a name="otel-enrichment-ns-aws-cognito"></a>

The `AWS/Cognito` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/cognito-idp`. All enriched instruments use Delta temporality.
+ [AWS::Cognito::UserPool](#otel-enrichment-aws-cognito-aws-cognito-userpool)

### AWS::Cognito::UserPool
<a name="otel-enrichment-aws-cognito-aws-cognito-userpool"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AccountTakeoverRisk | AccountTakeoverRisk | Sum | Operation, RiskLevel, UserPoolId | 
| CompromisedCredentialRisk | CompromisedCredentialRisk | Sum | Operation, RiskLevel, UserPoolId | 
| FederationSuccesses | FederationSuccesses | Sum | IdentityProvider, UserPool, UserPoolClient | 
| FederationThrottles | FederationThrottles | Sum | IdentityProvider, UserPool, UserPoolClient | 
| NoRisk | NoRisk | Sum | Operation, UserPoolId | 
| OverrideBlock | OverrideBlock | Sum | Operation, RiskLevel, UserPoolId | 
| Risk | Risk | Sum | Operation, UserPoolId | 
| SignInSuccesses | SignInSuccesses | Sum | UserPool, UserPoolClient | 
| SignInThrottles | SignInThrottles | Sum | UserPool, UserPoolClient | 
| SignUpSuccesses | SignUpSuccesses | Sum | UserPool, UserPoolClient | 
| SignUpThrottles | SignUpThrottles | Sum | UserPool, UserPoolClient | 
| TokenRefreshSuccesses | TokenRefreshSuccesses | Sum | UserPool, UserPoolClient | 
| TokenRefreshThrottles | TokenRefreshThrottles | Sum | UserPool, UserPoolClient | 

## AWS/Connect
<a name="otel-enrichment-ns-aws-connect"></a>

The `AWS/Connect` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/connect`. All enriched instruments use Delta temporality.
+ [AWS::Connect::Instance](#otel-enrichment-aws-connect-aws-connect-instance)
+ [`contact`](#otel-enrichment-aws-connect-contact)

### AWS::Connect::Instance
<a name="otel-enrichment-aws-connect-aws-connect-instance"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CallRecordingUploadError | CallRecordingUploadError | Sum | InstanceId, MetricGroup | 
| CallsBreachingConcurrencyQuota | CallsBreachingConcurrencyQuota | Sum | InstanceId, MetricGroup | 
| CallsPerInterval | CallsPerInterval | Sum | InstanceId, MetricGroup | 
| ChatsBreachingActiveChatQuota | ChatsBreachingActiveChatQuota | Sum | InstanceId, MetricGroup | 
| ConcurrentActiveChats | ConcurrentActiveChats | Histogram | InstanceId, MetricGroup | 
| ConcurrentActiveChatsPercentage | ConcurrentActiveChatsPercentage | Histogram | InstanceId, MetricGroup | 
| ConcurrentCalls | ConcurrentCalls | Histogram | InstanceId, MetricGroup | 
| ConcurrentCallsPercentage | ConcurrentCallsPercentage | Histogram | InstanceId, MetricGroup | 
| ConcurrentTasks | ConcurrentTasks | Histogram | InstanceId, MetricGroup | 
| ConcurrentTasksPercentage | ConcurrentTasksPercentage | Histogram | InstanceId, MetricGroup | 
| ContactFlowErrors | ContactFlowErrors | Sum | ContactFlowName, InstanceId, MetricGroup | 
| LongestQueueWaitTime | LongestQueueWaitTime | Histogram | InstanceId, MetricGroup, QueueName | 
| MisconfiguredPhoneNumbers | MisconfiguredPhoneNumbers | Sum | InstanceId, MetricGroup | 
| MissedCalls | MissedCalls | Sum | InstanceId, MetricGroup | 
| PublicSigningKeyUsage | PublicSigningKeyUsage | Sum | InstanceId, SigningKeyId | 
| QueueCapacityExceededError | QueueCapacityExceededError | Sum | InstanceId, MetricGroup, QueueName | 
| QueueSize | QueueSize | Histogram | InstanceId, MetricGroup, QueueName | 
| SuccessfulChatsPerInterval | SuccessfulChatsPerInterval | Sum | InstanceId, MetricGroup | 
| TasksBreachingConcurrencyQuota | TasksBreachingConcurrencyQuota | Sum | InstanceId, MetricGroup | 
| ThrottledCalls | ThrottledCalls | Sum | InstanceId, MetricGroup | 
| ToInstancePacketLossRate | ToInstancePacketLossRate | Histogram | Instance ID, Participant, Stream Type, Type of Connection | 

### `contact`
<a name="otel-enrichment-aws-connect-contact"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| TasksExpired | TasksExpired | Sum | ContactId, InstanceId, MetricGroup | 
| TasksExpiryWarningReached | TasksExpiryWarningReached | Sum | ContactId, InstanceId, MetricGroup | 

## AWS/DAX
<a name="otel-enrichment-ns-aws-dax"></a>

The `AWS/DAX` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/dax`. All enriched instruments use Delta temporality.
+ [AWS::DAX::Cluster](#otel-enrichment-aws-dax-aws-dax-cluster)

### AWS::DAX::Cluster
<a name="otel-enrichment-aws-dax-aws-dax-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BaselineNetworkBytesInUtilization | BaselineNetworkBytesInUtilization | Histogram | ClusterId, NodeId | 
| BaselineNetworkBytesOutUtilization | BaselineNetworkBytesOutUtilization | Histogram | ClusterId, NodeId | 
| BatchGetItemRequestCount | BatchGetItemRequestCount | Sum | ClusterId, NodeId | 
| BatchWriteItemRequestCount | BatchWriteItemRequestCount | Sum | ClusterId, NodeId | 
| CPUCreditBalance | CPUCreditBalance | Histogram | ClusterId, NodeId | 
| CPUCreditUsage | CPUCreditUsage | Histogram | ClusterId, NodeId | 
| CPUSurplusCreditBalance | CPUSurplusCreditBalance | Histogram | ClusterId, NodeId | 
| CPUSurplusCreditsCharged | CPUSurplusCreditsCharged | Sum | ClusterId, NodeId | 
| CPUUtilization | CPUUtilization | Histogram | ClusterId, NodeId | 
| CacheMemoryUtilization | CacheMemoryUtilization | Histogram | ClusterId, NodeId | 
| ClientConnections | ClientConnections | Histogram | ClusterId, NodeId | 
| DeleteItemRequestCount | DeleteItemRequestCount | Sum | ClusterId, NodeId | 
| ErrorRequestCount | ErrorRequestCount | Sum | ClusterId, NodeId | 
| EstimatedDbSize | EstimatedDbSize | Histogram | ClusterId, NodeId | 
| EvictedSize | EvictedSize | Histogram | ClusterId, NodeId | 
| FailedRequestCount | FailedRequestCount | Sum | ClusterId, NodeId | 
| FaultRequestCount | FaultRequestCount | Sum | ClusterId, NodeId | 
| GetItemRequestCount | GetItemRequestCount | Sum | ClusterId, NodeId | 
| ItemCacheHits | ItemCacheHits | Sum | ClusterId, NodeId | 
| ItemCacheMisses | ItemCacheMisses | Sum | ClusterId, NodeId | 
| NetworkBytesIn | NetworkBytesIn | Sum | ClusterId, NodeId | 
| NetworkBytesOut | NetworkBytesOut | Sum | ClusterId, NodeId | 
| NetworkMaxBytesIn | NetworkMaxBytesIn | Histogram | ClusterId, NodeId | 
| NetworkMaxBytesOut | NetworkMaxBytesOut | Histogram | ClusterId, NodeId | 
| NetworkMaxPacketsIn | NetworkMaxPacketsIn | Histogram | ClusterId, NodeId | 
| NetworkMaxPacketsOut | NetworkMaxPacketsOut | Histogram | ClusterId, NodeId | 
| NetworkPacketsIn | NetworkPacketsIn | Sum | ClusterId, NodeId | 
| NetworkPacketsOut | NetworkPacketsOut | Sum | ClusterId, NodeId | 
| PutItemRequestCount | PutItemRequestCount | Sum | ClusterId, NodeId | 
| QueryCacheHits | QueryCacheHits | Sum | ClusterId, NodeId | 
| QueryCacheMisses | QueryCacheMisses | Sum | ClusterId, NodeId | 
| QueryRequestCount | QueryRequestCount | Sum | ClusterId, NodeId | 
| ScanCacheHits | ScanCacheHits | Sum | ClusterId, NodeId | 
| ScanCacheMisses | ScanCacheMisses | Sum | ClusterId, NodeId | 
| ScanRequestCount | ScanRequestCount | Sum | ClusterId, NodeId | 
| ThrottledRequestCount | ThrottledRequestCount | Sum | ClusterId, NodeId | 
| TotalRequestCount | TotalRequestCount | Sum | ClusterId, NodeId | 
| TransactGetItemsCount | TransactGetItemsCount | Sum | ClusterId, NodeId | 
| TransactWriteItemsCount | TransactWriteItemsCount | Sum | ClusterId, NodeId | 
| UpdateItemRequestCount | UpdateItemRequestCount | Sum | ClusterId, NodeId | 

## AWS/DX
<a name="otel-enrichment-ns-aws-dx"></a>

The `AWS/DX` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/directconnect`. All enriched instruments use Delta temporality.
+ [AWS::DirectConnect::VirtualInterface](#otel-enrichment-aws-dx-aws-directconnect-virtualinterface)
+ [`dxcon`](#otel-enrichment-aws-dx-dxcon)

### AWS::DirectConnect::VirtualInterface
<a name="otel-enrichment-aws-dx-aws-directconnect-virtualinterface"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| VirtualInterfaceBgpPrefixesAccepted | VirtualInterfaceBgpPrefixesAccepted | Histogram | ConnectionId, IpAddressFamily, VirtualInterfaceId | 
| VirtualInterfaceBgpPrefixesAdvertised | VirtualInterfaceBgpPrefixesAdvertised | Histogram | ConnectionId, IpAddressFamily, VirtualInterfaceId | 
| VirtualInterfaceBgpStatus | VirtualInterfaceBgpStatus | Histogram | ConnectionId, IpAddressFamily, VirtualInterfaceId | 
| VirtualInterfaceBpsEgress | VirtualInterfaceBpsEgress | Histogram | ConnectionId, VirtualInterfaceId | 
| VirtualInterfaceBpsIngress | VirtualInterfaceBpsIngress | Histogram | ConnectionId, VirtualInterfaceId | 
| VirtualInterfacePpsEgress | VirtualInterfacePpsEgress | Histogram | ConnectionId, VirtualInterfaceId | 
| VirtualInterfacePpsIngress | VirtualInterfacePpsIngress | Histogram | ConnectionId, VirtualInterfaceId | 

### `dxcon`
<a name="otel-enrichment-aws-dx-dxcon"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ConnectionBpsEgress | ConnectionBpsEgress | Histogram | ConnectionId | 
| ConnectionBpsIngress | ConnectionBpsIngress | Histogram | ConnectionId | 
| ConnectionCRCErrorCount | ConnectionCRCErrorCount | Sum | ConnectionId | 
| ConnectionEncryptionState | ConnectionEncryptionState | Histogram | ConnectionId | 
| ConnectionErrorCount | ConnectionErrorCount | Sum | ConnectionId | 
| ConnectionLightLevelRx | ConnectionLightLevelRx | Histogram | ConnectionId, OpticalLaneNumber | 
| ConnectionLightLevelTx | ConnectionLightLevelTx | Histogram | ConnectionId, OpticalLaneNumber | 
| ConnectionPpsEgress | ConnectionPpsEgress | Histogram | ConnectionId | 
| ConnectionPpsIngress | ConnectionPpsIngress | Histogram | ConnectionId | 
| ConnectionState | ConnectionState | Histogram | ConnectionId | 

## AWS/DataSync
<a name="otel-enrichment-ns-aws-datasync"></a>

The `AWS/DataSync` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/datasync`. All enriched instruments use Delta temporality.
+ [AWS::DataSync::Agent](#otel-enrichment-aws-datasync-aws-datasync-agent)
+ [AWS::DataSync::Task](#otel-enrichment-aws-datasync-aws-datasync-task)

### AWS::DataSync::Agent
<a name="otel-enrichment-aws-datasync-aws-datasync-agent"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BytesCompressed | BytesCompressed | Sum | AgentId | 
| BytesTransferred | BytesTransferred | Sum | AgentId | 
| BytesWritten | BytesWritten | Sum | AgentId | 
| FilesTransferred | FilesTransferred | Sum | AgentId | 

### AWS::DataSync::Task
<a name="otel-enrichment-aws-datasync-aws-datasync-task"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BytesCompressed | BytesCompressed | Sum | TaskId | 
| BytesPreparedDestination | BytesPreparedDestination | Sum | TaskId | 
| BytesPreparedSource | BytesPreparedSource | Sum | TaskId | 
| BytesTransferred | BytesTransferred | Sum | TaskId | 
| BytesVerifiedDestination | BytesVerifiedDestination | Sum | TaskId | 
| BytesVerifiedSource | BytesVerifiedSource | Sum | TaskId | 
| BytesWritten | BytesWritten | Sum | TaskId | 
| FilesDeleted | FilesDeleted | Sum | TaskId | 
| FilesListedSource | FilesListedSource | Sum | TaskId | 
| FilesPrepared | FilesPrepared | Sum | TaskId | 
| FilesPreparedDestination | FilesPreparedDestination | Sum | TaskId | 
| FilesPreparedSource | FilesPreparedSource | Sum | TaskId | 
| FilesSkipped | FilesSkipped | Sum | TaskId | 
| FilesTransferred | FilesTransferred | Sum | TaskId | 
| FilesVerified | FilesVerified | Sum | TaskId | 
| FilesVerifiedDestination | FilesVerifiedDestination | Sum | TaskId | 
| FilesVerifiedSource | FilesVerifiedSource | Sum | TaskId | 

## AWS/DocDB
<a name="otel-enrichment-ns-aws-docdb"></a>

The `AWS/DocDB` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/rds`. All enriched instruments use Delta temporality.
+ [`cluster`](#otel-enrichment-aws-docdb-cluster)
+ [`instance`](#otel-enrichment-aws-docdb-instance)

### `cluster`
<a name="otel-enrichment-aws-docdb-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AvailableMVCCIds | AvailableMVCCIds | Histogram | DBClusterIdentifier | 
| AvailableMVCCIds | AvailableMVCCIdsByRole | Histogram | DBClusterIdentifier, Role | 
| BackupRetentionPeriodStorageUsed | BackupRetentionPeriodStorageUsed | Histogram | DBClusterIdentifier | 
| BufferCacheHitRatio | BufferCacheHitRatio | Histogram | DBClusterIdentifier | 
| BufferCacheHitRatio | BufferCacheHitRatioByRole | Histogram | DBClusterIdentifier, Role | 
| CPUCreditBalance | CPUCreditBalance | Histogram | DBClusterIdentifier | 
| CPUCreditBalance | CPUCreditBalanceByRole | Histogram | DBClusterIdentifier, Role | 
| CPUCreditUsage | CPUCreditUsage | Histogram | DBClusterIdentifier | 
| CPUCreditUsage | CPUCreditUsageByRole | Histogram | DBClusterIdentifier, Role | 
| CPUSurplusCreditBalance | CPUSurplusCreditBalance | Histogram | DBClusterIdentifier | 
| CPUSurplusCreditBalance | CPUSurplusCreditBalanceByRole | Histogram | DBClusterIdentifier, Role | 
| CPUSurplusCreditsCharged | CPUSurplusCreditsCharged | Sum | DBClusterIdentifier | 
| CPUSurplusCreditsCharged | CPUSurplusCreditsChargedByRole | Sum | DBClusterIdentifier, Role | 
| CPUUtilization | CPUUtilization | Histogram | DBClusterIdentifier | 
| CPUUtilization | CPUUtilizationByRole | Histogram | DBClusterIdentifier, Role | 
| ChangeStreamLogSize | ChangeStreamLogSize | Histogram | DBClusterIdentifier | 
| DBClusterReplicaLagMaximum | DBClusterReplicaLagMaximum | Histogram | DBClusterIdentifier | 
| DBClusterReplicaLagMinimum | DBClusterReplicaLagMinimum | Histogram | DBClusterIdentifier | 
| DBInstanceReplicaLag | DBInstanceReplicaLag | Histogram | DBClusterIdentifier | 
| DBInstanceReplicaLag | DBInstanceReplicaLagByRole | Histogram | DBClusterIdentifier, Role | 
| DatabaseConnections | DatabaseConnections | Histogram | DBClusterIdentifier | 
| DatabaseConnections | DatabaseConnectionsByRole | Histogram | DBClusterIdentifier, Role | 
| DatabaseConnectionsActiveMax | DatabaseConnectionsActiveMax | Histogram | DBClusterIdentifier | 
| DatabaseConnectionsActiveMax | DatabaseConnectionsActiveMaxByRole | Histogram | DBClusterIdentifier, Role | 
| DatabaseConnectionsLimit | DatabaseConnectionsLimit | Histogram | DBClusterIdentifier | 
| DatabaseConnectionsLimit | DatabaseConnectionsLimitByRole | Histogram | DBClusterIdentifier, Role | 
| DatabaseConnectionsMax | DatabaseConnectionsMax | Histogram | DBClusterIdentifier | 
| DatabaseConnectionsMax | DatabaseConnectionsMaxByRole | Histogram | DBClusterIdentifier, Role | 
| DatabaseCursors | DatabaseCursors | Histogram | DBClusterIdentifier | 
| DatabaseCursors | DatabaseCursorsByRole | Histogram | DBClusterIdentifier, Role | 
| DatabaseCursorsLimit | DatabaseCursorsLimit | Histogram | DBClusterIdentifier | 
| DatabaseCursorsLimit | DatabaseCursorsLimitByRole | Histogram | DBClusterIdentifier, Role | 
| DatabaseCursorsMax | DatabaseCursorsMax | Histogram | DBClusterIdentifier | 
| DatabaseCursorsMax | DatabaseCursorsMaxByRole | Histogram | DBClusterIdentifier, Role | 
| DatabaseCursorsTimedOut | DatabaseCursorsTimedOut | Sum | DBClusterIdentifier | 
| DatabaseCursorsTimedOut | DatabaseCursorsTimedOutByRole | Sum | DBClusterIdentifier, Role | 
| DiagnosticAlertCount | DiagnosticAlertCount | Histogram | DBClusterIdentifier | 
| DiagnosticAlertCount | DiagnosticAlertCountByRole | Histogram | DBClusterIdentifier, Role | 
| DiskQueueDepth | DiskQueueDepth | Histogram | DBClusterIdentifier | 
| DiskQueueDepth | DiskQueueDepthByRole | Histogram | DBClusterIdentifier, Role | 
| DocumentsDeleted | DocumentsDeleted | Sum | DBClusterIdentifier | 
| DocumentsDeleted | DocumentsDeletedByRole | Sum | DBClusterIdentifier, Role | 
| DocumentsInserted | DocumentsInserted | Sum | DBClusterIdentifier | 
| DocumentsInserted | DocumentsInsertedByRole | Sum | DBClusterIdentifier, Role | 
| DocumentsReturned | DocumentsReturned | Sum | DBClusterIdentifier | 
| DocumentsReturned | DocumentsReturnedByRole | Sum | DBClusterIdentifier, Role | 
| DocumentsUpdated | DocumentsUpdated | Sum | DBClusterIdentifier | 
| DocumentsUpdated | DocumentsUpdatedByRole | Sum | DBClusterIdentifier, Role | 
| EBSByteBalance% | EBSByteBalance% | Histogram | DBClusterIdentifier | 
| EBSByteBalance% | EBSByteBalancePercentByRole | Histogram | DBClusterIdentifier, Role | 
| EBSIOBalance% | EBSIOBalance% | Histogram | DBClusterIdentifier | 
| EBSIOBalance% | EBSIOBalancePercentByRole | Histogram | DBClusterIdentifier, Role | 
| EngineUptime | EngineUptime | Histogram | DBClusterIdentifier | 
| EngineUptime | EngineUptimeByRole | Histogram | DBClusterIdentifier, Role | 
| FreeLocalStorage | FreeLocalStorage | Histogram | DBClusterIdentifier | 
| FreeLocalStorage | FreeLocalStorageByRole | Histogram | DBClusterIdentifier, Role | 
| FreeNVMeStorage | FreeNVMeStorageByRole | Histogram | DBClusterIdentifier, Role | 
| FreeableMemory | FreeableMemory | Histogram | DBClusterIdentifier | 
| FreeableMemory | FreeableMemoryByRole | Histogram | DBClusterIdentifier, Role | 
| IndexBufferCacheHitRatio | IndexBufferCacheHitRatio | Histogram | DBClusterIdentifier | 
| IndexBufferCacheHitRatio | IndexBufferCacheHitRatioByRole | Histogram | DBClusterIdentifier, Role | 
| LongestActiveGCRuntime | LongestActiveGCRuntime | Histogram | DBClusterIdentifier | 
| LongestActiveGCRuntime | LongestActiveGCRuntimeByRole | Histogram | DBClusterIdentifier, Role | 
| LowMemNumOperationsThrottled | LowMemNumOperationsThrottled | Sum | DBClusterIdentifier | 
| LowMemNumOperationsThrottled | LowMemNumOperationsThrottledByRole | Sum | DBClusterIdentifier, Role | 
| LowMemNumOperationsTimedOut | LowMemNumOperationsTimedOut | Sum | DBClusterIdentifier | 
| LowMemNumOperationsTimedOut | LowMemNumOperationsTimedOutByRole | Sum | DBClusterIdentifier, Role | 
| LowMemThrottleMaxQueueDepth | LowMemThrottleMaxQueueDepth | Histogram | DBClusterIdentifier | 
| LowMemThrottleMaxQueueDepth | LowMemThrottleMaxQueueDepthByRole | Histogram | DBClusterIdentifier, Role | 
| LowMemThrottleQueueDepth | LowMemThrottleQueueDepth | Histogram | DBClusterIdentifier | 
| LowMemThrottleQueueDepth | LowMemThrottleQueueDepthByRole | Histogram | DBClusterIdentifier, Role | 
| NVMeStorageCacheHitRatio | NVMeStorageCacheHitRatioByRole | Histogram | DBClusterIdentifier, Role | 
| NetworkReceiveThroughput | NetworkReceiveThroughput | Histogram | DBClusterIdentifier | 
| NetworkReceiveThroughput | NetworkReceiveThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| NetworkThroughput | NetworkThroughput | Histogram | DBClusterIdentifier | 
| NetworkThroughput | NetworkThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| NetworkTransmitThroughput | NetworkTransmitThroughput | Histogram | DBClusterIdentifier | 
| NetworkTransmitThroughput | NetworkTransmitThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| OpcountersCommand | OpcountersCommand | Sum | DBClusterIdentifier | 
| OpcountersCommand | OpcountersCommandByRole | Sum | DBClusterIdentifier, Role | 
| OpcountersDelete | OpcountersDelete | Sum | DBClusterIdentifier | 
| OpcountersDelete | OpcountersDeleteByRole | Sum | DBClusterIdentifier, Role | 
| OpcountersGetmore | OpcountersGetmore | Sum | DBClusterIdentifier | 
| OpcountersGetmore | OpcountersGetmoreByRole | Sum | DBClusterIdentifier, Role | 
| OpcountersInsert | OpcountersInsert | Sum | DBClusterIdentifier | 
| OpcountersInsert | OpcountersInsertByRole | Sum | DBClusterIdentifier, Role | 
| OpcountersQuery | OpcountersQuery | Sum | DBClusterIdentifier | 
| OpcountersQuery | OpcountersQueryByRole | Sum | DBClusterIdentifier, Role | 
| OpcountersUpdate | OpcountersUpdate | Sum | DBClusterIdentifier | 
| OpcountersUpdate | OpcountersUpdateByRole | Sum | DBClusterIdentifier, Role | 
| ReadIOPS | ReadIOPS | Histogram | DBClusterIdentifier | 
| ReadIOPS | ReadIOPSByRole | Histogram | DBClusterIdentifier, Role | 
| ReadIOPSNVMeStorage | ReadIOPSNVMeStorageByRole | Histogram | DBClusterIdentifier, Role | 
| ReadLatency | ReadLatency | Histogram | DBClusterIdentifier | 
| ReadLatency | ReadLatencyByRole | Histogram | DBClusterIdentifier, Role | 
| ReadLatencyNVMeStorage | ReadLatencyNVMeStorageByRole | Histogram | DBClusterIdentifier, Role | 
| ReadThroughput | ReadThroughput | Histogram | DBClusterIdentifier | 
| ReadThroughput | ReadThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| ReadThroughputNVMeStorage | ReadThroughputNVMeStorageByRole | Histogram | DBClusterIdentifier, Role | 
| SnapshotStorageUsed | SnapshotStorageUsed | Histogram | DBClusterIdentifier | 
| StorageNetworkReceiveThroughput | StorageNetworkReceiveThroughput | Histogram | DBClusterIdentifier | 
| StorageNetworkReceiveThroughput | StorageNetworkReceiveThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| StorageNetworkThroughput | StorageNetworkThroughput | Histogram | DBClusterIdentifier | 
| StorageNetworkThroughput | StorageNetworkThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| StorageNetworkTransmitThroughput | StorageNetworkTransmitThroughput | Histogram | DBClusterIdentifier | 
| StorageNetworkTransmitThroughput | StorageNetworkTransmitThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| StsGetCallerIdentityCalls | StsGetCallerIdentityCalls | Histogram | DBClusterIdentifier | 
| StsGetCallerIdentityCalls | StsGetCallerIdentityCallsByRole | Histogram | DBClusterIdentifier, Role | 
| StsMaxConcurrentRequests | StsMaxConcurrentRequests | Histogram | DBClusterIdentifier | 
| StsMaxConcurrentRequests | StsMaxConcurrentRequestsByRole | Histogram | DBClusterIdentifier, Role | 
| SwapUsage | SwapUsage | Histogram | DBClusterIdentifier | 
| SwapUsage | SwapUsageByRole | Histogram | DBClusterIdentifier, Role | 
| TTLDeletedDocuments | TTLDeletedDocuments | Sum | DBClusterIdentifier | 
| TTLDeletedDocuments | TTLDeletedDocumentsByRole | Sum | DBClusterIdentifier, Role | 
| TotalBackupStorageBilled | TotalBackupStorageBilled | Histogram | DBClusterIdentifier | 
| TransactionsAborted | TransactionsAborted | Sum | DBClusterIdentifier | 
| TransactionsAborted | TransactionsAbortedByRole | Sum | DBClusterIdentifier, Role | 
| TransactionsCommitted | TransactionsCommitted | Sum | DBClusterIdentifier | 
| TransactionsCommitted | TransactionsCommittedByRole | Sum | DBClusterIdentifier, Role | 
| TransactionsOpen | TransactionsOpen | Histogram | DBClusterIdentifier | 
| TransactionsOpen | TransactionsOpenByRole | Histogram | DBClusterIdentifier, Role | 
| TransactionsOpenLimit | TransactionsOpenLimit | Histogram | DBClusterIdentifier | 
| TransactionsOpenLimit | TransactionsOpenLimitByRole | Histogram | DBClusterIdentifier, Role | 
| TransactionsOpenMax | TransactionsOpenMax | Histogram | DBClusterIdentifier | 
| TransactionsOpenMax | TransactionsOpenMaxByRole | Histogram | DBClusterIdentifier, Role | 
| TransactionsStarted | TransactionsStarted | Sum | DBClusterIdentifier | 
| TransactionsStarted | TransactionsStartedByRole | Sum | DBClusterIdentifier, Role | 
| VolumeBytesUsed | VolumeBytesUsed | Histogram | DBClusterIdentifier | 
| VolumeReadIOPs | VolumeReadIOPs | Histogram | DBClusterIdentifier | 
| VolumeWriteIOPs | VolumeWriteIOPs | Histogram | DBClusterIdentifier | 
| WriteIOPS | WriteIOPS | Histogram | DBClusterIdentifier | 
| WriteIOPS | WriteIOPSByRole | Histogram | DBClusterIdentifier, Role | 
| WriteIOPSNVMeStorage | WriteIOPSNVMeStorageByRole | Histogram | DBClusterIdentifier, Role | 
| WriteLatency | WriteLatency | Histogram | DBClusterIdentifier | 
| WriteLatency | WriteLatencyByRole | Histogram | DBClusterIdentifier, Role | 
| WriteLatencyNVMeStorage | WriteLatencyNVMeStorageByRole | Histogram | DBClusterIdentifier, Role | 
| WriteThroughput | WriteThroughput | Histogram | DBClusterIdentifier | 
| WriteThroughput | WriteThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| WriteThroughputNVMeStorage | WriteThroughputNVMeStorageByRole | Histogram | DBClusterIdentifier, Role | 

### `instance`
<a name="otel-enrichment-aws-docdb-instance"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AvailableMVCCIds | AvailableMVCCIdsByInstance | Histogram | DBInstanceIdentifier | 
| BufferCacheHitRatio | BufferCacheHitRatioByInstance | Histogram | DBInstanceIdentifier | 
| CPUCreditBalance | CPUCreditBalanceByInstance | Histogram | DBInstanceIdentifier | 
| CPUCreditUsage | CPUCreditUsageByInstance | Histogram | DBInstanceIdentifier | 
| CPUSurplusCreditBalance | CPUSurplusCreditBalanceByInstance | Histogram | DBInstanceIdentifier | 
| CPUSurplusCreditsCharged | CPUSurplusCreditsChargedByInstance | Sum | DBInstanceIdentifier | 
| CPUUtilization | CPUUtilizationByInstance | Histogram | DBInstanceIdentifier | 
| DBInstanceReplicaLag | DBInstanceReplicaLagByInstance | Histogram | DBInstanceIdentifier | 
| DatabaseConnections | DatabaseConnectionsByInstance | Histogram | DBInstanceIdentifier | 
| DatabaseConnectionsActiveMax | DatabaseConnectionsActiveMaxByInstance | Histogram | DBInstanceIdentifier | 
| DatabaseConnectionsLimit | DatabaseConnectionsLimitByInstance | Histogram | DBInstanceIdentifier | 
| DatabaseConnectionsMax | DatabaseConnectionsMaxByInstance | Histogram | DBInstanceIdentifier | 
| DatabaseCursors | DatabaseCursorsByInstance | Histogram | DBInstanceIdentifier | 
| DatabaseCursorsLimit | DatabaseCursorsLimitByInstance | Histogram | DBInstanceIdentifier | 
| DatabaseCursorsMax | DatabaseCursorsMaxByInstance | Histogram | DBInstanceIdentifier | 
| DatabaseCursorsTimedOut | DatabaseCursorsTimedOutByInstance | Sum | DBInstanceIdentifier | 
| DiagnosticAlertCount | DiagnosticAlertCountByInstance | Histogram | DBInstanceIdentifier | 
| DiskQueueDepth | DiskQueueDepthByInstance | Histogram | DBInstanceIdentifier | 
| DocumentsDeleted | DocumentsDeletedByInstance | Sum | DBInstanceIdentifier | 
| DocumentsInserted | DocumentsInsertedByInstance | Sum | DBInstanceIdentifier | 
| DocumentsReturned | DocumentsReturnedByInstance | Sum | DBInstanceIdentifier | 
| DocumentsUpdated | DocumentsUpdatedByInstance | Sum | DBInstanceIdentifier | 
| EBSByteBalance% | EBSByteBalancePercentByInstance | Histogram | DBInstanceIdentifier | 
| EBSIOBalance% | EBSIOBalancePercentByInstance | Histogram | DBInstanceIdentifier | 
| EngineUptime | EngineUptimeByInstance | Histogram | DBInstanceIdentifier | 
| FreeLocalStorage | FreeLocalStorageByInstance | Histogram | DBInstanceIdentifier | 
| FreeNVMeStorage | FreeNVMeStorageByInstance | Histogram | DBInstanceIdentifier | 
| FreeableMemory | FreeableMemoryByInstance | Histogram | DBInstanceIdentifier | 
| IndexBufferCacheHitRatio | IndexBufferCacheHitRatioByInstance | Histogram | DBInstanceIdentifier | 
| LongestActiveGCRuntime | LongestActiveGCRuntimeByInstance | Histogram | DBInstanceIdentifier | 
| LowMemNumOperationsThrottled | LowMemNumOperationsThrottledByInstance | Sum | DBInstanceIdentifier | 
| LowMemNumOperationsTimedOut | LowMemNumOperationsTimedOutByInstance | Sum | DBInstanceIdentifier | 
| LowMemThrottleMaxQueueDepth | LowMemThrottleMaxQueueDepthByInstance | Histogram | DBInstanceIdentifier | 
| LowMemThrottleQueueDepth | LowMemThrottleQueueDepthByInstance | Histogram | DBInstanceIdentifier | 
| NVMeStorageCacheHitRatio | NVMeStorageCacheHitRatioByInstance | Histogram | DBInstanceIdentifier | 
| NetworkReceiveThroughput | NetworkReceiveThroughputByInstance | Histogram | DBInstanceIdentifier | 
| NetworkThroughput | NetworkThroughputByInstance | Histogram | DBInstanceIdentifier | 
| NetworkTransmitThroughput | NetworkTransmitThroughputByInstance | Histogram | DBInstanceIdentifier | 
| OpcountersCommand | OpcountersCommandByInstance | Sum | DBInstanceIdentifier | 
| OpcountersDelete | OpcountersDeleteByInstance | Sum | DBInstanceIdentifier | 
| OpcountersGetmore | OpcountersGetmoreByInstance | Sum | DBInstanceIdentifier | 
| OpcountersInsert | OpcountersInsertByInstance | Sum | DBInstanceIdentifier | 
| OpcountersQuery | OpcountersQueryByInstance | Sum | DBInstanceIdentifier | 
| OpcountersUpdate | OpcountersUpdateByInstance | Sum | DBInstanceIdentifier | 
| ReadIOPS | ReadIOPSByInstance | Histogram | DBInstanceIdentifier | 
| ReadIOPSNVMeStorage | ReadIOPSNVMeStorageByInstance | Histogram | DBInstanceIdentifier | 
| ReadLatency | ReadLatencyByInstance | Histogram | DBInstanceIdentifier | 
| ReadLatencyNVMeStorage | ReadLatencyNVMeStorageByInstance | Histogram | DBInstanceIdentifier | 
| ReadThroughput | ReadThroughputByInstance | Histogram | DBInstanceIdentifier | 
| ReadThroughputNVMeStorage | ReadThroughputNVMeStorageByInstance | Histogram | DBInstanceIdentifier | 
| StorageNetworkReceiveThroughput | StorageNetworkReceiveThroughputByInstance | Histogram | DBInstanceIdentifier | 
| StorageNetworkThroughput | StorageNetworkThroughputByInstance | Histogram | DBInstanceIdentifier | 
| StorageNetworkTransmitThroughput | StorageNetworkTransmitThroughputByInstance | Histogram | DBInstanceIdentifier | 
| StsGetCallerIdentityCalls | StsGetCallerIdentityCallsByInstance | Histogram | DBInstanceIdentifier | 
| StsMaxConcurrentRequests | StsMaxConcurrentRequestsByInstance | Histogram | DBInstanceIdentifier | 
| SwapUsage | SwapUsageByInstance | Histogram | DBInstanceIdentifier | 
| TTLDeletedDocuments | TTLDeletedDocumentsByInstance | Sum | DBInstanceIdentifier | 
| TransactionsAborted | TransactionsAbortedByInstance | Sum | DBInstanceIdentifier | 
| TransactionsCommitted | TransactionsCommittedByInstance | Sum | DBInstanceIdentifier | 
| TransactionsOpen | TransactionsOpenByInstance | Histogram | DBInstanceIdentifier | 
| TransactionsOpenLimit | TransactionsOpenLimitByInstance | Histogram | DBInstanceIdentifier | 
| TransactionsOpenMax | TransactionsOpenMaxByInstance | Histogram | DBInstanceIdentifier | 
| TransactionsStarted | TransactionsStartedByInstance | Sum | DBInstanceIdentifier | 
| WriteIOPS | WriteIOPSByInstance | Histogram | DBInstanceIdentifier | 
| WriteIOPSNVMeStorage | WriteIOPSNVMeStorageByInstance | Histogram | DBInstanceIdentifier | 
| WriteLatency | WriteLatencyByInstance | Histogram | DBInstanceIdentifier | 
| WriteLatencyNVMeStorage | WriteLatencyNVMeStorageByInstance | Histogram | DBInstanceIdentifier | 
| WriteThroughput | WriteThroughputByInstance | Histogram | DBInstanceIdentifier | 
| WriteThroughputNVMeStorage | WriteThroughputNVMeStorageByInstance | Histogram | DBInstanceIdentifier | 

## AWS/DocDB-Elastic
<a name="otel-enrichment-ns-aws-docdb-elastic"></a>

The `AWS/DocDB-Elastic` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/docdb-elastic`. All enriched instruments use Delta temporality.
+ [AWS::DocDBElastic::Cluster](#otel-enrichment-aws-docdb-elastic-aws-docdbelastic-cluster)

### AWS::DocDBElastic::Cluster
<a name="otel-enrichment-aws-docdb-elastic-aws-docdbelastic-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BufferCacheHitRatio | BufferCacheHitRatio | Histogram | ClusterId, ClusterName | 
| BufferCacheHitRatio | BufferCacheHitRatioByShard | Histogram | ClusterId, ClusterName, ShardId | 
| DatabaseConnections | DatabaseConnections | Histogram | ClusterId, ClusterName | 
| DatabaseConnections | DatabaseConnectionsByShard | Histogram | ClusterId, ClusterName, ShardId | 
| DatabaseCursorsMax | DatabaseCursorsMax | Histogram | ClusterId, ClusterName | 
| DatabaseCursorsMax | DatabaseCursorsMaxByShard | Histogram | ClusterId, ClusterName, ShardId | 
| DatabaseCursorsTimedOut | DatabaseCursorsTimedOut | Sum | ClusterId, ClusterName | 
| DatabaseCursorsTimedOut | DatabaseCursorsTimedOutByShard | Sum | ClusterId, ClusterName, ShardId | 
| DocumentsDeleted | DocumentsDeleted | Sum | ClusterId, ClusterName | 
| DocumentsDeleted | DocumentsDeletedByShard | Sum | ClusterId, ClusterName, ShardId | 
| DocumentsInserted | DocumentsInserted | Sum | ClusterId, ClusterName | 
| DocumentsInserted | DocumentsInsertedByShard | Sum | ClusterId, ClusterName, ShardId | 
| DocumentsReturned | DocumentsReturned | Sum | ClusterId, ClusterName | 
| DocumentsReturned | DocumentsReturnedByShard | Sum | ClusterId, ClusterName, ShardId | 
| DocumentsUpdated | DocumentsUpdated | Sum | ClusterId, ClusterName | 
| DocumentsUpdated | DocumentsUpdatedByShard | Sum | ClusterId, ClusterName, ShardId | 
| OpcountersCommand | OpcountersCommand | Sum | ClusterId, ClusterName | 
| OpcountersCommand | OpcountersCommandByShard | Sum | ClusterId, ClusterName, ShardId | 
| OpcountersDelete | OpcountersDelete | Sum | ClusterId, ClusterName | 
| OpcountersDelete | OpcountersDeleteByShard | Sum | ClusterId, ClusterName, ShardId | 
| OpcountersGetmore | OpcountersGetmore | Sum | ClusterId, ClusterName | 
| OpcountersGetmore | OpcountersGetmoreByShard | Sum | ClusterId, ClusterName, ShardId | 
| OpcountersInsert | OpcountersInsert | Sum | ClusterId, ClusterName | 
| OpcountersInsert | OpcountersInsertByShard | Sum | ClusterId, ClusterName, ShardId | 
| OpcountersQuery | OpcountersQuery | Sum | ClusterId, ClusterName | 
| OpcountersQuery | OpcountersQueryByShard | Sum | ClusterId, ClusterName, ShardId | 
| OpcountersUpdate | OpcountersUpdate | Sum | ClusterId, ClusterName | 
| OpcountersUpdate | OpcountersUpdateByShard | Sum | ClusterId, ClusterName, ShardId | 
| PrimaryInstanceCPUUtilization | PrimaryInstanceCPUUtilization | Histogram | ClusterId, ClusterName | 
| PrimaryInstanceCPUUtilization | PrimaryInstanceCPUUtilizationByShard | Histogram | ClusterId, ClusterName, ShardId | 
| PrimaryInstanceFreeableMemory | PrimaryInstanceFreeableMemory | Histogram | ClusterId, ClusterName | 
| PrimaryInstanceFreeableMemory | PrimaryInstanceFreeableMemoryByShard | Histogram | ClusterId, ClusterName, ShardId | 
| ReadThroughput | ReadThroughput | Histogram | ClusterId, ClusterName | 
| ReadThroughput | ReadThroughputByShard | Histogram | ClusterId, ClusterName, ShardId | 
| TTLDeletedDocuments | TTLDeletedDocuments | Sum | ClusterId, ClusterName | 
| TTLDeletedDocuments | TTLDeletedDocumentsByShard | Sum | ClusterId, ClusterName, ShardId | 
| VolumeBytesUsed | VolumeBytesUsed | Histogram | ClusterId, ClusterName | 
| VolumeBytesUsed | VolumeBytesUsedByShard | Histogram | ClusterId, ClusterName, ShardId | 
| VolumeReadIOPs | VolumeReadIOPs | Histogram | ClusterId, ClusterName | 
| VolumeReadIOPs | VolumeReadIOPsByShard | Histogram | ClusterId, ClusterName, ShardId | 
| VolumeWriteIOPs | VolumeWriteIOPs | Histogram | ClusterId, ClusterName | 
| VolumeWriteIOPs | VolumeWriteIOPsByShard | Histogram | ClusterId, ClusterName, ShardId | 
| WriteThroughput | WriteThroughput | Histogram | ClusterId, ClusterName | 
| WriteThroughput | WriteThroughputByShard | Histogram | ClusterId, ClusterName, ShardId | 

## AWS/DynamoDB
<a name="otel-enrichment-ns-aws-dynamodb"></a>

The `AWS/DynamoDB` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/dynamodb`. All enriched instruments use Delta temporality.
+ [`AWS::DynamoDB (service-level)`](#otel-enrichment-aws-dynamodb-aws-dynamodb-service-level)
+ [AWS::DynamoDB::GlobalTable](#otel-enrichment-aws-dynamodb-aws-dynamodb-globaltable)
+ [AWS::DynamoDB::Table](#otel-enrichment-aws-dynamodb-aws-dynamodb-table)
+ [`index`](#otel-enrichment-aws-dynamodb-index)
+ [`stream`](#otel-enrichment-aws-dynamodb-stream)

### `AWS::DynamoDB (service-level)`
<a name="otel-enrichment-aws-dynamodb-aws-dynamodb-service-level"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| UserErrors | UserErrors | Sum |  | 

### AWS::DynamoDB::GlobalTable
<a name="otel-enrichment-aws-dynamodb-aws-dynamodb-globaltable"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| PendingReplicationCount | PendingReplicationCount | Histogram | ReceivingRegion, TableName | 
| ReplicationLag | ReplicationLag | Histogram | ReceivingRegion, SourceRegion, TableName | 
| ReplicationLatency | ReplicationLatency | Histogram | ReceivingRegion, TableName | 

### AWS::DynamoDB::Table
<a name="otel-enrichment-aws-dynamodb-aws-dynamodb-table"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AgeOfOldestUnreplicatedRecord | AgeOfOldestUnreplicatedRecord | Histogram | DelegatedOperation, TableName | 
| ConditionalCheckFailedRequests | ConditionalCheckFailedRequests | Sum | TableName | 
| ConsumedChangeDataCaptureUnits | ConsumedChangeDataCaptureUnits | Sum | DelegatedOperation, TableName | 
| ConsumedReadCapacityUnits | ConsumedReadCapacityUnits | Sum | TableName | 
| ConsumedWriteCapacityUnits | ConsumedWriteCapacityUnits | Sum | TableName | 
| ConsumedWriteCapacityUnits | ConsumedWriteCapacityUnitsByGlobalSecondaryIndexBySource | Sum | GlobalSecondaryIndexName, Source, TableName | 
| ConsumedWriteCapacityUnits | ConsumedWriteCapacityUnitsBySource | Sum | Source, TableName | 
| FailedToReplicateRecordCount | FailedToReplicateRecordCount | Sum | DelegatedOperation, TableName | 
| FaultInjectionServiceInducedErrors | FaultInjectionServiceInducedErrors | Sum | Operation, TableName | 
| OnDemandMaxReadRequestUnits | OnDemandMaxReadRequestUnits | Histogram | TableName | 
| OnDemandMaxWriteRequestUnits | OnDemandMaxWriteRequestUnits | Histogram | TableName | 
| ProvisionedReadCapacityUnits | ProvisionedReadCapacityUnits | Histogram | TableName | 
| ProvisionedWriteCapacityUnits | ProvisionedWriteCapacityUnits | Histogram | TableName | 
| ReadAccountLimitThrottleEvents | ReadAccountLimitThrottleEvents | Sum | TableName | 
| ReadKeyRangeThroughputThrottleEvents | ReadKeyRangeThroughputThrottleEvents | Sum | TableName | 
| ReadMaxOnDemandThroughputThrottleEvents | ReadMaxOnDemandThroughputThrottleEvents | Sum | TableName | 
| ReadProvisionedThroughputThrottleEvents | ReadProvisionedThroughputThrottleEvents | Sum | TableName | 
| ReadThrottleEvents | ReadThrottleEvents | Sum | TableName | 
| ReturnedItemCount | ReturnedItemCount | Histogram | Operation, TableName | 
| SuccessfulRequestLatency | SuccessfulRequestLatency | Histogram | Operation, TableName | 
| SystemErrors | SystemErrors | Sum | Operation, TableName | 
| ThrottledPutRecordCount | ThrottledPutRecordCount | Sum | DelegatedOperation, TableName | 
| ThrottledRequests | ThrottledRequests | Sum | Operation, TableName | 
| TimeToLiveDeletedItemCount | TimeToLiveDeletedItemCount | Sum | TableName | 
| TransactionConflict | TransactionConflict | Sum | TableName | 
| WriteAccountLimitThrottleEvents | WriteAccountLimitThrottleEvents | Sum | TableName | 
| WriteKeyRangeThroughputThrottleEvents | WriteKeyRangeThroughputThrottleEvents | Sum | TableName | 
| WriteMaxOnDemandThroughputThrottleEvents | WriteMaxOnDemandThroughputThrottleEvents | Sum | TableName | 
| WriteProvisionedThroughputThrottleEvents | WriteProvisionedThroughputThrottleEvents | Sum | TableName | 
| WriteThrottleEvents | WriteThrottleEvents | Sum | TableName | 

### `index`
<a name="otel-enrichment-aws-dynamodb-index"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ConsumedReadCapacityUnits | ConsumedReadCapacityUnitsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| ConsumedWriteCapacityUnits | ConsumedWriteCapacityUnitsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| OnDemandMaxReadRequestUnits | OnDemandMaxReadRequestUnitsByGlobalSecondaryIndex | Histogram | GlobalSecondaryIndexName, TableName | 
| OnDemandMaxWriteRequestUnits | OnDemandMaxWriteRequestUnitsByGlobalSecondaryIndex | Histogram | GlobalSecondaryIndexName, TableName | 
| OnlineIndexConsumedWriteCapacity | OnlineIndexConsumedWriteCapacity | Sum | GlobalSecondaryIndexName, TableName | 
| OnlineIndexPercentageProgress | OnlineIndexPercentageProgress | Histogram | GlobalSecondaryIndexName, TableName | 
| OnlineIndexThrottleEvents | OnlineIndexThrottleEvents | Sum | GlobalSecondaryIndexName, TableName | 
| ProvisionedReadCapacityUnits | ProvisionedReadCapacityUnitsByGlobalSecondaryIndex | Histogram | GlobalSecondaryIndexName, TableName | 
| ProvisionedWriteCapacityUnits | ProvisionedWriteCapacityUnitsByGlobalSecondaryIndex | Histogram | GlobalSecondaryIndexName, TableName | 
| ReadAccountLimitThrottleEvents | ReadAccountLimitThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| ReadKeyRangeThroughputThrottleEvents | ReadKeyRangeThroughputThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| ReadMaxOnDemandThroughputThrottleEvents | ReadMaxOnDemandThroughputThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| ReadProvisionedThroughputThrottleEvents | ReadProvisionedThroughputThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| ReadThrottleEvents | ReadThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| WriteKeyRangeThroughputThrottleEvents | WriteKeyRangeThroughputThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| WriteMaxOnDemandThroughputThrottleEvents | WriteMaxOnDemandThroughputThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| WriteProvisionedThroughputThrottleEvents | WriteProvisionedThroughputThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 
| WriteThrottleEvents | WriteThrottleEventsByGlobalSecondaryIndex | Sum | GlobalSecondaryIndexName, TableName | 

### `stream`
<a name="otel-enrichment-aws-dynamodb-stream"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ReturnedBytes | ReturnedBytes | Histogram | Operation, StreamLabel, TableName | 
| ReturnedRecordsCount | ReturnedRecordsCount | Histogram | Operation, StreamLabel, TableName | 
| SuccessfulRequestLatency | SuccessfulRequestLatencyForStream | Histogram | Operation, StreamLabel, TableName | 

## AWS/EBS
<a name="otel-enrichment-ns-aws-ebs"></a>

The `AWS/EBS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::Volume](#otel-enrichment-aws-ebs-aws-ec2-volume)
+ [`snapshot`](#otel-enrichment-aws-ebs-snapshot)

### AWS::EC2::Volume
<a name="otel-enrichment-aws-ebs-aws-ec2-volume"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BurstBalance | BurstBalance | Histogram | VolumeId | 
| VolumeAvgIOPS | VolumeAvgIOPS | Histogram | InstanceId, VolumeId | 
| VolumeAvgReadLatency | VolumeAvgReadLatency | Histogram | InstanceId, VolumeId | 
| VolumeAvgThroughput | VolumeAvgThroughput | Histogram | InstanceId, VolumeId | 
| VolumeAvgWriteLatency | VolumeAvgWriteLatency | Histogram | InstanceId, VolumeId | 
| VolumeConsumedReadWriteOps | VolumeConsumedReadWriteOps | Sum | VolumeId | 
| VolumeIOPSExceededCheck | VolumeIOPSExceededCheck | Histogram | InstanceId, VolumeId | 
| VolumeIdleTime | VolumeIdleTime | Sum | VolumeId | 
| VolumeQueueLength | VolumeQueueLength | Histogram | VolumeId | 
| VolumeReadBytes | VolumeReadBytes | Sum | VolumeId | 
| VolumeReadOps | VolumeReadOps | Sum | VolumeId | 
| VolumeStalledIOCheck | VolumeStalledIOCheck | Histogram | InstanceId, VolumeId | 
| VolumeThroughputExceededCheck | VolumeThroughputExceededCheck | Histogram | InstanceId, VolumeId | 
| VolumeThroughputPercentage | VolumeThroughputPercentage | Histogram | VolumeId | 
| VolumeTotalReadTime | VolumeTotalReadTime | Sum | VolumeId | 
| VolumeTotalWriteTime | VolumeTotalWriteTime | Sum | VolumeId | 
| VolumeWriteBytes | VolumeWriteBytes | Sum | VolumeId | 
| VolumeWriteOps | VolumeWriteOps | Sum | VolumeId | 

### `snapshot`
<a name="otel-enrichment-aws-ebs-snapshot"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| FastSnapshotRestoreCreditsBalance | FastSnapshotRestoreCreditsBalance | Histogram | AvailabilityZone, SnapshotId | 
| FastSnapshotRestoreCreditsBucketSize | FastSnapshotRestoreCreditsBucketSize | Histogram | AvailabilityZone, SnapshotId | 

## AWS/EC2
<a name="otel-enrichment-ns-aws-ec2"></a>

The `AWS/EC2` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::Host](#otel-enrichment-aws-ec2-aws-ec2-host)
+ [AWS::EC2::Instance](#otel-enrichment-aws-ec2-aws-ec2-instance)
+ [AWS::EC2::VPC](#otel-enrichment-aws-ec2-aws-ec2-vpc)
+ [`image`](#otel-enrichment-aws-ec2-image)

### AWS::EC2::Host
<a name="otel-enrichment-aws-ec2-aws-ec2-host"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| DedicatedHostCPUUtilization | DedicatedHostCPUUtilization | Histogram | HostId | 

### AWS::EC2::Instance
<a name="otel-enrichment-aws-ec2-aws-ec2-instance"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CPUCreditBalance | CPUCreditBalance | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| CPUCreditUsage | CPUCreditUsage | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| CPUSurplusCreditBalance | CPUSurplusCreditBalance | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| CPUSurplusCreditsCharged | CPUSurplusCreditsCharged | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| CPUUtilization | CPUUtilization | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| DiskReadBytes | DiskReadBytes | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| DiskReadOps | DiskReadOps | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| DiskWriteBytes | DiskWriteBytes | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| DiskWriteOps | DiskWriteOps | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| EBSByteBalance% | EBSByteBalance% | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| EBSIOBalance% | EBSIOBalance% | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| EBSReadBytes | EBSReadBytes | Sum | InstanceId | 
| EBSReadOps | EBSReadOps | Sum | InstanceId | 
| EBSWriteBytes | EBSWriteBytes | Sum | InstanceId | 
| EBSWriteOps | EBSWriteOps | Sum | InstanceId | 
| GPUPowerUtilization | GPUPowerUtilization | Histogram | InstanceId | 
| InstanceEBSIOPSExceededCheck | InstanceEBSIOPSExceededCheck | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| InstanceEBSThroughputExceededCheck | InstanceEBSThroughputExceededCheck | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| MetadataNoToken | MetadataNoToken | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| MetadataNoTokenRejected | MetadataNoTokenRejected | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| NetworkIn | NetworkIn | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| NetworkMirrorIn | NetworkMirrorIn | Sum | InstanceId | 
| NetworkMirrorOut | NetworkMirrorOut | Sum | InstanceId | 
| NetworkOut | NetworkOut | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| NetworkPacketsIn | NetworkPacketsIn | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| NetworkPacketsMirrorIn | NetworkPacketsMirrorIn | Sum | InstanceId | 
| NetworkPacketsMirrorOut | NetworkPacketsMirrorOut | Sum | InstanceId | 
| NetworkPacketsOut | NetworkPacketsOut | Sum | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| NetworkPacketsSkipMirrorIn | NetworkPacketsSkipMirrorIn | Sum | InstanceId | 
| NetworkPacketsSkipMirrorOut | NetworkPacketsSkipMirrorOut | Sum | InstanceId | 
| NetworkSkipMirrorIn | NetworkSkipMirrorIn | Sum | InstanceId | 
| NetworkSkipMirrorOut | NetworkSkipMirrorOut | Sum | InstanceId | 
| StatusCheckFailed | StatusCheckFailed | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| StatusCheckFailed\_Application | StatusCheckFailed\_Application | Histogram | InstanceId | 
| StatusCheckFailed\_AttachedEBS | StatusCheckFailed\_AttachedEBS | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| StatusCheckFailed\_Instance | StatusCheckFailed\_Instance | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 
| StatusCheckFailed\_System | StatusCheckFailed\_System | Histogram | + `AutoScalingGroupName`, `ImageId`, `InstanceId`, `InstanceType`<br />+ `AutoScalingGroupName`, `InstanceId`<br />+ `ImageId`, `InstanceId`, `InstanceType`<br />+ `InstanceId` | 

### AWS::EC2::VPC
<a name="otel-enrichment-aws-ec2-aws-ec2-vpc"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| NetworkAddressUsage | NetworkAddressUsage | Histogram | Per-VPC Metrics | 
| NetworkAddressUsagePeered | NetworkAddressUsagePeered | Histogram | Per-VPC Metrics | 

### `image`
<a name="otel-enrichment-aws-ec2-image"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CPUUtilization | CPUUtilization | Histogram | ImageId | 
| DiskReadBytes | DiskReadBytes | Sum | ImageId | 
| DiskReadOps | DiskReadOps | Sum | ImageId | 
| DiskWriteBytes | DiskWriteBytes | Sum | ImageId | 
| DiskWriteOps | DiskWriteOps | Sum | ImageId | 
| NetworkIn | NetworkIn | Sum | ImageId | 
| NetworkOut | NetworkOut | Sum | ImageId | 
| NumberOfAvailableFastLaunchSnapshots | NumberOfAvailableFastLaunchSnapshots | Histogram | ImageId, ImageName | 

## AWS/EC2CapacityReservations
<a name="otel-enrichment-ns-aws-ec2capacityreservations"></a>

The `AWS/EC2CapacityReservations` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::CapacityReservation](#otel-enrichment-aws-ec2capacityreservations-aws-ec2-capacityreservation)

### AWS::EC2::CapacityReservation
<a name="otel-enrichment-aws-ec2capacityreservations-aws-ec2-capacityreservation"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AvailableInstanceCount | AvailableInstanceCount | Histogram | CapacityReservationId | 
| InstanceUtilization | InstanceUtilization | Histogram | CapacityReservationId | 
| TotalInstanceCount | TotalInstanceCount | Histogram | CapacityReservationId | 
| UsedInstanceCount | UsedInstanceCount | Histogram | CapacityReservationId | 

## AWS/ECS
<a name="otel-enrichment-ns-aws-ecs"></a>

The `AWS/ECS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ecs`. All enriched instruments use Delta temporality.
+ [AWS::ECS::Service](#otel-enrichment-aws-ecs-aws-ecs-service)

### AWS::ECS::Service
<a name="otel-enrichment-aws-ecs-aws-ecs-service"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveConnectionCount | ActiveConnectionCount | Histogram | ClusterName, DiscoveryName, ServiceName | 
| CPUUtilization | CPUUtilization | Histogram | ClusterName, ServiceName | 
| ClientTLSNegotiationErrorCount | ClientTLSNegotiationErrorCount | Sum | ClusterName, DiscoveryName, ServiceName | 
| EBSFilesystemUtilization | EBSFilesystemUtilization | Histogram | ClusterName, ServiceName | 
| GrpcRequestCount | GrpcRequestCount | Sum | ClusterName, DiscoveryName, ServiceName | 
| HTTPCode\_Target\_2XX\_Count | HTTPCode\_Target\_2XX\_Count | Sum | ClusterName, ServiceName, TargetDiscoveryName | 
| HTTPCode\_Target\_3XX\_Count | HTTPCode\_Target\_3XX\_Count | Sum | ClusterName, ServiceName, TargetDiscoveryName | 
| HTTPCode\_Target\_4XX\_Count | HTTPCode\_Target\_4XX\_Count | Sum | ClusterName, ServiceName, TargetDiscoveryName | 
| HTTPCode\_Target\_5XX\_Count | HTTPCode\_Target\_5XX\_Count | Sum | ClusterName, ServiceName, TargetDiscoveryName | 
| LiveTaskCount | LiveTaskCount | Histogram | ClusterName, ServiceName | 
| MemoryUtilization | MemoryUtilization | Histogram | ClusterName, ServiceName | 
| NewConnectionCount | NewConnectionCount | Sum | ClusterName, DiscoveryName, ServiceName | 
| ProcessedBytes | ProcessedBytes | Sum | ClusterName, DiscoveryName, ServiceName | 
| RequestCount | RequestCount | Sum | ClusterName, DiscoveryName, ServiceName | 
| RequestCountPerTarget | RequestCountPerTarget | Histogram | ClusterName, ServiceName, TargetDiscoveryName | 
| TargetProcessedBytes | TargetProcessedBytes | Sum | ClusterName, ServiceName, TargetDiscoveryName | 
| TargetResponseTime | TargetResponseTime | Histogram | ClusterName, ServiceName, TargetDiscoveryName | 
| TargetTLSNegotiationErrorCount | TargetTLSNegotiationErrorCount | Sum | ClusterName, ServiceName, TargetDiscoveryName | 

## AWS/EFS
<a name="otel-enrichment-ns-aws-efs"></a>

The `AWS/EFS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/elasticfilesystem`. All enriched instruments use Delta temporality.
+ [AWS::EFS::FileSystem](#otel-enrichment-aws-efs-aws-efs-filesystem)

### AWS::EFS::FileSystem
<a name="otel-enrichment-aws-efs-aws-efs-filesystem"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BurstCreditBalance | BurstCreditBalance | Histogram | FileSystemId | 
| ClientConnections | ClientConnections | Histogram | FileSystemId | 
| DataReadIOBytes | DataReadIOBytes | Sum | FileSystemId | 
| DataWriteIOBytes | DataWriteIOBytes | Sum | FileSystemId | 
| MetadataIOBytes | MetadataIOBytes | Sum | FileSystemId | 
| MeteredIOBytes | MeteredIOBytes | Sum | FileSystemId | 
| PercentIOLimit | PercentIOLimit | Histogram | FileSystemId | 
| PermittedThroughput | PermittedThroughput | Histogram | FileSystemId | 
| StorageBytes | StorageBytes | Histogram | FileSystemId, StorageClass | 
| TimeSinceLastSync | TimeSinceLastSync | Histogram | DestinationFileSystemId, FileSystemId | 
| TotalIOBytes | TotalIOBytes | Sum | FileSystemId | 

## AWS/EKS
<a name="otel-enrichment-ns-aws-eks"></a>

The `AWS/EKS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/eks`. All enriched instruments use Delta temporality.
+ [AWS::EKS::Cluster](#otel-enrichment-aws-eks-aws-eks-cluster)

### AWS::EKS::Cluster
<a name="otel-enrichment-aws-eks-aws-eks-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| apiserver\_admission\_webhook\_rejection\_count\_ADMIT | apiserver\_admission\_webhook\_rejection\_count\_ADMIT | Sum | ClusterName | 
| apiserver\_admission\_webhook\_rejection\_count\_VALIDATING | apiserver\_admission\_webhook\_rejection\_count\_VALIDATING | Sum | ClusterName | 
| apiserver\_admission\_webhook\_request\_total | apiserver\_admission\_webhook\_request\_total | Sum | ClusterName | 
| apiserver\_admission\_webhook\_request\_total\_ADMIT | apiserver\_admission\_webhook\_request\_total\_ADMIT | Sum | ClusterName | 
| apiserver\_admission\_webhook\_request\_total\_VALIDATING | apiserver\_admission\_webhook\_request\_total\_VALIDATING | Sum | ClusterName | 
| apiserver\_current\_inflight\_requests\_MUTATING | apiserver\_current\_inflight\_requests\_MUTATING | Histogram | ClusterName | 
| apiserver\_current\_inflight\_requests\_READONLY | apiserver\_current\_inflight\_requests\_READONLY | Histogram | ClusterName | 
| apiserver\_flowcontrol\_current\_executing\_seats | apiserver\_flowcontrol\_current\_executing\_seats | Histogram | ClusterName | 
| apiserver\_request\_duration\_seconds\_DELETE\_P99 | apiserver\_request\_duration\_seconds\_DELETE\_P99 | Histogram | ClusterName | 
| apiserver\_request\_duration\_seconds\_GET\_P99 | apiserver\_request\_duration\_seconds\_GET\_P99 | Histogram | ClusterName | 
| apiserver\_request\_duration\_seconds\_LIST\_P99 | apiserver\_request\_duration\_seconds\_LIST\_P99 | Histogram | ClusterName | 
| apiserver\_request\_duration\_seconds\_PATCH\_P99 | apiserver\_request\_duration\_seconds\_PATCH\_P99 | Histogram | ClusterName | 
| apiserver\_request\_duration\_seconds\_POST\_P99 | apiserver\_request\_duration\_seconds\_POST\_P99 | Histogram | ClusterName | 
| apiserver\_request\_duration\_seconds\_PUT\_P99 | apiserver\_request\_duration\_seconds\_PUT\_P99 | Histogram | ClusterName | 
| apiserver\_request\_total | apiserver\_request\_total | Sum | ClusterName | 
| apiserver\_request\_total\_429 | apiserver\_request\_total\_429 | Sum | ClusterName | 
| apiserver\_request\_total\_4XX | apiserver\_request\_total\_4XX | Sum | ClusterName | 
| apiserver\_request\_total\_5XX | apiserver\_request\_total\_5XX | Sum | ClusterName | 
| apiserver\_request\_total\_LIST\_PODS | apiserver\_request\_total\_LIST\_PODS | Sum | ClusterName | 
| apiserver\_storage\_size\_bytes | apiserver\_storage\_size\_bytes | Histogram | ClusterName | 
| etcd\_mvcc\_db\_total\_size\_in\_use\_in\_bytes | etcd\_mvcc\_db\_total\_size\_in\_use\_in\_bytes | Histogram | ClusterName | 
| scheduler\_pending\_pods | scheduler\_pending\_pods | Histogram | ClusterName | 
| scheduler\_pending\_pods\_ACTIVEQ | scheduler\_pending\_pods\_ACTIVEQ | Histogram | ClusterName | 
| scheduler\_pending\_pods\_BACKOFF | scheduler\_pending\_pods\_BACKOFF | Histogram | ClusterName | 
| scheduler\_pending\_pods\_GATED | scheduler\_pending\_pods\_GATED | Histogram | ClusterName | 
| scheduler\_pending\_pods\_UNSCHEDULABLE | scheduler\_pending\_pods\_UNSCHEDULABLE | Histogram | ClusterName | 
| scheduler\_schedule\_attempts\_ERROR | scheduler\_schedule\_attempts\_ERROR | Sum | ClusterName | 
| scheduler\_schedule\_attempts\_SCHEDULED | scheduler\_schedule\_attempts\_SCHEDULED | Sum | ClusterName | 
| scheduler\_schedule\_attempts\_UNSCHEDULABLE | scheduler\_schedule\_attempts\_UNSCHEDULABLE | Sum | ClusterName | 
| scheduler\_schedule\_attempts\_total | scheduler\_schedule\_attempts\_total | Sum | ClusterName | 

## AWS/ELB
<a name="otel-enrichment-ns-aws-elb"></a>

The `AWS/ELB` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/elasticloadbalancing`. All enriched instruments use Delta temporality.
+ [AWS::ElasticLoadBalancing::LoadBalancer](#otel-enrichment-aws-elb-aws-elasticloadbalancing-loadbalancer)

### AWS::ElasticLoadBalancing::LoadBalancer
<a name="otel-enrichment-aws-elb-aws-elasticloadbalancing-loadbalancer"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BackendConnectionErrors | BackendConnectionErrors | Sum | AvailabilityZone, LoadBalancerName | 
| DesyncMitigationMode\_NonCompliant\_Request\_Count | DesyncMitigationMode\_NonCompliant\_Request\_Count | Sum | AvailabilityZone, LoadBalancerName | 
| EstimatedALBActiveConnectionCount | EstimatedALBActiveConnectionCount | Histogram | LoadBalancerName | 
| EstimatedALBConsumedLCUs | EstimatedALBConsumedLCUs | Histogram | LoadBalancerName | 
| EstimatedALBNewConnectionCount | EstimatedALBNewConnectionCount | Sum | LoadBalancerName | 
| EstimatedProcessedBytes | EstimatedProcessedBytes | Sum | LoadBalancerName | 
| HTTPCode\_Backend\_2XX | HTTPCode\_Backend\_2XX | Sum | AvailabilityZone, LoadBalancerName | 
| HTTPCode\_Backend\_3XX | HTTPCode\_Backend\_3XX | Sum | AvailabilityZone, LoadBalancerName | 
| HTTPCode\_Backend\_4XX | HTTPCode\_Backend\_4XX | Sum | AvailabilityZone, LoadBalancerName | 
| HTTPCode\_Backend\_5XX | HTTPCode\_Backend\_5XX | Sum | AvailabilityZone, LoadBalancerName | 
| HTTPCode\_ELB\_4XX | HTTPCode\_ELB\_4XX | Sum | AvailabilityZone, LoadBalancerName | 
| HTTPCode\_ELB\_5XX | HTTPCode\_ELB\_5XX | Sum | AvailabilityZone, LoadBalancerName | 
| HealthyHostCount | HealthyHostCount | Histogram | AvailabilityZone, LoadBalancerName | 
| Latency | Latency | Histogram | AvailabilityZone, LoadBalancerName | 
| RequestCount | RequestCount | Sum | AvailabilityZone, LoadBalancerName | 
| SpilloverCount | SpilloverCount | Sum | AvailabilityZone, LoadBalancerName | 
| SurgeQueueLength | SurgeQueueLength | Histogram | AvailabilityZone, LoadBalancerName | 
| UnHealthyHostCount | UnHealthyHostCount | Histogram | AvailabilityZone, LoadBalancerName | 

## AWS/EMRServerless
<a name="otel-enrichment-ns-aws-emrserverless"></a>

The `AWS/EMRServerless` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/emr-serverless`. All enriched instruments use Delta temporality.
+ [AWS::EMRServerless::Application](#otel-enrichment-aws-emrserverless-aws-emrserverless-application)

### AWS::EMRServerless::Application
<a name="otel-enrichment-aws-emrserverless-aws-emrserverless-application"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CPUAllocated | CPUAllocated | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, WorkerType | 
| CancelledJobs | CancelledJobs | Sum | ApplicationId, ApplicationName | 
| CancellingJobs | CancellingJobs | Histogram | ApplicationId, ApplicationName | 
| FailedJobs | FailedJobs | Sum | ApplicationId, ApplicationName | 
| IdleWorkerCount | IdleWorkerCount | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, WorkerType | 
| MaxCPUAllowed | MaxCPUAllowed | Histogram | ApplicationId, ApplicationName | 
| MaxMemoryAllowed | MaxMemoryAllowed | Histogram | ApplicationId, ApplicationName | 
| MaxStorageAllowed | MaxStorageAllowed | Histogram | ApplicationId, ApplicationName | 
| MemoryAllocated | MemoryAllocated | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, WorkerType | 
| PendingCreationWorkerCount | PendingCreationWorkerCount | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, WorkerType | 
| PendingJobs | PendingJobs | Histogram | ApplicationId, ApplicationName | 
| RunningJobs | RunningJobs | Histogram | ApplicationId, ApplicationName | 
| RunningWorkerCount | RunningWorkerCount | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, WorkerType | 
| ScheduledJobs | ScheduledJobs | Histogram | ApplicationId, ApplicationName | 
| StorageAllocated | StorageAllocated | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, WorkerType | 
| SubmittedJobs | SubmittedJobs | Sum | ApplicationId, ApplicationName | 
| SuccessJobs | SuccessJobs | Sum | ApplicationId, ApplicationName | 
| TotalWorkerCount | TotalWorkerCount | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, WorkerType | 
| WorkerCpuAllocated | WorkerCpuAllocated | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, JobId, JobName, WorkerType | 
| WorkerCpuUsed | WorkerCpuUsed | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, JobId, JobName, WorkerType | 
| WorkerEphemeralStorageAllocated | WorkerEphemeralStorageAllocated | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, JobId, JobName, WorkerType | 
| WorkerEphemeralStorageUsed | WorkerEphemeralStorageUsed | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, JobId, JobName, WorkerType | 
| WorkerMemoryAllocated | WorkerMemoryAllocated | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, JobId, JobName, WorkerType | 
| WorkerMemoryUsed | WorkerMemoryUsed | Histogram | ApplicationId, ApplicationName, CapacityAllocationType, JobId, JobName, WorkerType | 
| WorkerStorageReadBytes | WorkerStorageReadBytes | Sum | ApplicationId, ApplicationName, CapacityAllocationType, JobId, JobName, WorkerType | 
| WorkerStorageWriteBytes | WorkerStorageWriteBytes | Sum | ApplicationId, ApplicationName, CapacityAllocationType, JobId, JobName, WorkerType | 

## AWS/ES
<a name="otel-enrichment-ns-aws-es"></a>

The `AWS/ES` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/es`. All enriched instruments use Delta temporality.
+ [AWS::OpenSearchService::Domain](#otel-enrichment-aws-es-aws-opensearchservice-domain)

### AWS::OpenSearchService::Domain
<a name="otel-enrichment-aws-es-aws-opensearchservice-domain"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 2xx | 2xx | Sum | ClientId, DomainName | 
| 3xx | 3xx | Sum | ClientId, DomainName | 
| 4xx | 4xx | Sum | ClientId, DomainName | 
| 5xx | 5xx | Sum | ClientId, DomainName | 
| ADAnomalyDetectorsIndexStatus.red | ADAnomalyDetectorsIndexStatus.red | Histogram | ClientId, DomainName | 
| ADAnomalyDetectorsIndexStatusIndexExists | ADAnomalyDetectorsIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| ADAnomalyResultsIndexStatus.red | ADAnomalyResultsIndexStatus.red | Histogram | ClientId, DomainName | 
| ADAnomalyResultsIndexStatusIndexExists | ADAnomalyResultsIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| ADExecuteFailureCount | ADExecuteFailureCount | Sum | ClientId, DomainName, NodeId | 
| ADExecuteRequestCount | ADExecuteRequestCount | Sum | ClientId, DomainName, NodeId | 
| ADHCExecuteFailureCount | ADHCExecuteFailureCount | Sum | ClientId, DomainName, NodeId | 
| ADHCExecuteRequestCount | ADHCExecuteRequestCount | Sum | ClientId, DomainName, NodeId | 
| ADModelsCheckpointIndexStatus.red | ADModelsCheckpointIndexStatus.red | Histogram | ClientId, DomainName | 
| ADModelsCheckpointIndexStatusIndexExists | ADModelsCheckpointIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| ADPluginUnhealthy | ADPluginUnhealthy | Histogram | ClientId, DomainName | 
| ActiveDataNode | ActiveDataNode | Histogram | ClientId, DomainName, NodeId | 
| AlertingDegraded | AlertingDegraded | Histogram | ClientId, DomainName | 
| AlertingIndexExists | AlertingIndexExists | Histogram | ClientId, DomainName | 
| AlertingIndexStatus.green | AlertingIndexStatus.green | Histogram | ClientId, DomainName | 
| AlertingIndexStatus.red | AlertingIndexStatus.red | Histogram | ClientId, DomainName | 
| AlertingIndexStatus.yellow | AlertingIndexStatus.yellow | Histogram | ClientId, DomainName | 
| AlertingNodesNotOnSchedule | AlertingNodesNotOnSchedule | Histogram | ClientId, DomainName | 
| AlertingNodesOnSchedule | AlertingNodesOnSchedule | Histogram | ClientId, DomainName | 
| AlertingScheduledJobEnabled | AlertingScheduledJobEnabled | Histogram | ClientId, DomainName | 
| AsyncQueryCancelApiFailedRequestCusErrCount | AsyncQueryCancelApiFailedRequestCusErrCount | Sum | ClientId, DomainName | 
| AsyncQueryCancelApiFailedRequestSysErrCount | AsyncQueryCancelApiFailedRequestSysErrCount | Sum | ClientId, DomainName | 
| AsyncQueryCancelApiRequestCount | AsyncQueryCancelApiRequestCount | Sum | ClientId, DomainName | 
| AsyncQueryCreateApiFailedRequestCusErrCount | AsyncQueryCreateApiFailedRequestCusErrCount | Sum | ClientId, DomainName | 
| AsyncQueryCreateApiFailedRequestSysErrCount | AsyncQueryCreateApiFailedRequestSysErrCount | Sum | ClientId, DomainName | 
| AsyncQueryCreateApiRequestCount | AsyncQueryCreateApiRequestCount | Sum | ClientId, DomainName | 
| AsyncQueryGetApiFailedRequestCusErrCount | AsyncQueryGetApiFailedRequestCusErrCount | Sum | ClientId, DomainName | 
| AsyncQueryGetApiFailedRequestSysErrCount | AsyncQueryGetApiFailedRequestSysErrCount | Sum | ClientId, DomainName | 
| AsyncQueryGetApiRequestCount | AsyncQueryGetApiRequestCount | Sum | ClientId, DomainName | 
| AsynchronousSearchCancelled | AsynchronousSearchCancelled | Sum | ClientId, DomainName, NodeId | 
| AsynchronousSearchCompletionRate | AsynchronousSearchCompletionRate | Sum | ClientId, DomainName, NodeId | 
| AsynchronousSearchFailureRate | AsynchronousSearchFailureRate | Sum | ClientId, DomainName, NodeId | 
| AsynchronousSearchInitializedRate | AsynchronousSearchInitializedRate | Sum | ClientId, DomainName, NodeId | 
| AsynchronousSearchMaxRunningTime | AsynchronousSearchMaxRunningTime | Histogram | ClientId, DomainName, NodeId | 
| AsynchronousSearchPersistFailedRate | AsynchronousSearchPersistFailedRate | Sum | ClientId, DomainName, NodeId | 
| AsynchronousSearchPersistRate | AsynchronousSearchPersistRate | Sum | ClientId, DomainName, NodeId | 
| AsynchronousSearchRejected | AsynchronousSearchRejected | Sum | ClientId, DomainName, NodeId | 
| AsynchronousSearchRunningCurrent | AsynchronousSearchRunningCurrent | Histogram | ClientId, DomainName, NodeId | 
| AsynchronousSearchStoreHealthRed | AsynchronousSearchStoreHealthRed | Histogram | ClientId, DomainName | 
| AsynchronousSearchStoreSize | AsynchronousSearchStoreSize | Histogram | ClientId, DomainName | 
| AsynchronousSearchStoredResponseCount | AsynchronousSearchStoredResponseCount | Histogram | ClientId, DomainName | 
| AsynchronousSearchSubmissionRate | AsynchronousSearchSubmissionRate | Sum | ClientId, DomainName, NodeId | 
| AutoFollowLeaderCallFailure | AutoFollowLeaderCallFailure | Histogram | ClientId, DomainName, LeaderAlias | 
| AutoFollowNumFailedStartReplication | AutoFollowNumFailedStartReplication | Sum | ClientId, DomainName, LeaderAlias | 
| AutoFollowNumSuccessStartReplication | AutoFollowNumSuccessStartReplication | Sum | ClientId, DomainName | 
| AutoTuneChangesHistoryHeapSize | AutoTuneChangesHistoryHeapSize | Histogram | AutotuningType, ClientId, DomainName, TargetId | 
| AutoTuneFailed | AutoTuneFailed | Sum | AutotuningType, ClientId, DomainName, TargetId | 
| AutoTuneSucceeded | AutoTuneSucceeded | Sum | AutotuningType, ClientId, DomainName, TargetId | 
| AutoTuneValue | AutoTuneValue | Histogram | AutotuningType, ClientId, DomainName, TargetId | 
| AutomatedSnapshotFailure | AutomatedSnapshotFailure | Histogram | ClientId, DomainName | 
| AvgPointInTimeAliveTime | AvgPointInTimeAliveTime | Histogram | ClientId, DomainName | 
| BurstBalance | BurstBalance | Histogram | ClientId, DomainName, NodeId | 
| CPUCreditBalance | CPUCreditBalance | Histogram | ClientId, DomainName | 
| CPUUtilization | CPUUtilization | Histogram | ClientId, DomainName, NodeId | 
| CanMatchCurrent | CanMatchCurrent | Histogram | ClientId, DomainName, NodeId | 
| CanMatchTimeInMillis | CanMatchTimeInMillis | Histogram | ClientId, DomainName, NodeId | 
| CanMatchTotal | CanMatchTotal | Sum | ClientId, DomainName, NodeId | 
| ClusterIndexWritesBlocked | ClusterIndexWritesBlocked | Histogram | ClientId, DomainName | 
| ClusterStatus.green | ClusterStatus.green | Histogram | ClientId, DomainName | 
| ClusterStatus.red | ClusterStatus.red | Histogram | ClientId, DomainName | 
| ClusterStatus.yellow | ClusterStatus.yellow | Histogram | ClientId, DomainName | 
| ClusterUsedSpace | ClusterUsedSpace | Histogram | ClientId, DomainName | 
| ColdStorageSpaceUtilization | ColdStorageSpaceUtilization | Histogram | ClientId, DomainName | 
| ColdToWarmMigrationFailureCount | ColdToWarmMigrationFailureCount | Sum | ClientId, DomainName | 
| ColdToWarmMigrationLatency | ColdToWarmMigrationLatency | Histogram | ClientId, DomainName | 
| ColdToWarmMigrationQueueSize | ColdToWarmMigrationQueueSize | Histogram | ClientId, DomainName | 
| ColdToWarmMigrationSuccessCount | ColdToWarmMigrationSuccessCount | Sum | ClientId, DomainName | 
| ComponentTemplateCount | ComponentTemplateCount | Histogram | ClientId, DomainName | 
| ConcurrentSearchLatency | ConcurrentSearchLatency | Histogram | ClientId, DomainName, NodeId | 
| ConcurrentSearchRate | ConcurrentSearchRate | Sum | ClientId, DomainName, NodeId | 
| CoordinatingWriteRejected | CoordinatingWriteRejected | Sum | ClientId, DomainName, NodeId | 
| CoordinatorCPUUtilization | CoordinatorCPUUtilization | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorFreeStorageSpace | CoordinatorFreeStorageSpace | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorJVMGCOldCollectionCount | CoordinatorJVMGCOldCollectionCount | Sum | ClientId, DomainName, NodeId | 
| CoordinatorJVMGCOldCollectionTime | CoordinatorJVMGCOldCollectionTime | Sum | ClientId, DomainName, NodeId | 
| CoordinatorJVMGCYoungCollectionCount | CoordinatorJVMGCYoungCollectionCount | Sum | ClientId, DomainName, NodeId | 
| CoordinatorJVMGCYoungCollectionTime | CoordinatorJVMGCYoungCollectionTime | Sum | ClientId, DomainName, NodeId | 
| CoordinatorJVMMemoryPressure | CoordinatorJVMMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorOldGenJVMMemoryPressure | CoordinatorOldGenJVMMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorSysMemoryUtilization | CoordinatorSysMemoryUtilization | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolForce\_mergeQueue | CoordinatorThreadpoolForce\_mergeQueue | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolForce\_mergeRejected | CoordinatorThreadpoolForce\_mergeRejected | Sum | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolForce\_mergeThreads | CoordinatorThreadpoolForce\_mergeThreads | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolIndexQueue | CoordinatorThreadpoolIndexQueue | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolIndexRejected | CoordinatorThreadpoolIndexRejected | Sum | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolIndexThreads | CoordinatorThreadpoolIndexThreads | Histogram | ClientId, DomainName | 
| CoordinatorThreadpoolOpendistro\_monitor\_runnerQueue | CoordinatorThreadpoolOpendistro\_monitor\_runnerQueue | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolOpendistro\_monitor\_runnerRejected | CoordinatorThreadpoolOpendistro\_monitor\_runnerRejected | Sum | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolOpendistro\_monitor\_runnerThreads | CoordinatorThreadpoolOpendistro\_monitor\_runnerThreads | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolSearchQueue | CoordinatorThreadpoolSearchQueue | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolSearchRejected | CoordinatorThreadpoolSearchRejected | Sum | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolSearchThreads | CoordinatorThreadpoolSearchThreads | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolWriteQueue | CoordinatorThreadpoolWriteQueue | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolWriteRejected | CoordinatorThreadpoolWriteRejected | Sum | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolWriteThreads | CoordinatorThreadpoolWriteThreads | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolsql-workerQueue | CoordinatorThreadpoolsql-workerQueue | Histogram | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolsql-workerRejected | CoordinatorThreadpoolsql-workerRejected | Sum | ClientId, DomainName, NodeId | 
| CoordinatorThreadpoolsql-workerThreads | CoordinatorThreadpoolsql-workerThreads | Histogram | ClientId, DomainName, NodeId | 
| CrossClusterInboundReplicationRequests | CrossClusterInboundReplicationRequests | Sum | ClientId, ConnectionId, DomainName | 
| CrossClusterInboundRequests | CrossClusterInboundRequests | Sum | ClientId, ConnectionId, DomainName | 
| CrossClusterInboundSearchRequests | CrossClusterInboundSearchRequests | Sum | ClientId, ConnectionId, DomainName | 
| CrossClusterOutboundConnections | CrossClusterOutboundConnections | Histogram | ClientId, ConnectionId, DomainName | 
| CrossClusterOutboundReplicationRequests | CrossClusterOutboundReplicationRequests | Sum | ClientId, ConnectionId, DomainName | 
| CrossClusterOutboundRequests | CrossClusterOutboundRequests | Sum | ClientId, ConnectionId, DomainName | 
| CrossClusterOutboundSearchRequests | CrossClusterOutboundSearchRequests | Sum | ClientId, ConnectionId, DomainName | 
| CurrentPointInTime | CurrentPointInTime | Histogram | ClientId, DomainName, NodeId | 
| DataNodes | DataNodes | Histogram | ActiveAZ, ClientId, DomainName | 
| DataNodesShards.active | DataNodesShards.active | Histogram | ActiveAZ, ClientId, DomainName | 
| DataNodesShards.initialising | DataNodesShards.initialising | Histogram | ActiveAZ, ClientId, DomainName | 
| DataNodesShards.relocating | DataNodesShards.relocating | Histogram | ActiveAZ, ClientId, DomainName | 
| DataNodesShards.unassigned | DataNodesShards.unassigned | Histogram | ActiveAZ, ClientId, DomainName | 
| DeletedDocuments | DeletedDocuments | Histogram | ClientId, DomainName | 
| DfsPreQueryCurrent | DfsPreQueryCurrent | Histogram | ClientId, DomainName, NodeId | 
| DfsPreQueryTimeInMillis | DfsPreQueryTimeInMillis | Histogram | ClientId, DomainName, NodeId | 
| DfsPreQueryTotal | DfsPreQueryTotal | Sum | ClientId, DomainName, NodeId | 
| DfsQueryCurrent | DfsQueryCurrent | Histogram | ClientId, DomainName, NodeId | 
| DfsQueryTimeInMillis | DfsQueryTimeInMillis | Histogram | ClientId, DomainName, NodeId | 
| DfsQueryTotal | DfsQueryTotal | Sum | ClientId, DomainName, NodeId | 
| DiskQueueDepth | DiskQueueDepth | Histogram | ClientId, DomainName | 
| ESReportingFailedRequestSysErrCount | ESReportingFailedRequestSysErrCount | Sum | ClientId, DomainName | 
| ESReportingFailedRequestUserErrCount | ESReportingFailedRequestUserErrCount | Sum | ClientId, DomainName | 
| ESReportingRequestCount | ESReportingRequestCount | Sum | ClientId, DomainName | 
| ESReportingSuccessCount | ESReportingSuccessCount | Sum | ClientId, DomainName | 
| ElasticsearchRequests | ElasticsearchRequests | Sum | ClientId, DomainName | 
| EnforcedWorkloadGroupCount | EnforcedWorkloadGroupCount | Histogram | ClientId, DomainName | 
| ExpandCurrent | ExpandCurrent | Histogram | ClientId, DomainName, NodeId | 
| ExpandTimeInMillis | ExpandTimeInMillis | Histogram | ClientId, DomainName, NodeId | 
| ExpandTotal | ExpandTotal | Sum | ClientId, DomainName, NodeId | 
| FetchCurrent | FetchCurrent | Histogram | ClientId, DomainName, NodeId | 
| FetchLatency | FetchLatency | Histogram | ClientId, DomainName, NodeId | 
| FetchRate | FetchRate | Histogram | ClientId, DomainName, NodeId | 
| FetchTimeInMillis | FetchTimeInMillis | Histogram | ClientId, DomainName, NodeId | 
| FetchTotal | FetchTotal | Sum | ClientId, DomainName, NodeId | 
| FollowerCheckPoint | FollowerCheckPoint | Histogram | ClientId, ConnectionId, DomainName | 
| ForecastCheckpointIndexStatus.red | ForecastCheckpointIndexStatus.red | Histogram | ClientId, DomainName | 
| ForecastCheckpointIndexStatusIndexExists | ForecastCheckpointIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| ForecastConfigIndexStatus.red | ForecastConfigIndexStatus.red | Histogram | ClientId, DomainName | 
| ForecastConfigIndexStatusIndexExists | ForecastConfigIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| ForecastExecuteFailureCount | ForecastExecuteFailureCount | Sum | ClientId, DomainName, NodeId | 
| ForecastExecuteRequestCount | ForecastExecuteRequestCount | Sum | ClientId, DomainName, NodeId | 
| ForecastHCExecuteFailureCount | ForecastHCExecuteFailureCount | Sum | ClientId, DomainName, NodeId | 
| ForecastHCExecuteRequestCount | ForecastHCExecuteRequestCount | Sum | ClientId, DomainName, NodeId | 
| ForecastModelCorruptionCount | ForecastModelCorruptionCount | Sum | ClientId, DomainName, NodeId | 
| ForecastResultsIndexStatus.red | ForecastResultsIndexStatus.red | Histogram | ClientId, DomainName | 
| ForecastResultsIndexStatusIndexExists | ForecastResultsIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| ForecastStateIndexStatus.red | ForecastStateIndexStatus.red | Histogram | ClientId, DomainName | 
| ForecastStateIndexStatusIndexExists | ForecastStateIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| ForecastUnhealthy | ForecastUnhealthy | Histogram | ClientId, DomainName | 
| ForecasterCount | ForecasterCount | Histogram | ClientId, DomainName | 
| FreeStorageSpace | FreeStorageSpace | Histogram | ClientId, DomainName, NodeId | 
| HCForecasterCount | HCForecasterCount | Histogram | ClientId, DomainName | 
| HasActivePointInTime | HasActivePointInTime | Histogram | ClientId, DomainName | 
| HasUsedPointInTime | HasUsedPointInTime | Histogram | ClientId, DomainName | 
| HighSwapUsage | HighSwapUsage | Histogram | ClientId, DomainName, NodeId | 
| HotStorageSpaceUtilization | HotStorageSpaceUtilization | Histogram | ClientId, DomainName | 
| HotToWarmMigrationFailureCount | HotToWarmMigrationFailureCount | Sum | ClientId, DomainName | 
| HotToWarmMigrationForceMergeLatency | HotToWarmMigrationForceMergeLatency | Histogram | ClientId, DomainName | 
| HotToWarmMigrationProcessingLatency | HotToWarmMigrationProcessingLatency | Histogram | ClientId, DomainName | 
| HotToWarmMigrationQueueSize | HotToWarmMigrationQueueSize | Histogram | ClientId, DomainName | 
| HotToWarmMigrationSnapshotLatency | HotToWarmMigrationSnapshotLatency | Histogram | ClientId, DomainName | 
| HotToWarmMigrationSuccessCount | HotToWarmMigrationSuccessCount | Sum | ClientId, DomainName | 
| HotToWarmMigrationSuccessLatency | HotToWarmMigrationSuccessLatency | Histogram | ClientId, DomainName | 
| ISMPolicyCount | ISMPolicyCount | Histogram | ClientId, DomainName | 
| InFlightFetches | InFlightFetches | Histogram | ClientId, DomainName | 
| IndexingLatency | IndexingLatency | Histogram | ClientId, DomainName, NodeId | 
| IndexingRate | IndexingRate | Sum | ClientId, DomainName, NodeId | 
| InvalidHostHeaderRequests | InvalidHostHeaderRequests | Sum | ClientId, DomainName | 
| IopsThrottle | IopsThrottle | Histogram | ClientId, DomainName, NodeId | 
| JVMGCOldCollectionCount | JVMGCOldCollectionCount | Sum | ClientId, DomainName, NodeId | 
| JVMGCOldCollectionTime | JVMGCOldCollectionTime | Sum | ClientId, DomainName, NodeId | 
| JVMGCYoungCollectionCount | JVMGCYoungCollectionCount | Sum | ClientId, DomainName, NodeId | 
| JVMGCYoungCollectionTime | JVMGCYoungCollectionTime | Sum | ClientId, DomainName, NodeId | 
| JVMMemoryPressure | JVMMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| KMSKeyError | KMSKeyError | Histogram | ClientId, DomainName | 
| KMSKeyInaccessible | KMSKeyInaccessible | Histogram | ClientId, DomainName | 
| KNNCacheCapacityReached | KNNCacheCapacityReached | Histogram | ClientId, DomainName, NodeId | 
| KNNCircuitBreakerTriggered | KNNCircuitBreakerTriggered | Histogram | ClientId, DomainName | 
| KNNEvictionCount | KNNEvictionCount | Sum | ClientId, DomainName, NodeId | 
| KNNFaissInitialized | KNNFaissInitialized | Histogram | ClientId, DomainName, NodeId | 
| KNNGraphIndexErrors | KNNGraphIndexErrors | Sum | ClientId, DomainName, NodeId | 
| KNNGraphIndexRequests | KNNGraphIndexRequests | Sum | ClientId, DomainName, NodeId | 
| KNNGraphMemoryUsage | KNNGraphMemoryUsage | Histogram | ClientId, DomainName, NodeId | 
| KNNGraphMemoryUsagePercentage | KNNGraphMemoryUsagePercentage | Histogram | ClientId, DomainName, NodeId | 
| KNNGraphQueryErrors | KNNGraphQueryErrors | Sum | ClientId, DomainName, NodeId | 
| KNNGraphQueryRequests | KNNGraphQueryRequests | Sum | ClientId, DomainName, NodeId | 
| KNNHitCount | KNNHitCount | Sum | ClientId, DomainName, NodeId | 
| KNNLoadExceptionCount | KNNLoadExceptionCount | Sum | ClientId, DomainName, NodeId | 
| KNNLoadSuccessCount | KNNLoadSuccessCount | Sum | ClientId, DomainName, NodeId | 
| KNNLuceneInitialized | KNNLuceneInitialized | Histogram | ClientId, DomainName, NodeId | 
| KNNMissCount | KNNMissCount | Sum | ClientId, DomainName, NodeId | 
| KNNNmslibInitialized | KNNNmslibInitialized | Histogram | ClientId, DomainName, NodeId | 
| KNNQueryRequests | KNNQueryRequests | Sum | ClientId, DomainName, NodeId | 
| KNNRemoteBuildEnabled | KNNRemoteBuildEnabled | Histogram | ClientId, DomainName | 
| KNNRemoteIndexBuildFailureCount | KNNRemoteIndexBuildFailureCount | Sum | ClientId, DomainName | 
| KNNRemoteIndexBuildSuccessCount | KNNRemoteIndexBuildSuccessCount | Sum | ClientId, DomainName | 
| KNNScriptCompilationErrors | KNNScriptCompilationErrors | Sum | ClientId, DomainName, NodeId | 
| KNNScriptCompilations | KNNScriptCompilations | Sum | ClientId, DomainName, NodeId | 
| KNNScriptQueryErrors | KNNScriptQueryErrors | Sum | ClientId, DomainName, NodeId | 
| KNNScriptQueryRequests | KNNScriptQueryRequests | Sum | ClientId, DomainName, NodeId | 
| KNNTotalLoadTime | KNNTotalLoadTime | Sum | ClientId, DomainName, NodeId | 
| KNNTrainingErrors | KNNTrainingErrors | Sum | ClientId, DomainName, NodeId | 
| KNNTrainingMemoryUsage | KNNTrainingMemoryUsage | Histogram | ClientId, DomainName, NodeId | 
| KNNTrainingMemoryUsagePercentage | KNNTrainingMemoryUsagePercentage | Histogram | ClientId, DomainName, NodeId | 
| KNNTrainingRequests | KNNTrainingRequests | Sum | ClientId, DomainName, NodeId | 
| KibanaConcurrentConnections | KibanaConcurrentConnections | Histogram | ClientId, DomainName, NodeId | 
| KibanaHealthyNode | KibanaHealthyNode | Histogram | ClientId, DomainName, NodeId | 
| KibanaHealthyNodes | KibanaHealthyNodes | Histogram | ClientId, DomainName | 
| KibanaHeapTotal | KibanaHeapTotal | Histogram | ClientId, DomainName, NodeId | 
| KibanaHeapUsed | KibanaHeapUsed | Histogram | ClientId, DomainName, NodeId | 
| KibanaHeapUtilization | KibanaHeapUtilization | Histogram | ClientId, DomainName, NodeId | 
| KibanaIndexMigrationFailed | KibanaIndexMigrationFailed | Histogram | ClientId, DomainName | 
| KibanaOS1MinuteLoad | KibanaOS1MinuteLoad | Histogram | ClientId, DomainName, NodeId | 
| KibanaRequestTotal | KibanaRequestTotal | Sum | ClientId, DomainName, NodeId | 
| KibanaResponseTimesMaxInMillis | KibanaResponseTimesMaxInMillis | Histogram | ClientId, DomainName, NodeId | 
| LTRFeatureMemoryUsageInBytes | LTRFeatureMemoryUsageInBytes | Histogram | ClientId, DomainName, NodeId | 
| LTRFeaturesetMemoryUsageInBytes | LTRFeaturesetMemoryUsageInBytes | Histogram | ClientId, DomainName, NodeId | 
| LTRModelMemoryUsageInBytes | LTRModelMemoryUsageInBytes | Histogram | ClientId, DomainName, NodeId | 
| LTRPluginUnhealthy | LTRPluginUnhealthy | Histogram | ClientId, DomainName | 
| LTRRequestErrorCount | LTRRequestErrorCount | Sum | ClientId, DomainName, NodeId | 
| LTRRequestTotalCount | LTRRequestTotalCount | Sum | ClientId, DomainName, NodeId | 
| LTRStatus.red | LTRStatus.red | Histogram | ClientId, DomainName | 
| LeaderCheckPoint | LeaderCheckPoint | Histogram | ClientId, DomainName, LeaderAlias | 
| MLCircuitBreakerTriggerCount | MLCircuitBreakerTriggerCount | Sum | ClientId, DomainName, NodeId | 
| MLCommonsPluginUnhealthy | MLCommonsPluginUnhealthy | Histogram | ClientId, DomainName | 
| MLConnectorCount | MLConnectorCount | Histogram | ClientId, DomainName | 
| MLConnectorIndexStatus.red | MLConnectorIndexStatus.red | Histogram | ClientId, DomainName | 
| MLConnectorIndexStatusIndexExists | MLConnectorIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| MLDeployedModelCount | MLDeployedModelCount | Histogram | ClientId, DomainName, NodeId | 
| MLExecutingTaskCount | MLExecutingTaskCount | Histogram | ClientId, DomainName, NodeId | 
| MLFailureCount | MLFailureCount | Sum | ClientId, DomainName, NodeId | 
| MLModelCount | MLModelCount | Histogram | ClientId, DomainName | 
| MLModelIndexStatus.red | MLModelIndexStatus.red | Histogram | ClientId, DomainName | 
| MLModelIndexStatusIndexExists | MLModelIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| MLRequestCount | MLRequestCount | Sum | ClientId, DomainName, NodeId | 
| MLTaskIndexStatus.red | MLTaskIndexStatus.red | Histogram | ClientId, DomainName | 
| MLTaskIndexStatusIndexExists | MLTaskIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| MasterCPUCreditBalance | MasterCPUCreditBalance | Histogram | ClientId, DomainName | 
| MasterCPUUtilization | MasterCPUUtilization | Histogram | ClientId, DomainName, NodeId | 
| MasterFreeStorageSpace | MasterFreeStorageSpace | Histogram | ClientId, DomainName, NodeId | 
| MasterJVMMemoryPressure | MasterJVMMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| MasterOldGenJVMMemoryPressure | MasterOldGenJVMMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| MasterReachableFromNode | MasterReachableFromNode | Histogram | ClientId, DomainName | 
| MasterSysMemoryUtilization | MasterSysMemoryUtilization | Histogram | ClientId, DomainName, NodeId | 
| MaxProvisionedThroughput | MaxProvisionedThroughput | Histogram | ClientId, DomainName, NodeId | 
| MlCircuitBreakerTriggerCount | MlCircuitBreakerTriggerCount | Sum | ClientId, DomainName, NodeId | 
| MlConnectorCount | MlConnectorCount | Histogram | ClientId, DomainName | 
| MlConnectorIndexStatus.red | MlConnectorIndexStatus.red | Histogram | ClientId, DomainName | 
| MlConnectorIndexStatusIndexExists | MlConnectorIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| MlDeployedModelCount | MlDeployedModelCount | Histogram | ClientId, DomainName, NodeId | 
| MlExecutingTaskCount | MlExecutingTaskCount | Histogram | ClientId, DomainName, NodeId | 
| MlFailureCount | MlFailureCount | Sum | ClientId, DomainName, NodeId | 
| MlModelCount | MlModelCount | Histogram | ClientId, DomainName | 
| MlModelIndexStatus.red | MlModelIndexStatus.red | Histogram | ClientId, DomainName | 
| MlModelIndexStatusIndexExists | MlModelIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| MlNodeExecutingTaskCount | MlNodeExecutingTaskCount | Histogram | ClientId, DomainName, NodeId | 
| MlNodeTotalCircuitBreakerTriggerCount | MlNodeTotalCircuitBreakerTriggerCount | Sum | ClientId, DomainName, NodeId | 
| MlNodeTotalFailureCount | MlNodeTotalFailureCount | Sum | ClientId, DomainName, NodeId | 
| MlNodeTotalModelCount | MlNodeTotalModelCount | Histogram | ClientId, DomainName, NodeId | 
| MlNodeTotalRequestCount | MlNodeTotalRequestCount | Sum | ClientId, DomainName, NodeId | 
| MlRequestCount | MlRequestCount | Sum | ClientId, DomainName, NodeId | 
| MlTaskIndexStatus.red | MlTaskIndexStatus.red | Histogram | ClientId, DomainName | 
| MlTaskIndexStatusIndexExists | MlTaskIndexStatusIndexExists | Histogram | ClientId, DomainName | 
| NativeMemoryPressure | NativeMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| NativeRuntimeResidentMemory | NativeRuntimeResidentMemory | Histogram | ClientId, DomainName, NodeId | 
| NativeSearchRuntimeCPUUtilization | NativeSearchRuntimeCPUUtilization | Histogram | ClientId, DomainName, NodeId | 
| Nodes | Nodes | Histogram | ClientId, DomainName | 
| OldGenJVMMemoryPressure | OldGenJVMMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| OpenContexts | OpenContexts | Histogram | ClientId, DomainName, NodeId | 
| OpenContexts-BeagleStone | OpenContexts-BeagleStone | Histogram | ClientId, DomainName | 
| OpenSearchDashboardsConcurrentConnections | OpenSearchDashboardsConcurrentConnections | Histogram | ClientId, DomainName, NodeId | 
| OpenSearchDashboardsHealthyNode | OpenSearchDashboardsHealthyNode | Histogram | ClientId, DomainName, NodeId | 
| OpenSearchDashboardsHealthyNodes | OpenSearchDashboardsHealthyNodes | Histogram | ClientId, DomainName | 
| OpenSearchDashboardsHeapTotal | OpenSearchDashboardsHeapTotal | Histogram | ClientId, DomainName, NodeId | 
| OpenSearchDashboardsHeapUsed | OpenSearchDashboardsHeapUsed | Histogram | ClientId, DomainName, NodeId | 
| OpenSearchDashboardsHeapUtilization | OpenSearchDashboardsHeapUtilization | Histogram | ClientId, DomainName, NodeId | 
| OpenSearchDashboardsIndexMigrationFailed | OpenSearchDashboardsIndexMigrationFailed | Histogram | ClientId, DomainName | 
| OpenSearchDashboardsOS1MinuteLoad | OpenSearchDashboardsOS1MinuteLoad | Histogram | ClientId, DomainName, NodeId | 
| OpenSearchDashboardsRequestTotal | OpenSearchDashboardsRequestTotal | Sum | ClientId, DomainName, NodeId | 
| OpenSearchDashboardsResponseTimesMaxInMillis | OpenSearchDashboardsResponseTimesMaxInMillis | Histogram | ClientId, DomainName, NodeId | 
| OpenSearchRequests | OpenSearchRequests | Sum | ClientId, DomainName | 
| OpensearchDashboardsReportingFailedRequestSysErrCount | OpensearchDashboardsReportingFailedRequestSysErrCount | Sum | ClientId, DomainName | 
| OpensearchDashboardsReportingFailedRequestUserErrCount | OpensearchDashboardsReportingFailedRequestUserErrCount | Sum | ClientId, DomainName | 
| OpensearchDashboardsReportingRequestCount | OpensearchDashboardsReportingRequestCount | Sum | ClientId, DomainName | 
| OpensearchDashboardsReportingSuccessCount | OpensearchDashboardsReportingSuccessCount | Sum | ClientId, DomainName | 
| PPLFailedRequestCountByCusErr | PPLFailedRequestCountByCusErr | Sum | ClientId, DomainName | 
| PPLFailedRequestCountBySysErr | PPLFailedRequestCountBySysErr | Sum | ClientId, DomainName | 
| PPLRequestCount | PPLRequestCount | Sum | ClientId, DomainName | 
| PrimaryWriteRejected | PrimaryWriteRejected | Sum | ClientId, DomainName, NodeId | 
| QueryCurrent | QueryCurrent | Histogram | ClientId, DomainName, NodeId | 
| QueryFailure | QueryFailure | Sum | ClientId, DomainName, NodeId | 
| QueryFailure-BeagleStone | QueryFailure-BeagleStone | Sum | ClientId, DomainName | 
| QuerySuccess | QuerySuccess | Sum | ClientId, DomainName, NodeId | 
| QuerySuccess-BeagleStone | QuerySuccess-BeagleStone | Sum | ClientId, DomainName | 
| QueryTimeInMillis | QueryTimeInMillis | Histogram | ClientId, DomainName, NodeId | 
| QueryTotal | QueryTotal | Sum | ClientId, DomainName, NodeId | 
| ReadIOPS | ReadIOPS | Histogram | ClientId, DomainName, NodeId | 
| ReadIOPSMicroBursting | ReadIOPSMicroBursting | Histogram | ClientId, DomainName, NodeId | 
| ReadLatency | ReadLatency | Histogram | ClientId, DomainName, NodeId | 
| ReadThroughput | ReadThroughput | Histogram | ClientId, DomainName, NodeId | 
| ReadThroughputMicroBursting | ReadThroughputMicroBursting | Histogram | ClientId, DomainName, NodeId | 
| RemoteStorageUsedSpace | RemoteStorageUsedSpace | Histogram | ClientId, DomainName | 
| RemoteStorageWriteRejected | RemoteStorageWriteRejected | Sum | ClientId, DomainName, NodeId | 
| ReplicaWriteRejected | ReplicaWriteRejected | Sum | ClientId, DomainName, NodeId | 
| ReplicationLagMaxTime | ReplicationLagMaxTime | Histogram | ClientId, DomainName, NodeId | 
| ReplicationNumBootstrappingIndices | ReplicationNumBootstrappingIndices | Histogram | ClientId, DomainName | 
| ReplicationNumFailedIndices | ReplicationNumFailedIndices | Histogram | ClientId, DomainName | 
| ReplicationNumIndexTasks | ReplicationNumIndexTasks | Histogram | ClientId, DomainName | 
| ReplicationNumPausedIndices | ReplicationNumPausedIndices | Histogram | ClientId, DomainName | 
| ReplicationNumShardTasks | ReplicationNumShardTasks | Histogram | ClientId, DomainName | 
| ReplicationNumSyncingIndices | ReplicationNumSyncingIndices | Histogram | ClientId, DomainName | 
| ReplicationRate | ReplicationRate | Histogram | ClientId, DomainName, LeaderAlias | 
| SQLDefaultCursorRequestCount | SQLDefaultCursorRequestCount | Sum | ClientId, DomainName | 
| SQLFailedRequestCountByCusErr | SQLFailedRequestCountByCusErr | Sum | ClientId, DomainName | 
| SQLFailedRequestCountBySysErr | SQLFailedRequestCountBySysErr | Sum | ClientId, DomainName | 
| SQLRequestCount | SQLRequestCount | Sum | ClientId, DomainName | 
| SQLUnhealthy | SQLUnhealthy | Histogram | ClientId, DomainName | 
| ScrollCurrent | ScrollCurrent | Histogram | ClientId, DomainName, NodeId | 
| ScrollCurrent-BeagleStone | ScrollCurrent-BeagleStone | Histogram | ClientId, DomainName | 
| ScrollTotal | ScrollTotal | Sum | ClientId, DomainName, NodeId | 
| ScrollTotal-BeagleStone | ScrollTotal-BeagleStone | Sum | ClientId, DomainName | 
| SearchIdleReactivateCountTotal | SearchIdleReactivateCountTotal | Sum | ClientId, DomainName, NodeId | 
| SearchLatency | SearchLatency | Histogram | ClientId, DomainName, NodeId | 
| SearchPipelineRequestFailure | SearchPipelineRequestFailure | Sum | ClientId, DomainName, Processor | 
| SearchPipelineRequestTime | SearchPipelineRequestTime | Histogram | ClientId, DomainName | 
| SearchPipelineUnhealthy | SearchPipelineUnhealthy | Histogram | ClientId, DomainName | 
| SearchRate | SearchRate | Sum | ClientId, DomainName, NodeId | 
| SearchShardTaskCancelled | SearchShardTaskCancelled | Sum | ClientId, DomainName, NodeId | 
| SearchTaskCancelled | SearchTaskCancelled | Sum | ClientId, DomainName, NodeId | 
| SearchableDocuments | SearchableDocuments | Histogram | ClientId, DomainName | 
| SegmentCount | SegmentCount | Histogram | ClientId, DomainName, NodeId | 
| ShardCount | ShardCount | Histogram | ClientId, DomainName, NodeId, ShardRole | 
| Shards.active | Shards.active | Histogram | ClientId, DomainName | 
| Shards.activePrimary | Shards.activePrimary | Histogram | ClientId, DomainName | 
| Shards.delayedUnassigned | Shards.delayedUnassigned | Histogram | ClientId, DomainName | 
| Shards.initializing | Shards.initializing | Histogram | ClientId, DomainName | 
| Shards.relocating | Shards.relocating | Histogram | ClientId, DomainName | 
| Shards.unassigned | Shards.unassigned | Histogram | ClientId, DomainName | 
| SingleStreamForecasterCount | SingleStreamForecasterCount | Histogram | ClientId, DomainName | 
| SnapshotCount | SnapshotCount | Histogram | ClientId, DomainName, Repository | 
| SnapshotFailures | SnapshotFailures | Sum | ClientId, DomainName, Repository | 
| SoftWorkloadGroupCount | SoftWorkloadGroupCount | Histogram | ClientId, DomainName | 
| SysMemoryUtilization | SysMemoryUtilization | Histogram | ClientId, DomainName, NodeId | 
| TLSNegotiationError | TLSNegotiationError | Sum | ClientId, DomainName | 
| ThreadCount | ThreadCount | Histogram | ClientId, DomainName | 
| ThreadpoolBulkQueue | ThreadpoolBulkQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolBulkRejected | ThreadpoolBulkRejected | Sum | ClientId, DomainName, NodeId | 
| ThreadpoolBulkThreads | ThreadpoolBulkThreads | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolForce\_mergeQueue | ThreadpoolForce\_mergeQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolForce\_mergeRejected | ThreadpoolForce\_mergeRejected | Sum | ClientId, DomainName, NodeId | 
| ThreadpoolForce\_mergeThreads | ThreadpoolForce\_mergeThreads | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolIndexQueue | ThreadpoolIndexQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolIndexRejected | ThreadpoolIndexRejected | Sum | ClientId, DomainName, NodeId | 
| ThreadpoolIndexSearcherQueue | ThreadpoolIndexSearcherQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolIndexSearcherRejected | ThreadpoolIndexSearcherRejected | Sum | ClientId, DomainName, NodeId | 
| ThreadpoolIndexSearcherThreads | ThreadpoolIndexSearcherThreads | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolIndexThreads | ThreadpoolIndexThreads | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolMergeQueue | ThreadpoolMergeQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolMergeRejected | ThreadpoolMergeRejected | Sum | ClientId, DomainName, NodeId | 
| ThreadpoolMergeThreads | ThreadpoolMergeThreads | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolNativeSearchCPUQueue | ThreadpoolNativeSearchCPUQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolNativeSearchCPUThreads | ThreadpoolNativeSearchCPUThreads | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolOpendistro\_monitor\_runnerQueue | ThreadpoolOpendistro\_monitor\_runnerQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolOpendistro\_monitor\_runnerRejected | ThreadpoolOpendistro\_monitor\_runnerRejected | Sum | ClientId, DomainName, NodeId | 
| ThreadpoolOpendistro\_monitor\_runnerThreads | ThreadpoolOpendistro\_monitor\_runnerThreads | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolSearchQueue | ThreadpoolSearchQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolSearchRejected | ThreadpoolSearchRejected | Sum | ClientId, DomainName, NodeId | 
| ThreadpoolSearchThreads | ThreadpoolSearchThreads | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolWriteQueue | ThreadpoolWriteQueue | Histogram | ClientId, DomainName, NodeId | 
| ThreadpoolWriteRejected | ThreadpoolWriteRejected | Sum | ClientId, DomainName, NodeId | 
| ThreadpoolWriteThreads | ThreadpoolWriteThreads | Histogram | ClientId, DomainName, NodeId | 
| Threadpoolsql-workerQueue | Threadpoolsql-workerQueue | Histogram | ClientId, DomainName, NodeId | 
| Threadpoolsql-workerRejected | Threadpoolsql-workerRejected | Sum | ClientId, DomainName, NodeId | 
| Threadpoolsql-workerThreads | Threadpoolsql-workerThreads | Histogram | ClientId, DomainName, NodeId | 
| ThroughputThrottle | ThroughputThrottle | Histogram | ClientId, DomainName, NodeId | 
| TookCurrent | TookCurrent | Histogram | ClientId, DomainName, NodeId | 
| TookTimeInMillis | TookTimeInMillis | Histogram | ClientId, DomainName, NodeId | 
| TookTotal | TookTotal | Sum | ClientId, DomainName, NodeId | 
| TotalPointInTime | TotalPointInTime | Histogram | ClientId, DomainName, NodeId | 
| TotalRemoteReindexCallsFailed | TotalRemoteReindexCallsFailed | Sum | ClientId, DomainName, RemoteDomain | 
| TotalRemoteReindexCallsSucceeded | TotalRemoteReindexCallsSucceeded | Sum | ClientId, DomainName, RemoteDomain | 
| VolumeStalledIOCheck | VolumeStalledIOCheck | Histogram | ClientId, DomainName, NodeId | 
| WarmCPUUtilization | WarmCPUUtilization | Histogram | ClientId, DomainName, NodeId | 
| WarmConcurrentSearchLatency | WarmConcurrentSearchLatency | Histogram | ClientId, DomainName, NodeId | 
| WarmConcurrentSearchRate | WarmConcurrentSearchRate | Sum | ClientId, DomainName, NodeId | 
| WarmFreeStorageSpace | WarmFreeStorageSpace | Histogram | ClientId, DomainName, NodeId | 
| WarmIndexingLatency | WarmIndexingLatency | Histogram | ClientId, DomainName, NodeId | 
| WarmIndexingRate | WarmIndexingRate | Histogram | ClientId, DomainName, NodeId | 
| WarmJVMGCOldCollectionCount | WarmJVMGCOldCollectionCount | Sum | ClientId, DomainName, NodeId | 
| WarmJVMGCOldCollectionTime | WarmJVMGCOldCollectionTime | Sum | ClientId, DomainName, NodeId | 
| WarmJVMGCYoungCollectionCount | WarmJVMGCYoungCollectionCount | Sum | ClientId, DomainName, NodeId | 
| WarmJVMGCYoungCollectionTime | WarmJVMGCYoungCollectionTime | Sum | ClientId, DomainName, NodeId | 
| WarmJVMMemoryPressure | WarmJVMMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| WarmNodes | WarmNodes | Histogram | ClientId, DomainName | 
| WarmOldGenJVMMemoryPressure | WarmOldGenJVMMemoryPressure | Histogram | ClientId, DomainName, NodeId | 
| WarmSearchLatency | WarmSearchLatency | Histogram | ClientId, DomainName, NodeId | 
| WarmSearchRate | WarmSearchRate | Sum | ClientId, DomainName, NodeId | 
| WarmSearchableDocuments | WarmSearchableDocuments | Histogram | ClientId, DomainName | 
| WarmStorageSpaceUtilization | WarmStorageSpaceUtilization | Histogram | ClientId, DomainName, NodeId | 
| WarmSysMemoryUtilization | WarmSysMemoryUtilization | Histogram | ClientId, DomainName, NodeId | 
| WarmThreadpoolIndexSearcherQueue | WarmThreadpoolIndexSearcherQueue | Histogram | ClientId, DomainName, NodeId | 
| WarmThreadpoolIndexSearcherRejected | WarmThreadpoolIndexSearcherRejected | Sum | ClientId, DomainName, NodeId | 
| WarmThreadpoolIndexSearcherThreads | WarmThreadpoolIndexSearcherThreads | Histogram | ClientId, DomainName, NodeId | 
| WarmThreadpoolSearchQueue | WarmThreadpoolSearchQueue | Histogram | ClientId, DomainName, NodeId | 
| WarmThreadpoolSearchRejected | WarmThreadpoolSearchRejected | Sum | ClientId, DomainName, NodeId | 
| WarmThreadpoolSearchThreads | WarmThreadpoolSearchThreads | Histogram | ClientId, DomainName, NodeId | 
| WarmToColdMigrationFailureCount | WarmToColdMigrationFailureCount | Sum | ClientId, DomainName | 
| WarmToColdMigrationLatency | WarmToColdMigrationLatency | Histogram | ClientId, DomainName | 
| WarmToColdMigrationQueueSize | WarmToColdMigrationQueueSize | Histogram | ClientId, DomainName | 
| WarmToColdMigrationSuccessCount | WarmToColdMigrationSuccessCount | Sum | ClientId, DomainName | 
| WarmToHotMigrationQueueSize | WarmToHotMigrationQueueSize | Histogram | ClientId, DomainName | 
| WorkloadCPUCancellations | WorkloadCPUCancellations | Sum | ClientId, DomainName | 
| WorkloadCPURejections | WorkloadCPURejections | Sum | ClientId, DomainName | 
| WorkloadManagementEnabled | WorkloadManagementEnabled | Histogram | ClientId, DomainName | 
| WorkloadMemoryCancellations | WorkloadMemoryCancellations | Sum | ClientId, DomainName | 
| WorkloadQueryCompletions | WorkloadQueryCompletions | Sum | ClientId, DomainName | 
| WriteIOPS | WriteIOPS | Histogram | ClientId, DomainName, NodeId | 
| WriteIOPSMicroBursting | WriteIOPSMicroBursting | Histogram | ClientId, DomainName, NodeId | 
| WriteLatency | WriteLatency | Histogram | ClientId, DomainName, NodeId | 
| WriteThroughput | WriteThroughput | Histogram | ClientId, DomainName, NodeId | 
| WriteThroughputMicroBursting | WriteThroughputMicroBursting | Histogram | ClientId, DomainName, NodeId | 
| warmQueryFailure | warmQueryFailure | Sum | ClientId, DomainName, NodeId | 
| warmQuerySuccess | warmQuerySuccess | Sum | ClientId, DomainName, NodeId | 

## AWS/ElastiCache
<a name="otel-enrichment-ns-aws-elasticache"></a>

The `AWS/ElastiCache` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/elasticache`. All enriched instruments use Delta temporality.
+ [AWS::ElastiCache::CacheCluster](#otel-enrichment-aws-elasticache-aws-elasticache-cachecluster)
+ [AWS::ElastiCache::ReplicationGroup](#otel-enrichment-aws-elasticache-aws-elasticache-replicationgroup)
+ [AWS::ElastiCache::ServerlessCache](#otel-enrichment-aws-elasticache-aws-elasticache-serverlesscache)

### AWS::ElastiCache::CacheCluster
<a name="otel-enrichment-aws-elasticache-aws-elasticache-cachecluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveDefragHits | ActiveDefragHits | Sum | CacheClusterId, CacheNodeId | 
| AllocatorFragmentationBytes | AllocatorFragmentationBytes | Histogram | CacheClusterId, CacheNodeId | 
| AllocatorFragmentationRatio | AllocatorFragmentationRatio | Histogram | CacheClusterId, CacheNodeId | 
| AuthenticationFailures | AuthenticationFailures | Sum | CacheClusterId, CacheNodeId | 
| BlockedConnections | BlockedConnections | Histogram | CacheClusterId, CacheNodeId | 
| BytesReadFromDisk | BytesReadFromDisk | Sum | CacheClusterId, CacheNodeId | 
| BytesReadIntoMemcached | BytesReadIntoMemcached | Sum | CacheClusterId, CacheNodeId | 
| BytesUsedForCache | BytesUsedForCache | Histogram | CacheClusterId, CacheNodeId | 
| BytesUsedForCacheItems | BytesUsedForCacheItems | Histogram | CacheClusterId, CacheNodeId | 
| BytesUsedForHash | BytesUsedForHash | Histogram | CacheClusterId, CacheNodeId | 
| BytesWrittenOutFromMemcached | BytesWrittenOutFromMemcached | Sum | CacheClusterId, CacheNodeId | 
| BytesWrittenToDisk | BytesWrittenToDisk | Sum | CacheClusterId, CacheNodeId | 
| CPUCreditBalance | CPUCreditBalance | Histogram | CacheClusterId, CacheNodeId | 
| CPUCreditUsage | CPUCreditUsage | Sum | CacheClusterId, CacheNodeId | 
| CPUUtilization | CPUUtilization | Histogram | CacheClusterId, CacheNodeId | 
| CacheHitRate | CacheHitRate | Histogram | CacheClusterId, CacheNodeId | 
| CacheHits | CacheHits | Sum | CacheClusterId, CacheNodeId | 
| CacheMisses | CacheMisses | Sum | CacheClusterId, CacheNodeId | 
| CasBadval | CasBadval | Sum | CacheClusterId, CacheNodeId | 
| CasHits | CasHits | Sum | CacheClusterId, CacheNodeId | 
| CasMisses | CasMisses | Sum | CacheClusterId, CacheNodeId | 
| ChannelAuthorizationFailures | ChannelAuthorizationFailures | Sum | CacheClusterId, CacheNodeId | 
| ClusterBasedCmds | ClusterBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| ClusterBasedCmdsLatency | ClusterBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| CmdConfigGet | CmdConfigGet | Sum | CacheClusterId, CacheNodeId | 
| CmdConfigSet | CmdConfigSet | Sum | CacheClusterId, CacheNodeId | 
| CmdFlush | CmdFlush | Sum | CacheClusterId, CacheNodeId | 
| CmdGet | CmdGet | Sum | CacheClusterId, CacheNodeId | 
| CmdSet | CmdSet | Sum | CacheClusterId, CacheNodeId | 
| CmdTouch | CmdTouch | Sum | CacheClusterId, CacheNodeId | 
| CommandAuthorizationFailures | CommandAuthorizationFailures | Sum | CacheClusterId, CacheNodeId | 
| CurrConfig | CurrConfig | Histogram | CacheClusterId, CacheNodeId | 
| CurrConnections | CurrConnections | Histogram | CacheClusterId, CacheNodeId | 
| CurrItems | CurrItems | Histogram | CacheClusterId, CacheNodeId | 
| CurrItemsWithVolatileFields | CurrItemsWithVolatileFields | Histogram | CacheClusterId, CacheNodeId | 
| CurrVolatileItems | CurrVolatileItems | Histogram | CacheClusterId, CacheNodeId | 
| DB0AverageTTL | DB0AverageTTL | Histogram | CacheClusterId, CacheNodeId | 
| DatabaseAuthorizationFailures | DatabaseAuthorizationFailures | Sum | CacheClusterId, CacheNodeId | 
| DatabaseCapacityUsageCountedForEvictPercentage | DatabaseCapacityUsageCountedForEvictPercentage | Histogram | CacheClusterId, CacheNodeId | 
| DatabaseCapacityUsagePercentage | DatabaseCapacityUsagePercentage | Histogram | CacheClusterId, CacheNodeId | 
| DatabaseMemoryUsageCountedForEvictPercentage | DatabaseMemoryUsageCountedForEvictPercentage | Histogram | CacheClusterId, CacheNodeId | 
| DatabaseMemoryUsagePercentage | DatabaseMemoryUsagePercentage | Histogram | CacheClusterId, CacheNodeId | 
| DecrHits | DecrHits | Sum | CacheClusterId, CacheNodeId | 
| DecrMisses | DecrMisses | Sum | CacheClusterId, CacheNodeId | 
| DeleteHits | DeleteHits | Sum | CacheClusterId, CacheNodeId | 
| DeleteMisses | DeleteMisses | Sum | CacheClusterId, CacheNodeId | 
| DurabilityBufferExceededErrorCount | DurabilityBufferExceededErrorCount | Sum | CacheClusterId, CacheNodeId | 
| DurabilityLag | DurabilityLag | Histogram | CacheClusterId, CacheNodeId | 
| EngineCPUUtilization | EngineCPUUtilization | Histogram | CacheClusterId, CacheNodeId | 
| ErrorCount | ErrorCount | Sum | CacheClusterId, CacheNodeId | 
| EvalBasedCmds | EvalBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| EvalBasedCmdsLatency | EvalBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| EvictedUnfetched | EvictedUnfetched | Sum | CacheClusterId, CacheNodeId | 
| Evictions | Evictions | Sum | CacheClusterId, CacheNodeId | 
| ExpiredUnfetched | ExpiredUnfetched | Sum | CacheClusterId, CacheNodeId | 
| FreeableMemory | FreeableMemory | Histogram | CacheClusterId, CacheNodeId | 
| GeoSpatialBasedCmds | GeoSpatialBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| GeoSpatialBasedCmdsLatency | GeoSpatialBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| GetHits | GetHits | Sum | CacheClusterId, CacheNodeId | 
| GetMisses | GetMisses | Sum | CacheClusterId, CacheNodeId | 
| GetTypeCmds | GetTypeCmds | Sum | CacheClusterId, CacheNodeId | 
| GetTypeCmdsLatency | GetTypeCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| HashBasedCmds | HashBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| HashBasedCmdsLatency | HashBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| HyperLogLogBasedCmds | HyperLogLogBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| HyperLogLogBasedCmdsLatency | HyperLogLogBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| IamAuthenticationExpirations | IamAuthenticationExpirations | Sum | CacheClusterId, CacheNodeId | 
| IamAuthenticationThrottling | IamAuthenticationThrottling | Sum | CacheClusterId, CacheNodeId | 
| IncrHits | IncrHits | Sum | CacheClusterId, CacheNodeId | 
| IncrMisses | IncrMisses | Sum | CacheClusterId, CacheNodeId | 
| IsMaster | IsMaster | Histogram | CacheClusterId, CacheNodeId | 
| JsonBasedCmds | JsonBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| JsonBasedCmdsLatency | JsonBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| JsonBasedGetCmds | JsonBasedGetCmds | Sum | CacheClusterId, CacheNodeId | 
| JsonBasedGetCmdsLatency | JsonBasedGetCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| JsonBasedSetCmds | JsonBasedSetCmds | Sum | CacheClusterId, CacheNodeId | 
| JsonBasedSetCmdsLatency | JsonBasedSetCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| KeyAuthorizationFailures | KeyAuthorizationFailures | Sum | CacheClusterId, CacheNodeId | 
| KeyBasedCmds | KeyBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| KeyBasedCmdsLatency | KeyBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| KeysTracked | KeysTracked | Histogram | CacheClusterId, CacheNodeId | 
| ListBasedCmds | ListBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| ListBasedCmdsLatency | ListBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| MajorPageFaults | MajorPageFaults | Sum | CacheClusterId, CacheNodeId | 
| MasterLinkHealthStatus | MasterLinkHealthStatus | Histogram | CacheClusterId, CacheNodeId | 
| MemoryFragmentationRatio | MemoryFragmentationRatio | Histogram | CacheClusterId, CacheNodeId | 
| NetworkBandwidthInAllowanceExceeded | NetworkBandwidthInAllowanceExceeded | Sum | CacheClusterId, CacheNodeId | 
| NetworkBandwidthOutAllowanceExceeded | NetworkBandwidthOutAllowanceExceeded | Sum | CacheClusterId, CacheNodeId | 
| NetworkBaselineMaxUsageInPercentage | NetworkBaselineMaxUsageInPercentage | Histogram | CacheClusterId, CacheNodeId | 
| NetworkBaselineMaxUsageOutPercentage | NetworkBaselineMaxUsageOutPercentage | Histogram | CacheClusterId, CacheNodeId | 
| NetworkBaselineUsageInPercentage | NetworkBaselineUsageInPercentage | Histogram | CacheClusterId, CacheNodeId | 
| NetworkBaselineUsageOutPercentage | NetworkBaselineUsageOutPercentage | Histogram | CacheClusterId, CacheNodeId | 
| NetworkBytesIn | NetworkBytesIn | Sum | CacheClusterId, CacheNodeId | 
| NetworkBytesOut | NetworkBytesOut | Sum | CacheClusterId, CacheNodeId | 
| NetworkConntrackAllowanceExceeded | NetworkConntrackAllowanceExceeded | Sum | CacheClusterId, CacheNodeId | 
| NetworkLinkLocalAllowanceExceeded | NetworkLinkLocalAllowanceExceeded | Sum | CacheClusterId, CacheNodeId | 
| NetworkMaxBytesIn | NetworkMaxBytesIn | Histogram | CacheClusterId, CacheNodeId | 
| NetworkMaxBytesOut | NetworkMaxBytesOut | Histogram | CacheClusterId, CacheNodeId | 
| NetworkMaxPacketsIn | NetworkMaxPacketsIn | Histogram | CacheClusterId, CacheNodeId | 
| NetworkMaxPacketsOut | NetworkMaxPacketsOut | Histogram | CacheClusterId, CacheNodeId | 
| NetworkPacketsIn | NetworkPacketsIn | Sum | CacheClusterId, CacheNodeId | 
| NetworkPacketsOut | NetworkPacketsOut | Sum | CacheClusterId, CacheNodeId | 
| NetworkPacketsPerSecondAllowanceExceeded | NetworkPacketsPerSecondAllowanceExceeded | Sum | CacheClusterId, CacheNodeId | 
| NewConnections | NewConnections | Sum | CacheClusterId, CacheNodeId | 
| NewItems | NewItems | Sum | CacheClusterId, CacheNodeId | 
| NonKeyTypeCmds | NonKeyTypeCmds | Sum | CacheClusterId, CacheNodeId | 
| NonKeyTypeCmdsLatency | NonKeyTypeCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| NumItemsReadFromDisk | NumItemsReadFromDisk | Sum | CacheClusterId, CacheNodeId | 
| NumItemsWrittenToDisk | NumItemsWrittenToDisk | Sum | CacheClusterId, CacheNodeId | 
| ProcessedCommands | ProcessedCommands | Sum | CacheClusterId, CacheNodeId | 
| PubSubBasedCmds | PubSubBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| PubSubBasedCmdsLatency | PubSubBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| PubSubChannels | PubSubChannels | Histogram | CacheClusterId, CacheNodeId | 
| PubSubShardChannels | PubSubShardChannels | Histogram | CacheClusterId, CacheNodeId | 
| Reclaimed | Reclaimed | Sum | CacheClusterId, CacheNodeId | 
| ReclaimedFields | ReclaimedFields | Sum | CacheClusterId, CacheNodeId | 
| RejectedConnections | RejectedConnections | Histogram | CacheClusterId, CacheNodeId | 
| ReplicationBytes | ReplicationBytes | Sum | CacheClusterId, CacheNodeId | 
| ReplicationLag | ReplicationLag | Histogram | CacheClusterId, CacheNodeId | 
| SaveInProgress | SaveInProgress | Histogram | CacheClusterId, CacheNodeId | 
| SearchBasedCmds | SearchBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| SearchBasedCmdsLatency | SearchBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| SearchBasedGetCmds | SearchBasedGetCmds | Sum | CacheClusterId, CacheNodeId | 
| SearchBasedGetCmdsLatency | SearchBasedGetCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| SearchBasedSetCmds | SearchBasedSetCmds | Sum | CacheClusterId, CacheNodeId | 
| SearchBasedSetCmdsLatency | SearchBasedSetCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| SearchNumberOfIndexes | SearchNumberOfIndexes | Histogram | CacheClusterId, CacheNodeId | 
| SearchTotalIndexedDocuments | SearchTotalIndexedDocuments | Histogram | CacheClusterId, CacheNodeId | 
| SearchUsedMemoryBytes | SearchUsedMemoryBytes | Histogram | CacheClusterId, CacheNodeId | 
| SetBasedCmds | SetBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| SetBasedCmdsLatency | SetBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| SetTypeCmds | SetTypeCmds | Sum | CacheClusterId, CacheNodeId | 
| SetTypeCmdsLatency | SetTypeCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| SlabsMoved | SlabsMoved | Sum | CacheClusterId, CacheNodeId | 
| SortedSetBasedCmds | SortedSetBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| SortedSetBasedCmdsLatency | SortedSetBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| StreamBasedCmds | StreamBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| StreamBasedCmdsLatency | StreamBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| StringBasedCmds | StringBasedCmds | Sum | CacheClusterId, CacheNodeId | 
| StringBasedCmdsLatency | StringBasedCmdsLatency | Histogram | CacheClusterId, CacheNodeId | 
| SuccessfulReadRequestLatency | SuccessfulReadRequestLatency | Histogram | CacheClusterId, CacheNodeId | 
| SuccessfulWriteRequestLatency | SuccessfulWriteRequestLatency | Histogram | CacheClusterId, CacheNodeId | 
| SwapUsage | SwapUsage | Histogram | CacheClusterId, CacheNodeId | 
| TouchHits | TouchHits | Sum | CacheClusterId, CacheNodeId | 
| TouchMisses | TouchMisses | Sum | CacheClusterId, CacheNodeId | 
| TrafficManagementActive | TrafficManagementActive | Histogram | CacheClusterId, CacheNodeId | 
| UnusedMemory | UnusedMemory | Histogram | CacheClusterId, CacheNodeId | 
| UsedMemoryDataset | UsedMemoryDataset | Histogram | CacheClusterId, CacheNodeId | 

### AWS::ElastiCache::ReplicationGroup
<a name="otel-enrichment-aws-elasticache-aws-elasticache-replicationgroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| DatabaseCapacityUsageCountedForEvictPercentage | DatabaseCapacityUsageCountedForEvictPercentage | Histogram | NodeGroupId, ReplicationGroupId | 
| DatabaseMemoryUsageCountedForEvictPercentage | DatabaseMemoryUsageCountedForEvictPercentage | Histogram | NodeGroupId, ReplicationGroupId | 

### AWS::ElastiCache::ServerlessCache
<a name="otel-enrichment-aws-elasticache-aws-elasticache-serverlesscache"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ClusterBasedCmdsECPUs | ClusterBasedCmdsECPUs | Sum | clusterId | 
| ElastiCacheProcessingUnits | ElastiCacheProcessingUnits | Sum | clusterId | 
| EvalBasedCmdsECPUs | EvalBasedCmdsECPUs | Sum | clusterId | 
| GeoSpatialBasedCmdsECPUs | GeoSpatialBasedCmdsECPUs | Sum | clusterId | 
| GetTypeCmdsECPUs | GetTypeCmdsECPUs | Sum | clusterId | 
| HashBasedCmdsECPUs | HashBasedCmdsECPUs | Sum | clusterId | 
| HyperLogLogBasedCmdsECPUs | HyperLogLogBasedCmdsECPUs | Sum | clusterId | 
| JsonBasedCmdsECPUs | JsonBasedCmdsECPUs | Sum | clusterId | 
| KeyBasedCmdsECPUs | KeyBasedCmdsECPUs | Sum | clusterId | 
| ListBasedCmdsECPUs | ListBasedCmdsECPUs | Sum | clusterId | 
| NonKeyTypeCmdsECPUs | NonKeyTypeCmdsECPUs | Sum | clusterId | 
| PubSubBasedCmdsECPUs | PubSubBasedCmdsECPUs | Sum | clusterId | 
| SetBasedCmdsECPUs | SetBasedCmdsECPUs | Sum | clusterId | 
| SetTypeCmdsECPUs | SetTypeCmdsECPUs | Sum | clusterId | 
| SortedSetBasedCmdsECPUs | SortedSetBasedCmdsECPUs | Sum | clusterId | 
| StreamBasedCmdsECPUs | StreamBasedCmdsECPUs | Sum | clusterId | 
| StringBasedCmdsECPUs | StringBasedCmdsECPUs | Sum | clusterId | 
| ThrottledCmds | ThrottledCmds | Sum | clusterId | 
| TotalCmdsCount | TotalCmdsCount | Sum | clusterId | 

## AWS/ElasticBeanstalk
<a name="otel-enrichment-ns-aws-elasticbeanstalk"></a>

The `AWS/ElasticBeanstalk` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/elasticbeanstalk`. All enriched instruments use Delta temporality.
+ [AWS::ElasticBeanstalk::Environment](#otel-enrichment-aws-elasticbeanstalk-aws-elasticbeanstalk-environment)

### AWS::ElasticBeanstalk::Environment
<a name="otel-enrichment-aws-elasticbeanstalk-aws-elasticbeanstalk-environment"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ApplicationLatencyP10 | ApplicationLatencyP10 | Histogram | EnvironmentName, InstanceId | 
| ApplicationLatencyP50 | ApplicationLatencyP50 | Histogram | EnvironmentName, InstanceId | 
| ApplicationLatencyP75 | ApplicationLatencyP75 | Histogram | EnvironmentName, InstanceId | 
| ApplicationLatencyP85 | ApplicationLatencyP85 | Histogram | EnvironmentName, InstanceId | 
| ApplicationLatencyP90 | ApplicationLatencyP90 | Histogram | EnvironmentName, InstanceId | 
| ApplicationLatencyP95 | ApplicationLatencyP95 | Histogram | EnvironmentName, InstanceId | 
| ApplicationLatencyP99 | ApplicationLatencyP99 | Histogram | EnvironmentName, InstanceId | 
| ApplicationLatencyP99.9 | ApplicationLatencyP99.9 | Histogram | EnvironmentName, InstanceId | 
| ApplicationRequests2xx | ApplicationRequests2xx | Sum | EnvironmentName, InstanceId | 
| ApplicationRequests3xx | ApplicationRequests3xx | Sum | EnvironmentName, InstanceId | 
| ApplicationRequests4xx | ApplicationRequests4xx | Sum | EnvironmentName, InstanceId | 
| ApplicationRequests5xx | ApplicationRequests5xx | Sum | EnvironmentName, InstanceId | 
| ApplicationRequestsTotal | ApplicationRequestsTotal | Sum | EnvironmentName, InstanceId | 
| CPUIdle | CPUIdle | Histogram | EnvironmentName, InstanceId | 
| CPUIowait | CPUIowait | Histogram | EnvironmentName, InstanceId | 
| CPUIrq | CPUIrq | Histogram | EnvironmentName, InstanceId | 
| CPUNice | CPUNice | Histogram | EnvironmentName, InstanceId | 
| CPUPrivileged | CPUPrivileged | Histogram | EnvironmentName, InstanceId | 
| CPUSoftirq | CPUSoftirq | Histogram | EnvironmentName, InstanceId | 
| CPUSystem | CPUSystem | Histogram | EnvironmentName, InstanceId | 
| CPUUser | CPUUser | Histogram | EnvironmentName, InstanceId | 
| InstanceHealth | InstanceHealth | Histogram | EnvironmentName, InstanceId | 
| LoadAverage1min | LoadAverage1min | Histogram | EnvironmentName, InstanceId | 
| LoadAverage5min | LoadAverage5min | Histogram | EnvironmentName, InstanceId | 
| RootFilesystemUtil | RootFilesystemUtil | Histogram | EnvironmentName, InstanceId | 

## AWS/ElasticMapReduce
<a name="otel-enrichment-ns-aws-elasticmapreduce"></a>

The `AWS/ElasticMapReduce` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/elasticmapreduce`. All enriched instruments use Delta temporality.
+ [AWS::EMR::Cluster](#otel-enrichment-aws-elasticmapreduce-aws-emr-cluster)

### AWS::EMR::Cluster
<a name="otel-enrichment-aws-elasticmapreduce-aws-emr-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AppsCompleted | AppsCompleted | Sum | JobFlowId | 
| AppsFailed | AppsFailed | Sum | JobFlowId | 
| AppsKilled | AppsKilled | Sum | JobFlowId | 
| AppsPending | AppsPending | Histogram | JobFlowId | 
| AppsRunning | AppsRunning | Histogram | JobFlowId | 
| AppsSubmitted | AppsSubmitted | Sum | JobFlowId | 
| AutoTerminationIsClusterIdle | AutoTerminationIsClusterIdle | Histogram | JobFlowId | 
| ContainerAllocated | ContainerAllocated | Histogram | JobFlowId | 
| ContainerPending | ContainerPending | Histogram | JobFlowId | 
| ContainerPendingRatio | ContainerPendingRatio | Histogram | JobFlowId | 
| ContainerReserved | ContainerReserved | Histogram | JobFlowId | 
| CoreNodesPending | CoreNodesPending | Histogram | JobFlowId | 
| CoreNodesRequested | CoreNodesRequested | Histogram | JobFlowId | 
| CoreNodesRunning | CoreNodesRunning | Histogram | JobFlowId | 
| CoreUnitsRequested | CoreUnitsRequested | Histogram | JobFlowId | 
| CoreUnitsRunning | CoreUnitsRunning | Histogram | JobFlowId | 
| CoreVCPURequested | CoreVCPURequested | Histogram | JobFlowId | 
| CoreVCPURunning | CoreVCPURunning | Histogram | JobFlowId | 
| HDFSBytesRead | HDFSBytesRead | Sum | JobFlowId | 
| HDFSBytesWritten | HDFSBytesWritten | Sum | JobFlowId | 
| HDFSUtilization | HDFSUtilization | Histogram | JobFlowId | 
| IsIdle | IsIdle | Histogram | JobFlowId | 
| JobsFailed | JobsFailed | Sum | JobFlowId | 
| JobsRunning | JobsRunning | Histogram | JobFlowId | 
| LiveDataNodes | LiveDataNodes | Histogram | JobFlowId | 
| LiveTaskTrackers | LiveTaskTrackers | Histogram | JobFlowId | 
| MRActiveNodes | MRActiveNodes | Histogram | JobFlowId | 
| MRDecommissionedNodes | MRDecommissionedNodes | Histogram | JobFlowId | 
| MRLostNodes | MRLostNodes | Histogram | JobFlowId | 
| MRTotalNodes | MRTotalNodes | Histogram | JobFlowId | 
| MRUnhealthyNodes | MRUnhealthyNodes | Histogram | JobFlowId | 
| MapSlotsOpen | MapSlotsOpen | Histogram | JobFlowId | 
| MapTasksRemaining | MapTasksRemaining | Histogram | JobFlowId | 
| MapTasksRunning | MapTasksRunning | Histogram | JobFlowId | 
| MissingBlocks | MissingBlocks | Histogram | JobFlowId | 
| ReduceSlotsOpen | ReduceSlotsOpen | Histogram | JobFlowId | 
| ReduceTasksRemaining | ReduceTasksRemaining | Histogram | JobFlowId | 
| ReduceTasksRunning | ReduceTasksRunning | Histogram | JobFlowId | 
| RemainingMapTasksPerSlot | RemainingMapTasksPerSlot | Histogram | JobFlowId | 
| S3BytesRead | S3BytesRead | Sum | JobFlowId | 
| S3BytesWritten | S3BytesWritten | Sum | JobFlowId | 
| TaskNodesPending | TaskNodesPending | Histogram | JobFlowId | 
| TaskNodesRequested | TaskNodesRequested | Histogram | JobFlowId | 
| TaskNodesRunning | TaskNodesRunning | Histogram | JobFlowId | 
| TaskUnitsRequested | TaskUnitsRequested | Histogram | JobFlowId | 
| TaskUnitsRunning | TaskUnitsRunning | Histogram | JobFlowId | 
| TaskVCPURequested | TaskVCPURequested | Histogram | JobFlowId | 
| TaskVCPURunning | TaskVCPURunning | Histogram | JobFlowId | 
| TotalLoad | TotalLoad | Histogram | JobFlowId | 
| TotalNodesRequested | TotalNodesRequested | Histogram | JobFlowId | 
| TotalNodesRunning | TotalNodesRunning | Histogram | JobFlowId | 
| TotalNotebookKernels | TotalNotebookKernels | Histogram | JobFlowId | 
| TotalUnitsRequested | TotalUnitsRequested | Histogram | JobFlowId | 
| TotalUnitsRunning | TotalUnitsRunning | Histogram | JobFlowId | 
| TotalVCPURequested | TotalVCPURequested | Histogram | JobFlowId | 
| TotalVCPURunning | TotalVCPURunning | Histogram | JobFlowId | 

## AWS/EventBridge/Pipes
<a name="otel-enrichment-ns-aws-eventbridge-pipes"></a>

The `AWS/EventBridge/Pipes` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/pipes`. All enriched instruments use Delta temporality.
+ [AWS::Pipes::Pipe](#otel-enrichment-aws-eventbridge-pipes-aws-pipes-pipe)

### AWS::Pipes::Pipe
<a name="otel-enrichment-aws-eventbridge-pipes-aws-pipes-pipe"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| Duration | Duration | Histogram | PipeName | 
| EnrichmentStageDuration | EnrichmentStageDuration | Histogram | PipeName | 
| EnrichmentStageFailed | EnrichmentStageFailed | Sum | PipeName | 
| EventCount | EventCount | Sum | PipeName | 
| EventSize | EventSize | Histogram | PipeName | 
| ExecutionFailed | ExecutionFailed | Sum | PipeName | 
| ExecutionPartiallyFailed | ExecutionPartiallyFailed | Sum | PipeName | 
| ExecutionTimeout | ExecutionTimeout | Sum | PipeName | 
| TargetStageDuration | TargetStageDuration | Histogram | PipeName | 
| TargetStageFailed | TargetStageFailed | Sum | PipeName | 
| TargetStagePartiallyFailed | TargetStagePartiallyFailed | Sum | PipeName | 
| TargetStageSkipped | TargetStageSkipped | Sum | PipeName | 

## AWS/Events
<a name="otel-enrichment-ns-aws-events"></a>

The `AWS/Events` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/events`. All enriched instruments use Delta temporality.
+ [AWS::Events::Rule](#otel-enrichment-aws-events-aws-events-rule)
+ [`event-source`](#otel-enrichment-aws-events-event-source)

### AWS::Events::Rule
<a name="otel-enrichment-aws-events-aws-events-rule"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| FailedInvocations | FailedInvocations | Sum | EventBusName, RuleName | 
| IngestiontoInvocationCompleteLatency | IngestiontoInvocationCompleteLatency | Histogram | EventBusName, RuleName | 
| IngestiontoInvocationStartLatency | IngestiontoInvocationStartLatency | Histogram | EventBusName, RuleName | 
| Invocations | Invocations | Sum | EventBusName, RuleName | 
| InvocationsSentToDlq | InvocationsSentToDlq | Sum | EventBusName, RuleName | 
| ThrottledRules | ThrottledRules | Sum | EventBusName, RuleName | 
| TriggeredRules | TriggeredRules | Sum | EventBusName, RuleName | 

### `event-source`
<a name="otel-enrichment-aws-events-event-source"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| Events | Events | Sum | EventSourceName | 

## AWS/FSx
<a name="otel-enrichment-ns-aws-fsx"></a>

The `AWS/FSx` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/fsx`. All enriched instruments use Delta temporality.
+ [AWS::FSx::FileSystem](#otel-enrichment-aws-fsx-aws-fsx-filesystem)

### AWS::FSx::FileSystem
<a name="otel-enrichment-aws-fsx-aws-fsx-filesystem"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AgeOfOldestQueuedMessage | AgeOfOldestQueuedMessage | Histogram | FileSystemId, Publisher | 
| CPUUtilization | CPUUtilization | Histogram | FileSystemId | 
| CapacityPoolReadBytes | CapacityPoolReadBytes | Sum | FileSystemId, VolumeId | 
| CapacityPoolReadOperations | CapacityPoolReadOperations | Sum | FileSystemId, VolumeId | 
| CapacityPoolWriteBytes | CapacityPoolWriteBytes | Sum | FileSystemId, VolumeId | 
| CapacityPoolWriteOperations | CapacityPoolWriteOperations | Sum | FileSystemId, VolumeId | 
| ClientConnections | ClientConnections | Histogram | FileSystemId | 
| CompressionRatio | CompressionRatio | Histogram | FileSystemId, VolumeId | 
| DataReadBytes | DataReadBytes | Sum | FileSystemId, VolumeId | 
| DataReadOperationTime | DataReadOperationTime | Sum | FileSystemId, VolumeId | 
| DataReadOperations | DataReadOperations | Sum | FileSystemId, VolumeId | 
| DataWriteBytes | DataWriteBytes | Sum | FileSystemId, VolumeId | 
| DataWriteLatency | DataWriteLatency | Histogram | FileSystemId, StorageTargetId | 
| DataWriteOperationTime | DataWriteOperationTime | Sum | FileSystemId, VolumeId | 
| DataWriteOperations | DataWriteOperations | Sum | FileSystemId, VolumeId | 
| DirectoryCreateOperations | DirectoryCreateOperations | Sum | FileSystemId, StorageTargetId | 
| DirectoryCreateOperations | DirectoryCreateOperationsByJob | Sum | FileSystemId, JobId, StorageTargetId | 
| DirectoryDeleteOperations | DirectoryDeleteOperations | Sum | FileSystemId, StorageTargetId | 
| DirectoryDeleteOperations | DirectoryDeleteOperationsByJob | Sum | FileSystemId, JobId, StorageTargetId | 
| DiskIopsExceededCheck | DiskIopsExceededCheck | Histogram | FileSystemId, StorageTargetId | 
| DiskThroughputBalance | DiskThroughputBalance | Histogram | FileSystemId | 
| DiskThroughputExceededCheck | DiskThroughputExceededCheck | Histogram | FileSystemId, StorageTargetId | 
| DiskThroughputUtilization | DiskThroughputUtilization | Histogram | FileSystemId | 
| FileCreateOperations | FileCreateOperations | Sum | FileSystemId, StorageTargetId | 
| FileCreateOperations | FileCreateOperationsByJob | Sum | FileSystemId, JobId, StorageTargetId | 
| FileDeleteOperations | FileDeleteOperations | Sum | FileSystemId, StorageTargetId | 
| FileDeleteOperations | FileDeleteOperationsByJob | Sum | FileSystemId, JobId, StorageTargetId | 
| FileOpenOperations | FileOpenOperations | Sum | FileSystemId, StorageTargetId | 
| FileOpenOperations | FileOpenOperationsByJob | Sum | FileSystemId, JobId, StorageTargetId | 
| FileServerDiskIopsBalance | FileServerDiskIopsBalance | Histogram | FileSystemId | 
| FileServerDiskIopsUtilization | FileServerDiskIopsUtilization | Histogram | FileSystemId | 
| FileServerDiskThroughputBalance | FileServerDiskThroughputBalance | Histogram | FileServer, FileSystemId | 
| FileServerDiskThroughputUtilization | FileServerDiskThroughputUtilization | Histogram | FileSystemId | 
| FilesCapacity | FilesCapacity | Histogram | FileSystemId, VolumeId | 
| FilesUsed | FilesUsed | Histogram | FileSystemId, VolumeId | 
| FreeDataStorageCapacity | FreeDataStorageCapacity | Histogram | FileSystemId | 
| FreeStorageCapacity | FreeStorageCapacity | Histogram | FileSystemId | 
| MemoryUtilization | MemoryUtilization | Histogram | FileSystemId | 
| MetadataOperationTime | MetadataOperationTime | Sum | FileSystemId, VolumeId | 
| MetadataOperations | MetadataOperations | Sum | FileSystemId, VolumeId | 
| NetworkReceivedBytes | NetworkReceivedBytes | Sum | FileServer, FileSystemId | 
| NetworkSentBytes | NetworkSentBytes | Sum | FileServer, FileSystemId | 
| NetworkThroughputUtilization | NetworkThroughputUtilization | Histogram | FileSystemId | 
| RenameOperations | RenameOperationsByJob | Sum | FileSystemId, JobId, StorageTargetId | 
| RepositoryRenameOperations | RepositoryRenameOperations | Sum | FileSystemId, Publisher | 
| StatOperations | StatOperationsByJob | Sum | FileSystemId, JobId, StorageTargetId | 

## AWS/Firehose
<a name="otel-enrichment-ns-aws-firehose"></a>

The `AWS/Firehose` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/firehose`. All enriched instruments use Delta temporality.
+ [AWS::KinesisFirehose::DeliveryStream](#otel-enrichment-aws-firehose-aws-kinesisfirehose-deliverystream)

### AWS::KinesisFirehose::DeliveryStream
<a name="otel-enrichment-aws-firehose-aws-kinesisfirehose-deliverystream"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActivePartitionsLimit | ActivePartitionsLimit | Histogram | DeliveryStreamName | 
| BackupToS3.Bytes | BackupToS3.Bytes | Sum | DeliveryStreamName | 
| BackupToS3.DataFreshness | BackupToS3.DataFreshness | Histogram | DeliveryStreamName | 
| BackupToS3.Records | BackupToS3.Records | Sum | DeliveryStreamName | 
| BackupToS3.Success | BackupToS3.Success | Sum | DeliveryStreamName | 
| BytesPerSecondLimit | BytesPerSecondLimit | Histogram | DeliveryStreamName | 
| DataReadFromKinesisStream.Bytes | DataReadFromKinesisStream.Bytes | Sum | DeliveryStreamName | 
| DataReadFromKinesisStream.Records | DataReadFromKinesisStream.Records | Sum | DeliveryStreamName | 
| DataReadFromSource.Backpressured | DataReadFromSource.Backpressured | Sum | DeliveryStreamName | 
| DataReadFromSource.Bytes | DataReadFromSource.Bytes | Sum | DeliveryStreamName | 
| DataReadFromSource.Records | DataReadFromSource.Records | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchServerless.AuthFailure | DeliveryToAmazonOpenSearchServerless.AuthFailure | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchServerless.Bytes | DeliveryToAmazonOpenSearchServerless.Bytes | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchServerless.DataFreshness | DeliveryToAmazonOpenSearchServerless.DataFreshness | Histogram | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchServerless.DeliveryRejected | DeliveryToAmazonOpenSearchServerless.DeliveryRejected | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchServerless.Records | DeliveryToAmazonOpenSearchServerless.Records | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchServerless.Success | DeliveryToAmazonOpenSearchServerless.Success | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchService.AuthFailure | DeliveryToAmazonOpenSearchService.AuthFailure | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchService.Bytes | DeliveryToAmazonOpenSearchService.Bytes | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchService.DataFreshness | DeliveryToAmazonOpenSearchService.DataFreshness | Histogram | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchService.DeliveryRejected | DeliveryToAmazonOpenSearchService.DeliveryRejected | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchService.Records | DeliveryToAmazonOpenSearchService.Records | Sum | DeliveryStreamName | 
| DeliveryToAmazonOpenSearchService.Success | DeliveryToAmazonOpenSearchService.Success | Sum | DeliveryStreamName | 
| DeliveryToHttpEndpoint.Bytes | DeliveryToHttpEndpoint.Bytes | Sum | DeliveryStreamName | 
| DeliveryToHttpEndpoint.DataFreshness | DeliveryToHttpEndpoint.DataFreshness | Histogram | DeliveryStreamName | 
| DeliveryToHttpEndpoint.ProcessedBytes | DeliveryToHttpEndpoint.ProcessedBytes | Sum | DeliveryStreamName | 
| DeliveryToHttpEndpoint.ProcessedRecords | DeliveryToHttpEndpoint.ProcessedRecords | Sum | DeliveryStreamName | 
| DeliveryToHttpEndpoint.Records | DeliveryToHttpEndpoint.Records | Sum | DeliveryStreamName | 
| DeliveryToHttpEndpoint.Success | DeliveryToHttpEndpoint.Success | Sum | DeliveryStreamName | 
| DeliveryToIceberg.Bytes | DeliveryToIceberg.Bytes | Sum | DeliveryStreamName, IcebergTableName | 
| DeliveryToIceberg.DataFreshness | DeliveryToIceberg.DataFreshness | Histogram | DeliveryStreamName, IcebergTableName | 
| DeliveryToIceberg.FailedRowCount | DeliveryToIceberg.FailedRowCount | Sum | DeliveryStreamName | 
| DeliveryToIceberg.IncomingRowCount | DeliveryToIceberg.IncomingRowCount | Sum | DeliveryStreamName | 
| DeliveryToIceberg.Success | DeliveryToIceberg.Success | Sum | DeliveryStreamName, IcebergTableName | 
| DeliveryToIceberg.SuccessfulRowCount | DeliveryToIceberg.SuccessfulRowCount | Sum | DeliveryStreamName, IcebergTableName | 
| DeliveryToRedshift.Bytes | DeliveryToRedshift.Bytes | Sum | DeliveryStreamName | 
| DeliveryToRedshift.DataFreshness | DeliveryToRedshift.DataFreshness | Histogram | DeliveryStreamName | 
| DeliveryToRedshift.Records | DeliveryToRedshift.Records | Sum | DeliveryStreamName | 
| DeliveryToRedshift.Success | DeliveryToRedshift.Success | Sum | DeliveryStreamName | 
| DeliveryToS3.Bytes | DeliveryToS3.Bytes | Sum | DeliveryStreamName | 
| DeliveryToS3.DataFreshness | DeliveryToS3.DataFreshness | Histogram | DeliveryStreamName | 
| DeliveryToS3.ObjectCount | DeliveryToS3.ObjectCount | Sum | DeliveryStreamName | 
| DeliveryToS3.Records | DeliveryToS3.Records | Sum | DeliveryStreamName | 
| DeliveryToS3.Success | DeliveryToS3.Success | Sum | DeliveryStreamName | 
| DeliveryToSnowflake.Bytes | DeliveryToSnowflake.Bytes | Sum | DeliveryStreamName | 
| DeliveryToSnowflake.DataCommitLatency | DeliveryToSnowflake.DataCommitLatency | Histogram | DeliveryStreamName | 
| DeliveryToSnowflake.DataFreshness | DeliveryToSnowflake.DataFreshness | Histogram | DeliveryStreamName | 
| DeliveryToSnowflake.Records | DeliveryToSnowflake.Records | Sum | DeliveryStreamName | 
| DeliveryToSnowflake.Success | DeliveryToSnowflake.Success | Sum | DeliveryStreamName | 
| DeliveryToSplunk.Bytes | DeliveryToSplunk.Bytes | Sum | DeliveryStreamName | 
| DeliveryToSplunk.DataAckLatency | DeliveryToSplunk.DataAckLatency | Histogram | DeliveryStreamName | 
| DeliveryToSplunk.DataFreshness | DeliveryToSplunk.DataFreshness | Histogram | DeliveryStreamName | 
| DeliveryToSplunk.Records | DeliveryToSplunk.Records | Sum | DeliveryStreamName | 
| DeliveryToSplunk.Success | DeliveryToSplunk.Success | Sum | DeliveryStreamName | 
| DescribeDeliveryStream.Latency | DescribeDeliveryStream.Latency | Histogram | DeliveryStreamName | 
| DescribeDeliveryStream.Requests | DescribeDeliveryStream.Requests | Sum | DeliveryStreamName | 
| ExecuteProcessing.Duration | ExecuteProcessing.Duration | Histogram | DeliveryStreamName | 
| ExecuteProcessing.Success | ExecuteProcessing.Success | Sum | DeliveryStreamName | 
| FailedConversion.Bytes | FailedConversion.Bytes | Sum | DeliveryStreamName | 
| FailedConversion.Records | FailedConversion.Records | Sum | DeliveryStreamName | 
| FailedValidation.Bytes | FailedValidation.Bytes | Sum | DeliveryStreamName | 
| FailedValidation.Records | FailedValidation.Records | Sum | DeliveryStreamName | 
| IncomingBytes | IncomingBytes | Sum | DeliveryStreamName | 
| IncomingPutRequests | IncomingPutRequests | Sum | DeliveryStreamName | 
| IncomingRecords | IncomingRecords | Sum | DeliveryStreamName | 
| JQProcessing.Duration | JQProcessing.Duration | Histogram | DeliveryStreamName | 
| KMSKeyAccessDenied | KMSKeyAccessDenied | Sum | DeliveryStreamName | 
| KMSKeyDisabled | KMSKeyDisabled | Sum | DeliveryStreamName | 
| KMSKeyInvalidState | KMSKeyInvalidState | Sum | DeliveryStreamName | 
| KMSKeyNotFound | KMSKeyNotFound | Sum | DeliveryStreamName | 
| KafkaOffsetLag | KafkaOffsetLag | Histogram | DeliveryStreamName | 
| KinesisMillisBehindLatest | KinesisMillisBehindLatest | Histogram | DeliveryStreamName | 
| ListDeliveryStreams.Latency | ListDeliveryStreams.Latency | Histogram | DeliveryStreamName | 
| ListDeliveryStreams.Requests | ListDeliveryStreams.Requests | Sum | DeliveryStreamName | 
| OutputDecompressedBytes.Failed | OutputDecompressedBytes.Failed | Sum | DeliveryStreamName | 
| OutputDecompressedBytes.Success | OutputDecompressedBytes.Success | Sum | DeliveryStreamName | 
| OutputDecompressedRecords.Failed | OutputDecompressedRecords.Failed | Sum | DeliveryStreamName | 
| OutputDecompressedRecords.Success | OutputDecompressedRecords.Success | Sum | DeliveryStreamName | 
| PartitionCount | PartitionCount | Histogram | DeliveryStreamName | 
| PartitionCountExceeded | PartitionCountExceeded | Histogram | DeliveryStreamName | 
| PerPartitionThroughput | PerPartitionThroughput | Histogram | DeliveryStreamName | 
| PutRecord.Bytes | PutRecord.Bytes | Histogram | DeliveryStreamName | 
| PutRecord.Latency | PutRecord.Latency | Histogram | DeliveryStreamName | 
| PutRecord.Requests | PutRecord.Requests | Sum | DeliveryStreamName | 
| PutRecordBatch.Bytes | PutRecordBatch.Bytes | Histogram | DeliveryStreamName | 
| PutRecordBatch.Latency | PutRecordBatch.Latency | Histogram | DeliveryStreamName | 
| PutRecordBatch.Records | PutRecordBatch.Records | Histogram | DeliveryStreamName | 
| PutRecordBatch.Requests | PutRecordBatch.Requests | Sum | DeliveryStreamName | 
| PutRequestsPerSecondLimit | PutRequestsPerSecondLimit | Histogram | DeliveryStreamName | 
| RecordsPerSecondLimit | RecordsPerSecondLimit | Histogram | DeliveryStreamName | 
| SourceThrottled.Delay | SourceThrottled.Delay | Histogram | DeliveryStreamName | 
| SourceToDelivery.DataFreshness | SourceToDelivery.DataFreshness | Histogram | DeliveryStreamName | 
| SucceedConversion.Bytes | SucceedConversion.Bytes | Sum | DeliveryStreamName | 
| SucceedConversion.Records | SucceedConversion.Records | Sum | DeliveryStreamName | 
| SucceedProcessing.Bytes | SucceedProcessing.Bytes | Sum | DeliveryStreamName | 
| SucceedProcessing.Records | SucceedProcessing.Records | Sum | DeliveryStreamName | 
| ThrottledDescribeStream | ThrottledDescribeStream | Sum | DeliveryStreamName | 
| ThrottledGetRecords | ThrottledGetRecords | Sum | DeliveryStreamName | 
| ThrottledGetShardIterator | ThrottledGetShardIterator | Sum | DeliveryStreamName | 
| ThrottledRecords | ThrottledRecords | Sum | DeliveryStreamName | 
| UpdateDeliveryStream.Latency | UpdateDeliveryStream.Latency | Histogram | DeliveryStreamName | 
| UpdateDeliveryStream.Requests | UpdateDeliveryStream.Requests | Sum | DeliveryStreamName | 

## AWS/FraudDetector
<a name="otel-enrichment-ns-aws-frauddetector"></a>

The `AWS/FraudDetector` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/frauddetector`. All enriched instruments use Delta temporality.
+ [AWS::FraudDetector::Detector](#otel-enrichment-aws-frauddetector-aws-frauddetector-detector)

### AWS::FraudDetector::Detector
<a name="otel-enrichment-aws-frauddetector-aws-frauddetector-detector"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| GetEventPrediction | GetEventPrediction | Sum | DetectorID | 
| GetEventPrediction4xxError | GetEventPrediction4xxError | Sum | DetectorID | 
| GetEventPrediction5xxError | GetEventPrediction5xxError | Sum | DetectorID | 
| GetEventPredictionLatency | GetEventPredictionLatency | Histogram | DetectorID | 
| ModelInvocation | ModelInvocation | Sum | DetectorID, DetectorVersionID, ModelID, ModelType, ModelVersionNumber | 
| ModelInvocationError | ModelInvocationError | Sum | DetectorID, DetectorVersionID, ModelID, ModelType, ModelVersionNumber | 
| ModelInvocationLatency | ModelInvocationLatency | Histogram | DetectorID, DetectorVersionID, ModelID, ModelType, ModelVersionNumber | 
| OutcomeReturned | OutcomeReturned | Sum | DetectorID, DetectorVersionID, OutcomeName | 
| Prediction | Prediction | Sum | DetectorID, DetectorVersionID | 
| PredictionError | PredictionError | Sum | DetectorID, DetectorVersionID | 
| PredictionLatency | PredictionLatency | Histogram | DetectorID, DetectorVersionID | 
| RuleEvaluateFalse | RuleEvaluateFalse | Sum | DetectorID, DetectorVersionID, RuleID | 
| RuleEvaluateTrue | RuleEvaluateTrue | Sum | DetectorID, DetectorVersionID, RuleID | 
| RuleNotEvaluated | RuleNotEvaluated | Sum | DetectorID, DetectorVersionID, RuleID | 
| VariableUsed | VariableUsed | Sum | DetectorID, DetectorVersionID, VariableName | 

## AWS/GameLift
<a name="otel-enrichment-ns-aws-gamelift"></a>

The `AWS/GameLift` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/gamelift`. All enriched instruments use Delta temporality.
+ [AWS::GameLift::Fleet](#otel-enrichment-aws-gamelift-aws-gamelift-fleet)
+ [AWS::GameLift::GameSessionQueue](#otel-enrichment-aws-gamelift-aws-gamelift-gamesessionqueue)
+ [AWS::GameLift::MatchmakingConfiguration](#otel-enrichment-aws-gamelift-aws-gamelift-matchmakingconfiguration)

### AWS::GameLift::Fleet
<a name="otel-enrichment-aws-gamelift-aws-gamelift-fleet"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActivatingGameSessions | ActivatingGameSessions | Histogram | FleetId, Location | 
| ActiveGameServerContainerGroups | ActiveGameServerContainerGroups | Histogram | FleetId, Location | 
| ActiveGameSessions | ActiveGameSessions | Histogram | FleetId, Location | 
| ActiveInstances | ActiveInstances | Histogram | FleetId, Location | 
| ActiveServerProcesses | ActiveServerProcesses | Histogram | FleetId, Location | 
| AvailableGameSessions | AvailableGameSessions | Histogram | FleetId, Location | 
| AvailablePlayerSessions | AvailablePlayerSessions | Histogram | FleetId, Location | 
| CPUUtilization | CPUUtilization | Histogram | FleetId, Location | 
| ConcurrentActivatableGameSessions | ConcurrentActivatableGameSessions | Histogram | FleetId, Location | 
| ContainerCPUReservation | ContainerCPUReservation | Histogram | FleetId, Location | 
| ContainerCPUUtilizationPerInstance | ContainerCPUUtilizationPerInstance | Histogram | FleetId, Location | 
| ContainerMemoryReservation | ContainerMemoryReservation | Histogram | FleetId, Location | 
| ContainerMemoryUtilization | ContainerMemoryUtilization | Histogram | FleetId, Location | 
| ContainerNetworkIn | ContainerNetworkIn | Sum | ContainerGroupType, FleetId, Location | 
| ContainerNetworkOut | ContainerNetworkOut | Sum | ContainerGroupType, FleetId, Location | 
| ContainerStorageReadBytes | ContainerStorageReadBytes | Sum | ContainerGroupType, FleetId, Location | 
| ContainerStorageWriteBytes | ContainerStorageWriteBytes | Sum | ContainerGroupType, FleetId, Location | 
| CurrentPlayerSessions | CurrentPlayerSessions | Histogram | FleetId, Location | 
| DesiredInstances | DesiredInstances | Histogram | FleetId, Location | 
| DiskReadBytes | DiskReadBytes | Sum | FleetId, Location | 
| DiskReadOps | DiskReadOps | Sum | FleetId, Location | 
| DiskWriteBytes | DiskWriteBytes | Sum | FleetId, Location | 
| DiskWriteOps | DiskWriteOps | Sum | FleetId, Location | 
| GameSessionInterruptions | GameSessionInterruptions | Sum | FleetId, Location | 
| HealthyServerProcesses | HealthyServerProcesses | Histogram | FleetId, Location | 
| IdleGameServerContainerGroups | IdleGameServerContainerGroups | Histogram | FleetId, Location | 
| IdleInstances | IdleInstances | Histogram | FleetId, Location | 
| InstanceCPUUtilization | InstanceCPUUtilization | Histogram | FleetId, Location | 
| InstanceInterruptions | InstanceInterruptions | Sum | FleetId, Location | 
| InstanceNetworkIn | InstanceNetworkIn | Sum | FleetId, Location | 
| InstanceNetworkOut | InstanceNetworkOut | Sum | FleetId, Location | 
| InstanceStorageReadBytes | InstanceStorageReadBytes | Sum | FleetId, Location | 
| InstanceStorageReadOps | InstanceStorageReadOps | Sum | FleetId, Location | 
| InstanceStorageWriteBytes | InstanceStorageWriteBytes | Sum | FleetId, Location | 
| InstanceStorageWriteOps | InstanceStorageWriteOps | Sum | FleetId, Location | 
| MaxInstances | MaxInstances | Histogram | FleetId, Location | 
| MinInstances | MinInstances | Histogram | FleetId, Location | 
| NetworkIn | NetworkIn | Sum | FleetId, Location | 
| NetworkOut | NetworkOut | Sum | FleetId, Location | 
| PendingGameServerContainerGroups | PendingGameServerContainerGroups | Histogram | FleetId, Location | 
| PendingInstances | PendingInstances | Histogram | FleetId, Location | 
| PercentAvailableGameSessions | PercentAvailableGameSessions | Histogram | FleetId, Location | 
| PercentHealthyServerProcesses | PercentHealthyServerProcesses | Histogram | FleetId, Location | 
| PercentIdleInstances | PercentIdleInstances | Histogram | FleetId, Location | 
| PlayerGatewayBytesIn | PlayerGatewayBytesIn | Sum | FleetId | 
| PlayerGatewayBytesOut | PlayerGatewayBytesOut | Sum | FleetId, Location | 
| PlayerGatewayBytesThrottled | PlayerGatewayBytesThrottled | Sum | FleetId, Location | 
| PlayerGatewayPacketsIn | PlayerGatewayPacketsIn | Sum | FleetId, Location | 
| PlayerGatewayPacketsOut | PlayerGatewayPacketsOut | Sum | FleetId, Location | 
| PlayerGatewayPacketsThrottled | PlayerGatewayPacketsThrottled | Sum | FleetId, Location | 
| PlayerGatewayPlayerSessions | PlayerGatewayPlayerSessions | Sum | FleetId, Location | 
| PlayerSessionActivations | PlayerSessionActivations | Sum | FleetId, Location | 
| RecycledInstances | RecycledInstances | Sum | FleetId, Location | 
| ServerProcessAbnormalTerminations | ServerProcessAbnormalTerminations | Sum | FleetId, Location | 
| ServerProcessActivations | ServerProcessActivations | Sum | FleetId, Location | 
| ServerProcessTerminations | ServerProcessTerminations | Sum | FleetId, Location | 
| TerminatingGameServerContainerGroups | TerminatingGameServerContainerGroups | Histogram | FleetId, Location | 
| TerminatingInstances | TerminatingInstances | Histogram | FleetId, Location | 
| UnhealthyGameServerContainerGroupsReplaced | UnhealthyGameServerContainerGroupsReplaced | Sum | FleetId, Location | 
| UnhealthyInstancesReplaced | UnhealthyInstancesReplaced | Sum | FleetId, Location | 

### AWS::GameLift::GameSessionQueue
<a name="otel-enrichment-aws-gamelift-aws-gamelift-gamesessionqueue"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AverageWaitTime | AverageWaitTime | Histogram | Location, QueueName | 
| FirstChoiceNotViable | FirstChoiceNotViable | Sum | QueueName | 
| FirstChoiceOutOfCapacity | FirstChoiceOutOfCapacity | Sum | QueueName | 
| GameSessionPlaced | GameSessionPlaced | Sum | LocationName, QueueName | 
| LowestLatencyPlacement | LowestLatencyPlacement | Sum | QueueName | 
| LowestPricePlacement | LowestPricePlacement | Sum | QueueName | 
| PlacementApNortheast1 | PlacementApNortheast1 | Sum | QueueName | 
| PlacementApNortheast2 | PlacementApNortheast2 | Sum | QueueName | 
| PlacementApSouth1 | PlacementApSouth1 | Sum | QueueName | 
| PlacementApSoutheast2 | PlacementApSoutheast2 | Sum | QueueName | 
| PlacementEuCentral1 | PlacementEuCentral1 | Sum | QueueName | 
| PlacementEuNorth1 | PlacementEuNorth1 | Sum | QueueName | 
| PlacementEuWest1 | PlacementEuWest1 | Sum | QueueName | 
| PlacementEuWest2 | PlacementEuWest2 | Sum | QueueName | 
| PlacementMeSouth1 | PlacementMeSouth1 | Sum | QueueName | 
| PlacementSaEast1 | PlacementSaEast1 | Sum | QueueName | 
| PlacementUsEast1 | PlacementUsEast1 | Sum | QueueName | 
| PlacementUsEast2 | PlacementUsEast2 | Sum | QueueName | 
| PlacementUsWest1 | PlacementUsWest1 | Sum | QueueName | 
| PlacementUsWest2 | PlacementUsWest2 | Sum | QueueName | 
| PlacementsCanceled | PlacementsCanceled | Sum | QueueName | 
| PlacementsStarted | PlacementsStarted | Sum | QueueName | 
| PlacementsSucceeded | PlacementsSucceeded | Sum | QueueName | 
| PlacementsTimedOut | PlacementsTimedOut | Sum | QueueName | 
| QueueDepth | QueueDepth | Histogram | Location, QueueName | 

### AWS::GameLift::MatchmakingConfiguration
<a name="otel-enrichment-aws-gamelift-aws-gamelift-matchmakingconfiguration"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CurrentTickets | CurrentTickets | Histogram | ConfigurationName | 
| MatchesAccepted | MatchesAccepted | Sum | ConfigurationName | 
| MatchesCreated | MatchesCreated | Sum | ConfigurationName | 
| MatchesPlaced | MatchesPlaced | Sum | ConfigurationName | 
| MatchesRejected | MatchesRejected | Sum | ConfigurationName | 
| MatchmakingSearchTime | MatchmakingSearchTime | Histogram | ConfigurationName | 
| PlayersStarted | PlayersStarted | Sum | ConfigurationName | 
| TicketsStarted | TicketsStarted | Sum | ConfigurationName | 
| TicketsTimedOut | TicketsTimedOut | Sum | ConfigurationName | 
| TimeToMatch | TimeToMatch | Histogram | ConfigurationName | 
| TimeToTicketCancel | TimeToTicketCancel | Histogram | ConfigurationName | 
| TimeToTicketSuccess | TimeToTicketSuccess | Histogram | ConfigurationName | 

## AWS/GatewayELB
<a name="otel-enrichment-ns-aws-gatewayelb"></a>

The `AWS/GatewayELB` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/elasticloadbalancing`. All enriched instruments use Delta temporality.
+ [AWS::ElasticLoadBalancingV2::LoadBalancer](#otel-enrichment-aws-gatewayelb-aws-elasticloadbalancingv2-loadbalancer)

### AWS::ElasticLoadBalancingV2::LoadBalancer
<a name="otel-enrichment-aws-gatewayelb-aws-elasticloadbalancingv2-loadbalancer"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveFlowCount | ActiveFlowCount | Histogram | AvailabilityZone, LoadBalancer | 
| HealthyHostCount | HealthyHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| NewFlowCount | NewFlowCount | Sum | AvailabilityZone, LoadBalancer | 
| ProcessedBytes | ProcessedBytes | Sum | AvailabilityZone, LoadBalancer | 
| UnHealthyHostCount | UnHealthyHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 

## AWS/GlobalAccelerator
<a name="otel-enrichment-ns-aws-globalaccelerator"></a>

The `AWS/GlobalAccelerator` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/globalaccelerator`. All enriched instruments use Delta temporality.
+ [AWS::GlobalAccelerator::Accelerator](#otel-enrichment-aws-globalaccelerator-aws-globalaccelerator-accelerator)

### AWS::GlobalAccelerator::Accelerator
<a name="otel-enrichment-aws-globalaccelerator-aws-globalaccelerator-accelerator"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveFlowCount | ActiveFlowCount | Histogram | Accelerator, EndpointGroup, Listener | 
| Flows\_Dropped\_No\_Endpoint\_Found | Flows\_Dropped\_No\_Endpoint\_Found | Sum | Accelerator, Listener | 
| HealthyEndpointCount | HealthyEndpointCount | Histogram | Accelerator, EndpointGroup, Listener | 
| NewFlowCount | NewFlowCount | Sum | Accelerator, EndpointGroup, Listener | 
| PacketsProcessed | PacketsProcessed | Sum | Accelerator, EndpointGroup, Listener | 
| ProcessedBytesIn | ProcessedBytesIn | Sum | Accelerator, EndpointGroup, Listener | 
| ProcessedBytesOut | ProcessedBytesOut | Sum | Accelerator, EndpointGroup, Listener | 
| TCP\_AGA\_Reset\_Count | TCP\_AGA\_Reset\_Count | Sum | Accelerator, EndpointGroup, Listener | 
| TCP\_Client\_Reset\_Count | TCP\_Client\_Reset\_Count | Sum | Accelerator, EndpointGroup, Listener | 
| TCP\_Endpoint\_Reset\_Count | TCP\_Endpoint\_Reset\_Count | Sum | Accelerator, EndpointGroup, Listener | 
| UnhealthyEndpointCount | UnhealthyEndpointCount | Histogram | Accelerator, EndpointGroup, Listener | 

## AWS/IVSChat
<a name="otel-enrichment-ns-aws-ivschat"></a>

The `AWS/IVSChat` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ivschat`. All enriched instruments use Delta temporality.
+ [AWS::IVSChat::LoggingConfiguration](#otel-enrichment-aws-ivschat-aws-ivschat-loggingconfiguration)

### AWS::IVSChat::LoggingConfiguration
<a name="otel-enrichment-aws-ivschat-aws-ivschat-loggingconfiguration"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| LogDestinationAccessDeniedError | LogDestinationAccessDeniedError | Sum | LoggingConfiguration | 
| LogDestinationErrors | LogDestinationErrors | Sum | LoggingConfiguration | 
| LogDestinationResourceNotFoundErrors | LogDestinationResourceNotFoundErrors | Sum | LoggingConfiguration | 

## AWS/IoT
<a name="otel-enrichment-ns-aws-iot"></a>

The `AWS/IoT` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/iot`. All enriched instruments use Delta temporality.
+ [AWS::IoT::CACertificate](#otel-enrichment-aws-iot-aws-iot-cacertificate)
+ [AWS::IoT::ScheduledAudit](#otel-enrichment-aws-iot-aws-iot-scheduledaudit)
+ [AWS::IoT::SecurityProfile](#otel-enrichment-aws-iot-aws-iot-securityprofile)
+ [AWS::IoT::TopicRule](#otel-enrichment-aws-iot-aws-iot-topicrule)
+ [`job`](#otel-enrichment-aws-iot-job)

### AWS::IoT::CACertificate
<a name="otel-enrichment-aws-iot-aws-iot-cacertificate"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ProvisionThing.ClientError | ProvisionThing.ClientError | Sum | CaCertificateId | 
| ProvisionThing.ServerError | ProvisionThing.ServerError | Sum | CaCertificateId | 
| ProvisionThing.Success | ProvisionThing.Success | Sum | CaCertificateId | 

### AWS::IoT::ScheduledAudit
<a name="otel-enrichment-aws-iot-aws-iot-scheduledaudit"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| MisconfiguredDeviceDefenderNotification | MisconfiguredDeviceDefenderNotification | Sum | CheckName, ScheduledAuditName | 
| NonCompliantResources | NonCompliantResources | Sum | CheckName, ScheduledAuditName | 
| ResourcesEvaluated | ResourcesEvaluated | Sum | CheckName, ScheduledAuditName | 

### AWS::IoT::SecurityProfile
<a name="otel-enrichment-aws-iot-aws-iot-securityprofile"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BehaviorEvaluationCompleted | BehaviorEvaluationCompleted | Sum | BehaviorName, SecurityProfileName | 
| BehaviorEvaluationSkipped | BehaviorEvaluationSkipped | Sum | BehaviorName, SecurityProfileName | 
| MisconfiguredDeviceDefenderNotification | MisconfiguredDeviceDefenderNotification | Sum | BehaviorName, SecurityProfileName | 
| NumOfMetricsExceedingSizeLimit | NumOfMetricsExceedingSizeLimit | Sum | BehaviorName, SecurityProfileName | 
| NumOfMetricsExported | NumOfMetricsExported | Sum | BehaviorName, SecurityProfileName | 
| NumOfMetricsSkipped | NumOfMetricsSkipped | Sum | BehaviorName, SecurityProfileName | 
| Violations | Violations | Sum | BehaviorName, SecurityProfileName | 
| ViolationsCleared | ViolationsCleared | Sum | BehaviorName, SecurityProfileName | 
| ViolationsInvalidated | ViolationsInvalidated | Sum | BehaviorName, SecurityProfileName | 

### AWS::IoT::TopicRule
<a name="otel-enrichment-aws-iot-aws-iot-topicrule"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ErrorActionFailure | ErrorActionFailure | Sum | ActionType, RuleName | 
| ErrorActionHttpDestinationNotEnabled | ErrorActionHttpDestinationNotEnabled | Sum | ActionType, RuleName | 
| ErrorActionSuccess | ErrorActionSuccess | Sum | ActionType, RuleName | 
| Failure | Failure | Sum | ActionType, RuleName | 
| HttpCode\_4XX | HttpCode\_4XX | Sum | ActionType, RuleName | 
| HttpCode\_5XX | HttpCode\_5XX | Sum | ActionType, RuleName | 
| HttpCode\_Other | HttpCode\_Other | Sum | ActionType, RuleName | 
| HttpInvalidUrl | HttpInvalidUrl | Sum | ActionType, RuleName | 
| HttpRequestTimeout | HttpRequestTimeout | Sum | ActionType, RuleName | 
| HttpUnknownHost | HttpUnknownHost | Sum | ActionType, RuleName | 
| ParseError | ParseError | Sum | RuleName | 
| RequestTimeout | RequestTimeout | Sum | ActionType, RuleName | 
| RuleMessageThrottled | RuleMessageThrottled | Sum | RuleName | 
| RuleNotFound | RuleNotFound | Sum | RuleName | 
| RulesExecuted | RulesExecuted | Sum | RuleName | 
| SaslAuthFailed | SaslAuthFailed | Sum | ActionType, RuleName | 
| Success | Success | Sum | ActionType, RuleName | 
| TopicMatch | TopicMatch | Sum | RuleName | 

### `job`
<a name="otel-enrichment-aws-iot-job"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CanceledJobExecutionCount | CanceledJobExecutionCount | Sum | JobId | 
| CanceledJobExecutionTotalCount | CanceledJobExecutionTotalCount | Histogram | JobId | 
| ClientErrorCount | ClientErrorCount | Sum | JobId | 
| FailedJobExecutionCount | FailedJobExecutionCount | Sum | JobId | 
| FailedJobExecutionTotalCount | FailedJobExecutionTotalCount | Histogram | JobId | 
| InProgressJobExecutionCount | InProgressJobExecutionCount | Sum | JobId | 
| InProgressJobExecutionTotalCount | InProgressJobExecutionTotalCount | Histogram | JobId | 
| QueuedJobExecutionCount | QueuedJobExecutionCount | Sum | JobId | 
| QueuedJobExecutionTotalCount | QueuedJobExecutionTotalCount | Histogram | JobId | 
| RejectedJobExecutionCount | RejectedJobExecutionCount | Sum | JobId | 
| RejectedJobExecutionTotalCount | RejectedJobExecutionTotalCount | Histogram | JobId | 
| RemovedJobExecutionCount | RemovedJobExecutionCount | Sum | JobId | 
| RemovedJobExecutionTotalCount | RemovedJobExecutionTotalCount | Histogram | JobId | 
| ServerErrorCount | ServerErrorCount | Sum | JobId | 
| SuccededJobExecutionCount | SuccededJobExecutionCount | Sum | JobId | 
| SuccededJobExecutionTotalCount | SuccededJobExecutionTotalCount | Histogram | JobId | 
| SucceededJobExecutionCount | SucceededJobExecutionCount | Sum | JobId | 
| SucceededJobExecutionTotalCount | SucceededJobExecutionTotalCount | Histogram | JobId | 
| TimedOutJobExecutionTotalCount | TimedOutJobExecutionTotalCount | Histogram | JobId | 

## AWS/KMS
<a name="otel-enrichment-ns-aws-kms"></a>

The `AWS/KMS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/kms`. All enriched instruments use Delta temporality.
+ [AWS::KMS::Key](#otel-enrichment-aws-kms-aws-kms-key)

### AWS::KMS::Key
<a name="otel-enrichment-aws-kms-aws-kms-key"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| SecondsUntilKeyMaterialExpiration | SecondsUntilKeyMaterialExpiration | Histogram | KeyId | 

## AWS/Kafka
<a name="otel-enrichment-ns-aws-kafka"></a>

The `AWS/Kafka` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/kafka`. All enriched instruments use Delta temporality.
+ [`broker`](#otel-enrichment-aws-kafka-broker)
+ [`broker-client-auth`](#otel-enrichment-aws-kafka-broker-client-auth)
+ [`cluster`](#otel-enrichment-aws-kafka-cluster)
+ [`consumer-group`](#otel-enrichment-aws-kafka-consumer-group)
+ [`consumer-group-partition`](#otel-enrichment-aws-kafka-consumer-group-partition)
+ [`replicator`](#otel-enrichment-aws-kafka-replicator)
+ [`replicator-topic`](#otel-enrichment-aws-kafka-replicator-topic)
+ [`topic`](#otel-enrichment-aws-kafka-topic)

### `broker`
<a name="otel-enrichment-aws-kafka-broker"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BurstBalance | BurstBalance | Histogram | Broker ID, Cluster Name | 
| BwInAllowanceExceeded | BwInAllowanceExceeded | Sum | Broker ID, Cluster Name | 
| BwOutAllowanceExceeded | BwOutAllowanceExceeded | Sum | Broker ID, Cluster Name | 
| CPUCreditBalance | CPUCreditBalance | Histogram | Broker ID, Cluster Name | 
| CPUCreditUsage | CPUCreditUsage | Sum | Broker ID, Cluster Name | 
| ConnectionCloseRate | ConnectionCloseRate | Histogram | Broker ID, Cluster Name | 
| ConnectionCount | ConnectionCount | Histogram | Broker ID, Cluster Name | 
| ConnectionCreationRate | ConnectionCreationRate | Histogram | Broker ID, Cluster Name | 
| ConntrackAllowanceExceeded | ConntrackAllowanceExceeded | Sum | Broker ID, Cluster Name | 
| CpuIdle | CpuIdle | Histogram | Broker ID, Cluster Name | 
| CpuIoWait | CpuIoWait | Histogram | Broker ID, Cluster Name | 
| CpuSystem | CpuSystem | Histogram | Broker ID, Cluster Name | 
| CpuUser | CpuUser | Histogram | Broker ID, Cluster Name | 
| FetchConsumerLocalTimeMsMean | FetchConsumerLocalTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchConsumerRequestQueueTimeMsMean | FetchConsumerRequestQueueTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchConsumerResponseQueueTimeMsMean | FetchConsumerResponseQueueTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchConsumerResponseSendTimeMsMean | FetchConsumerResponseSendTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchConsumerTotalTimeMsMean | FetchConsumerTotalTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchFollowerLocalTimeMsMean | FetchFollowerLocalTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchFollowerRequestQueueTimeMsMean | FetchFollowerRequestQueueTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchFollowerResponseQueueTimeMsMean | FetchFollowerResponseQueueTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchFollowerResponseSendTimeMsMean | FetchFollowerResponseSendTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchFollowerTotalTimeMsMean | FetchFollowerTotalTimeMsMean | Histogram | Broker ID, Cluster Name | 
| FetchMessageConversionsPerSec | FetchMessageConversionsPerSec | Sum | Broker ID, Cluster Name | 
| FetchThrottleByteRate | FetchThrottleByteRate | Sum | Broker ID, Cluster Name | 
| FetchThrottleQueueSize | FetchThrottleQueueSize | Histogram | Broker ID, Cluster Name | 
| FetchThrottleTime | FetchThrottleTime | Histogram | Broker ID, Cluster Name | 
| HeapMemoryAfterGC | HeapMemoryAfterGC | Histogram | Broker ID, Cluster Name | 
| IAMNumberOfConnectionRequests | IAMNumberOfConnectionRequests | Sum | Broker ID, Cluster Name | 
| IAMTooManyConnections | IAMTooManyConnections | Sum | Broker ID, Cluster Name | 
| KafkaAppLogsDiskUsed | KafkaAppLogsDiskUsed | Histogram | Broker ID, Cluster Name | 
| KafkaDataLogsDiskUsed | KafkaDataLogsDiskUsed | Histogram | Broker ID, Cluster Name | 
| LeaderCount | LeaderCount | Histogram | Broker ID, Cluster Name | 
| LinklocalAllowanceExceeded | LinklocalAllowanceExceeded | Sum | Broker ID, Cluster Name | 
| MemoryBuffered | MemoryBuffered | Histogram | Broker ID, Cluster Name | 
| MemoryCached | MemoryCached | Histogram | Broker ID, Cluster Name | 
| MemoryFree | MemoryFree | Histogram | Broker ID, Cluster Name | 
| MemoryUsed | MemoryUsed | Histogram | Broker ID, Cluster Name | 
| MessagesInPerSec | MessagesInPerSec | Sum | Broker ID, Cluster Name | 
| NetworkProcessorAvgIdlePercent | NetworkProcessorAvgIdlePercent | Histogram | Broker ID, Cluster Name | 
| NetworkRxDropped | NetworkRxDropped | Sum | Broker ID, Cluster Name | 
| NetworkRxErrors | NetworkRxErrors | Sum | Broker ID, Cluster Name | 
| NetworkRxPackets | NetworkRxPackets | Sum | Broker ID, Cluster Name | 
| NetworkTxDropped | NetworkTxDropped | Sum | Broker ID, Cluster Name | 
| NetworkTxErrors | NetworkTxErrors | Sum | Broker ID, Cluster Name | 
| NetworkTxPackets | NetworkTxPackets | Sum | Broker ID, Cluster Name | 
| PartitionCount | PartitionCount | Histogram | Broker ID, Cluster Name | 
| PpsAllowanceExceeded | PpsAllowanceExceeded | Sum | Broker ID, Cluster Name | 
| ProduceLocalTimeMsMean | ProduceLocalTimeMsMean | Histogram | Broker ID, Cluster Name | 
| ProduceMessageConversionsPerSec | ProduceMessageConversionsPerSec | Sum | Broker ID, Cluster Name | 
| ProduceMessageConversionsTimeMsMean | ProduceMessageConversionsTimeMsMean | Histogram | Broker ID, Cluster Name | 
| ProduceRequestQueueTimeMsMean | ProduceRequestQueueTimeMsMean | Histogram | Broker ID, Cluster Name | 
| ProduceResponseQueueTimeMsMean | ProduceResponseQueueTimeMsMean | Histogram | Broker ID, Cluster Name | 
| ProduceResponseSendTimeMsMean | ProduceResponseSendTimeMsMean | Histogram | Broker ID, Cluster Name | 
| ProduceThrottleByteRate | ProduceThrottleByteRate | Sum | Broker ID, Cluster Name | 
| ProduceThrottleQueueSize | ProduceThrottleQueueSize | Histogram | Broker ID, Cluster Name | 
| ProduceThrottleTime | ProduceThrottleTime | Histogram | Broker ID, Cluster Name | 
| ProduceTotalTimeMsMean | ProduceTotalTimeMsMean | Histogram | Broker ID, Cluster Name | 
| RemoteCopyBytesPerSec | RemoteCopyBytesPerSec | Sum | Broker ID, Cluster Name | 
| RemoteCopyErrorsPerSec | RemoteCopyErrorsPerSec | Sum | Broker ID, Cluster Name | 
| RemoteCopyLagBytes | RemoteCopyLagBytes | Histogram | Broker ID, Cluster Name | 
| RemoteFetchBytesPerSec | RemoteFetchBytesPerSec | Sum | Broker ID, Cluster Name | 
| RemoteFetchErrorsPerSec | RemoteFetchErrorsPerSec | Sum | Broker ID, Cluster Name | 
| RemoteFetchRequestsPerSec | RemoteFetchRequestsPerSec | Sum | Broker ID, Cluster Name | 
| RemoteLogManagerTasksAvgIdlePercent | RemoteLogManagerTasksAvgIdlePercent | Histogram | Broker ID, Cluster Name | 
| RemoteLogReaderAvgIdlePercent | RemoteLogReaderAvgIdlePercent | Histogram | Broker ID, Cluster Name | 
| RemoteLogReaderTaskQueueSize | RemoteLogReaderTaskQueueSize | Histogram | Broker ID, Cluster Name | 
| RemoteLogSizeBytes | RemoteLogSizeBytes | Histogram | Broker ID, Cluster Name | 
| ReplicationBytesInPerSec | ReplicationBytesInPerSec | Sum | Broker ID, Cluster Name | 
| ReplicationBytesOutPerSec | ReplicationBytesOutPerSec | Sum | Broker ID, Cluster Name | 
| RequestBytesMean | RequestBytesMean | Histogram | Broker ID, Cluster Name | 
| RequestExemptFromThrottleTime | RequestExemptFromThrottleTime | Histogram | Broker ID, Cluster Name | 
| RequestHandlerAvgIdlePercent | RequestHandlerAvgIdlePercent | Histogram | Broker ID, Cluster Name | 
| RequestThrottleQueueSize | RequestThrottleQueueSize | Histogram | Broker ID, Cluster Name | 
| RequestThrottleTime | RequestThrottleTime | Histogram | Broker ID, Cluster Name | 
| RequestTime | RequestTime | Histogram | Broker ID, Cluster Name | 
| RootDiskUsed | RootDiskUsed | Histogram | Broker ID, Cluster Name | 
| SwapFree | SwapFree | Histogram | Broker ID, Cluster Name | 
| SwapUsed | SwapUsed | Histogram | Broker ID, Cluster Name | 
| TCPConnections | TCPConnections | Sum | Broker ID, Cluster Name | 
| TrafficBytes | TrafficBytes | Sum | Broker ID, Cluster Name | 
| TrafficShaping | TrafficShaping | Sum | Broker ID, Cluster Name | 
| UnderMinIsrPartitionCount | UnderMinIsrPartitionCount | Histogram | Broker ID, Cluster Name | 
| UnderReplicatedPartitions | UnderReplicatedPartitions | Histogram | Broker ID, Cluster Name | 
| UserPartitionExists | UserPartitionExists | Histogram | Broker ID, Cluster Name | 
| VolumeQueueLength | VolumeQueueLength | Histogram | Broker ID, Cluster Name | 
| VolumeReadBytes | VolumeReadBytes | Sum | Broker ID, Cluster Name | 
| VolumeReadOps | VolumeReadOps | Sum | Broker ID, Cluster Name | 
| VolumeTotalReadTime | VolumeTotalReadTime | Sum | Broker ID, Cluster Name | 
| VolumeTotalWriteTime | VolumeTotalWriteTime | Sum | Broker ID, Cluster Name | 
| VolumeWriteBytes | VolumeWriteBytes | Sum | Broker ID, Cluster Name | 
| VolumeWriteOps | VolumeWriteOps | Sum | Broker ID, Cluster Name | 
| ZooKeeperRequestLatencyMsMean | ZooKeeperRequestLatencyMsMean | Histogram | Broker ID, Cluster Name | 
| ZooKeeperSessionState | ZooKeeperSessionState | Histogram | Broker ID, Cluster Name | 

### `broker-client-auth`
<a name="otel-enrichment-aws-kafka-broker-client-auth"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ClientConnectionCount | ClientConnectionCount | Histogram | Broker ID, Client Authentication, Cluster Name | 

### `cluster`
<a name="otel-enrichment-aws-kafka-cluster"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveControllerCount | ActiveControllerCount | Histogram | Cluster Name | 
| GlobalPartitionCount | GlobalPartitionCount | Histogram | Cluster Name | 
| GlobalTopicCount | GlobalTopicCount | Histogram | Cluster Name | 
| OfflinePartitionsCount | OfflinePartitionsCount | Histogram | Cluster Name | 

### `consumer-group`
<a name="otel-enrichment-aws-kafka-consumer-group"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| EstimatedMaxTimeLag | EstimatedMaxTimeLag | Histogram | Cluster Name, Consumer Group, Topic | 
| MaxOffsetLag | MaxOffsetLag | Histogram | Cluster Name, Consumer Group, Topic | 
| RollingEstimatedTimeLagMax | RollingEstimatedTimeLagMax | Histogram | Cluster Name, Consumer Group, Topic | 
| SumOffsetLag | SumOffsetLag | Histogram | Cluster Name, Consumer Group, Topic | 

### `consumer-group-partition`
<a name="otel-enrichment-aws-kafka-consumer-group-partition"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| EstimatedTimeLag | EstimatedTimeLag | Histogram | Consumer Group, Partition, Topic | 
| OffsetLag | OffsetLag | Histogram | Consumer Group, Partition, Topic | 
| RollingEstimatedTimeLag | RollingEstimatedTimeLag | Histogram | Consumer Group, Partition, Topic | 

### `replicator`
<a name="otel-enrichment-aws-kafka-replicator"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ConsumerGroupCount | ConsumerGroupCount | Histogram | ReplicatorName | 
| ConsumerGroupOffsetSyncFailure | ConsumerGroupOffsetSyncFailure | Sum | ReplicatorName | 
| MessageLag | MessageLag | Histogram | ReplicatorName | 
| ReplicationLatency | ReplicationLatency | Histogram | ReplicatorName | 
| ReplicatorBytesInPerSec | ReplicatorBytesInPerSec | Sum | ReplicatorName | 
| ReplicatorBytesOutPerSec | ReplicatorBytesOutPerSec | Sum | ReplicatorName | 
| ReplicatorFailure | ReplicatorFailure | Sum | ReplicatorName | 
| ReplicatorThroughput | ReplicatorThroughput | Sum | ReplicatorName | 
| TopicCount | TopicCount | Histogram | ReplicatorName | 

### `replicator-topic`
<a name="otel-enrichment-aws-kafka-replicator-topic"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| MessageLag | MessageLagPerTopic | Histogram | ReplicatorName, Topic | 
| ReplicationLatency | ReplicationLatencyPerTopic | Histogram | ReplicatorName, Topic | 
| ReplicatorThroughput | ReplicatorThroughputPerTopic | Sum | ReplicatorName, Topic | 

### `topic`
<a name="otel-enrichment-aws-kafka-topic"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BytesInPerSec | BytesInPerSec | Sum | Broker ID, Cluster Name, Topic | 
| BytesOutPerSec | BytesOutPerSec | Sum | Broker ID, Cluster Name, Topic | 
| FetchMessageConversionsPerSec | FetchMessageConversionsPerSecPerTopic | Sum | Broker ID, Cluster Name, Topic | 
| MessagesInPerSec | MessagesInPerSecPerTopic | Sum | Broker ID, Cluster Name, Topic | 
| ProduceMessageConversionsPerSec | ProduceMessageConversionsPerSecPerTopic | Sum | Broker ID, Cluster Name, Topic | 
| RemoteCopyBytesPerSec | RemoteCopyBytesPerSecPerTopic | Sum | Broker ID, Cluster Name, Topic | 
| RemoteCopyErrorsPerSec | RemoteCopyErrorsPerSecPerTopic | Sum | Broker ID, Cluster Name, Topic | 
| RemoteFetchBytesPerSec | RemoteFetchBytesPerSecPerTopic | Sum | Broker ID, Cluster Name, Topic | 
| RemoteFetchErrorsPerSec | RemoteFetchErrorsPerSecPerTopic | Sum | Broker ID, Cluster Name, Topic | 
| RemoteFetchRequestsPerSec | RemoteFetchRequestsPerSecPerTopic | Sum | Broker ID, Cluster Name, Topic | 
| RemoteLogSizeBytes | RemoteLogSizeBytesPerTopic | Histogram | Broker ID, Cluster Name, Topic | 

## AWS/Kendra
<a name="otel-enrichment-ns-aws-kendra"></a>

The `AWS/Kendra` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/kendra`. All enriched instruments use Delta temporality.
+ [AWS::Kendra::DataSource](#otel-enrichment-aws-kendra-aws-kendra-datasource)
+ [AWS::Kendra::Index](#otel-enrichment-aws-kendra-aws-kendra-index)

### AWS::Kendra::DataSource
<a name="otel-enrichment-aws-kendra-aws-kendra-datasource"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| DataSourceDocumentCount | DataSourceDocumentCount | Histogram | DataSourceId, IndexId | 
| DataSourceSyncRuntime | DataSourceSyncRuntime | Histogram | DataSourceId, IndexId | 
| DocumentsCrawled | DocumentsCrawled | Sum | DataSourceId, IndexId | 
| DocumentsFailedToIndex | DocumentsFailedToIndex | Sum | DataSourceId, IndexId | 
| DocumentsIndexed | DocumentsIndexed | Sum | DataSourceId, IndexId | 
| DocumentsSkippedInvalidMetadata | DocumentsSkippedInvalidMetadata | Sum | DataSourceId, IndexId | 
| DocumentsSkippedNoChange | DocumentsSkippedNoChange | Sum | DataSourceId, IndexId | 
| DocumentsSubmittedForDeletion | DocumentsSubmittedForDeletion | Sum | DataSourceId, IndexId | 
| DocumentsSubmittedForDeletionFailed | DocumentsSubmittedForDeletionFailed | Sum | DataSourceId, IndexId | 
| DocumentsSubmittedForIndexing | DocumentsSubmittedForIndexing | Sum | DataSourceId, IndexId | 
| DocumentsSubmittedForIndexingFailed | DocumentsSubmittedForIndexingFailed | Sum | DataSourceId, IndexId | 
| DocumentsWithoutAcl | DocumentsWithoutAcl | Sum | AwsAccountId, DataSourceId, DataSourceType, IndexId | 
| MetadataFilesCrawled | MetadataFilesCrawled | Sum | DataSourceId, IndexId | 
| PrincipalGroupsScanned | PrincipalGroupsScanned | Sum | DataSourceId, IndexId | 

### AWS::Kendra::Index
<a name="otel-enrichment-aws-kendra-aws-kendra-index"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ClickFeedbackSubmittedCount | ClickFeedbackSubmittedCount | Sum | IndexId | 
| GroupProcessed | GroupProcessed | Sum | IndexId | 
| GroupProcessedButNotPersistent | GroupProcessedButNotPersistent | Sum | IndexId | 
| GroupReceived | GroupReceived | Sum | IndexId | 
| GroupUpdateLatencyInMilliSeconds | GroupUpdateLatencyInMilliSeconds | Histogram | IndexId | 
| GroupWithOlderOrderingIdSkipped | GroupWithOlderOrderingIdSkipped | Sum | IndexId | 
| IndexDocumentCount | IndexDocumentCount | Histogram | IndexId | 
| IndexDocumentStorageSize | IndexDocumentStorageSize | Histogram | IndexId | 
| IndexQueryCount | IndexQueryCount | Sum | IndexId | 
| ProvisionedIndexDocumentCount | ProvisionedIndexDocumentCount | Histogram | IndexId | 
| ProvisionedIndexStorageSize | ProvisionedIndexStorageSize | Histogram | IndexId | 
| RelevantFeedbackSubmittedCount | RelevantFeedbackSubmittedCount | Sum | IndexId | 

## AWS/Kinesis
<a name="otel-enrichment-ns-aws-kinesis"></a>

The `AWS/Kinesis` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/kinesis`. All enriched instruments use Delta temporality.
+ [AWS::Kinesis::Stream](#otel-enrichment-aws-kinesis-aws-kinesis-stream)

### AWS::Kinesis::Stream
<a name="otel-enrichment-aws-kinesis-aws-kinesis-stream"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| GetRecords.Bytes | GetRecords.Bytes | Sum | StreamName | 
| GetRecords.IteratorAgeMilliseconds | GetRecords.IteratorAgeMilliseconds | Histogram | StreamName | 
| GetRecords.Latency | GetRecords.Latency | Histogram | StreamName | 
| GetRecords.Records | GetRecords.Records | Sum | StreamName | 
| GetRecords.Success | GetRecords.Success | Sum | StreamName | 
| IncomingBytes | IncomingBytes | Sum | StreamName | 
| IncomingBytes | IncomingBytesByShard | Sum | ShardId, StreamName | 
| IncomingRecords | IncomingRecords | Sum | StreamName | 
| IncomingRecords | IncomingRecordsByShard | Sum | ShardId, StreamName | 
| IteratorAgeMilliseconds | IteratorAgeMilliseconds | Histogram | ShardId, StreamName | 
| OutgoingBytes | OutgoingBytes | Sum | ShardId, StreamName | 
| OutgoingRecords | OutgoingRecords | Sum | ShardId, StreamName | 
| PutRecord.Bytes | PutRecord.Bytes | Sum | StreamName | 
| PutRecord.Latency | PutRecord.Latency | Histogram | StreamName | 
| PutRecord.Success | PutRecord.Success | Sum | StreamName | 
| PutRecords.Bytes | PutRecords.Bytes | Sum | StreamName | 
| PutRecords.FailedRecords | PutRecords.FailedRecords | Sum | StreamName | 
| PutRecords.Latency | PutRecords.Latency | Histogram | StreamName | 
| PutRecords.Success | PutRecords.Success | Sum | StreamName | 
| PutRecords.SuccessfulRecords | PutRecords.SuccessfulRecords | Sum | StreamName | 
| PutRecords.ThrottledRecords | PutRecords.ThrottledRecords | Sum | StreamName | 
| PutRecords.TotalRecords | PutRecords.TotalRecords | Sum | StreamName | 
| ReadProvisionedThroughputExceeded | ReadProvisionedThroughputExceeded | Sum | StreamName | 
| ReadProvisionedThroughputExceeded | ReadProvisionedThroughputExceededByShard | Sum | ShardId, StreamName | 
| SubscribeToShard.RateExceeded | SubscribeToShard.RateExceeded | Sum | ConsumerName, StreamName | 
| SubscribeToShard.Success | SubscribeToShard.Success | Sum | ConsumerName, StreamName | 
| SubscribeToShardEvent.Bytes | SubscribeToShardEvent.Bytes | Sum | ConsumerName, StreamName | 
| SubscribeToShardEvent.MillisBehindLatest | SubscribeToShardEvent.MillisBehindLatest | Histogram | ConsumerName, StreamName | 
| SubscribeToShardEvent.Records | SubscribeToShardEvent.Records | Sum | ConsumerName, StreamName | 
| SubscribeToShardEvent.Success | SubscribeToShardEvent.Success | Sum | ConsumerName, StreamName | 
| WriteProvisionedThroughputExceeded | WriteProvisionedThroughputExceeded | Sum | StreamName | 
| WriteProvisionedThroughputExceeded | WriteProvisionedThroughputExceededByShard | Sum | ShardId, StreamName | 

## AWS/KinesisAnalytics
<a name="otel-enrichment-ns-aws-kinesisanalytics"></a>

The `AWS/KinesisAnalytics` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/kinesisanalytics`. All enriched instruments use Delta temporality.
+ [AWS::KinesisAnalyticsV2::Application](#otel-enrichment-aws-kinesisanalytics-aws-kinesisanalyticsv2-application)

### AWS::KinesisAnalyticsV2::Application
<a name="otel-enrichment-aws-kinesisanalytics-aws-kinesisanalyticsv2-application"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| KPUs | KPUs | Histogram | Application | 
| KPUs-Interactive | KPUs-Interactive | Histogram | Application | 
| backPressuredTimeMsPerSecond | backPressuredTimeMsPerSecond | Histogram | Application | 
| backPressuredTimeMsPerSecond | backPressuredTimeMsPerSecondByTask | Histogram | Application, Task | 
| busyTimeMsPerSecond | busyTimeMsPerSecond | Histogram | Application | 
| busyTimeMsPerSecond | busyTimeMsPerSecondByTask | Histogram | Application, Task | 
| bytesRequestedPerFetch | bytesRequestedPerFetch | Histogram | Application, Flow, Id | 
| cancellingTime | cancellingTime | Histogram | Application | 
| committedOffsets | committedOffsets | Histogram | Application, Flow, Topic | 
| containerCPUUtilization | containerCPUUtilization | Histogram | Application | 
| containerDiskUtilization | containerDiskUtilization | Histogram | Application | 
| containerMemoryUtilization | containerMemoryUtilization | Histogram | Application | 
| cpuUtilization | cpuUtilization | Histogram | Application | 
| currentInputWatermark | currentInputWatermark | Histogram | Application | 
| currentInputWatermark | currentInputWatermarkByTask | Histogram | Application, Task | 
| currentOffsets | currentOffsets | Histogram | Application, Flow, Topic | 
| currentOutputWatermark | currentOutputWatermark | Histogram | Application | 
| currentOutputWatermark | currentOutputWatermarkByTask | Histogram | Application, Task | 
| downtime | downtime | Histogram | Application | 
| failingTime | failingTime | Histogram | Application | 
| fullRestarts | fullRestarts | Sum | Application | 
| heapMemoryUtilization | heapMemoryUtilization | Histogram | Application | 
| idleTimeMsPerSecond | idleTimeMsPerSecond | Histogram | Application | 
| idleTimeMsPerSecond | idleTimeMsPerSecondByTask | Histogram | Application, Task | 
| jobmanagerFileDescriptorsMax | jobmanagerFileDescriptorsMax | Histogram | Application | 
| jobmanagerFileDescriptorsOpen | jobmanagerFileDescriptorsOpen | Histogram | Application | 
| jobmanagerHeapMemoryUtilization | jobmanagerHeapMemoryUtilization | Histogram | Application | 
| jobmanagerMetaspaceMemoryUtilization | jobmanagerMetaspaceMemoryUtilization | Histogram | Application | 
| lastCheckpointDuration | lastCheckpointDuration | Histogram | Application | 
| lastCheckpointSize | lastCheckpointSize | Histogram | Application | 
| managedMemoryTotal | managedMemoryTotal | Histogram | Application | 
| managedMemoryUsed | managedMemoryUsed | Histogram | Application | 
| managedMemoryUtilization | managedMemoryUtilization | Histogram | Application | 
| metaspaceMemoryUtilization | metaspaceMemoryUtilization | Histogram | Application | 
| millisBehindLatest | millisBehindLatest | Histogram | Application, Flow, Id | 
| numLateRecordsDropped | numLateRecordsDropped | Sum | Application | 
| numLateRecordsDropped | numLateRecordsDroppedByOperator | Histogram | Application, Task, TaskOperator | 
| numRecordsIn | numRecordsIn | Sum | Application | 
| numRecordsIn | numRecordsInByTask | Histogram | Application, Task | 
| numRecordsInPerSecond | numRecordsInPerSecond | Histogram | Application | 
| numRecordsInPerSecond | numRecordsInPerSecondByTask | Histogram | Application, Task | 
| numRecordsOut | numRecordsOut | Sum | Application | 
| numRecordsOut | numRecordsOutByTask | Histogram | Application, Task | 
| numRecordsOutPerSecond | numRecordsOutPerSecond | Histogram | Application | 
| numRecordsOutPerSecond | numRecordsOutPerSecondByTask | Histogram | Application, Task | 
| numRestarts | numRestarts | Sum | Application | 
| numberOfFailedCheckpoints | numberOfFailedCheckpoints | Sum | Application | 
| oldGenerationGCCount | oldGenerationGCCount | Sum | Application | 
| oldGenerationGCTime | oldGenerationGCTime | Sum | Application | 
| restartingTime | restartingTime | Histogram | Application | 
| runningTime | runningTime | Histogram | Application | 
| taskmanagerFileDescriptorsMax | taskmanagerFileDescriptorsMax | Histogram | Application | 
| taskmanagerFileDescriptorsOpen | taskmanagerFileDescriptorsOpen | Histogram | Application | 
| threadCount | threadCount | Histogram | Application | 
| threadsCount | threadsCount | Histogram | Application | 
| uptime | uptime | Histogram | Application | 
| zeppelinCpuUtilization | zeppelinCpuUtilization | Histogram | Application | 
| zeppelinHeapMemoryUtilization | zeppelinHeapMemoryUtilization | Histogram | Application | 
| zeppelinServerUptime | zeppelinServerUptime | Histogram | Application | 
| zeppelinThreadCount | zeppelinThreadCount | Histogram | Application | 
| zeppelinWaitingJobs | zeppelinWaitingJobs | Histogram | Application | 

## AWS/Lambda
<a name="otel-enrichment-ns-aws-lambda"></a>

The `AWS/Lambda` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/lambda`. All enriched instruments use Delta temporality.
+ [AWS::Lambda::CapacityProvider](#otel-enrichment-aws-lambda-aws-lambda-capacityprovider)
+ [AWS::Lambda::EventSourceMapping](#otel-enrichment-aws-lambda-aws-lambda-eventsourcemapping)
+ [AWS::Lambda::Function](#otel-enrichment-aws-lambda-aws-lambda-function)

### AWS::Lambda::CapacityProvider
<a name="otel-enrichment-aws-lambda-aws-lambda-capacityprovider"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ExecutionEnvironmentCPUUtilization | ExecutionEnvironmentCPUUtilization | Histogram | CapacityProviderName, FunctionName, Resource | 
| ExecutionEnvironmentConcurrency | ExecutionEnvironmentConcurrency | Histogram | CapacityProviderName, FunctionName, Resource | 
| ExecutionEnvironmentConcurrencyLimit | ExecutionEnvironmentConcurrencyLimit | Histogram | CapacityProviderName, FunctionName, Resource | 
| ExecutionEnvironmentMemoryUtilization | ExecutionEnvironmentMemoryUtilization | Histogram | CapacityProviderName, FunctionName, Resource | 

### AWS::Lambda::EventSourceMapping
<a name="otel-enrichment-aws-lambda-aws-lambda-eventsourcemapping"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CommittedEventCount | CommittedEventCount | Sum | EventSourceMappingUUID | 
| DeletedEventCount | DeletedEventCount | Sum | EventSourceMappingUUID | 
| DroppedEventCount | DroppedEventCount | Sum | EventSourceMappingUUID | 
| EventPollerThroughputInBytes | EventPollerThroughputInBytes | Sum | EventSourceMappingUUID | 
| EventPollerUnit | EventPollerUnit | Histogram | EventSourceMappingUUID | 
| FailedInvokeEventCount | FailedInvokeEventCount | Sum | EventSourceMappingUUID | 
| FilteredOutEventCount | FilteredOutEventCount | Sum | EventSourceMappingUUID | 
| InvokedEventCount | InvokedEventCount | Sum | EventSourceMappingUUID | 
| IteratorAge | IteratorAge | Histogram | EventSourceMappingUUID | 
| MaxOffsetLag | MaxOffsetLag | Histogram | EventSourceMappingUUID | 
| OnFailureDestinationDeliveredEventCount | OnFailureDestinationDeliveredEventCount | Sum | EventSourceMappingUUID | 
| PolledEventCount | PolledEventCount | Sum | EventSourceMappingUUID | 
| ProvisionedPollers | ProvisionedPollers | Histogram | EventSourceMappingUUID | 
| SumOffsetLag | SumOffsetLag | Histogram | EventSourceMappingUUID | 

### AWS::Lambda::Function
<a name="otel-enrichment-aws-lambda-aws-lambda-function"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AsyncEventAge | AsyncEventAge | Histogram | FunctionName, Resource | 
| AsyncEventsDropped | AsyncEventsDropped | Sum | FunctionName, Resource | 
| AsyncEventsReceived | AsyncEventsReceived | Sum | FunctionName, Resource | 
| CPUThrottles | CPUThrottles | Sum | FunctionName, Resource | 
| ConcurrencyThrottles | ConcurrencyThrottles | Sum | FunctionName, Resource | 
| ConcurrentExecutions | ConcurrentExecutions | Histogram | FunctionName, Resource | 
| DeadLetterErrors | DeadLetterErrors | Sum | FunctionName, Resource | 
| DestinationDeliveryFailures | DestinationDeliveryFailures | Sum | FunctionName, Resource | 
| DiskThrottles | DiskThrottles | Sum | FunctionName, Resource | 
| DurableExecutionDuration | DurableExecutionDuration | Histogram | FunctionName, Resource | 
| DurableExecutionFailed | DurableExecutionFailed | Sum | FunctionName, Resource | 
| DurableExecutionOperations | DurableExecutionOperations | Sum | FunctionName, Resource | 
| DurableExecutionStarted | DurableExecutionStarted | Sum | FunctionName, Resource | 
| DurableExecutionStopped | DurableExecutionStopped | Sum | FunctionName, Resource | 
| DurableExecutionStorageWrittenBytes | DurableExecutionStorageWrittenBytes | Sum | FunctionName, Resource | 
| DurableExecutionSucceeded | DurableExecutionSucceeded | Sum | FunctionName, Resource | 
| DurableExecutionTimedOut | DurableExecutionTimedOut | Sum | FunctionName, Resource | 
| Duration | Duration | Histogram | FunctionName, Resource | 
| Errors | Errors | Sum | FunctionName, Resource | 
| Invocations | Invocations | Sum | FunctionName, Resource | 
| IteratorAge | IteratorAge | Histogram | FunctionName, Resource | 
| MemoryThrottles | MemoryThrottles | Sum | FunctionName, Resource | 
| OffsetLag | OffsetLag | Histogram | FunctionName, Resource | 
| PostRuntimeExtensionsDuration | PostRuntimeExtensionsDuration | Histogram | FunctionName, Resource | 
| ProvisionedConcurrencyInvocations | ProvisionedConcurrencyInvocations | Sum | FunctionName, Resource | 
| ProvisionedConcurrencySpilloverInvocations | ProvisionedConcurrencySpilloverInvocations | Sum | FunctionName, Resource | 
| ProvisionedConcurrencyUtilization | ProvisionedConcurrencyUtilization | Histogram | FunctionName, Resource | 
| ProvisionedConcurrentExecutions | ProvisionedConcurrentExecutions | Histogram | FunctionName, Resource | 
| RecursiveInvocationsDropped | RecursiveInvocationsDropped | Sum | FunctionName, Resource | 
| SignatureValidationErrors | SignatureValidationErrors | Sum | FunctionName, Resource | 
| StreamedOutboundBytes | StreamedOutboundBytes | Sum | FunctionName, Resource | 
| StreamedOutboundThroughput | StreamedOutboundThroughput | Histogram | FunctionName, Resource | 
| Throttles | Throttles | Sum | FunctionName, Resource | 
| TimeToFirstByteLatency | TimeToFirstByteLatency | Histogram | FunctionName, Resource | 
| TimeToLastByteLatency | TimeToLastByteLatency | Histogram | FunctionName, Resource | 
| Url4xxCount | Url4xxCount | Sum | FunctionName, Resource | 
| Url5xxCount | Url5xxCount | Sum | FunctionName, Resource | 
| UrlRequestCount | UrlRequestCount | Sum | FunctionName, Resource | 
| UrlRequestLatency | UrlRequestLatency | Histogram | FunctionName, Resource | 

## AWS/M2
<a name="otel-enrichment-ns-aws-m2"></a>

The `AWS/M2` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/m2`. All enriched instruments use Delta temporality.
+ [AWS::M2::Application](#otel-enrichment-aws-m2-aws-m2-application)

### AWS::M2::Application
<a name="otel-enrichment-aws-m2-aws-m2-application"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BatchJobCompletedCount | BatchJobCompletedCount | Sum | ApplicationId | 
| BatchJobFailedCount | BatchJobFailedCount | Sum | ApplicationId | 
| JvmMemoryFree | JvmMemoryFree | Histogram | ApplicationId | 
| JvmMemoryMax | JvmMemoryMax | Histogram | ApplicationId | 
| JvmMemoryUsed | JvmMemoryUsed | Histogram | ApplicationId | 
| ProcessesActiveCount | ProcessesActiveCount | Sum | ApplicationId | 
| SessionCount | SessionCount | Histogram | ApplicationId | 
| SharedMemoryFree | SharedMemoryFree | Histogram | ApplicationId | 
| SharedMemoryTotal | SharedMemoryTotal | Histogram | ApplicationId | 
| ThreadActiveCount | ThreadActiveCount | Histogram | ApplicationId | 
| TransactionCompletedCount | TransactionCompletedCount | Sum | ApplicationId | 
| TransactionFailedCount | TransactionFailedCount | Sum | ApplicationId | 
| TransactionResponseTime | TransactionResponseTime | Histogram | ApplicationId | 

## AWS/MWAA
<a name="otel-enrichment-ns-aws-mwaa"></a>

The `AWS/MWAA` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/airflow`. All enriched instruments use Delta temporality.
+ [AWS::MWAA::Environment](#otel-enrichment-aws-mwaa-aws-mwaa-environment)

### AWS::MWAA::Environment
<a name="otel-enrichment-aws-mwaa-aws-mwaa-environment"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveConnectionCount | ActiveConnectionCount | Histogram | Environment | 
| ApproximateAgeOfOldestTask | ApproximateAgeOfOldestTask | Histogram | Environment | 
| CPUUtilization | CPUUtilization | Histogram | Cluster, Environment | 
| CPUUtilization | CPUUtilizationPerDatabaseRole | Histogram | DatabaseRole, Environment | 
| DatabaseConnections | DatabaseConnections | Histogram | DatabaseRole, Environment | 
| DiskQueueDepth | DiskQueueDepth | Histogram | DatabaseRole, Environment | 
| EphemeralStorageReserved | EphemeralStorageReserved | Histogram | Cluster, Environment | 
| EphemeralStorageUtilized | EphemeralStorageUtilized | Histogram | Cluster, Environment | 
| FreeableMemory | FreeableMemory | Histogram | DatabaseRole, Environment | 
| MemoryUtilization | MemoryUtilization | Histogram | Cluster, Environment | 
| NetworkReceiveThroughput | NetworkReceiveThroughput | Histogram | DatabaseRole, Environment | 
| NetworkRxBytes | NetworkRxBytes | Sum | Cluster, Environment | 
| NetworkTransmitThroughput | NetworkTransmitThroughput | Histogram | DatabaseRole, Environment | 
| NetworkTxBytes | NetworkTxBytes | Sum | Cluster, Environment | 
| QueuedTasks | QueuedTasks | Histogram | Environment | 
| ReadIOPS | ReadIOPS | Histogram | DatabaseRole, Environment | 
| ReadLatency | ReadLatency | Histogram | DatabaseRole, Environment | 
| ReadThroughput | ReadThroughput | Histogram | DatabaseRole, Environment | 
| RunningTasks | RunningTasks | Histogram | Environment | 
| WriteIOPS | WriteIOPS | Histogram | DatabaseRole, Environment | 
| WriteLatency | WriteLatency | Histogram | DatabaseRole, Environment | 
| WriteThroughput | WriteThroughput | Histogram | DatabaseRole, Environment | 

## AWS/MediaTailor
<a name="otel-enrichment-ns-aws-mediatailor"></a>

The `AWS/MediaTailor` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/mediatailor`. All enriched instruments use Delta temporality.
+ [AWS::MediaTailor::Channel](#otel-enrichment-aws-mediatailor-aws-mediatailor-channel)

### AWS::MediaTailor::Channel
<a name="otel-enrichment-aws-mediatailor-aws-mediatailor-channel"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 4xxErrorCount | 4xxErrorCount | Sum | Channel, Output | 
| 5xxErrorCount | 5xxErrorCount | Sum | Channel, Output | 
| RequestCount | RequestCount | Sum | Channel, Output | 
| TotalTime | TotalTime | Histogram | Channel, Output | 

## AWS/MemoryDB
<a name="otel-enrichment-ns-aws-memorydb"></a>

The `AWS/MemoryDB` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/memorydb`. All enriched instruments use Delta temporality.
+ [AWS::MemoryDB::Cluster](#otel-enrichment-aws-memorydb-aws-memorydb-cluster)

### AWS::MemoryDB::Cluster
<a name="otel-enrichment-aws-memorydb-aws-memorydb-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveDefragHits | ActiveDefragHits | Sum | ClusterName, NodeName | 
| AuthenticationFailures | AuthenticationFailures | Sum | ClusterName, NodeName | 
| BytesReadFromDisk | BytesReadFromDisk | Sum | ClusterName, NodeName | 
| BytesUsedForMemoryDB | BytesUsedForMemoryDB | Histogram | ClusterName, NodeName | 
| BytesWrittenToDisk | BytesWrittenToDisk | Sum | ClusterName, NodeName | 
| CPUUtilization | CPUUtilization | Histogram | ClusterName, NodeName | 
| ChannelAuthorizationFailures | ChannelAuthorizationFailures | Sum | ClusterName, NodeName | 
| CommandAuthorizationFailures | CommandAuthorizationFailures | Sum | ClusterName, NodeName | 
| CurrConnections | CurrConnections | Histogram | ClusterName, NodeName | 
| CurrItems | CurrItems | Histogram | ClusterName, NodeName | 
| DB0AverageTTL | DB0AverageTTL | Histogram | ClusterName, NodeName | 
| DatabaseCapacityUsagePercentage | DatabaseCapacityUsagePercentage | Histogram | ClusterName, NodeName | 
| DatabaseMemoryUsagePercentage | DatabaseMemoryUsagePercentage | Histogram | ClusterName, NodeName | 
| EngineCPUUtilization | EngineCPUUtilization | Histogram | ClusterName, NodeName | 
| ErrorCount | ErrorCount | Sum | ClusterName, NodeName | 
| EvalBasedCmds | EvalBasedCmds | Sum | ClusterName, NodeName | 
| Evictions | Evictions | Sum | ClusterName, NodeName | 
| FreeableMemory | FreeableMemory | Histogram | ClusterName, NodeName | 
| GetTypeCmds | GetTypeCmds | Sum | ClusterName, NodeName | 
| HashBasedCmds | HashBasedCmds | Sum | ClusterName, NodeName | 
| IamAuthenticationExpirations | IamAuthenticationExpirations | Sum | ClusterName, NodeName | 
| IamAuthenticationThrottling | IamAuthenticationThrottling | Sum | ClusterName, NodeName | 
| IsPrimary | IsPrimary | Histogram | ClusterName, NodeName | 
| JsonBasedCmds | JsonBasedCmds | Sum | ClusterName, NodeName | 
| JsonBasedGetCmds | JsonBasedGetCmds | Sum | ClusterName, NodeName | 
| JsonBasedSetCmds | JsonBasedSetCmds | Sum | ClusterName, NodeName | 
| KeyAuthorizationFailures | KeyAuthorizationFailures | Sum | ClusterName, NodeName | 
| KeyBasedCmds | KeyBasedCmds | Sum | ClusterName, NodeName | 
| KeysTracked | KeysTracked | Histogram | ClusterName, NodeName | 
| KeyspaceHits | KeyspaceHits | Sum | ClusterName, NodeName | 
| KeyspaceMisses | KeyspaceMisses | Sum | ClusterName, NodeName | 
| ListBasedCmds | ListBasedCmds | Sum | ClusterName, NodeName | 
| MaxReplicationThroughput | MaxReplicationThroughput | Histogram | ClusterName, NodeName | 
| MemoryFragmentationRatio | MemoryFragmentationRatio | Histogram | ClusterName, NodeName | 
| NetworkBandwidthInAllowanceExceeded | NetworkBandwidthInAllowanceExceeded | Sum | ClusterName, NodeName | 
| NetworkBandwidthOutAllowanceExceeded | NetworkBandwidthOutAllowanceExceeded | Sum | ClusterName, NodeName | 
| NetworkBytesIn | NetworkBytesIn | Sum | ClusterName, NodeName | 
| NetworkBytesOut | NetworkBytesOut | Sum | ClusterName, NodeName | 
| NetworkConntrackAllowanceExceeded | NetworkConntrackAllowanceExceeded | Sum | ClusterName, NodeName | 
| NetworkMaxBytesIn | NetworkMaxBytesIn | Histogram | ClusterName, NodeName | 
| NetworkMaxBytesOut | NetworkMaxBytesOut | Histogram | ClusterName, NodeName | 
| NetworkMaxPacketsIn | NetworkMaxPacketsIn | Histogram | ClusterName, NodeName | 
| NetworkMaxPacketsOut | NetworkMaxPacketsOut | Histogram | ClusterName, NodeName | 
| NetworkPacketsIn | NetworkPacketsIn | Sum | ClusterName, NodeName | 
| NetworkPacketsOut | NetworkPacketsOut | Sum | ClusterName, NodeName | 
| NetworkPacketsPerSecondAllowanceExceeded | NetworkPacketsPerSecondAllowanceExceeded | Sum | ClusterName, NodeName | 
| NewConnections | NewConnections | Sum | ClusterName, NodeName | 
| NonKeyTypeCmds | NonKeyTypeCmds | Sum | ClusterName, NodeName | 
| NumItemsReadFromDisk | NumItemsReadFromDisk | Sum | ClusterName, NodeName | 
| NumItemsWrittenToDisk | NumItemsWrittenToDisk | Sum | ClusterName, NodeName | 
| PrimaryLinkHealthStatus | PrimaryLinkHealthStatus | Histogram | ClusterName, NodeName | 
| PubSubBasedCmds | PubSubBasedCmds | Sum | ClusterName, NodeName | 
| Reclaimed | Reclaimed | Sum | ClusterName, NodeName | 
| ReplicationBytes | ReplicationBytes | Sum | ClusterName, NodeName | 
| ReplicationDelayedWriteCommands | ReplicationDelayedWriteCommands | Sum | ClusterName, NodeName | 
| ReplicationLag | ReplicationLag | Histogram | ClusterName, NodeName | 
| SearchBasedCmds | SearchBasedCmds | Sum | ClusterName, NodeName | 
| SearchBasedGetCmds | SearchBasedGetCmds | Sum | ClusterName, NodeName | 
| SearchBasedSetCmds | SearchBasedSetCmds | Sum | ClusterName, NodeName | 
| SearchNumberOfIndexedKeys | SearchNumberOfIndexedKeys | Histogram | ClusterName, NodeName | 
| SearchNumberOfIndexes | SearchNumberOfIndexes | Histogram | ClusterName, NodeName | 
| SearchTotalIndexSize | SearchTotalIndexSize | Histogram | ClusterName, NodeName | 
| SetBasedCmds | SetBasedCmds | Sum | ClusterName, NodeName | 
| SetTypeCmds | SetTypeCmds | Sum | ClusterName, NodeName | 
| SortedSetBasedCmds | SortedSetBasedCmds | Sum | ClusterName, NodeName | 
| StreamBasedCmds | StreamBasedCmds | Sum | ClusterName, NodeName | 
| StringBasedCmds | StringBasedCmds | Sum | ClusterName, NodeName | 
| SuccessfulReadRequestLatency | SuccessfulReadRequestLatency | Histogram | ClusterName, NodeName | 
| SuccessfulWriteRequestLatency | SuccessfulWriteRequestLatency | Histogram | ClusterName, NodeName | 
| SwapUsage | SwapUsage | Histogram | ClusterName, NodeName | 

## AWS/NATGateway
<a name="otel-enrichment-ns-aws-natgateway"></a>

The `AWS/NATGateway` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::NatGateway](#otel-enrichment-aws-natgateway-aws-ec2-natgateway)

### AWS::EC2::NatGateway
<a name="otel-enrichment-aws-natgateway-aws-ec2-natgateway"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveConnectionCount | ActiveConnectionCount | Histogram | NatGatewayId | 
| BytesInFromDestination | BytesInFromDestination | Sum | NatGatewayId | 
| BytesInFromSource | BytesInFromSource | Sum | NatGatewayId | 
| BytesOutToDestination | BytesOutToDestination | Sum | NatGatewayId | 
| BytesOutToSource | BytesOutToSource | Sum | NatGatewayId | 
| ConnectionAttemptCount | ConnectionAttemptCount | Sum | NatGatewayId | 
| ConnectionEstablishedCount | ConnectionEstablishedCount | Sum | NatGatewayId | 
| ErrorPortAllocation | ErrorPortAllocation | Sum | NatGatewayId | 
| IdleTimeoutCount | IdleTimeoutCount | Sum | NatGatewayId | 
| PacketsDropCount | PacketsDropCount | Sum | NatGatewayId | 
| PacketsInFromDestination | PacketsInFromDestination | Sum | NatGatewayId | 
| PacketsInFromSource | PacketsInFromSource | Sum | NatGatewayId | 
| PacketsOutToDestination | PacketsOutToDestination | Sum | NatGatewayId | 
| PacketsOutToSource | PacketsOutToSource | Sum | NatGatewayId | 
| PeakBytesPerSecond | PeakBytesPerSecond | Histogram | NatGatewayId | 
| PeakPacketsPerSecond | PeakPacketsPerSecond | Histogram | NatGatewayId | 

## AWS/Neptune
<a name="otel-enrichment-ns-aws-neptune"></a>

The `AWS/Neptune` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/rds`. All enriched instruments use Delta temporality.
+ [`cluster`](#otel-enrichment-aws-neptune-cluster)
+ [`db`](#otel-enrichment-aws-neptune-db)

### `cluster`
<a name="otel-enrichment-aws-neptune-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BackupRetentionPeriodStorageUsed | BackupRetentionPeriodStorageUsed | Histogram | DBClusterIdentifier | 
| BufferCacheHitRatio | BufferCacheHitRatio | Histogram | DBClusterIdentifier | 
| BufferCacheHitRatio | BufferCacheHitRatioByRole | Histogram | DBClusterIdentifier, Role | 
| CPUCreditBalance | CPUCreditBalance | Histogram | DBClusterIdentifier | 
| CPUCreditBalance | CPUCreditBalanceByRole | Histogram | DBClusterIdentifier, Role | 
| CPUCreditUsage | CPUCreditUsage | Histogram | DBClusterIdentifier | 
| CPUCreditUsage | CPUCreditUsageByRole | Histogram | DBClusterIdentifier, Role | 
| CPUSurplusCreditBalance | CPUSurplusCreditBalance | Histogram | DBClusterIdentifier | 
| CPUSurplusCreditBalance | CPUSurplusCreditBalanceByRole | Histogram | DBClusterIdentifier, Role | 
| CPUSurplusCreditsCharged | CPUSurplusCreditsCharged | Sum | DBClusterIdentifier | 
| CPUSurplusCreditsCharged | CPUSurplusCreditsChargedByRole | Sum | DBClusterIdentifier, Role | 
| CPUUtilization | CPUUtilization | Histogram | DBClusterIdentifier | 
| CPUUtilization | CPUUtilizationByRole | Histogram | DBClusterIdentifier, Role | 
| ClusterReplicaLag | ClusterReplicaLag | Histogram | DBClusterIdentifier | 
| ClusterReplicaLag | ClusterReplicaLagByRole | Histogram | DBClusterIdentifier, Role | 
| ClusterReplicaLagMaximum | ClusterReplicaLagMaximum | Histogram | DBClusterIdentifier | 
| ClusterReplicaLagMinimum | ClusterReplicaLagMinimum | Histogram | DBClusterIdentifier | 
| EngineUptime | EngineUptime | Histogram | DBClusterIdentifier | 
| EngineUptime | EngineUptimeByRole | Histogram | DBClusterIdentifier, Role | 
| FreeableMemory | FreeableMemory | Histogram | DBClusterIdentifier | 
| FreeableMemory | FreeableMemoryByRole | Histogram | DBClusterIdentifier, Role | 
| GlobalDbDataTransferBytes | GlobalDbDataTransferBytes | Histogram | DBClusterIdentifier, SourceRegion | 
| GlobalDbProgressLag | GlobalDbProgressLag | Histogram | DBClusterIdentifier, SourceRegion | 
| GlobalDbReplicatedWriteIO | GlobalDbReplicatedWriteIO | Histogram | DBClusterIdentifier, SourceRegion | 
| GremlinClientErrorsPerSec | GremlinClientErrorsPerSec | Histogram | DBClusterIdentifier | 
| GremlinClientErrorsPerSec | GremlinClientErrorsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| GremlinRequestsPerSec | GremlinRequestsPerSec | Histogram | DBClusterIdentifier | 
| GremlinRequestsPerSec | GremlinRequestsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| GremlinServerErrorsPerSec | GremlinServerErrorsPerSec | Histogram | DBClusterIdentifier | 
| GremlinServerErrorsPerSec | GremlinServerErrorsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| GremlinWebSocketOpenConnections | GremlinWebSocketOpenConnections | Histogram | DBClusterIdentifier | 
| GremlinWebSocketOpenConnections | GremlinWebSocketOpenConnectionsByRole | Histogram | DBClusterIdentifier, Role | 
| LoaderClientErrorsPerSec | LoaderClientErrorsPerSec | Histogram | DBClusterIdentifier | 
| LoaderClientErrorsPerSec | LoaderClientErrorsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| LoaderRequestsPerSec | LoaderRequestsPerSec | Histogram | DBClusterIdentifier | 
| LoaderRequestsPerSec | LoaderRequestsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| LoaderServerErrorsPerSec | LoaderServerErrorsPerSec | Histogram | DBClusterIdentifier | 
| LoaderServerErrorsPerSec | LoaderServerErrorsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| MainRequestQueuePendingRequests | MainRequestQueuePendingRequests | Histogram | DBClusterIdentifier | 
| MainRequestQueuePendingRequests | MainRequestQueuePendingRequestsByRole | Histogram | DBClusterIdentifier, Role | 
| NCUUtilization | NCUUtilization | Histogram | DBClusterIdentifier | 
| NCUUtilization | NCUUtilizationByRole | Histogram | DBClusterIdentifier, Role | 
| NetworkReceiveThroughput | NetworkReceiveThroughput | Histogram | DBClusterIdentifier | 
| NetworkReceiveThroughput | NetworkReceiveThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| NetworkThroughput | NetworkThroughput | Histogram | DBClusterIdentifier | 
| NetworkThroughput | NetworkThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| NetworkTransmitThroughput | NetworkTransmitThroughput | Histogram | DBClusterIdentifier | 
| NetworkTransmitThroughput | NetworkTransmitThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| NumIndexDeletesPerSec | NumIndexDeletesPerSec | Histogram | DBClusterIdentifier | 
| NumIndexDeletesPerSec | NumIndexDeletesPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| NumIndexInsertsPerSec | NumIndexInsertsPerSec | Histogram | DBClusterIdentifier | 
| NumIndexInsertsPerSec | NumIndexInsertsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| NumIndexReadsPerSec | NumIndexReadsPerSec | Histogram | DBClusterIdentifier | 
| NumIndexReadsPerSec | NumIndexReadsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| NumQueuedRequestsPerSec | NumQueuedRequestsPerSec | Histogram | DBClusterIdentifier | 
| NumQueuedRequestsPerSec | NumQueuedRequestsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| NumResultCacheHit | NumResultCacheHit | Histogram | DBClusterIdentifier | 
| NumResultCacheHit | NumResultCacheHitByRole | Histogram | DBClusterIdentifier, Role | 
| NumResultCacheMiss | NumResultCacheMiss | Histogram | DBClusterIdentifier | 
| NumResultCacheMiss | NumResultCacheMissByRole | Histogram | DBClusterIdentifier, Role | 
| NumTxCommitted | NumTxCommitted | Histogram | DBClusterIdentifier | 
| NumTxCommitted | NumTxCommittedByRole | Histogram | DBClusterIdentifier, Role | 
| NumTxOpened | NumTxOpened | Histogram | DBClusterIdentifier | 
| NumTxOpened | NumTxOpenedByRole | Histogram | DBClusterIdentifier, Role | 
| NumTxRolledBack | NumTxRolledBack | Histogram | DBClusterIdentifier | 
| NumTxRolledBack | NumTxRolledBackByRole | Histogram | DBClusterIdentifier, Role | 
| NumUndoPagesPurged | NumUndoPagesPurged | Sum | DBClusterIdentifier | 
| NumUndoPagesPurged | NumUndoPagesPurgedByRole | Sum | DBClusterIdentifier, Role | 
| OpenCypherBoltOpenConnections | OpenCypherBoltOpenConnections | Histogram | DBClusterIdentifier | 
| OpenCypherBoltOpenConnections | OpenCypherBoltOpenConnectionsByRole | Histogram | DBClusterIdentifier, Role | 
| OpenCypherRequestsPerSec | OpenCypherRequestsPerSec | Histogram | DBClusterIdentifier | 
| OpenCypherRequestsPerSec | OpenCypherRequestsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| ResultCacheItemCount | ResultCacheItemCount | Histogram | DBClusterIdentifier | 
| ResultCacheItemCount | ResultCacheItemCountByRole | Histogram | DBClusterIdentifier, Role | 
| ResultCacheNewestItemTimestamp | ResultCacheNewestItemTimestamp | Histogram | DBClusterIdentifier | 
| ResultCacheNewestItemTimestamp | ResultCacheNewestItemTimestampByRole | Histogram | DBClusterIdentifier, Role | 
| ResultCacheOldestItemTimestamp | ResultCacheOldestItemTimestamp | Histogram | DBClusterIdentifier | 
| ResultCacheOldestItemTimestamp | ResultCacheOldestItemTimestampByRole | Histogram | DBClusterIdentifier, Role | 
| ResultCacheSizeInBytes | ResultCacheSizeInBytes | Histogram | DBClusterIdentifier | 
| ResultCacheSizeInBytes | ResultCacheSizeInBytesByRole | Histogram | DBClusterIdentifier, Role | 
| ServerlessDatabaseCapacity | ServerlessDatabaseCapacity | Histogram | DBClusterIdentifier | 
| ServerlessDatabaseCapacity | ServerlessDatabaseCapacityByRole | Histogram | DBClusterIdentifier, Role | 
| SnapshotStorageUsed | SnapshotStorageUsed | Histogram | DBClusterIdentifier | 
| SparqlClientErrorsPerSec | SparqlClientErrorsPerSec | Histogram | DBClusterIdentifier | 
| SparqlClientErrorsPerSec | SparqlClientErrorsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| SparqlRequestsPerSec | SparqlRequestsPerSec | Histogram | DBClusterIdentifier | 
| SparqlRequestsPerSec | SparqlRequestsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| SparqlServerErrorsPerSec | SparqlServerErrorsPerSec | Histogram | DBClusterIdentifier | 
| SparqlServerErrorsPerSec | SparqlServerErrorsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| StatsNumStatementsScanned | StatsNumStatementsScanned | Histogram | DBClusterIdentifier | 
| StatsNumStatementsScanned | StatsNumStatementsScannedByRole | Histogram | DBClusterIdentifier, Role | 
| StorageNetworkReceiveThroughput | StorageNetworkReceiveThroughput | Histogram | DBClusterIdentifier | 
| StorageNetworkReceiveThroughput | StorageNetworkReceiveThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| StorageNetworkThroughput | StorageNetworkThroughput | Histogram | DBClusterIdentifier | 
| StorageNetworkThroughput | StorageNetworkThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| StorageNetworkTransmitThroughput | StorageNetworkTransmitThroughput | Histogram | DBClusterIdentifier | 
| StorageNetworkTransmitThroughput | StorageNetworkTransmitThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| SwapUsage | SwapUsage | Histogram | DBClusterIdentifier | 
| SwapUsage | SwapUsageByRole | Histogram | DBClusterIdentifier, Role | 
| TempStorageIOPS | TempStorageIOPS | Histogram | DBClusterIdentifier | 
| TempStorageIOPS | TempStorageIOPSByRole | Histogram | DBClusterIdentifier, Role | 
| TempStorageThroughput | TempStorageThroughput | Histogram | DBClusterIdentifier | 
| TempStorageThroughput | TempStorageThroughputByRole | Histogram | DBClusterIdentifier, Role | 
| TotalBackupStorageBilled | TotalBackupStorageBilled | Histogram | DBClusterIdentifier | 
| TotalClientErrorsPerSec | TotalClientErrorsPerSec | Histogram | DBClusterIdentifier | 
| TotalClientErrorsPerSec | TotalClientErrorsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| TotalRequestsPerSec | TotalRequestsPerSec | Histogram | DBClusterIdentifier | 
| TotalRequestsPerSec | TotalRequestsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| TotalServerErrorsPerSec | TotalServerErrorsPerSec | Histogram | DBClusterIdentifier | 
| TotalServerErrorsPerSec | TotalServerErrorsPerSecByRole | Histogram | DBClusterIdentifier, Role | 
| UndoLogListSize | UndoLogListSize | Histogram | DBClusterIdentifier | 
| UndoLogListSize | UndoLogListSizeByRole | Histogram | DBClusterIdentifier, Role | 
| VolumeBytesLeftTotal | VolumeBytesLeftTotal | Histogram | DBClusterIdentifier | 
| VolumeBytesUsed | VolumeBytesUsed | Histogram | DBClusterIdentifier | 
| VolumeReadIOPs | VolumeReadIOPs | Histogram | DBClusterIdentifier | 
| VolumeWriteIOPs | VolumeWriteIOPs | Histogram | DBClusterIdentifier | 

### `db`
<a name="otel-enrichment-aws-neptune-db"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BufferCacheHitRatio | BufferCacheHitRatioByInstance | Histogram | DBInstanceIdentifier | 
| CPUCreditBalance | CPUCreditBalanceByInstance | Histogram | DBInstanceIdentifier | 
| CPUCreditUsage | CPUCreditUsageByInstance | Histogram | DBInstanceIdentifier | 
| CPUSurplusCreditBalance | CPUSurplusCreditBalanceByInstance | Histogram | DBInstanceIdentifier | 
| CPUSurplusCreditsCharged | CPUSurplusCreditsChargedByInstance | Sum | DBInstanceIdentifier | 
| CPUUtilization | CPUUtilizationByInstance | Histogram | DBInstanceIdentifier | 
| ClusterReplicaLag | ClusterReplicaLagByInstance | Histogram | DBInstanceIdentifier | 
| EngineUptime | EngineUptimeByInstance | Histogram | DBInstanceIdentifier | 
| FreeableMemory | FreeableMemoryByInstance | Histogram | DBInstanceIdentifier | 
| GremlinClientErrorsPerSec | GremlinClientErrorsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| GremlinRequestsPerSec | GremlinRequestsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| GremlinServerErrorsPerSec | GremlinServerErrorsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| GremlinWebSocketOpenConnections | GremlinWebSocketOpenConnectionsByInstance | Histogram | DBInstanceIdentifier | 
| LoaderClientErrorsPerSec | LoaderClientErrorsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| LoaderRequestsPerSec | LoaderRequestsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| LoaderServerErrorsPerSec | LoaderServerErrorsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| MainRequestQueuePendingRequests | MainRequestQueuePendingRequestsByInstance | Histogram | DBInstanceIdentifier | 
| NCUUtilization | NCUUtilizationByInstance | Histogram | DBInstanceIdentifier | 
| NetworkReceiveThroughput | NetworkReceiveThroughputByInstance | Histogram | DBInstanceIdentifier | 
| NetworkThroughput | NetworkThroughputByInstance | Histogram | DBInstanceIdentifier | 
| NetworkTransmitThroughput | NetworkTransmitThroughputByInstance | Histogram | DBInstanceIdentifier | 
| NumIndexDeletesPerSec | NumIndexDeletesPerSecByInstance | Histogram | DBInstanceIdentifier | 
| NumIndexInsertsPerSec | NumIndexInsertsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| NumIndexReadsPerSec | NumIndexReadsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| NumQueuedRequestsPerSec | NumQueuedRequestsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| NumResultCacheHit | NumResultCacheHitByInstance | Histogram | DBInstanceIdentifier | 
| NumResultCacheMiss | NumResultCacheMissByInstance | Histogram | DBInstanceIdentifier | 
| NumTxCommitted | NumTxCommittedByInstance | Histogram | DBInstanceIdentifier | 
| NumTxOpened | NumTxOpenedByInstance | Histogram | DBInstanceIdentifier | 
| NumTxRolledBack | NumTxRolledBackByInstance | Histogram | DBInstanceIdentifier | 
| NumUndoPagesPurged | NumUndoPagesPurgedByInstance | Sum | DBInstanceIdentifier | 
| OpenCypherBoltOpenConnections | OpenCypherBoltOpenConnectionsByInstance | Histogram | DBInstanceIdentifier | 
| OpenCypherRequestsPerSec | OpenCypherRequestsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| ResultCacheItemCount | ResultCacheItemCountByInstance | Histogram | DBInstanceIdentifier | 
| ResultCacheNewestItemTimestamp | ResultCacheNewestItemTimestampByInstance | Histogram | DBInstanceIdentifier | 
| ResultCacheOldestItemTimestamp | ResultCacheOldestItemTimestampByInstance | Histogram | DBInstanceIdentifier | 
| ResultCacheSizeInBytes | ResultCacheSizeInBytesByInstance | Histogram | DBInstanceIdentifier | 
| ServerlessDatabaseCapacity | ServerlessDatabaseCapacityByInstance | Histogram | DBInstanceIdentifier | 
| SparqlClientErrorsPerSec | SparqlClientErrorsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| SparqlRequestsPerSec | SparqlRequestsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| SparqlServerErrorsPerSec | SparqlServerErrorsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| StatsNumStatementsScanned | StatsNumStatementsScannedByInstance | Histogram | DBInstanceIdentifier | 
| StorageNetworkReceiveThroughput | StorageNetworkReceiveThroughputByInstance | Histogram | DBInstanceIdentifier | 
| StorageNetworkThroughput | StorageNetworkThroughputByInstance | Histogram | DBInstanceIdentifier | 
| StorageNetworkTransmitThroughput | StorageNetworkTransmitThroughputByInstance | Histogram | DBInstanceIdentifier | 
| SwapUsage | SwapUsageByInstance | Histogram | DBInstanceIdentifier | 
| TempStorageIOPS | TempStorageIOPSByInstance | Histogram | DBInstanceIdentifier | 
| TempStorageThroughput | TempStorageThroughputByInstance | Histogram | DBInstanceIdentifier | 
| TotalClientErrorsPerSec | TotalClientErrorsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| TotalRequestsPerSec | TotalRequestsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| TotalServerErrorsPerSec | TotalServerErrorsPerSecByInstance | Histogram | DBInstanceIdentifier | 
| UndoLogListSize | UndoLogListSizeByInstance | Histogram | DBInstanceIdentifier | 

## AWS/NetworkELB
<a name="otel-enrichment-ns-aws-networkelb"></a>

The `AWS/NetworkELB` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/elasticloadbalancing`. All enriched instruments use Delta temporality.
+ [AWS::ElasticLoadBalancingV2::LoadBalancer](#otel-enrichment-aws-networkelb-aws-elasticloadbalancingv2-loadbalancer)

### AWS::ElasticLoadBalancingV2::LoadBalancer
<a name="otel-enrichment-aws-networkelb-aws-elasticloadbalancingv2-loadbalancer"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveFlowCount | ActiveFlowCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| ActiveFlowCount\_TCP | ActiveFlowCount\_TCP | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| ActiveFlowCount\_TLS | ActiveFlowCount\_TLS | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| ActiveFlowCount\_UDP | ActiveFlowCount\_UDP | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| ActiveZonalShiftHostCount | ActiveZonalShiftHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| ClientTLSNegotiationErrorCount | ClientTLSNegotiationErrorCount | Sum | LoadBalancer | 
| ConsumedLCUs | ConsumedLCUs | Histogram | LoadBalancer | 
| ConsumedLCUs\_TCP | ConsumedLCUs\_TCP | Histogram | LoadBalancer | 
| ConsumedLCUs\_TLS | ConsumedLCUs\_TLS | Histogram | LoadBalancer | 
| ConsumedLCUs\_UDP | ConsumedLCUs\_UDP | Histogram | LoadBalancer | 
| HealthyHostCount | HealthyHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| NewFlowCount | NewFlowCount | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| NewFlowCount\_QUIC | NewFlowCount\_QUIC | Sum | AvailabilityZone, LoadBalancer | 
| NewFlowCount\_TCP | NewFlowCount\_TCP | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| NewFlowCount\_TLS | NewFlowCount\_TLS | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| NewFlowCount\_UDP | NewFlowCount\_UDP | Sum | AvailabilityZone, LoadBalancer, TargetGroup | 
| PeakBytesPerSecond | PeakBytesPerSecond | Histogram | AvailabilityZone, LoadBalancer | 
| PeakPacketsPerSecond | PeakPacketsPerSecond | Histogram | AvailabilityZone, LoadBalancer | 
| PortAllocationErrorCount | PortAllocationErrorCount | Sum | AvailabilityZone, LoadBalancer | 
| ProcessedBytes | ProcessedBytes | Sum | AvailabilityZone, LoadBalancer | 
| ProcessedBytes\_QUIC | ProcessedBytes\_QUIC | Sum | AvailabilityZone, LoadBalancer | 
| ProcessedBytes\_TCP | ProcessedBytes\_TCP | Sum | AvailabilityZone, LoadBalancer | 
| ProcessedBytes\_TLS | ProcessedBytes\_TLS | Sum | AvailabilityZone, LoadBalancer | 
| ProcessedBytes\_UDP | ProcessedBytes\_UDP | Sum | AvailabilityZone, LoadBalancer | 
| ProcessedPackets | ProcessedPackets | Sum | AvailabilityZone, LoadBalancer | 
| QUIC\_Unknown\_Server\_ID\_Packet\_Drop\_Count | QUIC\_Unknown\_Server\_ID\_Packet\_Drop\_Count | Sum | AvailabilityZone, LoadBalancer | 
| RejectedFlowCount | RejectedFlowCount | Sum | AvailabilityZone, LoadBalancer | 
| ReservedLCUs | ReservedLCUs | Histogram | LoadBalancer | 
| SecurityGroupBlockedFlowCount\_Inbound\_ICMP | SecurityGroupBlockedFlowCount\_Inbound\_ICMP | Sum | AvailabilityZone, LoadBalancer | 
| SecurityGroupBlockedFlowCount\_Inbound\_TCP | SecurityGroupBlockedFlowCount\_Inbound\_TCP | Sum | AvailabilityZone, LoadBalancer | 
| SecurityGroupBlockedFlowCount\_Inbound\_UDP | SecurityGroupBlockedFlowCount\_Inbound\_UDP | Sum | AvailabilityZone, LoadBalancer | 
| SecurityGroupBlockedFlowCount\_Outbound\_TCP | SecurityGroupBlockedFlowCount\_Outbound\_TCP | Sum | AvailabilityZone, LoadBalancer | 
| SecurityGroupBlockedFlowCount\_Outbound\_UDP | SecurityGroupBlockedFlowCount\_Outbound\_UDP | Sum | AvailabilityZone, LoadBalancer | 
| TCP\_Client\_Reset\_Count | TCP\_Client\_Reset\_Count | Sum | AvailabilityZone, LoadBalancer | 
| TCP\_ELB\_Reset\_Count | TCP\_ELB\_Reset\_Count | Sum | AvailabilityZone, LoadBalancer | 
| TCP\_Target\_Reset\_Count | TCP\_Target\_Reset\_Count | Sum | AvailabilityZone, LoadBalancer | 
| TargetTLSNegotiationErrorCount | TargetTLSNegotiationErrorCount | Sum | LoadBalancer | 
| UnHealthyHostCount | UnHealthyHostCount | Histogram | AvailabilityZone, LoadBalancer, TargetGroup | 
| UnhealthyRoutingFlowCount | UnhealthyRoutingFlowCount | Sum | AvailabilityZone, LoadBalancer | 
| ZonalHealthStatus | ZonalHealthStatus | Histogram | AvailabilityZone, LoadBalancer | 

## AWS/NetworkFirewall
<a name="otel-enrichment-ns-aws-networkfirewall"></a>

The `AWS/NetworkFirewall` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/network-firewall`. All enriched instruments use Delta temporality.
+ [AWS::NetworkFirewall::Firewall](#otel-enrichment-aws-networkfirewall-aws-networkfirewall-firewall)

### AWS::NetworkFirewall::Firewall
<a name="otel-enrichment-aws-networkfirewall-aws-networkfirewall-firewall"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| DroppedPackets | DroppedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| InvalidDroppedPackets | InvalidDroppedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| OtherDroppedPackets | OtherDroppedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| Packets | Packets | Sum | AvailabilityZone, CustomAction, Engine, FirewallName | 
| PassedPackets | PassedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| ReceivedPackets | ReceivedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| RejectedPackets | RejectedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| StreamExceptionPolicyPackets | StreamExceptionPolicyPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSDroppedPackets | TLSDroppedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSErrors | TLSErrors | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSPassedPackets | TLSPassedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSReceivedPackets | TLSReceivedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSRejectedPackets | TLSRejectedPackets | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSRevocationStatusOKConnections | TLSRevocationStatusOKConnections | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSRevocationStatusRevokedConnections | TLSRevocationStatusRevokedConnections | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSRevocationStatusUnknownConnections | TLSRevocationStatusUnknownConnections | Sum | AvailabilityZone, Engine, FirewallName | 
| TLSTimedOutConnections | TLSTimedOutConnections | Sum | AvailabilityZone, Engine, FirewallName | 

## AWS/NetworkFlowMonitor
<a name="otel-enrichment-ns-aws-networkflowmonitor"></a>

The `AWS/NetworkFlowMonitor` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/networkflowmonitor`. All enriched instruments use Delta temporality.
+ [AWS::NetworkFlowMonitor::Monitor](#otel-enrichment-aws-networkflowmonitor-aws-networkflowmonitor-monitor)

### AWS::NetworkFlowMonitor::Monitor
<a name="otel-enrichment-aws-networkflowmonitor-aws-networkflowmonitor-monitor"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| DataTransferred | DataTransferred | Sum | MonitorId | 
| HealthIndicator | HealthIndicator | Histogram | MonitorId | 
| Retransmissions | Retransmissions | Sum | MonitorId | 
| RoundTripTime | RoundTripTime | Histogram | MonitorId | 
| Timeouts | Timeouts | Sum | MonitorId | 

## AWS/Observability Admin
<a name="otel-enrichment-ns-aws-observability-admin"></a>

The `AWS/Observability Admin` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/observabilityadmin`. All enriched instruments use Delta temporality.
+ [`telemetry-pipeline`](#otel-enrichment-aws-observability-admin-telemetry-pipeline)

### `telemetry-pipeline`
<a name="otel-enrichment-aws-observability-admin-telemetry-pipeline"></a>
+ `cloud.resource_id` enrichment: Not supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| PipelineBytesIn | PipelineBytesInBySignal | Sum | PipelineName, Signal | 
| PipelineBytesInByDataSource | PipelineBytesInByDataSource | Sum | DataSource, DataType, PipelineName | 
| PipelineBytesOut | PipelineBytesOutBySignal | Sum | PipelineName, Signal | 
| PipelineBytesOutByDataSource | PipelineBytesOutByDataSource | Sum | DataSource, DataType, PipelineName | 
| PipelineDataPointsIn | PipelineDataPointsIn | Sum | Dataset, PipelineName | 
| PipelineDataPointsIn | PipelineDataPointsInBySignal | Sum | PipelineName, Signal | 
| PipelineDataPointsOut | PipelineDataPointsOut | Sum | Dataset, PipelineName | 
| PipelineDataPointsOut | PipelineDataPointsOutBySignal | Sum | PipelineName, Signal | 
| PipelineDataPointsUnprocessed | PipelineDataPointsUnprocessed | Sum | Dataset, PipelineName | 
| PipelineDataPointsUnprocessed | PipelineDataPointsUnprocessedBySignal | Sum | PipelineName, Signal | 
| PipelineErrors | PipelineErrors | Sum | Dataset, PipelineName | 
| PipelineErrors | PipelineErrorsBySignal | Sum | PipelineName, Signal | 
| PipelineErrorsByErrorType | PipelineErrorsByErrorType | Sum | DataSource, DataType, ErrorComponent, ErrorSource, ErrorType, PipelineName | 
| PipelineRecordsIn | PipelineRecordsInBySignal | Sum | PipelineName, Signal | 
| PipelineRecordsInByDataSource | PipelineRecordsInByDataSource | Sum | DataSource, DataType, PipelineName | 
| PipelineRecordsOut | PipelineRecordsOutBySignal | Sum | PipelineName, Signal | 
| PipelineRecordsOutByDataSource | PipelineRecordsOutByDataSource | Sum | DataSource, DataType, PipelineName | 
| PipelineRecordsUnprocessed | PipelineRecordsUnprocessedBySignal | Sum | PipelineName, Signal | 
| PipelineRecordsUnprocessedByDataSource | PipelineRecordsUnprocessedByDataSource | Sum | DataSource, DataType, PipelineName | 
| PipelineWarnings | PipelineWarnings | Sum | Dataset, PipelineName | 
| PipelineWarnings | PipelineWarningsBySignal | Sum | PipelineName, Signal | 
| PipelineWarningsByWarningType | PipelineWarningsByWarningType | Sum | DataSource, DataType, PipelineName, WarningComponent, WarningSource, WarningType | 

## AWS/Pinpoint
<a name="otel-enrichment-ns-aws-pinpoint"></a>

The `AWS/Pinpoint` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/mobiletargeting`. All enriched instruments use Delta temporality.
+ [AWS::Pinpoint::App](#otel-enrichment-aws-pinpoint-aws-pinpoint-app)

### AWS::Pinpoint::App
<a name="otel-enrichment-aws-pinpoint-aws-pinpoint-app"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CampaignSendMessageLatency | CampaignSendMessageLatency | Histogram | ApplicationId, Channel | 
| CampaignSendMessagePermanentFailure | CampaignSendMessagePermanentFailure | Sum | ApplicationId, Channel | 
| CampaignSendMessageSuccess | CampaignSendMessageSuccess | Sum | ApplicationId, Channel | 
| CampaignSendMessageTemporaryFailure | CampaignSendMessageTemporaryFailure | Sum | ApplicationId, Channel | 
| CampaignSendMessageThrottled | CampaignSendMessageThrottled | Sum | ApplicationId, Channel | 
| DLRFailure | DLRFailure | Sum | ApplicationId, IsoCountryCode | 
| DLRSuccess | DLRSuccess | Sum | ApplicationId, IsoCountryCode | 
| DestinationChannelCount | DestinationChannelCount | Histogram | ApplicationId, Channel | 
| DirectSendMessageLatency | DirectSendMessageLatency | Histogram | ApplicationId, Channel | 
| DirectSendMessagePermanentFailure | DirectSendMessagePermanentFailure | Sum | ApplicationId, Channel | 
| DirectSendMessageSuccess | DirectSendMessageSuccess | Sum | ApplicationId, Channel | 
| DirectSendMessageTemporaryFailure | DirectSendMessageTemporaryFailure | Sum | ApplicationId, Channel | 
| DirectSendMessageThrottled | DirectSendMessageThrottled | Sum | ApplicationId, Channel | 
| EndpointRegistrationFailure | EndpointRegistrationFailure | Sum | ApplicationId | 
| ExportEventErrors | ExportEventErrors | Sum | ApplicationId, ErrorCode | 
| ExportedEvents | ExportedEvents | Sum | ApplicationId | 
| ImportJobDuration | ImportJobDuration | Histogram | ApplicationId | 
| ImportJobFailure | ImportJobFailure | Sum | ApplicationId | 
| ImportedEndpointFailure | ImportedEndpointFailure | Sum | ApplicationId | 
| JourneySendMessageLatency | JourneySendMessageLatency | Histogram | ApplicationId, Channel | 
| JourneySendMessagePermanentFailure | JourneySendMessagePermanentFailure | Sum | ApplicationId, Channel | 
| JourneySendMessageSuccess | JourneySendMessageSuccess | Sum | ApplicationId, Channel | 
| OTPSendMessageLatency | OTPSendMessageLatency | Histogram | ApplicationId, Channel | 
| OTPSendMessageSuccess | OTPSendMessageSuccess | Sum | ApplicationId, Channel | 
| OTPVerificationAttempt | OTPVerificationAttempt | Sum | ApplicationId, Channel | 
| OTPVerificationFailure | OTPVerificationFailure | Sum | ApplicationId, Channel | 
| OTPVerificationFailureFinalAttempt | OTPVerificationFailureFinalAttempt | Sum | ApplicationId | 
| OTPVerificationSuccess | OTPVerificationSuccess | Sum | ApplicationId, Channel | 
| TotalEvents | TotalEvents | Sum | ApplicationId | 

## AWS/PrivateLinkEndpoints
<a name="otel-enrichment-ns-aws-privatelinkendpoints"></a>

The `AWS/PrivateLinkEndpoints` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::VPCEndpoint](#otel-enrichment-aws-privatelinkendpoints-aws-ec2-vpcendpoint)

### AWS::EC2::VPCEndpoint
<a name="otel-enrichment-aws-privatelinkendpoints-aws-ec2-vpcendpoint"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveConnections | ActiveConnections | Histogram | Endpoint Type, Service Name, Subnet Id, VPC Endpoint Id, VPC Id | 
| BytesProcessed | BytesProcessed | Sum | Endpoint Type, Service Name, Subnet Id, VPC Endpoint Id, VPC Id | 
| NewConnections | NewConnections | Sum | Endpoint Type, Service Name, Subnet Id, VPC Endpoint Id, VPC Id | 
| PacketsDropped | PacketsDropped | Sum | Endpoint Type, Service Name, Subnet Id, VPC Endpoint Id, VPC Id | 
| RstPacketsReceived | RstPacketsReceived | Sum | Endpoint Type, Service Name, Subnet Id, VPC Endpoint Id, VPC Id | 

## AWS/PrivateLinkServices
<a name="otel-enrichment-ns-aws-privatelinkservices"></a>

The `AWS/PrivateLinkServices` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::VPCEndpointService](#otel-enrichment-aws-privatelinkservices-aws-ec2-vpcendpointservice)

### AWS::EC2::VPCEndpointService
<a name="otel-enrichment-aws-privatelinkservices-aws-ec2-vpcendpointservice"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveConnections | ActiveConnections | Histogram | Az, Load Balancer Arn, Service Id | 
| BytesProcessed | BytesProcessed | Sum | Az, Load Balancer Arn, Service Id | 
| EndpointsCount | EndpointsCount | Histogram | Service Id | 
| NewConnections | NewConnections | Sum | Az, Load Balancer Arn, Service Id | 
| RstPacketsGenerated | RstPacketsGenerated | Sum | Az, Load Balancer Arn, Service Id | 
| RstPacketsSent | RstPacketsSent | Sum | Az, Load Balancer Arn, Service Id | 

## AWS/Prometheus
<a name="otel-enrichment-ns-aws-prometheus"></a>

The `AWS/Prometheus` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/aps`. All enriched instruments use Delta temporality.
+ [AWS::APS::AnomalyDetector](#otel-enrichment-aws-prometheus-aws-aps-anomalydetector)
+ [AWS::APS::RuleGroupsNamespace](#otel-enrichment-aws-prometheus-aws-aps-rulegroupsnamespace)
+ [AWS::APS::Workspace](#otel-enrichment-aws-prometheus-aws-aps-workspace)

### AWS::APS::AnomalyDetector
<a name="otel-enrichment-aws-prometheus-aws-aps-anomalydetector"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AnomalyDetectorEvaluationFailures | AnomalyDetectorEvaluationFailures | Sum | AnomalyDetectorId, Workspace | 
| AnomalyDetectorEvaluations | AnomalyDetectorEvaluations | Sum | AnomalyDetectorId, Workspace | 
| AnomalyDetectorLastEvaluationDuration | AnomalyDetectorLastEvaluationDuration | Histogram | AnomalyDetectorId, Workspace | 

### AWS::APS::RuleGroupsNamespace
<a name="otel-enrichment-aws-prometheus-aws-aps-rulegroupsnamespace"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| RuleEvaluationFailures | RuleEvaluationFailures | Sum | RuleGroup, Workspace | 
| RuleEvaluations | RuleEvaluations | Sum | RuleGroup, Workspace | 
| RuleGroupIterationsMissed | RuleGroupIterationsMissed | Sum | RuleGroup, Workspace | 
| RuleGroupLastEvaluationDuration | RuleGroupLastEvaluationDuration | Histogram | RuleGroup, Workspace | 

### AWS::APS::Workspace
<a name="otel-enrichment-aws-prometheus-aws-aps-workspace"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveSeriesLimitPerLabelSet | ActiveSeriesLimitPerLabelSet | Histogram | LabelSet, Workspace | 
| ActiveSeriesPerLabelSet | ActiveSeriesPerLabelSet | Histogram | LabelSet, Workspace | 
| AlertManagerAlertsReceived | AlertManagerAlertsReceived | Sum | Workspace | 
| AlertManagerNotificationsFailed | AlertManagerNotificationsFailed | Sum | Workspace | 
| AlertManagerNotificationsFailedByIntegration | AlertManagerNotificationsFailedByIntegration | Sum | Workspace | 
| AlertManagerNotificationsThrottled | AlertManagerNotificationsThrottled | Sum | Workspace | 
| AlertManagerNotificationsThrottledByIntegration | AlertManagerNotificationsThrottledByIntegration | Sum | Workspace | 
| DiscardedSamples | DiscardedSamples | Sum | Reason, Workspace | 
| DiscardedSamplesPerLabelSet | DiscardedSamplesPerLabelSet | Sum | LabelSet, Reason, Workspace | 
| DiscardedSeries | DiscardedSeries | Sum | Reason, Workspace | 
| DiscardedSeriesPerLabelSet | DiscardedSeriesPerLabelSet | Sum | LabelSet, Reason, Workspace | 
| IngestionRatePerLabelSet | IngestionRatePerLabelSet | Histogram | LabelSet, Workspace | 
| QuerySamplesProcessed | QuerySamplesProcessed | Sum | Workspace | 
| SecretFetchFailure | SecretFetchFailure | Sum | Workspace | 

## AWS/RDS
<a name="otel-enrichment-ns-aws-rds"></a>

The `AWS/RDS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/rds`. All enriched instruments use Delta temporality.
+ [AWS::RDS::DBCluster](#otel-enrichment-aws-rds-aws-rds-dbcluster)
+ [AWS::RDS::DBInstance](#otel-enrichment-aws-rds-aws-rds-dbinstance)

### AWS::RDS::DBCluster
<a name="otel-enrichment-aws-rds-aws-rds-dbcluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AbortedClients | AbortedClients | Sum | DBClusterIdentifier, Role | 
| ActiveTransactions | ActiveTransactions | Histogram | DBClusterIdentifier, Role | 
| AuroraBinlogReplicaLag | AuroraBinlogReplicaLag | Histogram | DBClusterIdentifier, Role | 
| AuroraDMLRejectedMasterFull | AuroraDMLRejectedMasterFull | Sum | DBClusterIdentifier, Role | 
| AuroraGlobalDBDataTransferBytes | AuroraGlobalDBDataTransferBytes | Histogram | DBClusterIdentifier | 
| AuroraGlobalDBProgressLag | AuroraGlobalDBProgressLag | Histogram | DBClusterIdentifier | 
| AuroraGlobalDBRPOLag | AuroraGlobalDBRPOLag | Histogram | DBClusterIdentifier | 
| AuroraGlobalDBReplicatedWriteIO | AuroraGlobalDBReplicatedWriteIO | Histogram | DBClusterIdentifier | 
| AuroraGlobalDBReplicationLag | AuroraGlobalDBReplicationLag | Histogram | DBClusterIdentifier | 
| AuroraReplicaLagMaximum | AuroraReplicaLagMaximum | Histogram | DBClusterIdentifier, Role | 
| AuroraReplicaLagMinimum | AuroraReplicaLagMinimum | Histogram | DBClusterIdentifier, Role | 
| AuroraVolumeBytesLeftTotal | AuroraVolumeBytesLeftTotal | Histogram | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_attempted | Aurora\_pq\_request\_attempted | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_executed | Aurora\_pq\_request\_executed | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_failed | Aurora\_pq\_request\_failed | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_in\_progress | Aurora\_pq\_request\_in\_progress | Histogram | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen | Aurora\_pq\_request\_not\_chosen | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_below\_min\_rows | Aurora\_pq\_request\_not\_chosen\_below\_min\_rows | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_column\_bit | Aurora\_pq\_request\_not\_chosen\_column\_bit | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_column\_geometry | Aurora\_pq\_request\_not\_chosen\_column\_geometry | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_column\_lob | Aurora\_pq\_request\_not\_chosen\_column\_lob | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_column\_virtual | Aurora\_pq\_request\_not\_chosen\_column\_virtual | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_custom\_charset | Aurora\_pq\_request\_not\_chosen\_custom\_charset | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_fast\_ddl | Aurora\_pq\_request\_not\_chosen\_fast\_ddl | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_few\_pages\_outside\_buffer\_pool | Aurora\_pq\_request\_not\_chosen\_few\_pages\_outside\_buffer\_pool | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_full\_text\_index | Aurora\_pq\_request\_not\_chosen\_full\_text\_index | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_high\_buffer\_pool\_pct | Aurora\_pq\_request\_not\_chosen\_high\_buffer\_pool\_pct | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_index\_hint | Aurora\_pq\_request\_not\_chosen\_index\_hint | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_innodb\_table\_format | Aurora\_pq\_request\_not\_chosen\_innodb\_table\_format | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_long\_trx | Aurora\_pq\_request\_not\_chosen\_long\_trx | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_no\_where\_clause | Aurora\_pq\_request\_not\_chosen\_no\_where\_clause | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_range\_scan | Aurora\_pq\_request\_not\_chosen\_range\_scan | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_row\_length\_too\_long | Aurora\_pq\_request\_not\_chosen\_row\_length\_too\_long | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_small\_table | Aurora\_pq\_request\_not\_chosen\_small\_table | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_temporary\_table | Aurora\_pq\_request\_not\_chosen\_temporary\_table | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_tx\_isolation | Aurora\_pq\_request\_not\_chosen\_tx\_isolation | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_unsupported\_access | Aurora\_pq\_request\_not\_chosen\_unsupported\_access | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_not\_chosen\_update\_delete\_stmts | Aurora\_pq\_request\_not\_chosen\_update\_delete\_stmts | Sum | DBClusterIdentifier, Role | 
| Aurora\_pq\_request\_throttled | Aurora\_pq\_request\_throttled | Sum | DBClusterIdentifier, Role | 
| BlockedTransactions | BlockedTransactions | Histogram | DBClusterIdentifier, Role | 
| BufferCacheHitRatio | BufferCacheHitRatio | Histogram | DBClusterIdentifier, Role | 
| CPUUtilization | CPUUtilization | Histogram | DBClusterIdentifier, Role | 
| CommitLatency | CommitLatency | Histogram | DBClusterIdentifier, Role | 
| CommitThroughput | CommitThroughput | Histogram | DBClusterIdentifier, Role | 
| ConnectionAttempts | ConnectionAttempts | Sum | DBClusterIdentifier, Role | 
| DDLLatency | DDLLatency | Histogram | DBClusterIdentifier, Role | 
| DDLThroughput | DDLThroughput | Histogram | DBClusterIdentifier, Role | 
| DMLLatency | DMLLatency | Histogram | DBClusterIdentifier, Role | 
| DMLThroughput | DMLThroughput | Histogram | DBClusterIdentifier, Role | 
| DatabaseConnections | DatabaseConnections | Histogram | DBClusterIdentifier, Role | 
| Deadlocks | Deadlocks | Histogram | DBClusterIdentifier, Role | 
| DeleteLatency | DeleteLatency | Histogram | DBClusterIdentifier, Role | 
| DeleteThroughput | DeleteThroughput | Histogram | DBClusterIdentifier, Role | 
| DiskQueueDepth | DiskQueueDepth | Histogram | DBClusterIdentifier, Role | 
| EBSByteBalance% | EBSByteBalance% | Histogram | DBClusterIdentifier, Role | 
| EBSIOBalance% | EBSIOBalance% | Histogram | DBClusterIdentifier, Role | 
| EngineUptime | EngineUptime | Histogram | DBClusterIdentifier, Role | 
| ForwardingMasterDMLLatency | ForwardingMasterDMLLatency | Histogram | DBClusterIdentifier, Role | 
| ForwardingMasterDMLThroughput | ForwardingMasterDMLThroughput | Histogram | DBClusterIdentifier, Role | 
| ForwardingMasterOpenSessions | ForwardingMasterOpenSessions | Histogram | DBClusterIdentifier, Role | 
| ForwardingReplicaDMLLatency | ForwardingReplicaDMLLatency | Histogram | DBClusterIdentifier, Role | 
| ForwardingReplicaDMLThroughput | ForwardingReplicaDMLThroughput | Histogram | DBClusterIdentifier, Role | 
| ForwardingReplicaOpenSessions | ForwardingReplicaOpenSessions | Histogram | DBClusterIdentifier, Role | 
| ForwardingReplicaReadWaitLatency | ForwardingReplicaReadWaitLatency | Histogram | DBClusterIdentifier, Role | 
| ForwardingReplicaReadWaitThroughput | ForwardingReplicaReadWaitThroughput | Histogram | DBClusterIdentifier, Role | 
| ForwardingReplicaSelectLatency | ForwardingReplicaSelectLatency | Histogram | DBClusterIdentifier, Role | 
| ForwardingReplicaSelectThroughput | ForwardingReplicaSelectThroughput | Histogram | DBClusterIdentifier, Role | 
| FreeLocalStorage | FreeLocalStorage | Histogram | DBClusterIdentifier, Role | 
| FreeableMemory | FreeableMemory | Histogram | DBClusterIdentifier, Role | 
| InsertLatency | InsertLatency | Histogram | DBClusterIdentifier, Role | 
| InsertThroughput | InsertThroughput | Histogram | DBClusterIdentifier, Role | 
| LoginFailures | LoginFailures | Histogram | DBClusterIdentifier, Role | 
| NetworkReceiveThroughput | NetworkReceiveThroughput | Histogram | DBClusterIdentifier, Role | 
| NetworkThroughput | NetworkThroughput | Histogram | DBClusterIdentifier, Role | 
| NetworkTransmitThroughput | NetworkTransmitThroughput | Histogram | DBClusterIdentifier, Role | 
| NumBinaryLogFiles | NumBinaryLogFiles | Histogram | DBClusterIdentifier, Role | 
| PurgeBoundary | PurgeBoundary | Histogram | DBClusterIdentifier, Role | 
| PurgeFinishedPoint | PurgeFinishedPoint | Histogram | DBClusterIdentifier, Role | 
| Queries | Queries | Histogram | DBClusterIdentifier, Role | 
| ReadIOPS | ReadIOPS | Histogram | DBClusterIdentifier, Role | 
| ReadLatency | ReadLatency | Histogram | DBClusterIdentifier, Role | 
| ReadThroughput | ReadThroughput | Histogram | DBClusterIdentifier, Role | 
| ResultSetCacheHitRatio | ResultSetCacheHitRatio | Histogram | DBClusterIdentifier, Role | 
| RollbackSegmentHistoryListLength | RollbackSegmentHistoryListLength | Histogram | DBClusterIdentifier, Role | 
| RowLockTime | RowLockTime | Sum | DBClusterIdentifier, Role | 
| SelectLatency | SelectLatency | Histogram | DBClusterIdentifier, Role | 
| SelectThroughput | SelectThroughput | Histogram | DBClusterIdentifier, Role | 
| StorageNetworkReceiveThroughput | StorageNetworkReceiveThroughput | Histogram | DBClusterIdentifier, Role | 
| StorageNetworkThroughput | StorageNetworkThroughput | Histogram | DBClusterIdentifier, Role | 
| StorageNetworkTransmitThroughput | StorageNetworkTransmitThroughput | Histogram | DBClusterIdentifier, Role | 
| SumBinaryLogSize | SumBinaryLogSize | Histogram | DBClusterIdentifier, Role | 
| SwapUsage | SwapUsage | Histogram | DBClusterIdentifier, Role | 
| TruncateFinishedPoint | TruncateFinishedPoint | Histogram | DBClusterIdentifier, Role | 
| UpdateLatency | UpdateLatency | Histogram | DBClusterIdentifier, Role | 
| UpdateThroughput | UpdateThroughput | Histogram | DBClusterIdentifier, Role | 
| VolumeBytesUsed | VolumeBytesUsed | Histogram | DbClusterIdentifier, EngineName | 
| VolumeReadIOPs | VolumeReadIOPs | Histogram | DbClusterIdentifier, EngineName | 
| VolumeWriteIOPs | VolumeWriteIOPs | Histogram | DbClusterIdentifier, EngineName | 
| WriteIOPS | WriteIOPS | Histogram | DBClusterIdentifier, Role | 
| WriteLatency | WriteLatency | Histogram | DBClusterIdentifier, Role | 
| WriteThroughput | WriteThroughput | Histogram | DBClusterIdentifier, Role | 

### AWS::RDS::DBInstance
<a name="otel-enrichment-aws-rds-aws-rds-dbinstance"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ACUUtilization | ACUUtilization | Histogram | DBInstanceIdentifier | 
| AuroraEstimatedSharedMemoryBytes | AuroraEstimatedSharedMemoryBytes | Histogram | DBInstanceIdentifier | 
| AuroraReplicaLag | AuroraReplicaLag | Histogram | DBInstanceIdentifier | 
| BurstBalance | BurstBalance | Histogram | DBInstanceIdentifier | 
| CPUUtilization | CPUUtilization | Histogram | DBInstanceIdentifier | 
| DBLoad | DBLoad | Histogram | DBInstanceIdentifier | 
| DBLoadCPU | DBLoadCPU | Histogram | DBInstanceIdentifier | 
| DBLoadNonCPU | DBLoadNonCPU | Histogram | DBInstanceIdentifier | 
| DBLoadRelativeToNumVCPUs | DBLoadRelativeToNumVCPUs | Histogram | DBInstanceIdentifier | 
| DatabaseConnections | DatabaseConnections | Histogram | DBInstanceIdentifier | 
| FreeStorageSpace | FreeStorageSpace | Histogram | DBInstanceIdentifier | 
| FreeableMemory | FreeableMemory | Histogram | DBInstanceIdentifier | 
| MaximumUsedTransactionIDs | MaximumUsedTransactionIDs | Histogram | DBInstanceIdentifier | 
| OldestReplicationSlotLag | OldestReplicationSlotLag | Histogram | DBInstanceIdentifier | 
| ReadIOPS | ReadIOPS | Histogram | DBInstanceIdentifier | 
| ReadLatency | ReadLatency | Histogram | DBInstanceIdentifier | 
| ReadThroughput | ReadThroughput | Histogram | DBInstanceIdentifier | 
| ReplicaLag | ReplicaLag | Histogram | DBInstanceIdentifier | 
| TransactionLogsDiskUsage | TransactionLogsDiskUsage | Histogram | DBInstanceIdentifier | 
| TransactionLogsGeneration | TransactionLogsGeneration | Histogram | DBInstanceIdentifier | 
| WriteIOPS | WriteIOPS | Histogram | DBInstanceIdentifier | 
| WriteLatency | WriteLatency | Histogram | DBInstanceIdentifier | 
| WriteThroughput | WriteThroughput | Histogram | DBInstanceIdentifier | 

## AWS/RUM
<a name="otel-enrichment-ns-aws-rum"></a>

The `AWS/RUM` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/rum`. All enriched instruments use Delta temporality.
+ [AWS::RUM::AppMonitor](#otel-enrichment-aws-rum-aws-rum-appmonitor)

### AWS::RUM::AppMonitor
<a name="otel-enrichment-aws-rum-aws-rum-appmonitor"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| Http4xxCount | Http4xxCount | Sum | application\_name | 
| Http5xxCount | Http5xxCount | Sum | application\_name | 
| HttpStatusCodeCount | HttpStatusCodeCount | Sum | application\_name, event\_details.response.status, event\_type | 
| JsErrorCount | JsErrorCount | Sum | application\_name | 
| NavigationFrustratedTransaction | NavigationFrustratedTransaction | Sum | application\_name | 
| NavigationSatisfiedTransaction | NavigationSatisfiedTransaction | Sum | application\_name | 
| NavigationToleratedTransaction | NavigationToleratedTransaction | Sum | application\_name | 
| PageViewCount | PageViewCount | Sum | application\_name | 
| PerformanceNavigationDuration | PerformanceNavigationDuration | Histogram | application\_name | 
| PerformanceResourceDuration | PerformanceResourceDuration | Histogram | application\_name, event\_details.file.type, event\_type | 
| RumEventPayloadSize | RumEventPayloadSize | Histogram | application\_name | 
| SessionCount | SessionCount | Sum | application\_name | 
| WebVitalsCumulativeLayoutShift | WebVitalsCumulativeLayoutShift | Histogram | application\_name | 
| WebVitalsFirstInputDelay | WebVitalsFirstInputDelay | Histogram | application\_name | 
| WebVitalsLargestContentfulPaint | WebVitalsLargestContentfulPaint | Histogram | application\_name | 

## AWS/Redshift
<a name="otel-enrichment-ns-aws-redshift"></a>

The `AWS/Redshift` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/redshift`. All enriched instruments use Delta temporality.
+ [AWS::Redshift::Cluster](#otel-enrichment-aws-redshift-aws-redshift-cluster)

### AWS::Redshift::Cluster
<a name="otel-enrichment-aws-redshift-aws-redshift-cluster"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CPUUtilization | CPUUtilization | Histogram | ClusterIdentifier, NodeID | 
| CommitQueueLength | CommitQueueLength | Histogram | ClusterIdentifier | 
| ConcurrencyScalingActiveClusters | ConcurrencyScalingActiveClusters | Histogram | ClusterIdentifier | 
| ConcurrencyScalingSeconds | ConcurrencyScalingSeconds | Sum | ClusterIdentifier | 
| DatabaseConnections | DatabaseConnections | Histogram | ClusterIdentifier, NodeID | 
| HealthStatus | HealthStatus | Histogram | ClusterIdentifier, NodeID | 
| MaintenanceMode | MaintenanceMode | Histogram | ClusterIdentifier, NodeID | 
| MaxConfiguredConcurrencyScalingClusters | MaxConfiguredConcurrencyScalingClusters | Histogram | ClusterIdentifier | 
| NetworkReceiveThroughput | NetworkReceiveThroughput | Histogram | ClusterIdentifier, NodeID | 
| NetworkTransmitThroughput | NetworkTransmitThroughput | Histogram | ClusterIdentifier, NodeID | 
| NumExceededSchemaQuotas | NumExceededSchemaQuotas | Histogram | ClusterIdentifier | 
| PercentageDiskSpaceUsed | PercentageDiskSpaceUsed | Histogram | ClusterIdentifier, NodeID | 
| QueriesCompletedPerSecond | QueriesCompletedPerSecond | Histogram | ClusterIdentifier, NodeID, latency | 
| QueryDuration | QueryDuration | Histogram | ClusterIdentifier, NodeID, latency | 
| QueryRuntimeBreakdown | QueryRuntimeBreakdown | Histogram | ClusterIdentifier, NodeID, stage | 
| ReadIOPS | ReadIOPS | Histogram | ClusterIdentifier, NodeID | 
| ReadLatency | ReadLatency | Histogram | ClusterIdentifier, NodeID | 
| ReadThroughput | ReadThroughput | Histogram | ClusterIdentifier, NodeID | 
| RedshiftManagedStorageTotalCapacity | RedshiftManagedStorageTotalCapacity | Histogram | ClusterIdentifier | 
| TotalTableCount | TotalTableCount | Histogram | ClusterIdentifier | 
| WLMQueriesCompletedPerSecond | WLMQueriesCompletedPerSecond | Histogram | ClusterIdentifier, wlmid | 
| WLMQueryDuration | WLMQueryDuration | Histogram | ClusterIdentifier, NodeID, wlmid | 
| WLMQueueLength | WLMQueueLength | Histogram | ClusterIdentifier, QueueName | 
| WLMQueueWaitTime | WLMQueueWaitTime | Histogram | ClusterIdentifier, wlmid | 
| WLMRunningQueries | WLMRunningQueries | Histogram | ClusterIdentifier, QueueName | 
| WriteIOPS | WriteIOPS | Histogram | ClusterIdentifier, NodeID | 
| WriteLatency | WriteLatency | Histogram | ClusterIdentifier, NodeID | 
| WriteThroughput | WriteThroughput | Histogram | ClusterIdentifier, NodeID | 

## AWS/Redshift-Serverless
<a name="otel-enrichment-ns-aws-redshift-serverless"></a>

The `AWS/Redshift-Serverless` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/redshift-serverless`. All enriched instruments use Delta temporality.
+ [AWS::RedshiftServerless::Namespace](#otel-enrichment-aws-redshift-serverless-aws-redshiftserverless-namespace)
+ [AWS::RedshiftServerless::Workgroup](#otel-enrichment-aws-redshift-serverless-aws-redshiftserverless-workgroup)

### AWS::RedshiftServerless::Namespace
<a name="otel-enrichment-aws-redshift-serverless-aws-redshiftserverless-namespace"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| DataStorage | DataStorage | Histogram | Namespace | 
| TotalTableCount | TotalTableCount | Histogram | DatabaseName, Namespace | 

### AWS::RedshiftServerless::Workgroup
<a name="otel-enrichment-aws-redshift-serverless-aws-redshiftserverless-workgroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ComputeCapacity | ComputeCapacity | Histogram | Workgroup | 
| ComputeSeconds | ComputeSeconds | Sum | Workgroup | 
| DatabaseConnections | DatabaseConnections | Histogram | DatabaseName, Workgroup | 
| QueriesCompletedPerSecond | QueriesCompletedPerSecond | Histogram | DatabaseName, LatencyRange, Workgroup | 
| QueriesFailed | QueriesFailed | Sum | DatabaseName, QueryType, Workgroup | 
| QueriesQueued | QueriesQueued | Histogram | DatabaseName, QueryType, Workgroup | 
| QueriesRunning | QueriesRunning | Histogram | DatabaseName, QueryType, Workgroup | 
| QueriesSucceeded | QueriesSucceeded | Sum | DatabaseName, QueryType, Workgroup | 
| QueryDuration | QueryDuration | Histogram | DatabaseName, LatencyRange, Workgroup | 
| QueryRuntimeBreakdown | QueryRuntimeBreakdown | Sum | DatabaseName, Workgroup, stage | 
| UsageLimitAvailable | UsageLimitAvailable | Histogram | UsageLimitId, UsageType, Workgroup | 
| UsageLimitConsumed | UsageLimitConsumed | Histogram | UsageLimitId, UsageType, Workgroup | 

## AWS/Route53
<a name="otel-enrichment-ns-aws-route53"></a>

The `AWS/Route53` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/route53`. All enriched instruments use Delta temporality.
+ [AWS::Route53::HealthCheck](#otel-enrichment-aws-route53-aws-route53-healthcheck)

### AWS::Route53::HealthCheck
<a name="otel-enrichment-aws-route53-aws-route53-healthcheck"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ChildHealthCheckHealthyCount | ChildHealthCheckHealthyCount | Histogram | HealthCheckId | 
| ConnectionTime | ConnectionTime | Histogram | HealthCheckId, Region | 
| HealthCheckPercentageHealthy | HealthCheckPercentageHealthy | Histogram | HealthCheckId | 
| HealthCheckStatus | HealthCheckStatus | Histogram | HealthCheckId | 
| SSLHandshakeTime | SSLHandshakeTime | Histogram | HealthCheckId, Region | 
| TimeToFirstByte | TimeToFirstByte | Histogram | HealthCheckId, Region | 

## AWS/Route53Resolver
<a name="otel-enrichment-ns-aws-route53resolver"></a>

The `AWS/Route53Resolver` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/route53resolver`. All enriched instruments use Delta temporality.
+ [AWS::Route53Resolver::FirewallRuleGroup](#otel-enrichment-aws-route53resolver-aws-route53resolver-firewallrulegroup)
+ [AWS::Route53Resolver::ResolverEndpoint](#otel-enrichment-aws-route53resolver-aws-route53resolver-resolverendpoint)

### AWS::Route53Resolver::FirewallRuleGroup
<a name="otel-enrichment-aws-route53resolver-aws-route53resolver-firewallrulegroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| FirewallRuleGroupQueryVolume | FirewallRuleGroupQueryVolume | Sum | FirewallRuleGroupId | 
| FirewallRuleGroupVpcQueryVolume | FirewallRuleGroupVpcQueryVolume | Sum | FirewallRuleGroupId, VpcId | 

### AWS::Route53Resolver::ResolverEndpoint
<a name="otel-enrichment-aws-route53resolver-aws-route53resolver-resolverendpoint"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AverageResponseTime | AverageResponseTime | Histogram | EndpointId, RniId | 
| CapacityUsage\_BETA | CapacityUsage\_BETA | Histogram | EndpointId, RniId | 
| ConntrackUtilization | ConntrackUtilization | Histogram | EndpointId, RniId | 
| EndpointHealthyENICount | EndpointHealthyENICount | Histogram | EndpointId | 
| EndpointUnhealthyENICount | EndpointUnhealthyENICount | Histogram | EndpointId | 
| FormErrCount | FormErrCount | Sum | EndpointId, RniId | 
| FormErrorQueries | FormErrorQueries | Sum | EndpointId, RniId | 
| InboundQueryVolume | InboundQueryVolume | Sum | EndpointId | 
| NXDomainCount | NXDomainCount | Sum | EndpointId, RniId | 
| NoErrorCount | NoErrorCount | Sum | EndpointId, RniId | 
| NxDomainQueries | NxDomainQueries | Sum | EndpointId, RniId | 
| OutboundQueryAggregateVolume | OutboundQueryAggregateVolume | Sum | EndpointId | 
| OutboundQueryVolume | OutboundQueryVolume | Sum | EndpointId | 
| P90ResponseTime | P90ResponseTime | Histogram | + `EndpointID`, `TargetNameServerIP`<br />+ `EndpointId`, `RniId` | 
| RefusedCount | RefusedCount | Sum | EndpointId, RniId | 
| RefusedQueries | RefusedQueries | Sum | EndpointId, RniId | 
| ReplyCount | ReplyCount | Sum | EndpointId, RniId | 
| RequestQueries | RequestQueries | Sum | EndpointID, TargetNameServerIP | 
| ResolverEndpointCapacityStatus | ResolverEndpointCapacityStatus | Histogram | EndpointId | 
| ServFailQueries | ServFailQueries | Sum | EndpointId, RniId | 
| ServfailCount | ServfailCount | Sum | EndpointId, RniId | 
| TimeoutCount | TimeoutCount | Sum | EndpointId, RniId | 
| TimeoutQueries | TimeoutQueries | Sum | + `EndpointID`, `TargetNameServerIP`<br />+ `EndpointId`, `RniId` | 
| tcpRequestCount | tcpRequestCount | Sum | EndpointId, RniId | 
| udpRequestCount | udpRequestCount | Sum | EndpointId, RniId | 

## AWS/S3
<a name="otel-enrichment-ns-aws-s3"></a>

The `AWS/S3` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/s3`. All enriched instruments use Delta temporality.
+ [AWS::S3::Bucket](#otel-enrichment-aws-s3-aws-s3-bucket)

### AWS::S3::Bucket
<a name="otel-enrichment-aws-s3-aws-s3-bucket"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 4xxErrors | 4xxErrors | Sum | BucketName, FilterId | 
| 5xxErrors | 5xxErrors | Sum | BucketName, FilterId | 
| AllRequests | AllRequests | Sum | BucketName, FilterId | 
| BucketSizeBytes | BucketSizeBytes | Histogram | BucketName, StorageType | 
| BytesDownloaded | BytesDownloaded | Sum | BucketName, FilterId | 
| BytesPendingReplication | BytesPendingReplication | Histogram | DestinationBucket, RuleId, SourceBucket | 
| BytesUploaded | BytesUploaded | Sum | BucketName, FilterId | 
| DeleteRequests | DeleteRequests | Sum | BucketName, FilterId | 
| FirstByteLatency | FirstByteLatency | Histogram | BucketName, FilterId | 
| GetRequests | GetRequests | Sum | BucketName, FilterId | 
| HeadRequests | HeadRequests | Sum | BucketName, FilterId | 
| ListRequests | ListRequests | Sum | BucketName, FilterId | 
| NumberOfObjects | NumberOfObjects | Histogram | BucketName, StorageType | 
| OperationsFailedReplication | OperationsFailedReplication | Sum | DestinationBucket, RuleId, SourceBucket | 
| OperationsPendingReplication | OperationsPendingReplication | Histogram | DestinationBucket, RuleId, SourceBucket | 
| PostRequests | PostRequests | Sum | BucketName, FilterId | 
| PutRequests | PutRequests | Sum | BucketName, FilterId | 
| ReplicationLatency | ReplicationLatency | Histogram | DestinationBucket, RuleId, SourceBucket | 
| SelectBytesReturned | SelectBytesReturned | Sum | BucketName, FilterId | 
| SelectBytesScanned | SelectBytesScanned | Sum | BucketName, FilterId | 
| SelectRequests | SelectRequests | Sum | BucketName, FilterId | 
| TotalRequestLatency | TotalRequestLatency | Histogram | BucketName, FilterId | 

## AWS/S3/Tables
<a name="otel-enrichment-ns-aws-s3-tables"></a>

The `AWS/S3/Tables` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/s3tables`. All enriched instruments use Delta temporality.
+ [AWS::S3Tables::TableBucket](#otel-enrichment-aws-s3-tables-aws-s3tables-tablebucket)

### AWS::S3Tables::TableBucket
<a name="otel-enrichment-aws-s3-tables-aws-s3tables-tablebucket"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 4xxErrors | 4xxErrors | Sum | FilterId, Namespace, TableBucketName, TableName | 
| 5xxErrors | 5xxErrors | Sum | FilterId, Namespace, TableBucketName, TableName | 
| AllRequests | AllRequests | Sum | FilterId, Namespace, TableBucketName, TableName | 
| BytesDownloaded | BytesDownloaded | Sum | FilterId, Namespace, TableBucketName, TableName | 
| BytesUploaded | BytesUploaded | Sum | FilterId, Namespace, TableBucketName, TableName | 
| CompactionBytesProcessed\_binpack | CompactionBytesProcessed\_binpack | Sum | MaintenanceActivityType, Namespace, TableBucketName, TableName | 
| CompactionBytesProcessed\_sort | CompactionBytesProcessed\_sort | Sum | MaintenanceActivityType, Namespace, TableBucketName, TableName | 
| CompactionBytesProcessed\_z-order | CompactionBytesProcessed\_z-order | Sum | MaintenanceActivityType, Namespace, TableBucketName, TableName | 
| CompactionObjectsCount\_binpack | CompactionObjectsCount\_binpack | Sum | MaintenanceActivityType, Namespace, TableBucketName, TableName | 
| CompactionObjectsCount\_sort | CompactionObjectsCount\_sort | Sum | MaintenanceActivityType, Namespace, TableBucketName, TableName | 
| CompactionObjectsCount\_z-order | CompactionObjectsCount\_z-order | Sum | MaintenanceActivityType, Namespace, TableBucketName, TableName | 
| DeleteRequests | DeleteRequests | Sum | FilterId, Namespace, TableBucketName, TableName | 
| FirstByteLatency | FirstByteLatency | Histogram | FilterId, Namespace, TableBucketName, TableName | 
| GetRequests | GetRequests | Sum | FilterId, Namespace, TableBucketName, TableName | 
| GetTableMetadataLocation | GetTableMetadataLocation | Sum | FilterId, Namespace, TableBucketName, TableName | 
| HeadRequests | HeadRequests | Sum | FilterId, Namespace, TableBucketName, TableName | 
| PostRequests | PostRequests | Sum | FilterId, Namespace, TableBucketName, TableName | 
| PutRequests | PutRequests | Sum | FilterId, Namespace, TableBucketName, TableName | 
| TableBucketNumberOfObjects | TableBucketNumberOfObjects | Histogram | Namespace, StorageType, TableBucketName, TableName | 
| TableBucketSizeBytes | TableBucketSizeBytes | Histogram | Namespace, StorageType, TableBucketName, TableName | 
| TableNumberOfObjects | TableNumberOfObjects | Histogram | Namespace, StorageType, TableBucketName, TableName | 
| TableSizeBytes | TableSizeBytes | Histogram | Namespace, StorageType, TableBucketName, TableName | 
| TotalRequestLatency | TotalRequestLatency | Histogram | FilterId, Namespace, TableBucketName, TableName | 
| UpdateTableMetadataLocation | UpdateTableMetadataLocation | Sum | FilterId, Namespace, TableBucketName, TableName | 

## AWS/SNS
<a name="otel-enrichment-ns-aws-sns"></a>

The `AWS/SNS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/sns`. All enriched instruments use Delta temporality.
+ [AWS::SNS::Topic](#otel-enrichment-aws-sns-aws-sns-topic)

### AWS::SNS::Topic
<a name="otel-enrichment-aws-sns-aws-sns-topic"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| NumberOfMessagesPublished | NumberOfMessagesPublished | Sum | TopicName | 
| NumberOfNotificationsDelivered | NumberOfNotificationsDelivered | Sum | TopicName | 
| NumberOfNotificationsFailed | NumberOfNotificationsFailed | Sum | TopicName | 
| PublishSize | PublishSize | Histogram | TopicName | 

## AWS/SQS
<a name="otel-enrichment-ns-aws-sqs"></a>

The `AWS/SQS` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/sqs`. All enriched instruments use Delta temporality.
+ [AWS::SQS::Queue](#otel-enrichment-aws-sqs-aws-sqs-queue)

### AWS::SQS::Queue
<a name="otel-enrichment-aws-sqs-aws-sqs-queue"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ApproximateAgeOfOldestMessage | ApproximateAgeOfOldestMessage | Histogram | QueueName | 
| ApproximateAgeOfOldestMessageInQuietGroups | ApproximateAgeOfOldestMessageInQuietGroups | Histogram | QueueName | 
| ApproximateNumberOfGroupsWithInflightMessages | ApproximateNumberOfGroupsWithInflightMessages | Histogram | QueueName | 
| ApproximateNumberOfMessagesDelayed | ApproximateNumberOfMessagesDelayed | Histogram | QueueName | 
| ApproximateNumberOfMessagesDelayedInQuietGroups | ApproximateNumberOfMessagesDelayedInQuietGroups | Histogram | QueueName | 
| ApproximateNumberOfMessagesNotVisible | ApproximateNumberOfMessagesNotVisible | Histogram | QueueName | 
| ApproximateNumberOfMessagesNotVisibleInQuietGroups | ApproximateNumberOfMessagesNotVisibleInQuietGroups | Histogram | QueueName | 
| ApproximateNumberOfMessagesVisible | ApproximateNumberOfMessagesVisible | Histogram | QueueName | 
| ApproximateNumberOfMessagesVisibleInQuietGroups | ApproximateNumberOfMessagesVisibleInQuietGroups | Histogram | QueueName | 
| ApproximateNumberOfNoisyGroups | ApproximateNumberOfNoisyGroups | Histogram | QueueName | 
| NumberOfDeduplicatedSentMessages | NumberOfDeduplicatedSentMessages | Sum | QueueName | 
| NumberOfEmptyReceives | NumberOfEmptyReceives | Sum | QueueName | 
| NumberOfMessagesDeleted | NumberOfMessagesDeleted | Sum | QueueName | 
| NumberOfMessagesReceived | NumberOfMessagesReceived | Sum | QueueName | 
| NumberOfMessagesSent | NumberOfMessagesSent | Sum | QueueName | 
| SentMessageSize | SentMessageSize | Histogram | QueueName | 

## AWS/SWF
<a name="otel-enrichment-ns-aws-swf"></a>

The `AWS/SWF` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/swf`. All enriched instruments use Delta temporality.
+ [`domain`](#otel-enrichment-aws-swf-domain)

### `domain`
<a name="otel-enrichment-aws-swf-domain"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActivityTaskScheduleToCloseTime | ActivityTaskScheduleToCloseTime | Histogram | ActivityTypeName, ActivityTypeVersion, Domain | 
| ActivityTaskScheduleToStartTime | ActivityTaskScheduleToStartTime | Histogram | ActivityTypeName, ActivityTypeVersion, Domain | 
| ActivityTaskStartToCloseTime | ActivityTaskStartToCloseTime | Histogram | ActivityTypeName, ActivityTypeVersion, Domain | 
| ActivityTasksCanceled | ActivityTasksCanceled | Sum | ActivityTypeName, ActivityTypeVersion, Domain | 
| ActivityTasksCompleted | ActivityTasksCompleted | Sum | ActivityTypeName, ActivityTypeVersion, Domain | 
| ActivityTasksFailed | ActivityTasksFailed | Sum | ActivityTypeName, ActivityTypeVersion, Domain | 
| DecisionTaskScheduleToStartTime | DecisionTaskScheduleToStartTime | Histogram | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| DecisionTaskStartToCloseTime | DecisionTaskStartToCloseTime | Histogram | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| DecisionTasksCompleted | DecisionTasksCompleted | Sum | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| PendingTasks | PendingTasks | Sum | Domain, TaskListName | 
| ScheduledActivityTasksTimedOutOnClose | ScheduledActivityTasksTimedOutOnClose | Sum | ActivityTypeName, ActivityTypeVersion, Domain | 
| ScheduledActivityTasksTimedOutOnStart | ScheduledActivityTasksTimedOutOnStart | Sum | ActivityTypeName, ActivityTypeVersion, Domain | 
| StartedActivityTasksTimedOutOnClose | StartedActivityTasksTimedOutOnClose | Sum | ActivityTypeName, ActivityTypeVersion, Domain | 
| StartedActivityTasksTimedOutOnHeartbeat | StartedActivityTasksTimedOutOnHeartbeat | Sum | ActivityTypeName, ActivityTypeVersion, Domain | 
| StartedDecisionTasksTimedOutOnClose | StartedDecisionTasksTimedOutOnClose | Sum | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| WorkflowStartToCloseTime | WorkflowStartToCloseTime | Histogram | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| WorkflowsCanceled | WorkflowsCanceled | Sum | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| WorkflowsCompleted | WorkflowsCompleted | Sum | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| WorkflowsContinuedAsNew | WorkflowsContinuedAsNew | Sum | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| WorkflowsFailed | WorkflowsFailed | Sum | Domain, WorkflowTypeName, WorkflowTypeVersion | 
| WorkflowsTerminated | WorkflowsTerminated | Sum | Cause, Domain, WorkflowTypeName, WorkflowTypeVersion | 
| WorkflowsTimedOut | WorkflowsTimedOut | Sum | Domain, WorkflowTypeName, WorkflowTypeVersion | 

## AWS/SageMaker
<a name="otel-enrichment-ns-aws-sagemaker"></a>

The `AWS/SageMaker` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/sagemaker`. All enriched instruments use Delta temporality.
+ [AWS::SageMaker::Endpoint](#otel-enrichment-aws-sagemaker-aws-sagemaker-endpoint)
+ [AWS::SageMaker::InferenceComponent](#otel-enrichment-aws-sagemaker-aws-sagemaker-inferencecomponent)

### AWS::SageMaker::Endpoint
<a name="otel-enrichment-aws-sagemaker-aws-sagemaker-endpoint"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ConcurrentRequestsPerModel | ConcurrentRequestsPerModel | Histogram | EndpointName, VariantName | 
| ConcurrentRequestsPerModel | ConcurrentRequestsPerModelByAzByInstanceType | Histogram | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| FirstChunkLatency | FirstChunkLatency | Histogram | EndpointName, VariantName | 
| FirstChunkLatency | FirstChunkLatencyByAzByInstanceType | Histogram | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| FirstChunkModelLatency | FirstChunkModelLatency | Histogram | EndpointName, VariantName | 
| FirstChunkModelLatency | FirstChunkModelLatencyByAzByInstanceType | Histogram | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| FirstChunkOverheadLatency | FirstChunkOverheadLatency | Histogram | EndpointName, VariantName | 
| FirstChunkOverheadLatency | FirstChunkOverheadLatencyByAzByInstanceType | Histogram | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| Invocation4XXErrors | Invocation4XXErrors | Sum | EndpointName, VariantName | 
| Invocation4XXErrors | Invocation4XXErrorsByAzByInstanceType | Sum | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| Invocation4XXErrors | Invocation4XXErrorsByInstanceId | Sum | EndpointName, InstanceId, VariantName | 
| Invocation4XXErrors | Invocation4XXErrorsForIcByInstanceIdByContainerId | Sum | ContainerId, EndpointName, InferenceComponentName, InstanceId, VariantName | 
| Invocation5XXErrors | Invocation5XXErrors | Sum | EndpointName, VariantName | 
| Invocation5XXErrors | Invocation5XXErrorsByAzByInstanceType | Sum | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| Invocation5XXErrors | Invocation5XXErrorsByInstanceId | Sum | EndpointName, InstanceId, VariantName | 
| Invocation5XXErrors | Invocation5XXErrorsForIcByInstanceIdByContainerId | Sum | ContainerId, EndpointName, InferenceComponentName, InstanceId, VariantName | 
| InvocationModelErrors | InvocationModelErrors | Sum | EndpointName, VariantName | 
| InvocationModelErrors | InvocationModelErrorsByAzByInstanceType | Sum | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| InvocationModelErrors | InvocationModelErrorsByInstanceId | Sum | EndpointName, InstanceId, VariantName | 
| InvocationModelErrors | InvocationModelErrorsForIcByInstanceIdByContainerId | Sum | ContainerId, EndpointName, InferenceComponentName, InstanceId, VariantName | 
| Invocations | Invocations | Sum | EndpointName, VariantName | 
| Invocations | InvocationsByAzByInstanceType | Sum | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| Invocations | InvocationsByInstanceId | Sum | EndpointName, InstanceId, VariantName | 
| Invocations | InvocationsForIcByInstanceIdByContainerId | Sum | ContainerId, EndpointName, InferenceComponentName, InstanceId, VariantName | 
| InvocationsPerInstance | InvocationsPerInstance | Sum | EndpointName, VariantName | 
| InvocationsPerInstance | InvocationsPerInstanceByAzByInstanceType | Sum | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| InvocationsPerInstance | InvocationsPerInstanceByInstanceId | Sum | EndpointName, InstanceId, VariantName | 
| MidStreamErrors | MidStreamErrors | Sum | EndpointName, VariantName | 
| ModelLatency | ModelLatency | Histogram | EndpointName, VariantName | 
| ModelLatency | ModelLatencyByAzByInstanceType | Histogram | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| ModelLatency | ModelLatencyByInstanceId | Histogram | EndpointName, InstanceId, VariantName | 
| ModelLatency | ModelLatencyForIcByInstanceIdByContainerId | Histogram | ContainerId, EndpointName, InferenceComponentName, InstanceId, VariantName | 
| OverheadLatency | OverheadLatency | Histogram | EndpointName, VariantName | 
| OverheadLatency | OverheadLatencyByAzByInstanceType | Histogram | AvailabilityZone, EndpointName, InstanceType, Region, VariantName | 
| OverheadLatency | OverheadLatencyByInstanceId | Histogram | EndpointName, InstanceId, VariantName | 
| OverheadLatency | OverheadLatencyForIcByInstanceIdByContainerId | Histogram | ContainerId, EndpointName, InferenceComponentName, InstanceId, VariantName | 

### AWS::SageMaker::InferenceComponent
<a name="otel-enrichment-aws-sagemaker-aws-sagemaker-inferencecomponent"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ConcurrentRequestsPerCopy | ConcurrentRequestsPerCopy | Histogram | InferenceComponentName | 
| ConcurrentRequestsPerCopy | ConcurrentRequestsPerCopyByAzByInstanceType | Histogram | AvailabilityZone, InferenceComponentName, InstanceType, Region | 
| Invocation4XXErrors | Invocation4XXErrorsForIc | Sum | InferenceComponentName | 
| Invocation4XXErrors | Invocation4XXErrorsForIcByAzByInstanceType | Sum | AvailabilityZone, InferenceComponentName, InstanceType, Region | 
| Invocation5XXErrors | Invocation5XXErrorsForIc | Sum | InferenceComponentName | 
| Invocation5XXErrors | Invocation5XXErrorsForIcByAzByInstanceType | Sum | AvailabilityZone, InferenceComponentName, InstanceType, Region | 
| InvocationModelErrors | InvocationModelErrorsForIc | Sum | InferenceComponentName | 
| InvocationModelErrors | InvocationModelErrorsForIcByAzByInstanceType | Sum | AvailabilityZone, InferenceComponentName, InstanceType, Region | 
| Invocations | InvocationsForIc | Sum | InferenceComponentName | 
| Invocations | InvocationsForIcByAzByInstanceType | Sum | AvailabilityZone, InferenceComponentName, InstanceType, Region | 
| InvocationsPerCopy | InvocationsPerCopy | Sum | InferenceComponentName | 
| InvocationsPerCopy | InvocationsPerCopyByAzByInstanceType | Sum | AvailabilityZone, InferenceComponentName, InstanceType, Region | 
| ModelLatency | ModelLatencyForIc | Histogram | InferenceComponentName | 
| ModelLatency | ModelLatencyForIcByAzByInstanceType | Histogram | AvailabilityZone, InferenceComponentName, InstanceType, Region | 
| OverheadLatency | OverheadLatencyForIc | Histogram | InferenceComponentName | 
| OverheadLatency | OverheadLatencyForIcByAzByInstanceType | Histogram | AvailabilityZone, InferenceComponentName, InstanceType, Region | 

## AWS/Scheduler
<a name="otel-enrichment-ns-aws-scheduler"></a>

The `AWS/Scheduler` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/scheduler`. All enriched instruments use Delta temporality.
+ [AWS::Scheduler::ScheduleGroup](#otel-enrichment-aws-scheduler-aws-scheduler-schedulegroup)

### AWS::Scheduler::ScheduleGroup
<a name="otel-enrichment-aws-scheduler-aws-scheduler-schedulegroup"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| InvocationAttemptCount | InvocationAttemptCount | Sum | ScheduleGroup | 
| InvocationDroppedCount | InvocationDroppedCount | Sum | ScheduleGroup | 
| InvocationThrottleCount | InvocationThrottleCount | Sum | ScheduleGroup | 
| InvocationsFailedToBeSentToDeadLetterCount | InvocationsFailedToBeSentToDeadLetterCount | Sum | ScheduleGroup | 
| InvocationsFailedToBeSentToDeadLetterCount\_AWS.SimpleQueueService.NonExistentQueue | InvocationsFailedToBeSentToDeadLetterCount\_AWS.SimpleQueueService.NonExistentQueue | Sum | ScheduleGroup | 
| InvocationsFailedToBeSentToDeadLetterCount\_AccessDenied | InvocationsFailedToBeSentToDeadLetterCount\_AccessDenied | Sum | ScheduleGroup | 
| InvocationsFailedToBeSentToDeadLetterCount\_KMS.AccessDeniedException | InvocationsFailedToBeSentToDeadLetterCount\_KMS.AccessDeniedException | Sum | ScheduleGroup | 
| InvocationsSentToDeadLetterCount | InvocationsSentToDeadLetterCount | Sum | ScheduleGroup | 
| TargetErrorCount | TargetErrorCount | Sum | ScheduleGroup | 
| TargetErrorThrottledCount | TargetErrorThrottledCount | Sum | ScheduleGroup | 

## AWS/StorageGateway
<a name="otel-enrichment-ns-aws-storagegateway"></a>

The `AWS/StorageGateway` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/storagegateway`. All enriched instruments use Delta temporality.
+ [AWS::StorageGateway::Gateway](#otel-enrichment-aws-storagegateway-aws-storagegateway-gateway)
+ [`share`](#otel-enrichment-aws-storagegateway-share)

### AWS::StorageGateway::Gateway
<a name="otel-enrichment-aws-storagegateway-aws-storagegateway-gateway"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| AuditNotifications | AuditNotifications | Sum | GatewayId, GatewayName | 
| AvailabilityNotifications | AvailabilityNotifications | Sum | GatewayId, GatewayName | 
| CacheFree | CacheFree | Histogram | GatewayId, GatewayName | 
| CachePercentUsed | CachePercentUsed | Histogram | GatewayId, GatewayName | 
| CacheUsed | CacheUsed | Histogram | GatewayId, GatewayName | 
| FileSharesUnavailable | FileSharesUnavailable | Histogram | GatewayId, GatewayName | 
| FilesRenamed | FilesRenamed | Sum | GatewayId, GatewayName | 
| IndexEvictions | IndexEvictions | Sum | GatewayId, GatewayName | 
| S3GetObjectRequestTime | S3GetObjectRequestTime | Histogram | GatewayId, GatewayName | 
| S3PutObjectRequestTime | S3PutObjectRequestTime | Histogram | GatewayId, GatewayName | 
| S3UploadPartRequestTime | S3UploadPartRequestTime | Histogram | GatewayId, GatewayName | 
| TotalCacheSize | TotalCacheSize | Histogram | GatewayId, GatewayName | 

### `share`
<a name="otel-enrichment-aws-storagegateway-share"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| CacheDirectorySize | CacheDirectorySize | Histogram | ShareId | 
| CacheFileSize | CacheFileSize | Histogram | ShareId | 
| CacheHitPercent | CacheHitPercent | Histogram | ShareId | 
| CachePercentDirty | CachePercentDirty | Histogram | ShareId | 
| CloudBytesDownloaded | CloudBytesDownloaded | Sum | ShareId | 
| CloudBytesUploaded | CloudBytesUploaded | Sum | ShareId | 
| FilesFailingUpload | FilesFailingUpload | Histogram | ShareId | 
| IndexFetches | IndexFetches | Sum | ShareId | 
| ReadBytes | ReadBytes | Sum | ShareId | 
| WriteBytes | WriteBytes | Sum | ShareId | 

## AWS/Transfer
<a name="otel-enrichment-ns-aws-transfer"></a>

The `AWS/Transfer` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/transfer`. All enriched instruments use Delta temporality.
+ [AWS::Transfer::Connector](#otel-enrichment-aws-transfer-aws-transfer-connector)
+ [AWS::Transfer::Server](#otel-enrichment-aws-transfer-aws-transfer-server)

### AWS::Transfer::Connector
<a name="otel-enrichment-aws-transfer-aws-transfer-connector"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| OutboundFailedMessage | OutboundFailedMessage | Sum | ConnectorId | 
| OutboundMessage | OutboundMessage | Sum | ConnectorId | 

### AWS::Transfer::Server
<a name="otel-enrichment-aws-transfer-aws-transfer-server"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BytesIn | BytesIn | Sum | ServerId | 
| BytesOut | BytesOut | Sum | ServerId | 
| ConcurrentSessions | ConcurrentSessions | Histogram | ServerId | 
| FilesIn | FilesIn | Sum | ServerId | 
| FilesOut | FilesOut | Sum | ServerId | 
| InboundFailedMessage | InboundFailedMessage | Sum | ServerId | 
| InboundMessage | InboundMessage | Sum | ServerId | 
| OnUploadExecutionsFailed | OnUploadExecutionsFailed | Sum | ServerId | 
| OnUploadExecutionsStarted | OnUploadExecutionsStarted | Sum | ServerId | 
| OnUploadExecutionsSuccess | OnUploadExecutionsSuccess | Sum | ServerId | 
| OutboundFailedMessage | OutboundFailedMessage | Sum | ServerId | 

## AWS/TransitGateway
<a name="otel-enrichment-ns-aws-transitgateway"></a>

The `AWS/TransitGateway` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::TransitGateway](#otel-enrichment-aws-transitgateway-aws-ec2-transitgateway)

### AWS::EC2::TransitGateway
<a name="otel-enrichment-aws-transitgateway-aws-ec2-transitgateway"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| BytesDropCountBlackhole | BytesDropCountBlackhole | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| BytesDropCountInternalError | BytesDropCountInternalError | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| BytesDropCountNoPolicy | BytesDropCountNoPolicy | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| BytesDropCountNoRoute | BytesDropCountNoRoute | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| BytesIn | BytesIn | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| BytesOut | BytesOut | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| PacketDropCountBlackhole | PacketDropCountBlackhole | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| PacketDropCountInternalError | PacketDropCountInternalError | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| PacketDropCountNoPolicy | PacketDropCountNoPolicy | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| PacketDropCountNoRoute | PacketDropCountNoRoute | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| PacketDropCountTTLExpired | PacketDropCountTTLExpired | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| PacketsIn | PacketsIn | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 
| PacketsOut | PacketsOut | Sum | AvailabilityZone, TransitGateway, TransitGatewayAttachment | 

## AWS/VPN
<a name="otel-enrichment-ns-aws-vpn"></a>

The `AWS/VPN` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/ec2`. All enriched instruments use Delta temporality.
+ [AWS::EC2::VPNConnection](#otel-enrichment-aws-vpn-aws-ec2-vpnconnection)

### AWS::EC2::VPNConnection
<a name="otel-enrichment-aws-vpn-aws-ec2-vpnconnection"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| TunnelDataIn | TunnelDataIn | Sum | VpnId | 
| TunnelDataOut | TunnelDataOut | Sum | VpnId | 
| TunnelState | TunnelState | Histogram | VpnId | 

## AWS/VpcLattice
<a name="otel-enrichment-ns-aws-vpclattice"></a>

The `AWS/VpcLattice` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/vpc-lattice`. All enriched instruments use Delta temporality.
+ [AWS::VpcLattice::Service](#otel-enrichment-aws-vpclattice-aws-vpclattice-service)

### AWS::VpcLattice::Service
<a name="otel-enrichment-aws-vpclattice-aws-vpclattice-service"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| HTTPCode\_2XX\_Count | HTTPCode\_2XX\_Count | Sum | AvailabilityZone, Service | 
| HTTPCode\_3XX\_Count | HTTPCode\_3XX\_Count | Sum | AvailabilityZone, Service | 
| HTTPCode\_4XX\_Count | HTTPCode\_4XX\_Count | Sum | AvailabilityZone, Service | 
| HTTPCode\_5XX\_Count | HTTPCode\_5XX\_Count | Sum | AvailabilityZone, Service | 
| RequestTime | RequestTime | Histogram | AvailabilityZone, Service | 
| RequestTimeoutCount | RequestTimeoutCount | Sum | AvailabilityZone, Service | 
| TotalRequestCount | TotalRequestCount | Sum | AvailabilityZone, Service | 

## AWS/WorkSpaces
<a name="otel-enrichment-ns-aws-workspaces"></a>

The `AWS/WorkSpaces` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/workspaces`. All enriched instruments use Delta temporality.
+ [AWS::WorkSpaces::Workspace](#otel-enrichment-aws-workspaces-aws-workspaces-workspace)
+ [AWS::WorkSpaces::WorkspacesPool](#otel-enrichment-aws-workspaces-aws-workspaces-workspacespool)

### AWS::WorkSpaces::Workspace
<a name="otel-enrichment-aws-workspaces-aws-workspaces-workspace"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| Available | Available | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| CPUUsage | CPUUsage | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| ConnectionAttempt | ConnectionAttempt | Sum | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| ConnectionFailure | ConnectionFailure | Sum | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| ConnectionSuccess | ConnectionSuccess | Sum | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| InSessionLatency | InSessionLatency | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| Maintenance | Maintenance | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| MemoryUsage | MemoryUsage | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| Restoring | Restoring | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| RootVolumeDiskUsage | RootVolumeDiskUsage | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| SessionDisconnect | SessionDisconnect | Sum | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| SessionLaunchTime | SessionLaunchTime | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| Stopped | Stopped | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| UDPPacketLossRate | UDPPacketLossRate | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| Unhealthy | Unhealthy | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| UpTime | UpTime | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| UserConnected | UserConnected | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 
| UserVolumeDiskUsage | UserVolumeDiskUsage | Histogram | AwsAccountId, BundleId, ComputeType, Protocol, RunningMode, WorkspaceId | 

### AWS::WorkSpaces::WorkspacesPool
<a name="otel-enrichment-aws-workspaces-aws-workspaces-workspacespool"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Not supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| ActiveUserSessionCapacity | ActiveUserSessionCapacity | Histogram | WorkSpaces pool ID | 
| ActualUserSessionCapacity | ActualUserSessionCapacity | Histogram | WorkSpaces pool ID | 
| AvailableUserSessionCapacity | AvailableUserSessionCapacity | Histogram | WorkSpaces pool ID | 
| DesiredUserSessionCapacity | DesiredUserSessionCapacity | Histogram | WorkSpaces pool ID | 
| InsufficientCapacityError | InsufficientCapacityError | Sum | WorkSpaces pool ID | 
| PendingUserSessionCapacity | PendingUserSessionCapacity | Histogram | WorkSpaces pool ID | 
| UserSessionsCapacityUtilization | UserSessionsCapacityUtilization | Histogram | WorkSpaces pool ID | 

## CloudWatchSynthetics
<a name="otel-enrichment-ns-cloudwatchsynthetics"></a>

The `CloudWatchSynthetics` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/synthetics`. All enriched instruments use Delta temporality.
+ [AWS::Synthetics::Canary](#otel-enrichment-cloudwatchsynthetics-aws-synthetics-canary)

### AWS::Synthetics::Canary
<a name="otel-enrichment-cloudwatchsynthetics-aws-synthetics-canary"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| 2xx | 2xx | Sum | CanaryName | 
| 4xx | 4xx | Sum | CanaryName | 
| 5xx | 5xx | Sum | CanaryName | 
| Duration | Duration | Histogram | CanaryName | 
| DurationDryRun | DurationDryRun | Histogram | CanaryName | 
| EphemeralStorageUsagePercent | EphemeralStorageUsagePercent | Histogram | CanaryName | 
| Failed | Failed | Sum | CanaryName | 
| Failed requests | Failed requests | Sum | CanaryName | 
| RetryCount | RetryCount | Sum | CanaryName | 
| SuccessPercent | SuccessPercent | Histogram | CanaryName | 
| SuccessPercentDryRun | SuccessPercentDryRun | Histogram | CanaryName | 
| SuccessPercentWithRetries | SuccessPercentWithRetries | Histogram | CanaryName | 
| VisualMonitoringSuccessPercent | VisualMonitoringSuccessPercent | Histogram | CanaryName | 
| VisualMonitoringTotalComparisons | VisualMonitoringTotalComparisons | Sum | CanaryName | 

## Glue
<a name="otel-enrichment-ns-glue"></a>

The `Glue` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/glue`. All enriched instruments use Delta temporality.
+ [AWS::Glue::Job](#otel-enrichment-glue-aws-glue-job)

### AWS::Glue::Job
<a name="otel-enrichment-glue-aws-glue-job"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| glue.ALL.disk.available\_GB | glue.ALL.disk.available\_GB | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.disk.used.percentage | glue.ALL.disk.used.percentage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.disk.used\_GB | glue.ALL.disk.used\_GB | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.jvm.heap.usage | glue.ALL.jvm.heap.usage | Histogram | JobName, JobRunId, Type | 
| glue.ALL.jvm.heap.used | glue.ALL.jvm.heap.used | Histogram | JobName, JobRunId, Type | 
| glue.ALL.memory.heap.available | glue.ALL.memory.heap.available | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.memory.heap.used | glue.ALL.memory.heap.used | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.memory.heap.used.percentage | glue.ALL.memory.heap.used.percentage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.memory.non-heap.available | glue.ALL.memory.non-heap.available | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.memory.non-heap.used | glue.ALL.memory.non-heap.used | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.memory.non-heap.used.percentage | glue.ALL.memory.non-heap.used.percentage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.memory.total.available | glue.ALL.memory.total.available | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.memory.total.used | glue.ALL.memory.total.used | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.memory.total.used.percentage | glue.ALL.memory.total.used.percentage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.ALL.s3.filesystem.read\_bytes | glue.ALL.s3.filesystem.read\_bytes | Sum | JobName, JobRunId, Type | 
| glue.ALL.s3.filesystem.write\_bytes | glue.ALL.s3.filesystem.write\_bytes | Sum | JobName, JobRunId, Type | 
| glue.ALL.system.cpuSystemLoad | glue.ALL.system.cpuSystemLoad | Histogram | JobName, JobRunId, Type | 
| glue.driver.BlockManager.disk.diskSpaceUsed\_MB | glue.driver.BlockManager.disk.diskSpaceUsed\_MB | Histogram | JobName, JobRunId, Type | 
| glue.driver.ExecutorAllocationManager.executors.numberAllExecutors | glue.driver.ExecutorAllocationManager.executors.numberAllExecutors | Histogram | JobName, JobRunId, Type | 
| glue.driver.ExecutorAllocationManager.executors.numberMaxNeededExecutors | glue.driver.ExecutorAllocationManager.executors.numberMaxNeededExecutors | Histogram | JobName, JobRunId, Type | 
| glue.driver.aggregate.bytesRead | glue.driver.aggregate.bytesRead | Sum | JobName, JobRunId, Type | 
| glue.driver.aggregate.elapsedTime | glue.driver.aggregate.elapsedTime | Sum | JobName, JobRunId, Type | 
| glue.driver.aggregate.numCompletedStages | glue.driver.aggregate.numCompletedStages | Sum | JobName, JobRunId, Type | 
| glue.driver.aggregate.numCompletedTasks | glue.driver.aggregate.numCompletedTasks | Sum | JobName, JobRunId, Type | 
| glue.driver.aggregate.numFailedTasks | glue.driver.aggregate.numFailedTasks | Sum | JobName, JobRunId, Type | 
| glue.driver.aggregate.numKilledTasks | glue.driver.aggregate.numKilledTasks | Sum | JobName, JobRunId, Type | 
| glue.driver.aggregate.recordsRead | glue.driver.aggregate.recordsRead | Sum | JobName, JobRunId, Type | 
| glue.driver.aggregate.shuffleBytesWritten | glue.driver.aggregate.shuffleBytesWritten | Sum | JobName, JobRunId, Type | 
| glue.driver.aggregate.shuffleLocalBytesRead | glue.driver.aggregate.shuffleLocalBytesRead | Sum | JobName, JobRunId, Type | 
| glue.driver.bytesRead | glue.driver.bytesRead | Histogram | JobName, JobRunId, ObservabilityGroup, Source, Type | 
| glue.driver.bytesWritten | glue.driver.bytesWritten | Histogram | JobName, JobRunId, ObservabilityGroup, Sink, Type | 
| glue.driver.disk.available\_GB | glue.driver.disk.available\_GB | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.disk.used.percentage | glue.driver.disk.used.percentage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.disk.used\_GB | glue.driver.disk.used\_GB | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.filesRead | glue.driver.filesRead | Histogram | JobName, JobRunId, ObservabilityGroup, Source, Type | 
| glue.driver.filesWritten | glue.driver.filesWritten | Histogram | JobName, JobRunId, ObservabilityGroup, Sink, Type | 
| glue.driver.jvm.heap.usage | glue.driver.jvm.heap.usage | Histogram | JobName, JobRunId, Type | 
| glue.driver.jvm.heap.used | glue.driver.jvm.heap.used | Histogram | JobName, JobRunId, Type | 
| glue.driver.memory.heap.available | glue.driver.memory.heap.available | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.memory.heap.used | glue.driver.memory.heap.used | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.memory.heap.used.percentage | glue.driver.memory.heap.used.percentage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.memory.non-heap.available | glue.driver.memory.non-heap.available | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.memory.non-heap.used | glue.driver.memory.non-heap.used | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.memory.non-heap.used.percentage | glue.driver.memory.non-heap.used.percentage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.memory.total.available | glue.driver.memory.total.available | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.memory.total.used | glue.driver.memory.total.used | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.memory.total.used.percentage | glue.driver.memory.total.used.percentage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.partitionsRead | glue.driver.partitionsRead | Histogram | JobName, JobRunId, ObservabilityGroup, Source, Type | 
| glue.driver.recordsRead | glue.driver.recordsRead | Histogram | JobName, JobRunId, ObservabilityGroup, Source, Type | 
| glue.driver.recordsWritten | glue.driver.recordsWritten | Histogram | JobName, JobRunId, ObservabilityGroup, Sink, Type | 
| glue.driver.s3.filesystem.read\_bytes | glue.driver.s3.filesystem.read\_bytes | Sum | JobName, JobRunId, Type | 
| glue.driver.s3.filesystem.write\_bytes | glue.driver.s3.filesystem.write\_bytes | Sum | JobName, JobRunId, Type | 
| glue.driver.skewness.job | glue.driver.skewness.job | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.skewness.stage | glue.driver.skewness.stage | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.driver.streaming.batchProcessingTimeInMs | glue.driver.streaming.batchProcessingTimeInMs | Sum | JobName, JobRunId, Type | 
| glue.driver.streaming.numRecords | glue.driver.streaming.numRecords | Sum | JobName, JobRunId, Type | 
| glue.driver.system.cpuSystemLoad | glue.driver.system.cpuSystemLoad | Histogram | JobName, JobRunId, Type | 
| glue.driver.workerUtilization | glue.driver.workerUtilization | Histogram | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.ALL | glue.error.ALL | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.COMPILATION\_ERROR | glue.error.COMPILATION\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.CONNECTION\_ERROR | glue.error.CONNECTION\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.DATA\_LAKE\_FRAMEWORK\_ERROR | glue.error.DATA\_LAKE\_FRAMEWORK\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.DISK\_NO\_SPACE\_ERROR | glue.error.DISK\_NO\_SPACE\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.DYNAMODB\_ERROR | glue.error.DYNAMODB\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.GLUE\_ERROR | glue.error.GLUE\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.GLUE\_INTERNAL\_SERVICE\_ERROR | glue.error.GLUE\_INTERNAL\_SERVICE\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.GLUE\_JOB\_BOOKMARK\_VERSION\_MISMATCH\_ERROR | glue.error.GLUE\_JOB\_BOOKMARK\_VERSION\_MISMATCH\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.GLUE\_OPERATION\_TIMEOUT\_ERROR | glue.error.GLUE\_OPERATION\_TIMEOUT\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.GLUE\_VALIDATION\_ERROR | glue.error.GLUE\_VALIDATION\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.IMPORT\_ERROR | glue.error.IMPORT\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.INVALID\_ARGUMENT\_ERROR | glue.error.INVALID\_ARGUMENT\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.LAKEFORMATION\_ERROR | glue.error.LAKEFORMATION\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.LAUNCH\_ERROR | glue.error.LAUNCH\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.OUT\_OF\_MEMORY\_ERROR | glue.error.OUT\_OF\_MEMORY\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.PERMISSION\_ERROR | glue.error.PERMISSION\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.QUERY\_ERROR | glue.error.QUERY\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.REDSHIFT\_ERROR | glue.error.REDSHIFT\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.RESOURCES\_ALREADY\_EXISTS\_ERROR | glue.error.RESOURCES\_ALREADY\_EXISTS\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.RESOURCE\_NOT\_FOUND\_ERROR | glue.error.RESOURCE\_NOT\_FOUND\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.S3\_ERROR | glue.error.S3\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.SYNTAX\_ERROR | glue.error.SYNTAX\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.SYSTEM\_EXIT\_ERROR | glue.error.SYSTEM\_EXIT\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.THROTTLING\_ERROR | glue.error.THROTTLING\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.TIMEOUT\_ERROR | glue.error.TIMEOUT\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.UNCLASSIFIED\_ERROR | glue.error.UNCLASSIFIED\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.UNCLASSIFIED\_SPARK\_ERROR | glue.error.UNCLASSIFIED\_SPARK\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.error.UNSUPPORTED\_OPERATION\_ERROR | glue.error.UNSUPPORTED\_OPERATION\_ERROR | Sum | JobName, JobRunId, ObservabilityGroup, Type | 
| glue.succeed.ALL | glue.succeed.ALL | Sum | JobName, JobRunId, ObservabilityGroup, Type | 

## Glue Data Quality
<a name="otel-enrichment-ns-glue-data-quality"></a>

The `Glue Data Quality` namespace is published under the OpenTelemetry instrumentation scope `cloudwatch.aws/glue`. All enriched instruments use Delta temporality.
+ [AWS::Glue::Job](#otel-enrichment-glue-data-quality-aws-glue-job)

### AWS::Glue::Job
<a name="otel-enrichment-glue-data-quality-aws-glue-job"></a>
+ `cloud.resource_id` enrichment: Supported
+ `tag.*` enrichment: Supported


| Metric | OpenTelemetry metric | Instrument type | Data point attributes | 
| --- | --- | --- | --- | 
| glue.data.quality.rules.failed | glue.data.quality.rules.failed | Sum | EvaluationContext, JobName | 
| glue.data.quality.rules.passed | glue.data.quality.rules.passed | Sum | EvaluationContext, JobName | 