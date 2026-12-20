

# Logging IAM CODA API calls using AWS CloudTrail

AWS IAM Cross Organization Delegation and Access (IAM CODA) is integrated with [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html), a service that provides a record of actions taken by a user, role, or an AWS service. CloudTrail captures all API calls for IAM CODA as events. The calls captured include calls from the IAM CODA pages of the IAM console and code calls to the IAM CODA API operations. Using the information collected by CloudTrail, you can determine the request that was made to IAM CODA, the IP address from which the request was made, when it was made, and additional details.

Every event or log entry contains information about who generated the request. The identity information helps you determine the following:
+ Whether the request was made with root user or user credentials.
+ Whether the request was made on behalf of an IAM Identity Center user.
+ Whether the request was made with temporary security credentials for a role or federated user.
+ Whether the request was made by another AWS service.

CloudTrail is active in your AWS account when you create the account and you automatically have access to the CloudTrail **Event history**. The CloudTrail **Event history** provides a viewable, searchable, downloadable, and immutable record of the past 90 days of recorded management events in an AWS Region. For more information, see [Working with CloudTrail Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) in the *AWS CloudTrail User Guide*. There are no CloudTrail charges for viewing the **Event history**.

For an ongoing record of events in your AWS account past 90 days, create a trail or a [CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html) event data store.

