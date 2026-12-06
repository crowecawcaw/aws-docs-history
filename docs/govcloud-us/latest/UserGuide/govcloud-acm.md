

# AWS Certificate Manager in AWS GovCloud (US)

AWS Certificate Manager (ACM) makes it easy to provision, manage, and deploy SSL/TLS certificates on AWS managed resources.

## Region availability
<a name="region-availability"></a>

 AWS Certificate Manager is available in the following AWS GovCloud (US) Regions:
+  AWS GovCloud (US-East) 
+  AWS GovCloud (US-West) 

## How AWS Certificate Manager differs
<a name="feature-diffs"></a>

The following differences apply to AWS Certificate Manager:
+ ACM plans is not available.
+ HTTP Validation is not available.

## Documentation
<a name="govcloud-acm-docs"></a>
+  [AWS Certificate Manager documentation](https://docs.aws.amazon.com/documentation/acm/) 

## Export-controlled content
<a name="itar-boundary"></a>

For AWS Services architected within the AWS GovCloud (US) Regions, the following list explains how certain components of data may leave the AWS GovCloud (US) Regions in the normal course of the service offerings. The list can be used as a guide to help meet applicable customer compliance obligations. Data not included in the following list remains within the AWS GovCloud (US) Regions.
+ No export-controlled data may be entered, stored, or processed by AWS Certificate Manager. For example, domain names specified for certificates are not permitted to contain export-controlled data. For example, do not enter export-controlled data into the **DomainName** or **SubjectAlternativeNames** fields when requesting a certificate.