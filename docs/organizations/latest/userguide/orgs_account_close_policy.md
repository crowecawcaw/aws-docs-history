

# Protecting member accounts from closure and reopening with AWS Organizations

To protect member accounts from accidental closure or reopening, use policies that control these actions. For closure, you create an IAM policy that exempts protected accounts; for reopening, you attach an SCP to the accounts you want to block.

Create an IAM policy to deny account closure using one of these methods:
+ Explicitly list protected accounts in the policy's `Resource` element using their ARNs.
+ Tag individual accounts and use the `aws:ResourceTag` global condition key to prevent closure of tagged accounts.

**Note**  
Service Control Policies (SCPs) don't affect IAM principals in the management account.

## Example IAM policies that prevent member account closures
<a name="orgs_close_account_policy_examples"></a>

The following code examples show different methods you can use to restrict member accounts from closing their account.

------
#### [ Prevent member accounts with tags from getting closed  ]

You can attach the following policy to an identity in your management account. This policy prevents principals in the management account from closing any member account that is tagged with the `aws:ResourceTag` tag global condition key, the `AccountType` key and the `Critical` tag value.

```
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "PreventCloseAccountForTaggedAccts",
            "Effect": "Deny",
            "Action": "organizations:CloseAccount",
            "Resource": "*",
            "Condition": {
                "StringEquals": {"aws:ResourceTag/AccountType": "Critical"}
            }
        }
    ]
}
```

------
#### [ Prevent member accounts listed in this policy from getting closed ]

You can attach the following policy to an identity in your management account. This policy prevents principals in the management account from closing member accounts explicitly specified in the `Resource` element. 

```
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Sid": "PreventCloseAccount",
            "Effect": "Deny",
            "Action": "organizations:CloseAccount",
            "Resource": [
                "arn:aws:organizations::555555555555:account/o-12345abcdef/123456789012",
                "arn:aws:organizations::555555555555:account/o-12345abcdef/123456789014"
            ]
        }
    ]
}
```

------
#### [ Prevent member accounts from closure with AWS Organizations ]

You can attach the following policy to an identity in your management account. This policy prevents principals in the management account from closing any member account by denying both the `account:CloseAccount` and `organizations:CloseAccount` actions.

```
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Deny",
            "Action": [
                "account:CloseAccount",
                "organizations:CloseAccount"
                ],
            "Resource": "*"
        }
    ]
}
```

------

## Preventing the root user from reopening a member account
<a name="orgs_prevent_member_reopen"></a>

The root user of a closed member account can reopen the account during the post-closure period. To prevent this, attach a service control policy (SCP) to the member accounts, an organizational unit (OU), or the organization root. The SCP denies the `account:ReopenAccount` action.

### Example SCP that prevents the root user from reopening a member account
<a name="orgs_prevent_member_reopen_example"></a>

The following SCP prevents the root user of a closed member account from reopening the account.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyMemberSelfReopen",
      "Effect": "Deny",
      "Action": "account:ReopenAccount",
      "Resource": "*"
    }
  ]
}
```

In this policy, `DenyMemberSelfReopen` identifies the statement, and `account:ReopenAccount` is the action that the policy denies.