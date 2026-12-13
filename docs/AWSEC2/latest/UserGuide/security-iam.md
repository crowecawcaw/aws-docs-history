

# Identity and access management for Amazon EC2

AWS Identity and Access Management (IAM) is an AWS service that helps an administrator securely control access to AWS resources. IAM administrators control who can be *authenticated* (signed in) and *authorized* (have permissions) to use Amazon EC2 resources. IAM is an AWS service that you can use with no additional charge.

Your security credentials identify you to services in AWS and grant you access to AWS resources, such as your Amazon EC2 resources. You can use features of Amazon EC2 and IAM to allow other users, services, and applications to use your Amazon EC2 resources without sharing your security credentials. You can use IAM to control how other users use resources in your AWS account, and you can use security groups to control access to your Amazon EC2 instances. You can choose to allow full or limited use of your Amazon EC2 resources.

If you are a developer, you can use IAM roles to manage the security credentials needed by the applications that you run on your EC2 instances. After you attach an IAM role to your instance, your applications running on the instance can retrieve the credentials from the Instance Metadata Service (IMDS).

For best practices for securing your AWS resources using IAM, see [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) in the *IAM User Guide*.

**Topics**
+ [Identity-based policies for Amazon EC2](iam-policies-for-amazon-ec2.md)
+ [Example policies to control access the Amazon EC2 API](ExamplePolicies_EC2.md)
+ [Example policies to control access to the Amazon EC2 console](iam-policies-ec2-console.md)
+ [AWS managed policies for Amazon EC2](security-iam-awsmanpol.md)
+ [Using service-linked roles for Amazon EC2 Organizations integration](using-service-linked-roles-ec2-organizations.md)
+ [IAM roles for Amazon EC2](iam-roles-for-amazon-ec2.md)