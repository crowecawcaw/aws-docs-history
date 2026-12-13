

# Cross-service confused deputy prevention

The confused deputy problem is a security issue where an entity that doesn't have permission to perform an action can coerce a more-privileged entity to perform the action. In AWS, cross-service impersonation can result in the confused deputy problem. Cross-service impersonation can occur when one service (the *calling service*) calls another service (the *called service*). The calling service can be manipulated to use its permissions to act on another customer's resources in a way it should not otherwise have permission to access. To prevent this, AWS provides tools that help you protect your data for all services with service principals that have been given access to resources in your account.

API Gateway and API Portal access resources in your account through service-linked roles (`AWSServiceRoleForAPIGateway` and `AWSServiceRoleForAPIPortal`). A service-linked role can be assumed only by its service principal, and only within the account that owns the role, so the `aws:SourceArn` and `aws:SourceAccount` condition keys aren't needed in its trust policy. You don't create these roles yourself.

When a resource-based policy lets API Gateway call one of your resources directly, such as a policy that allows API Gateway to invoke a Lambda function, API Gateway provides the `aws:SourceArn` condition key. Its value is an `execute-api` ARN in your API, such as the ARN of the method or route that made the call. Use it to limit the permission to your API. The following example policy statement lets API Gateway invoke a function only for requests to a specific API in your account.

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "apigateway.amazonaws.com" },
  "Action": "lambda:InvokeFunction",
  "Resource": "arn:aws:lambda:us-east-1:{{111122223333}}:function:{{my-function}}",
  "Condition": {
    "ArnLike": { "aws:SourceArn": "arn:aws:execute-api:us-east-1:{{111122223333}}:{{api-id}}/*" }
  }
}
```

API Gateway doesn't provide the `aws:SourceArn` or `aws:SourceAccount` condition keys when it assumes an IAM role that you create in order to deliver logs to CloudWatch, call an integration, or invoke a Lambda authorizer. These roles are the CloudWatch logging role for your account, integration credentials, and Lambda authorizer credentials. Don't add conditions on these keys to the trust policy of these roles. If you do, API Gateway can't assume the role, and it stops delivering logs or fails the requests that use the role.

To limit how these roles are used:
+ Use a separate role for each purpose, and grant each role only the permissions that its purpose needs.
+ Control who can create and update APIs, integrations, authorizers, and account settings, because these operations decide which role API Gateway uses.
+ For the CloudWatch logging role, API Gateway accepts only a role in your own account.

For more information, see [The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html) in the *IAM User Guide*.