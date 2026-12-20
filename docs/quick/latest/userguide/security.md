

# Security in Quick

AWS Quick agents read your organization's content and take actions in the applications that you connect. This chapter describes how AWS and Quick secure that work, and which controls you set, so that your security team can review Quick and approve it for your organization. It applies to every client: the web, the mobile app, extensions, and the desktop application.

Cloud security at AWS is the highest priority. As an AWS customer, you benefit from a data center and network architecture that is built to meet the requirements of the most security-sensitive organizations.

Security is a shared responsibility between AWS and you. The [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) describes this as security *of* the cloud and security *in* the cloud:
+ **Security of the cloud** – AWS is responsible for protecting the infrastructure that runs AWS services in the AWS Cloud. AWS also provides you with services that you can use securely. The effectiveness of our security is regularly tested and verified by third-party auditors as part of the [AWS compliance programs](https://aws.amazon.com/compliance/programs/). For Quick, AWS is also responsible for the service itself, including the agent runtime, model inference, AWS Quick Index, web search, and the infrastructure that stores data in your Quick account.
+ **Security in the cloud** – Your responsibility is determined by the AWS service that you use. You are also responsible for other factors, including the sensitivity of your data, your organization's requirements, and applicable laws and regulations. For Quick, you're responsible for your content and for how you configure the account: the permissions that you grant, the services that you connect, and the MCP servers and coding agents that you allow. If your users run the desktop application, you're also responsible for their devices, including operating system configuration, full-disk encryption, endpoint protection, device management, and network security.

Start with [Security, privacy, and architecture in AWS Quick](security-privacy-and-architecture.md). It follows a request through Quick from any client. The later pages build on the components and controls that it introduces. [AI and agent security in AWS Quick](ai-and-agent-security.md) then covers the risks that come from agents that read external content and take actions.

AWS Quick can support FedRAMP, HIPAA, PCI DSS, ISO, and SOC compliance to help you meet industry-specific or regulatory requirements. For details, see [Compliance validation for AWS Quick](compliance-validation.md).

To set the controls that these pages describe, see [Managing governance in AWS Quick](managing-governance.md) and [Managing security settings in AWS Quick](managing-security-settings.md). For logging, monitoring, and incident response, see [Monitoring in AWS Quick](monitoring.md).

**Topics**
+ [Security, privacy, and architecture in AWS Quick](security-privacy-and-architecture.md)
+ [AI and agent security in AWS Quick](ai-and-agent-security.md)
+ [Data protection in AWS Quick](data-protection.md)
+ [Compliance validation for AWS Quick](compliance-validation.md)
+ [Infrastructure security and resilience in AWS Quick](infrastructure-security-and-resilience.md)
+ [Security best practices in AWS Quick](security-best-practices.md)
+ [AWS managed policies for AWS Quick](aws-managed-policies.md)
+ [Using IAM with AWS Quick](using-iam.md)