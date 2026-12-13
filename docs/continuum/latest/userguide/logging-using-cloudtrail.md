

# Logging AWS Continuum API calls using AWS CloudTrail

**Note**  
AWS Continuum for software supply chain is in preview release and is subject to change.

AWS Continuum is integrated with AWS CloudTrail, a service that provides a record of actions taken by a user, role, or an AWS service in AWS Continuum. CloudTrail captures all API calls for AWS Continuum as events. The calls captured include calls from the AWS Continuum console and code calls to the AWS Continuum API operations. If you create a trail, you can enable continuous delivery of CloudTrail events to an Amazon S3 bucket, including events for AWS Continuum. If you don't configure a trail, you can still view the most recent events in the CloudTrail console in **Event history**. Using the information collected by CloudTrail, you can determine the request that was made to AWS Continuum, the IP address from which the request was made, who made the request, when it was made, and additional details.

Trails don't log data events by default. For the Continuum for software supply chain operations that CloudTrail records as data events, see [AWS Continuum information in CloudTrail](#service-name-info-in-cloudtrail).

To learn more about CloudTrail, see the [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html).

## AWS Continuum information in CloudTrail
<a name="service-name-info-in-cloudtrail"></a>

CloudTrail is turned on for your AWS account when you create the account. To keep an ongoing record of events in your AWS account, including events for AWS Continuum, create a trail. With a *trail*, you can deliver CloudTrail log files to an Amazon S3 bucket. By default, when you create a trail in the console, the trail applies to all AWS Regions. The trail logs events from all Regions in the AWS partition. It delivers the log files to the Amazon S3 bucket that you specify. You can also configure other AWS services to further analyze and act upon the event data collected in CloudTrail logs. For more information, see the following:
+ [Overview for creating a trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html)
+ [CloudTrail supported services and integrations](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-aws-service-specific-topics.html)
+ [Configuring Amazon SNS notifications for CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/configure-sns-notifications-for-cloudtrail.html)
+ [Receiving CloudTrail log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html) and [Receiving CloudTrail log files from multiple accounts](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-receive-logs-from-multiple-accounts.html)

