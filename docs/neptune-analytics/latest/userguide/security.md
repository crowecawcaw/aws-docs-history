

# Security in Neptune Analytics

Cloud security at AWS is the highest priority. As an AWS customer, you benefit from data centers and network architectures that are built to meet the requirements of the most security-sensitive organizations.

Security is a shared responsibility between AWS and you. The [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) describes this as security *of* the cloud and security *in* the cloud:
+ **Security of the cloud** – AWS is responsible for protecting the infrastructure that runs AWS services in the AWS Cloud. AWS also provides you with services that you can use securely. Third-party auditors regularly test and verify the effectiveness of our security as part of the [AWS Compliance Programs](https://aws.amazon.com/compliance/programs/). To learn about the compliance programs that apply to Neptune Analytics, see [AWS Services in Scope by Compliance Program](https://aws.amazon.com/compliance/services-in-scope/).
+ **Security in the cloud** – Your responsibility is determined by the AWS service that you use. You are also responsible for other factors including the sensitivity of your data, your company’s requirements, and applicable laws and regulations.

This documentation helps you understand how to apply the shared responsibility model when using Neptune Analytics. The following topics show you how to configure Neptune Analytics to meet your security and compliance objectives. You also learn how to use other AWS services that help you to monitor and secure your Neptune Analytics resources.

**Note**  
[Neptune Graph Sessions](gettingStarted-graph-types.md) use the same security model as provisioned graphs: the same connectivity options, IAM actions, resource ARNs, and condition keys. Each session runs in its own hardware-virtualized microVM, providing virtual-machine-level isolation between sessions, including sessions that belong to different tenants of the same application. Graph state retained while a session is stopped is encrypted at rest. For a stopped session to start automatically when a query arrives, the caller executing the query also requires the `neptune-graph:StartGraph` permission.

**Topics**
+ [Data protection in Neptune Analytics](data-protection.md)
+ [Identity and access management for Neptune Analytics](security-iam.md)
+ [Compliance validation for Neptune Analytics](compliance-validation.md)
+ [Resilience in Neptune Analytics](disaster-recovery-resiliency.md)
+ [Infrastructure Security in Neptune Analytics](infrastructure-security.md)
+ [Cross-service confused deputy prevention](cross-service-confused-deputy-prevention.md)
+ [Using service-linked roles (SLRs) in Neptune Analytics](nan-service-linked-roles.md)
+ [Import/export permissions](import-export-permissions.md)