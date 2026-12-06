

# Viewing AWS Assurance usage and charges

You can view your AWS Assurance usage in AWS Billing and Cost Management. To view your usage, use AWS Cost Explorer or AWS Cost and Usage Reports, and filter by usage type. For more information about pricing, see [AWS Assurance pricing](https://aws.amazon.com/assurance/pricing/).


| Usage type | Unit | Measures | 
| --- | --- | --- | 
|  `REGION-ComplianceAutomation-Basic-Assessments`  | Assurance Processing Units (APUs) | Each assessment of a control. AWS Assurance records the usage when the assessment finishes, based on the number of resources that it evaluated for the control. | 
|  `REGION-ComplianceAutomation-Basic-EvidenceStorage`  | GB-month | The evidence that AWS Assurance stores for each account, measured hourly. | 

In each usage type, `REGION` is a short code for the AWS Region where you use AWS Assurance.

A framework in continuous mode can use more APUs than a framework on the daily schedule, because AWS Assurance assesses its controls each time that it detects a change. You aren’t charged for an assessment that fails because of a problem on the AWS Assurance side.