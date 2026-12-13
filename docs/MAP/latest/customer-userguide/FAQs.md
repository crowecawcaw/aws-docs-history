

# Frequently asked questions (FAQs)

This section answers the most common questions about MAP in AWS Transform.

## Getting started
<a name="faq-getting-started"></a>

### What are the key benefits of using MAP in AWS Transform for customers?
<a name="faq-key-benefits"></a>

MAP in AWS Transform enables automated tagging for qualifying workloads, faster deal qualification, and seamless collaboration and integration with migration delivery partners with transparency into the deal life cycle and milestone attainment.

### Have the MAP funding policies changed?
<a name="faq-funding-policies"></a>

No. We aren't changing the program, we're changing how partners and customers interact with it with a focus on acceleration and automation. You can review the MAP Partner Funding Benefits guide here.

## Tagging and tracking
<a name="faq-tagging-tracking"></a>

### Is MAP tagging changing for deals executed through MAP in AWS Transform?
<a name="faq-tagging-changing"></a>

Yes. Deals in MAP in AWS Transform use AWS Revenue Measurement resource tagging instead of traditional MAP tags, with a different tag key and value. Partners and customers receive updated tagging instructions in AWS Transform and in the MAP terms.

### Which workloads receive auto-tagging?
<a name="faq-auto-tagging-workloads"></a>

Currently, only the following AWS Transform agents do auto-tagging (scope in parentheses):
+ AWS Transform migration agent (for server/VM rehosting and source code containerization to Amazon ECS/Amazon EKS)
+ AWS Transform Windows modernization agent (for database modernization to Aurora only)

Partners or customers must tag all other workloads manually.

### How does auto-tagging work?
<a name="faq-auto-tagging-how"></a>

The AWS Transform migration agent applies MAP tags to supported workloads as soon as the resources are created. Spend that occurs before a tag is applied does not qualify for MAP credits, so auto-tagging ensures no eligible spend is missed.

For more information, including supported auto-tagging use cases, see the Auto-tagging in AWS Transform section of the [AWS Migration Acceleration Program 2.0 Tagging Guide for AWS Transform](https://docs.aws.amazon.com/MAP/latest/transform-userguide/what-is-service.html).

### Can the customer or partner still tag manually or by using an automated script?
<a name="faq-manual-tagging"></a>

Yes. Partners and customers must manually tag any resources that auto-tagging does not cover. To tag in bulk, add a tag line to AWS CloudFormation, AWS Cloud Development Kit (AWS CDK), AWS Transform MGN (MGN), Cloud Migration Factory, or AWS SAM templates, or use AWS Tag Editor.

For guidance on these AWS tools, see the Tagging with AWS Tools section of the [AWS Migration Acceleration Program 2.0 Tagging Guide for AWS Transform](https://docs.aws.amazon.com/MAP/latest/transform-userguide/what-is-service.html).

### Where can I find the tagging instructions for deals executed through MAP in AWS Transform?
<a name="faq-tagging-instructions"></a>

See the [AWS Migration Acceleration Program 2.0 Tagging Guide for AWS Transform](https://docs.aws.amazon.com/MAP/latest/transform-userguide/what-is-service.html).

### Can a customer with a traditional (current process) MAP 2.0 use MAP in AWS Transform features, such as auto-tagging?
<a name="faq-traditional-contract"></a>

Yes. For guidance on auto-tagging, see the [MAP 2.0 Tagging Instructions](https://docs.aws.amazon.com/MAP/latest/userguide/what-is-service.html).

## Transition
<a name="faq-transition"></a>

### Will my existing MAP agreements or MPEs be affected by the MAP in AWS Transform launch?
<a name="faq-existing-agreements"></a>

No.

### If I started a migration through the traditional process, can I switch to MAP in AWS Transform mid-deal?
<a name="faq-switch-mid-deal"></a>

Yes, for supported migration types. For example, if a VMware server migration is already running in the customer's account with AWS Transform MGN, AWS Transform can detect and ingest the existing workload and manage the migration from that point on. To bring it into MAP in AWS Transform, the customer then creates an engagement and attaches the migration workspace to it.

### What support channels are available if I encounter issues in the MAP in AWS Transform workflow?
<a name="faq-support"></a>

Use the support offering in chat, or contact your account manager for support.