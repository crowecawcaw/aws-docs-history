

# Compliance validation for AWS Context

To learn whether an AWS service is within the scope of specific compliance programs, see [AWS services in scope by compliance program](http://aws.amazon.com/compliance/services-in-scope/), and choose the compliance program that you are interested in. For general information, see [AWS compliance programs](http://aws.amazon.com/compliance/programs/).

You can download third-party audit reports using AWS Artifact. For more information, see [Downloading reports in AWS Artifact](https://docs.aws.amazon.com/artifact/latest/ug/downloading-documents.html).

Your compliance responsibility when using AWS Context is determined by the sensitivity of your data, your company’s compliance objectives, and applicable laws and regulations. AWS provides the following resources to help with compliance:
+  [Evaluating resources with rules](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config.html) in the * AWS Config Developer Guide* – The AWS Config service assesses how well your resource configurations comply with internal practices, industry guidelines, and regulations.
+  [AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) – This AWS service provides a comprehensive view of your security state within AWS that helps you check your compliance with security industry standards and best practices.
+  [AWS compliance resources](http://aws.amazon.com/compliance/resources/) – This collection of workbooks and guides might apply to your industry and location.

## Compliance programs
<a name="compliance-programs"></a>

Third-party auditors assess the security and compliance of AWS services as part of multiple AWS compliance programs. Whether AWS Context is in scope of a given program, and the current status of that assessment, can change over time.

To find the compliance programs that apply to AWS Context at any time, use the authoritative, continuously updated source rather than a static list in this guide: see [AWS services in scope by compliance program](http://aws.amazon.com/compliance/services-in-scope/) and select the program you need.

## Data residency
<a name="data-residency"></a>

Data-source connectivity is single-Region, but the cross-Region inference described here applies only to the foundation-model calls that AWS Context makes within the geography.

 AWS Context keeps your data within the geography of the AWS Region where your context instance is located. When AWS Context invokes foundation models for extraction or retrieval, it uses cross-Region inference only within that same geography: requests from US Regions are processed only in US Regions, and requests from Europe (Ireland) are processed only in EU Regions.

For data-source Region requirements, see [Cross-Region considerations](what-is-cross-region.md).

## GDPR
<a name="gdpr"></a>

The General Data Protection Regulation (GDPR) governs how organizations protect the personal data of individuals in the European Union. Your GDPR compliance responsibilities when you use AWS Context follow the AWS shared responsibility model. For more information about how AWS helps you meet GDPR requirements, see [The AWS Shared Responsibility Model and GDPR](http://aws.amazon.com/blogs/security/the-aws-shared-responsibility-model-and-gdpr) and [Data Privacy FAQ](http://aws.amazon.com/compliance/data-privacy-faq).