

# Set up permissions for monitoring

Monitoring uses two sets of permissions: an AWS Identity and Access Management (IAM) role that SageMaker AI assumes for each monitoring run, and permissions for the role that manages monitoring and views the results. In SageMaker AI optimizer, the agent and the monitoring pages use the execution role of your SageMaker AI user profile, or the default execution role of your domain if your user profile doesn't have one. This topic refers to that role as your domain role.

## Set up a role for monitoring runs
<a name="genai-model-monitoring-role"></a>

Each monitoring configuration names an IAM role in the same AWS account as the endpoint. For each run, SageMaker AI assumes the role to read the endpoint's traces, evaluate them, and write the results. You can create a role for monitoring runs or use an existing role, such as your domain role. To use an existing role, add the following statements to its trust policy and its permissions policy. Don't replace the existing policies, because other workloads might use the role.

**To set up a role for monitoring runs**

1. If you don't use an existing role, create one. For more information, see [Create a role using custom trust policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-custom.html) in the *IAM User Guide*. To let SageMaker AI assume the role for monitoring runs, use the following trust policy for a new role, or add its statement to the trust policy of an existing role. The conditions limit the statement to monitoring configurations in your account and Region. Replace {{region}} and {{account-id}} with your Region and AWS account ID. To use the role in more than one Region, use `*` for the Region in the `aws:SourceArn` value, and add the Region-specific resources of the next step for each Region.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AllowMonitoringRuns",
         "Effect": "Allow",
         "Principal": { "Service": "job.sagemaker.amazonaws.com" },
         "Action": [ "sts:AssumeRole", "sts:TagSession" ],
         "Condition": {
           "StringEquals": { "aws:SourceAccount": "{{account-id}}" },
           "ArnLike": { "aws:SourceArn": "arn:aws:sagemaker:{{region}}:{{account-id}}:model-monitor-config/*" }
         }
       }
     ]
   }
   ```

   For more information about these conditions, see [Cross-service confused deputy prevention](security-confused-deputy-prevention.md).

1. To let the role read traces, write results and metrics, read your evaluation criteria, and invoke judge models, attach the following policy to the role, or add its statements to an existing permissions policy of the role. Replace {{region}} and {{account-id}} with your Region and AWS account ID.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "QueryEndpointTraces",
         "Effect": "Allow",
         "Action": "logs:StartQuery",
         "Resource": [
           "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*/traces",
           "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*/traces:*"
         ]
       },
       {
         "Sid": "ReadQueryResults",
         "Effect": "Allow",
         "Action": "logs:GetQueryResults",
         "Resource": "*"
       },
       {
         "Sid": "WriteEvaluationResults",
         "Effect": "Allow",
         "Action": [ "logs:CreateLogStream", "logs:PutLogEvents" ],
         "Resource": "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*/traces:log-stream:*"
       },
       {
         "Sid": "PublishEvaluationMetrics",
         "Effect": "Allow",
         "Action": "cloudwatch:PutMetricData",
         "Resource": "*",
         "Condition": {
           "StringEquals": { "cloudwatch:namespace": "AWS/SageMaker/OnlineEval" }
         }
       },
       {
         "Sid": "ReadEvaluationCriteria",
         "Effect": "Allow",
         "Action": "sagemaker:DescribeHubContent",
         "Resource": [
           "arn:aws:sagemaker:{{region}}:{{account-id}}:hub/*",
           "arn:aws:sagemaker:{{region}}:{{account-id}}:hub-content/*"
         ]
       },
       {
         "Sid": "InvokeJudgeModels",
         "Effect": "Allow",
         "Action": [ "bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream" ],
         "Resource": [
           "arn:aws:bedrock:*::foundation-model/*",
           "arn:aws:bedrock:{{region}}:{{account-id}}:inference-profile/*"
         ]
       }
     ]
   }
   ```

   The `ReadQueryResults` and `PublishEvaluationMetrics` statements use `*` as the resource. The `cloudwatch:namespace` condition limits the `PublishEvaluationMetrics` statement to the monitoring namespace. The `InvokeJudgeModels` statement allows foundation models in every Region because built-in evaluators call their judge model through a cross-Region inference profile, and the evaluator of a large language model (LLM) judge that uses your own prompt can name one. A role that uses an inference profile also needs permission for the model in each Region that the profile can route to. If an evaluator names an application inference profile as its judge model, also allow the role to invoke that profile. If your account belongs to an organization in AWS Organizations, the organization's service control policies (SCPs) must also allow Amazon Bedrock inference in each of those Regions. If an SCP denies one of them, the judge model calls fail and the traces are unevaluable.

