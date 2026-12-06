

# Reviewing assessment results

Each assessment records why a control passed or failed. The AI evaluator, the assessment engine in AWS Assurance, writes these results when it assesses a control. Review them to understand a result before you fix a gap or share the result with an auditor.

In the web application, choose **View report** for a control to see these results. During an assessment of the control, the control shows **View assessment journal** in place of **View report**.

The following table lists the types of assessment results and when to use each one.


| Result | When to use it | API operation | What it shows | 
| --- | --- | --- | --- | 
| Requirement rationale | To learn why a requirement is met or not met. |  `GetControlStatus` (the `rationale` field of each entry in `requirementStatuses`) | The AI evaluator’s explanation of the result for each atomic requirement in the control. | 
| Annotations | To learn how a piece of evidence affected the result. |  `ListAssessmentAnnotations` for an assessment, or `ListEvidenceAnnotations` for one version of a piece of evidence | Notes that the AI evaluator attaches to each piece of evidence that it used. Each note records how the evidence relates to the control’s requirements. | 
| Assessment journal | To follow an assessment while it runs, or to see how the AI evaluator reached its result. |  `ListAssessmentJournalRecords`  | A record of each step of an assessment, grouped by phase: gathering context, evaluating, auditing, and finalizing. | 