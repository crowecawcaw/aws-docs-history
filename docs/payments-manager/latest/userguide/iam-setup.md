

# Setting up IAM for AWS Payments Manager

To set up IAM for AWS Payments Manager, first make sure that your IAM identity has permissions to configure the integration. Then decide how to provide the service role that AWS Payments Manager assumes to read your payment data. The AWS console can create the role for you when you create the integration, or you can create it yourself.

In the JSON policies, replace `{{123456789012}}` with your AWS account ID. The policy and role names are samples, and you can change them.

For instructions on creating policies and roles in IAM, see [Create IAM policies (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html), [Create a role using custom trust policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-custom.html), and [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) in the *IAM User Guide*.

## Admin setup policy
<a name="admin-setup-policy"></a>

With this policy, you can manage the integration and its authorized users, tag the integration, and view your payment preferences. You can also list and choose the service role, and pass that role to AWS Payments Manager. Your IAM user or role needs these permissions to set up the integration with AWS Payments Manager.

Whether you need this policy depends on your permissions:
+ If you're an administrator (the AWS account root user, or an identity with the `AdministratorAccess` policy), you don't need this policy. Skip to [Service role](#service-role).
+ If you're missing the setup permissions, create this policy and attach it to your IAM user or role. You can also add the same permissions as an inline policy. For instructions on creating and attaching a policy, see [Create IAM policies (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html) and [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html). For instructions on inline policies, see [Add an inline IAM policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_inline-using.html). All are in the *IAM User Guide*.

The policy refers to the service role that you choose in the [service role setup](#service-role):
+ The `CreatePaymentsManagerServiceRole` and `AttachPaymentsManagerManagedPolicy` statements let the console create the role for you ([Option 1](#service-role-option-auto-create)). The console creates the role under the path `/service-role/` and can attach only the AWS managed policy `AWSPaymentsManagerServiceRolePolicy`. If you create the role yourself, you can remove these two statements.
+ In `PassServiceRoleToPaymentsManager`, the `service-role/*` resource covers a role that the console creates. If you use an existing role ([Option 2](#service-role-option-existing)), replace `{{role-name}}` with that role's name. Remove the resource that you don't use.

The following JSON policy shows the admin setup policy. This guide uses `PaymentsManagerSetupPolicy` as the sample policy name, but you can choose a different name.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PaymentsManagerAdminSetup",
            "Effect": "Allow",
            "Action": [
                "payments:ListPaymentsManagerIntegrations",
                "payments:GetPaymentsManagerIntegration",
                "payments:CreatePaymentsManagerIntegration",
                "payments:UpdatePaymentsManagerIntegration",
                "payments:DeletePaymentsManagerIntegration",
                "payments:ListPaymentsManagerIntegrationUsers",
                "payments:CreatePaymentsManagerIntegrationUser",
                "payments:DeletePaymentsManagerIntegrationUser",
                "payments:TagResource",
                "payments:UntagResource",
                "payments:ListTagsForResource"
            ],
            "Resource": "*"
        },
        {
            "Sid": "ViewPaymentPreference",
            "Effect": "Allow",
            "Action": [
                "payments:ListPaymentPreferences",
                "payments:GetPaymentStatus"
            ],
            "Resource": "*"
        },
        {
            "Sid": "IamReadForRolePicker",
            "Effect": "Allow",
            "Action": [
                "iam:GetRole",
                "iam:ListRoles"
            ],
            "Resource": "*"
        },
        {
            "Sid": "CreatePaymentsManagerServiceRole",
            "Effect": "Allow",
            "Action": "iam:CreateRole",
            "Resource": "arn:aws:iam::{{123456789012}}:role/service-role/*"
        },
        {
            "Sid": "AttachPaymentsManagerManagedPolicy",
            "Effect": "Allow",
            "Action": "iam:AttachRolePolicy",
            "Resource": "arn:aws:iam::{{123456789012}}:role/service-role/*",
            "Condition": {
                "ArnEquals": {
                    "iam:PolicyARN": "arn:aws:iam::aws:policy/service-role/AWSPaymentsManagerServiceRolePolicy"
                }
            }
        },
        {
            "Sid": "PassServiceRoleToPaymentsManager",
            "Effect": "Allow",
            "Action": "iam:PassRole",
            "Resource": [
                "arn:aws:iam::{{123456789012}}:role/service-role/*",
                "arn:aws:iam::{{123456789012}}:role/{{role-name}}"
            ],
            "Condition": {
                "StringEquals": {
                    "iam:PassedToService": "manager.payments.amazonaws.com"
                }
            }
        }
    ]
}
```

## Service role
<a name="service-role"></a>

AWS Payments Manager uses one service role (the IAM role that AWS Payments Manager assumes to read your payment data) in each AWS account that you use with it. You choose the service role when you [create the integration](enable-account.md).

The service role has the AWS managed policy `AWSPaymentsManagerServiceRolePolicy` and trusts only AWS Payments Manager for integrations in your account. You have two options for providing it.

### Option 1: Auto-create a new role (recommended)
<a name="service-role-option-auto-create"></a>

When you [create the integration](enable-account.md), choose **Auto-create a new role**. The console creates the role with the [Trust policy](#trust-policy) and attaches [AWS managed policy: AWSPaymentsManagerServiceRolePolicy](#managed-policy). No manual IAM configuration is required.

The console suggests a unique role name, such as `AWSPaymentsManagerRole-{{a1b2c3d4}}`. You can edit the name, or choose **Generate** for a different suggestion. The console creates the role under the path `/service-role/` when you choose **Next**.

**Note**  
**Prerequisites**: Your IAM identity needs the `iam:CreateRole`, `iam:AttachRolePolicy`, and `iam:PassRole` permissions for the role. The [Admin setup policy](#admin-setup-policy) includes them.

### Option 2: Use an existing role
<a name="service-role-option-existing"></a>

Create the role yourself, then choose **Use an existing role** when you create the integration. Use this option if your IAM administrator manages roles centrally.

**Note**  
**Prerequisites**: To create the service role, use an IAM identity that has the `iam:CreateRole` and `iam:AttachRolePolicy` permissions.

1. <a name="service-role-step-create-role"></a>Create an IAM role with a custom trust policy, using the JSON in [Trust policy](#trust-policy). This guide uses `AWSPaymentsManagerRole-Teams` as the sample name, but you can choose another name.

1. <a name="service-role-step-attach-policy"></a>Attach the AWS managed policy `AWSPaymentsManagerServiceRolePolicy` to the role. For what it allows, see [AWS managed policy: AWSPaymentsManagerServiceRolePolicy](#managed-policy).

### AWS managed policy: AWSPaymentsManagerServiceRolePolicy
<a name="managed-policy"></a>

With this policy, AWS Payments Manager can read your billing and payment information, and create and manage AWS Support cases when someone sends a request to AWS from the app. AWS maintains the policy and updates it when AWS Payments Manager needs new permissions.

To review the current permissions, see [AWSPaymentsManagerServiceRolePolicy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSPaymentsManagerServiceRolePolicy.html) in the *AWS Managed Policy Reference Guide*.

### Trust policy
<a name="trust-policy"></a>

With the trust policy, AWS Payments Manager can assume the service role (`sts:AssumeRole`) and record on the session who is using the app (`sts:SetSourceIdentity`).

The following JSON policy shows the trust policy.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "manager.payments.amazonaws.com"
            },
            "Action": [
                "sts:AssumeRole",
                "sts:SetSourceIdentity"
            ],
            "Condition": {
                "StringEquals": {
                    "aws:SourceAccount": "{{123456789012}}"
                },
                "ArnLike": {
                    "aws:SourceArn": "arn:aws:payments::{{123456789012}}:payments-manager-integration/*"
                }
            }
        }
    ]
}
```

Replace `{{123456789012}}` with your AWS account ID in both places.

**Why `sts:SetSourceIdentity`?** Because the trust policy allows `sts:SetSourceIdentity`, you can attribute activity to the individual user. When AWS Payments Manager assumes the service role on behalf of a person using the app, it sets that person's identity as the session's source identity. Every AWS CloudTrail event that AWS Payments Manager generates with these credentials then carries the `sourceIdentity` field. For details, see [Monitor and control actions taken with assumed roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_monitor.html) in the *IAM User Guide*.

## Troubleshooting IAM setup
<a name="setting-up-troubleshooting"></a>

The following table lists common issues and how to fix them.


| Symptom | Cause | Fix | 
| --- | --- | --- | 
| You can't create or manage the integration. | The IAM user or role that you use for setup lacks the admin setup policy actions or equivalent inline permissions. An AWS Organizations service control policy (SCP) might also deny them. | Attach the admin setup policy to the IAM user or role, or add equivalent inline permissions. For the policy, see [Admin setup policy](#admin-setup-policy). If access is still denied, ask your organization administrator to check whether an SCP denies the operation. | 
| The console can't create the role. | The setup IAM identity lacks iam:CreateRole or iam:AttachRolePolicy, a role with the same name already exists, or the account has reached its IAM role quota. | Do the following:<br />1. Grant the permissions through the admin setup policy. For the policy, see [Admin setup policy](#admin-setup-policy).<br />2. If the name is taken, choose **Generate** for a new name.<br />3. If you still can't create the role, use [Option 2](#service-role-option-existing). | 
| The service role doesn't appear in the AWS console. | The setup IAM identity lacks iam:GetRole or iam:ListRoles. | Grant those permissions through the admin setup policy or equivalent permissions. For the policy, see [Admin setup policy](#admin-setup-policy). | 
| You can't pass the role to AWS Payments Manager. | The setup IAM identity lacks iam:PassRole, the policy resource doesn't match the service role ARN, or the iam:PassedToService condition doesn't name manager.payments.amazonaws.com. | In the statement that grants iam:PassRole, confirm that the resource matches the exact service role ARN and that iam:PassedToService is manager.payments.amazonaws.com. Make sure the setup identity has this statement through the admin setup policy or equivalent permissions. For the policy, see [Admin setup policy](#admin-setup-policy). | 
| AWS Payments Manager can't assume the role. | The trust relationship doesn't match the documented service principal, actions, or conditions. | Compare the role's trust relationship with [Trust policy](#trust-policy). Verify the principal manager.payments.amazonaws.com, the actions sts:AssumeRole and sts:SetSourceIdentity, the correct aws:SourceAccount, and an aws:SourceArn that matches the AWS Payments Manager integration ARN pattern. | 