1. If your evaluators use other resources, add permissions for them. For a custom evaluator that runs as an AWS Lambda function, grant `lambda:InvokeFunction` on that function. The function must be in the same AWS account and Region as the endpoint. For an LLM judge that uses your own prompt, grant `s3:GetObject` on the prompt object that its evaluator names in Amazon S3, and `kms:Decrypt` on its key if the object is encrypted with an AWS Key Management Service (AWS KMS) key.

**Expected result:** The role has the trust policy and the permissions that monitoring runs need. Note the role's Amazon Resource Name (ARN), for example, `arn:aws:iam::{{account-id}}:role/{{monitoring-role-name}}`. You give the ARN to the agent when you enable monitoring.

Also make sure that your account can use the judge models in Amazon Bedrock. An LLM judge that uses your own prompt calls the judge model that its evaluator names. Anthropic Claude Haiku 4.5, which built-in evaluators call, needs two one-time steps in each AWS account. First, submit the Anthropic use case details, unless your organization's management account already submitted them. Second, have a user or role that has the AWS Marketplace permissions `aws-marketplace:Subscribe`, `aws-marketplace:Unsubscribe`, and `aws-marketplace:ViewSubscriptions` invoke the model once, for example, in a playground in the Amazon Bedrock console. The account also needs a valid payment method for AWS Marketplace purchases. The role for monitoring runs can't complete these steps. Until both steps are complete, built-in evaluators can't score your traces. A judge model from a third-party provider that one of your evaluators names can need the same steps. For more information, see [Request access to models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) in the *Amazon Bedrock User Guide*.

For more information about roles, see [How to use SageMaker AI execution roles](sagemaker-roles.md).

## Grant permissions to manage and view monitoring
<a name="genai-model-monitoring-user-permissions"></a>

