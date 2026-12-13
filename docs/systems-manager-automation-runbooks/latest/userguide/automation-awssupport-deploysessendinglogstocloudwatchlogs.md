

# `AWSSupport-DeploySESSendingLogsToCloudWatchLogs`

 **Description** 

 **The AWSSupport-DeploySESSendingLogsToCloudWatchLogs ** automation runbook helps configure the infrastructure required for Amazon Simple Email Service (Amazon SES) event publishing to Amazon CloudWatch Logs (CloudWatch Logs). This runbook sets up the components needed to capture email sending events and store them in CloudWatch Logs for monitoring and analysis. For more information about Amazon SES event publishing, see [Monitor email sending using Amazon SES event publishing](https://docs.aws.amazon.com/ses/latest/dg/monitor-using-event-publishing.html).

 When the `ApproveDeployAnalyticEnvironment` parameter is set to `approve`, this runbook creates new AWS resources in your AWS account. The CloudFormation stack is automatically deleted after the time specified in the `SleepTime` parameter unless set to `0`. 

 **How does it work?** 

This runbook performs the following actions:
+ Lists existing configuration sets that have event destinations configured for Amazon Simple Notification Service (Amazon SNS) topics or delivery streams.
+ Creates the infrastructure required for Amazon SES event publishing to CloudWatch Logs when the `ApproveDeployAnalyticEnvironment` parameter is set to `approve`.

When the `ApproveDeployAnalyticEnvironment` parameter is set to `approve`, the runbook creates the following resources:
+ An CloudFormation stack named `AWSSupport-SESSendingLogsToCloudWatchLogs` that includes:
  + Amazon SNS topic with AWS Key Management Service (AWS KMS) encryption
  + Amazon Simple Queue Service (Amazon SQS) queue
  + AWS Lambda function for processing email sending events
  + AWS Identity and Access Management (IAM) execution role `AWSSupport-SendingEventLogs-LambdaExecutionRole-{{REGION}}` with permissions for Amazon SQS and CloudWatch Logs, and the AWS managed policy `AWSLambdaSQSQueueExecutionRole` as its permissions boundary. The stack doesn't create this role if you specify an existing role in the `LambdaExecutionRoleArn` parameter.
  + CloudWatch Logs log group
  + AWS KMS key for encryption
  + Amazon SES configuration set with event destinations
+ The infrastructure processes email sending events in the following flow: Amazon SES Email Sending Events → Amazon SES Configuration Set → Amazon SNS Topic → Amazon SQS Queue → Lambda Function → CloudWatch Logs
+ Associates the created configuration set as the default configuration set for a specified Amazon SES identity when the `SesIdentity` parameter is provided.

 [Run this Automation (console)](https://console.aws.amazon.com/systems-manager/automation/execute/AWSSupport-DeploySESSendingLogsToCloudWatchLogs) 

**Document type**

Automation

**Owner**

Amazon

**Platforms**

/

**Required IAM permissions**

The `AutomationAssumeRole` parameter requires the following actions to use the runbook successfully.
+ `cloudformation:CreateStack`
+ `cloudformation:DeleteStack`
+ `cloudformation:DescribeStackEvents`
+ `cloudformation:DescribeStacks`
+ `ses:GetConfigurationSet`
+ `ses:GetConfigurationSetEventDestinations`
+ `ses:ListConfigurationSets`
+ `ses:DescribeConfigurationSet`
+ `ses:CreateConfigurationSet`
+ `ses:CreateConfigurationSetEventDestination`
+ `ses:UpdateConfigurationSetEventDestination`
+ `ses:DeleteConfigurationSet`
+ `ses:DeleteConfigurationSetEventDestination`
+ `ses:PutConfigurationSetDeliveryOptions`
+ `ses:PutEmailIdentityConfigurationSetAttributes`
+ `ses:TagResource`
+ `sqs:CreateQueue`
+ `sqs:SetQueueAttributes`
+ `sqs:TagQueue`
+ `sqs:DeleteQueue`
+ `sqs:GetQueueAttributes`
+ `logs:CreateLogGroup`
+ `logs:DeleteLogGroup`
+ `logs:PutRetentionPolicy`
+ `logs:TagResource`
+ `sns:CreateTopic`
+ `sns:Subscribe`
+ `sns:Unsubscribe`
+ `sns:SetTopicAttributes`
+ `sns:TagResource`
+ `sns:DeleteTopic`
+ `sns:GetTopicAttributes`
+ `lambda:DeleteEventSourceMapping`
+ `lambda:UpdateEventSourceMapping`
+ `lambda:CreateEventSourceMapping`
+ `lambda:CreateFunction`
+ `lambda:DeleteFunction`
+ `lambda:TagResource`
+ `lambda:GetFunction`
+ `lambda:GetEventSourceMapping`
+ `iam:CreateRole`
+ `iam:DeleteRole`
+ `iam:PassRole`
+ `iam:PutRolePolicy`
+ `iam:DeleteRolePolicy`
+ `iam:TagRole`
+ `iam:GetRole`
+ `kms:CreateKey`
+ `kms:PutKeyPolicy`
+ `kms:EnableKeyRotation`
+ `kms:ScheduleKeyDeletion`
+ `kms:TagResource`
+ `kms:DescribeKey`
+ `ssm:DescribeAutomationExecutions`
+ `ssm:GetAutomationExecution`
+ `tag:GetResources`

**Important**  
Don't grant these actions on `"Resource": "*"`. Use the following example policy, which scopes each action to the resources that the automation creates.

The following example policy is for the default setup, where the CloudFormation stack creates the Lambda execution role. Replace {{REGION}} and {{ACCOUNT\_ID}} with the Region and account where you run the automation, and {{LOG\_GROUP\_NAME}} with the value of `CloudWatchLogGroupName` (default `/ses/sending_event_logs`).

Example Policy: 

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "Stack",
            "Effect": "Allow",
            "Action": [
                "cloudformation:CreateStack",
                "cloudformation:DeleteStack",
                "cloudformation:DescribeStacks",
                "cloudformation:DescribeStackEvents"
            ],
            "Resource": "arn:aws:cloudformation:{{REGION}}:{{ACCOUNT_ID}}:stack/AWSSupport-SESSendingLogsToCloudWatchLogs/*"
        },
        {
            "Sid": "Function",
            "Effect": "Allow",
            "Action": [
                "lambda:CreateFunction",
                "lambda:DeleteFunction",
                "lambda:GetFunction",
                "lambda:TagResource"
            ],
            "Resource": "arn:aws:lambda:{{REGION}}:{{ACCOUNT_ID}}:function:AWSSupport-SESEventsToCloudWatchLogs"
        },
        {
            "Sid": "EventSourceMappingForThisFunction",
            "Effect": "Allow",
            "Action": "lambda:CreateEventSourceMapping",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "lambda:FunctionArn": "arn:aws:lambda:{{REGION}}:{{ACCOUNT_ID}}:function:AWSSupport-SESEventsToCloudWatchLogs"
                }
            }
        },
        {
            "Sid": "EventSourceMappingTags",
            "Effect": "Allow",
            "Action": [
                "lambda:TagResource"
            ],
            "Resource": "arn:aws:lambda:{{REGION}}:{{ACCOUNT_ID}}:event-source-mapping:*"
        },
        {
            "Sid": "EventSourceMappingOfThisFunction",
            "Effect": "Allow",
            "Action": "lambda:UpdateEventSourceMapping",
            "Resource": "arn:aws:lambda:{{REGION}}:{{ACCOUNT_ID}}:event-source-mapping:*",
            "Condition": {
                "StringEquals": {
                    "lambda:FunctionArn": "arn:aws:lambda:{{REGION}}:{{ACCOUNT_ID}}:function:AWSSupport-SESEventsToCloudWatchLogs"
                }
            }
        },
        {
            "Sid": "EventSourceMappingCleanupOfThisFunction",
            "Effect": "Allow",
            "Action": [
                "lambda:GetEventSourceMapping",
                "lambda:DeleteEventSourceMapping"
            ],
            "Resource": "*",
            "Condition": {
                "StringEqualsIfExists": {
                    "lambda:FunctionArn": "arn:aws:lambda:{{REGION}}:{{ACCOUNT_ID}}:function:AWSSupport-SESEventsToCloudWatchLogs"
                }
            }
        },
        {
            "Sid": "Logs",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:DeleteLogGroup",
                "logs:PutRetentionPolicy",
                "logs:TagResource"
            ],
            "Resource": [
                "arn:aws:logs:{{REGION}}:{{ACCOUNT_ID}}:log-group:{{LOG_GROUP_NAME}}",
                "arn:aws:logs:{{REGION}}:{{ACCOUNT_ID}}:log-group:{{LOG_GROUP_NAME}}:*",
                "arn:aws:logs:{{REGION}}:{{ACCOUNT_ID}}:log-group:/aws/lambda/AWSSupport-SESEventsToCloudWatchLogs",
                "arn:aws:logs:{{REGION}}:{{ACCOUNT_ID}}:log-group:/aws/lambda/AWSSupport-SESEventsToCloudWatchLogs:*"
            ]
        },
        {
            "Sid": "Topic",
            "Effect": "Allow",
            "Action": [
                "sns:CreateTopic",
                "sns:DeleteTopic",
                "sns:Subscribe",
                "sns:Unsubscribe",
                "sns:SetTopicAttributes",
                "sns:GetTopicAttributes",
                "sns:TagResource"
            ],
            "Resource": "arn:aws:sns:{{REGION}}:{{ACCOUNT_ID}}:AWSSupport-SendingEventLogs-Topic"
        },
        {
            "Sid": "Queue",
            "Effect": "Allow",
            "Action": [
                "sqs:CreateQueue",
                "sqs:DeleteQueue",
                "sqs:SetQueueAttributes",
                "sqs:GetQueueAttributes",
                "sqs:TagQueue"
            ],
            "Resource": "arn:aws:sqs:{{REGION}}:{{ACCOUNT_ID}}:AWSSupport-Queue-SendingEventLogs"
        },
        {
            "Sid": "ConfigurationSet",
            "Effect": "Allow",
            "Action": [
                "ses:CreateConfigurationSet",
                "ses:DeleteConfigurationSet",
                "ses:GetConfigurationSet",
                "ses:DescribeConfigurationSet",
                "ses:CreateConfigurationSetEventDestination",
                "ses:UpdateConfigurationSetEventDestination",
                "ses:DeleteConfigurationSetEventDestination",
                "ses:GetConfigurationSetEventDestinations",
                "ses:PutConfigurationSetDeliveryOptions",
                "ses:TagResource"
            ],
            "Resource": "arn:aws:ses:{{REGION}}:{{ACCOUNT_ID}}:configuration-set/AWSSupport-SendingEventLogs"
        },
        {
            "Sid": "ConfigurationSetDiscovery",
            "Effect": "Allow",
            "Action": "ses:GetConfigurationSetEventDestinations",
            "Resource": "arn:aws:ses:{{REGION}}:{{ACCOUNT_ID}}:configuration-set/*"
        },
        {
            "Sid": "SesAccountLevel",
            "Effect": "Allow",
            "Action": [
                "ses:ListConfigurationSets",
                "ses:PutEmailIdentityConfigurationSetAttributes"
            ],
            "Resource": "*"
        },
        {
            "Sid": "CreateKey",
            "Effect": "Allow",
            "Action": "kms:CreateKey",
            "Resource": "*"
        },
        {
            "Sid": "ManageKeyOnlyThroughCloudFormation",
            "Effect": "Allow",
            "Action": [
                "kms:PutKeyPolicy",
                "kms:EnableKeyRotation",
                "kms:ScheduleKeyDeletion",
                "kms:DescribeKey",
                "kms:TagResource"
            ],
            "Resource": "arn:aws:kms:{{REGION}}:{{ACCOUNT_ID}}:key/*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": "cloudformation.amazonaws.com"
                }
            }
        },
        {
            "Sid": "Automation",
            "Effect": "Allow",
            "Action": [
                "ssm:DescribeAutomationExecutions",
                "ssm:GetAutomationExecution",
                "tag:GetResources"
            ],
            "Resource": "*"
        },
        {
            "Sid": "CreateRoleWithBoundary",
            "Effect": "Allow",
            "Action": "iam:CreateRole",
            "Resource": "arn:aws:iam::{{ACCOUNT_ID}}:role/AWSSupport-SendingEventLogs-LambdaExecutionRole-{{REGION}}",
            "Condition": {
                "StringEquals": {
                    "iam:PermissionsBoundary": "arn:aws:iam::aws:policy/service-role/AWSLambdaSQSQueueExecutionRole"
                }
            }
        },
        {
            "Sid": "ManageRole",
            "Effect": "Allow",
            "Action": [
                "iam:DeleteRole",
                "iam:GetRole",
                "iam:TagRole"
            ],
            "Resource": "arn:aws:iam::{{ACCOUNT_ID}}:role/AWSSupport-SendingEventLogs-LambdaExecutionRole-{{REGION}}"
        },
        {
            "Sid": "InlinePolicyUnderBoundary",
            "Effect": "Allow",
            "Action": [
                "iam:PutRolePolicy",
                "iam:DeleteRolePolicy"
            ],
            "Resource": "arn:aws:iam::{{ACCOUNT_ID}}:role/AWSSupport-SendingEventLogs-LambdaExecutionRole-{{REGION}}",
            "Condition": {
                "StringEquals": {
                    "iam:PermissionsBoundary": "arn:aws:iam::aws:policy/service-role/AWSLambdaSQSQueueExecutionRole"
                }
            }
        },
        {
            "Sid": "PassStackRole",
            "Effect": "Allow",
            "Action": "iam:PassRole",
            "Resource": "arn:aws:iam::{{ACCOUNT_ID}}:role/AWSSupport-SendingEventLogs-LambdaExecutionRole-{{REGION}}",
            "Condition": {
                "StringEquals": {
                    "iam:PassedToService": "lambda.amazonaws.com"
                }
            }
        }
    ]
}
```

**Note**  
In the default setup, someone who can use this policy outside the automation can run their own code as the Lambda execution role, which can receive and delete messages in any Amazon SQS queue in the account. If the `AutomationAssumeRole` is shared, or the account has Amazon SQS queues with sensitive data, create the Lambda execution role in advance and specify it in `LambdaExecutionRoleArn`.

If you specify `LambdaExecutionRoleArn`, remove the statements `CreateRoleWithBoundary`, `ManageRole`, `InlinePolicyUnderBoundary`, and `PassStackRole` from the example policy, and add the following statement. Replace {{ACCOUNT\_ID}} with your account ID and {{LAMBDA\_EXECUTION\_ROLE\_NAME}} with the name of your role.

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "PassCustomerRole",
            "Effect": "Allow",
            "Action": "iam:PassRole",
            "Resource": "arn:aws:iam::{{ACCOUNT_ID}}:role/{{LAMBDA_EXECUTION_ROLE_NAME}}",
            "Condition": {
                "StringEquals": {
                    "iam:PassedToService": "lambda.amazonaws.com"
                }
            }
        }
    ]
}
```

 **Instructions** 

