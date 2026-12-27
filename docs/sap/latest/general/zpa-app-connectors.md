

# Deploy Zscaler Private Access (ZPA) App Connectors for SAP

Zscaler Private Access (ZPA) gives SAP users access to SAP applications based on their identity, without a VPN. The SAP applications are not exposed to the internet, and users do not join the SAP network. This guide details the AWS reference implementation for deploying a highly available fleet of ZPA App Connectors using the AWS Cloud Development Kit (AWS CDK).

This guide covers the AWS part of a Zscaler deployment. For Zscaler portal actions and requirements, it directs you to the relevant section of the [Zscaler and AWS Deployment Guide](https://help.zscaler.com/zscaler-technology-partners/zscaler-and-aws-deployment-guide) on the Zscaler Help portal. Use the Zscaler guide as the source of truth for Zscaler configuration.

## Overview
<a name="_overview"></a>

A ZPA App Connector is a virtual appliance that carries traffic between the private SAP applications and the Zscaler Zero Trust Exchange. SAP users run the Zscaler Client Connector, which connects them to the Zscaler cloud. The Zscaler cloud sends each session to the nearest healthy App Connector. The App Connector makes outbound connections only. Users never connect to an SAP host directly, and nothing on AWS accepts inbound connections from them.

Three properties of an App Connector shape the AWS design:
+  **Outbound only.** App Connectors start every connection, so the connector security group has no inbound rules.
+  **Cloud enrollment.** At first boot, each connector enrolls with the Zscaler cloud with a provisioning key that you create in the ZPA Admin Portal.
+  **Horizontal scale.** You run two or more connectors across two Availability Zones. If one instance or Availability Zone fails, users keep access.

The reference implementation deploys the connectors in their own Amazon Virtual Private Cloud (Amazon VPC), the connector VPC. The connector VPC reaches the SAP VPC through AWS Transit Gateway or VPC peering. With RISE with SAP, the SAP VPC is the SAP managed VPC. For more information, see [Connecting to RISE from your AWS account](rise-accounts.md).

## Architecture and resources
<a name="_architecture_and_resources"></a>

The AWS CDK app deploys one stack that you tailor with parameters. The stack builds the connector fleet and the automation that keeps it patched, current, and monitored. It creates the following resources:
+ An Amazon EC2 Auto Scaling group of App Connectors across two private subnets in two Availability Zones. The connectors launch from the Zscaler App Connector Amazon Machine Image (AMI) in AWS Marketplace. They have no public IP addresses, and they require Instance Metadata Service Version 2 ([IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)). IMDSv2 protects the instance metadata service with session tokens, which reduces the risk of credential theft.
+ An outbound-only security group that allows TCP 443 to the Zscaler cloud.
+ An AWS Secrets Manager secret for the provisioning key, encrypted with a customer managed AWS Key Management Service (AWS KMS) key.
+ An AWS Systems Manager Maintenance Window that patches the connectors one at a time. The stack also creates a patch baseline that approves security and bugfix patches on release.
+ A daily Systems Manager scan, at 07:00 UTC, that reports missing patches in patch compliance.
+ An AWS Lambda function that Amazon EventBridge runs weekly to move the fleet to the newest Zscaler AMI.
+ Amazon CloudWatch logs, metrics, and alarms, with notifications through an Amazon Simple Notification Service (Amazon SNS) topic.

Each connector runs a boot sequence from its launch template user data. The boot sequence stops the connector from starting until the provisioning key is in place. The connector never starts an interactive enrollment. It checks that the instance runs the Zscaler image published in AWS Marketplace. It verifies the AWS Systems Manager agent and CloudWatch agent packages against AWS public keys before it installs them. Then it reads the provisioning key from Secrets Manager and starts the connector, which enrolls with the Zscaler cloud.

If an image or agent check fails, or the key is missing, the connector shuts down without starting. Amazon EC2 Auto Scaling then replaces it.

The App Connectors run in private subnets in two Availability Zones. They reach the internet through NAT gateways or a centralized egress VPC, and they reach the SAP VPC through AWS Transit Gateway or VPC peering. The following figure shows the end-to-end path: SAP users reach the Zscaler Zero Trust Exchange through Zscaler Client Connector, the exchange routes each session to an App Connector, a NAT gateway in each Availability Zone carries outbound enrollment traffic, and AWS Transit Gateway or VPC peering reaches the SAP VPC. An Amazon Route 53 Resolver outbound endpoint resolves the SAP host names.

Figure 1: ZPA App Connector deployment for SAP on AWS 

![Architecture diagram of ZPA App Connectors connecting SAP users to SAP systems through Zscaler.](https://docs.aws.amazon.com/sap/latest/general/images/sap-zpa-connector-deployment-architecture.png)


In Figure 1, SAP users connect through Zscaler Client Connector to the Zscaler Zero Trust Exchange, which routes each session to an App Connector. The App Connectors run in an Auto Scaling group, in private subnets in two Availability Zones. They connect outbound on TCP 443 through a NAT gateway in each Availability Zone to enroll and to hold their tunnels to the Zscaler cloud. They reach the SAP VPC through AWS Transit Gateway or VPC peering, on the SAP ports and DNS rules that you add. At boot, each connector reads the provisioning key from Secrets Manager. The connectors send logs and metrics to CloudWatch, and Systems Manager handles administrator sessions and patching. Each week, a Lambda function checks for a newer Zscaler AMI and starts a rolling refresh.

The following figure shows the stack resources and the automation around the fleet. It shows four flows: the AWS CDK stack builds the Auto Scaling group that launches the App Connectors from a launch template and the Zscaler AMI; AWS Secrets Manager holds the provisioning key and an AWS KMS key encrypts it; Amazon CloudWatch collects logs and metrics and sends alarm email through an Amazon Simple Notification Service (Amazon SNS) topic; and an Amazon EventBridge rule runs an AWS Lambda function that updates the AMI, with an Amazon Simple Queue Service (Amazon SQS) dead-letter queue for failures and an AWS Systems Manager Maintenance Window that patches one connector at a time.

Figure 2: ZPA App Connector stack components and operations

![Architecture diagram of the ZPA App Connector stack: an Auto Scaling group of App Connectors, a Secrets Manager secret encrypted by a KMS key, CloudWatch and SNS monitoring, an EventBridge and Lambda AMI updater with an SQS dead-letter queue, and Systems Manager patching with Session Manager access.](https://docs.aws.amazon.com/sap/latest/general/images/sap-zpa-connector-operations.png)


Figure 2 shows the resources that the stack creates, and how they keep the fleet current. All resources are in one AWS Region. Only the operators are outside it. The Auto Scaling group launches the App Connectors from the Zscaler AMI from AWS Marketplace. The launch template requires IMDSv2 and encrypts the volumes. Each App Connector reads the provisioning key from Secrets Manager at boot. By default, one customer managed AWS KMS key encrypts the secret, the connector volumes, the log group, the alarm topic, and the dead-letter queue. The App Connectors send logs and metrics to CloudWatch. CloudWatch runs the alarms, which send email through the Amazon SNS topic.

Each week, an EventBridge rule runs the Lambda AMI updater. The updater runs in the connector subnets. It creates a new launch template version. When the `amiUpdaterInstanceRefresh` setting is on, the updater also starts an instance refresh of the Auto Scaling group. Failed runs are sent to the Amazon SQS dead-letter queue.

The patch baseline sets the rules for both the weekly install and the daily scan. By default, it approves security and bugfix patches on release. The Maintenance Window installs the patches on every connector, one at a time. The daily scan reports missing patches for all connectors. Operators reach the connectors through Session Manager, with no inbound port.

The two App Connectors in the figure are examples. Each arrow applies to every connector in the Auto Scaling group. The patching, AMI updater, and alarm parts are optional settings of the stack.

## Prerequisites
<a name="_prerequisites_2"></a>

The stack deploys into an existing network. Before you deploy, put the following in place:
+  **A connector VPC** with DNS support and DNS hostnames turned on, and two private subnets in different Availability Zones. Each connector uses one IP address. For a new connector VPC, use a /28 private subnet in each Availability Zone for the default fleet of up to four connectors. In an existing subnet, make sure each subnet has at least five free IP addresses for the default fleet of up to four connectors: one for each connector, and one more for an instance refresh. A /28 subnet has 11 usable addresses, because AWS reserves 5.
+  **Outbound internet access** from each private subnet on TCP 443. Use a regional NAT gateway, a zonal NAT gateway in each Availability Zone, or a centralized egress VPC through Transit Gateway.
+  **Routes to the SAP VPC** through Transit Gateway or VPC peering, with return routes. With RISE with SAP, VPC peering needs approval from SAP first. For more information, see [Amazon VPC peering](rise-connection-peering.md).
+  **An AWS Marketplace subscription** to the Zscaler ZPA App Connector. You accept it once in each account, on the console, from the [Zscaler Private Access listing in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-cvvqe5hxw2bku). The listing is bring your own license (BYOL), so AWS Marketplace does not charge for the software. You buy the ZPA license from Zscaler. Zscaler owns and publishes the image, and AWS Marketplace hosts it, so the image owner shows as `aws-marketplace`.
+  **ZPA Admin Portal objects:** an App Connector group dedicated to this fleet, and a provisioning key for that group. Set the group location to the AWS Region. For the portal steps, see [Configure ZPA](#zpa-configure).

The workstation needs Node.js 22 or later and the AWS Command Line Interface (AWS CLI) version 2, with credentials for the target account. You also need permission to use the AWS CDK bootstrap roles. The repository includes read-only precheck scripts for Linux, macOS, and Windows that verify these prerequisites.

## Deployment
<a name="_deployment"></a>

You configure the ZPA Admin Portal, deploy the stack on AWS, then complete the ZPA tasks that need the running connectors.

### Configure ZPA
<a name="zpa-configure"></a>

The stack builds and runs the connectors on AWS. You configure ZPA itself in the ZPA Admin Portal. For the portal steps and requirements, use the [Zscaler and AWS Deployment Guide](https://help.zscaler.com/zscaler-technology-partners/zscaler-and-aws-deployment-guide) as the source of truth.

Complete the following steps in the ZPA Admin Portal before you deploy. For details, see **Configure App Connectors in ZPA Admin Portal** in the Zscaler guide.

1. Choose **Configuration & Control**, **Private Infrastructure**, **App Connectors**, then choose **Add**.

1. Create an App Connector group for this fleet only. Set it to **Enabled**, and set **App Connector Location** to the AWS Region that you deploy to.

1. Create a provisioning key for the group. Size its reuse limit for the connectors that the tenant retains, not for the fleet size.

1. Copy the key to a secure place. You store it in the Secrets Manager secret after the stack deploys.

Skip the **Deploy App Connectors in AWS ** section of the Zscaler guide. That section launches a connector from the Amazon EC2 console. It uses SSH access and a key file that you write by hand. The stack replaces those steps. The Auto Scaling group launches the connectors, and each connector reads its key from Secrets Manager at boot. The guide also allows outbound TCP 80, and the stack allows outbound TCP 443 only.

### AWS deployment
<a name="zpa-aws-deployment"></a>

You deploy the stack with the AWS CDK. The stack takes parameters, which you set in `cdk.json` or pass on the command line, so you tailor each fleet without changing code. A configuration loader checks the parameters before it deploys anything. The following parameters are required:
+  `account` and `region`: The target AWS account and Region.
+  `vpcId`: The connector VPC.
+  `privateSubnetIds`: Exactly two private subnets, in different Availability Zones.
+  `alarmEmail`: The email address that receives alarm notifications.

The remaining parameters are optional and fall into three groups:
+  **Capacity:** `minCapacity`, `maxCapacity`, `desiredCapacity`, `instanceType`, and `volumeSizeGiB`. The defaults are a fleet of 2 to 4 `m5a.large` connectors, the Zscaler production recommendation.
+  **Security and encryption:** `secretName`, `encryptionKeyType`, and `zpaProductCode`. By default, one customer managed key encrypts the secret, the root volumes, the log group, the alarm topic, and the dead-letter queue.
+  **Operations:** `enablePatching`, `patchGroup`, `patchWindowCron`, `enableAmiUpdater`, `amiUpdaterInstanceRefresh`, `amiUpdaterCron`, and `enableAlarms`. Set `patchWindowCron` to a window outside peak SAP usage.

After the stack deploys, complete the following steps:

1. Store the provisioning key from the ZPA Admin Portal in the Secrets Manager secret, then refresh the fleet. The stack creates the secret with a placeholder value. Until you add the key, each new connector shuts down without starting, and Amazon EC2 Auto Scaling replaces it.

1. Add outbound security group rules for the SAP ports and the SAP VPC CIDR range. The App Connector opens each session to the SAP application, so without these rules the application is unreachable even though enrollment succeeds. Allow only the ports that the ZPA application segments use. The following table lists common SAP ports, where the last two digits of each range are the SAP instance number.


<table>
<thead>
  <tr><th>SAP component</th><th>Port or range</th></tr>
</thead>
<tbody>
  <tr><td>Dispatcher</td><td>3200 to 3299</td></tr>
  <tr><td>Gateway</td><td>3300 to 3399</td></tr>
  <tr><td>Message server</td><td>3600 to 3699</td></tr>
  <tr><td>HTTPS</td><td>44300 to 44399</td></tr>
</tbody>
</table>


1. If the connector VPC uses your own DNS servers instead of the Amazon-provided DNS server, add outbound UDP and TCP 53 rules to those servers.

1. To define application segments for the SAP hosts in the ZPA Admin Portal, see [Post AWS deployment tasks](#zpa-configure-after-you-deploy).

For the deployment steps, the precheck scripts, and the complete parameter reference, see [Guidance for deploying Zscaler with SAP on AWS on the GitHub website](https://github.com/aws-for-sap/Guidance-for-deploying-Zscaler-with-SAP-on-AWS).

### Post AWS deployment tasks
<a name="zpa-configure-after-you-deploy"></a>

When the connectors show as connected, complete the following steps in the ZPA Admin Portal. For details, see **Creating Workload Application Segments and Adjusting Policy** in the Zscaler guide.

1. (Optional) Create a discovery application segment with a wildcard domain, such as `*.example.internal`. It shows which applications users reach, without restricting access.

1. Create application segments for the SAP host names and ports that use the App Connector group for this fleet. Use fully qualified domain names instead of IP addresses where you can.

1. Create access policies that allow each segment only to the users and groups that need it. Start with the most sensitive systems, then remove broad discovery segments.

SAP end users connect through Zscaler Client Connector on their devices. For setup, see **Zscaler Client Connector for Users** in the Zscaler guide.

## Cost
<a name="_cost"></a>

The cost of the fleet depends on the Region, the number and size of the connectors, and the traffic. The main cost drivers are:
+ The Amazon Elastic Compute Cloud (Amazon EC2) connector instances, which make up most of the cost. See [Amazon EC2 pricing](https://aws.amazon.com/ec2/pricing/).
+ The NAT gateways for outbound traffic, charged per hour and per gigabyte processed. See [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/).
+ The Amazon Elastic Block Store (Amazon EBS) root volumes. See [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/).
+ Amazon CloudWatch logs, metrics, and alarms. See [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/).
+  AWS Secrets Manager, AWS KMS, and the AWS Lambda AMI updater, which add a small monthly amount. See [AWS Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/), [AWS KMS pricing](https://aws.amazon.com/kms/pricing/), and [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/).

 AWS Transit Gateway and cross-VPC data transfer are charged separately. See [AWS Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/). Zscaler ZPA licensing is separate and is not an AWS charge. For an estimate for your Region and fleet, use the [AWS Pricing Calculator](https://calculator.aws/).

To manage cost:
+ Run the minimum of two connectors where the session volume allows. Each connector that you remove reduces the Amazon EC2 and Amazon EBS cost.
+ Share an existing centralized egress VPC instead of adding NAT gateways to the connector VPC.

## Security
<a name="_security"></a>

The reference implementation includes the following security controls:
+  **No inbound access:** The connector security group has no inbound rules. Administrators use Session Manager, with no SSH key, bastion host, or inbound port.
+  **Restricted outbound access:** The stack allows only outbound TCP 443, to the Zscaler cloud. You add the SAP and DNS rules for known CIDR ranges.
+  **Image provenance:** The stack selects only the Zscaler image published in AWS Marketplace. It checks the image again before each AMI update, and each connector checks its own image at boot.
+  **Signed agent packages:** Each connector verifies the AWS Systems Manager agent and CloudWatch agent packages against AWS public keys before it installs them.
+  **Secret handling:** The provisioning key is held only in Secrets Manager, never in code or AWS CloudFormation state. The connector role can read only that secret.
+  **Encryption:** One customer managed key with automatic rotation encrypts the secret, the root volumes, the log group, the alarm topic, and the dead-letter queue. The key policy limits CloudWatch alarm access to alarms in your account. All traffic to the Zscaler cloud uses TLS.
+  **Scoped automation:** The AMI updater can change only the launch template and Auto Scaling group for this stack. It can launch instances only through that launch template and only from an AWS Marketplace image.
+  **Security checks:** Every synth runs the cdk-nag AWS Solutions rule pack, and each accepted finding carries a documented reason.

You set up the following controls outside the stack:
+  **Administrator access:** Anyone who can open a Session Manager session or run a Run Command document on a connector can read the provisioning key. Log Session Manager sessions, and allow `ssm:StartSession` and `ssm:SendCommand` on the connectors only for named administrators. Allow `ec2:GetConsoleOutput` only for the same administrators.
+  **The provisioning key:** Each new connector takes one place from the reuse limit of the key. A disconnected connector keeps its place until the retention period that you set for the tenant ends. Size the limit for the connected and retained connectors, and restrict the key with its IP address allow list to your outbound IP addresses. Watch the usage count of the key, and delete the key when you remove the fleet.
+  **The ZPA tenant:** Use single sign-on with multi-factor authentication for ZPA Admin Portal administrators. Stream ZPA audit logs to your security monitoring with Zscaler Log Streaming Service, and alert on unexpected enrollments.

The reference implementation has the following known limitations:
+  **Outbound destination:** The TCP 443 rule allows any destination. Zscaler publishes its App Connector destinations as about 1,300 CIDR ranges. These ranges change most months, which is more than a security group or managed prefix list can hold. The compensating controls are a single port, TLS, and no inbound access.
+  **Secret rotation:** Secrets Manager does not rotate the provisioning key, because Zscaler issues it. You rotate it in the ZPA Admin Portal.
+  **Boot checks and availability:** New connectors shut down when an image or agent check fails. Running connectors are not affected. An outage of the agent download stops new connectors until the download recovers.
+  **Launch template changes:** The permissions of the AMI updater restrict the resources in a launch, not the user data. A principal that can create launch template versions can change what the connectors run. The same is true for a principal that can change the code of the updater function. Restrict both.
+  **Managed policies:** The connector role uses AWS managed policies for Systems Manager and the CloudWatch agent, which are broader than the connector needs. To narrow them, replace them with your own policies.
+  **Kernel rollback:** After the kernel cleanup, a connector cannot start an older kernel. The Auto Scaling group replaces a connector that does not return from a restart.
+  **First boot time:** The Auto Scaling group uses the Amazon EC2 health check with a grace period of 900 seconds (15 minutes). The first boot of a new connector installs all updates and restarts once. This can take about 18 minutes. The EC2 health check does not report the state of the connector software. The 30-minute pause between replacements gives each new connector time to finish its first boot before the next connector is replaced. Monitor the first boot of a new connector in your environment.

You are responsible for validating that these controls meet the requirements of your organization before you deploy to production.

## Operations, monitoring, and troubleshooting
<a name="_operations_monitoring_and_troubleshooting"></a>

The stack keeps the fleet patched and current with no break in SAP access:
+  **Operating system patching:** The Maintenance Window runs ` AWS-RunPatchBaseline` on one connector at a time, and each connector must return before the next one starts. At most one Availability Zone loses its connector, and only briefly.
+  **Patch approval:** By default, the stack creates a patch baseline for the patch group. The baseline approves all security and bugfix patches on release. The AWS default RHEL baseline approves Critical and Important security patches and bugfixes 7 days after release. It never approves Moderate or Low security patches.
+  **Patch installation:** Approval does not install a patch. The Maintenance Window installs approved patches at its next weekly run. A patch that is released right after a run waits up to 7 days. With the AWS default baseline, a patch can wait up to 14 days. It waits 7 days for approval and up to 7 days for the next weekly run. To install patches sooner, use `patchWindowCron` to run the window more than once a week. To hold patches back for testing, set `urgentPatchDelayDays` and `otherPatchDelayDays` to a number of days.
+  **Patch scan:** A daily scan at 07:00 UTC reports missing patches in Systems Manager patch compliance. The scan does not install patches and does not restart the connector.
+  **First boot and kernels:** At first boot, a new connector installs all available updates. If the kernel or a core library changed, the connector restarts once, after the provisioning key is in place. Each boot then removes the kernels that are older than the running kernel. This stops security scanners from reporting installed kernels that the connector does not use.
+  **AMI updates:** Each week, the Lambda function looks for a newer Zscaler AMI. It checks the image, creates a new launch template version, and starts a rolling instance refresh. The refresh rolls back automatically if a new connector cannot enroll. Set `amiUpdaterInstanceRefresh` to `false` to approve each rollout yourself. The refresh pauses 30 minutes after each connector, so that each new connector can finish its first boot. A fleet of four connectors takes about 2 to 2.5 hours.

The CloudWatch agent on each connector ships the connector journal and the boot log to the `/zpa/connector` log group, with host metrics. Metric filters turn the enrollment log lines into metrics. The stack creates the following CloudWatch alarms, which notify you through the Amazon SNS topic:
+  **Enrollment backoff:** A connector failed to enroll 5 times in a row and waits 6 hours before it retries.
+  **Fleet under minimum:** Fewer connectors are in service than the `minCapacity` value.
+  **Repeated OAuth 401:** The Zscaler cloud rejected enrollment several times. Check for a wrong or expired provisioning key.
+  **AMI updater errors and AMI updater dead-letter queue:** A weekly AMI update failed.

The ZPA Admin Portal remains the source of truth for connector health on the Zscaler side. These alarms catch AWS side failures faster than the portal shows them.

For the common issues, check the following first:
+  **HTTP 401 at enrollment:** The secret still holds the placeholder, or the key is wrong or expired. Store the correct key, then refresh the fleet.
+  **SAP application unreachable, connector connected:** A rule for the SAP ports or a Transit Gateway route is missing.
+  **Connectors shut down soon after launch:** A boot check failed. The EC2 console output shows the reason.

For the full troubleshooting guide, the clean-up steps, and the alarm details, see [Guidance for deploying Zscaler with SAP on AWS on the GitHub website](https://github.com/aws-for-sap/Guidance-for-deploying-Zscaler-with-SAP-on-AWS).