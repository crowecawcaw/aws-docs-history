

# `AWSSupport-ValidateMWAADependencies`

 **Description** 

The `AWSSupport-ValidateMWAADependencies` runbook validates Amazon Managed Workflows for Apache Airflow (Amazon MWAA) environment Python dependencies. It does this by running the amazon-mwaa-docker-images test command on an Amazon EC2 instance. This validates that your Python packages work with your target Airflow version. It also packages wheel files for environments without public network access.

 **Use cases:** 
+ **Dependency Validation**: Verify that dependencies (requirements file) with default or custom constraints are compatible before upgrading or downgrading the Amazon MWAA environment to a specific Airflow version.
+ **Package Wheel Files**: Generate packaged wheel files in `plugins.zip` for environments that lack public network access.

**Important**  
This automation incurs additional AWS costs. The automation provisions a `t3.large` Amazon EC2 instance with a 50 GB `gp3` volume in your account via CloudFormation. This instance fetches the amazon-mwaa-docker-images repository, validates dependencies, and packages wheel files. The instance is automatically terminated after execution.

**Note**  
If unsupported Python modules are detected: For versioned modules, the specific version is updated or removed, and the test command reruns. For unversioned modules, the module is commented out, and the test command reruns. This process continues until all modules are supported or the maximum retry limit (20 attempts) is reached.
Wheel file packaging executes only when the requirements file contains a `--find-links` directive pointing to a plugin path and the `--no-index` flag.
Requirements file and custom constraints file must be stored in the Amazon S3 bucket specified in the input parameters. All generated files including the updated `requirements.txt` file, `plugins.zip` file (if applicable), logs and the report are uploaded to the same Amazon S3 bucket.
This runbook only supports Airflow version 2.9.2 and later. If validation for a previous version is required, use aws-mwaa-local-runner.

 **How does it work?** 

