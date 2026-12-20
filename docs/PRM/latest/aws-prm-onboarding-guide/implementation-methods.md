

# Implementation Methods

AWS Revenue Measurement supports the following implementation methods. Start by choosing a product-level method based on your product type and where your product's components reside (your partner-owned account, your customer's account, or both). Then, if you need deal-level attribution, layer deal-level attribution on top of your product-level implementation.

You can implement multiple product-level methods simultaneously. For example, an AMI product can use [AWS Marketplace Metering](marketplace-metering.md) for automatic Amazon EC2 attribution, and [User Agent string](user-agent-string.md) for attribution on additional AWS services the product uses.

## Methods Overview
<a name="methods-overview"></a>


| Method | Description | Best for | 
| --- | --- | --- | 
| [AWS Marketplace Metering](marketplace-metering.md) | Automatic revenue attribution through AWS Marketplace product metadata. | Amazon Machine Image (AMI) products (Amazon EC2) and Machine Learning (ML) products (Amazon SageMaker AI) listed on AWS Marketplace | 
| [Resource Tagging](resource-tagging.md) | Tag AWS resources with your product code using the tag key format aws-apn-id-{{partner-central-aws-account-id}} (for example, aws-apn-id-012345678901). For details, see [Constructing Your Tag Key and Value](manual-tagging.md#tag-key-construction). | SaaS, Professional Services, and supported AWS Marketplace listing product type where you can tag AWS resources | 
| [User Agent String](user-agent-string.md) | Include a User Agent string with your product code in AWS API/CLI calls using format APN\_1.1/pc\_{{YOUR-PRODUCT-CODE}}$ | Products that make regular AWS API/CLI calls; AMI/ML products that need attribution beyond Amazon EC2 and Amazon SageMaker AI | 
| [Identity Tagging](identity-tagging.md) | Tag the IAM role or user in your account that assumes roles in customer accounts using the tag key format aws-apn-id-{{partner-central-aws-account-id}}. Revenue from billable AWS resources it acts on through those roles is attributed to your product. | Partners that operate in customer accounts via IAM roles or users | 
| [Account Tagging for SaaS products](account-tagging.md) | Tag each AWS account(s) that you own and dedicate to a single SaaS product (through AWS Organizations) using the tag key format aws-apn-id-{{partner-central-aws-account-id}}. All included service usage in that account is attributed to your product. | SaaS products on AWS Marketplace hosted in partner-owned accounts, where each account is dedicated to a single product | 

**Note**  
Product-level implementation using one or more of these methods is a prerequisite for [deal-level revenue attribution](#deal-level-revenue-attribution) (see below).

## Choosing the Right Method
<a name="choosing-method"></a>

Use the following table to choose a product-level method based on where your product's components reside. To attribute revenue to specific offers or opportunities, see [Deal-Level Revenue Attribution](#deal-level-revenue-attribution).



- **Partner account**
  - **When to use it:** Static infrastructure that you deploy once and that runs long-term / **Implementation method:** [Resource Tagging](resource-tagging.md)
  - **When to use it:** Your solution makes frequent, regular AWS API/CLI calls / **Implementation method:** [User Agent string](user-agent-string.md)
  - **When to use it:** Each partner-owned account hosts a single SaaS product / **Implementation method:** [Account Tagging for SaaS products](account-tagging.md)

- **Customer account**
  - **When to use it:** Automatic for Amazon EC2 (AMI products) and Amazon SageMaker AI (ML products). For other AWS services, add a User Agent string / **Implementation method:** [AWS Marketplace Metering](marketplace-metering.md)
  - **When to use it:** You deploy with Infrastructure as Code templates (CloudFormation, CDK, Terraform) and the customer allows partner tags, or the customer tags resources for you / **Implementation method:** [Resource Tagging](resource-tagging.md)
  - **When to use it:** Your solution makes ongoing, regular AWS API/CLI calls (read calls count too), or the customer has strict tag policies. See [included services](included-aws-services.md) and API actions. / **Implementation method:** [User Agent string](user-agent-string.md)
  - **When to use it:** You work in customer accounts through an IAM role or user to manage, deploy, invoke, or read billable AWS resources / **Implementation method:** [Identity Tagging](identity-tagging.md)

- **Hybrid (partner \+ customer accounts)**
  - **When to use it:** Automatic for AMI/ML components that customers buy and use through AWS Marketplace / **Implementation method:** [AWS Marketplace Metering](marketplace-metering.md)
  - **When to use it:** Taggable resources in either account / **Implementation method:** [Resource Tagging](resource-tagging.md)
  - **When to use it:** Your solution makes regular AWS API/CLI calls in either account / **Implementation method:** [User Agent string](user-agent-string.md)
  - **When to use it:** Tag the partner-account role that assumes customer roles, or the customer-side role. This covers billable actions and CloudFormation, CDK, or Terraform deployments / **Implementation method:** [Identity Tagging](identity-tagging.md)
  - **When to use it:** Partner-hosted components, if each partner-owned account hosts a single product / **Implementation method:** [Account Tagging for SaaS products](account-tagging.md)



**Note**  
**Not applicable:** AWS Marketplace Metering and Identity Tagging don't apply to workloads that run only in partner accounts. Account Tagging for SaaS doesn't apply to workloads that run only in customer accounts.

## Deal-Level Revenue Attribution
<a name="deal-level-revenue-attribution"></a>

Deal-level attribution maps your product-level attributed revenue to specific AWS Marketplace offers and APN Customer Engagements (ACE) opportunities for which you request AWS deal-level incentives.

**Prerequisite:** Implement product-level AWS Revenue Measurement first, using one of the methods in [Choosing the Right Method](#choosing-method). Deal-level attribution uses revenue that your product-level implementation already measures. No rework is required for products that are already enabled.

**Choose a deal-level approach**


| Where components reside | Product type | Recommended approach | Use a [Revenue Attribution ID](revenue-attribution-id.md) when... | 
| --- | --- | --- | --- | 
| Partner account | SaaS | Marketplace Revenue Share. Declare the share of your product's revenue that transacts through AWS Marketplace as a go-to-market channel, per product or product group. AWS automatically calculates attributed revenue for each active Marketplace offer and agreement. |  1. You need to override the automated offer-level calculation workflow for upcoming months, or<br />2. You need to attribute revenue to an ACE opportunity for components hosted in your own AWS account  | 
| Customer account | SaaS, AMI/ML, Professional Services, or other product types | Automated opportunity attribution. Before launching an opportunity, attach your Revenue Measurement-enabled AWS Marketplace product listing and specify the customer's AWS account ID where Revenue Measurement is implemented directly on the ACE opportunity. AWS attributes product-level revenue in those accounts specified on the opportunity. |  1. You need to override automated opportunity attribution, or<br />2. You need to split revenue across multiple overlapping active ACE opportunities where you are selling the same Product to the same customer using attributed revenue allocation percentages (Marketplace Revenue Share doesn't apply)  | 
| Hybrid | SaaS with partner- and customer-hosted components | Both. Marketplace Revenue Share for partner-hosted components; ACE opportunity linking for customer-account components. | You need to override automated calculations, or attribute partner-hosted revenue to an ACE opportunity | 

**Note**  
Marketplace Revenue Share applies only to SaaS products listed on AWS Marketplace. For components hosted in partner-owned accounts, deal-level revenue insights are available in the Attributed Revenue dashboard's AWS attributed revenue by offers and opportunities table.

**Note**  
For components hosted in customer accounts, Partners don't see deal-level attributed revenue. The Attributed Revenue dashboard in AWS Partner Central provides aggregated product-level and AWS service-level attributed revenue for a given month.