**CloudTrail trails**  
A *trail* enables CloudTrail to deliver log files to an Amazon S3 bucket. All trails created using the AWS Management Console are multi-Region. You can create a single-Region or a multi-Region trail by using the AWS CLI. Creating a multi-Region trail is recommended because you capture activity in all AWS Regions in your account. If you create a single-Region trail, you can view only the events logged in the trail's AWS Region. For more information about trails, see [Creating a trail for your AWS account](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html) and [Creating a trail for an organization](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html) in the *AWS CloudTrail User Guide*.  
You can deliver one copy of your ongoing management events to your Amazon S3 bucket at no charge from CloudTrail by creating a trail, however, there are Amazon S3 storage charges. For more information about CloudTrail pricing, see [AWS CloudTrail Pricing](https://aws.amazon.com/cloudtrail/pricing/). For information about Amazon S3 pricing, see [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/).

**CloudTrail Lake event data stores**  
*CloudTrail Lake* lets you run SQL-based queries on your events. CloudTrail Lake converts existing events in row-based JSON format to [ Apache ORC](https://orc.apache.org/) format. ORC is a columnar storage format that is optimized for fast retrieval of data. Events are aggregated into *event data stores*, which are immutable collections of events based on criteria that you select by applying [advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-concepts.html#adv-event-selectors). The selectors that you apply to an event data store control which events persist and are available for you to query. For more information about CloudTrail Lake, see [Working with AWS CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html) in the *AWS CloudTrail User Guide*.  
CloudTrail Lake event data stores and queries incur costs. When you create an event data store, you choose the [pricing option](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-manage-costs.html#cloudtrail-lake-manage-costs-pricing-option) you want to use for the event data store. The pricing option determines the cost for ingesting and storing events, and the default and maximum retention period for the event data store. For more information about CloudTrail pricing, see [AWS CloudTrail Pricing](https://aws.amazon.com/cloudtrail/pricing/).

Calls to the IAM CODA API have the event source `coda.amazonaws.com`. Calls to the IAM CODA Access API have the event source `coda-access.amazonaws.com`.

**Note**  
IAM CODA uses both global and Regional endpoints. Calls to the Regional endpoints of the IAM CODA Access API, such as `coda-access.us-west-2.api.aws`, are logged in CloudTrail in the AWS Region where the operator calls the operation. Calls to the global endpoint of the IAM CODA API, `coda.global.api.aws`, are logged in the US East (N. Virginia) Region, which is where the IAM CODA API operates. To find these events in the CloudTrail **Event history**, or to record them with a single-Region trail, use that Region.

## IAM CODA management events in CloudTrail
<a name="logging-using-cloudtrail-info"></a>

[Management events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-events-with-cloudtrail.html#logging-management-events) provide information about management operations that are performed on resources in your AWS account. These are also known as control plane operations. By default, CloudTrail logs management events.

AWS IAM Cross Organization Delegation and Access logs all operations of the IAM CODA API and the IAM CODA Access API as management events. For a list of the operations, see the [AWS IAM Cross Organization Delegation and Access API Reference](https://docs.aws.amazon.com/coda/latest/APIReference/).

CloudTrail records each call in the account that makes it, and records some calls in the other party's account too. The following table shows where each call is recorded.


| Caller | Call | Service provider's account | Customer's account | 
| --- | --- | --- | --- | 
| Customer | `AcceptDelegation`, `RejectDelegation`, `AcceptDelegationRenewal`, `RejectDelegationRenewal`, `RevokeDelegation`, `GetDelegation` | Yes | Yes | 
| Customer | Other calls, such as `ListDelegations` and `ListCapabilityGrants` | No | Yes | 
| Service provider | `RevokeDelegation` | Yes | Yes, in the delegation's target account, when the call revokes the delegation | 
| Service provider | `IssueGrantContext` (IAM CODA Access API, event source `coda-access.amazonaws.com`) | Yes | Yes, in the account that the capability grant is for, including when the request for that capability grant is denied | 
| Service provider | `AssumeRole` (AWS Security Token Service, event source `sts.amazonaws.com`) | Yes | Yes, in the account that the capability grant is for, unless the request is denied | 
| Service provider | Other calls, such as `CreateDelegation`, `CancelDelegation`, and `CreateDelegationRenewal` | Yes | No | 

AWS Security Token Service (AWS STS) logs a role assumption across accounts in the account that makes the request and in the account that contains the role. For more information, see [Logging IAM and AWS STS API calls with AWS CloudTrail](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html) in the *IAM User Guide*.

An expiration isn't an API call and doesn't appear in CloudTrail. To track expirations, use Amazon EventBridge events. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

`IssueGrantContext` is a read-only management event, as `AssumeRole` is. A trail records both if it logs read management events, which trails do by default. The `IssueGrantContext` event shows which principal requested access and to which capability grant.

To match an `IssueGrantContext` event with the `AssumeRole` events that use the grant context, see [Matching a role session to its grant context request](#logging-using-cloudtrail-correlate). For the session context keys that IAM CODA adds to the `AssumeRole` event in the customer's account, see [Context keys in customer CloudTrail logs](#logging-using-cloudtrail-context-keys).

Service providers and customers retain CloudTrail events according to their own CloudTrail configuration.

## Context keys in customer CloudTrail logs
<a name="logging-using-cloudtrail-context-keys"></a>

The `AssumeRole` event in the customer's account includes the session context keys in the following table. The keys appear in the `additionalEventData.sessionContext` field of the event.

The service provider's session context mapping sets the values of the `aws:CodaOperator*` keys. For more information, see [Managing the session context mapping](provider-session-context-mapping.md). Each of these values can be up to 256 characters. The values together also have a limit, so keep them short.


| Key | Description | 
| --- | --- | 
| `aws:CodaDelegationArn` | The delegation that granted access. | 
| `aws:CodaOperator` | The individual operator, as set by the service provider's session context mapping. | 
| `aws:CodaOperatorEntity` | The organization that the operator belongs to, as set by the service provider's session context mapping. | 
| `aws:CodaOperatorDepartment` | The operator's department. Present only if the service provider sets it. | 
| `aws:CodaOperatorTeam` | The operator's team. Present only if the service provider sets it. | 
| `coda:IssueGrantContextRequestId` | The request ID of the `IssueGrantContext` call, which the call returns as `GrantContext.RequestId`. | 
| `coda:RequestingPrincipalArn` | The principal that called `IssueGrantContext`. | 

The trust policy that IAM CODA creates for the role of a service provider managed capability uses one of these keys, as `sts:RequestContext/coda:RequestingPrincipalArn`. This condition requires that the principal that assumes the role is the principal that called `IssueGrantContext`.

## Matching a role session to its grant context request
<a name="logging-using-cloudtrail-correlate"></a>

Each call to `IssueGrantContext` returns a new grant context, and the value of the `coda:IssueGrantContextRequestId` key is the request ID of that call. The same value is the `requestID` of the `IssueGrantContext` event, which CloudTrail records in the service provider's account and in the customer account that the capability grant is for. Each `AssumeRole` event that uses the grant context has the same value in `coda:IssueGrantContextRequestId`. To match the events, search for the value in the CloudTrail logs of both accounts.

## IAM CODA event examples
<a name="logging-using-cloudtrail-example"></a>

An event represents a single request from any source and includes information about the requested API operation, the date and time of the operation, request parameters, and so on. CloudTrail log files aren't an ordered stack trace of the public API calls, so events don't appear in any specific order.

The following example shows a CloudTrail event that demonstrates the `IssueGrantContext` operation. The event is in the service provider's account, `111122223333`.

```json
{
    "eventVersion": "1.11",
    "userIdentity": {
        "type": "AssumedRole",
        "principalId": "AROAK4SY870818EXAMPLE:example-operator-session",
        "arn": "arn:aws:sts::111122223333:assumed-role/ExampleOperatorRole/example-operator-session",
        "accountId": "111122223333",
        "accessKeyId": "ASIAIOSFODNN7EXAMPLE",
        "sessionContext": {
            "sessionIssuer": {
                "type": "Role",
                "principalId": "AROAK4SY870818EXAMPLE",
                "arn": "arn:aws:iam::111122223333:role/ExampleOperatorRole",
                "accountId": "111122223333",
                "userName": "ExampleOperatorRole"
            },
            "attributes": {
                "creationDate": "2026-12-16T10:50:16Z",
                "mfaAuthenticated": "false"
            }
        }
    },
    "eventTime": "2026-12-16T10:54:38Z",
    "eventSource": "coda-access.amazonaws.com",
    "eventName": "IssueGrantContext",
    "awsRegion": "us-east-1",
    "sourceIPAddress": "192.0.2.101",
    "userAgent": "aws-cli/2.15.33 Python/3.11.8 Linux/5.10.233-204.894.amzn2.x86_64 exe/x86_64.amzn.2 prompt/off command/coda-access.issue-grant-context",
    "requestParameters": {
        "accessGroupArn": "arn:aws:coda::111122223333:access-group/exampleaccessgroup1",
        "capabilityGrantArn": "arn:aws:coda::111122223333:capability-grant/examplecapabilitygrant1"
    },
    "responseElements": null,
    "requestID": "73657965-6f6e-6726-6a69-796f756e6721",
    "eventID": "EXAMPLE7-3657-9656-f6e6-70818EXAMPLE",
    "readOnly": true,
    "resources": [
        {
            "accountId": "111122223333",
            "type": "AWS::CODA::CapabilityGrant",
            "ARN": "arn:aws:coda::111122223333:capability-grant/examplecapabilitygrant1"
        }
    ],
    "eventType": "AwsApiCall",
    "managementEvent": true,
    "recipientAccountId": "111122223333",
    "sharedEventID": "aEXAMPLE-0818-4847-a801-6e507EXAMPLE",
    "eventCategory": "Management"
}
```

The following example shows a CloudTrail event that demonstrates the AWS STS `AssumeRole` operation for a request that uses that grant context. The event is in the customer account, `444455556666`. The value of `coda:IssueGrantContextRequestId` is the `requestID` of the `IssueGrantContext` event. In this example, the service provider's session context mapping sets `aws:CodaOperator` to the operator's `aws:userid` value, which is the ID of the operator's role followed by the role session name.

```json
{
    "eventVersion": "1.11",
    "userIdentity": {
        "type": "AWSAccount",
        "accountId": "111122223333"
    },
    "eventTime": "2026-12-16T10:54:39Z",
    "eventSource": "sts.amazonaws.com",
    "eventName": "AssumeRole",
    "awsRegion": "us-east-1",
    "sourceIPAddress": "192.0.2.101",
    "userAgent": "aws-cli/2.15.33 Python/3.11.8 Linux/5.10.233-204.894.amzn2.x86_64 exe/x86_64.amzn.2 prompt/off command/sts.assume-role",
    "requestParameters": {
        "roleArn": "arn:aws:iam::444455556666:role/ExampleCorpBillingReadOnly",
        "roleSessionName": "example-session",
        "providedContexts": [
            {
                "providerArn": "arn:aws:iam::aws:contextProvider/CODA"
            }
        ]
    },
    "responseElements": {
        "credentials": {
            "accessKeyId": "ASIAI44QH8DHBEXAMPLE",
            "sessionToken": "{{encoded session token blob}}",
            "expiration": "2026-12-16T11:54:38Z"
        },
        "assumedRoleUser": {
            "assumedRoleId": "AROAT7JY910318EXAMPLE:example-session",
            "arn": "arn:aws:sts::444455556666:assumed-role/ExampleCorpBillingReadOnly/example-session"
        },
        "packedPolicySize": 22,
        "sessionTokenUtilization": 22,
        "sessionTokenSize": 916
    },
    "additionalEventData": {
        "sessionContext": {
            "coda:IssueGrantContextRequestId": "73657965-6f6e-6726-6a69-796f756e6721",
            "aws:CodaDelegationArn": "arn:aws:coda::111122223333:delegation/exampledelegation1",
            "coda:RequestingPrincipalArn": "arn:aws:iam::111122223333:role/ExampleOperatorRole",
            "aws:CodaOperator": "AROAK4SY870818EXAMPLE:example-operator-session",
            "aws:CodaOperatorEntity": "AnyCompany",
            "aws:CodaOperatorDepartment": "unassigned",
            "aws:CodaOperatorTeam": "emea-support"
        }
    },
    "requestID": "EXAMPLE7-2497-457a-9586-f21feEXAMPLE",
    "eventID": "EXAMPLE6-a697-96f7-56e6-70318EXAMPLE",
    "readOnly": true,
    "resources": [
        {
            "accountId": "444455556666",
            "type": "AWS::IAM::Role",
            "ARN": "arn:aws:iam::444455556666:role/ExampleCorpBillingReadOnly"
        }
    ],
    "eventType": "AwsApiCall",
    "managementEvent": true,
    "recipientAccountId": "444455556666",
    "sharedEventID": "bEXAMPLE-0318-4a70-b951-19a88EXAMPLE",
    "eventCategory": "Management"
}
```

For information about CloudTrail record contents, see [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html) in the *AWS CloudTrail User Guide*.