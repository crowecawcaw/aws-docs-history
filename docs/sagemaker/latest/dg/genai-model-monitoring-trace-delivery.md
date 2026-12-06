

# Set up trace delivery

SageMaker AI sends an endpoint's traces through AWS X-Ray to the endpoint's trace log group in Amazon CloudWatch Logs, `/aws/sagemaker/Endpoints/{{endpoint-name}}/traces`. Complete steps 1 and 3 once in each AWS account and Region where you monitor endpoints. Complete step 2 for each execution role that your endpoints use. If you can, complete these steps before you deploy an endpoint that you want to monitor, because an endpoint creates its trace log group only when one of its instances starts.

**To set up trace delivery**

1. To collect traces in CloudWatch Logs, enable CloudWatch Transaction Search. This setting applies to all X-Ray traces in the account and Region, not only your endpoints' traces. X-Ray then sends all of them to CloudWatch Logs, CloudWatch pricing applies to all of them, and X-Ray indexes only a percentage of them (1 percent by default) as trace summaries. After you enable Transaction Search, it can take 10 minutes before traces are available. For more information, see [Enable transaction search](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Enable-TransactionSearch.html) in the *Amazon CloudWatch User Guide*.

1. To let the endpoint send traces, and create and write to its trace log group, attach the following policy to the endpoint's execution role, or add its statements to an existing permissions policy of the role. The execution role is the AWS Identity and Access Management (IAM) role that the endpoint runs under:
   + For an endpoint that the agent in SageMaker AI optimizer deployed, it's the IAM role in the configuration summary that the agent showed before the deployment.
   + For another endpoint, it's the execution role of the endpoint's model, which is `ExecutionRoleArn` in the response of the [DescribeModel](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_DescribeModel.html) operation. For an endpoint that hosts inference components, it's the execution role of the endpoint configuration, which is `ExecutionRoleArn` in the response of the [DescribeEndpointConfig](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_DescribeEndpointConfig.html) operation.

   If the endpoint has more than one variant, such as a production variant and a shadow variant, each variant's model can have its own execution role. Attach the policy to each role. Replace {{region}} and {{account-id}} with your Region and AWS account ID. If a role's endpoints run in more than one Region, add the CloudWatch Logs resources for each Region.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "SendEndpointTraces",
         "Effect": "Allow",
         "Action": "xray:PutTraceSegments",
         "Resource": "*"
       },
       {
         "Sid": "CreateTraceLogGroups",
         "Effect": "Allow",
         "Action": "logs:CreateLogGroup",
         "Resource": [
           "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*/traces",
           "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*/traces:*"
         ]
       },
       {
         "Sid": "WriteTraceLogStreams",
         "Effect": "Allow",
         "Action": [ "logs:CreateLogStream", "logs:PutLogEvents" ],
         "Resource": "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*/traces:log-stream:*"
       }
     ]
   }
   ```

   The `xray:PutTraceSegments` action doesn't support resource-level permissions, so its statement uses `*`.
**Note**  
The `AmazonSageMakerFullAccess` managed policy includes the CloudWatch Logs permissions in this policy, but it doesn't include the `xray:PutTraceSegments` permission.

   An endpoint creates its trace log group when one of its instances starts. If the execution role didn't have these permissions at that time, the log group might not exist, and the endpoint's traces aren't stored. For an endpoint that is already running, create the log group. Replace {{region}} and {{endpoint-name}} with your Region and the name of your endpoint.

   ```bash
   aws logs create-log-group \
     --region {{region}} \
     --log-group-name /aws/sagemaker/Endpoints/{{endpoint-name}}/traces
   ```

   If the log group already exists, the command returns `ResourceAlreadyExistsException`, and you can continue.

1. [Optional] To let X-Ray write the traces to your endpoints' trace log groups, add the following CloudWatch Logs resource policy. Replace {{region}} and {{account-id}} with your Region and AWS account ID.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "SageMakerTracingXRayDelivery",
         "Effect": "Allow",
         "Principal": { "Service": "xray.amazonaws.com" },
         "Action": [ "logs:CreateLogStream", "logs:PutLogEvents" ],
         "Resource": "arn:aws:logs:{{region}}:{{account-id}}:log-group:/aws/sagemaker/Endpoints/*/traces:*",
         "Condition": {
           "ArnLike": { "aws:SourceArn": "arn:aws:xray:{{region}}:{{account-id}}:*" },
           "StringEquals": { "aws:SourceAccount": "{{account-id}}" }
         }
       }
     ]
   }
   ```

   To add the policy with the AWS Command Line Interface (AWS CLI), save it to a file, and then run the following command. Replace {{policy-file}} with the name of the file, without the `.json` extension.

   ```bash
   aws logs put-resource-policy \
     --region {{region}} \
     --policy-name SageMakerTracingXRayDelivery \
     --policy-document file://{{policy-file}}.json
   ```

   An account can have up to 10 CloudWatch Logs resource policies in each Region, and you can't increase this quota. If the account already has 10, add the statement to an existing policy instead. The `put-resource-policy` command replaces the whole policy document, so first get the existing document with `aws logs describe-resource-policies`, add the statement to it, and then run `put-resource-policy` with the existing policy name. For more information, see [CloudWatch Logs quotas](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/cloudwatch_limits_cwl.html) in the *Amazon CloudWatch Logs User Guide*.

**Expected result:** When the endpoint receives requests, its traces appear in the endpoint's trace log group. A missing permission doesn't cause an endpoint error. If no traces appear, check that the execution role has the policy from step 2, and check steps 1 and 3 and the trace log group with the following read-only commands:
+ `aws xray get-trace-segment-destination --region {{region}}`: Transaction Search is enabled when `Destination` is `CloudWatchLogs` and `Status` is `ACTIVE`.
+ `aws logs describe-resource-policies --region {{region}}`: The output includes the resource policy from step 3.
+ `aws logs describe-log-groups --region {{region}} --log-group-name-prefix /aws/sagemaker/Endpoints/{{endpoint-name}}/traces`: The output lists the endpoint's trace log group.

After you enable monitoring for the endpoint, you can also ask the agent why monitoring shows no results. The agent checks CloudWatch Transaction Search, the permissions of the endpoint's execution role, and the CloudWatch Logs resource policy, and reports what it finds. To fix a missing item, use the steps on this page. For more information, see [Troubleshoot monitoring](genai-model-monitoring-troubleshoot.md).

Next, set up the role for monitoring runs and the permissions to manage monitoring. For more information, see [Set up permissions for monitoring](genai-model-monitoring-permissions.md).