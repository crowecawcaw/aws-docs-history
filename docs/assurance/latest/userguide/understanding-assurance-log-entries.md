

# Understanding AWS Assurance log file entries

A trail is a configuration that enables delivery of events as log files to an Amazon S3 bucket that you specify. CloudTrail log files contain one or more log entries. An event represents a single request from any source and includes information about the requested action, the date and time of the action, request parameters, and so on. CloudTrail log files aren’t an ordered stack trace of the public API calls, so they don’t appear in any specific order.

The following example shows a CloudTrail log entry for the `CreateEnvironment` management event.

```json
{
    "eventVersion": "1.11",
    "userIdentity": {
        "type": "AssumedRole",
        "principalId": "AROA3XFRBF23EXAMPLE:my-session",
        "arn": "arn:aws:sts::111122223333:assumed-role/MyRole/my-session",
        "accountId": "111122223333",
        "accessKeyId": "AKIAIOSFODNN7EXAMPLE",
        "sessionContext": {
            "sessionIssuer": {
                "type": "Role",
                "principalId": "AROA3XFRBF23EXAMPLE",
                "arn": "arn:aws:iam::111122223333:role/MyRole",
                "accountId": "111122223333",
                "userName": "MyRole"
            },
            "attributes": {
                "creationDate": "2026-11-02T10:00:00Z",
                "mfaAuthenticated": "false"
            }
        }
    },
    "eventTime": "2026-11-02T10:05:23Z",
    "eventSource": "assurance.amazonaws.com",
    "eventName": "CreateEnvironment",
    "awsRegion": "us-east-1",
    "sourceIPAddress": "192.0.2.0",
    "userAgent": "aws-sdk-java/2.20.0",
    "requestParameters": {
        "environmentName": "payments-environment",
        "operatorRole": "arn:aws:iam::111122223333:role/AssuranceOperatorRole",
        "environmentScope": "SINGLE_ACCOUNT"
    },
    "responseElements": {
        "environmentArn": "arn:aws:assurance:us-east-1:111122223333:environment/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111"
    },
    "requestID": "cb8c167e-EXAMPLE",
    "eventID": "e73f4e09-EXAMPLE",
    "readOnly": false,
    "resources": [
        {
            "accountId": "111122223333",
            "type": "AWS::Assurance::Environment",
            "ARN": "arn:aws:assurance:us-east-1:111122223333:environment/*"
        }
    ],
    "eventType": "AwsApiCall",
    "managementEvent": true,
    "recipientAccountId": "111122223333",
    "eventCategory": "Management"
}
```

The following example shows a CloudTrail log entry for the `StartAssessment` data event.

```json
{
    "eventVersion": "1.11",
    "userIdentity": {
        "type": "AssumedRole",
        "principalId": "AROA3XFRBF23EXAMPLE:my-session",
        "arn": "arn:aws:sts::111122223333:assumed-role/MyRole/my-session",
        "accountId": "111122223333",
        "accessKeyId": "AKIAIOSFODNN7EXAMPLE",
        "sessionContext": {
            "sessionIssuer": {
                "type": "Role",
                "principalId": "AROA3XFRBF23EXAMPLE",
                "arn": "arn:aws:iam::111122223333:role/MyRole",
                "accountId": "111122223333",
                "userName": "MyRole"
            },
            "attributes": {
                "creationDate": "2026-11-02T11:00:00Z",
                "mfaAuthenticated": "false"
            }
        }
    },
    "eventTime": "2026-11-02T11:30:12Z",
    "eventSource": "assurance.amazonaws.com",
    "eventName": "StartAssessment",
    "awsRegion": "us-east-1",
    "sourceIPAddress": "192.0.2.0",
    "userAgent": "aws-sdk-java/2.20.0",
    "requestParameters": {
        "environmentArn": "arn:aws:assurance:us-east-1:111122223333:environment/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
        "framework": "AWS:NIST-SP-800-53",
        "frameworkVersion": "R5",
        "controlId": "AC-2",
        "project": "payments-prod"
    },
    "responseElements": {
        "assessmentId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222"
    },
    "requestID": "d4e5f6a7-EXAMPLE",
    "eventID": "f6a7b8c9-EXAMPLE",
    "readOnly": false,
    "resources": [
        {
            "accountId": "111122223333",
            "type": "AWS::Assurance::Environment",
            "ARN": "arn:aws:assurance:us-east-1:111122223333:environment/a1b2c3d4-5678-90ab-cdef-EXAMPLE11111"
        }
    ],
    "eventType": "AwsApiCall",
    "managementEvent": false,
    "recipientAccountId": "111122223333",
    "eventCategory": "Data"
}
```

The following example shows a CloudTrail log entry for a network activity event, in which the `CreateEnvironment` API call is made to AWS Assurance through an interface VPC endpoint.

```json
{
    "eventVersion": "1.11",
    "userIdentity": {
        "type": "AssumedRole",
        "principalId": "AROA3XFRBF23EXAMPLE:my-session",
        "arn": "arn:aws:sts::111122223333:assumed-role/MyRole/my-session",
        "accountId": "111122223333",
        "accessKeyId": "AKIAIOSFODNN7EXAMPLE"
    },
    "eventTime": "2026-11-02T12:15:47Z",
    "eventSource": "assurance.amazonaws.com",
    "eventName": "CreateEnvironment",
    "awsRegion": "us-east-1",
    "sourceIPAddress": "10.0.0.15",
    "userAgent": "aws-sdk-java/2.20.0",
    "requestParameters": null,
    "responseElements": null,
    "requestID": "a7b8c9d0-EXAMPLE",
    "eventID": "c9d0e1f2-EXAMPLE",
    "readOnly": false,
    "eventType": "AwsApiCall",
    "managementEvent": false,
    "recipientAccountId": "111122223333",
    "vpcEndpointId": "vpce-EXAMPLE08c1b6b79",
    "eventCategory": "NetworkActivity"
}
```