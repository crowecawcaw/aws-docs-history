

# Assessment reports in AWS Assurance

An assessment report records the compliance readiness of one framework in a project, or of one control, at a point in time. Share it with auditors or customers as supporting evidence. When you export a report from the web application, you get a .zip file that contains the Portable Document Format (PDF) report, the evidence files for each control, and a manifest of the files.

The report contains an overview with the readiness score and scope, followed by a section for each control. Each control section lists the requirements, the evidence for the control, and any not-applicable justification.

**Topics**
+ [Export a report](#assessment-reports-export)
+ [Availability and failures](#assessment-reports-limits)

## Export a report
<a name="assessment-reports-export"></a>

 **To export a report in the web application** 

1. Open the framework or control for which you want a report.

1. Choose **Export assessment report**.

You get a .zip file with the PDF, the evidence files for each control, and a `manifest.csv` file that lists them.

 **To export a report with the API** 

1. Call `StartAssessmentReportExport` to start the export. To report on one control, include `controlIds`. If an export for the same scope is already in progress, you get the `exportId` of that export.

1. Call `GetAssessmentReportExport` until `status` is `COMPLETED` or `FAILED`.

1. Call `GetAssessmentReportContent` to get the PDF.

## Availability and failures
<a name="assessment-reports-limits"></a>

You can get a completed report for at least 12 hours after you start the export. To get it again after that, start a new export. AWS Assurance doesn’t keep a list of past exports.

If an export fails, `failureReason` is `ENCRYPTED_CONTENT_UNREADABLE` or `SYSTEM_ERROR`. For `ENCRYPTED_CONTENT_UNREADABLE`, restore access to the environment’s customer managed key. Then start a new export.

If the environment uses a customer managed key, you need permission to use that key to get the report. For the IAM actions, see [Actions defined by AWS Assurance](security-iam-actions.md).