

# What is AWS Assurance?

AWS Assurance is an AI-powered governance, risk, and compliance (GRC) service. With AWS Assurance, you get always-on audit readiness across regulatory frameworks, such as SOC 2, PCI DSS, NIST SP 800-53, and FedRAMP. You also get audit readiness across your own custom frameworks. For more information about the frameworks that AWS Assurance supports, see [Frameworks](frameworks.md).

AWS Assurance collects evidence automatically and evaluates technical controls. It then creates prioritized remediation tasks that name the resources to fix. For non-technical controls, such as processes, policies, and procedures, AWS Assurance tells you which artifacts you need. It then evaluates whether the evidence that you submit meets the framework requirements.

AWS Assurance helps reduce audit preparation time by replacing months of manual evidence gathering with continuous, automated evidence collection.

**AWS Assurance doesn’t guarantee compliance**  
AWS Assurance is designed to assist in collecting evidence that is relevant for verifying compliance readiness with certain compliance frameworks. It does not assess your compliance itself. AWS Assurance is not a substitute for auditors, legal counsel, or compliance experts, and does not make you compliant with any framework.

**Topics**
+ [Are you a first-time AWS Assurance user?](#first-time-user)
+ [Features of AWS Assurance](#what-is-features)
+ [Accessing AWS Assurance](#what-is-accessing)
+ [Region availability](#what-is-regions)
+ [Pricing](#what-is-pricing)
+ [Related services](#related-services)

## Are you a first-time AWS Assurance user?
<a name="first-time-user"></a>

If you are a first-time user of AWS Assurance, we recommend that you begin by reading the following sections:
+  [Concepts and terminology](concepts.md) – Learn the key terms that AWS Assurance uses before you set up your environment.
+  [Setting up](setting-up.md) – Complete the prerequisites and create your environment in the AWS Management Console.
+  [Getting started](getting-started.md) – Enable a framework and run your first assessment in the web application.
+  [Using the MCP server](mcp-server.md) – Connect an AI assistant or coding agent to your compliance data.

## Features of AWS Assurance
<a name="what-is-features"></a>

AWS Assurance provides the following features.

Automated evidence collection  
AWS Assurance scans resources in your AWS environment, collecting configuration snapshots, AWS CloudTrail events, and other artifacts. It maps each artifact to specific framework controls without manual effort.

Always-on compliance readiness assessment  
AWS Assurance evaluates your evidence against framework requirements. By default, assessments run on a daily schedule. You can also run an assessment on demand for a single framework or control, or turn on continuous assessment for a framework. Each assessment returns a compliance readiness status for each control, backed by evidence. For more information about these statuses, see [Control readiness status](concepts.md#concepts-readiness-status).

Continuous assessment  
Turn on continuous assessment for a framework in a project, and AWS Assurance reassesses the framework automatically when it detects a change to your monitored resources. For more information, see [Choosing an assessment mode](frameworks.md#choosing-an-assessment-mode).

Multi-framework coverage  
AWS Assurance collects evidence once and uses it for every enabled framework where that evidence applies, so you don’t gather the same evidence again for each framework.

Framework customization  
Mark a control, or an individual requirement within a control, as not applicable to your environment. For more information, see [Marking controls as not applicable](control-applicability.md).

Evidence auto-linking  
Upload policy documents, certifications, and procedure records to a project. AWS Assurance scans each document and links it to the controls that it supports across your enabled frameworks. For more information, see [Evidence management](evidence-management.md).

Technical and non-technical controls  
AWS Assurance evaluates both technical and non-technical controls. For a control that requires policies, procedures, or process records, AWS Assurance tells you which artifacts you need. The AI evaluator then checks whether your evidence meets the requirements.

Action Center tasks  
AWS Assurance turns each readiness gap into a task in the [Action Center](concepts.md#concepts-core): document tasks, and technical tasks with remediation steps. Each task has a [priority](concepts.md#concepts-task-priority) of High, Medium, or Low. For more information, see [Task types](concepts.md#concepts-task-types).

Custom frameworks  
You can upload your own control definitions as a PDF, DOCX, XLSX, CSV, or JSON document. You can also write controls in natural language to assess against internal policies or industry-specific requirements.

AI agent governance  
AWS Assurance discovers AI agents built on Amazon Bedrock and Amazon Bedrock AgentCore, automatically capturing agent configurations and access permissions as auditable evidence.

Chat agent  
Use the chat agent from the prompt bar on every page of the web application. You can ask questions about your compliance readiness, drill into specific controls and findings, adjust assessment scope, and get remediation help. In the web application, the chat agent is labeled **AWS Assurance AI**. For more information, see [Chat agent](chat-agent.md).

Multi-account and multi-Region support  
Get a single compliance readiness view across multiple AWS accounts and AWS Regions. When you create an organization environment, you include the accounts in your organization automatically through AWS Organizations trusted access. To include an account outside your organization, invite it with a cross-account connection. An environment can use either an organization or cross-account connections, but not both. Scope each project to the accounts, Regions, resource types, or tags that you want to evaluate.  
You can create an organization environment from the management account or from a delegated administrator account. Use a dedicated security account as the delegated administrator. For more information, see [Trusted access](organizations.md#organizations-trusted-access) and [Cross-account assessments](cross-account-assessments.md).

## Accessing AWS Assurance
<a name="what-is-accessing"></a>

You access AWS Assurance through two surfaces. As an administrator, you complete one-time setup in the AWS Management Console. You then do day-to-day compliance work in the AWS Assurance off-console web application. Neither surface requires you to write code.

AWS Management Console  
As an administrator, you complete one-time setup in the AWS Management Console. You create the [environment](concepts.md#concepts-core) and configure the accounts, AWS Regions, evidence storage, AWS Identity and Access Management (IAM) roles, and access for the web application. You rarely return to the AWS Management Console afterward.

AWS Assurance off-console web application  
The web application is where day-to-day governance, risk, and compliance work happens. You create [projects](concepts.md#concepts-core), enable frameworks, run assessments, work through tasks in the Action Center, and view readiness state. How you open the web application depends on how you sign in. With IAM credentials (the default), choose **Operator access** on the environment page in the AWS Management Console. With IAM Identity Center (optional), open the web application from your AWS access portal or use its URL directly, without signing in to the AWS Management Console. For more information, see [Signing in to the web application](setting-up.md#setting-up-identity-center).

AWS CLI, SDKs, and API  
Use the AWS Assurance API, the AWS CLI, or the AWS SDKs to automate setup and to bring evidence from your own tools into AWS Assurance. For example, use the `PutEvidence` operation to upload evidence programmatically. AWS Assurance endpoints are dual-stack (IPv4 and IPv6). For more information, see the [AWS Assurance API Reference](https://docs.aws.amazon.com/assurance/latest/APIReference/) and [Service endpoints](setting-up.md#setting-up-endpoints).

MCP server  
Connect your AI assistants and agents to AWS Assurance through the remote Model Context Protocol (MCP) server. AWS hosts the server, so you only add it to your MCP client’s configuration. Use it to query your compliance readiness, review assessment results and evidence, and bring findings into your existing GRC, security, or developer workflows. The server includes tools that change data, such as creating projects, starting assessments, and deleting evidence. For more information about these tools, see [Tools that change data](mcp-server.md#mcp-server-write-tools).

## Region availability
<a name="what-is-regions"></a>

For the AWS Regions where AWS Assurance is available, see [Region considerations](setting-up.md#setting-up-regions).

## Pricing
<a name="what-is-pricing"></a>

With AWS Assurance, you pay for what you use. AWS Assurance measures your usage in Assurance Processing Units (APUs). For more information about pricing, see [AWS Assurance pricing](https://aws.amazon.com/assurance/pricing/).

## Related services
<a name="related-services"></a>

AWS Assurance works with the following AWS services.

AWS Config  
AWS Assurance uses an AWS Config service-linked recorder to discover the resources that it evaluates. A service-linked recorder is a configuration recorder that AWS Assurance creates and manages for you. You don’t pay AWS Config charges for this recorder. It runs alongside any AWS Config recorders that you already have, and AWS Assurance reads data only from its own service-linked recorder. For more information, see [Resource discovery with AWS Config](setting-up.md#setting-up-config).

AWS CloudTrail  
 AWS CloudTrail supplies activity-log evidence and records AWS Assurance API activity for monitoring. For more information, see [Logging AWS Assurance API calls](logging-using-cloudtrail.md).

AWS Organizations  
AWS Organizations enables organization environments that evaluate member accounts through trusted access. For more information, see [Trusted access](organizations.md#organizations-trusted-access).

IAM Identity Center  
IAM Identity Center provides an optional way to sign in to the web application through your identity provider. For more information, see [Signing in to the web application](setting-up.md#setting-up-identity-center).

AWS Security Hub CSPM  
AWS Security Hub CSPM is optional. If you use it, AWS Assurance can read its findings as evidence.

AWS Key Management Service  
You can use an optional customer managed key in AWS Key Management Service (AWS KMS) to encrypt evidence and other content at rest. For more information, see [Encryption at rest](encryption-rest.md).

Amazon Bedrock and Amazon Bedrock AgentCore  
AWS Assurance discovers AI agents built on Amazon Bedrock and Amazon Bedrock AgentCore as in-scope resources. Amazon Bedrock powers the AI evaluator and the chat agent in AWS Assurance.