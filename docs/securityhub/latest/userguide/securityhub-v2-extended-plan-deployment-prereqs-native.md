

# Prerequisites for Native Cloud Security Architecture Platform

Native Cloud Security Architecture Platform deploys the Resource scanning capability from the management account. You need the deployment invoker role, the tenant access role, and the management account role. You can create the roles with the onboarding templates or manually. For the policies of each role, see [IAM roles for auto deployment](#securityhub-v2-extended-plan-deployment-prereqs-roles).

For the product ID, provider ID, and provider account ID of Native Cloud Security Architecture Platform, see [Provider values](#securityhub-v2-extended-plan-deployment-prereqs-providers). The onboarding templates use these values as defaults.

## Creating the roles with the onboarding templates
<a name="securityhub-v2-extended-plan-deployment-prereqs-native-template"></a>

AWS provides onboarding templates for Native Cloud Security Architecture Platform. The onboarding templates are CloudFormation templates that create the IAM roles for this product, so that you can set up the prerequisites quickly.

Native Cloud Security Architecture Platform has two onboarding templates. The template for the delegated administrator account creates the deployment invoker role and the tenant access role. By default, it also creates a customer managed key for your tenant data. The template for the management account creates the management account role. Create the stack in the delegated administrator account first, because the management account role trusts the deployment invoker role.

The onboarding templates have the following URLs:
+ Delegated administrator account: `https://shx-provider-template-artifacts-us-west-2.s3.us-west-2.amazonaws.com/prod-pj3ysefknw5ro/onboarding/1.0/onboarding-da-template.yaml`
+ Management account: `https://shx-provider-template-artifacts-us-west-2.s3.us-west-2.amazonaws.com/prod-pj3ysefknw5ro/onboarding/1.0/onboarding-ma-template.yaml`

------
#### [ Console ]

**To create the roles in the delegated administrator account**

1. In the delegated administrator account, create a stack in the CloudFormation console with the template URL for the delegated administrator account. Use the deployment Region, the Region where you configure auto deployment.

1. For `ManagementAccountId`, enter the ID of your management account.

1. (Optional) To use an AWS owned key instead of a customer managed key, set `EncryptWithCustomerManagedKey` to `false`.

1. Keep the default values of the other parameters.

1. Select the acknowledgment that CloudFormation might create IAM resources with custom names, and then choose **Create stack**.

1. After the stack is created, on the **Outputs** tab, note the value of `InvokerRoleArn`. If the template created a customer managed key, also note the value of `ProviderTenantKeyArn`.

   When you configure auto deployment, choose this role for **Deployment invoker role**. If the template created a key, use this key to encrypt your tenant data. For more information, see [Creating a tenant and a deployment](securityhub-v2-extended-plan-deployment-setup.md#securityhub-v2-extended-plan-deployment-setup-proc). If you delete the stack, CloudFormation keeps the key.

------
#### [ AWS CLI ]

**To create the roles in the delegated administrator account (AWS CLI)**

1. In the delegated administrator account, run the [`create-stack`](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/create-stack.html) command in the deployment Region. This command creates a stack from the onboarding template. The stack creates the deployment invoker role, the tenant access role, and, by default, a customer managed key.

   ```bash
   aws cloudformation create-stack --stack-name {{stack-name}} --template-url https://shx-provider-template-artifacts-us-west-2.s3.us-west-2.amazonaws.com/prod-pj3ysefknw5ro/onboarding/1.0/onboarding-da-template.yaml --parameters ParameterKey=ManagementAccountId,ParameterValue={{111122223333}} --capabilities CAPABILITY_NAMED_IAM --region {{us-west-2}}
   ```

   Replace {{stack-name}} with a name for the stack, and {{111122223333}} with the ID of your management account.

1. (Optional) To use an AWS owned key instead of a customer managed key, add the following parameter to `--parameters`:

   ```bash
   ParameterKey=EncryptWithCustomerManagedKey,ParameterValue=false
   ```

1. After the stack status is `CREATE_COMPLETE`, run `describe-stacks`. The output shows the stack outputs, including the role ARNs.

   ```bash
   aws cloudformation describe-stacks --stack-name {{stack-name}} --query 'Stacks[0].Outputs' --region {{us-west-2}}
   ```

1. Note the value of `InvokerRoleArn`. If the template created a customer managed key, also note the value of `ProviderTenantKeyArn`.

   When you configure auto deployment, use this role as the deployment invoker role. If the template created a key, use this key to encrypt your tenant data. For more information, see [Creating a tenant and a deployment](securityhub-v2-extended-plan-deployment-setup.md#securityhub-v2-extended-plan-deployment-setup-proc). If you delete the stack, CloudFormation keeps the key.

------

------
#### [ Console ]

**To create the role in the management account**

1. In the management account, create a stack in the CloudFormation console with the template URL for the management account.

1. For `DelegatedAdminInvokerRoleArn`, enter the value of `InvokerRoleArn`.

1. Select the acknowledgment that CloudFormation might create IAM resources with custom names, and then choose **Create stack**.

1. After the stack is created, on the **Outputs** tab, note the value of `ManagementAccountCrossAccountRoleArn`. When you configure auto deployment, enter this value for **Management account role ARN**.

------
#### [ AWS CLI ]

**To create the role in the management account (AWS CLI)**

1. In the management account, run the [`create-stack`](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/create-stack.html) command. This command creates a stack from the onboarding template, which creates the management account role.

   ```bash
   aws cloudformation create-stack --stack-name {{stack-name}} --template-url https://shx-provider-template-artifacts-us-west-2.s3.us-west-2.amazonaws.com/prod-pj3ysefknw5ro/onboarding/1.0/onboarding-ma-template.yaml --parameters ParameterKey=DelegatedAdminInvokerRoleArn,ParameterValue={{invoker-role-arn}} --capabilities CAPABILITY_NAMED_IAM --region {{us-west-2}}
   ```

   Replace {{stack-name}} with a name for the stack, and {{invoker-role-arn}} with the value of `InvokerRoleArn`.

1. After the stack status is `CREATE_COMPLETE`, run `describe-stacks`. The output shows the stack outputs, including the role ARNs.

   ```bash
   aws cloudformation describe-stacks --stack-name {{stack-name}} --query 'Stacks[0].Outputs' --region {{us-west-2}}
   ```

1. Note the value of `ManagementAccountCrossAccountRoleArn`. When you configure auto deployment, use this value for the management account role ARN.

------

To create the roles manually instead, follow the steps in [IAM roles for auto deployment](#securityhub-v2-extended-plan-deployment-prereqs-roles).

## IAM roles for auto deployment
<a name="securityhub-v2-extended-plan-deployment-prereqs-roles"></a>

Create the following IAM roles before you configure auto deployment. Create the deployment invoker role first, because the management account role trusts it. For each role, the trust policy and the permissions policy follow. The policies already contain the provider ID, provider account ID, and product ID of Native Cloud Security Architecture Platform. For these values, see [Provider values](#securityhub-v2-extended-plan-deployment-prereqs-providers). In each policy, replace the following values:
+ Replace {{delegated-admin-account-id}} with the ID of your Security Hub delegated administrator account.
+ Replace {{management-account-id}} with the ID of your organization's management account.
+ Replace {{invoker-role-name}} with the name of the deployment invoker role.
+ Replace {{region}} with the deployment Region (for example, `us-west-2`).

### Deployment invoker role
<a name="securityhub-v2-extended-plan-deployment-prereqs-invoker-role"></a>

Create this role in your delegated administrator account. You can give the role any name. Security Hub assumes this role to run the deployment. Because Native Cloud Security Architecture Platform deploys from the management account, the permissions policy lets the role assume the management account role. The IAM principal that configures auto deployment needs `iam:PassRole` permission on this role.

**Trust policy:**

```json
{
  "Version":"2012-10-17", 		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "deployment.securityhub.amazonaws.com"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "{{delegated-admin-account-id}}"
        },
        "ArnLike": {
          "aws:SourceArn": "arn:aws:securityhub:*:{{delegated-admin-account-id}}:provider-deployment/*"
        },
        "Null": {
          "aws:SourceArn": "false"
        }
      }
    }
  ]
}
```

**Permissions policy:**

```json
{
  "Version":"2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "AssumeManagementAccountRole",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::{{management-account-id}}:role/SecurityHub-Deployment-native-security-MA"
    }
  ]
}
```

### Tenant access role
<a name="securityhub-v2-extended-plan-deployment-prereqs-tenant-role"></a>

Create this role in your delegated administrator account with the name `AWSSecurityHubProviderTenantAccess-native-security`. Avoid changing this name. The provider assumes the role by this name, and tenant provisioning fails if the role has a different name. The provider uses this role to read your tenant data with the `GetProviderTenant` API operation. The `kms:Decrypt` statement lets the provider read the tenant data if you encrypt it with a customer managed key. The conditions limit the statement to Security Hub requests for this provider and your account.

**Trust policy:**

```json
{
  "Version":"2012-10-17", 		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::211125580930:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Permissions policy:**

```json
{
  "Version":"2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "ReadProviderTenant",
      "Effect": "Allow",
      "Action": "securityhub:GetProviderTenant",
      "Resource": "*"
    },
    {
      "Sid": "DecryptProviderTenantData",
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "securityhub.{{region}}.amazonaws.com",
          "kms:EncryptionContext:aws:securityhub:providerId": "native-security",
          "kms:EncryptionContext:aws:securityhub:customerAccountId": "{{delegated-admin-account-id}}"
        }
      }
    }
  ]
}
```

### Management account role
<a name="securityhub-v2-extended-plan-deployment-prereqs-ma-role"></a>

You need this role because Native Cloud Security Architecture Platform deploys from the management account. Create this role in your organization's management account with the name `SecurityHub-Deployment-native-security-MA`, which the deployment invoker role specifies in its permissions policy. Security Hub uses this role, through the deployment invoker role, to create the CloudFormation stack and the stack set in the management account. Through CloudFormation, the role can also create the roles that a deployment creates in the management account. The `cloudformation:TemplateUrl` conditions allow only the templates for product ID `prod-pj3ysefknw5ro`. The `DenyEscalationPrimitives` statement prevents the role from creating users or access keys, and from changing trust policies and permissions boundaries.

**Trust policy:**

```json
{
  "Version":"2012-10-17", 		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::{{delegated-admin-account-id}}:role/{{invoker-role-name}}"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Permissions policy:**

```json
{
  "Version":"2012-10-17", 		 	 	 
  "Statement": [
    {
      "Sid": "CompositeStackWrite",
      "Effect": "Allow",
      "Action": [
        "cloudformation:CreateStack",
        "cloudformation:UpdateStack"
      ],
      "Resource": "arn:aws:cloudformation:*:{{management-account-id}}:stack/SecurityHub-Deployment-native-security-*",
      "Condition": {
        "StringLike": {
          "cloudformation:TemplateUrl": "https://shx-provider-template-artifacts-*.s3.*.amazonaws.com/prod-pj3ysefknw5ro/BASE_SOLUTION/1.0/*"
        }
      }
    },
    {
      "Sid": "CompositeStackReadDelete",
      "Effect": "Allow",
      "Action": [
        "cloudformation:DeleteStack",
        "cloudformation:DescribeStacks",
        "cloudformation:DescribeStackEvents"
      ],
      "Resource": "arn:aws:cloudformation:*:{{management-account-id}}:stack/SecurityHub-Deployment-native-security-*"
    },
    {
      "Sid": "CreateStackSet",
      "Effect": "Allow",
      "Action": "cloudformation:CreateStackSet",
      "Resource": "*",
      "Condition": {
        "StringLike": {
          "cloudformation:TemplateUrl": "https://shx-provider-template-artifacts-*.s3.*.amazonaws.com/prod-pj3ysefknw5ro/BASE_SOLUTION/1.0/*"
        }
      }
    },
    {
      "Sid": "UpdateStackSet",
      "Effect": "Allow",
      "Action": "cloudformation:UpdateStackSet",
      "Resource": [
        "arn:aws:cloudformation:*:{{management-account-id}}:stackset/SecurityHub-Deployment-native-security-*:*",
        "arn:aws:cloudformation:*:{{management-account-id}}:stackset-target/*",
        "arn:aws:cloudformation:*::type/resource/*"
      ],
      "Condition": {
        "StringLike": {
          "cloudformation:TemplateUrl": "https://shx-provider-template-artifacts-*.s3.*.amazonaws.com/prod-pj3ysefknw5ro/BASE_SOLUTION/1.0/*"
        }
      }
    },
    {
      "Sid": "StackInstancesWrite",
      "Effect": "Allow",
      "Action": [
        "cloudformation:CreateStackInstances",
        "cloudformation:UpdateStackInstances",
        "cloudformation:DeleteStackInstances"
      ],
      "Resource": [
        "arn:aws:cloudformation:*:{{management-account-id}}:stackset/SecurityHub-Deployment-native-security-*:*",
        "arn:aws:cloudformation:*:{{management-account-id}}:stackset-target/*",
        "arn:aws:cloudformation:*::type/resource/*"
      ]
    },
    {
      "Sid": "NestedStackSetTagging",
      "Effect": "Allow",
      "Action": [
        "cloudformation:TagResource",
        "cloudformation:UntagResource"
      ],
      "Resource": "arn:aws:cloudformation:*:{{management-account-id}}:stackset/SecurityHub-Deployment-native-security-*:*"
    },
    {
      "Sid": "NestedStackSetReadDelete",
      "Effect": "Allow",
      "Action": [
        "cloudformation:DeleteStackSet",
        "cloudformation:DescribeStackSet",
        "cloudformation:DescribeStackSetOperation",
        "cloudformation:ListStackInstances",
        "cloudformation:ListStackSetOperations",
        "cloudformation:ListStackSetOperationResults",
        "cloudformation:ListStackSetAutoDeploymentTargets",
        "cloudformation:DescribeStackInstance",
        "cloudformation:DetectStackSetDrift"
      ],
      "Resource": "arn:aws:cloudformation:*:{{management-account-id}}:stackset/SecurityHub-Deployment-native-security-*:*"
    },
    {
      "Sid": "CfnTemplateSummary",
      "Effect": "Allow",
      "Action": "cloudformation:GetTemplateSummary",
      "Resource": "*",
      "Condition": {
        "StringLike": {
          "cloudformation:TemplateUrl": "https://shx-provider-template-artifacts-*.s3.*.amazonaws.com/prod-pj3ysefknw5ro/BASE_SOLUTION/1.0/*"
        }
      }
    },
    {
      "Sid": "ReadDeploymentTemplate",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectVersion"
      ],
      "Resource": "arn:aws:s3:::shx-provider-template-artifacts-*/prod-pj3ysefknw5ro/BASE_SOLUTION/1.0/*"
    },
    {
      "Sid": "CreateManagedRootResources",
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:TagRole"
      ],
      "Resource": "arn:aws:iam::{{management-account-id}}:role/SHx-native-security-*",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/managedBy": "SecurityHub-native-security",
          "aws:CalledViaFirst": "cloudformation.amazonaws.com"
        }
      }
    },
    {
      "Sid": "GetManagedRootResources",
      "Effect": "Allow",
      "Action": [
        "iam:GetRole",
        "iam:GetRolePolicy"
      ],
      "Resource": "arn:aws:iam::{{management-account-id}}:role/SHx-native-security-*"
    },
    {
      "Sid": "ManageAndDeleteManagedRootResources",
      "Effect": "Allow",
      "Action": [
        "iam:DeleteRole",
        "iam:PutRolePolicy",
        "iam:DeleteRolePolicy",
        "iam:AttachRolePolicy",
        "iam:DetachRolePolicy"
      ],
      "Resource": "arn:aws:iam::{{management-account-id}}:role/SHx-native-security-*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/managedBy": "SecurityHub-native-security",
          "aws:CalledViaFirst": "cloudformation.amazonaws.com"
        }
      }
    },
    {
      "Sid": "DenyEscalationPrimitives",
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser",
        "iam:CreateAccessKey",
        "iam:CreateLoginProfile",
        "iam:UpdateAssumeRolePolicy",
        "iam:PutRolePermissionsBoundary",
        "iam:DeleteRolePermissionsBoundary"
      ],
      "Resource": "*"
    },
    {
      "Sid": "StackSetPrerequisiteValidation",
      "Effect": "Allow",
      "Action": [
        "organizations:ListAWSServiceAccessForOrganization",
        "organizations:ListDelegatedAdministrators"
      ],
      "Resource": "*"
    }
  ]
}
```

The policy allows only the roles with names that start with `SHx-native-security-`, which a deployment creates.

## Provider values
<a name="securityhub-v2-extended-plan-deployment-prereqs-providers"></a>

The IAM roles on this page and the onboarding templates use the following values. Use the same values in the key policy and your organization controls.


| Product | Product ID | Provider ID | Provider account ID | 
| --- | --- | --- | --- | 
| Native | prod-pj3ysefknw5ro | native-security | 211125580930 | 