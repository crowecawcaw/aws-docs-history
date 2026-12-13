

# AWSGlueCatalogSyncServiceRole

**Description**: Policy for the AWS Glue catalog sync service role, which allows AWS Glue to read catalog metadata, publish lineage events, and write crawler logs to Amazon CloudWatch Logs

`AWSGlueCatalogSyncServiceRole` is an [AWS managed policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#aws-managed-policies).

## Using this policy
<a name="AWSGlueCatalogSyncServiceRole-how-to-use"></a>

You can attach `AWSGlueCatalogSyncServiceRole` to your users, groups, and roles.

## Policy details
<a name="AWSGlueCatalogSyncServiceRole-details"></a>
+ **Type**: Service role policy 
+ **Creation time**: December 07, 2026, 17:17 UTC 
+ **Edited time:** December 07, 2026, 17:17 UTC
+ **ARN**: `arn:aws:iam::aws:policy/service-role/AWSGlueCatalogSyncServiceRole`

## Policy version
<a name="AWSGlueCatalogSyncServiceRole-version"></a>

**Policy version:** v1 (default)

The policy's default version is the version that defines the permissions for the policy. When a user or role with the policy makes a request to access an AWS resource, AWS checks the default version of the policy to determine whether to allow the request. 

## JSON policy document
<a name="AWSGlueCatalogSyncServiceRole-json"></a>

```json
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Sid" : "ReadFederatedCatalog",
      "Effect" : "Allow",
      "Action" : "glue:GetCatalog",
      "Resource" : [
        "arn:aws:glue:*:*:catalog",
        "arn:aws:glue:*:*:catalog/*"
      ],
      "Condition" : {
        "StringEquals" : {
          "aws:ResourceAccount" : "${aws:PrincipalAccount}"
        }
      }
    },
    {
      "Sid" : "WriteCrawlerLogs",
      "Effect" : "Allow",
      "Action" : [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource" : [
        "arn:aws:logs:*:*:log-group:/aws-glue/crawlers",
        "arn:aws:logs:*:*:log-group:/aws-glue/crawlers:*"
      ]
    },
    {
      "Sid" : "PublishLineageEvents",
      "Effect" : "Allow",
      "Action" : "glue:PostLineageEvent",
      "Resource" : "*"
    }
  ]
}
```

## Learn more
<a name="AWSGlueCatalogSyncServiceRole-learn-more"></a>
+ [Create a permission set using AWS managed policies in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) 
+ [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) 
+ [Understand versioning for IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-versioning.html)
+ [Get started with AWS managed policies and move toward least-privilege permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-use-aws-defined-policies)