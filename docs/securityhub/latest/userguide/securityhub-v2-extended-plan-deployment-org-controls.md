

# Organization controls that block auto deployment

If the provider reports that the setup failed, a role can't be assumed, or stack instances fail in some accounts, a service control policy (SCP), a resource control policy (RCP), or a CloudFormation hook might block auto deployment. This topic shows the controls that can block auto deployment and how to change them. We recommend that you review these controls before you configure auto deployment, and again each time that you add or change an SCP, an RCP, or a hook. Unless a section tells you differently, an administrator of your organization makes the change in the management account.

Each section shows how to identify the control. It then shows an example of the control, the change, and the policy after the change. Change only the part that the section shows, and keep your other actions and conditions.

In the examples, replace each {{replaceable}} value with your own value. For {{provider-id}} and {{provider-account-id}}, use the values on the product's prerequisites page in [Product-specific prerequisites](securityhub-v2-extended-plan-deployment-prereqs.md#securityhub-v2-extended-plan-deployment-prereqs-products).

Identity-perimeter RCPs and network-perimeter SCPs are data perimeter controls. An identity perimeter lets only trusted identities access your resources. A network perimeter lets your identities access resources only from expected networks. For more information, see [Establish permissions guardrails using data perimeters](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html) in the *IAM User Guide*.

The following table summarizes the controls in this topic.


