

# Document History

The following table describes important changes to the documentation since the last release of the * AWS GovCloud (US) User Guide*.

| Change | Description | Date | 
| --- |--- |--- |
| [AWS DevOps Agent](govcloud-devops-agent.md) | Added a note that connecting Microsoft Azure, Azure DevOps, Slack, and Microsoft Teams to an Agent Space is not available in AWS GovCloud (US). | December 3, 2026 | 
| [AWS DevOps Agent](govcloud-devops-agent.md) | Added notes that Agent Space Constellations, the Networking specialist (preview), the FinOps specialist (preview), and the Well-Architected optimization specialist are not available in AWS GovCloud (US). | December 2, 2026 | 
| [AWS Private Certificate Authority](govcloud-acmpca.md) | Added a note that the service-affiliated operating mode for private CAs is not available. | December 1, 2026 | 
| [AWS Organizations](govcloud-organizations.md) | Clarified that the seven-day age requirement for the organization does not apply in AWS GovCloud (US). | November 19, 2026 | 
| [AWS DevOps Agent](govcloud-devops-agent.md) |  AWS DevOps Agent is now available in AWS GovCloud (US-West). Added the AWS DevOps Agent page for AWS GovCloud (US). | November 13, 2026 | 
| [Amazon EC2 Image Builder](govcloud-ec2ib.md) |  Image Builder doesn’t support the console AI features (Create with AI and Troubleshoot with AI), which are powered by AWS DevOps Agent. | November 11, 2026 | 
| [Amazon Quick](govcloud-aqs.md) | Removed the note stating that Amazon Quick and interface VPC endpoints (AWS PrivateLink) are not available in AWS GovCloud (US), as this capability is now available. | November 10, 2026 | 
| [AWS Organizations](govcloud-organizations.md) |  AWS Organizations now supports declarative policies for Security Hub, Amazon Inspector, and Amazon GuardDuty. | November 3, 2026 | 
| [Amazon EC2 Image Builder](history.md) | EC2 Image Builder ISO disk file import is now available in AWS GovCloud (US) Regions. See [EC2 Image Builder](govcloud-ec2ib.md). | October 23, 2026 | 
| [Amazon EC2 Image Builder](govcloud-ec2ib.md) |  Image Builder now supports ISO disk file import. | October 23, 2026 | 
| [AWS Support Unified Operations](govcloud-support-uops.md) |  AWS Support Unified Operations is now supported in AWS GovCloud (US) Regions. | October 1, 2026 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | Finding type UnauthorizedAccess:IAMUser/ResourceCredentialExfiltration.InsideAWS now detects when temporary AWS credentials created for a Lambda function are used from a different AWS account. For more information, see [UnauthorizedAccess:IAMUser/ResourceCredentialExfiltration.InsideAWS](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html#unauthorizedaccess-iam-resourcecredentialexfiltrationinsideaws). | September 28, 2026 | 
| [Amazon DynamoDB](govcloud-ddb.md) |  DynamoDB Accelerator (DAX) is now available. | September 18, 2026 | 
| [Amazon Inspector](govcloud-inspector2.md) | Added Managed Code Repository Scanning to the list of features that are not available for Amazon Inspector in the AWS GovCloud (US) Regions. | September 8, 2026 | 
| [AWS Transform](govcloud-transform.md) | AWS Transform is now supported in AWS GovCloud (US). | September 8, 2026 | 
| [Amazon Connect](history.md) | Updated the list of unavailable Amazon Connect features in AWS GovCloud (US) Regions. See [Amazon Connect](govcloud-con.md). | September 2, 2026 | 
| [Amazon OpenSearch Ingestion](govcloud-opensearch.md) | Amazon OpenSearch Ingestion is now available. | August 19, 2026 | 
| [Amazon S3 Metadata](govcloud-s3.md) | S3 Metadata and annotations are now available in AWS GovCloud (US) Regions. | August 18, 2026 | 
| [AWS Outposts](govcloud-outposts.md) | Launching Amazon EC2 instances that use Local Boot with an encrypted AMI is not supported on [AWS Outposts](govcloud-outposts.md) in AWS GovCloud (US) Regions. | August 17, 2026 | 
| [Amazon Quick](govcloud-aqs.md) | Updated Amazon Quick to reflect current feature availability in AWS GovCloud (US), including newly supported agentic capabilities. | August 13, 2026 | 
| [Amazon FSx for Lustre](history.md) | Amazon FSx for Lustre Persistent 2 SSD file systems are now available in AWS GovCloud (US) Regions. See [Amazon FSx](govcloud-fsx.md). | August 4, 2026 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | New finding type UnauthorizedAccess:IAMUser/ResourceCredentialExfiltration.InsideAWS and updated finding type UnauthorizedAccess:IAMUser/ResourceCredentialExfiltration.OutsideAWS. GuardDuty introduces a new finding type that detects when temporary AWS credentials created for an ECS task are used from a different AWS account. Additionally, the existing ResourceCredentialExfiltration.OutsideAWS finding now detects ECS task credential exfiltration in addition to Lambda. For more information, see [UnauthorizedAccess:IAMUser/ResourceCredentialExfiltration.InsideAWS](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html#unauthorizedaccess-iam-resourcecredentialexfiltrationinsideaws) and [UnauthorizedAccess:IAMUser/ResourceCredentialExfiltration.OutsideAWS](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html#unauthorizedaccess-iam-resourcecredentialexfiltrationoutsideaws). | July 15, 2026 | 
| [Amazon RDS for Db2](history.md) | Amazon RDS for Db2 is now available in AWS GovCloud (US) Regions with Bring Your Own License (BYOL). | April 29, 2026 | 
| [Amazon GuardDuty](govcloud-guardduty.md) |  GuardDuty has deprecated the `AmazonGuardDutyFullAccess` policy and replaced it with a scoped-down policy named `AmazonGuardDutyFullAccess_v2`. For more information, see [AWS managed policy: AmazonGuardDutyFullAccess\_v2](https://docs.aws.amazon.com/guardduty/latest/ug/security-iam-awsmanpol.html#security-iam-awsmanpol-AmazonGuardDutyFullAccess-v2). | March 13, 2026 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | The UnauthorizedAccess:IAMUser/ResourceCredentialExfiltration.OutsideAWS finding type is now available in the AWS GovCloud (US) Regions. This finding detects when a host outside of AWS attempts to run AWS API operations using temporary AWS credentials that were created on a AWS Lambda resource in your AWS environment. | December 16, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | The DefenseEvasion:IAMUser/BedrockLoggingDisabled finding type is now available in the AWS GovCloud (US) Regions. This finding detects when logging is disabled for Amazon Bedrock model invocations in your account, which could indicate attempts to hide malicious activity. | November 21, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | Malware Protection for Backup is now available in the AWS GovCloud (US). This feature allows you to run on-demand malware scans of your EBS Snapshots, EC2 AMI’s, and S3 Recovery Points. There are usage costs associated with running these scans. | November 20, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | GuardDuty Malware Protection for S3 now supports the scanning of existing objects in your protection plan enabled buckets through a new on-demand scanning API, SendObjectMalwareScan in the AWS GovCloud (US). There are usage costs associated with running these scans. | November 17, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | GuardDuty RDS Protection is now available in the AWS GovCloud (US) Regions. This GuardDuty RDS Protection helps you detect potentially suspicious login behavior in supported Aurora MySQL, Aurora PostgreSQL (including Limitless Database), and RDS for PostgreSQL. In the event of threat detection, GuardDuty generates an RDS Protection finding. For more information about supported databases and enabling this protection plan in the newly supported Regions, see [RDS Protection](https://docs.aws.amazon.com/guardduty/latest/ug/rds-protection.html). | November 12, 2025 | 
| [AWS Health](govcloud-health.md) | Updated information to create EventBridge rules in the How AWS Health differs for AWS GovCloud (US) section. | November 7, 2025 | 
| [Amazon EKS](govcloud-eks.md) |  Amazon EKS Auto Mode is now available in AWS GovCloud (US)  | October 22, 2025 | 
| [AWS Outposts](govcloud-outposts.md) |  AWS Outposts servers are supported in the AWS GovCloud (US) Region. See [AWS Outposts](govcloud-outposts.md). | October 20, 2025 | 
| [AWS Managed Services - Accelerate](govcloud-ams-acc.md) | Updated the Not supported list to remove AWS Incident Detection and Response (IDR). | October 8, 2025 | 
| [AWS Cloud WAN](govcloud-cwan.md) |  AWS Cloud WAN is now supported in AWS GovCloud (US). For more information, see [What is AWS Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/what-is-cloudwan.html). | September 30, 2025 | 
| [AWS Lambda](govcloud-lambda.md) | Code signing for Lambda is now available in the AWS GovCloud (US) Regions. | September 24, 2025 | 
| [AWS Lambda](govcloud-lambda.md) |  Amazon ECR cross-account support for Lambda is now available in the AWS GovCloud (US) Regions. | September 17, 2025 | 
| [AWS Managed Services - Accelerate](govcloud-ams-acc.md) | Updated the Not supported list to add AWS Incident Detection and Response (IDR). Removed deprecated Account Discovery information for AWS Managed Services - Accelerate. | September 16, 2025 | 
| [AWS Parallel Computing Service](govcloud-pcs.md) | AWS Parallel Computing Service (AWS PCS) doesn’t support Amazon EC2 Capacity Blocks for ML. | September 15, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | In Malware Protection for S3, the **Extracted archive files** default quota has been increased from 1,000 to 10,000 files. For more information, see [Quotas in Malware Protection for S3](https://docs.aws.amazon.com/guardduty/latest/ug/malware-protection-s3-quotas-guardduty.html). | September 12, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | Runtime Monitoring is now available in the AWS GovCloud (US) Regions. This GuardDuty feature adds visibility into runtime behaviors, such as file access, process execution, command line arguments, and network connections, when activities occur on your Amazon EC2, Amazon EKS, and Amazon ECS-AWS Fargate resources. | August 26, 2025 | 
| [Directory Service](govcloud-ds.md) |  AWS Managed Microsoft AD (Hybrid Edition) is not available in this AWS GovCloud (US) Regions | August 5, 2025 | 
| [AWS CloudTrail](govcloud-ct.md) |  CloudTrail network activity events are currently not supported. | July 30, 2025 | 
| [Amazon EBS](govcloud-ebs.md) | The Provisioned IOPS SSD (io2) Amazon EBS volume type is now supported. | July 22, 2025 | 
| [AWS Parallel Computing Service](govcloud-pcs.md) | AWS Parallel Computing Service is now supported. | June 17, 2025 | 
| [AWS CloudTrail](govcloud-ct.md) |  CloudTrail enriched events are currently not supported. | May 29, 2025 | 
| [Amazon ECR](govcloud-ecr.md) |  [Amazon ECR cross-Region and cross-account replication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html) is now supported. | May 13, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | Malware Protection for EC2 is now available in the AWS GovCloud (US). This helps you detect potential malware in your Amazon EC2 instances and container workloads by scanning attached Amazon EBS volumes. You can set up automated GuardDuty scans, run on-demand scans, or use both capabilities. Standard usage cost for scanning Amazon EBS volume will apply. | May 13, 2025 | 
| [AWS IoT SiteWise](govcloud-iotsitewise.md) | AWS IoT SiteWise now support MQTT-enabled, V3 gateways in the AWS GovCloud (US-West) Region. | April 24, 2025 | 
| [Amazon Bedrock AgentCore](govcloud-bedrock-agentcore.md) | Amazon Bedrock AgentCore is now supported. | April 21, 2025 | 
| [AWS CloudTrail](govcloud-ct.md) | VPC endpoint policies for CloudTrail and Amazon VPC are now available. | April 17, 2025 | 
| [AWS CloudTrail](govcloud-ct.md) | VPC endpoint policies for CloudTrail and Amazon VPC are not available. | April 10, 2025 | 
| [Research and Engineering Studio on AWS](govcloud-res.md) | Research and Engineering Studio on AWS (RES) functionality introduced in release version 2025.03 is not available in AWS GovCloud (US-West). | March 20, 2025 | 
| [Amazon Aurora](govcloud-aurora.md) | Database Insights is now available. | March 18, 2025 | 
| [Amazon RDS](govcloud-rds.md) | Database Insights is now available. | March 18, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | Extended Threat Detection is now available in the AWS GovCloud (US). With no activation needed, it detects multi-stage attacks that span data sources, multiple types of AWS resources, and time, within an AWS account. When potential threats are detected, it generates an attack sequence finding. | March 13, 2025 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | Malware Protection for S3 is now available in the AWS GovCloud (US). It helps you detect potential presence of malware by scanning newly uploaded objects to your selected Amazon S3 buckets. | March 11, 2025 | 
| [AWS IoT SiteWise](govcloud-iotsitewise.md) | Metadata bulk import and export operations are not available in the AWS GovCloud (US-West) region. | January 24, 2025 | 
| [IAM Identity Center](govcloud-sso.md) |  IAM Identity Center now supports dual-stack (IPv4 and IPv6) endpoints. | January 12, 2025 | 
| [Amazon EC2 Image Builder](govcloud-ec2ib.md) |  Image Builder doesn’t support ISO disk file import. | January 9, 2025 | 
| [Amazon EKS](govcloud-eks.md) |  Amazon EKS Auto Mode and Amazon EKS Hybrid Nodes are not available | December 10, 2024 | 
| [Amazon EC2 Image Builder](govcloud-ec2ib.md) |  Image Builder doesn’t support AWS Marketplace software components. | December 1, 2024 | 
| [Amazon EKS](govcloud-eks.md) | Amazon Application Recovery Controller’s (ARC) Zonal Shift in Amazon EKS is now available in AWS GovCloud (US)  | November 19, 2024 | 
| [AWS Identity and Access Management](govcloud-iam.md) | Update AWS account root user differences. Some tasks that require the root user can be performed on member accounts in your organization with short-term privileged sessions. | November 14, 2024 | 
| [Amazon EC2 Image Builder](govcloud-ec2ib.md) |  Image Builder does not support macOS images, Dedicated Instances, or Dedicated Hosts. | October 22, 2024 | 
| [AWS Lambda](govcloud-lambda.md) |  Lambda SnapStart is now available in the AWS GovCloud (US-East) and AWS GovCloud (US-West) Regions. | September 26, 2024 | 
| [AWS Lambda](govcloud-lambda.md) | The Node.js 20 (`nodejs20.x`), Java 21 (`java21`), Python 3.12 (`python3.12`), Ruby 3.3 (`ruby3.3`), .NET 8 (`dotnet8`), and Amazon Linux 2023 (`provided.al2023`) runtimes are now available in the AWS GovCloud (US-East) and AWS GovCloud (US-West) Regions. | September 19, 2024 | 
| [Research and Engineering Studio on AWS](govcloud-res.md) |  AWS GovCloud (US-West) now supports the functionality introduced in release version 2024.08 of Research and Engineering Studio on AWS (RES). | September 3, 2024 | 
| [Research and Engineering Studio on AWS](govcloud-res.md) | Research and Engineering Studio on AWS (RES) functionality introduced in release version 2024.08 is not available in AWS GovCloud (US-West). | August 29, 2024 | 
| [Amazon EKS](govcloud-eks.md) |  Amazon EKS Pod Identities are now available in AWS GovCloud (US)  | August 14, 2024 | 
| [AWS Managed Services - Accelerate](govcloud-ams-acc.md) | Added Account Discovery information for AWS Managed Services - Accelerate. | August 7, 2024 | 
| [Amazon Kinesis Video Streams](govcloud-kinesisvideo.md) | Removed references to Amazon Kinesis Video Streams with WebRTC in the service description, as well as updated feature names for clarity. | July 30, 2024 | 
| [AWS Resilience Hub](govcloud-arh.md) | The assessment summary generated by large language models (LLMs) on Amazon Bedrock is not available in AWS GovCloud (US). | July 30, 2024 | 
| [AWS End User Messaging](govcloud-eum.md) | The SMS, MMS, voice (text to speech), and push features of Amazon Pinpoint are now called AWS End User Messaging. | July 24, 2024 | 
| [AWS End User Messaging](govcloud-pinp.md) | The SMS, MMS, voice (text to speech), and push features of Amazon Pinpoint are now called AWS End User Messaging. | July 24, 2024 | 
| [AWS Transform MGN](govcloud-mgn.md) | Third party post-launch actions are not available for AWS Transform MGN in AWS GovCloud (US). | July 8, 2024 | 
| [AWS CloudFormation](govcloud-cfn.md) | AWS CloudFormation Hooks is available in the AWS GovCloud (US) Region. | June 3, 2024 | 
| [Amazon Security Lake](govcloud-asl.md) |  Amazon Security Lake is now supported. | May 30, 2024 | 
| [Amazon Kinesis Video Streams](govcloud-kinesisvideo.md) | Amazon Kinesis Video Streams is now supported. | April 19, 2024 | 
| [AWS Management Console for the AWS GovCloud (US) Region](govcloud-console.md) | Unified search is now available on the AWS Management Console. | April 4, 2024 | 
| [IAM Identity Center](govcloud-sso.md) | Added guidance for customers who update the name or email address associated with their AWS account. | April 3, 2024 | 
| [AWS Signer](govcloud-Signer.md) | AWS Signer now supports all of its generally available CloudFormation resources in AWS GovCloud (US) Region. | March 28, 2024 | 
| [Amazon EKS](govcloud-eks.md) | The Mountpoint for Amazon S3 CSI driver isn’t available as an Amazon EKS add-on and self-managed installation isn’t officially supported. | March 25, 2024 | 
| [govcloud-importexport](govcloud-importexport.md) | Tape Gateway for Snowball Edge isn’t available. | March 18, 2024 | 
| [AWS Signer](govcloud-Signer.md) |  AWS Signer is now supported. | March 14, 2024 | 
| [Amazon EKS](govcloud-eks.md) |  Amazon EKS Extended Support for Kubernetes Versions is now available. | January 22, 2024 | 
| [Amazon EKS](govcloud-eks.md) |  Amazon EKS Upgrade insights are not available. | January 8, 2024 | 
| [Amazon EKS](govcloud-eks.md) |  Amazon EKS Pod Identities are not available. | December 26, 2023 | 
| [EC2 Image Builder](govcloud-ec2ib.md) | Update differences - Image lifecycle policies are not available. | December 12, 2023 | 
| [AWS Elastic Disaster Recovery](govcloud-drs.md) | AWS Elastic Disaster Recovery is now supported. | December 6, 2023 | 
| [AWS Transform MGN](govcloud-mgn.md) | App2Container Replatforming and Refactor Spaces are not available for AWS Transform MGN in AWS GovCloud (US). | December 6, 2023 | 
| [Amazon EKS](govcloud-eks.md) | Added missing statements that Amazon EKS Anywhere isn’t available. | December 4, 2023 | 
| [Research and Engineering Studio on AWS](govcloud-res.md) | Research and Engineering Studio on AWS (RES) is now supported in AWS GovCloud (US-West). | November 13, 2023 | 
| [AWS Trusted Advisor](govcloud-ta.md) |  AWS Trusted Advisor now supports checks from AWS Config. See AWS Trusted Advisor in AWS GovCloud (US). | October 26, 2023 | 
| [AWS Resilience Hub](govcloud-arh.md) |  AWS Resilience Hub is now supported. | October 18, 2023 | 
| [AWS Mainframe Modernization](govcloud-mainframe-modernization.md) | AWS Mainframe Modernization is now supported. | October 2, 2023 | 
| [AWS Lambda](govcloud-lambda.md) | The Python 3.11 (`python3.11`) runtime is now available in the AWS GovCloud (US-East) and AWS GovCloud (US-West) Regions. | September 28, 2023 | 
| [Red Hat OpenShift Service on AWS](govcloud-rosa.md) |  ROSA is now supported. | September 16, 2023 | 
| [Amazon GuardDuty](govcloud-guardduty.md) | Lambda Protection is now supported in AWS GovCloud (US) Regions. The service-linked role now includes AWS Lambda actions to retrieve information about your Lambda functions and tags ( `"lambda:GetFunctionConfiguration"` and `"lambda:ListTags"`)." | August 15, 2023 | 
| [Quick](govcloud-aqs.md) | Dashboard snapshot export API operations are not available in AWS GovCloud (US). | July 24, 2023 | 
| [Amazon Location Service](govcloud-geo.md) | Amazon Location Service is now supported. | July 17, 2023 | 
| [AWS SDK for SAP ABAP](govcloud-abapsdk.md) | AWS SDK for SAP ABAP is now supported. | June 30, 2023 | 
| [AWS Firewall Manager](govcloud-fms.md) |  AWS Firewall Manager now supports AWS Network Firewall and DNS Firewall policies. | June 8, 2023 | 
| [AWS Transform MGN](govcloud-mgn.md) |  MGN is now supported. | June 1, 2023 | 
| [Amazon Pinpoint](govcloud-pinp.md) | The In-App channel is not available in the AWS GovCloud (US-West) for Amazon Pinpoint. See [How Amazon Pinpoint differs for AWS GovCloud (US)](govcloud-pinp.md#govcloud-pinp-diffs)  | May 26, 2023 | 
| [Amazon WorkSpaces Applications](govcloud-appstream2.md) | Copying WorkSpaces Applications images between the AWS GovCloud (US) Regions is now supported. | May 17, 2023 | 
| [SageMaker AI](govcloud-sagemaker.md) | SageMaker Studio and SageMaker Studio notebooks are now supported. | May 15, 2023 | 
| [Amazon WorkSpaces](govcloud-workspaces.md) |  Amazon WorkSpaces is now supported in AWS GovCloud (US-East). | May 3, 2023 | 
| [Amazon Relational Database Service](govcloud-rds.md) |  Amazon RDS Proxy is now supported. | May 1, 2023 | 
| [Amazon Verified Permissions](govcloud-verifiedpermissions.md) | Amazon Verified Permissions is now supported. | April 28, 2023 | 
| [Amazon Managed Service for Prometheus](govcloud-amp.md) | Amazon Managed Service for Prometheus is now supported. | April 28, 2023 | 
| [Amazon Bedrock](govcloud-bedrock.md) | Amazon Bedrock is now supported in AWS GovCloud (US) Regions | April 28, 2023 | 
| [Amazon Application Recovery Controller (ARC)](govcloud-arc-zonal-shift.md) | Amazon Application Recovery Controller (ARC) is now supported. | April 28, 2023 | 
| [AWS Verified Access](govcloud-verified-access.md) | AWS Verified Access is now supported. | April 28, 2023 | 
| [WickrGov](govcloud-wickr.md) | AWS WickrGov is now supported in the AWS GovCloud (US-West) Region. | March 30, 2023 | 
| [AWS CloudFormation](govcloud-cfn.md) |  AWS CloudFormation now supports resource [AWS::Organizations::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-organizations-resourcepolicy.html). | March 27, 2023 | 
| [AWS IoT TwinMaker](govcloud-iot-twinmaker.md) |  AWS IoT TwinMaker is only supported in AWS GovCloud (US-West) Region. | March 25, 2023 | 
| [Enable Amazon EventBridge on buckets](govcloud-s3.md) | You can now enable EventBridge on Amazon S3 buckets to send events to Amazon EventBridge in the AWS GovCloud (US) Regions. | March 22, 2023 | 
| [AWS MDC](govcloud-mdc.md) | AWS Modular Data Center is now supported in AWS GovCloud (US-West). | February 13, 2023 | 
| [Amazon Inspector](govcloud-inspector2.md) | Amazon Inspector is now supported. | January 31, 2023 | 
| [Compute Optimizer](govcloud-compute-optimizer.md) | AWS Compute Optimizer is now supported. | January 25, 2023 | 
| [SageMaker AI](govcloud-sagemaker.md) |  Amazon SageMaker AI is now supported in AWS GovCloud (US-East). | January 25, 2023 | 
| [Amazon VPC](govcloud-vpc.md) |  Amazon VPC IP Address Manager is now supported in the AWS GovCloud (US) Region. | December 8, 2022 | 
| [AWS Organizations](govcloud-organizations.md) |  AWS Organizations now supports tag policies. | November 17, 2022 | 
| [Timestream](govcloud-timestream.md) | Amazon Timestream is now supported in AWS GovCloud (US-West). | November 16, 2022 | 
| [Amazon EventBridge](govcloud-eventbridge.md) | Additional content filtering options are now supported in the AWS GovCloud (US) Region. | November 14, 2022 | 
| [AWS Control Tower](govcloud-controltower.md) | AWS Control Tower is now supported. | October 19, 2022 | 
| [Amazon Chime SDK](govcloud-chime-sdk.md) | Amazon Chime SDK is now supported. | October 6, 2022 | 
| [Amazon Managed Blockchain](govcloud-amb.md) | Hyperledger Fabric on Amazon Managed Blockchain is now supported in the AWS GovCloud (US-West) Region. | September 7, 2022 | 
| [AWS WA Tool](govcloud-wellarchitected.md) | AWS Well-Architected Tool is now supported. | August 17, 2022 | 
| [Amazon Keyspaces](govcloud-keyspaces.md) | Amazon Keyspaces (for Apache Cassandra) is now supported. | August 4, 2022 | 
| [IAM Identity Center](govcloud-sso.md) |  AWS SSO is now IAM Identity Center. | July 26, 2022 | 
| [AWS Fault Injection Service](govcloud-fis.md) | AWS Fault Injection Service is now supported. | July 13, 2022 | 
| [CloudShell](govcloud-cloudshell.md) | AWS CloudShell is now supported. | June 29, 2022 | 
| [Amazon Transcribe](govcloud-tsc.md) | Streaming Transcription is now available in AWS GovCloud (US) Regions. | June 9, 2022 | 
| [AWS IoT SiteWise](govcloud-iotsitewise.md) | AWS IoT SiteWise endpoints now support FIPS 140-3. | April 20, 2022 | 
| [AWS Managed Services - Accelerate](govcloud-ams-acc.md) | AWS Managed Services - Accelerate is now supported. | February 9, 2022 | 
| [IAM Identity Center](govcloud-sso.md) |  AWS IAM Identity Center is now supported. | January 5, 2022 | 
| [S3 on Outposts](govcloud-s3-outposts.md) | Amazon S3 on Outposts is now supported. | December 22, 2021 | 
| [Amazon Kendra](govcloud-kendra.md) |  Amazon Kendra is now supported in AWS GovCloud (US-West). | October 14, 2021 | 
| [AWSCloud Control API](govcloud-cloudcontrolapi.md) | AWS Cloud Control API is now supported in the AWS GovCloud (US) Region. | September 30, 2021 | 
| [AWS IoT SiteWise](govcloud-iotsitewise.md) | AWS IoT SiteWise is now supported in the AWS GovCloud (US-West) Region. | September 29, 2021 | 
| [IAM Identity Center](govcloud-sso.md) |  AWS IAM Identity Center is now supported in the AWS GovCloud (US-West) Region. | September 22, 2021 | 
| [AWS Cloud Map](govcloud-cm.md) |  AWS Cloud Map is now supported in the AWS GovCloud (US) Region. | September 8, 2021 | 
| [AWS Network Firewall](govcloud-nf.md) |  AWS Network Firewall is now supported in the AWS GovCloud (US) Region. | June 24, 2021 | 
| [Amazon MQ](history.md) | Amazon MQ is now supported in the AWS GovCloud (US) Region. See [Amazon MQ](govcloud-mq.md). | June 16, 2021 | 
| [AWS Firewall Manager](history.md) | AWS Firewall Manager is now supported in the AWS GovCloud (US) Region. See [AWS Firewall Manager](govcloud-fms.md). | April 8, 2021 | 
| [AWS Service Quotas](history.md) | AWS Service Quotas is now supported in the AWS GovCloud (US) Region. See [Service Quotas](govcloud-servicequotas.md). | March 31, 2021 | 
| [Amazon Detective](history.md) | Amazon Detective is now supported in the AWS GovCloud (US) Region. See [Amazon Detective](govcloud-det.md). | March 24, 2021 | 
| [AWS AppConfig](history.md) | AWS AppConfig is now supported in the AWS GovCloud (US) Region. See [AWS AppConfig](govcloud-appc.md). | February 26, 2021 | 
| [Amazon Lex](history.md) | Amazon Lex is now supported in the AWS GovCloud (US) Region. See [Amazon Lex](govcloud-lex.md). | February 10, 2021 | 
| [Amazon Connect](history.md) | Amazon Connect is now supported in the AWS GovCloud (US) Region. See [Amazon Connect](govcloud-con.md). | February 9, 2021 | 
| [Amazon FSx](history.md) | Amazon FSx is now supported in the AWS GovCloud (US) Region. See [Amazon FSx](govcloud-fsx.md). | December 16, 2020 | 
| [AWS IoT Greengrass V2](history.md) | AWS IoT Greengrass V2 is now supported in the AWS GovCloud (US) Region. See [AWS IoT Greengrass V2](govcloud-iotgreengrassv2.md). | December 15, 2020 | 
| [AWS Lake Formation](history.md) | AWS Lake Formation is now supported in the AWS GovCloud (US) Region. See [AWS Lake Formation](govcloud-alf.md). | November 11, 2020 | 
| [Amazon EventBridge](history.md) | Amazon EventBridgeis now supported in the AWS GovCloud (US) Region. See [Amazon EventBridge](govcloud-eventbridge.md). | November 4, 2020 | 
| [Amazon QuickSight](history.md) | Amazon QuickSight is now supported in the AWS GovCloud (US) Region. See [Amazon QuickSight](govcloud-aqs.md). | October 28, 2020 | 
| [AWS Transfer Family](history.md) | AWS Transfer Family is now supported in the AWS GovCloud (US) Region. See [AWS Transfer Family](govcloud-tf.md). | September 30, 2020 | 
| [Amazon SQS](history.md) | Tagging Amazon SQS resources is now supported in all AWS GovCloud (US) Regions. See [Amazon SQS](govcloud-sqs.md). | September 15, 2020 | 
| [Amazon EBS direct APIs](history.md) | direct APIs is now supported in the AWS GovCloud (US) Region. See [Accessing the contents of an EBS snapshot.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-accessing-snapshot.html)  | September 15, 2020 | 
| [Amazon Textract](history.md) | Amazon Textract is now supported in the AWS GovCloud (US) Region. See [Amazon Textract](govcloud-txtrct.md). | August 19, 2020 | 
| [Amazon DocumentDB (with MongoDB compatibility)](history.md) | Amazon DocumentDB is now supported in the AWS GovCloud (US) Region. See [Amazon DocumentDB](govcloud-dcdb.md). | June 29, 2020 | 
| [Amazon Managed Service for Apache Flink](history.md) | Amazon Managed Service for Apache Flink is now supported in the AWS GovCloud (US) Region. See [Amazon Kinesis Data Analytics](govcloud-aka.md). | June 24, 2020 | 
| [AWS Backup](history.md) | AWS Backup is now supported in the AWS GovCloud (US) Region. See [AWS Backup](govcloud-bkp.md). | June 24, 2020 | 
| [Amazon EKS](history.md) | Amazon EKS is now supported in the AWS GovCloud (US) Region. See [Amazon EKS](govcloud-eks.md). | May 13, 2020 | 
| [Amazon Cognito](history.md) | Amazon Cognito is now supported in the AWS GovCloud (US) Region. See [Amazon Cognito](govcloud-cog.md). | May 13, 2020 | 
| [Amazon Comprehend Medical](history.md) | Amazon Comprehend Medical is now supported in the AWS GovCloud (US) Region. See [Amazon Comprehend Medical](govcloud-cmpm.md). | May 8, 2020 | 
| [Amazon MSK](history.md) | Amazon MSK is now supported in the AWS GovCloud (US) Region. See [Amazon MSK](govcloud-msk.md). | May 6, 2020 | 
| [Amazon SES](history.md) | Amazon SES is now supported in the AWS GovCloud (US) Region. See [Amazon SES](govcloud-ses.md). | April 30, 2020 | 
| [Amazon Pinpoint](history.md) | Amazon Pinpoint is now supported in the AWS GovCloud (US) Region. See [Amazon Pinpoint](govcloud-pinp.md). | April 30, 2020 | 
| [AWS Security Hub](history.md) | AWS Security Hub is now supported in the AWS GovCloud (US) Region. See [AWS Security Hub](govcloud-ash.md). | April 22, 2020 | 
| [AWS CodePipeline](history.md) | AWS CodePipeline is now supported in the AWS GovCloud (US) Region. See [AWS CodePipeline](govcloud-acp.md). | April 8, 2020 | 
| [AWS Outposts](history.md) | AWS Outposts is now supported in the AWS GovCloud (US) Regions. See [AWS Outposts](govcloud-outposts.md). | March 25, 2020 | 
| [AWS X-Ray](history.md) | AWS X-Ray is now supported in the AWS GovCloud (US) Regions. See [AWS X-Ray](govcloud-xray.md). | February 19, 2020 | 
| [AWS Batch](history.md) | AWS Batch is now supported in the AWS GovCloud (US) Regions. See [AWS Batch](govcloud-batch.md). | January 29, 2020 | 
| [Amazon S3](history.md) | Access points for S3 buckets. Customers can attach additional access-points to both existing and new buckets. See [Amazon S3](govcloud-s3.md). | December 3, 2019 | 
| [Amazon EC2 Image Builder](history.md) | Amazon EC2 Image Builder is now supported in the AWS GovCloud (US-East) and AWS GovCloud (US-West) Regions. See [EC2 Image Builder](govcloud-ec2ib.md). | December 3, 2019 | 
| [AWS DataSync](history.md) | AWS DataSync is now supported in the AWS GovCloud (US-East) Region. See [AWS DataSync](govcloud-dsy.md). | November 20, 2019 | 
| [Amazon AppStream 2.0](history.md) | Amazon AppStream 2.0 is now supported in the AWS GovCloud (US-West) Region. See [Amazon AppStream 2.0](govcloud-appstream2.md). | October 9, 2019 | 
| [AWS Artifact](history.md) | AWS Artifact is now supported in the AWS GovCloud (US-West) Region. See [AWS Artifact](govcloud-artifact.md). | October 9, 2019 | 
| [AWS Resource Groups](history.md) | AWS Resource Groups is now supported in the AWS GovCloud (US) Region. See [AWS Resource Groups](govcloud-arg.md). | September 25, 2019 | 
| [AWS RAM](history.md) | AWS RAM is now supported in the AWS GovCloud (US-East) Region. See [AWS Resource Access Manager](govcloud-ram.md). | August 28, 2019 | 
| [Amazon Neptune](history.md) | Amazon Neptune is now supported in the AWS GovCloud (US) Region. See [Amazon Neptune](govcloud-neptune.md). | August 14, 2019 | 
| [AWS Health](history.md) | AWS Health is now supported in the AWS GovCloud US. See [AWS Health](govcloud-health.md). | August 7, 2019 | 
| [Amazon Data Firehose](history.md) | Amazon Data Firehose is now supported in the AWS GovCloud (US-East) Region. See [Amazon Data Firehose](govcloud-kinesisfirehose.md). | June 26, 2019 | 
| [AWS IoT Greengrass](history.md) | AWS IoT Greengrass is now supported in the AWS GovCloud (US-West) Region. See [AWS IoT Greengrass](govcloud-iotgreengrass.md). | June 26, 2019 | 
| [AWS Fargate](history.md) | AWS Fargate is now supported in the AWS GovCloud (US) Regions. See [AWS Fargate](govcloud-fargate.md). | June 24, 2019 | 
| [AWS Serverless Application Repository](history.md) | AWS Serverless Application Repository is now supported in the AWS GovCloud (US-West) Region. See [AWS Serverless Application Repository](govcloud-sar.md). | June 11, 2019 | 
| [AWS Secrets Manager](history.md) | AWS Secrets Manager is now supported in the AWS GovCloud (US-West) Region. See [AWS Secrets Manager](govcloud-asm.md). | June 11, 2019 | 
| [AWS DataSync](history.md) | AWS DataSync is now supported in the AWS GovCloud (US-West) Region. See [AWS DataSync](govcloud-dsy.md). | June 11, 2019 | 
| [AWS CodeBuild](history.md) | AWS CodeBuild is now supported in the AWS GovCloud (US-West) Region. See [AWS CodeBuild](govcloud-acb.md). | June 11, 2019 | 
| [Amazon Route 53](history.md) | Amazon Route 53 is now supported in the AWS GovCloud (US-West) Region. See [Amazon Route 53](govcloud-r53.md). | May 29, 2019 | 
| [Amazon Athena](history.md) | Amazon Athena is now supported in the AWS GovCloud (US) Regions. See [Amazon Athena](govcloud-athena.md). | May 13, 2019 | 
| [AWS Trusted Advisor](history.md) | AWS Trusted Advisor is now supported in the AWS GovCloud (US-West) Region | May 1, 2019 | 
| [AWS RAM](history.md) | AWS RAM is now supported in the AWS GovCloud (US-West) Region | April 25, 2019 | 
| [AWS Organizations](history.md) | AWS Organizations is now supported in the AWS GovCloud (US-West) Region. | April 18, 2019 | 
| [AWS CodeCommit](history.md) | AWS CodeCommit is now supported in the AWS GovCloud (US-West) Region. | April 17, 2019 | 
| [AWS Service Catalog](history.md) | AWS Service Catalog is now supported in the AWS GovCloud (US-West) Region. | March 20, 2019 | 
| [Amazon Comprehend](history.md) | Amazon Comprehend is now supported in the AWS GovCloud (US-West) Region. | March 13, 2019 | 
| [AWS WAF](history.md) | AWS WAF is now supported in the AWS GovCloud (US-West) Region. See [AWS WAF](govcloud-waf.md). | March 13, 2019 | 
| [Updated the guide for the re-merge](history.md) | Updated all the references from a single govCloud Region to multi-regions for GovCloud | February 6, 2019 | 
| [Amazon Athena](history.md) | Amazon Athena is now supported in the AWS GovCloud (US-West) Region. | February 6, 2019 | 
| [AWS Glue](history.md) | AWS Glue is now supported in the AWS GovCloud (US-West) Region. See [AWS Glue](govcloud-glue.md). | February 6, 2019 | 
| [AWS IoT Device Defender](history.md) | AWS IoT Device Defender is now supported in the AWS GovCloud (US) Region. See [AWS IoT Device Defender](govcloud-IotDevDefender.md). | November 14, 2018 | 