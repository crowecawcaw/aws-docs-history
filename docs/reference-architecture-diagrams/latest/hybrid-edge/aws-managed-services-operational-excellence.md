

# AWS Managed Services (AMS) for operational excellence

Publication date: **September 20, 2022 ([Diagram history](diagram-history.md))**

This series of six diagrams shows how [AWS Managed Services](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/what-is-acc.html) (AMS) provides helpdesk, proactive monitoring, security operations, logging, patching, and backup in an AWS environment. The AMS team validated these diagrams for technical accuracy on September 20, 2022.

## Helpdesk
<a name="ams-helpdesk"></a>

AMS provides 24x7 helpdesk support for your AWS environment. AMS reduces your operational work by handling incidents, service requests, and problem management for all AWS services.

![AMS helpdesk with ITSM integration, AWS Support cases, incident management, and 24x7 operations support.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hybrid-edge/images/aws-managed-services-operational-excellence-1.png)


The following steps describe the architecture:

1. The information technology service management (ITSM) team owns most of the helpdesk capability. This team defines policies, provides guidelines and service-level agreement requirements, and implements operational integration and ITSM tooling.

1. You or your partners can rely on the AMS helpdesk 24x7 for incidents at the OS, infrastructure, and security levels. Your staff can then focus on other work.

