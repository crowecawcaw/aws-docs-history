

# sns-topic-message-delivery-notification-enabled

Checks if an Amazon SNS topic has IAM roles for both successful and failed deliveries set for any endpoint type. The rule is NON\_COMPLIANT otherwise, including email/SMS-only topics. The rule does not check subscriptions, role existence, or log delivery. 

**Warning**  
This rule can produce unexpected results in the following cases:  
The rule evaluates topics that have only email, email-json, or SMS subscriptions as NON\_COMPLIANT. Delivery status logging is not supported for these protocols on topics.
The rule evaluates a topic as COMPLIANT when both a success and a failure feedback role are configured for a protocol. The rule does not verify that the roles exist or that SNS can assume them.
The rule evaluates a topic as COMPLIANT when delivery status logging is configured for any protocol, even if the topic has no subscriptions that use that protocol.
AWS Config will update this page when these cases are addressed.

**Identifier:** SNS\_TOPIC\_MESSAGE\_DELIVERY\_NOTIFICATION\_ENABLED

**Resource Types:** AWS::SNS::Topic

**Trigger type:** Configuration changes

**AWS Region:** All supported AWS regions except Asia Pacific (New Zealand), Asia Pacific (Thailand), Asia Pacific (Jakarta), Middle East (UAE), Asia Pacific (Hyderabad), Asia Pacific (Malaysia), Asia Pacific (Melbourne), AWS GovCloud (US-East), AWS GovCloud (US-West), Mexico (Central), South America (Chile), Israel (Tel Aviv), Asia Pacific (Taipei), Canada West (Calgary), Europe (Spain), Europe (Zurich) Region

**Parameters:**

None  

## AWS CloudFormation template
<a name="w2aac20c16c17b7e1575c19"></a>

To create AWS Config managed rules with AWS CloudFormation templates, see [Creating AWS Config Managed Rules With AWS CloudFormation Templates](aws-config-managed-rules-cloudformation-templates.md).