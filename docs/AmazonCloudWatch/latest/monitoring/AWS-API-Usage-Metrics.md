

# AWS API usage metrics

Most APIs that support AWS CloudTrail logging also report usage metrics to CloudWatch. API usage metrics in CloudWatch allow you to proactively manage API usage by visualizing metrics in the CloudWatch console, creating custom dashboards, detecting changes in activity with CloudWatch anomaly detection, and configuring alarms that alert when usage approaches a threshold.

 You can use the following table to learn about services that report API usage metrics to CloudWatch. The table lists the values to use for the `Service` dimension, so you can see the usage metrics from that service. You can use the procedure in this section to view the list of a service's APIs that report usage metrics to CloudWatch. 


| Service | Value for the `Service` dimension | 
| --- | --- | 
| AWS Identity and Access Management Access Analyzer | `Access Analyzer` | 
| AWS Account Management | `Account Management` | 
| Alexa for Business | `A4B` | 
| Automated Certificate Management Environment (ACME) | `ACM` | 
| AWS Agent Registry | `Agent Registry` | 
| Amazon Connect Cases | `Amazon Connect Cases` | 
| Amazon EMR | `Amazon EMR` | 
| Amazon One | `Amazon One Enterprise` | 
| Amazon Personalize | `Amazon Personalize` | 
| Amazon WorkDocs | `Amazon WorkDocs` | 
| Amazon API Gateway | `API Gateway` | 
| AWS App Mesh | `App Mesh` | 
| AWS AppConfig | `AWS AppConfig` | 
| Amazon AppFlow | `AppFlow` | 
| Application Integration on AWS | `AppIntegrations` | 
| Application Auto Scaling | `Application Auto Scaling` | 
| Application Discovery Service | `Application Discovery Service` | 
| AWS Application Migration Service | `Application Migration Service` | 
| Amazon AppStream | `AppStream` | 
| AWS Assurance | `Assurance` | 
| WorkSpaces Applications Image Builder | `Image Builder` | 
| Amazon Athena | `Athena` | 
| AWS Audit Manager | `Audit Manager` | 
| AWS CodeArtifact | `AWS CodeArtifact` | 
| AWS Config | `AWS Config` | 
| AWS Glue | `AWS Glue` | 
| AWS Health Imaging | `AWS Health Imaging` | 
| AWS Supply Chain | `AWS Supply Chain` | 
| AWS Sustainability | `AWS Sustainability` | 
| AWS Systems Manager Quick Setup | `AWS Systems Manager - Quicksetup` | 
| AWS Systems Manager GUI Connect | `AWS Systems Manager GUI Connect` | 
| AWS Systems Manager Incident Manager Contacts | `AWS Systems Manager Incident Manager Contacts` | 
| AWS User Notifications | `AWS User Notifications` | 
| AWS User Notifications Contacts | `AWS User Notifications Contacts` | 
| AWS Backup | `Backup` | 
| AWS Batch | `Batch` | 
| Amazon Bedrock | `Bedrock` | 
| Amazon Bedrock AgentCore | `Bedrock AgentCore` | 
| Amazon Braket | `Braket` | 
| AWS Budgets | `Budgets` | 
| AWS Certificate Manager | `Certificate Manager` | 
| Amazon Chime SDK | `ChimeSDK` | 
| AWS Clean Rooms | `Clean Rooms` | 
| Amazon Cloud Directory | `Cloud Directory` | 
| AWS Cloud Map | `Cloud Map` | 
| AWS CloudFormation | `CloudFormation` | 
| AWS CloudHSM | `CloudHSM` | 
| Amazon CloudSearch | `CloudSearch` | 
| AWS CloudShell | `CloudShell` | 
| AWS CloudTrail | `CloudTrail` | 
| Amazon CloudWatch | `CloudWatch` | 
| Amazon CloudWatch Application Signals | `CloudWatch Application Signals` | 
| Amazon CloudWatch Logs | `Logs` | 
| Amazon CloudWatch Application Insights | `CloudWatch Application Insights` | 
| Amazon CloudWatch Omni | `CloudWatch Omni` | 
| AWS Cross Organization Delegation and Access | `CODA` | 
| AWS CodeBuild | `CodeBuild` | 
| AWS CodeCommit | `CodeCommit` | 
| Amazon CodeGuru Profiler | `CodeGuru Profiler` | 
| AWS CodePipeline | `CodePipeline` | 
| AWS CodeStar | `CodeStar` | 
| AWS CodeStar Notifications | `CodeStar Notifications` | 
| AWS CodeStar Connections | `CodeStar Connections` | 
| Amazon Cognito Identity pools | `Cognito Identity Pools` | 
| Amazon Cognito Sync | `Cognito Sync` | 
| Amazon Cognito user pools | `Cognito User Pools` | 
| Amazon Comprehend | `Comprehend` | 
| Amazon Comprehend Medical | `Comprehend Medical` | 
| AWS Compute Optimizer | `ComputeOptimizer` | 
| Amazon Connect Customer | `Connect` | 
| Simple Certificate Enrollment Protocol (SCEP) | `Connector for SCEP` | 
| Amazon Connect Customer Customer Profiles | `Customer Profiles` | 
| AWS Cost and Usage Reports | `Cost and Usage Report` | 
| AWS Cost Explorer | `Cost Explorer` | 
| AWS Billing and Cost Management | `CostOptimizationHub` | 
| AWS Data Exchange | `Data Exchange` | 
| AWS Data Lifecycle Manager | `Data Lifecycle Manager` | 
| AWS Database Migration Service | `Database Migration Service` | 
| AWS DataSync | `DataSync` | 
| AWS DeepLens | `AWS DeepLens` | 
| Amazon Detective | `Detective` | 
| Device Advisor | `Device Advisor` | 
| Direct Connect | `Direct Connect` | 
| AWS Directory Service | `Directory Service` | 
| DynamoDB Accelerator (DAX) | `DynamoDB Accelerator` | 
| DynamoDB Accelerator | `DynamoDBAccelerator` | 
| Amazon EBS | `EBSDirect` | 
| Amazon EC2 | `EC2` | 
| EC2 Auto Scaling | `EC2 Auto Scaling` | 
| Amazon Elastic Container Registry | `ECR Public` | 
| Amazon Elastic Container Service | `ECS` | 
| Amazon Elastic File System | `EFS` | 
| Amazon Elastic Kubernetes Service | `EKS` | 
| AWS Elastic Beanstalk | `Elastic Beanstalk` | 
| AWS Elastic Disaster Recovery | `Elastic Disaster Recovery` | 
| Amazon Elastic Inference | `Elastic Inference` | 
| Elastic Load Balancing | `Elastic Load Balancing` | 
| Amazon ElastiCache | `ElastiCache` | 
| Amazon EMR Containers | `EMR Containers` | 
| Amazon EMR Serverless | `EMR Serverless` | 
| Amazon EventBridge | `EventBridge` | 
| AWS Firewall Manager | `Firewall Manager` | 
| Amazon Fraud Detector | `Fraud Detector` | 
| Amazon FSx | `FSx` | 
| Amazon GameLift Servers | `GameLift` | 
| AWS Glue DataBrew | `DataBrew` | 
| Amazon Managed Grafana | `Grafana` | 
| AWS IoT Greengrass | `Greengrass` | 
| AWS Ground Station | `Ground Station` | 
| AWS Health APIs And Notifications | `AWS Health APIs And Notifications` | 
| Amazon GuardDuty | `GuardDuty` | 
| Amazon Interactive Video Service | `IVS` | 
| AWS IoT Core | `IoT` | 
| AWS IoT | `IoT 1-Click` | 
| AWS IoT RoboRunner | `IoT RoboRunner` | 
| AWS IoT SiteWise | `IoT Sitewise` | 
| AWS IoT for the Connected Home | `IoT Smarthome` | 
| AWS IoT TwinMaker | `IoT TwinMaker` | 
| AWS IoT Wireless | `IoT Wireless` | 
| Amazon IVS Chat | `IVSChat` | 
| Amazon Kendra | `Kendra` | 
| Amazon Keyspaces (for Apache Cassandra) | `Keyspaces` | 
| Amazon Managed Service for Apache Flink | `Kinesis Analytics` | 
| Amazon Data Firehose | `Firehose` | 
| Kinesis Data Streams | `Kinesis Data Streams` | 
| Amazon Kinesis | `Kinesis Firehose` | 
| Kinesis Video Streams | `Kinesis Video Streams` | 
| AWS Key Management Service | `KMS` | 
| AWS Lambda | `Lambda` | 
| AWS Launch Wizard | `Launch Wizard` | 
| Amazon Lex | `Amazon Lex` | 
| AWS License Manager | `License Manager` | 
| Amazon Lightsail | `Lightsail` | 
| Amazon Location Service | `Location` | 
| Amazon Machine Learning | `Amazon Machine Learning` | 
| Amazon Macie | `Macie` | 
| Amazon Managed Blockchain (AMB) Query | `Amazon Managed Blockchain Query` | 
| AWS Managed Services | `AWS Managed Services` | 
| AWS Marketplace | `Marketplace` | 
| AWS Marketplace Commerce Analytics | `Marketplace Analytics Service` | 
| AWS Marketplace Deployment | `Marketplace Deployment` | 
| AWS Marketplace Reporting | `Marketplace Reporting` | 
| AWS Elemental MediaConnect | `MediaConnect` | 
| AWS Elemental MediaConvert | `MediaConvert` | 
| AWS Elemental MediaLive | `MediaLive` | 
| AWS Elemental MediaTailor | `MediaTailor` | 
| MemoryDB | `MemoryDB` | 
| AWS Mobile Hub | `Mobile Hub` | 
| Amazon MSK Connect | `MSK Connect` | 
| Multi-party approval for AWS Organizations | `Multi-party approval` | 
| Amazon Neptune | `NeptuneGraph` | 
| AWS Network Firewall | `Network Firewall` | 
| Amazon Nova Act | `NovaAct` | 
| Amazon CloudWatch Observability Access Manager | `Observability Access Manager` | 
| AWS HealthOmics | `Omics` | 
| OpsWorks | `OpsWorks` | 
| OpsWorks for Configuration Management | `OPsWorks CM` | 
| AWS Outposts | `Outposts` | 
| AWS Organizations | `Organizations` | 
| AWS Partner Central Analytics | `PartnerCentralAnalytics` | 
| AWS Partner Central Benefits | `PartnerCentralBenefits` | 
| AWS Partner Central Channel | `PartnerCentralChannel` | 
| Amazon RDS Performance Insights | `Performance Insights` | 
| Amazon Pinpoint | `Pinpoint` | 
| AWS Private Certificate Authority | `Private Certificate Authority` | 
| AWS Private CA Connector for Active Directory | `Private Certificate Authority Connector for Active Directory` | 
| Amazon Managed Service for Prometheus | `Prometheus` | 
| AWS Proton | `Proton` | 
| Amazon Quantum Ledger Database (Amazon QLDB) | `QLDB` | 
| Amazon RDS | `RDS` | 
| Amazon Redshift | `Redshift` | 
| Amazon Redshift | `Redshift Data API` | 
| Amazon Rekognition | `Rekognition` | 
| AWS re:Post Private | `rePostPrivate` | 
| AWS Resource Access Manager | `Resource Access Manager` | 
| AWS Resource Groups | `Resource Groups` | 
| AWS Resource Groups Tagging API | `Resource Groups Tagging API` | 
| Amazon Route 53 | `Route 53` | 
| Amazon Route 53 Domains | `Route 53 Domains` | 
| Amazon Route 53 Resolver | `Route 53 Resolver` | 
| Amazon S3 | `S3` | 
| Amazon Glacier | `Amazon S3 Glacier` | 
| Amazon S3 on Outposts | `S3Outposts` | 
| Amazon SageMaker Runtime | `Sagemaker` | 
| Savings Plans | `Savings Plans` | 
| Amazon EventBridge Scheduler | `Scheduler` | 
| AWS Secrets Manager | `Secrets Manager` | 
| AWS Security Hub CSPM | `Security Hub` | 
| AWS Server Migration Service | `AWS Server Migration Service` | 
| AWS Service Catalog AppRegistry | `Service Catalog AppRegistry` | 
| Service Quotas | `Service Quotas` | 
| AWS Shield | `Shield` | 
| AWS Signer | `Signer` | 
| Amazon Simple Notification Service | `SNS` | 
| Amazon Simple Email Service | `SES` | 
| AWS End User Messaging Social | `Social Messaging` | 
| Amazon Simple Queue Service | `SQS` | 
| Identity Store | `Identity Store` | 
| AWS Systems Manager | `SSM` | 
| AWS Systems Manager Incident Manager | `SSM Incidents` | 
| Storage Gateway | `Storage Gateway` | 
| AWS Support | `Support` | 
| AWS Support Authorization | `SupportAuthZ` | 
| Amazon Simple Workflow Service | `SWF` | 
| AWS Telco Network Builder | `TelcoNetworkBuilder` | 
| Amazon Textract | `Textract` | 
| AWS IoT Things Graph | `ThingsGraph` | 
| Amazon Timestream | `Timestream` | 
| Amazon Transcribe | `Transcribe` | 
| Amazon Translate | `Translate` | 
| Amazon Transcribe streaming transcription | `Transcribe Streaming` | 
| AWS Transfer Family | `Transfer` | 
| AWS Trusted Advisor | `TrustedAdvisor` | 
| Amazon VPC Lattice | `VPC Lattice` | 
| AWS WAF | `WAF` | 
| AWS Well-Architected Tool | `WellArchitectedAgent` | 
| Amazon Connect Wisdom | `Wisdom` | 
| Amazon WorkLink | `WorkLink` | 
| Amazon WorkMail | `Amazon WorkMail` | 
| Amazon WorkSpaces | `Workspaces` | 
| AWS X-Ray | `X-Ray` | 

Some services report usage metrics for additional APIs as well. To see whether an API reports usage metrics to CloudWatch, use the CloudWatch console to see the metrics reported by that service in the `AWS/Usage` namespace.

**To see the list of a service's APIs that report usage metrics to CloudWatch**

1. Open the CloudWatch console at [https://console.aws.amazon.com/cloudwatch/](https://console.aws.amazon.com/cloudwatch/).

1. In the navigation pane, choose **Metrics**.

1. On the **Browse** tab, choose **Usage**, and then choose **By AWS Resource**.

1. In the search box near the list of metrics, enter the name of the service. The metrics are filtered by the service you entered.