Continuum for software supply chain records the following decision operations as CloudTrail data events. For descriptions of these operations, see the [AWS Continuum API Reference](https://docs.aws.amazon.com/continuum/latest/APIReference/). Continuum for software supply chain records them under the following resource types:

<a name="sc-cloudtrail-data-events"></a>

`AWS::Continuum::SupplyChainPackageDecision`  
`CreatePackageDecision`, `GetPackageDecision`, `ListPackageDecisions`, and `ListDecisionEvidence`.

`AWS::Continuum::SupplyChainPackageVulnerability`  
`GetVulnerability`.

To see these events, turn on data event logging for the `AWS::Continuum::SupplyChainPackageDecision` and `AWS::Continuum::SupplyChainPackageVulnerability` resource types in your trail. For more information, see [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html) in the AWS CloudTrail User Guide.

When you turn on data event logging for these resource types, Continuum for software supply chain records package decision operations as CloudTrail data events, including decisions that deny a package.

Continuum for software supply chain records these data events in the following AWS Regions: US East (N. Virginia) (`us-east-1`), US West (Oregon) (`us-west-2`), and Europe (Frankfurt) (`eu-central-1`).

For the IAM permissions that control access to these operations, see [Identity and access management for AWS Continuum](security-iam.md). To request and read decisions, see [Reviewing package decisions and evidence](sc-decisions.md).

Continuum for software supply chain also records its configuration operations as CloudTrail management events, with the event source `continuum.amazonaws.com`, in the same Regions. A trail logs management events by default. These operations are `CreateSupplyChainPolicy`, `GetSupplyChainPolicy`, `UpdateSupplyChainPolicy`, `DeleteSupplyChainPolicy`, `ListSupplyChainPolicies`, `CreateSupplyChainPolicyException`, `GetSupplyChainPolicyException`, `UpdateSupplyChainPolicyException`, `DeleteSupplyChainPolicyException`, `ListSupplyChainPolicyExceptions`, and `GetSupplyChainManagedPolicy`.

Continuum for software supply chain also records the tagging operations `TagResource`, `UntagResource`, and `ListTagsForResource` as CloudTrail management events, with the event source `continuum.amazonaws.com`.

CloudTrail also logs the AWS Continuum actions for penetration testing, which are documented in the [AWS Continuum API Reference](https://docs.aws.amazon.com/continuum/latest/APIReference/). For example, calls to the `CreatePentest`, `StartPentestJob`, and `StartPentestThreatModelRun` actions generate entries in the CloudTrail log files. CloudTrail logs calls to the `StartPentestCodeRemediation` and `UpdatePentestFinding` actions in the same way.

Every event or log entry contains information about who generated the request. The identity information helps you determine the following:
+ Whether the request was made with root or AWS Identity and Access Management (IAM) user credentials.
+ Whether the request was made with temporary security credentials for a role or federated user.
+ Whether the request was made by another AWS service.

For more information, see the [CloudTrail userIdentity element](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html).

## Understanding AWS Continuum log file entries
<a name="understanding-service-name-entries"></a>

A trail is a configuration that enables delivery of events as log files to an Amazon S3 bucket that you specify. CloudTrail log files contain one or more log entries. An event represents a single request from any source and includes information about the requested action, the date and time of the action, request parameters, and so on. CloudTrail log files aren't an ordered stack trace of the public API calls, so they don't appear in any specific order.

The following examples show CloudTrail log entries for Continuum for software supply chain operations. The account ID, IP address, role and function names, package, policy, and IDs are example values. In these examples, an Lambda function that uses a role named `Admin` makes the request. For the fields in `userIdentity`, see the CloudTrail `userIdentity` element link earlier in this topic.

**Note**  
The `accessKeyId` in these examples belongs to temporary credentials for an assumed role, not to a long-term access key. For which credentials to use, see [Require workloads to use temporary credentials with IAM roles to access AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#bp-workloads-use-roles) in the *IAM User Guide*.

### Example – package decision data event
<a name="understanding-service-name-entries-decision"></a>

The following log entry is a data event for a `CreatePackageDecision` request. The decision denied the package, with the reason `MALICIOUS_PACKAGE`. Data events like this one appear only when data event logging is on for the `AWS::Continuum::SupplyChainPackageDecision` resource type in your trail.

```json
{
  "eventVersion": "1.11",
  "userIdentity": {
    "type": "AssumedRole",
    "principalId": "AROA123456789EXAMPLE:example-function",
    "arn": "arn:aws:sts::444455556666:assumed-role/Admin/example-function",
    "accountId": "444455556666",
    "accessKeyId": "ASIAIOSFODNN7EXAMPLE",
    "sessionContext": {
      "sessionIssuer": {
        "type": "Role",
        "principalId": "AROA123456789EXAMPLE",
        "arn": "arn:aws:iam::444455556666:role/Admin",
        "accountId": "444455556666",
        "userName": "Admin"
      },
      "attributes": {
        "creationDate": "2026-12-03T18:51:37Z",
        "mfaAuthenticated": "false"
      }
    },
    "inScopeOf": {
      "issuerType": "AWS::Lambda::Function",
      "credentialsIssuedTo": "arn:aws:lambda:aa-example-1:444455556666:function:example-function",
      "credentialsIssuedToVersion": "arn:aws:lambda:aa-example-1:444455556666:function:example-function:$LATEST"
    }
  },
  "eventTime": "2026-12-03T19:47:52Z",
  "eventSource": "continuum.amazonaws.com",
  "eventName": "CreatePackageDecision",
  "awsRegion": "aa-example-1",
  "sourceIPAddress": "198.51.100.1",
  "userAgent": "aws-sdk-rust/1.7.0 ua/2.1 os/linux lang/rust/1.99.1 exec-env/AWS_Lambda_provided.al2023 m/E,g md/http#hyper-1.x",
  "requestParameters": {
    "clientToken": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
    "purl": "pkg:npm/example-package@1.0.0"
  },
  "responseElements": {
    "canonicalPurl": "pkg:npm/example-package@1.0.0",
    "decisionId": "a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6",
    "reason": "MALICIOUS_PACKAGE",
    "enforcementMode": "ENFORCE",
    "evaluatedAction": "DENY",
    "enforcementAction": "DENY"
  },
  "requestID": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
  "eventID": "a1b2c3d4-5678-90ab-cdef-EXAMPLE33333",
  "readOnly": false,
  "resources": [
    {
      "accountId": "444455556666",
      "type": "AWS::Continuum::SupplyChainPackageDecision",
      "ARN": "arn:aws:continuum:aa-example-1:444455556666:supply-chain-package-decision/a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6"
    }
  ],
  "eventType": "AwsApiCall",
  "managementEvent": false,
  "recipientAccountId": "444455556666",
  "eventCategory": "Data"
}
```

In this entry:
+ `eventCategory` is `Data` and `managementEvent` is `false`.
+ `requestParameters` holds the package URL (`purl`) that the caller asked about.
+ `responseElements` holds the decision: its ID, the package URL, the `reason`, the `evaluatedAction`, the `enforcementAction`, and the `enforcementMode`. For more information about what each field and reason means, see [Decision fields and reasons](sc-concepts.md#sc-concepts-decisions-reasons).
+ `resources` holds the resource type `AWS::Continuum::SupplyChainPackageDecision` and the ARN of the decision.

### Example – configuration management event
<a name="understanding-service-name-entries-policy"></a>

The following log entry is a management event for a `CreateSupplyChainPolicy` request. The request creates a policy like the one in the tutorial in [Getting started with Continuum for software supply chain](sc-getting-started.md).

```json
{
  "eventVersion": "1.11",
  "userIdentity": {
    "type": "AssumedRole",
    "principalId": "AROA123456789EXAMPLE:example-function",
    "arn": "arn:aws:sts::444455556666:assumed-role/Admin/example-function",
    "accountId": "444455556666",
    "accessKeyId": "ASIAIOSFODNN7EXAMPLE",
    "sessionContext": {
      "sessionIssuer": {
        "type": "Role",
        "principalId": "AROA123456789EXAMPLE",
        "arn": "arn:aws:iam::444455556666:role/Admin",
        "accountId": "444455556666",
        "userName": "Admin"
      },
      "attributes": {
        "creationDate": "2026-12-03T18:51:37Z",
        "mfaAuthenticated": "false"
      }
    },
    "inScopeOf": {
      "issuerType": "AWS::Lambda::Function",
      "credentialsIssuedTo": "arn:aws:lambda:aa-example-1:444455556666:function:example-function",
      "credentialsIssuedToVersion": "arn:aws:lambda:aa-example-1:444455556666:function:example-function:$LATEST"
    }
  },
  "eventTime": "2026-12-03T19:49:37Z",
  "eventSource": "continuum.amazonaws.com",
  "eventName": "CreateSupplyChainPolicy",
  "awsRegion": "aa-example-1",
  "sourceIPAddress": "198.51.100.1",
  "userAgent": "aws-sdk-rust/1.7.0 ua/2.1 os/linux lang/rust/1.99.1 exec-env/AWS_Lambda_provided.al2023 m/E,g md/http#hyper-1.x",
  "requestParameters": {
    "clientToken": "a1b2c3d4-5678-90ab-cdef-EXAMPLE44444",
    "policy": {
      "name": "block-lodash",
      "description": "Block lodash 4.17.21 during evaluation",
      "rules": [
        {
          "ruleId": "deny-lodash",
          "enforcementMode": "AUDIT",
          "denyWhen": {
            "allOf": [
              {
                "signal": "PACKAGE_IDENTITY",
                "operator": "MATCHES",
                "value": {
                  "packageIdentity": {
                    "ecosystem": "npm",
                    "name": "lodash",
                    "version": "4.17.21"
                  }
                }
              }
            ]
          }
        }
      ]
    }
  },
  "responseElements": {
    "createdAt": "2026-12-03T19:49:37.301Z",
    "id": "b6c7d8e9f0a147b2a3c4d5e6f7a8b9c0",
    "arn": "arn:aws:continuum:aa-example-1:444455556666:supply-chain-policy/b6c7d8e9f0a147b2a3c4d5e6f7a8b9c0",
    "policy": {
      "name": "block-lodash",
      "description": "Block lodash 4.17.21 during evaluation",
      "rules": [
        {
          "ruleId": "deny-lodash",
          "enforcementMode": "AUDIT",
          "denyWhen": {
            "allOf": [
              {
                "signal": "PACKAGE_IDENTITY",
                "operator": "MATCHES",
                "value": {
                  "packageIdentity": {
                    "ecosystem": "npm",
                    "name": "lodash",
                    "version": "4.17.21"
                  }
                }
              }
            ]
          }
        }
      ]
    },
    "tags": {},
    "updatedAt": "2026-12-03T19:49:37.301Z"
  },
  "requestID": "a1b2c3d4-5678-90ab-cdef-EXAMPLE55555",
  "eventID": "a1b2c3d4-5678-90ab-cdef-EXAMPLE66666",
  "readOnly": false,
  "resources": [
    {
      "accountId": "444455556666",
      "type": "AWS::Continuum::SupplyChainPolicy",
      "ARN": "arn:aws:continuum:aa-example-1:444455556666:supply-chain-policy/*"
    }
  ],
  "eventType": "AwsApiCall",
  "managementEvent": true,
  "recipientAccountId": "444455556666",
  "eventCategory": "Management",
  "tlsDetails": {
    "tlsVersion": "TLSv1.3",
    "cipherSuite": "TLS_AES_128_GCM_SHA256",
    "clientProvidedHostHeader": "continuum.aa-example-1.api.aws",
    "keyExchange": "X25519MLKEM768"
  }
}
```

In this entry:
+ `eventCategory` is `Management` and `managementEvent` is `true`. A trail logs management events by default.
+ `requestParameters` holds the policy that the caller sent. `responseElements` holds the policy that Continuum for software supply chain created, with its ID, ARN, and times.
+ `resources` holds the resource type `AWS::Continuum::SupplyChainPolicy`.