

# Protect the root user email address of the management account with Multi-party approval

You can use Multi-party approval to protect the primary email address of the root user of your organization's management account. With protection turned on, a change to the email address takes effect only after your approval team approves it.

Multi-party approval protects the following Account Management operations:
+ [AcceptPrimaryEmailUpdate](https://docs.aws.amazon.com/accounts/latest/APIReference/API_AcceptPrimaryEmailUpdate.html) – Completes a change to the email address. With protection turned on, this operation completes the change only after the approval team approves it.
+ [PutMpaConfiguration](https://docs.aws.amazon.com/accounts/latest/APIReference/API_PutMpaConfiguration.html) – Turns on protection or changes the approval team.
+ [DeleteMpaConfiguration](https://docs.aws.amazon.com/accounts/latest/APIReference/API_DeleteMpaConfiguration.html) – Turns off protection.

The `StartPrimaryEmailUpdate` operation isn't protected. It still sends the verification code without approval.

Multi-party approval doesn't protect the root user password or multi-factor authentication (MFA).

You can protect only the management account of an organization. Member accounts and standalone accounts aren't supported.

**Topics**
+ [Prerequisites](#root-user-email-mpa-prerequisites)
+ [Turn on protection](#root-user-email-mpa-turn-on)
+ [Change the approval team or turn off protection](#root-user-email-mpa-change)
+ [Requests that need approval](#root-user-email-mpa-approvals)
+ [Change the email address when protection is on](#root-user-email-mpa-change-email)
+ [Required permissions](#root-user-email-mpa-permissions)
+ [Considerations](#root-user-email-mpa-considerations)

## Prerequisites
<a name="root-user-email-mpa-prerequisites"></a>

Before you turn on protection, make sure that you meet the following requirements:
+ You have an organization in AWS Organizations.
+ You make your requests from the organization's management account.
+ You set up the Multi-party approval identity source in the management account. For more information, see [Set up Multi-party approval](https://docs.aws.amazon.com/mpa/latest/userguide/setting-up.html) in the *Multi-party approval User Guide*.
+ You have an approval team in the management account. The team must be active and can't be pending deletion. For more information, see [Create an approval team](https://docs.aws.amazon.com/mpa/latest/userguide/create-team.html) in the *Multi-party approval User Guide*.

## Turn on protection
<a name="root-user-email-mpa-turn-on"></a>

You can turn on protection for the email address in the AWS Organizations console, or with the AWS CLI or SDKs.

To turn on protection, you must sign in as the AWS account root user. This requirement also applies when you turn on protection again after you turn it off.

------
#### [ AWS Management Console ]

**To turn on protection**

1. Sign in to the management account as the AWS account root user.

1. Open the [AWS Organizations console](https://console.aws.amazon.com/organizations/v2). In the navigation pane, choose **Settings**.

1. Under **Multi-party approval for AWS Organizations**, if you haven't set up Multi-party approval, choose **Setup Multi-party approval** and create an approval team first.

1. Under **Verify responsibility**, choose **Select approval team**.

1. In the **Select approval team** dialog box, choose an approval team. Optionally, enter a **Requester comment**. Then choose **Select approval team**.

Your request starts an approval session. The status is **Approval pending** until the new approval team approves the request, and then changes to **Enabled**. If the team doesn't approve within 24 hours, the request expires.

------
#### [ AWS CLI & SDKs ]

To turn on protection, run the following AWS CLI command. Specify the ARN of an active approval team in the management account.

```
$ aws account put-mpa-configuration --mpa-approval-team-arn arn:aws:mpa:{{us-east-1}}:{{123456789012}}:approval-team/{{TeamName-a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}} --protected-actions-version V1 --requester-comment "{{Protect the management account email address}}"
```

Replace the following values:
+ {{us-east-1}} – The Region of the approval team.
+ {{123456789012}} – The ID of the management account.
+ {{TeamName-a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}} – The team name portion of the approval team ARN.
+ `--requester-comment` – (Optional) A comment that approvers see in the approval session.

The response includes `NewTeamSessionArn`, the ARN of the approval session for the new team.

Turning on protection requires the AWS account root user. We recommend that you use the console for this step instead of creating access keys for the AWS account root user.

To check the status of the request, run the following AWS CLI command:

```
$ aws account get-mpa-configuration
```

The response includes `MpaApprovalTeamArn`, `ProtectedActionsVersion`, and `ConfigurationRequest`, which describes the current or most recent request, including its `Status`.

For the SDK operations, see the following:
+ [PutMpaConfiguration](https://docs.aws.amazon.com/accounts/latest/APIReference/API_PutMpaConfiguration.html)
+ [GetMpaConfiguration](https://docs.aws.amazon.com/accounts/latest/APIReference/API_GetMpaConfiguration.html)

------

## Change the approval team or turn off protection
<a name="root-user-email-mpa-change"></a>

You can change the approval team that protects the email address, or turn off protection. Changing the approval team requires approval from both the current team and the new team. Turning off protection requires approval from the current team.

------
#### [ AWS Management Console ]

**To change the approval team or turn off protection**

1. Sign in to the management account as the AWS account root user or as an IAM principal that has the permissions in [Required permissions](#root-user-email-mpa-permissions).

1. Open the [AWS Organizations console](https://console.aws.amazon.com/organizations/v2). In the navigation pane, choose **Settings**.

1. Under **Multi-party approval for AWS Organizations**, do one of the following:
   + To change the approval team, choose **Actions**, and then choose **Change approval team**. The new approval team must be different from the current team.
   + To turn off protection, choose **Actions**, and then choose **Remove Multi-party approval**. In the dialog box, enter **remove**. Optionally, enter a **Requester comment**. Then choose **Remove**.

Your request starts an approval session. The change takes effect only after the required approval teams approve the request within 24 hours. For more information, see [Requests that need approval](#root-user-email-mpa-approvals).

To cancel a pending request, choose **Cancel request**.

------
#### [ AWS CLI & SDKs ]

To change the approval team, run the following AWS CLI command with the ARN of the new team. The new approval team must be different from the current team.

```
$ aws account put-mpa-configuration --mpa-approval-team-arn arn:aws:mpa:{{us-east-1}}:{{123456789012}}:approval-team/{{NewTeamName-a1b2c3d4-5678-90ab-cdef-EXAMPLE22222}} --protected-actions-version V1
```

Replace the following values:
+ {{us-east-1}} – The Region of the new approval team.
+ {{123456789012}} – The ID of the management account.
+ {{NewTeamName-a1b2c3d4-5678-90ab-cdef-EXAMPLE22222}} – The team name portion of the new approval team ARN.
+ `--requester-comment` – (Optional) A comment that approvers see in the approval session.

The response includes `CurrentTeamSessionArn` and `NewTeamSessionArn`, because both the current team and the new team must approve the change.

To turn off protection, run the following AWS CLI command.

```
$ aws account delete-mpa-configuration --requester-comment "{{Turn off protection}}"
```

(Optional) To add a comment that approvers see in the approval session, use the `--requester-comment` parameter.

The response includes `MpaSessionArn`, the ARN of the approval session for the current team.

For the SDK operations, see the following:
+ [PutMpaConfiguration](https://docs.aws.amazon.com/accounts/latest/APIReference/API_PutMpaConfiguration.html)
+ [DeleteMpaConfiguration](https://docs.aws.amazon.com/accounts/latest/APIReference/API_DeleteMpaConfiguration.html)

------

## Requests that need approval
<a name="root-user-email-mpa-approvals"></a>

The following table shows which approval team must approve each request.


| Request | Protected operation | Approval required from | 
| --- | --- | --- | 
| Turn on protection | PutMpaConfiguration | New team | 
| Change the approval team | PutMpaConfiguration | Current team and new team | 
| Turn off protection | DeleteMpaConfiguration | Current team | 
| Change the email address | AcceptPrimaryEmailUpdate | Current team | 

Each approval session lasts 24 hours. If the approval team doesn't respond before the session ends, the non-response counts as a rejection.

## Change the email address when protection is on
<a name="root-user-email-mpa-change-email"></a>

When protection is on, a change to the email address takes effect only after your approval team approves it.

------
#### [ AWS Management Console ]

Start the change with the procedure in [Update the root user email for a standalone AWS account or management account](manage-acct-update-root-user-email.md#root-user-email-standalone). After you enter the verification code, the request waits for approval from your approval team.

------
#### [ AWS CLI & SDKs ]

On a protected management account, an IAM principal that has the permissions in [Required permissions](#root-user-email-mpa-permissions) can run the following commands. Don't specify the `--account-id` parameter.

1. Start the update. A verification code is sent to the new email address.

   ```
   $ aws account start-primary-email-update --primary-email {{new-email@example.com}}
   ```

1. Accept the update with the verification code. The response includes `MpaSessionArn`, the ARN of the approval session.

   ```
   $ aws account accept-primary-email-update --primary-email {{new-email@example.com}} --otp {{123456}} --requester-comment "{{Update the management account email address}}"
   ```

   (Optional) To add a comment that approvers see in the approval session, use the `--requester-comment` parameter.

1. Check the status of the request. In the response, `MpaStatus` includes the `SessionArn` and the `Status` of the approval session: `PENDING_APPROVAL`, `APPROVED`, `CANCELLED`, or `FAILED`.

   ```
   $ aws account get-primary-email-update-status
   ```

For the SDK operations, see the following:
+ [StartPrimaryEmailUpdate](https://docs.aws.amazon.com/accounts/latest/APIReference/API_StartPrimaryEmailUpdate.html)
+ [AcceptPrimaryEmailUpdate](https://docs.aws.amazon.com/accounts/latest/APIReference/API_AcceptPrimaryEmailUpdate.html)
+ [GetPrimaryEmailUpdateStatus](https://docs.aws.amazon.com/accounts/latest/APIReference/API_GetPrimaryEmailUpdateStatus.html)

------

## Required permissions
<a name="root-user-email-mpa-permissions"></a>

The permissions you need depend on the request. Multi-party approval starts each approval session with your credentials, so every request that needs approval also requires `mpa:StartSession`. If you don't have this permission, the approval session fails and the request doesn't take effect.


| Request | Required permissions | 
| --- | --- | 
| View the protection configuration | `account:GetMpaConfiguration` | 
| Turn on protection or change the approval team | `account:PutMpaConfiguration`<br />`mpa:GetApprovalTeam`<br />`mpa:StartSession` | 
| Turn off protection | `account:DeleteMpaConfiguration`<br />`mpa:StartSession` | 
| Change the email address while protection is on | `account:StartPrimaryEmailUpdate`<br />`account:AcceptPrimaryEmailUpdate`<br />`mpa:StartSession`<br />`account:GetPrimaryEmailUpdateStatus` (optional, to check the status of the request) | 

The `account:MpaApprovalTeamArn` condition key is an ARN-type key. You can use it with the `account:PutMpaConfiguration` action to scope the permission to a specific approval team. Use ARN condition operators, such as `ArnEquals`, with this key.

The following example identity-based policy has two statements. The first statement allows a principal to turn on protection or change the approval team only when the request specifies the approval team in the policy. The second statement allows the principal to get approval teams and start approval sessions for approval teams in the account.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowProtectionWithSpecificApprovalTeam",
      "Effect": "Allow",
      "Action": "account:PutMpaConfiguration",
      "Resource": "arn:aws:account::{{123456789012}}:account",
      "Condition": {
        "ArnEquals": {
          "account:MpaApprovalTeamArn": "arn:aws:mpa:{{us-east-1}}:{{123456789012}}:approval-team/{{TeamName-a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}}"
        }
      }
    },
    {
      "Sid": "AllowApprovalSession",
      "Effect": "Allow",
      "Action": [
        "mpa:GetApprovalTeam",
        "mpa:StartSession"
      ],
      "Resource": "arn:aws:mpa:{{us-east-1}}:{{123456789012}}:approval-team/*"
    }
  ]
}
```

Replace the account ID in both ARNs with the ID of your management account. In the approval team ARN, also replace the Region and the team name with the values for your approval team.

## Considerations
<a name="root-user-email-mpa-considerations"></a>

Before you turn on protection, consider the following:
+ **Deleting the organization removes protection** – Protection ends automatically when you delete your organization.
+ **Configuration changes send an email** – Each change to the protection configuration sends an email to the management account.
+ **Deletion protection** – You can't delete an approval team while it protects the email address of the management account. To delete the team, first change the approval team or turn off protection. For more information, see [Delete an approval team](https://docs.aws.amazon.com/mpa/latest/userguide/delete-team.html) in the *Multi-party approval User Guide*.
+ **Approval sessions expire after 24 hours** – If the approval team doesn't approve a request within 24 hours, the request expires.