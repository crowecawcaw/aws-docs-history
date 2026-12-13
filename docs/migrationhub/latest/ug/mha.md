

AWS Migration Hub and AWS Application Discovery Service retire on March 31, 2027. To keep your migrations moving forward, move to AWS Transform. With AWS Transform, you can accelerate and simplify transforming infrastructure, applications, and code by using AI agents. For more information about AWS Transform, see [AWS Transform](https://aws.amazon.com/transform) on the AWS website.

# AWS Migration Hub Automation

**Note**  
The AWS Migration Hub Automation feature is in preview release. It is available in US East (N. Virginia). To use this feature, you must set your AWS Region to US East (N. Virginia). You must also set the AWS Migration Hub home Region to US East (N. Virginia). For instructions on how to set the AWS Migration Hub home Region, see [Managing your AWS Migration Hub home Region](home-region.md).  
This is pre-release documentation. Both the AWS Migration Hub Automation feature and the documentation are subject to change.

AWS Migration Hub makes it possible to automate migration tasks. The core concept in this feature is the automation unit, which is a discrete set of actions that run automatically when you run the unit. Migration Hub provides a set of automation units, which are referred to as managed automation units. In addition to those managed units, you can create your own custom automation units. The topics in this section describe each of the managed automation units, as well as how to create custom units, and how to run any kind of automation unit.

**Topics**
+ [Managed AWS Migration Hub automation units](mha-managed-units.md)
+ [Custom AWS Migration Hub automation units](mha-custom-units.md)
+ [Automation runs in AWS Migration Hub](mha-runs.md)
+ [IAM roles and permissions for AWS Migration Hub automation units](mha-iam-roles.md)
+ [Associating an IAM role with an AWS Migration Hub automation unit](associate-role-with-unit.md)