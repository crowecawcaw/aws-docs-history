

# Overview

*Sanjay Umap, Senior Solutions Architect*

This guide shows you how to deploy the HIPAA Technical Safeguards defined in [45 CFR §164.312](https://www.ecfr.gov/current/title-45/section-164.312) as AWS Cloud Development Kit (AWS CDK) infrastructure code, as five composable, independently testable stacks. Each stack maps the infrastructure that protects electronic protected health information (ePHI) to a specific safeguard, so every control is auditable code: reviewable in a pull request, testable in continuous integration (CI), and traceable to the regulation it implements.

The solution comprises five stacks, each mapped to one or more HIPAA Technical Safeguards:
+ NetworkStack – [§164.312(e)(1)](https://www.ecfr.gov/current/title-45/section-164.312) transmission security.
+ SecurityStack – [§164.312(a)(2)(iv)](https://www.ecfr.gov/current/title-45/section-164.312) encryption, (b) audit controls, and (c)(2) integrity.
+ AuthStack – [§164.312(a)(1)](https://www.ecfr.gov/current/title-45/section-164.312) access control and (d) authentication.
+ DataStack – [§164.312(a)(2)(iv)](https://www.ecfr.gov/current/title-45/section-164.312), (c)(1) integrity, and (e)(1) transmission.
+ AppStack – HTTPS-only Application Load Balancer and AWS Fargate tasks in private subnets.

**Topics**
+ [Why deploy HIPAA Technical Safeguards as code?](#why-safeguards-as-code)
+ [How is the solution architected?](#solution-overview)

## Why deploy HIPAA Technical Safeguards as code?
<a name="why-safeguards-as-code"></a>

Your compliance team hands you a 40-page HIPAA gap analysis. Your security architect translates it into a spreadsheet of controls. Six months later, you discover that a developer launched an unencrypted Amazon Relational Database Service (Amazon RDS) instance in production. Nobody caught it until the next audit. The controls existed on paper but not in the infrastructure.

This gap between compliance documentation and running infrastructure is where most HIPAA programs fail. Manual configuration introduces drift. Console changes bypass review. When it is time to prove compliance, you assemble evidence from screenshots rather than from the infrastructure definition itself.

With the AWS Cloud Development Kit, you can express each HIPAA Technical Safeguard as a typed construct, enforce it at synthesis time, and deploy it through a repeatable pipeline. Every control becomes auditable code: reviewable in a pull request, testable in CI, and traceable to the specific section of [45 CFR §164.312](https://www.ecfr.gov/current/title-45/section-164.312) it satisfies.

## How is the solution architected?
<a name="solution-overview"></a>

End users connect over HTTPS to an Application Load Balancer (ALB) in a public subnet. The ALB authenticates requests through Amazon Cognito before forwarding them to Amazon Elastic Container Service (Amazon ECS) tasks running on AWS Fargate in a private subnet. The application tier communicates with Amazon RDS PostgreSQL and Amazon Simple Storage Service (Amazon S3) in an isolated data tier. AWS Key Management Service (AWS KMS) encrypts all data at rest, and AWS CloudTrail records every API call to a tamper-evident audit bucket.

The following diagram shows the solution architecture for a HIPAA-eligible application with five AWS CDK stacks:

![End users connect over HTTPS to an Application Load Balancer in a public subnet. The load balancer authenticates requests through Amazon Cognito, then forwards them to Amazon ECS tasks on AWS Fargate in a private subnet. The application tier connects to Amazon RDS for PostgreSQL and Amazon S3 in an isolated data tier. AWS KMS encrypts data at rest and AWS CloudTrail records API calls to a tamper-evident audit bucket.](https://docs.aws.amazon.com/cross-service/latest/hipaa-safeguards-as-code/images/hipaa-architecture-diagram.png)


The architecture separates into five stacks, each addressing one or more Technical Safeguard standards:

1. NetworkStack – VPC segmentation, VPC endpoints, and flow logs ([§164.312(e)(1)](https://www.ecfr.gov/current/title-45/section-164.312) transmission security)

1. SecurityStack – KMS encryption keys and AWS CloudTrail audit logging ([§164.312(a)(2)(iv)](https://www.ecfr.gov/current/title-45/section-164.312) encryption, (b) audit controls, (c)(2) integrity)

1. AuthStack – Amazon Cognito user pool with MFA and least-privilege AWS Identity and Access Management (IAM) roles ([§164.312(a)(1)](https://www.ecfr.gov/current/title-45/section-164.312) access control, (d) authentication)

1. DataStack – Encrypted Amazon RDS and Amazon S3 with enforced TLS ([§164.312(a)(2)(iv)](https://www.ecfr.gov/current/title-45/section-164.312), (c)(1) integrity, (e)(1) transmission)

1. AppStack – ALB with HTTPS-only listeners and AWS Fargate tasks in private subnets

This separation matters for two reasons. First, each stack can be reviewed and approved by the team responsible for that control domain. Your network team owns NetworkStack, and your security team owns SecurityStack. Second, the stacks compose through typed interfaces, so a misconfigured dependency fails at compile time rather than in production.