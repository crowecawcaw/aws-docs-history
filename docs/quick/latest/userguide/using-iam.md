

# Using IAM with AWS Quick

AWS Identity and Access Management (IAM) is an AWS service that helps an administrator securely control access to AWS resources. IAM administrators control who can be *authenticated* (signed in) and *authorized* (have permissions) to use AWS Quick resources. IAM is an AWS service that you can use with no additional charge.

In AWS Quick, IAM can provide the identities that people sign in with, and IAM policies grant access to Quick features and resources. With the right policy, users can also provision themselves the first time they sign in.

IAM permissions control access to some sections of the AWS Quick administration console. The following table lists admin actions and whether they require IAM permissions.


| Admin action | IAM permissions required | 
| --- | --- | 
| **Account settings** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Manage assets** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Amazon Q** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Manage subscriptions** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **SPICE capacity** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **Index capacity** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Manage users (view)** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **Manage users > Role groups** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Manage domains** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **Mobile settings** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/negative_icon.png) No | 
| **Manage IP/VPC restrictions** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Manage VPC connections** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Manage OAuth Client Applications** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **KMS keys** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **AWS resources** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Default access policy** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **IAM policy assignments** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **AWS actions** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Extension access** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Custom permissions** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Configure SageMaker** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Brand customization** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Agent customization** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Email customization** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 
| **Quick Usage Metrics** | ![](https://docs.aws.amazon.com/quick/latest/userguide/images/success_icon.png) Yes | 

If you have the AWS Quick admin role, you can perform actions that do not require IAM permissions. To perform actions that require IAM permissions, sign in to the AWS Management Console as an IAM principal with the appropriate `quicksight:*` permissions. You can also perform some admin actions programmatically through the AWS Quick API. For a list of available API operations, see the [AWS Quick API Reference](https://docs.aws.amazon.com/quicksight/latest/APIReference/Welcome.html).

**Topics**
+ [Introduction to IAM concepts](security_iam_concepts.md)
+ [Using Quick with IAM](security_iam_service-with-iam.md)
+ [Passing IAM roles to Quick](passing-iam-roles-to-quick.md)
+ [IAM policy examples for AWS Quick](iam-policy-examples.md)
+ [Letting users add themselves with IAM policies](letting-users-add-themselves-with-iam-policies.md)
+ [Troubleshooting IAM access in AWS Quick](security_iam_troubleshoot.md)