In addition to the permissions that SageMaker AI optimizer requires, your domain role needs the following permissions to enable and change monitoring and to read its results. Replace {{region}}, {{account-id}}, and {{monitoring-role-name}} with your values. If the role for monitoring runs has a path, include the path in the role's ARN.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageMonitoringConfigurations",
      "Effect": "Allow",
      "Action": [
        "sagemaker:CreateModelMonitorConfig",
        "sagemaker:GetModelMonitorConfig",
        "sagemaker:UpdateModelMonitorConfig",
        "sagemaker:DeleteModelMonitorConfig",
        "sagemaker:GetModelMonitorExecution",
        "sagemaker:ListModelMonitorExecutions",
        "sagemaker:AddTags"
      ],
      "Resource": "arn:aws:sagemaker:{{region}}:{{account-id}}:model-monitor-config/*"
    },
    {
      "Sid": "ReadMonitoredResources",
      "Effect": "Allow",
      "Action": [
        "sagemaker:DescribeEndpoint",
        "sagemaker:DescribeEndpointConfig",
        "sagemaker:DescribeInferenceComponent",
        "sagemaker:DescribeHubContent",
        "sagemaker:ListHubContents"
      ],
      "Resource": [
        "arn:aws:sagemaker:{{region}}:{{account-id}}:endpoint/*",
        "arn:aws:sagemaker:{{region}}:{{account-id}}:endpoint-config/*",
        "arn:aws:sagemaker:{{region}}:{{account-id}}:inference-component/*",
        "arn:aws:sagemaker:{{region}}:{{account-id}}:hub/*",
        "arn:aws:sagemaker:{{region}}:{{account-id}}:hub-content/*"
      ]
    },
    {
      "Sid": "AddEndpointToProject",
      "Effect": "Allow",
      "Action": "sagemaker:AddAssociation",
      "Resource": "arn:aws:sagemaker:{{region}}:{{account-id}}:context/*"
    },
    {
      "Sid": "PassMonitoringRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::{{account-id}}:role/{{monitoring-role-name}}"
    },
    {
      "Sid": "QueryMonitoringResults",
      "Effect": "Allow",
      "Action": [ "logs:DescribeLogStreams", "logs:StartQuery" ],
      "Resource": "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*"
    },
    {
      "Sid": "MonitoringLookups",
      "Effect": "Allow",
      "Action": [
        "sagemaker:ListModelMonitorConfigs",
        "sagemaker:ListEndpoints",
        "sagemaker:ListHubs",
        "sagemaker:ListContexts",
        "sagemaker:ListArtifacts",
        "sagemaker:ListAssociations",
        "sagemaker:QueryLineage",
        "logs:DescribeLogGroups",
        "logs:GetQueryResults",
        "cloudwatch:GetMetricData",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:ListMetrics",
        "cloudwatch:DescribeAlarmsForMetric"
      ],
      "Resource": "*"
    }
  ]
}
```

The `QueryMonitoringResults` statement lets the role query the log groups of every endpoint in the account and Region, including the trace log groups that hold captured requests and responses, so everyone who uses the role can read them. The wildcard at the end of its resource matches each log group's ARN with and without the `:*` suffix. To limit the statement to specific endpoints, replace its `Resource` element with the following element, which lists the ARNs of an endpoint's two log groups, with and without the `:*` suffix. Repeat the four ARNs for each endpoint. Also check that no other policy of the role grants broader access to these log groups.

```json
"Resource": [
  "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/{{endpoint-name}}",
  "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/{{endpoint-name}}:*",
  "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/{{endpoint-name}}/traces",
  "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/{{endpoint-name}}/traces:*"
]
```

The `MonitoringLookups` statement uses `*` as the resource, because most of its actions are list and read operations that don't support resource-level permissions.

If you call the SageMaker AI API operations yourself instead of using SageMaker AI optimizer, the user or role that calls them needs the permissions for those operations. To create a monitoring configuration, or to change a configuration's role with `RoleArn` in an `UpdateModelMonitorConfig` request, the caller also needs `iam:PassRole` on the role for monitoring runs, as in the `PassMonitoringRole` statement. Other updates, such as pausing and resuming, don't need `iam:PassRole`.

When a permission is missing, the agent tells you which one. The following tasks need additional permissions:
+ To check trace delivery, your domain role needs `xray:GetTraceSegmentDestination`, `logs:DescribeResourcePolicies`, and `sagemaker:DescribeModel`. It also needs `iam:SimulatePrincipalPolicy` with the endpoint's execution role as the resource. To check that the role for monitoring runs exists, your domain role needs `iam:GetRole` on that role. Without these permissions, the agent tells you which checks it couldn't run.
+ To create or update alarms, your domain role needs `cloudwatch:PutMetricAlarm` and `cloudwatch:DescribeAlarms`. To delete an alarm, it needs `cloudwatch:DeleteAlarms`. To create an alarm that sends notifications, your domain role also needs `sns:GetTopicAttributes` on the Amazon Simple Notification Service (Amazon SNS) topic that receives them, and `kms:DescribeKey` and `kms:GetKeyPolicy` on the topic's AWS KMS key if the topic is encrypted.
+ To save traces as a dataset, your domain role needs `s3:GetObject`, `s3:PutObject`, and `s3:AbortMultipartUpload` on the `datasets/` prefix of your default Amazon S3 bucket for SageMaker AI, `sagemaker-{{region}}-{{account-id}}`. To register the dataset in SageMaker AI, it needs `sagemaker:DescribeHub`, `sagemaker:ImportHubContent`, and `sagemaker:AddTags`.

To view results on the monitoring pages of SageMaker AI optimizer, also complete the following setup:
+ Make sure that the CloudWatch Dataset integration in the endpoint's AWS account and Region forwards your endpoints' trace log groups to the CloudWatch Dataset. Monitoring writes its results to each endpoint's trace log group. An account can have one CloudWatch Dataset integration in each Region. If the account doesn't have one, create it. If you create the integration only for monitoring, you can forward only your endpoint log groups: grant the integration's role `logs:IntegrateWithDataset` on `arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*` instead of on all log groups. If the account already has an integration, don't remove log groups from its role, because other users of CloudWatch Omni might rely on them. Forwarding applies to log data that arrives after forwarding starts, so the pages might not show results that monitoring wrote earlier. When you set up CloudWatch Omni in an account and Region for the first time, CloudWatch backfills up to 7 days of existing log data. For more information, see [Forwarding to the Dataset](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-send-telemetry.html#omni-send-telemetry-forwarding-to-the-dataset) in the *Amazon CloudWatch User Guide*.
+ Grant your domain role permission to query the CloudWatch Dataset: `cloudwatch:StartTelemetryQuerySession`, `cloudwatch:StopTelemetryQuerySession`, `cloudwatch:ListTelemetryQuerySessions`, `cloudwatch:StartTelemetryQuery`, `cloudwatch:GetTelemetryQueryResults`, and `cloudwatch:GetRecords`. Grant these actions on all resources (`*`). A role that has them can read every record that your account forwards to the CloudWatch Dataset, not only the records from your endpoint log groups.

Next, enable monitoring for your endpoint. For more information, see [Enable monitoring](genai-model-monitoring-enable.md).