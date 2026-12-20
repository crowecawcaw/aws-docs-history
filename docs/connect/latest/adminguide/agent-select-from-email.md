

# Select a From email address

When you reply to or start an email, you can choose its From address. For example, if you support several brands, departments, or business units, each one can have its own address.

Your administrator sets up the email addresses. For more information, see [Create email addresses](create-email-address1.md).

## Reply to an inbound email
<a name="agent-select-from-email-reply"></a>

When you reply to an inbound email contact:
+ The **From** address defaults to the address that received the customer's email. The list labels it **Original email address that received this email contact**.
+ To use a different address, choose it from the **From** list.

The **From** list shows the addresses on the queue that received the contact, in this order:

1. The original address that received the email.

1. The queue's default address.

1. The queue's other addresses.

------
#### [ CCP ]

The following image shows the **From** list when you reply to an email.

![The From list for a reply in the CCP, with the original receiving address first and selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-reply-ccp.png)


------
#### [ Agent workspace: legacy layout ]

The following image shows the **From** list when you reply to an email.

![The From list for a reply in the legacy layout of the agent workspace, with the original receiving address first and selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-reply-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

The following image shows the **From** list when you reply to an email.

![The From list for a reply in the Classic layout of the agent workspace, with the original receiving address first and selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-reply-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

The following image shows the **From** list when you reply to an email.

![The From list for a reply in the Modern layout of the agent workspace, with the original receiving address first and selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-reply-agent-workspace-modern.png)


------

## Start an outbound email
<a name="agent-select-from-email-initiate"></a>

When you start a new outbound email contact:
+ The **From** address defaults to the default address of your default outbound queue. Your routing profile sets that queue.
+ To use a different address, choose it from the **From** list.

The **From** list shows the addresses on your default outbound queue, in this order:

1. The queue's default address.

1. The queue's other addresses.

------
#### [ CCP ]

To start an email, choose **New email**.

![The CCP with no active contacts, and the New email button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-new-ccp.png)


The following image shows the **From** list when you start a new email.

![The From list for a new email in the CCP, with the queue's default address first and selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-initiate-ccp.png)


------
#### [ Agent workspace: legacy layout ]

To start an email, choose **New email**.

![The legacy layout of the agent workspace with no active contacts, and the New email button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-new-agent-workspace-original.png)


The following image shows the **From** list when you start a new email.

![The From list for a new email in the legacy layout of the agent workspace, with the queue's default address first and selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-initiate-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

To start an email, choose **New email**.

![The Classic layout of the agent workspace with no active contacts, and the New email button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-new-agent-workspace-classic.png)


The following image shows the **From** list when you start a new email.

![The From list for a new email in the Classic layout of the agent workspace, with the queue's default address first and selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-initiate-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

To start an email, choose **New email**.

![The Modern layout of the agent workspace with no active contacts, and the New email button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-new-agent-workspace-modern.png)


The following image shows the **From** list when you start a new email.

![The From list for a new email in the Modern layout of the agent workspace, with the queue's default address first and selected.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-initiate-agent-workspace-modern.png)


------

## Choose a From address
<a name="agent-select-from-email-using"></a>

Each address in the **From** list shows its sender name and email address, such as `Support Team <support@example.com>`. If your administrator added a description, it appears below the address.

------
#### [ CCP ]

**To choose a From address**

1. In the email composer, choose the **From** list.

1. (Optional) To filter the list, enter part of a name or address in the search box.  
![The From list in the CCP, filtered by a search term to 2 of 3 results.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-search-ccp.png)

1. Choose the address.

------
#### [ Agent workspace: legacy layout ]

**To choose a From address**

1. In the email composer, choose the **From** list.

1. (Optional) To filter the list, enter part of a name or address in the search box.  
![The From list in the legacy layout of the agent workspace, filtered by a search term to 2 of 3 results.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-search-agent-workspace-original.png)

1. Choose the address.

------
#### [ Agent workspace: Classic layout ]

**To choose a From address**

1. In the email composer, choose the **From** list.

1. (Optional) To filter the list, enter part of a name or address in the search box.  
![The From list in the Classic layout of the agent workspace, filtered by a search term to 2 of 3 results.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-search-agent-workspace-classic.png)

1. Choose the address.

------
#### [ Agent workspace: Modern layout ]

**To choose a From address**

1. In the email composer, choose the **From** list.

1. (Optional) To filter the list, enter part of a name or address in the search box.  
![The From list in the Modern layout of the agent workspace, filtered by a search term to 2 of 3 results.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-from-search-agent-workspace-modern.png)

1. Choose the address.

------

If your administrator uses [tag-based access control (TBAC)](tag-based-access-control.md), the **From** list shows only the addresses that match your tags.

## Example use cases
<a name="agent-select-from-email-examples"></a>

The following examples show when you choose a different From address:
+ Multi-brand support: You handle contacts for an insurance division and a retail division. When you send a follow-up email, you choose the address for that brand.
+ Outsourced support: You work for an outsourcing company that supports several client brands. A customer calls about AnyCompany Brand. When you send a follow-up email, you choose the AnyCompany Brand address.
+ Calls and email: You're on a call and need to send follow-up instructions by email. You start an outbound email and choose the address for the right department.
+ Email routing correction: A customer sent an email to `sales@example.com` that belongs with support. When you reply, you choose `support@example.com` as the From address.