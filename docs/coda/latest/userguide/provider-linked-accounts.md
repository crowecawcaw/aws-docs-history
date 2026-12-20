

# Managing linked accounts

In AWS IAM Cross Organization Delegation and Access (IAM CODA), a linked account represents a customer account that you have, or have had, a capability grant for. The console calls linked accounts *customer accounts*. Use linked accounts to find the customer accounts that you work in, and to give each account a name and tags. For more information about linked accounts, see [Delegations](concepts-key-terms.md#concepts-key-terms-delegations).

You can change only the name and the tags of a linked account, and the customer can't see them. To change the tags, see [Tagging IAM CODA resources as a service provider](provider-tagging.md).

IAM CODA sends an event when it creates or deletes a linked account. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

## List linked accounts
<a name="provider-linked-accounts-list"></a>

You can list your linked accounts and filter the list by name. A name filter returns the linked accounts whose names contain the value that you specify. The match is case sensitive. You can also list the capability grants for one linked account.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Customer accounts**.

1. View your linked accounts in the **Customer accounts** table. The **Customer** column shows the name of each linked account.

1. (Optional) To filter the table, choose **Find customer accounts**, choose **Customer**, and then enter all or part of a name.

1. (Optional) To view the capability grants for a linked account, choose **View grants** in the **Capability grants** column.

1. (Optional) To view the tags of a linked account, choose **View tags** in the **Account tags** column.

------
#### [ AWS CLI ]

To list all of your linked accounts, run the following command. The output includes the Amazon Resource Name (ARN) of each linked account (`LinkedAccountArn`). The last part of the ARN is the ID of the customer account. Use this ARN in the other commands for linked accounts.

```bash
aws coda list-linked-accounts
```

To list the linked accounts whose names contain a value, run the following command.

```bash
aws coda list-linked-accounts \
    --display-name Comparison=CONTAINS,Value={{Example}}
```

To view one linked account, including its tags, run the following command.

```bash
aws coda get-linked-account \
    --linked-account-arn {{arn:aws:coda::111122223333:linked-account/444455556666}}
```

To list the capability grants for a linked account, run the following command.

```bash
aws coda list-capability-grants \
    --linked-account-arn Comparison=EQUALS,Value={{arn:aws:coda::111122223333:linked-account/444455556666}}
```

------

## Name a linked account
<a name="provider-linked-accounts-name"></a>

A new linked account has no name. You can set or change the name at any time. The name can be up to 256 characters, and two linked accounts can have the same name.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Customer accounts**.

1. In the **Customer** column, choose the edit icon for the linked account.

1. Enter the name, and then choose the check mark icon to save it.

------
#### [ AWS CLI ]

Run the following command. To remove the name, specify an empty string (`""`) for `--display-name`.

```bash
aws coda update-linked-account \
    --linked-account-arn {{arn:aws:coda::111122223333:linked-account/444455556666}} \
    --display-name "{{Example Corp}}"
```

------