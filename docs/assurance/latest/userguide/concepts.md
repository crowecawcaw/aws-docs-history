

# Concepts and terminology for AWS Assurance

This chapter describes the key concepts and terminology used in AWS Assurance. Understanding these terms helps you navigate the console and the web application as you set up your environment.

**Topics**
+ [Core concepts](#concepts-core)
+ [Control types](#concepts-control-types)
+ [Control readiness status](#concepts-readiness-status)
+ [Task types](#concepts-task-types)
+ [Task priority](#concepts-task-priority)
+ [How scores are calculated](#concepts-scoring)

## Core concepts
<a name="concepts-core"></a>

The following sections group the key terms by area.

### Structure
<a name="concepts-structure"></a>

Environment  
The top-level resource in AWS Assurance. An environment defines the AWS accounts and AWS Regions that AWS Assurance evaluates, how AWS Assurance stores and encrypts evidence, and who can use the web application. For instructions on creating an environment, see [Setting up your environment](getting-started.md#getting-started-setup).

Project  
A group of resources in an environment that you assess together, such as the resources of a payment processing application. Each project has its own frameworks, scores, and tasks. You scope a project by filtering resources by service, resource type, account, Region, or tag. For how the filters combine, see [Scoping a project by resource attributes](managing-environments-projects.md#scoping-a-project-by-resource-attributes).

Framework  
A compliance standard that consists of a structured set of controls. A framework is either a managed framework or a custom framework.

Managed framework  
A framework that AWS builds and maintains, such as SOC 2 or PCI DSS. For the list, see [Available frameworks](frameworks.md#available-frameworks).

Custom framework  
A framework that you define, such as an internal security policy. You can build it from a PDF, DOCX, XLSX, CSV, or JSON document, or you can add its controls yourself. For more information, see [Custom frameworks and controls](custom-frameworks.md).

Control  
A specific requirement within a framework that AWS Assurance evaluates. Each control has a type. For more information, see [Control types](#concepts-control-types).

Atomic requirement  
A specific check within a control. AWS Assurance breaks each control into atomic requirements so that you can trace each result to specific requirements and evidence. A control is fully met only when all of its atomic requirements are met. A partially met requirement earns half credit. For more information, see [How scores are calculated](#concepts-scoring).

### Assessment and scoring
<a name="concepts-assessment-scoring"></a>

Assessment  
An evaluation of your compliance readiness for one control, or for every control in a framework, within one project. Assessments run automatically based on each framework’s assessment mode, and you can also run them on demand.

Assessment mode  
Determines when AWS Assurance assesses a framework automatically. You set the mode for each framework in each project.  
+  **Daily** (`SCHEDULED` in the API) – The default. AWS Assurance assesses the framework once a day.
+  **Continuous** (`CONTINUOUS` in the API) – AWS Assurance assesses when it detects a change, instead of once a day. A change to an in-scope resource reassesses the Automated scan and Hybrid controls that evaluate the resource. A change to the evidence linked to any control reassesses that control.

  For more information, see [Choosing an assessment mode](frameworks.md#choosing-an-assessment-mode).

Evidence  
An artifact that shows whether a control requirement is met. Evidence includes the resource configurations and activity logs that AWS Assurance collects. It also includes the documents that you upload, such as policies, procedures, and screenshots. Evidence is timestamped and stored in the evidence store.

Evidence store  
The repository for collected evidence. You can use an AWS-managed Amazon S3 bucket, which is the default, or a customer-managed Amazon S3 bucket with full control over encryption, residency, and retention.

Control readiness status  
The result of the most recent assessment of a control, such as **Finished** or **Needs Attention**. For the statuses, see [Control readiness status](#concepts-readiness-status).

Compliance readiness score  
A percentage that shows how ready a project is for a framework. Each project has its own score for each framework that it enables. For how AWS Assurance calculates the score, see [How scores are calculated](#concepts-scoring).

Assurance Processing Unit (APU)  
The unit that measures your assessment usage. Your assessment charges are based on the APUs that your assessments use. Check your APU usage to track your assessment costs. To view your APU usage, see [Viewing AWS Assurance usage and charges](usage-charges.md). For prices, see [Pricing](what-is-service.md#what-is-pricing).

### Access
<a name="concepts-access"></a>

Service-linked role  
The role named `AWSServiceRoleForAssurance` that discovers and evaluates your resources. Creating an environment creates the role, and you can’t specify a different role. The role uses the AWS managed policy [AssuranceServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AssuranceServiceRolePolicy.html). For more information, see [Service-linked roles for AWS Assurance](setting-up.md#setting-up-slr).

Operator access role  
The IAM role that AWS Assurance assumes to vend short-lived credentials when you open the web application from the AWS Management Console with IAM credentials.

Identity Center role  
The IAM role that AWS Assurance assumes to vend short-lived credentials to users who sign in to the web application through IAM Identity Center.

AWS Assurance off-console web application  
The standalone web application where day-to-day governance, risk, and compliance work happens. How you open it depends on how you sign in. With IAM credentials, choose **Operator access** on the environment page in the AWS Management Console. With IAM Identity Center, open it from your AWS access portal or use its URL directly, without signing in to the AWS Management Console. For more information, see [AWS Assurance web application](getting-started.md#how-it-works-web-app).

### Web application and AI
<a name="concepts-web-app-ai"></a>

Action Center  
The **Actions** page in the web application. It lists the tasks from your assessments across every framework and project.

Compliance Readiness page  
The web application page that lists all available and enabled frameworks with their readiness scores, plus tabs for controls, evidence, and resources. You enable frameworks and view readiness from this page.

Task  
A unit of remediation work that AWS Assurance creates for a gap in a control. Tasks appear in the Action Center. For the types of task, see [Task types](#concepts-task-types).

Chat agent  
The conversational interface available from the prompt bar on every page in the web application. Use it to ask compliance readiness questions, drill into controls and findings, adjust assessment scope, and get remediation help. In the web application, the chat agent is labeled **AWS Assurance AI**.

AI evaluator  
The assessment engine in AWS Assurance. The AI evaluator evaluates whether your evidence meets each atomic requirement. It then sets the readiness status of each control and creates its tasks.

### Capabilities
<a name="concepts-capabilities"></a>

Framework customization  
Marking a control, or an individual requirement within a control, as not applicable to a project. AWS Assurance leaves the item out of the project’s readiness score. Each mark applies to one project and one framework version, and you can restore the item later. For more information, see [Marking controls as not applicable](control-applicability.md).

Evidence auto-linking  
AWS Assurance links each document that you upload to a project to the controls that it supports across the project’s enabled frameworks. For more information, see [Evidence management](evidence-management.md).

## Control types
<a name="concepts-control-types"></a>

AWS Assurance categorizes each control by the kind of evidence that it requires. In the API, the `workflowType` field of a control returns its type. Some managed controls have no type.

Automated scan (`automated-scan`)  
AWS Assurance evaluates the control by scanning your AWS resources. For example, a control that requires AWS KMS key rotation to be enabled.

Hybrid (`hybrid`)  
AWS Assurance scans the requirements that it can check, and you upload documents for the rest. For example, a control that requires AI monitoring to be implemented and documented.

Document (`document`)  
The control requires policy documents or process records only. For example, a control that requires your organization to have an AI use policy.

Automated scan and Hybrid controls use control intents to decide which resources to scan and what to check. For the list, see [Control intents reference](control-intents.md).

## Control readiness status
<a name="concepts-readiness-status"></a>

A control’s readiness status is the result of its most recent assessment. The web application shows the following readiness statuses.

Finished  
All atomic requirements are met, and the control’s outcome percentage is 100.

Needs Attention  
One or more requirements aren’t met, or are only partly met. AWS Assurance creates tasks for the gaps.

N/A  
The control doesn’t apply to the project, or you marked it as not applicable. AWS Assurance leaves it out of the readiness score.

Not assessed  
The control hasn’t completed an assessment yet.

The following statuses describe an assessment that hasn’t finished or couldn’t finish. They aren’t readiness results.

Scheduled  
The assessment is queued to run.

In Progress  
The assessment is running. The assessment history shows this status as **Running**.

Error  
The assessment couldn’t complete because of a problem that isn’t solely yours to fix, such as a service-side failure. Run the assessment again.

User error  
The assessment couldn’t complete because of a problem that you can fix, such as a missing permission. The assessment result names the reason. Fix it, and then run the assessment again.

When an assessment ends in **Error** or **User error**, the control keeps the readiness status of its most recent completed assessment. For the values that the API returns, see [Assessment statuses](assessments.md#assessments-statuses).

## Task types
<a name="concepts-task-types"></a>

AWS Assurance creates the following types of task. In the Action Center, document tasks appear on the **Document related tasks** tab with the label **Document**, and technical tasks appear on the **Technical tasks** tab with the label **Technical**.

Document task  
Upload evidence for a control, such as a policy, a procedure, or a training record.

Technical task  
Fix a requirement that isn’t met by using the remediation steps in the task. For a resource gap, the task names the resources to fix. Each technical task shows its [priority](#concepts-task-priority).

## Task priority
<a name="concepts-task-priority"></a>

Each task has a priority of High, Medium, or Low that tells you which gaps to address first. AWS Assurance has no separate severity rating. The AI evaluator sets the priority of each technical task based on how much of the control is met. Document tasks always have High priority. Later assessments don’t change the priority of an open task, but you can change it at any time. The priority also sets the default due date of the task.

High  
Address the task first. The default due date is 30 days after AWS Assurance creates the task.

Medium  
Address the task after High priority tasks. The default due date is 3 months after AWS Assurance creates the task.

Low  
Address the task after higher-priority tasks. The default due date is 6 months after AWS Assurance creates the task.

## How scores are calculated
<a name="concepts-scoring"></a>

AWS Assurance calculates scores at the following levels.

Control  
The control’s outcome percentage, from 0 to 100. A met requirement earns full credit, and a partially met requirement earns half credit. A requirement that isn’t met, or that AWS Assurance can’t assess, earns no credit. AWS Assurance leaves not applicable requirements out. The outcome percentage is the average across the counted requirements, rounded to a whole number.

Framework  
The compliance readiness score. It’s the average of the outcome percentages of the framework’s applicable controls in the project, rounded to a whole number.

Project  
The web application also reports a project score. It’s the average of the scores of the project’s assessed frameworks, rounded to a whole number.

The following rules apply when AWS Assurance calculates a framework’s score:
+ A control is left out when you mark it N/A, or when its most recent completed assessment is `NOT_APPLICABLE`.
+ When an assessment ends in `ERROR` or `USER_ERROR`, the control keeps the outcome percentage of its most recent completed assessment.
+ A control that has never completed an assessment counts as 0% until an assessment completes.