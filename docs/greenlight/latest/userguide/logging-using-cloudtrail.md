

This service is in preview release and is subject to change.

# Logging AWS Greenlight for Agents API calls using AWS CloudTrail

With AWS CloudTrail, you can record the actions that IAM identities and AWS services take in your AWS account, including each call to an AWS Greenlight for Agents API operation. From each event, you can see the request to AWS Greenlight, the IP address that it came from, when it happened, and other details. For more information about CloudTrail, see [What Is AWS CloudTrail?](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html#cloudtrail-user-guide) in the *AWS CloudTrail User Guide*.

Every event or log entry shows who made the request. With this identity information, you can determine the following:
+ Whether the root user or an IAM user made the request.
+ Whether the caller acted on behalf of an AWS IAM Identity Center user.
+ Whether the caller used temporary security credentials for a role or federated user.
+ Whether another AWS service made the request.

To record AWS Greenlight events in your AWS account, create a trail or a [CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html) event data store.

 **CloudTrail trails**   
A *trail* delivers CloudTrail log files to an Amazon S3 bucket. Every trail that you create in the CloudTrail console is multi-Region. With the AWS CLI, you can create a single-Region or a multi-Region trail. Create a multi-Region trail to capture activity in all AWS Regions in your account. With a single-Region trail, you can view only the events that CloudTrail logs in the trail’s AWS Region. For more information, see [Creating a trail for your AWS account](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html) and [Creating a trail for an organization](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html) in the *AWS CloudTrail User Guide*.  
For more information about trail costs, see [Managing CloudTrail trail costs](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-trail-manage-costs.html) in the *AWS CloudTrail User Guide*.

 **CloudTrail Lake event data stores**   
With *CloudTrail Lake*, you can run SQL-based queries on your events. CloudTrail Lake converts existing events in row-based JSON format to Apache ORC format. ORC is a columnar storage format for fast data retrieval. CloudTrail Lake aggregates events into *event data stores*, which are immutable collections of events. You choose which events to collect by applying [advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-concepts.html#adv-event-selectors). The selectors that you apply to an event data store control which events it keeps and which events you can query. For more information about CloudTrail Lake, see [Working with AWS CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html) in the *AWS CloudTrail User Guide*.  
When you create an event data store, you choose a pricing option. It also sets the default and maximum retention period for events. For more information about CloudTrail Lake pricing options, see [Event data store pricing options](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-manage-costs.html#cloudtrail-lake-manage-costs-pricing-option) in the *AWS CloudTrail User Guide*.

## AWS Greenlight management events in CloudTrail
<a name="cloudtrail-management-events"></a>

 [Management events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-events-with-cloudtrail.html#logging-management-events) record the management operations that IAM identities and AWS services perform on resources in your AWS account. By default, CloudTrail logs management events.

AWS Greenlight logs the following API operations to CloudTrail as management events:
+  `AnalyzePolicies` 
+  `CheckAction` 
+  `SimulatePolicies` 

Events for `AnalyzePolicies` and `CheckAction` have `readOnly` set to `true`. Events for `SimulatePolicies` have `readOnly` set to `false` because the operation writes a result object to the Amazon S3 bucket that you name in `resultsLocation`.

CloudTrail also records calls that fail after AWS authenticates the caller, such as a call that the caller doesn’t have permission to make. The event includes an `errorCode`, such as `AccessDenied`. CloudTrail skips requests that fail authentication.

To protect your content, AWS Greenlight hides the values of the following request fields:
+ AgentCore session IDs
+ Conditions in a `CheckAction` request
+ Events in a `SimulatePolicies` request
+ Policy text
+ Schemas

In the event, you see `HIDDEN_DUE_TO_SECURITY_REASONS` in place of each value.

CloudTrail events can include the following identifiers, which AWS Greenlight doesn’t hide:
+ Action names
+ AgentCore gateway ARNs
+ AgentCore policy engine IDs
+ AgentCore policy IDs
+ Amazon S3 buckets and keys that you name in a request
+ Amazon S3 objects that simulations write results to
+ Policy IDs

Don’t put sensitive information in these identifiers.

## AWS Greenlight event examples
<a name="cloudtrail-event-examples"></a>

An event represents a single request from any source. It includes the requested API operation, the date and time of the operation, the request parameters, and other details. CloudTrail log files aren’t an ordered stack trace of the public API calls, so events don’t appear in any specific order.

The following JSON example shows a CloudTrail event for the `CheckAction` operation:

```json
{
    "eventVersion": "1.11",
    "userIdentity": {
        "type": "AssumedRole",
        "principalId": "AROA123456789EXAMPLE:my-session",
        "arn": "arn:aws:sts::111122223333:assumed-role/ExampleRole/my-session",
        "accountId": "111122223333",
        "sessionContext": {
            "sessionIssuer": {
                "type": "Role",
                "principalId": "AROA123456789EXAMPLE",
                "arn": "arn:aws:iam::111122223333:role/ExampleRole",
                "accountId": "111122223333",
                "userName": "ExampleRole"
            },
            "attributes": {
                "creationDate": "2026-12-01T17:41:23Z",
                "mfaAuthenticated": "false"
            }
        }
    },
    "eventTime": "2026-12-01T19:02:30Z",
    "eventSource": "greenlight.amazonaws.com",
    "eventName": "CheckAction",
    "awsRegion": "us-east-1",
    "sourceIPAddress": "203.0.113.1",
    "userAgent": "greenlight-for-agents/0.2.1",
    "requestParameters": {
        "policies": [
            {
                "id": "deny-password-reset",
                "text": "HIDDEN_DUE_TO_SECURITY_REASONS"
            }
        ],
        "action": "AgentCore::Action::\"helpdesk___reset_password\"",
        "schema": "HIDDEN_DUE_TO_SECURITY_REASONS",
        "claim": "SOMETIMES_PERMITTED",
        "environment": "AGENT_CORE"
    },
    "responseElements": null,
    "requestID": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
    "eventID": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
    "readOnly": true,
    "eventType": "AwsApiCall",
    "managementEvent": true,
    "recipientAccountId": "111122223333",
    "eventCategory": "Management"
}
```

For information about CloudTrail record contents, see [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html) in the *AWS CloudTrail User Guide*.