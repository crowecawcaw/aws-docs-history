

# Amazon Bedrock in AWS GovCloud (US)

Amazon Bedrock provides a broad set of capabilities you need to build generative AI applications, simplifying development while maintaining privacy and security. You can easily experiment with Foundation Models (FMs) and privately customize them. Since Amazon Bedrock is serverless, you don’t have to manage any infrastructure, and you can securely integrate and deploy generative AI capabilities into your applications.

## Region availability
<a name="region-availability"></a>

 Amazon Bedrock is available in the following AWS GovCloud (US) Regions:
+  AWS GovCloud (US-East) 
+  AWS GovCloud (US-West) 

## How Amazon Bedrock differs
<a name="feature-diffs"></a>

The following differences apply to Amazon Bedrock:
+  Amazon Bedrock Data Automation is not available in AWS GovCloud (US-East).
+  Amazon Bedrock Marketplace is not available.
+ Prompt Optimization (APO) is not available.
+ Reinforcement Learning is not available.
+ Model availability for all regions, including AWS GovCloud (US), is available at [Regional availability by models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html).
+ FedRAMP Class D certification and DoD CSP SRG IL-4 and IL-5 approvals are available at [Amazon Bedrock models - FedRAMP and DoD CSP SRG (IL4/IL5) certification status](https://aws.amazon.com/compliance/services-in-scope/FedRAMP/amazon-bedrock-models/).
+ Access to OpenAI closed-weight models in AWS GovCloud (US) is controlled through a limited AWS Marketplace listing. To request access, contact OpenAI through the [OpenAI listing in AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-lmbk4sopcjyi4).

## Documentation
<a name="govcloud-docs-50"></a>
+  [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) 

## Export-controlled content
<a name="govcloud-itar-content-89"></a>

For AWS Services architected within the AWS GovCloud (US) Regions, the following list explains how certain components of data may leave the AWS GovCloud (US) Regions in the normal course of the service offerings. The list can be used as a guide to help meet applicable customer compliance obligations. Data not included in the following list remains within the AWS GovCloud (US) Regions.

The following customer-defined metadata may leave the AWS GovCloud (US) Regions only when the customer asks AWS to investigate a reported issue:
+ Custom model metadata
+ Provisioned throughput metadata for the no-commit option

Amazon Bedrock model evaluation metadata is not permitted to contain export-controlled data. This metadata includes all configuration data that you enter when creating an Amazon Bedrock model evaluation job, such as the following:
+ Inference configuration
+ Evaluation configuration
+  IAM role Amazon Resource Names
+  Amazon S3 bucket names and object prefixes
+ Resource tags