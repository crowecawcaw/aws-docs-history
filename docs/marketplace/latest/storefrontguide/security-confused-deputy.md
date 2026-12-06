

# Cross-service confused deputy prevention

The confused deputy problem is a security issue. Someone who can't take an action tricks a service that can into taking it for them. AWS Marketplace Storefront uses an External ID to stop this for the role in your AWS account.

When you connect a marketplace account, the console makes an External ID. The ID is for your organization and that AWS account. The console puts it in the AWS CloudFormation template. The role's trust policy then requires it with an `sts:ExternalId` condition.

AWS Marketplace Storefront sends the External ID each time it uses the role. So no other organization can use your role. This is true even if it knows the role's Amazon Resource Name (ARN). To keep this protection, don't remove the `sts:ExternalId` condition from the trust policy.

For more information, see [The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html) in the *IAM User Guide*.