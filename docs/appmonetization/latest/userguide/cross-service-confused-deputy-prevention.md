

# Cross-service confused deputy prevention

The confused deputy problem is a security issue where an entity that doesn't have permission to perform an action can coerce a more-privileged entity to perform the action. In AWS, cross-service impersonation can result in the confused deputy problem. Cross-service impersonation can occur when one service (the *calling service*) calls another service (the *called service*). The calling service can be manipulated to use its permissions to act on another customer's resources in a way it should not otherwise have permission to access. To prevent this, AWS provides tools that help you protect your data for all services with service principals that have been given access to resources in your account.

The only role that AWS App Monetization assumes in your account is the cost-tracking role that you pass in `CreateApp` or `UpdateApp`. When AWS App Monetization assumes that role, it sets the `aws:SourceAccount` value to your AWS account ID and the `aws:SourceArn` value to the ARN of the app that the role was configured for. Use both condition keys in the role's trust policy. Then the role can be assumed only for your account's apps. If you use both keys, the `aws:SourceAccount` value and the account in the `aws:SourceArn` value must use the same account ID when used in the same policy statement.

The most effective way to protect against the confused deputy problem is to use the `aws:SourceArn` condition key with the full ARN of the app. If you don't know the app ARN yet, or if you want one role to serve several apps, use `aws:SourceArn` with a wildcard for the app ID, for example `arn:aws:appmonetization:us-east-2:111122223333:apps/*`.

The following example shows a trust policy for a cost-tracking role that can be assumed by AWS App Monetization only for apps in account `111122223333` in the US East (Ohio) Region.

```json
{
  "Version": "2012-10-17",
  "Statement": {
    "Sid": "ConfusedDeputyPreventionExamplePolicy",
    "Effect": "Allow",
    "Principal": {
      "Service": "appmonetization.amazonaws.com"
    },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": {
        "aws:SourceAccount": "111122223333"
      },
      "ArnLike": {
        "aws:SourceArn": "arn:aws:appmonetization:us-east-2:111122223333:apps/*"
      }
    }
  }
}
```