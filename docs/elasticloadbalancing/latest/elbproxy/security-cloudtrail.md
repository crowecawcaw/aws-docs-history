

# Logging ELB for Envoy API calls using AWS CloudTrail

Elastic Load Balancing for Envoy is integrated with [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html), a service that provides a record of actions taken by a user, role, or an AWS service. CloudTrail captures all API calls for ELB for Envoy as events. The calls captured include calls from the ELB for Envoy console and code calls to the ELB for Envoy API operations. Using the information collected by CloudTrail, you can determine the request that was made to ELB for Envoy, the IP address from which the request was made, when it was made, and additional details.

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

## ELB for Envoy management events in CloudTrail
<a name="security-cloudtrail-management-events"></a>

[Management events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-events-with-cloudtrail.html#logging-management-events) provide information about management operations that are performed on resources in your AWS account. These are also known as control plane operations. By default, CloudTrail logs management events.

Elastic Load Balancing for Envoy logs all ELB for Envoy control plane operations as management events. For a list of the ELB for Envoy control plane operations that ELB for Envoy logs to CloudTrail, see the [Elastic Load Balancing for Envoy API Reference](https://docs.aws.amazon.com/elasticloadbalancing/elb-proxy/latest/APIReference/).

The CloudTrail event source for ELB for Envoy is `elb-proxy.amazonaws.com`.

## ELB for Envoy event examples
<a name="security-cloudtrail-event-examples"></a>

An event represents a single request from any source and includes information about the requested API operation, the date and time of the operation, request parameters, and so on. CloudTrail log files aren't an ordered stack trace of the public API calls, so events don't appear in any specific order.

The following example shows a CloudTrail event that demonstrates the `CreateProxy` operation.

```json
{
  "eventVersion": "1.11",
  "userIdentity": {
    "type": "AssumedRole",
    "principalId": "AROA123456789EXAMPLE:my-session",
    "arn": "arn:aws:sts::123456789012:assumed-role/Admin/my-session",
    "accountId": "123456789012",
    "accessKeyId": "ASIAIOSFODNN7EXAMPLE",
    "sessionContext": {
      "sessionIssuer": {
        "type": "Role",
        "principalId": "AROA123456789EXAMPLE",
        "arn": "arn:aws:iam::123456789012:role/Admin",
        "accountId": "123456789012",
        "userName": "Admin"
      },
      "attributes": {
        "creationDate": "2026-11-20T18:02:40Z",
        "mfaAuthenticated": "false"
      }
    }
  },
  "eventTime": "2026-11-20T18:05:12Z",
  "eventSource": "elb-proxy.amazonaws.com",
  "eventName": "CreateProxy",
  "awsRegion": "us-east-1",
  "sourceIPAddress": "198.51.100.1",
  "userAgent": "aws-cli/2.34.56 md/command#elb-proxy.create-proxy",
  "requestParameters": {
    "name": "my-proxy",
    "type": "envoy",
    "proxyVersion": "1.40",
    "roleArn": "arn:aws:iam::123456789012:role/my-proxy-role",
    "configuration": {
      "configurationFile": {}
    },
    "networkConfiguration": {
      "ipConfiguration": {
        "ipAddressingConfiguration": {
          "ipv4Addressability": "internal",
          "ipv6Addressability": "off"
        }
      },
      "vpcConfiguration": {
        "subnets": [
          {
            "subnetId": "subnet-0123456789abcdef0"
          },
          {
            "subnetId": "subnet-0fedcba9876543210"
          }
        ],
        "securityGroups": [
          {
            "securityGroupId": "sg-0123456789abcdef0"
          }
        ]
      }
    },
    "clientToken": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111"
  },
  "responseElements": null,
  "requestID": "a1b2c3d4-5678-90ab-cdef-EXAMPLE22222",
  "eventID": "a1b2c3d4-5678-90ab-cdef-EXAMPLE33333",
  "readOnly": false,
  "resources": [
    {
      "accountId": "123456789012",
      "type": "AWS::EC2::Subnet",
      "ARN": "arn:aws:ec2:us-east-1:123456789012:subnet/subnet-0123456789abcdef0"
    },
    {
      "accountId": "123456789012",
      "type": "AWS::EC2::Subnet",
      "ARN": "arn:aws:ec2:us-east-1:123456789012:subnet/subnet-0fedcba9876543210"
    },
    {
      "accountId": "123456789012",
      "type": "AWS::EC2::SecurityGroup",
      "ARN": "arn:aws:ec2:us-east-1:123456789012:security-group/sg-0123456789abcdef0"
    },
    {
      "accountId": "123456789012",
      "type": "AWS::IAM::Role",
      "ARN": "arn:aws:iam::123456789012:role/my-proxy-role"
    },
    {
      "accountId": "123456789012",
      "type": "AWS::ElasticLoadBalancingProxy::Proxy",
      "ARN": "arn:aws:elasticloadbalancing:us-east-1:123456789012:proxy/my-proxy:01f705a93c276c01"
    }
  ],
  "eventType": "AwsApiCall",
  "managementEvent": true,
  "recipientAccountId": "123456789012",
  "eventCategory": "Management",
  "tlsDetails": {
    "tlsVersion": "TLSv1.3",
    "cipherSuite": "TLS_AES_128_GCM_SHA256",
    "clientProvidedHostHeader": "elb-proxy.us-east-1.api.aws"
  }
}
```

For information about CloudTrail record contents, see [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html) in the *AWS CloudTrail User Guide*.