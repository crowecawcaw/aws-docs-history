

# Prerequisites for getting started with EMR Serverless

This section describes the administrative prerequisites for running EMR Serverless. These include account configuration and permissions management.

**Topics**
+ [Sign up for an AWS account](#sign-up-for-aws)
+ [Grant permissions](#setting-up-iam)
+ [Install and configure the AWS CLI](#setting-up-cli)
+ [Open the console](#opening-console)

## Sign up for an AWS account
<a name="sign-up-for-aws"></a>

To get started with AWS, you need an AWS account. There are two ways to sign up for AWS. If you want complete control over account configuration and where your content is stored, or if you have regulated workloads such as HIPAA or FedRAMP, use [Sign up for AWS (advanced)](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html). If you are a new user and want to use a login you already own to sign in to AWS and create an AWS environment with preconfigured defaults in select [AWS Regions](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html), use [Sign up for AWS](https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html).

## Grant permissions
<a name="setting-up-iam"></a>

In production environments, we suggest that you use finer-grained policies. For examples of such policies, refer to [User access policy examples for EMR Serverless](security-iam-user-access-policies.md). To learn more about access management, refer to [Access management for AWS resources](https://docs.aws.amazon.com/IAM/latest/UserGuide/access.html) in the IAM User Guide.

For users who need to get started with EMR Serverless in a sandbox environment, use a policy similar to the following:

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Sid": "EMRStudioCreate",
      "Effect": "Allow",
      "Action": [
        "elasticmapreduce:CreateStudioPresignedUrl",
        "elasticmapreduce:DescribeStudio",
        "elasticmapreduce:CreateStudio",
        "elasticmapreduce:ListStudios"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Sid": "EMRServerlessFullAccess",
      "Effect": "Allow",
      "Action": [
        "emr-serverless:*"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Sid": "AllowEC2ENICreationWithEMRTags",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateNetworkInterface"
      ],
      "Resource": [
        "arn:aws:ec2:*:*:network-interface/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:CalledViaLast": "ops.emr-serverless.amazonaws.com"
        }
      }
    },
    {
      "Sid": "AllowEMRServerlessServiceLinkedRoleCreation",
      "Effect": "Allow",
      "Action": [
        "iam:CreateServiceLinkedRole"
      ],
      "Resource": [
        "arn:aws:iam::*:role/aws-service-role/*"
      ]
    }
  ]
}
```

------

To provide access, add permissions to your users, groups, or roles:
+ Users and groups in AWS IAM Identity Center:

  Create a permission set. Follow the instructions in [Create a permission set](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) in the *AWS IAM Identity Center User Guide*.
+ Users managed in IAM through an identity provider:

  Create a role for identity federation. Follow the instructions in [Create a role for a third-party identity provider (federation)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp.html) in the *IAM User Guide*.
+ IAM users:
  + Create a role that your user can assume. Follow the instructions in [Create a role for an IAM user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user.html) in the *IAM User Guide*.
  + (Not recommended) Attach a policy directly to a user or add a user to a user group. Follow the instructions in [Adding permissions to a user (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_change-permissions.html#users_change_permissions-add-console) in the *IAM User Guide*.

### Grant programmatic access
<a name="setting-up-access"></a>

Users need programmatic access if they want to interact with AWS outside of the AWS Management Console. The way to grant programmatic access depends on the type of user that's accessing AWS.

To grant users programmatic access, choose one of the following options.



| Which user needs programmatic access? | To | By | 
| --- | --- | --- | 
| IAM | (Recommended) Use console credentials as temporary credentials to sign programmatic requests to the AWS CLI, AWS SDKs, or AWS APIs. | Following the instructions for the interface that you want to use.<br />+  For the AWS CLI, see [Login for AWS local development](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html) in the *AWS Command Line Interface User Guide*. <br />+  For AWS SDKs, see [Login for AWS local development](https://docs.aws.amazon.com/sdkref/latest/guide/access-login.html) in the *AWS SDKs and Tools Reference Guide*.  | 
| Workforce identity<br />(Users managed in IAM Identity Center) | Use temporary credentials to sign programmatic requests to the AWS CLI, AWS SDKs, or AWS APIs. | Following the instructions for the interface that you want to use.<br />+  For the AWS CLI, see [Configuring the AWS CLI to use AWS IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) in the *AWS Command Line Interface User Guide*. <br />+  For AWS SDKs, tools, and AWS APIs, see [IAM Identity Center authentication](https://docs.aws.amazon.com/sdkref/latest/guide/access-sso.html) in the *AWS SDKs and Tools Reference Guide*.  | 
| IAM | Use temporary credentials to sign programmatic requests to the AWS CLI, AWS SDKs, or AWS APIs. | Following the instructions in [Using temporary credentials with AWS resources](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html) in the IAM User Guide. | 
| IAM | (Not recommended)Use long-term credentials to sign programmatic requests to the AWS CLI, AWS SDKs, or AWS APIs. | Following the instructions for the interface that you want to use.<br />+  For the AWS CLI, see [Authenticating using IAM user credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-user.html) in the *AWS Command Line Interface User Guide*. <br />+  For AWS SDKs and tools, see [Authenticate using long-term credentials](https://docs.aws.amazon.com/sdkref/latest/guide/access-iam-users.html) in the *AWS SDKs and Tools Reference Guide*. <br />+  For AWS APIs, see [Managing access keys for IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) in the *IAM User Guide*.  | 

## Install and configure the AWS CLI
<a name="setting-up-cli"></a>

Use the AWS Command Line Interface (AWS CLI) version 2 to call EMR Serverless APIs with temporary credentials. A named profile groups configuration and credential information for your CLI commands. This procedure creates a profile and verifies the identity and AWS Region that your commands use.

Complete this setup before following [Getting started from the AWS CLI](gs-cli.md). For console instructions, see [Getting started with EMR Serverless from the console](gs-console.md).

The examples use a new profile named `emr-serverless`. If that name is already in use, choose another name and replace it throughout this procedure.

**To configure and verify the AWS CLI**

1. Install the latest version of the AWS CLI version 2. For instructions on installing or updating the CLI, see [Installing or updating the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) in the *AWS CLI User Guide*.

1. Configure the profile with the sign-in method that you use to access your AWS account. Choose Console credentials for an IAM user or federated IAM role, or IAM Identity Center for a workforce identity.

------
#### [ Console credentials ]

   If you sign in with an IAM user or a federated IAM role, use your console session to obtain temporary credentials. This method requires AWS CLI version 2.32.0 or later and local development sign-in permissions. For instructions on signing in, see [Login for AWS local development using console credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html) in the *AWS CLI User Guide*.

   Run the following AWS CLI command and complete the browser sign-in:

   ```bash
   aws login --profile emr-serverless
   ```

------
#### [ IAM Identity Center ]

   If you use an AWS IAM Identity Center workforce identity, obtain your access portal URL, IAM Identity Center Region, and account and role assignment from your administrator. For instructions on configuring the profile, see [Configuring IAM Identity Center authentication with the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) in the *AWS CLI User Guide*.

   Run the following AWS CLI command and complete the configuration prompts:

   ```bash
   aws configure sso --profile emr-serverless
   ```

   Sign in to the configured profile with the following AWS CLI command:

   ```bash
   aws sso login --profile emr-serverless
   ```

------

1. Set the AWS Region where you create or access your EMR Serverless resources. Replace `{{region-code}}` with your Region code, such as `us-east-1`. For supported Regions, see [Service endpoints](endpoints-quotas.md#endpoints).

   Run the following AWS CLI command:

   ```bash
   aws configure set region {{region-code}} --profile emr-serverless
   ```

   This resource Region might differ from the Region that hosts your IAM Identity Center directory.

1. Select the profile for your current terminal session. Run the command for your shell:

------
#### [ Bash or Zsh ]

   Run the following Bash or Zsh command:

   ```bash,zsh
   export AWS_PROFILE=emr-serverless
   ```

------
#### [ PowerShell ]

   Run the following PowerShell command:

   ```powershell
   $env:AWS_PROFILE="emr-serverless"
   ```

------
#### [ Windows Command Prompt ]

   Run the following Windows Command Prompt command:

   ```
   set "AWS_PROFILE=emr-serverless"
   ```

------

   Repeat this step when you open a new terminal. The CLI tutorial uses Bash or Zsh.

1. Check the effective configuration with the following AWS CLI command:

   ```bash
   aws configure list
   ```

   Verify that the profile is `emr-serverless`, the credentials come from your chosen sign-in method, and the Region is where you intend to use EMR Serverless. The output shows the source of each setting.

   Environment variables can override profile settings. If the configuration is unexpected, check for credential variables such as `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN`, and Region variables `AWS_REGION` and `AWS_DEFAULT_REGION`. Remove unintended overrides from your terminal and repeat this check. For more information about environment variables, see [Configuring environment variables for the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html) in the *AWS CLI User Guide*.

1. Verify the identity used by commands in this terminal with the following AWS CLI command:

   ```bash
   aws sts get-caller-identity --output json
   ```

   Confirm that `Account` and `Arn` identify the account and identity you selected during sign-in. If the command fails or returns an unexpected identity, correct the sign-in or configuration before continuing. If your session has expired, repeat the sign-in command for your chosen method.

   A successful identity check confirms authentication. It does not verify permissions to use EMR Serverless. For more information about required permissions, see [Grant permissions](#setting-up-iam).

Continue in the same terminal with the verified profile and Region. Explicit `--profile` and `--region` options override those selections. Verify the configuration and identity again if you change them.

## Open the console
<a name="opening-console"></a>

Most of the console-oriented topics in this section start from the [Amazon EMR console](https://console.aws.amazon.com/elasticmapreduce/home). If you aren't already signed in to your AWS account, sign in, then open the [Amazon EMR console](https://console.aws.amazon.com/elasticmapreduce/home) and continue to the next section to continue getting started with Amazon EMR.