| Control | Account | Symptom | Who can change it | Section | 
| --- | --- | --- | --- | --- | 
| Identity-perimeter RCP | Delegated administrator account | The provider reported that the setup failed | An administrator of your organization, in the management account | [Identity-perimeter RCP in the delegated administrator account](#securityhub-v2-extended-plan-deployment-org-controls-da-identity-perimeter) | 
| Network-perimeter SCP | Delegated administrator account | The provider reported that the setup failed, or Unable to assume role | An administrator of your organization, in the management account | [Network-perimeter SCP in the delegated administrator account](#securityhub-v2-extended-plan-deployment-org-controls-da-network-perimeter) | 
| Security Hub deny SCP | Delegated administrator account | Access denied when you configure, update, or delete auto deployment | An administrator of your organization, in the management account | [Security Hub deny SCP in the delegated administrator account](#securityhub-v2-extended-plan-deployment-org-controls-da-securityhub-deny) | 
| iam:PassRole SCP | Delegated administrator account | Security Hub created the tenant, but the deployment didn't start | An administrator of your organization, in the management account | [`iam:PassRole` SCP in the delegated administrator account](#securityhub-v2-extended-plan-deployment-org-controls-da-passrole) | 
| Region SCP | Delegated administrator account | Access denied when you configure auto deployment | An administrator of your organization, in the management account | [Region SCP in the delegated administrator account](#securityhub-v2-extended-plan-deployment-org-controls-da-region) | 
| CloudFormation hook | Management account | The stack is in status ROLLBACK\_COMPLETE | The owner of the hook in the management account | [CloudFormation hook in the management account](#securityhub-v2-extended-plan-deployment-org-controls-management-hook) | 
| Identity-perimeter RCP | Member accounts | Stack instances failed or were cancelled | An administrator of your organization, in the management account | [Identity-perimeter RCP in member accounts](#securityhub-v2-extended-plan-deployment-org-controls-member-identity-perimeter) | 
| Security Hub deny SCP | Member accounts | Stack instances failed or were cancelled | An administrator of your organization, in the management account | [Security Hub deny SCP in member accounts](#securityhub-v2-extended-plan-deployment-org-controls-member-securityhub-deny) | 
| Role-creation SCP | Member accounts | Stack instances failed or were cancelled | An administrator of your organization, in the management account | [Role-creation SCP in member accounts](#securityhub-v2-extended-plan-deployment-org-controls-member-role-creation) | 
| Managed-policy SCP | Member accounts | Stack instances failed or were cancelled | An administrator of your organization, in the management account | [Managed-policy SCP in member accounts](#securityhub-v2-extended-plan-deployment-org-controls-member-managed-policy) | 
| Region SCP | Member accounts | Stack instances failed or were cancelled | An administrator of your organization, in the management account | [Region SCP in member accounts](#securityhub-v2-extended-plan-deployment-org-controls-member-region) | 
| CloudFormation hook | Member accounts | Stack instances failed or were cancelled | The owner of the hook in the member account, or the administrator who deploys the hook to the organization | [CloudFormation hook in member accounts](#securityhub-v2-extended-plan-deployment-org-controls-member-hook) | 

## Controls in the delegated administrator account
<a name="securityhub-v2-extended-plan-deployment-org-controls-da"></a>

Review the following controls in the delegated administrator account.

### Identity-perimeter RCP in the delegated administrator account
<a name="securityhub-v2-extended-plan-deployment-org-controls-da-identity-perimeter"></a>

Make sure that the identity-perimeter RCP lists the provider account ID.

**You have this control if**  
An RCP has a `Deny` statement with `"Principal": "*"` and a condition on `aws:PrincipalOrgID` and `aws:PrincipalAccount`. For example:

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "Principal": "*",
  "Action": ["s3:*", "sts:AssumeRole", ..., "kms:*", ...],
  "Resource": "*",
  "Condition": {
    "StringNotEqualsIfExists": {
      "aws:PrincipalAccount": ["{{existing-account-ids}}"],
      "aws:PrincipalOrgID": "{{your-org-id}}"
    },
    "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
  }
}
```

Add the provider account ID to the `aws:PrincipalAccount` list in the identity-perimeter statement:

```json
"StringNotEqualsIfExists": {
  "aws:PrincipalOrgID": "{{your-org-id}}",
  "aws:PrincipalAccount": ["{{existing-account-ids}}", "{{provider-account-id}}"]
}
```

After the change, the statement is similar to the following excerpt:

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "Principal": "*",
  "Action": ["s3:*", "sts:AssumeRole", ..., "kms:*", ...],
  "Resource": "*",
  "Condition": {
    "StringNotEqualsIfExists": {
      "aws:PrincipalAccount": ["{{existing-account-ids}}", "{{provider-account-id}}"],
      "aws:PrincipalOrgID": "{{your-org-id}}"
    },
    "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
  }
}
```

**Security considerations**  
Principals in the provider account pass the identity perimeter for the actions in the statement, on resources in the delegated administrator account. These principals can assume only roles with a trust policy that trusts the provider account, such as `AWSSecurityHubProviderTenantAccess-{{provider-id}}`.

### Network-perimeter SCP in the delegated administrator account
<a name="securityhub-v2-extended-plan-deployment-org-controls-da-network-perimeter"></a>

In the network-perimeter SCP, exempt the deployment invoker role and `AWSSecurityHubProviderTenantAccess-{{provider-id}}`.

**You have this control if**  
An SCP denies calls from outside your approved IP ranges and VPCs. The SCP has a `Deny` statement with a condition on `aws:SourceIp`, `aws:SourceVpc`, or `aws:SourceVpce`. For example:

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "NotAction": [ ... ],
  "Resource": "*",
  "Condition": {
    "BoolIfExists": {"aws:ViaAWSService": "false"},
    "NotIpAddressIfExists": {"aws:SourceIp": ["{{your-ip-ranges}}"]},
    "StringNotEquals": {"aws:SourceVpc": "{{your-central-vpc-ids}}"},
    "StringNotEqualsIfExists": {
      "aws:PrincipalTag/{{exception-tag-key}}": "{{exception-tag-value}}",
      ...,
      "aws:SourceVpc": ["{{your-account-vpc-ids}}"]
    },
    "ArnNotLikeIfExists": {"aws:PrincipalArn": ["{{existing-exempt-role-arns}}"]}
  }
}
```

If the statement has no `aws:PrincipalArn` condition, add the condition. Then add the ARNs of these two roles in your delegated administrator account to the `aws:PrincipalArn` exemption of the statement:
+ The deployment invoker role.
+ `AWSSecurityHubProviderTenantAccess-{{provider-id}}`.

```json
"ArnNotLikeIfExists": {"aws:PrincipalArn": ["{{existing-exempt-role-arns}}", "arn:aws:iam::{{delegated-admin-account-id}}:role/{{invoker-role-name}}", "arn:aws:iam::{{delegated-admin-account-id}}:role/AWSSecurityHubProviderTenantAccess-{{provider-id}}"]}
```

**Security considerations**  
Sessions of the deployment invoker role and of `AWSSecurityHubProviderTenantAccess-{{provider-id}}` can make calls from outside your approved IP ranges and VPCs.

### Security Hub deny SCP in the delegated administrator account
<a name="securityhub-v2-extended-plan-deployment-org-controls-da-securityhub-deny"></a>

In an SCP that denies Security Hub actions, exempt the IAM principal that configures auto deployment.

**You have this control if**  
An SCP has a `Deny` statement with a list of Security Hub actions, for example `securityhub:C*`, and no `aws:SourceIp`, `aws:SourceVpc`, or `aws:RequestedRegion` condition. For example:

```json
{"Sid": "{{your-statement-id}}", "Effect": "Deny",
 "Action": ["guardduty:C*", "guardduty:Del*", ...,
            "securityhub:A*", "securityhub:B*", "securityhub:C*", ..., "securityhub:Del*", ...,
            "securityhub:GetEnabledStandards", ..., "securityhub:U*"],
 "Resource": "*",
 "Condition": {
   "ArnNotLikeIfExists": {"aws:PrincipalArn": ["arn:aws:iam::*:role/AWSControlTowerExecution",
                                               "arn:aws:iam::*:role/{{your-admin-role}}"]},
   "StringNotEqualsIfExists": {"aws:PrincipalTag/Team": "{{your-team}}"}}}
```

Wildcards in the statement match the deployment actions. For example, `securityhub:C*`, `securityhub:U*`, and `securityhub:Del*` match `CreateProviderDeployment`, `UpdateProviderDeployment`, and `DeleteProviderDeployment`. Add the role of the IAM principal that configures auto deployment to the `aws:PrincipalArn` exemption of the statement:

```json
"ArnNotLikeIfExists": {"aws:PrincipalArn": ["{{existing-exempt-role-arns}}", "arn:aws:iam::{{delegated-admin-account-id}}:role/{{admin-role-name}}"]}
```

If the statement matches `securityhub:GetProviderTenant`, for example with `securityhub:Get*`, also add the tenant access role `arn:aws:iam::{{delegated-admin-account-id}}:role/AWSSecurityHubProviderTenantAccess-{{provider-id}}` to the exemption.

After the change, the statement is similar to the following excerpt:

```json
"ArnNotLikeIfExists": {"aws:PrincipalArn": ["arn:aws:iam::*:role/AWSControlTowerExecution",
                                            "arn:aws:iam::*:role/{{your-admin-role}}",
                                            "arn:aws:iam::{{delegated-admin-account-id}}:role/{{admin-role-name}}"]}
```

**Security considerations**  
The exempt role can do all the Security Hub and Amazon GuardDuty actions in the statement, not only the deployment actions.

### `iam:PassRole` SCP in the delegated administrator account
<a name="securityhub-v2-extended-plan-deployment-org-controls-da-passrole"></a>

In an SCP that allows `iam:PassRole` only to approved services, allow `securityhub.amazonaws.com`.

**You have this control if**  
An SCP has a `Deny` statement on `iam:PassRole` with a condition on `iam:PassedToService`. For example:

```json
{
  "Sid": "PassRoleToApprovedServices",
  "Effect": "Deny",
  "Action": "iam:PassRole",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {"iam:PassedToService": ["ec2.amazonaws.com", "lambda.amazonaws.com"]}
  }
}
```

Add `securityhub.amazonaws.com` to the `iam:PassedToService` list of the statement:

```json
"StringNotEquals": {"iam:PassedToService": ["{{existing-services}}", "securityhub.amazonaws.com"]}
```

After the change, the statement is similar to the following excerpt:

```json
"StringNotEquals": {"iam:PassedToService": ["ec2.amazonaws.com", "lambda.amazonaws.com", "securityhub.amazonaws.com"]}
```

**Security considerations**  
Principals that have `iam:PassRole` permission can pass roles to Security Hub. The trust policy of each role continues to limit which roles Security Hub can use.

### Region SCP in the delegated administrator account
<a name="securityhub-v2-extended-plan-deployment-org-controls-da-region"></a>

In a Region SCP, allow the deployment Region.

**You have this control if**  
An SCP has a `Deny` statement with a condition on `aws:RequestedRegion`. For example:

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "NotAction": [ ... ],
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {"aws:RequestedRegion": ["us-east-1"]},
    "ArnNotLike": {"aws:PrincipalARN": ["arn:aws:iam::*:role/AWSControlTowerExecution"]}
  }
}
```

Add the deployment Region to the `aws:RequestedRegion` list of the statement:

```json
"StringNotEquals": {"aws:RequestedRegion": ["{{existing-regions}}", "{{deployment-region}}"]}
```

This example adds `us-west-2`. After the change, the statement is similar to the following excerpt:

```json
"StringNotEquals": {"aws:RequestedRegion": ["us-east-1", "us-west-2"]}
```

**Security considerations**  
All principals in the account can use Regional services in the added Regions.

## Controls in the management account
<a name="securityhub-v2-extended-plan-deployment-org-controls-management"></a>

Review the following controls in the management account.

### CloudFormation hook in the management account
<a name="securityhub-v2-extended-plan-deployment-org-controls-management-hook"></a>

Update each hook in the management account to exclude `SecurityHub-Deployment-*`, or ask the owner of the hook to make this change.

**You have this control if**  
A CloudFormation hook in the management account evaluates `AWS::IAM::Role` resources, and its `StackFilters.StackNames.Exclude` list doesn't include `SecurityHub-Deployment-*`. For example, this hook configuration and this Guard rule:

```yaml
StackFilters:
  FilteringCriteria: ALL
  StackNames:
    Exclude:
      - "{{existing-excludes}}"
```

```
let iam_roles = Resources.*[ Type == 'AWS::IAM::Role' ]
rule require_role_boundary when %iam_roles !empty {
    %iam_roles.Properties.PermissionsBoundary exists
}
```

You can't add a permissions boundary to the provider roles, because the provider template sets the roles. Exclude the deployment stacks from the hook instead. In the hook configuration, add `SecurityHub-Deployment-*` to `StackFilters.StackNames.Exclude`. Keep your other settings.

```yaml
StackFilters:
  FilteringCriteria: ALL
  StackNames:
    Exclude:
      - "{{existing-excludes}}"
      - "SecurityHub-Deployment-*"
```

**Security considerations**  
The hook doesn't evaluate the deployment stacks in the management account. The exclusion uses the stack name, so each stack with a name that matches `SecurityHub-Deployment-*` skips the hook.

## Controls in member accounts
<a name="securityhub-v2-extended-plan-deployment-org-controls-member"></a>

Review the following controls in your member accounts.

### Identity-perimeter RCP in member accounts
<a name="securityhub-v2-extended-plan-deployment-org-controls-member-identity-perimeter"></a>

Make sure that the identity-perimeter RCP lists the provider account ID.

**You have this control if**  
An RCP has a `Deny` statement with `"Principal": "*"` and a condition on `aws:PrincipalOrgID` and `aws:PrincipalAccount`. For example:

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "Principal": "*",
  "Action": ["s3:*", "sts:AssumeRole", ..., "kms:*", ...],
  "Resource": "*",
  "Condition": {
    "StringNotEqualsIfExists": {
      "aws:PrincipalAccount": ["{{existing-account-ids}}"],
      "aws:PrincipalOrgID": "{{your-org-id}}"
    },
    "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
  }
}
```

Add the provider account ID to the `aws:PrincipalAccount` list in the identity-perimeter statement:

```json
"StringNotEqualsIfExists": {
  "aws:PrincipalOrgID": "{{your-org-id}}",
  "aws:PrincipalAccount": ["{{existing-account-ids}}", "{{provider-account-id}}"]
}
```

After the change, the statement is similar to the following excerpt:

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "Principal": "*",
  "Action": ["s3:*", "sts:AssumeRole", ..., "kms:*", ...],
  "Resource": "*",
  "Condition": {
    "StringNotEqualsIfExists": {
      "aws:PrincipalAccount": ["{{existing-account-ids}}", "{{provider-account-id}}"],
      "aws:PrincipalOrgID": "{{your-org-id}}"
    },
    "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
  }
}
```

**Security considerations**  
Principals in the provider account pass the identity perimeter for the actions in the statement, on resources in the member account. The provider can assume only roles with a trust policy that trusts the provider account, such as the `SHx-{{provider-id}}-*` read-only role that the provider template creates. This role also requires the external ID that the provider sets.

### Security Hub deny SCP in member accounts
<a name="securityhub-v2-extended-plan-deployment-org-controls-member-securityhub-deny"></a>

In an SCP that denies Security Hub actions, exempt the provider roles and add the `DeploymentRolesOnlyByStackSets` statement.

**You have this control if**  
An SCP has a `Deny` statement with a list of Security Hub actions, for example `securityhub:B*`, and no `aws:SourceIp`, `aws:SourceVpc`, or `aws:RequestedRegion` condition. For example:

```json
{"Sid": "{{your-statement-id}}", "Effect": "Deny",
 "Action": ["guardduty:C*", "guardduty:Del*", ...,
            "securityhub:A*", "securityhub:B*", "securityhub:C*", ..., "securityhub:Del*", ...,
            "securityhub:GetEnabledStandards", ..., "securityhub:U*"],
 "Resource": "*",
 "Condition": {
   "ArnNotLikeIfExists": {"aws:PrincipalArn": ["arn:aws:iam::*:role/AWSControlTowerExecution",
                                               "arn:aws:iam::*:role/{{your-admin-role}}"]},
   "StringNotEqualsIfExists": {"aws:PrincipalTag/Team": "{{your-team}}"}}}
```

Wildcards in the statement match the actions that the provider roles call. For example, `securityhub:B*` matches `BatchGetSecurityControls`. To change the SCP, complete the following steps.

1. If the statement has no `aws:PrincipalArn` condition, add the condition.

1. Add the provider roles to the `aws:PrincipalArn` exemption of the statement:

   ```json
   "ArnNotLikeIfExists": {"aws:PrincipalArn": ["{{existing-exempt-role-arns}}", "arn:aws:iam::*:role/SHx-{{provider-id}}-*"]}
   ```

   After the change, the statement is similar to the following excerpt:

   ```json
   "ArnNotLikeIfExists": {"aws:PrincipalArn": ["arn:aws:iam::*:role/AWSControlTowerExecution",
                                               "arn:aws:iam::*:role/{{your-admin-role}}",
                                               "arn:aws:iam::*:role/SHx-{{provider-id}}-*"]}
   ```

1. Add the following statement to the same policy. Add it one time to each policy. Make sure that each `Sid` in a policy is unique. For more information, see [IAM JSON policy elements: Sid](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_sid.html) in the *IAM User Guide*.

   ```json
   {"Sid":"DeploymentRolesOnlyByStackSets","Effect":"Deny","Action":["iam:CreateRole","iam:UpdateAssumeRolePolicy","iam:PutRolePolicy","iam:AttachRolePolicy"],"Resource":"arn:aws:iam::*:role/SHx-{{provider-id}}-*","Condition":{"ArnNotLike":{"aws:PrincipalArn":"arn:aws:iam::*:role/stacksets-exec-*"}}}
   ```

   This statement lets only `stacksets-exec-*` create or change the provider roles. `stacksets-exec-*` is the CloudFormation StackSets execution role in each member account. Without this statement, other principals can create a role with a matching name to get the same exemption.

**Security considerations**  
Each role with a name that matches `SHx-{{provider-id}}-*` can do the actions in the statement. The added statement blocks only role creation, trust policy changes, inline policies, and policy attachment. It identifies the StackSets execution role by its name. A principal that can create a role named `stacksets-exec-{{name}}` can still create or change the provider roles.

### Role-creation SCP in member accounts
<a name="securityhub-v2-extended-plan-deployment-org-controls-member-role-creation"></a>

In an SCP that limits role creation or IAM write actions, use `NotResource` for the provider roles and add the `DeploymentRolesOnlyByStackSets` statement. If only an administrator role can change IAM under the SCP, also exempt each provider role that creates IAM policies.

**You have this control if**  
An SCP has a `Deny` statement on `iam:CreateRole` or on other IAM write actions. Find the type of your statement in the following sections, and change the statement as the section shows. Then add the `DeploymentRolesOnlyByStackSets` statement.

**Permissions boundary required on new roles**

You have this type if a `Deny` statement on `iam:CreateRole` has a condition on `iam:PermissionsBoundary`. For example:

```json
{
  "Sid": "RequireRoleBoundary",
  "Effect": "Deny",
  "Action": "iam:CreateRole",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {"iam:PermissionsBoundary": "arn:aws:iam::{{account-id}}:policy/{{boundary-policy}}"},
    "ArnNotLike": {"aws:PrincipalArn": ["arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]}
  }
}
```

If the statement has `"Resource": "*"`, replace it with this `NotResource` element:

```json
"NotResource": ["arn:aws:iam::*:role/SHx-{{provider-id}}-*"]
```

After the change, the statement is similar to the following:

```json
{
  "Sid": "RequireRoleBoundary",
  "Effect": "Deny",
  "Action": "iam:CreateRole",
  "NotResource": ["arn:aws:iam::*:role/SHx-{{provider-id}}-*"],
  "Condition": {
    "StringNotEquals": {"iam:PermissionsBoundary": "arn:aws:iam::{{account-id}}:policy/{{boundary-policy}}"},
    "ArnNotLike": {"aws:PrincipalArn": ["arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]}
  }
}
```

**Approved prefix required on role names**

You have this type if a `Deny` statement on `iam:CreateRole` has a `NotResource` element with your approved role names. For example:

```json
{
  "Sid": "RoleNamePrefix",
  "Effect": "Deny",
  "Action": "iam:CreateRole",
  "NotResource": "arn:aws:iam::*:role/app-*",
  "Condition": {
    "ArnNotLike": {"aws:PrincipalArn": ["arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]}
  }
}
```

Add the provider role names to the `NotResource` list of the statement. If `NotResource` is one string, change it to a list first:

```json
"NotResource": ["{{existing-approved-prefixes}}", "arn:aws:iam::*:role/SHx-{{provider-id}}-*"]
```

You can't change the role names to match your prefix, because the provider template sets the names. After the change, the statement is similar to the following:

```json
{
  "Sid": "RoleNamePrefix",
  "Effect": "Deny",
  "Action": "iam:CreateRole",
  "NotResource": ["arn:aws:iam::*:role/app-*", "arn:aws:iam::*:role/SHx-{{provider-id}}-*"],
  "Condition": {
    "ArnNotLike": {"aws:PrincipalArn": ["arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]}
  }
}
```

**Tag required on new roles**

You have this type if a `Deny` statement on `iam:CreateRole` has a `Null` condition on `aws:RequestTag/{{tag-key}}`. For example:

```json
{
  "Sid": "RequireCostCenterTag",
  "Effect": "Deny",
  "Action": "iam:CreateRole",
  "Resource": "*",
  "Condition": {
    "Null": {"aws:RequestTag/CostCenter": "true"},
    "ArnNotLike": {"aws:PrincipalArn": ["arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]}
  }
}
```

If the statement has `"Resource": "*"`, replace it with this `NotResource` element:

```json
"NotResource": ["arn:aws:iam::*:role/SHx-{{provider-id}}-*"]
```

After the change, the statement is similar to the following:

```json
{
  "Sid": "RequireCostCenterTag",
  "Effect": "Deny",
  "Action": "iam:CreateRole",
  "NotResource": ["arn:aws:iam::*:role/SHx-{{provider-id}}-*"],
  "Condition": {
    "Null": {"aws:RequestTag/CostCenter": "true"},
    "ArnNotLike": {"aws:PrincipalArn": ["arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]}
  }
}
```

**Only an administrator role can change IAM roles and policies**

You have this type if a `Deny` statement on IAM write actions, for example `iam:CreateRole`, `iam:DeleteRolePolicy`, and `iam:CreatePolicy`, exempts only administrator roles. For example:

```json
{
  "Sid": "OnlyControlTowerWritesIam",
  "Effect": "Deny",
  "Action": ["iam:CreateRole", "iam:DeleteRole", "iam:PutRolePolicy", "iam:DeleteRolePolicy",
             "iam:AttachRolePolicy", "iam:DetachRolePolicy", "iam:TagRole", "iam:UntagRole",
             "iam:UpdateAssumeRolePolicy", "iam:CreatePolicy", "iam:CreatePolicyVersion",
             "iam:DeletePolicy", "iam:DeletePolicyVersion"],
  "Resource": "*",
  "Condition": {
    "ArnNotLike": {"aws:PrincipalArn": ["arn:aws:iam::*:role/AWSControlTowerExecution",
                                        "arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]}
  }
}
```

If the statement has `"Resource": "*"`, replace it with this `NotResource` element:

```json
"NotResource": ["arn:aws:iam::*:role/SHx-{{provider-id}}-*"]
```

Some provider roles create IAM policies with `iam:CreatePolicy`. This action has no role resource, so the `NotResource` change doesn't apply to it. Ask the provider which of its roles create IAM policies. Add each of these roles to the `aws:PrincipalArn` exemption:

```json
"ArnNotLike": {"aws:PrincipalArn": ["{{existing-exempt-role-arns}}", "arn:aws:iam::*:role/{{provider-role-name}}"]}
```

After the change, the statement is similar to the following excerpt:

```json
{
  "Sid": "OnlyControlTowerWritesIam",
  "Effect": "Deny",
  "Action": [ ... ],
  "NotResource": ["arn:aws:iam::*:role/SHx-{{provider-id}}-*"],
  "Condition": {
    "ArnNotLike": {"aws:PrincipalArn": ["arn:aws:iam::*:role/AWSControlTowerExecution",
                                        "arn:aws:iam::{{account-id}}:role/{{your-admin-role}}",
                                        "arn:aws:iam::*:role/{{provider-role-name}}"]}
  }
}
```

**Add the `DeploymentRolesOnlyByStackSets` statement**

For all types, add the following statement to the same policy. Add it one time to each policy. Make sure that each `Sid` in a policy is unique. For more information, see [IAM JSON policy elements: Sid](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_sid.html) in the *IAM User Guide*.

```json
{"Sid":"DeploymentRolesOnlyByStackSets","Effect":"Deny","Action":["iam:CreateRole","iam:UpdateAssumeRolePolicy","iam:PutRolePolicy","iam:AttachRolePolicy"],"Resource":"arn:aws:iam::*:role/SHx-{{provider-id}}-*","Condition":{"ArnNotLike":{"aws:PrincipalArn":"arn:aws:iam::*:role/stacksets-exec-*"}}}
```

This statement lets only `stacksets-exec-*` create or change the provider roles. `stacksets-exec-*` is the CloudFormation StackSets execution role in each member account. Without this statement, other principals can create a role with a matching name to get the same exemption.

**Security considerations**  
**Permissions boundary required:** the StackSets execution role can create a provider role without the permissions boundary.
**Approved prefix required:** the provider roles don't need the approved prefix.
**Tag required:** the StackSets execution role can create a provider role without the required tag.
**Only an administrator role can change IAM:** the IAM lock doesn't apply to the provider roles. Other principals can delete, tag, and untag these roles, and detach policies from them. Sessions of a provider role that creates IAM policies are outside the IAM lock for all roles and policies. Only the identity policy of that role limits them.
**All types:** the change depends on the role names that start with `SHx-{{provider-id}}-`. The added statement blocks only role creation, trust policy changes, inline policies, and policy attachment. It identifies the StackSets execution role by its name. A principal that can create a role named `stacksets-exec-{{name}}` can still create or change the provider roles.

### Managed-policy SCP in member accounts
<a name="securityhub-v2-extended-plan-deployment-org-controls-member-managed-policy"></a>

In an SCP that allows only approved managed policies, include the AWS managed policies that the provider roles attach.

**You have this control if**  
An SCP has a `Deny` statement on `iam:AttachRolePolicy` with a condition on `iam:PolicyARN`. For example:

```json
{
  "Sid": "ApprovedManagedPoliciesOnly",
  "Effect": "Deny",
  "Action": "iam:AttachRolePolicy",
  "Resource": "*",
  "Condition": {
    "ArnNotLike": {
      "iam:PolicyARN": ["arn:aws:iam::{{account-id}}:policy/*", "arn:aws:iam::aws:policy/ReadOnlyAccess"],
      "aws:PrincipalArn": ["arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]
    }
  }
}
```

Ask the provider which AWS managed policies its roles attach. Each provider can attach different policies. Add these policies to the approved list of the statement:

```json
"ArnNotLike": {"iam:PolicyARN": ["{{existing-approved-policy-arns}}", "arn:aws:iam::aws:policy/{{provider-managed-policy}}"]}
```

After the change, the statement is similar to the following excerpt:

```json
"ArnNotLike": {
  "iam:PolicyARN": ["arn:aws:iam::{{account-id}}:policy/*",
                    "arn:aws:iam::aws:policy/ReadOnlyAccess",
                    "arn:aws:iam::aws:policy/{{provider-managed-policy}}"],
  "aws:PrincipalArn": ["arn:aws:iam::{{account-id}}:role/{{your-admin-role}}"]
}
```

**Security considerations**  
Each principal that the statement applies to can attach the added AWS managed policies to roles.

### Region SCP in member accounts
<a name="securityhub-v2-extended-plan-deployment-org-controls-member-region"></a>

In a Region SCP, allow the deployment Region and each Region that the provider scans.

**You have this control if**  
An SCP has a `Deny` statement with a condition on `aws:RequestedRegion`. The following examples show two types of this control.

In this example, the SCP denies the deployment Region:

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "NotAction": [ ... ],
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {"aws:RequestedRegion": ["us-east-1"]},
    "ArnNotLike": {"aws:PrincipalARN": ["arn:aws:iam::*:role/AWSControlTowerExecution"]}
  }
}
```

In this example, the SCP allows the deployment Region but not other Regions:

```json
{
  "Sid": "{{your-statement-id}}",
  "Effect": "Deny",
  "NotAction": ["a4b:*", "acm:*", ..., "iam:*", ..., "sts:*", ...],
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {"aws:RequestedRegion": ["us-east-1", "us-west-2", "eu-central-1"]},
    "ArnNotLikeIfExists": {"aws:PrincipalArn": ["arn:aws:iam::*:role/AWSControlTowerExecution",
                                                "arn:aws:iam::*:role/{{your-admin-role}}", ...]}
  }
}
```

To change the SCP, complete the following steps.

1. Add the deployment Region to the `aws:RequestedRegion` list of the statement:

   ```json
   "StringNotEquals": {"aws:RequestedRegion": ["{{existing-regions}}", "{{deployment-region}}"]}
   ```

   This example adds `us-west-2`. After the change, the statement is similar to the following excerpt:

   ```json
   "StringNotEquals": {"aws:RequestedRegion": ["us-east-1", "us-west-2"]}
   ```

1. Add each Region that the provider must scan to the `aws:RequestedRegion` list of the statement:

   ```json
   "StringNotEquals": {"aws:RequestedRegion": ["{{existing-regions}}", "{{region-to-scan}}"]}
   ```

   This example adds `ap-southeast-1`. After the change, the statement is similar to the following excerpt:

   ```json
   "StringNotEquals": {"aws:RequestedRegion": ["us-east-1", "us-west-2", "eu-central-1", "ap-southeast-1"]}
   ```

**Security considerations**  
All principals in the account can use Regional services in the added Regions.

### CloudFormation hook in member accounts
<a name="securityhub-v2-extended-plan-deployment-org-controls-member-hook"></a>

Update each hook in a member account to exclude `StackSet-SecurityHub-Deployment-*`, or ask the owner of the hook to make this change. If an administrator deploys the hook to the organization, for example with StackSets, that administrator makes the change.

**You have this control if**  
A CloudFormation hook in a member account evaluates `AWS::IAM::Role` resources, and its `StackFilters.StackNames.Exclude` list doesn't include `StackSet-SecurityHub-Deployment-*`. For example, this hook configuration and this Guard rule:

```yaml
StackFilters:
  FilteringCriteria: ALL
  StackNames:
    Exclude:
      - "{{existing-excludes}}"
```

```
let iam_roles = Resources.*[ Type == 'AWS::IAM::Role' ]
rule require_role_boundary when %iam_roles !empty {
    %iam_roles.Properties.PermissionsBoundary exists
}
```

You can't add a permissions boundary to the provider roles, because the provider template sets the roles. Exclude the deployment stacks from the hook instead. In the hook configuration, add `StackSet-SecurityHub-Deployment-*` to `StackFilters.StackNames.Exclude`. Keep your other settings.

```yaml
StackFilters:
  FilteringCriteria: ALL
  StackNames:
    Exclude:
      - "{{existing-excludes}}"
      - "StackSet-SecurityHub-Deployment-*"
```

**Security considerations**  
The hook doesn't evaluate the deployment stacks. The exclusion uses the stack name, so each stack with a name that matches `StackSet-SecurityHub-Deployment-*` skips the hook.