The runbook performs the following steps:
+ Checks if the target Amazon S3 bucket potentially grants read or write public access to its objects.
+ Validates the input parameters including IAM permissions, Amazon S3 bucket location and ownership, file existence, target Airflow version, and subnet public network access.
+ Retrieves the latest Amazon Linux 2023 AMI.
+ Creates a CloudFormation stack including a security group and an Amazon MWAA runner Amazon EC2 instance. If you don't specify `InstanceProfileName`, the stack also creates an IAM role and an instance profile.
+ Waits for the Amazon EC2 instance to initialize.
+ Runs commands on the instance to validate the Amazon MWAA dependencies and download wheel files if required.
+ Cleans up the created resources by deleting the CloudFormation stack.
+ Generates the final report and uploads it to the Amazon S3 bucket.

 [Run this Automation (console)](https://console.aws.amazon.com/systems-manager/automation/execute/AWSSupport-ValidateMWAADependencies) 

**Document type**

Automation

**Owner**

Amazon

**Platforms**

/

**Required IAM permissions**

The `AutomationAssumeRole` parameter requires the following actions to use the runbook successfully.
+ cloudformation:CreateStack
+ cloudformation:DeleteStack
+ cloudformation:DescribeStacks
+ ec2:AuthorizeSecurityGroupEgress
+ ec2:CreateSecurityGroup
+ ec2:CreateTags
+ ec2:DeleteSecurityGroup
+ ec2:DescribeImages
+ ec2:DescribeInstances
+ ec2:DescribeInstanceStatus
+ ec2:DescribeRouteTables
+ ec2:DescribeSecurityGroups
+ ec2:DescribeSubnets
+ ec2:DescribeVpcs
+ ec2:ModifyInstanceAttribute
+ ec2:RevokeSecurityGroupEgress
+ ec2:RunInstances
+ ec2:TerminateInstances
+ iam:GetInstanceProfile
+ iam:PassRole
+ iam:SimulatePrincipalPolicy
+ s3:GetAccountPublicAccessBlock
+ s3:GetBucketAcl
+ s3:GetBucketLocation
+ s3:GetBucketPolicyStatus
+ s3:GetBucketPublicAccessBlock
+ s3:GetEncryptionConfiguration
+ s3:GetObject
+ s3:ListBucket
+ s3:PutObject
+ ssm:DescribeInstanceInformation
+ ssm:GetAutomationExecution
+ ssm:GetCommandInvocation
+ ssm:GetParameter
+ ssm:ListCommandInvocations
+ ssm:ListCommands
+ ssm:SendCommand
+ ssm:StartAutomationExecution
+ sts:GetCallerIdentity

This list assumes that you specify an existing instance profile in the `InstanceProfileName` parameter.

**Important**  
The runner instance runs code from your requirements file with the credentials of the IAM role in the instance profile. To prevent privilege escalation:  
Limit `iam:PassRole` to roles whose names start with `mwaa-runner-`, and only when the role is passed to Amazon EC2.
Don't grant the automation role IAM write permissions, such as `iam:CreateRole`, `iam:PutRolePolicy`, or `iam:AttachRolePolicy`. The runbook doesn't need them, and they would let anyone who can use the role give themselves more permissions.
Reserve the `mwaa-runner-` name prefix for runner roles that have only the permissions described for `InstanceProfileName`.

Example Policy: 

In the following example IAM policy, replace {{111122223333}} with your AWS account ID, {{ValidateMWAADependenciesAutomationRole}} with the name of the automation role, {{MWAARunnerInstanceProfile}} with the name of the instance profile that you pass in `InstanceProfileName`, and {{amzn-s3-demo-bucket}} with the name of your Amazon S3 bucket:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ActionsWithoutResourceLevelPermissions",
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeImages",
                "ec2:DescribeInstances",
                "ec2:DescribeInstanceStatus",
                "ec2:DescribeRouteTables",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeSubnets",
                "ec2:DescribeVpcs",
                "s3:GetAccountPublicAccessBlock",
                "ssm:DescribeInstanceInformation",
                "ssm:GetCommandInvocation",
                "ssm:ListCommandInvocations",
                "ssm:ListCommands",
                "sts:GetCallerIdentity"
            ],
            "Resource": "*"
        },
        {
            "Sid": "SimulateAutomationRolePolicy",
            "Effect": "Allow",
            "Action": "iam:SimulatePrincipalPolicy",
            "Resource": "arn:aws:iam::{{111122223333}}:role/{{ValidateMWAADependenciesAutomationRole}}"
        },
        {
            "Sid": "ReadAmazonLinuxAmiParameter",
            "Effect": "Allow",
            "Action": "ssm:GetParameter",
            "Resource": "arn:aws:ssm:*::parameter/aws/service/ami-amazon-linux-latest/*"
        },
        {
            "Sid": "RunnerCloudFormationStack",
            "Effect": "Allow",
            "Action": [
                "cloudformation:CreateStack",
                "cloudformation:DeleteStack",
                "cloudformation:DescribeStacks"
            ],
            "Resource": "arn:aws:cloudformation:*:{{111122223333}}:stack/MWAA-Runner-*"
        },
        {
            "Sid": "EC2WriteOnlyThroughCloudFormation",
            "Effect": "Allow",
            "Action": [
                "ec2:AuthorizeSecurityGroupEgress",
                "ec2:CreateSecurityGroup",
                "ec2:DeleteSecurityGroup",
                "ec2:RevokeSecurityGroupEgress",
                "ec2:RunInstances"
            ],
            "Resource": [
                "arn:aws:ec2:*:{{111122223333}}:*",
                "arn:aws:ec2:*::image/*"
            ],
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": "cloudformation.amazonaws.com"
                }
            }
        },
        {
            "Sid": "ManageRunnerInstanceThroughCloudFormation",
            "Effect": "Allow",
            "Action": [
                "ec2:ModifyInstanceAttribute",
                "ec2:TerminateInstances"
            ],
            "Resource": "arn:aws:ec2:*:{{111122223333}}:instance/*",
            "Condition": {
                "StringLike": {
                    "ec2:ResourceTag/Name": "mwaa-runner-*"
                },
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": "cloudformation.amazonaws.com"
                }
            }
        },
        {
            "Sid": "TagSecurityGroupThroughCloudFormation",
            "Effect": "Allow",
            "Action": "ec2:CreateTags",
            "Resource": "arn:aws:ec2:*:{{111122223333}}:security-group/*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": "cloudformation.amazonaws.com"
                }
            }
        },
        {
            "Sid": "TagInstanceAtLaunchThroughCloudFormation",
            "Effect": "Allow",
            "Action": "ec2:CreateTags",
            "Resource": "arn:aws:ec2:*:{{111122223333}}:instance/*",
            "Condition": {
                "StringEquals": {
                    "ec2:CreateAction": "RunInstances"
                },
                "ForAnyValue:StringEquals": {
                    "aws:CalledVia": "cloudformation.amazonaws.com"
                }
            }
        },
        {
            "Sid": "ReadSuppliedInstanceProfile",
            "Effect": "Allow",
            "Action": "iam:GetInstanceProfile",
            "Resource": "arn:aws:iam::{{111122223333}}:instance-profile/{{MWAARunnerInstanceProfile}}"
        },
        {
            "Sid": "PassRunnerRoleToEC2",
            "Effect": "Allow",
            "Action": "iam:PassRole",
            "Resource": "arn:aws:iam::{{111122223333}}:role/mwaa-runner-*",
            "Condition": {
                "StringEquals": {
                    "iam:PassedToService": "ec2.amazonaws.com"
                }
            }
        },
        {
            "Sid": "S3BucketAccess",
            "Effect": "Allow",
            "Action": [
                "s3:GetBucketAcl",
                "s3:GetBucketLocation",
                "s3:GetBucketPolicyStatus",
                "s3:GetBucketPublicAccessBlock",
                "s3:GetEncryptionConfiguration",
                "s3:GetObject",
                "s3:ListBucket",
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::{{amzn-s3-demo-bucket}}",
                "arn:aws:s3:::{{amzn-s3-demo-bucket}}/*"
            ]
        },
        {
            "Sid": "SSMAutomationExecution",
            "Effect": "Allow",
            "Action": [
                "ssm:GetAutomationExecution",
                "ssm:StartAutomationExecution"
            ],
            "Resource": [
                "arn:aws:ssm:*:*:automation-definition/AWSSupport-ValidateMWAADependencies:*",
                "arn:aws:ssm:*:*:automation-execution/*"
            ]
        },
        {
            "Sid": "SendCommandDocument",
            "Effect": "Allow",
            "Action": "ssm:SendCommand",
            "Resource": "arn:aws:ssm:*::document/AWS-RunShellScript"
        },
        {
            "Sid": "SendCommandOnlyToRunnerInstance",
            "Effect": "Allow",
            "Action": "ssm:SendCommand",
            "Resource": "arn:aws:ec2:*:{{111122223333}}:instance/*",
            "Condition": {
                "StringLike": {
                    "ssm:resourceTag/Name": "mwaa-runner-*"
                }
            }
        }
    ]
}
```

 **Instructions** 

Follow these steps to configure the automation:

1. Navigate to [`AWSSupport-ValidateMWAADependencies`](https://console.aws.amazon.com/systems-manager/documents/AWSSupport-ValidateMWAADependencies/description) in Systems Manager under the Documents section.

1. Choose **Execute automation**. Ensure your IAM role has the required permissions listed in the preceding permissions section before executing.

1. For the input parameters, enter the following:
   + **S3BucketName (Required):**

     Enter the name of the Amazon S3 bucket in your account where you want to upload the troubleshooting logs. Make sure the bucket policy does not grant unnecessary read/write permissions to parties that do not need access to the collected logs.
   + **RequirementsFilePath (Required):**

     The Amazon S3 object key of the requirements file in the Amazon S3 bucket. Must end with the `.txt` extension.
   + **ConstraintsFilePath (Optional):**

     The Amazon S3 object key of the custom constraints file in the Amazon S3 bucket. Must end with the `.txt` extension if provided.
   + **TargetAirflowVersion (Required):**

     The Airflow version to use for validating the dependencies. Target version must be supported by Amazon MWAA. Format: `X.Y.Z` (e.g., `2.9.2`).
   + **SubnetId (Required):**

     The subnet that has public network access to launch the Amazon MWAA runner Amazon EC2 instance. Format: `subnet-xxxxxxxxx`.
   + **InstanceProfileName (Optional):**

     The name of an existing instance profile for the Amazon MWAA runner instance. The name of the IAM role in the instance profile must start with `mwaa-runner-`. The role must trust `ec2.amazonaws.com` and have the `AmazonSSMManagedInstanceCore` managed policy attached. The role must also allow `s3:ListBucket` on the bucket, and `s3:GetObject` and `s3:PutObject` on the bucket objects. If you leave this empty, the automation creates a temporary role and instance profile. This requires IAM permissions that the example policy on this page doesn't grant.
   + **AutomationAssumeRole (Optional):**

     The Amazon Resource Name (ARN) of the IAM role that allows Systems Manager Automation to perform the actions on your behalf. If no role is specified, Systems Manager Automation uses the permissions of the user that starts this runbook.
   + **AcknowledgeIAMPolicyWarnings (Required):**

     This runbook pre-checks whether your IAM role has the required permissions using SimulatePrincipalPolicy. This check may produce inaccurate results if your policy uses Conditions or resource-level restrictions. Select `YES` to acknowledge this and proceed.

1. Choose **Execute**.

1. The automation initiates.

1. The document performs the following steps:
   + **`GetBucketPublicStatus`**:

     Checks if the target Amazon S3 bucket potentially grants read or write public access to its objects.
   + **`ValidateInput`**:

     Validates the input parameters including IAM permissions, Amazon S3 bucket location and ownership, file existence, target Airflow version, and subnet public network access.
   + **`BranchOnValidationResult`**:

     Branches the workflow based on whether the input parameters are valid.
   + **`GetLatestAMI`**:

     Retrieves the latest AMI for Amazon Linux 2023 image.
   + **`CreateMWAARunnerStack`**:

     Creates a CloudFormation stack including a security group and an Amazon MWAA runner Amazon EC2 instance tagged `Name=mwaa-runner-{{execution-id}}`. If you don't specify `InstanceProfileName`, the stack also creates an IAM role and an instance profile.
   + **`GetInstanceId`**:

     Retrieves the Amazon EC2 instance ID from the CloudFormation stack output.
   + **`WaitForInstanceInitialization`**:

     Checks the Amazon EC2 instance status and waits for the initialization.
   + **`RunCommands`**:

     Runs commands on the instance to validate the Amazon MWAA dependencies and download wheel files if required.
   + **`Cleanup`**:

     Cleans up the created resources by deleting the CloudFormation stack.
   + **`GenerateReport`**:

     Generates the final report based on previous steps' output and uploads the report to the Amazon S3 bucket.

1. After the automation completes, review the Outputs section for detailed execution results.

**References**

Systems Manager Automation
+ [Run this Automation (console)](https://console.aws.amazon.com/systems-manager/documents/AWSSupport-ValidateMWAADependencies/description)
+ [Run an automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-working-executing.html)
+ [Setting up an Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup.html)
+ [Support Automation Workflows](https://aws.amazon.com/premiumsupport/technology/saw/)