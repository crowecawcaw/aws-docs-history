

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Logging the AWS Partner Central Marketing API

 [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) is a service that enables governance, compliance, operational auditing, and risk auditing of your AWS account. With AWS CloudTrail, you can log, continuously monitor, and retain account activity related to actions across your AWS infrastructure. AWS Partner Central Marketing API activity is recorded as events in CloudTrail. You can create a trail, a configuration that enables delivery of events as log files to an Amazon S3 bucket.

## Overview
<a name="overview-marketing"></a>

The AWS Partner Central Marketing API, which powers Demand Center, is integrated with AWS CloudTrail, a service that provides a record of actions taken by a user, role, or an AWS service in AWS Partner Central. CloudTrail captures all API calls for the AWS Partner Central Marketing API as events. The calls captured include calls from the AWS Partner Central console and from code calls to the AWS Partner Central Marketing API operations.

If you create a trail, you can enable continuous delivery of CloudTrail events to an Amazon S3 bucket, including events for the AWS Partner Central Marketing API. If you don't configure a trail, you can still view the most recent events in the CloudTrail console in **Event history**.

Using the information collected by CloudTrail, you can determine the request that was made to the AWS Partner Central Marketing API, the IP address from which the request was made, who made the request, when it was made, and additional details.

The following AWS Partner Central Marketing API actions are logged in CloudTrail:
+ `CreateCampaign`
+ `GetCampaign`
+ `ListCampaigns`
+ `UpdateCampaign`
+ `DeleteCampaign`
+ `BatchCreateCampaignAsset`
+ `GetCampaignAsset`
+ `ListCampaignAssets`
+ `UpdateCampaignAsset`
+ `DeleteCampaignAsset`
+ `StartCampaignAssetActivationTask`
+ `GetCampaignAssetActivationTask`
+ `DeactivateCampaignAsset`
+ `StartCampaignAssetExportTask`
+ `GetCampaignAssetExportTask`
+ `SearchCampaignTemplates`
+ `CreateSocialConnectionAuthorizationUrl`
+ `ListSocialConnections`
+ `DeleteSocialConnection`
+ `TagResource`
+ `UntagResource`
+ `ListTagsForResource`

## Understanding AWS Partner Central Marketing API log file entries
<a name="understanding-aws-partner-central-marketing-log-file-entries"></a>

A trail is a configuration that enables delivery of events as log files to an Amazon S3 bucket. When your trail tracks AWS Partner Central Marketing API events, CloudTrail processes the events as log files across all the regions. Each log file can contain one or more events.

The following JSON example shows a CloudTrail log entry that demonstrates the `CreateCampaign` action on the AWS Partner Central Marketing API:

```json
{
    "eventVersion": "1.11",
    "userIdentity": {
        "type": "IAMUser",
        "principalId": "AIDACKCEVSQ6C2EXAMPLE",
        "arn": "arn:aws:iam::111122223333:user/CloudTrailTestUser",
        "accountId": "111122223333",
        "accessKeyId": "AKIAEXAMPLEKEY",
        "userName": "CloudTrailTestUser"
    },
    "eventTime": "2026-06-02T11:53:54Z",
    "eventSource": "partnercentral-marketing.amazonaws.com",
    "eventName": "CreateCampaign",
    "awsRegion": "us-east-1",
    "sourceIPAddress": "10.0.0.1",
    "userAgent": "aws-sdk-java/2.20.0",
    "requestParameters": {
        "catalog": "AWS",
        "name": "my-campaign",
        "clientToken": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111"
    },
    "responseElements": {
        "id": "abc123def456",
        "arn": "arn:aws:partnercentral:us-east-1:111122223333:catalog/AWS/campaign/abc123def456"
    },
    "requestID": "5ce2f907-3850-412a-b1a4-r012r1234567",
    "eventID": "80b39b72-eefe-4578-8db0-01ee2e34ee56",
    "readOnly": false,
    "eventType": "AwsApiCall",
    "recipientAccountId": "111122223333"
}
```

In this example, the `CreateCampaign` action was called by the IAM user named CloudTrailTestUser. The action was called in the *us-east-1* AWS Region, and the request was made on June 2, 2026 at 11:53:54 UTC. A new campaign was created with the ID `abc123def456`.

## Fields in AWS Partner Central Marketing API log file entries
<a name="fields-in-aws-partner-central-marketing-log-file-entries"></a>

Each entry in a CloudTrail log file contains information about who made a request, the resources acted upon in the request, and the response elements returned by the AWS Partner Central Marketing API. The list of fields in a log entry, such as `eventVersion`, `userIdentity`, and `eventTime`, provide detailed information about the action. For example, the `sourceIPAddress` field shows the IP address that the request was made from.