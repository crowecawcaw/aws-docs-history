

# Viewing penetration test findings

Each penetration test run records the actions that AWS Continuum takes and the findings that it validates. You can follow a run while it's in progress and review its findings after it completes.

## Opening a run
<a name="pt-viewing-findings-run"></a>

**To open a penetration test run**

1. Open the AWS Continuum console at [https://console.aws.amazon.com/continuum/](https://console.aws.amazon.com/continuum/).

1. In the navigation pane, under **Penetration testing**, choose **Overview**.

1. Choose the environment name.

1. In the **Penetration tests** table, choose the test name.

1. On the **Jobs** tab, choose **Monitor run** for the run.

The run page opens. Depending on the run, it has some of the following tabs:
+ **Overview** – Shows the run status and a summary of its findings.
+ **Preflight** – Shows the connectivity and sign-in checks that run before testing starts.
+ **Activity** or **Task logs** – Shows the actions that AWS Continuum took.
+ **Findings** – Shows the vulnerabilities that the run found.

To stop a run that's in progress, choose **Stop run**. You can't resume a stopped run. To stop a run and continue it later, choose **Pause run** instead. For more information, see [Pausing and resuming a penetration test run](pt-pause-resume.md).

## Monitoring test progress
<a name="pt-viewing-findings-progress"></a>

Track the progress of a run by using the step indicator below the page header. It shows the status of each testing step:
+ **Preflight** – Initial setup and connectivity checks
+ **Static analysis** – Code and configuration analysis
+ **Penetration testing** – Runtime testing and vulnerability scanning
+ **Finalizing** – Final validation and report generation

Each step shows a status of **Complete**, **In progress**, or **Pending**. AWS Continuum discovers and validates findings throughout the testing process, so new vulnerabilities appear as each step completes.

On the **Overview** tab, the run summary shows the test status, the duration, and other high-level details. It also shows a dashboard of findings by severity level and risk type, an application overview, and the endpoints that AWS Continuum discovered and tested during the run.

On the **Task logs** tab, you can see every action that AWS Continuum took, categorized by action type and risk type. Choose an action to view a testing summary and the detailed logs of the testing activity. Each task reports its own duration and task hours. For more information, see [Pricing and billing for penetration testing](pt-pricing.md).

## Reviewing findings
<a name="pt-viewing-findings-review"></a>

The **Findings** tab lists each finding with its risk, confidence, and status. By default, the list hides lower-confidence and informational findings. To show them, turn on **Show lower-confidence and Informational findings**. Select a finding to display its details next to the list.

Each finding in the list shows the following information:
+ **Finding name** – The title and identifier of the vulnerability
+ **Confidence** – The confidence that AWS Continuum has in the finding: high, medium, or low
+ **Severity** – The color-coded risk level. For what each level means, see [Severity ratings and CVSS metrics](#pt-viewing-findings-severity).
+ **Last update** – When the finding was last modified or validated

**Important**  
Prioritize findings with Critical or High severity and high confidence. These represent validated vulnerabilities that require immediate remediation.

Choose a finding to see its details, including the following:
+ The risk type, risk score, and Common Weakness Enumeration (CWE)
+ A description that explains how the vulnerability works, why it's a security risk, and its potential impact on your application
+ The risk reasoning, which shows the Common Vulnerability Scoring System (CVSS) metrics that determined the severity
+ The steps to reproduce the finding, including request and response examples and the parameters or conditions that trigger the issue
+ The evidence for the finding. To see the complete evidence package, including HTTP requests, responses, and exploitation attempts, choose **Trace actions & logs**.
+ A suggested fix and, for white-box tests, the affected code locations
+ For confirmed vulnerabilities, a verification script that reproduces the finding. The section shows the instructions to set up and run the script and the environment variables that you must configure before you run it. AWS Continuum redacts sensitive values. To get the script, choose **Download Script**.

**Note**  
AWS Continuum generates verification scripts by using generative AI. Review a script before you run it, and run it only against systems that you are authorized to test. For guidance on testing AI-generated scripts responsibly, see the [AWS Responsible AI Policy](https://aws.amazon.com/ai/responsible-ai/policy/) on the AWS website.

If a finding shows that it isn't validated yet, AWS Continuum is still confirming the vulnerability. These findings might require manual verification.

Fix findings with high risk and high confidence first. For Medium and Low severity findings, prioritize based on your risk tolerance and business context, and include remediation tasks in your regular sprint planning. Consider whether several low-severity findings together create a higher risk. Document any accepted risks with appropriate justification.

You can have AWS Continuum propose a code fix for a finding. To do so, see [Remediating a penetration test finding](pt-remediating-findings.md). After you deploy a fix, revalidate the finding. To revalidate, see [Revalidating penetration test findings](pt-revalidating-findings.md).

### Post-quantum cryptography findings
<a name="pt-viewing-findings-pqc"></a>

In a penetration test with an **Application category** of **Web application**, AWS Continuum checks whether each HTTPS target domain accepts post-quantum key exchange over Transport Layer Security (TLS) 1.3. An example is the hybrid key exchange group `X25519MLKEM768`. When one or more target domains don't, AWS Continuum adds a single informational finding that lists those target domains. The finding explains how to enable post-quantum key exchange. It names the security policy to use for an Application Load Balancer or Network Load Balancer listener, or for a Regional custom domain in Amazon API Gateway. The check covers key exchange only. It doesn't check certificates.

By default, the findings list hides informational findings. To see these findings, turn on **Show lower-confidence and Informational findings**.

### Editing a finding
<a name="pt-viewing-findings-edit"></a>

You can edit a finding to correct its details or refine the assessment of AWS Continuum. You can edit the following fields:
+ `name` – The title of the finding
+ `description` – The detailed description of the vulnerability
+ `status` – The current status of the finding
+ `riskType` – The type of security risk
+ `riskLevel` – The severity level: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, or `INFORMATIONAL`
+ `riskScore` – The numeric risk score
+ `reasoning` – The justification for the assigned risk score
+ `attackScript` – The proof-of-concept code that demonstrates the vulnerability
+ `customerNote` – An optional note that explains your rationale for the edit

**To edit a finding**

1. On the details page of the finding, choose the edit icon.

1. Change the fields that you want to edit.

1. Save your changes.

AWS Continuum saves your edits immediately and reflects them in the finding. The finding keeps a version number that increases with each edit.

### Viewing the original version
<a name="pt-viewing-findings-original"></a>

When you edit a finding, a version selector appears in the header of the finding details. You can use it to view the original assessment of AWS Continuum:

1. In the header of the finding details, find the version selector.

1. Choose **Original** to view the finding as AWS Continuum originally produced it.

1. Choose **Latest** to return to the current version with your edits applied.

## Severity ratings and CVSS metrics
<a name="pt-viewing-findings-severity"></a>

AWS Continuum assigns each finding a severity rating, and penetration test findings also include a breakdown of CVSS metrics. Use this reference to interpret those values when you review findings.

Each finding has a color-coded severity badge that shows its risk level:

Critical  
Requires immediate action. Exploitation could lead to system compromise.

High  
Requires prompt attention. Exploitation could result in a significant security impact.

Medium  
Should be addressed in a reasonable timeframe. The finding contributes to the overall security risk.

Low  
Can be addressed as part of regular maintenance. The immediate risk is minimal.

Informational  
For informational purposes. The immediate risk is minimal to none.

The risk reasoning of a finding shows a CVSS metrics breakdown. These metrics explain how AWS Continuum calculated the severity and help you assess the true risk:

Attack Vector (Network \| Adjacent \| Local \| Physical)  
How remotely the attack can be executed

Attack Complexity (Low \| High)  
Whether specialized conditions are required to exploit the vulnerability

Privileges Required (None \| Low \| High)  
The access level that an attacker needs

User Interaction (None \| Required)  
Whether the exploit needs user involvement

Scope  
Whether the vulnerability affects components beyond the vulnerable one

Confidentiality, Integrity, and Availability impact (None \| Low \| High)  
The impact on the security of your system

**Important**  
Findings with a Network attack vector, Low attack complexity, and High confidentiality or integrity impact represent the most dangerous vulnerabilities and require immediate attention.

## Generating a report
<a name="pt-viewing-findings-report"></a>

You can generate a report of a run as a PDF file or as a Markdown file. Use the report to preserve test evidence and share findings with stakeholders. For example, you can share it with an auditor or attach it to an internal risk assessment record. Use the Markdown report with AI tools that help you analyze and fix findings.

The report doesn't establish compliance or certification. Your auditor determines whether the report and your supporting records satisfy the audit requirements of your organization.

You can generate a report for a completed run or, when you need an interim record, for a run that's in progress. A completed run provides the final test window and findings.

**To generate a report**

1. On the run page, choose **Generate PDF report**. For a Markdown report, open the menu next to the button and choose **Generate Markdown report**.

1. In **Report filters**, choose the findings to include. For more information, see the following table.

1. (Optional) Select **Include annotation notes** or **Generate a compliance-ready report**.

1. Choose the generate button.

Filter findings to focus on the issues that are relevant to your review and to reduce the generation time of large reports. A report with many findings can take several minutes to generate. If the report is large, narrow the severity filter first.


| Filter | Findings included | 
| --- | --- | 
| Severity | Findings with the selected severity levels: Critical, High, Medium, Low, or Informational | 
| Confidence | Findings with the selected confidence levels: High, Medium, or Low | 
| Status | Findings with the selected workflow statuses | 
| Risk types | Findings with the selected risk types | 

### Understanding compliance-ready reports
<a name="pt-viewing-findings-report-compliance"></a>

Use a compliance-ready report when you need to give an auditor structured evidence of your penetration testing. The report records when and how you tested, what you tested, what you found, and how your organization responded. You can use it as supporting evidence for audits under the following frameworks:
+ The American Institute of Certified Public Accountants (AICPA) Trust Services Criteria for System and Organization Controls (SOC) 2
+ International Organization for Standardization and International Electrotechnical Commission (ISO/IEC) 27001:2022
+ The Health Insurance Portability and Accountability Act (HIPAA) Security Rule

These frameworks don't require a specific penetration test report. They define control outcomes rather than a required report format. Use the report as one source of evidence within the broader control program of your organization. Neither SOC 2, ISO/IEC 27001:2022, nor the HIPAA Security Rule explicitly requires a penetration test. A penetration test report can provide evidence for the control areas in the following table when its scope and timing match the audited system and period.

The following table explains how auditors can use report evidence. It doesn't replace the framework requirements or the judgment of your auditor.


| Framework and control areas | What an auditor evaluates | Relevant report evidence | 
| --- | --- | --- | 
| AICPA Trust Services Criteria for SOC 2: CC4.1, CC7.1, and CC7.4–CC7.5 | Whether your organization evaluates controls, identifies vulnerabilities, and tracks corrective action. For a Type II examination, the auditor also evaluates whether evidence falls within the examination period. | The test window, scope, methodology, findings, severity ratings, proof-of-concept, and reproduction steps. Reviewer annotations can document your response when you include them. Pair the report with remediation and revalidation records. | 
| ISO/IEC 27001:2022: A.8.8, A.8.25, and A.8.29 | Whether your organization uses planned and documented processes to identify and manage technical vulnerabilities and perform security testing during development and acceptance. | The test scope, methodology, tester-independence statement, vulnerability coverage, findings, and reproduction evidence. Pair the report with your risk-treatment and remediation records. | 
| HIPAA Security Rule: 45 CFR 164.308(a)(1)(ii)(A), 164.308(a)(1)(ii)(B), and 164.308(a)(8) | Whether your organization performs an accurate and thorough risk analysis, manages identified risks, and periodically evaluates its safeguards. | The assessment boundary, test window, findings, severity ratings, and evidence. Pair the report with records of mitigation decisions and follow-up evaluation. | 

The following list describes the content that AWS Continuum adds when you turn on **Generate a compliance-ready report**:
+ **About this report** – Explains that the report provides supporting evidence for security-testing and vulnerability-management controls. It also states the compliance limits of the report.
+ **Methodology** – Describes the testing methodology.
+ **Tester independence** – Identifies the testing service as an automated third-party testing service that operates independently from the builders and operators of the tested system.
+ **Test window** – Shows when the engagement occurred, so that you can align the evidence with an audit or examination period.
+ **Vulnerability coverage** – Lists the vulnerability classes in scope and groups them by category.
+ **Confidentiality** – Marks the report as confidential. You can share it with your auditors and assessors under confidentiality.

The **Tasks Executed** section records the tests that were performed during the engagement. The vulnerability coverage appendix describes the classes in scope. It doesn't state that AWS Continuum tested every class against every endpoint.

### Preparing evidence for an auditor
<a name="pt-viewing-findings-report-evidence"></a>

Before you share a report, confirm that the evidence matches the audit request:
+ Make sure that the target URLs, connected resources, and exclusions match the audited system boundary.
+ Make sure that the test window falls within the period that your auditor requested.
+ Include the severities, confidence levels, statuses, and risk types that your auditor expects.
+ Document who authorized the test and why the tester was appropriate.
+ Include records that show how you handled each applicable finding.
+ Include revalidation results or other follow-up evidence when your auditor requests them.
+ Follow the confidentiality requirements of your organization when you share and store the report.

The report provides point-in-time test evidence. Your vulnerability-management process supplies the management response, remediation ownership, exceptions, and ongoing control evidence that an auditor might also request.

### Including annotation notes
<a name="pt-viewing-findings-report-annotations"></a>

Turn on **Include annotation notes** to add the customer note of each reviewer to its finding. Use notes to capture context such as risk justification, triage decisions, accepted-risk rationale, or remediation status. The report separates the notes that the tested organization added from the assessment of AWS Continuum. For information about adding a note, see [Editing a finding](#pt-viewing-findings-edit).