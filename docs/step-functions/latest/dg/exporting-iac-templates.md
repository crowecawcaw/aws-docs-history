

# Exporting your workflow to IaC templates

The AWS Step Functions console provides the ability to export and download saved workflows as AWS CloudFormation or AWS SAM (SAM) templates.

## Template configuration options
<a name="exporting-iac-templates-config-options"></a>

The following options are available with this feature. When you export and download an IaC template file, the console displays the options that apply to your saved state machine for selection.
+  **Include IAM role created by console on your behalf** – This option exports the execution role policies. It constructs an IAM role in the template and attaches it to the state machine resource. This option is only applicable if the state machine has an execution role that’s created by the console.
+  **Include CloudWatch Log Group** – Constructs a CloudWatch log group in the template and attaches it to the state machine resource. This option is only applicable if the state machine has a CloudWatch log group attached to it and the [log level](cw-logs.md#cloudwatch-log-level) is *not* set to `OFF`. 
+  **Replace resource references with DefinitionSubstitutions** – This option generates [DefinitionSubstitutions](concepts-sam-sfn.md#sam-definition-substitution-eg) for the following components: 
  + [Distributed Map](state-map-distributed.md) S3 fields.
  + `Activity` resources. The export includes `Activity` resources in the CloudFormation template for any `Run Activity` task. The export also provides `DefinitionSubstitutions` referencing the created `Activity` resources.
  + Any `ARN` or `S3URI` in the Payload field for all service integrations.
  + In addition to the `ARN` and `S3URI` fields, the export generates `DefinitionSubstitutions` for other frequently used service integration payload fields. The specific service integrations are the following: 
    + `athena:startQueryExecution`
    + `batch:submitJob`
    +  `dynamodb:getItem`, `dynamodb:updateItem`, `dynamodb:updateItem`, `dynamodb:deleteItem` 
    + `ecs:runTask`
    + `glue:startJobRun`
    + `http:invoke`
    + `lambda:invoke`
    + `sns:publish`
    + `sqs:sendMessage`
    + `states:startExecution`

## Export and download your workflow's IaC template
<a name="exporting-iac-templates-files-procedure"></a>

**To export your workflow into an IaC template file**

1. Open the [Step Functions console](https://console.aws.amazon.com/states/home?region=us-east-1#/) and select the state machine you want to work with. Make sure that any changes to the state machine are saved before you proceed to the next step.

1. Select **Export to CloudFormation or SAM template** from the **Actions** menu.

1. Select **Type** as either **SAM** or **CloudFormation** from the dialog box that appears.
   + If you selected the **CloudFormation** template, next choose either the **JSON** or **YAML** file format.
   + If you selected the **SAM** template, no formats choices are presented. The SAM template defaults to YAML file format.

1. Expand **Additional configurations**. By default all of the options are selected. Review and update the selection of options for your IaC template. The options are described in detail in the previous section titled [Template configuration options](#exporting-iac-templates-config-options). 

   If an option doesn't apply to your specific workflow, then it won't display in the dialogue box.

1. Choose **Download** to export and download your generated IaC template file.

## Required permissions
<a name="export-appcomposer-permissions"></a>

If you select the **Include IAM role created by console on your behalf** option, you must have permission to use the following API actions:
+ [iam:GetPolicy](https://docs.aws.amazon.com/IAM/latest/APIReference/API_GetPolicy.html)
+ [iam:GetPolicyVersion](https://docs.aws.amazon.com/IAM/latest/APIReference/API_GetPolicyVersion.html)
+ [iam:GetRole](https://docs.aws.amazon.com/IAM/latest/APIReference/API_GetRole.html)
+ [iam:GetRolePolicy](https://docs.aws.amazon.com/IAM/latest/APIReference/API_GetRolePolicy.html)
+ [iam:ListAttachedRolePolicies](https://docs.aws.amazon.com/IAM/latest/APIReference/API_ListAttachedRolePolicies.html)
+ [iam:ListRolePolicies](https://docs.aws.amazon.com/IAM/latest/APIReference/API_ListRolePolicies.html)