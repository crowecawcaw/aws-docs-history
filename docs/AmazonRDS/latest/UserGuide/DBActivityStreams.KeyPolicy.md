

# Key policy for database activity streams

We recommend using the `aws:SourceArn` and `aws:SourceAccount` global condition context keys in the key policy of the AWS KMS key that you use for database activity streams. This is the most effective way to protect against the confused deputy problem. For more information, see [Preventing cross-service confused deputy problems](cross-service-confused-deputy-prevention.md).

For `aws:SourceArn`, Amazon RDS uses the ARN of the DB instance, for example `arn:aws:rds:us-east-1:0123456789012:db:my-instance`. For `aws:SourceAccount`, it uses the AWS account ID that owns the DB instance.

Use the following key policy only on a KMS key that only database activity streams use. Replace `{{account-id}}` with your AWS account ID and `{{region}}` with your AWS Region. The following key policy example denies requests that AWS services make on behalf of other AWS accounts or of resources other than your DB instances.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableIAMUserPermissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::{{account-id}}:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "DenyServiceRequestsFromOtherAccounts",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "kms:*",
      "Resource": "*",
      "Condition": {
        "Bool": {
          "aws:PrincipalIsAWSService": "true"
        },
        "Null": {
          "aws:SourceAccount": "false"
        },
        "StringNotEquals": {
          "aws:SourceAccount": "{{account-id}}"
        }
      }
    },
    {
      "Sid": "DenyServiceRequestsFromOtherInstances",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "kms:*",
      "Resource": "*",
      "Condition": {
        "Bool": {
          "aws:PrincipalIsAWSService": "true"
        },
        "Null": {
          "aws:SourceArn": "false"
        },
        "ArnNotLike": {
          "aws:SourceArn": "arn:aws:rds:{{region}}:{{account-id}}:db:*"
        }
      }
    }
  ]
}
```