Follow these steps to configure the automation:

1. Navigate to [`AWSSupport-DeploySESSendingLogsToCloudWatchLogs`](https://console.aws.amazon.com/systems-manager/documents/AWSSupport-DeploySESSendingLogsToCloudWatchLogs/description) in Systems Manager under Documents.

1. Select **Execute automation.**

1. For the input parameters, enter the following:
   + **AutomationAssumeRole (Optional):**
     + Description: (Optional) The Amazon Resource Name (ARN) of the IAM role that allows Systems Manager Automation to perform the actions on your behalf. If no role is specified, Systems Manager Automation uses the permissions of the user that starts this runbook.
     + Type: `AWS::IAM::Role::Arn`
   + **ApproveDeployAnalyticEnvironment (Optional):**
     + Description: (Optional) Approval to deploy the Amazon SES event publishing infrastructure. Enter `approve` to create the CloudFormation stack and related resources. If left empty, the runbook only displays existing configuration sets with or Amazon SNS event destinations in the current region.
     + Type: `String`
     + Allow Pattern: `^$|^approve$`
     + Default: `""`
   + **SesIdentity (Optional):**
     + Description: (Optional) Amazon SES identity (email address or domain) to associate with the newly created configuration set as the default configuration set. This will overwrite any existing default configuration set for the specified identity.
     + Type: `String`
     + Default: `""`
   + **CloudWatchLogGroupName (Optional):**
     + Description: (Optional) Name of the CloudWatch Logs log group to create for storing Amazon SES email sending events.
     + Type: `String`
     + Allow Pattern: `^[0-9a-zA-Z_.#/\\-]{1,512}$`
     + Default: `/ses/sending_event_logs`
   + **MaskPIIData (Optional):**
     + Description: (Optional) Specify whether to mask personally identifiable information (PII) data such as destination email addresses and email subjects in CloudWatch Logs. Set to `False` to include this information in the logs.
     + Type: `String`
     + Allowed Values: `[True, False]`
     + Default: `True`
   + **SleepTime (Optional):**
     + Description: (Optional) Number of minutes to wait before automatically deleting the CloudFormation stack. The default is 24 hours (1,440 minutes), maximum is 7 days (10,080 minutes). Set to `0` to prevent automatic deletion.
     + Type: `String`
     + Allow Pattern: `^(?:[0-9]|[1-9]\\d{1,3}|100[0-7][0-9])$`
     + Default: `1440`
   + **RetainCloudWatchLogsOnDeletion (Optional):**
     + Description: (Optional) Specify whether to retain the CloudWatch Logs log group when the CloudFormation stack is deleted. Set to `False` to delete the log group along with the stack.
     + Type: `String`
     + Allowed Values: `[True, False]`
     + Default: `True`
   + **LambdaExecutionRoleArn (Optional):**
     + Description: (Optional) The ARN of an existing IAM role for the Lambda function. If you specify it, the automation doesn't create or change any IAM role.
     + Type: `AWS::IAM::Role::Arn`
     + Allow Pattern: `^$|^arn:aws[a-z-]*:iam::[0-9]{12}:role/[a-zA-Z0-9+=,.@_/-]+$`
     + Default: `""`
     + The role that you specify must meet these requirements:
       + The role trusts `lambda.amazonaws.com`.
       + The role allows `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:GetQueueAttributes` on the queue `AWSSupport-Queue-SendingEventLogs`.
       + The role allows `logs:CreateLogStream` and `logs:PutLogEvents` on the log group that you specify in `CloudWatchLogGroupName` and on `/aws/lambda/AWSSupport-SESEventsToCloudWatchLogs`.
   + **UniqueId (Optional):**
     + Description: (Optional) A unique identifier for the workflow.
     + Type: `String`
     + Allow Pattern: `\\{\\{ automation:EXECUTION_ID \\}\\}|[a-zA-Z0-9-]+`
     + Default: `{{ automation:EXECUTION_ID }}`
     + ax Characters: `64`

1. Select **Execute**.

1. The automation initiates.

1. The document performs the following steps:
   + **BranchOnValueOfParameterApproveDeployAnalyticEnvironment**

     Determines whether to deploy the Amazon SES event publishing infrastructure based on the `ApproveDeployAnalyticEnvironment` parameter value.
   + **GetEligibleConfigurationSets**

     Retrieves existing Amazon SES configuration sets and identifies those with event destinations configured for delivery streams or Amazon SNS topics.
   + **CheckConcurrency**

     Verifies that no existing stack exists and that no other concurrent executions of this runbook are creating the same stack.
   + **DeploySesEventDestinations**

     Creates the CloudFormation stack containing the Amazon SES event publishing infrastructure including Amazon SNS topic, Amazon SQS queue, Lambda function, and CloudWatch Logs log group.
   + **RelateConfigurationSetAsDefaultConfigurationSet**

     Associates the newly created Amazon SES configuration set as the default configuration set for the specified Amazon SES identity (if provided).
   + **SleepBeforeDeleteCloudFormationStack**

     Waits for the specified duration in the SleepTime parameter before proceeding to delete the CloudFormation stack.
   + **DeleteCloudFormationStack**

     Deletes the CloudFormation stack after the specified time period.

1. After completion, review the **Outputs** section for the detailed results of the execution.

 **References** 

Systems Manager Automation
+ [Run this Automation (console)](https://console.aws.amazon.com/systems-manager/documents/AWSSupport-DeploySESSendingLogsToCloudWatchLogs/description)
+ [Run an automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-working-executing.html)
+ [Setting up an Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup.html)
+ [Support Automation Workflows landing page](https://aws.amazon.com/premiumsupport/technology/saw/)