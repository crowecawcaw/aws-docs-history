

# Cross-region enabled AWS services

The following AWS services integrate with cross Region AWS PrivateLink. You can create an interface endpoint to connect to these services in another AWS Region, privately, as if they were running in your own VPC.

Choose the link in the **AWS service** column to see the service documentation. The **Service name** column contains the service name that you specify when you create the interface endpoint.



- ** [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html) **
  - com.amazonaws.{{region}}.s3
  - com.amazonaws.{{region}}.s3tables
  - com.amazonaws.{{region}}.s3vectors
  - com.amazonaws.{{region}}.s3-fips

- ** [AWS Identity and Access Management (IAM)](IAM/latest/UserGuide/reference_interface_vpc_endpoints.html) **
  - com.amazonaws.iam

- ** [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.ecr.api
  - com.amazonaws.{{region}}.ecr.dkr
  - com.amazonaws.{{region}}.ecr-fips.api

- ** [AWS Key Management Service](https://docs.aws.amazon.com/kms/latest/developerguide/kms-vpc-endpoint.html) **
  - com.amazonaws.{{region}}.kms
  - com.amazonaws.{{region}}.kms-fips

- ** [Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.ecs
  - com.amazonaws.{{region}}.ecs-fips

- ** [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-endpoints.html)**
  - com.amazonaws.{{region}}.lambda

- ** [Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/vpc.html) **
  - com.amazonaws.{{region}}.kinesis-firehose

- ** [Amazon Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/vpc-internet.html) **
  - com.amazonaws.{{region}}.kinesisanalytics
  - com.amazonaws.{{region}}.kinesisanalytics-fips

- ** Amazon Route 53**
  - com.amazonaws.route53
  - com.amazonaws.{{region}}.route53resolver

- ** [Amazon Application Recovery Controller (ARC)](https://docs.aws.amazon.com/r53recovery/latest/dg/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.arc-zonal-shift

- ** [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/interface-vpc-endpoint.html) **
  - com.amazonaws.{{region}}.athena
  - com.amazonaws.{{region}}.athena-fips

- **[Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/usingVPC.html)**
  - com.amazonaws.{{region}}.bedrock
  - com.amazonaws.{{region}}.bedrock-agent-runtime
  - com.amazonaws.{{region}}.bedrock-runtime
  - com.amazonaws.{{region}}.bedrock-fips
  - com.amazonaws.{{region}}.bedrock-runtime-fips

- ** [Amazon Chime SDK](https://docs.aws.amazon.com/chime-sdk/latest/dg/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.chime-sdk-voice
  - com.amazonaws.{{region}}.media-pipelines-chime
  - com.amazonaws.{{region}}.meetings-chime
  - com.amazonaws.{{region}}.media-pipelines-chime-fips

- ** [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-interface-VPC.html) **
  - com.amazonaws.{{region}}.monitoring

- ** [Amazon CloudWatch Application Signals](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-interface-VPC.html) **
  - com.amazonaws.{{region}}.application-signals

- ** [Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/cloudwatch-logs-and-interface-VPC.html) **
  - com.amazonaws.{{region}}.logs
  - com.amazonaws.{{region}}.logs-fips

- ** [Amazon Comprehend Medical](https://docs.aws.amazon.com/comprehend-medical/latest/dev/comprehendmedical-vpcendpoints.html) **
  - com.amazonaws.{{region}}.comprehendmedical

- ** [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/privatelink-interface-endpoints.html) **
  - com.amazonaws.{{region}}.dynamodb
  - com.amazonaws.{{region}}.dynamodb-streams
  - com.amazonaws.{{region}}.dynamodb-fips
  - com.amazonaws.{{region}}.dynamodb-streams-fips

- ** [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-vpc-endpoints.html) **
  - com.amazonaws.{{region}}.autoscaling
  - com.amazonaws.{{region}}.autoscaling-fips

- ** [Amazon ECR Public](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.ecr-public.api

- ** [Amazon Elastic File System](https://docs.aws.amazon.com/efs/latest/ug/efs-vpc-endpoints.html) **
  - com.amazonaws.{{region}}.elasticfilesystem
  - com.amazonaws.{{region}}.elasticfilesystem-fips

- **Amazon Elastic VMware Service**
  - com.amazonaws.{{region}}.evs
  - com.amazonaws.{{region}}.evs-fips

- ** [Amazon ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/elasticache-privatelink.html) **
  - com.amazonaws.{{region}}.elasticache
  - com.amazonaws.{{region}}.elasticache-fips

- ** [Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/interface-vpc-endpoint.html) **
  - com.amazonaws.{{region}}.elasticmapreduce

- ** [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-related-service-vpc.html) **
  - com.amazonaws.{{region}}.events
  - com.amazonaws.{{region}}.events-fips

- **[Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/vpc-interface-endpoints.html)**
  - com.amazonaws.{{region}}.scheduler

- **Amazon FSx**
  - com.amazonaws.{{region}}.fsx
  - com.amazonaws.{{region}}.fsx-fips

- **Amazon GameLift Servers**
  - com.amazonaws.{{region}}.gamelift

- ** [Amazon Keyspaces (for Apache Cassandra)](https://docs.aws.amazon.com/keyspaces/latest/devguide/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.cassandra

- ** [Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/vpc.html) **
  - com.amazonaws.{{region}}.kinesis-streams
  - com.amazonaws.{{region}}.kinesis-streams-fips

- ** Amazon Lightsail **
  - com.amazonaws.{{region}}.lightsail

- **Amazon OpenSearch Service**
  - com.amazonaws.{{region}}.aos
  - com.amazonaws.{{region}}.aoss
  - com.amazonaws.{{region}}.aos-fips

- **[Amazon Personalize](https://docs.aws.amazon.com/personalize/latest/dg/vpc-interface-endpoints.html)**
  - com.amazonaws.{{region}}.personalize

- **[Amazon Polly](https://docs.aws.amazon.com/polly/latest/dg/using-polly-with-vpc-endpoints.html)**
  - com.amazonaws.{{region}}.polly
  - com.amazonaws.{{region}}.polly-fips

- ** [Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/security-network-isolation.html#security-private-link) **
  - com.amazonaws.{{region}}.redshift
  - com.amazonaws.{{region}}.redshift-fips

- **[Amazon S3 on Outposts](https://docs.aws.amazon.com/AmazonS3/latest/s3-outposts/s3-outposts-privatelink-interface-endpoints.html)**
  - com.amazonaws.{{region}}.s3-outposts

- ** [Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/notebook-interface-endpoint.html) **
  - aws.sagemaker.{{region}}.partner-app
  - com.amazonaws.{{region}}.sagemaker.api
  - com.amazonaws.{{region}}.sagemaker.runtime
  - com.amazonaws.{{region}}.sagemaker.runtime-fips

- ** [Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/send-email-set-up-vpc-endpoints.html) **
  - com.amazonaws.{{region}}.email
  - com.amazonaws.{{region}}.email-smtp
  - com.amazonaws.{{region}}.mail-manager
  - com.amazonaws.{{region}}.email-fips
  - com.amazonaws.{{region}}.email-smtp-fips
  - com.amazonaws.{{region}}.mail-manager-fips

- ** [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-internetwork-traffic-privacy.html) **
  - com.amazonaws.{{region}}.sns

- ** [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-internetwork-traffic-privacy.html#sqs-vpc-endpoints) **
  - com.amazonaws.{{region}}.sqs

- ** [Amazon SWF](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-vpc-endpoints.html) **
  - com.amazonaws.{{region}}.swf
  - com.amazonaws.{{region}}.swf-fips

- ** [Amazon Textract](https://docs.aws.amazon.com/textract/latest/dg/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.textract
  - com.amazonaws.{{region}}.textract-fips

- **[Amazon Timestream for InfluxDB](https://docs.aws.amazon.com/timestream/latest/developerguide/timestream-influxb-privatelink.html)**
  - com.amazonaws.{{region}}.timestream-influxdb
  - com.amazonaws.{{region}}.timestream-influxdb-fips

- ** [Amazon Transcribe Medical](https://docs.aws.amazon.com/transcribe/latest/dg/med-vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.transcribe
  - com.amazonaws.{{region}}.transcribe-fips

- **[Amazon Verified Permissions](https://docs.aws.amazon.com/verifiedpermissions/latest/userguide/vpc-interface-endpoints.html)**
  - com.amazonaws.{{region}}.verifiedpermissions
  - com.amazonaws.{{region}}.verifiedpermissions-fips

- ** [Amazon WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/infrastructure-security.html#interface-vpc-endpoint) **
  - com.amazonaws.{{region}}.workspaces

- ** [Amazon WorkSpaces Instances](https://docs.aws.amazon.com/workspaces-core/latest/ag/infrastructure-security.html) **
  - com.amazonaws.{{region}}.workspaces-instances

- **[Amazon WorkSpaces Secure Browser](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/private-link.html)**
  - com.amazonaws.{{region}}.workspaces-web
  - com.amazonaws.{{region}}.workspaces-web-fips

- **[AWS AppConfig](https://docs.aws.amazon.com/appconfig/latest/userguide/appconfig-security.html#vpc-interface-endpoints)**
  - com.amazonaws.{{region}}.appconfig

- ** [AWS Auto Scaling](https://docs.aws.amazon.com/autoscaling/plans/userguide/scaling-plan-vpc-endpoints.html) **
  - com.amazonaws.{{region}}.autoscaling-plans

- **[AWS B2B Data Interchange](https://docs.aws.amazon.com/b2bi/latest/userguide/vpc-interface-endpoints.html)**
  - com.amazonaws.{{region}}.b2bi

- **[AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-network.html#backup-privatelink)**
  - com.amazonaws.{{region}}.backup-gateway

- **AWS Cost Optimization Hub**
  - com.amazonaws.{{region}}.cost-optimization-hub
  - com.amazonaws.{{region}}.pricing.api

- ** [AWS Cloud Map](https://docs.aws.amazon.com/cloud-map/latest/dg/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.servicediscovery
  - com.amazonaws.{{region}}.servicediscovery-fips

- ** [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.cloudformation
  - com.amazonaws.{{region}}.cloudformation-fips

- ** [AWS CloudHSM](https://docs.aws.amazon.com/cloudhsm/latest/userguide/cloudhsm-vpc-endpoint.html) **
  - com.amazonaws.{{region}}.cloudhsmv2

- ** [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-and-interface-VPC.html) **
  - com.amazonaws.{{region}}.cloudtrail
  - com.amazonaws.{{region}}.cloudtrail-fips

- ** [AWS CodeArtifact](https://docs.aws.amazon.com/codeartifact/latest/ug/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.codeartifact.api

- ** [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/use-vpc-endpoints-with-codebuild.html) **
  - com.amazonaws.{{region}}.codebuild

- ** [AWS CodeCommit](https://docs.aws.amazon.com/codecommit/latest/userguide/codecommit-and-interface-VPC.html) **
  - com.amazonaws.{{region}}.codecommit
  - com.amazonaws.{{region}}.codecommit-fips

- ** [AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.codedeploy

- ** [AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/vpc-support.html#use-vpc-endpoints-with-codepipeline) **
  - com.amazonaws.{{region}}.codepipeline

- **AWS Compute Optimizer**
  - com.amazonaws.{{region}}.compute-optimizer

- ** [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/config-VPC-endpoints.html) **
  - com.amazonaws.{{region}}.config

- ** [AWS Database Migration Service](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Security.html#infrastructure-security) **
  - com.amazonaws.{{region}}.dms
  - com.amazonaws.{{region}}.dms-fips

- ** [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/choose-service-endpoint.html) **
  - com.amazonaws.{{region}}.datasync

- **AWS Device Farm**
  - com.amazonaws.{{region}}.devicefarm

- **AWS Direct Connect**
  - com.amazonaws.{{region}}.directconnect

- **[Amazon Pinpoint](https://docs.aws.amazon.com/pinpoint/latest/developerguide/security-vpc-endpoints.html)**
  - com.amazonaws.{{region}}.pinpoint-sms-voice-v2

- ** [AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.glue
  - com.amazonaws.{{region}}.glue-fips

- **AWS Health**
  - com.amazonaws.{{region}}.health

- ** [AWS HealthLake](https://docs.aws.amazon.com/healthlake/latest/devguide/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.healthlake

- ** [AWS IoT Device Management secure tunneling](https://docs.aws.amazon.com/iot/latest/developerguide/IoTCore-ST-VPC.html) **
  - com.amazonaws.{{region}}.iot.tunneling.api
  - com.amazonaws.{{region}}.iot-fips.tunneling.api

- ** [AWS IoT Core for LoRaWAN](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.iotwireless.api

- **[AWS Network Firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-interface-endpoints.html)**
  - com.amazonaws.{{region}}.network-firewall
  - com.amazonaws.{{region}}.network-firewall-fips

- **[AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_security_privatelink.html)**
  - com.amazonaws.{{region}}.organizations

- ** [AWS PCS](https://docs.aws.amazon.com/pcs/latest/userguide/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.pcs
  - com.amazonaws.{{region}}.pcs-fips

- **AWS Payment Cryptography**
  - com.amazonaws.{{region}}.payment-cryptography.controlplane

- ** [AWS Private Certificate Authority](https://docs.aws.amazon.com/privateca/latest/userguide/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.acm-pca
  - com.amazonaws.{{region}}.acm-pca-fips

- ** [AWS Proton](https://docs.aws.amazon.com/proton/latest/userguide/infrastructure-security.html#vpc-interface-endpoints) **
  - com.amazonaws.{{region}}.proton

- **[AWS Resource Groups Tagging API](https://docs.aws.amazon.com/resourcegroupstagging/latest/APIReference/vpc-interface-endpoints.html)**
  - com.amazonaws.{{region}}.tagging

- ** [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/vpc-endpoint-overview.html) **
  - com.amazonaws.{{region}}.secretsmanager
  - com.amazonaws.{{region}}.secretsmanager-fips

- **AWS Shield Advanced**
  - com.amazonaws.{{region}}.shield
  - com.amazonaws.{{region}}.shield-fips

- ** [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/vpc-endpoints.html) **
  - com.amazonaws.{{region}}.states

- **AWS Storage Gateway**
  - com.amazonaws.{{region}}.storagegateway

- **AWS Transfer Family**
  - com.amazonaws.{{region}}.transfer
  - com.amazonaws.{{region}}.transfer-fips

- ** [AWS X-Ray](https://docs.aws.amazon.com/xray/latest/devguide/xray-security-vpc-endpoint.html) **
  - com.amazonaws.{{region}}.xray

- ** [AWS Cloud Control API](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.cloudcontrolapi
  - com.amazonaws.{{region}}.cloudcontrolapi-fips

- ** [AWS Directory Service](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/vpc-interface-endpoints.html) **
  - com.amazonaws.{{region}}.ds
  - com.amazonaws.{{region}}.ds-fips

- **Oracle Database@AWS**
  - com.amazonaws.{{region}}.odb
  - com.amazonaws.{{region}}.odb-fips

- **Service Quotas**
  - com.amazonaws.{{region}}.servicequotas



## View available AWS service names
<a name="vpce-view-available-services"></a>

You can use the [describe-vpc-endpoint-services](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-vpc-endpoint-services.html) command to view cross Region enabled services.

The following example displays the AWS services that a user in the `us-east-1` Region can access over interface endpoints, to the specified (`us-west-2`) service Region. The `--query` option limits the output to the service names.

```
aws ec2 describe-vpc-endpoint-services \
  --filters Name=service-type,Values=Interface Name=owner,Values=amazon \ 
  --region {{us-east-1}} \
  --service-region {{us-west-2}} \
  --query ServiceNames
```

The following is example output. The complete output is not shown.

```
[
    "com.amazonaws.us-west-2.ecr.api",
    "com.amazonaws.us-west-2.ecr.dkr",
    "com.amazonaws.us-west-2.ecs",
    "com.amazonaws.us-west-2.ecs-fips",
    ...
    "com.amazonaws.us-west-2.s3"
]
```

**Note**  
You must use regional DNS. Zonal DNS is not supported when accessing AWS services in another Region. For more information, see [View and update DNS attributes](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-dns.html#vpc-dns-updating) in the Amazon VPC User Guide. 

## Permissions and Considerations
<a name="endpoint-aws-service-cross-region"></a>
+ By default, IAM entities don't have permission to access an AWS service in another Region. To grant the permissions required for cross Region access, an IAM administrator can create IAM policies that allow the `vpce:AllowMultiRegion` permission-only action.
+ Ensure that your Service Control Policy (SCP) does not deny `vpce:AllowMultiRegion` permission-only action. To use AWS PrivateLink's cross-region connectivity feature, both your identity policy and your SCP must allow this action.
+ To control the Regions that an IAM entity can specify as a service Region when creating a VPC endpoint, use the `ec2:VpceServiceRegion` condition key.
+ A service consumer must opt in to an opt-in Region before selecting it as the service Region for an endpoint. Whenever possible, we recommend that service consumers access a service using intra-Region connectivity instead of cross-Region connectivity. Intra-Region connectivity provides lower latency and lower costs.
+ You can use IAM's new `aws:SourceVpcArn` global condition key to secure which Regions, AWS accounts and VPCs your resources can be accessed from. This key helps implement data residency and region based access control.
+ For high availability, create a cross Region enabled interface endpoint in at least two Availability Zones. In this case, providers and consumers are not required to use the same Availability Zones.
+ With cross Region access, AWS PrivateLink manages failover between Availability Zones in both service and consumer Regions. It does not manage failover across Regions.
+ Cross Region access is not supported for the following Availability Zones: `use1-az3`, `usw1-az2`, `apne1-az3`, `apne2-az2`, and `apne2-az4`.
+ You can use AWS Fault Injection Service to simulate regional events and model failure scenarios for in-region and cross-region enabled interface endpoints. To learn more, see [AWS FIS documentation](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html#network-actions-reference). 

## Create an interface endpoint to an AWS service in another Region
<a name="create-cross-region-vpce"></a>

To create an interface endpoint using the Console, see the [Create a VPC endpoint](https://docs.aws.amazon.com/vpc/latest/userguide/create-interface-endpoint.html#create-interface-endpoint-aws) section.

In the CLI, you can use the [create-vpc-endpoint](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-endpoint.html) command to create a VPC endpoint to an AWS service in a different Region. The following example creates an interface endpoint to Amazon S3 in `us-west-2` from a VPC in `us-east-1`.

```
aws ec2 create-vpc-endpoint \
  --vpc-id {{vpc-id}} \ 
  --service-name com.amazonaws.us-west-2.s3 \
  --vpc-endpoint-type Interface \
  --subnet-ids {{subnet-id-1 subnet-id-2}} \ 
  --region us-east-1 \
  --service-region us-west-2
```