

# Introduction to AWS Security Hub

 AWS Security Hub is a unified cloud security solution. It is available at no extra charge along with AWS Security Hub CSPM, Amazon GuardDuty, or Amazon Inspector. Security Hub ingests findings from these and other integrated AWS services, and aggregates them across your accounts and Regions. It also includes automated response workflows, such as automation rules and integrations with Jira Cloud and ServiceNow. These workflows help you improve team productivity and minimize operational disruptions. You pay only for the AWS security services that you enable, at their own prices. The Security Hub Essentials plan is an optional paid plan that adds correlation and exposure findings, the attack path graph, remediation plans, resource inventory, AI Inventory, the software bill of materials (SBOM), Network Scanning, unused access findings, and the Microsoft Azure and Google Cloud integrations. 

 With the Security Hub Essentials plan, Security Hub prioritizes your critical security issues and helps you respond at scale. It detects security issues by automatically correlating and enriching security signals from multiple sources. These sources include posture management, vulnerability management (Amazon Inspector), sensitive data (Amazon Macie), and threat detection (Amazon GuardDuty). Use the Essentials plan to prioritize active risks in your cloud environment through automated analyses and contextual insights. Through intuitive visualizations in the Essentials plan, Security Hub transforms complex security signals into actionable insights, which enables you to make informed decisions about your security quickly. 

## Features
<a name="securityhub-v2-features"></a>

### Available at no extra charge
<a name="securityhub-v2-features-included"></a>

 The following features are available at no extra charge along with Security Hub CSPM, Amazon GuardDuty, or Amazon Inspector. 

**Unified security solution**  
 Gain broader visibility across your cloud environment through centralized management in a unified cloud security solution. 

**Reduced response times**  
 Streamline response times with automated workflows and an integrated ticketing system. 

**Findings are formatted in the Open Cybersecurity Schema Framework (OCSF)**  
 Security Hub generates findings in OCSF and receives findings in OCSF from Security Hub CSPM and other AWS services: 
+  Amazon GuardDuty 
+  Amazon Macie 
+  Amazon Inspector 

**Dashboard**  
 The Security Hub console provides a comprehensive view of your findings and security coverage. With the Security Hub Essentials plan, it also shows your exposures and resources, and an interactive visualization called the attack path graph, which shows how potential attackers can access and take control of resources associated with an exposure finding. 

**Integrations with third-party products**  
 You can enhance your security posture with Security Hub integrations. For example, if you use Jira Cloud or ServiceNow ITSM, you can use this feature to create tickets from findings. 

### Available with the Security Hub Essentials plan
<a name="securityhub-v2-features-essentials"></a>

 The Essentials plan is an optional paid plan. It adds the following features. 

**Actionable security insights**  
 Gain actionable security insights through advanced analytics to learn about security risks associated with your environment. 

**Exposure findings**  
 Security Hub correlates findings from Security Hub CSPM control checks, Amazon Inspector, and other AWS services to detect exposures associated with AWS resources. 

**Unused access analysis**  
 Security Hub automatically identifies IAM roles, users, access keys, and permissions that have not been used within a 90-day lookback period. When you enable the Essentials plan, the service creates a service-linked IAM Access Analyzer in your account. Unused access findings help you implement least-privilege access by highlighting over-provisioned IAM principals. For unused permissions findings, Security Hub can generate least-privilege policy recommendations that show you a scoped-down replacement policy. 

 The Essentials plan also includes the attack path graph, [remediation plans](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-remediation-plans.html), [resource inventory](https://docs.aws.amazon.com/securityhub/latest/userguide/resources-adv.html), [AI Inventory](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-ai-inventory.html), the [software bill of materials (SBOM)](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-sbom.html), [Network Scanning](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-network-scanning.html), and the [Microsoft Azure](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-azure.html) and [Google Cloud](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-v2-gcp.html) integrations. 

## Integrations
<a name="securityhub-v2-integrations"></a>

 Security Hub receives findings from the following AWS services. 
+  AWS Security Hub CSPM 
+  Amazon GuardDuty 
+  Amazon Inspector 
+  Amazon Macie 
+  IAM Access Analyzer 

## Accessing Security Hub
<a name="securityhub-v2-accessibility"></a>

 Security Hub is available in most AWS Regions. For a list of Regions where Security Hub is currently available, see [Security Hub endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sechub.html) in the *AWS General Reference*. For information about managing AWS Regions for your AWS account, see [Specifying which AWS Regions your account can use](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html) in the *AWS Account Management Reference Guide*. 

 You can enable Security Hub for individual accounts or accounts in your organization. In each Region, you can access and use Security Hub in any of the following ways: 

**Security Hub console**  
 The Security Hub console is a browser-based interface you can use to create and manage AWS resources. In this console, you can access your account, data, and resources. 

**Security Hub API**  
 The Security Hub API gives you programmatic access to your account, data, and resources. You can send HTTPS requests directly to Security Hub. 

**AWS CLI**  
 With [the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html), you can run commands in your system command line to perform tasks and build scripts that perform tasks. In some cases, the AWS CLI can be more useful than the Security Hub console. 

**AWS SDKs**  
 [AWS SDKs](https://aws.amazon.com/developertools/) consist of libraries and sample code for various programming languages and platforms (C\+\+, Go, Java, .NET, and Python). They provide programmatic access to Security Hub and other AWS services in your preferred language and can help you manage tasks such as managing errors, signing requests, and retrying requests. 