1. You and your partners are responsible for ITSM tooling and its integration with the AWS ticketing system. With AMS, you can integrate by using the [AWS Support](https://docs.aws.amazon.com/awssupport/latest/user/getting-started.html) API or [AWS Service Management Connector](https://docs.aws.amazon.com/smc/latest/ag/overview.html) (for ServiceNow or Jira Service Management). Service Management Connector is no longer available to new customers, and its support ends on March 31, 2027. For more information, see [AWS Service Management Connector end of support](https://docs.aws.amazon.com/smc/latest/ag/smc-end-of-support.html).

1. When you or your partners open incidents and service requests, they appear in the AWS Support Center Console. AMS then provides updates and resolutions.

1. The AMS service account receives events from AMS proactive monitoring and AMS security guardrails. AMS automation raises incidents, starts remediations, and updates you through the Support Center Console.

1. AMS acts as a single interface for all incidents related to AWS. The AMS operations team monitors your environments 24x7 and provides email, phone, and chat support. Dedicated AMS security engineers support this team.

## Proactive monitoring
<a name="ams-proactive-monitoring"></a>

AMS improves observability with metrics, alarms, and automated response. AMS owns AWS infrastructure and OS monitoring, alerting, and restoration.

![AMS proactive monitoring with Amazon CloudWatch, AWS Config, and Amazon GuardDuty events routed to AMS automation.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hybrid-edge/images/aws-managed-services-operational-excellence-2.png)


The following steps describe the architecture:

1. Architecture and governance teams define high-level policies, requirements, and tooling. Your application and operations teams follow the guidelines and make sure that monitoring is in place.

1. AMS monitors the resources in your application VPC, such as [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) instances, the OS, [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) databases, and load balancers. As part of account onboarding, AMS sets up [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html), and [Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) to monitor at the OS, infrastructure, and account levels.

1. AMS deploys CloudWatch alarms, rules, and dashboards as baseline monitoring. This baseline covers the OS and AWS services such as Amazon EC2, Amazon RDS, [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html), [AWS Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html), and [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html).

1. AMS implements and monitors many custom AWS Config rules. These rules cover PCI, NIST, CIS, and HIPAA compliance standards.

1. AMS implements threat monitoring by using GuardDuty. This service uses more than 100 guardrails to monitor Amazon EC2, [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html), and [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html).

1. With AMS, you can use the AMS console and Alarm Manager, a tool that AMS curates, to create custom CloudWatch alarms or change AMS monitoring thresholds.

1. Monitoring events from CloudWatch, GuardDuty, and AWS Config flow through [Amazon Simple Notification Service](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) (Amazon SNS) and [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html) to the AMS service account. AMS automation built on [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) Express Workflows investigates alarms, reduces noise, manages cases, aggregates and reports events, and runs remediation.

1. AMS uses [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) to create incidents automatically and to run remediation in your accounts.

## Security operations
<a name="ams-security-operations"></a>

AMS accelerates security and compliance in an AWS environment. As part of account onboarding, AMS enables many security guardrails that monitor and secure your environment.

![AMS security operations with Amazon GuardDuty, AWS Config, AWS CloudTrail, Amazon Macie, and AWS Security Hub CSPM.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hybrid-edge/images/aws-managed-services-operational-excellence-3.png)


The following steps describe the architecture:

1. Security and governance teams define high-level policies, requirements, and tooling. Your application and operations teams follow the guidelines to implement security best practices.

1. As part of account onboarding, AMS enables essential AWS services and logs to achieve the security posture that you want at the OS, infrastructure, and account levels.

1. AMS uses GuardDuty to continuously monitor threats and potentially malicious activity. AMS also implements custom AWS Config rules for PCI, NIST, CIS, and HIPAA compliance. Optionally, AMS can monitor for sensitive data by using [Amazon Macie](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html).

1. All threat findings and noncompliant resources that AWS Config rules detect generate monitoring events. These events go into an AMS internal service account for investigation, noise reduction, and remediation.

1. AMS uses Systems Manager to create and remediate incidents. AMS also helps restore services and data by using [AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html).

1. You can collect and ingest security events from multiple third-party security tools and monitor them by using [AWS Security Hub CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html).

## Logging
<a name="ams-logging"></a>

AMS provides centralized observability with logging and tracing. AMS enables and aggregates multiple logs as part of account onboarding.

![AMS centralized logging from AWS CloudTrail, Amazon CloudWatch Logs, and VPC Flow Logs to Amazon OpenSearch Service.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hybrid-edge/images/aws-managed-services-operational-excellence-4.png)


The following steps describe the architecture:

1. The security and governance teams own most of the logging capability. These teams define policies and provide guidelines, requirements, and tooling.

1. Architecture and DevOps teams follow the guidelines and make sure that they enable logging at the application, OS, and infrastructure (API, firewall, and network) levels.

1. AMS improves the logging posture by enabling five of six essential log types. As part of account onboarding, AMS enables API logs through [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html), OS and application logs through the CloudWatch agent, and network logs through [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html).

1. All essential logs are available locally in CloudWatch Logs for log search, alerting, and troubleshooting through built-in [CloudWatch Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html). You can choose the retention period for local logs.

1. AMS further improves the logging posture by enabling local events from more than 200 AWS Config rules and GuardDuty findings as part of onboarding. The AMS operations team monitors these findings 24x7 and remediates them as needed.

1. With help from AMS operations, you can aggregate all security-related events into a centralized security account for GuardDuty, AWS Config, or Security Hub CSPM.

1. Use EventBridge and local CloudWatch log groups to push consolidated event logs to a centralized logging account.

1. Use [Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html) to collect, filter, and transform log and event streams. Deliver them to [Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html) or a third-party tool for operational alerting, reporting, and dashboards.

## Patching
<a name="ams-patching"></a>

AMS provides cross-account centralized patching. AMS is fully responsible for OS patching, notifications, rollback, and reporting.

![AMS OS patching with AWS Systems Manager automation, AWS Config rules, Amazon CloudWatch monitoring, and patch reports.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hybrid-edge/images/aws-managed-services-operational-excellence-5.png)


The following steps describe the architecture:

1. The security and governance teams own most of the patching capability. These teams define policies and provide guidelines and requirements.

1. Your application and DevOps teams follow the guidelines to make sure that patching happens regularly at the application and OS levels. Your application teams are responsible for defining patch windows and for post-patch application testing.

1. AMS sets up patch automation as part of AWS account onboarding. You use tags to define patch groups by environment, tier, and application.

1. AMS uses Systems Manager to perform OS patching. AMS works with you to set up patch baselines and patch maintenance windows by using Systems Manager automation documents (runbooks) that AMS provides.

1. With AMS, you get daily patch coverage reporting by account, patch group, and patch. You can download reports from the AMS console.

1. AMS implements patch alerting and monitoring by using AWS Config rules and CloudWatch.

1. The AMS internal service account runs patch orchestration and automation. EventBridge receives all patch-related events from Systems Manager. These events start pre-patch and post-patch notifications, pre-patch backup, OS patch updates, patch failure remediations, and patch inventory.

## Backup
<a name="ams-backup"></a>

AMS manages data availability and continuity. AMS is fully responsible for backup monitoring, alerting, restoration, and reporting.

![AMS backup with AWS Backup plans and vaults, AWS Config rules, Amazon CloudWatch monitoring, and backup reports.](https://docs.aws.amazon.com/reference-architecture-diagrams/latest/hybrid-edge/images/aws-managed-services-operational-excellence-6.png)


The following steps describe the architecture:

1. The architecture and governance teams own most of the backup capability. These teams define policies and provide guidelines and requirements.

1. Your application and DevOps teams follow the guidelines and make sure that backups run regularly at the application and OS levels. Your application teams are responsible for defining backup windows, backup plans, and disaster recovery testing.

1. AMS uses AWS Backup to back up and restore all AWS services that AMS supports. AMS sets up backup automation and vaults as part of AWS account onboarding.

1. AMS offers multiple backup plans to suit different needs. You use tags to set up custom backup plans or vaults by environment, tier, recovery point objective, and application.

1. With AMS, you get daily backup coverage reporting by account, backup plan, and resource. You can view and export backup reports through the AMS console.

1. AMS implements backup alerting and monitoring by using AWS Config rules and CloudWatch.

1. The AMS internal service account runs backup orchestration and automation. EventBridge receives all backup-related events to perform backup deployment, monitoring, alerting, reporting, and failure remediations.

## Deploy the architecture
<a name="ams-deploy"></a>

AMS deploys and manages this architecture on your behalf as part of the AMS operations plan. You don't need to deploy [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) templates or write custom code. To get started, see [What is AMS Accelerate?](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/what-is-acc.html) and [Getting started with AMS Accelerate](https://docs.aws.amazon.com/managedservices/latest/accelerate-guide/getting-started-acc.html) in the *AMS Accelerate User Guide*.

## Further reading
<a name="ams-further-reading"></a>

For additional information, see the following resources:
+  [AWS Architecture Icons](https://aws.amazon.com/architecture/icons) 
+  [AWS Architecture Center](https://aws.amazon.com/architecture/) 
+  [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected) 
+  [AWS Managed Services](https://aws.amazon.com/managed-services/) 