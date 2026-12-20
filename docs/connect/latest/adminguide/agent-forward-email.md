

# Forward email contacts to external email addresses

You can forward an email contact to people outside Connect Customer, such as a partner (for example, `firstname.lastname@anycompany.com`) or another team's distribution list. The email thread stays in Connect Customer.

## Overview
<a name="agent-forward-email-overview"></a>

When you forward an email, you can:
+ Send a copy of the email contact to external email addresses.
+ Send it to a distribution list or group email address.
+ Add your own message with context or instructions.

## Forward an email contact
<a name="agent-forward-email-how"></a>

------
#### [ CCP ]

**To forward an email contact**

1. In the Contact Control Panel (CCP), open the email contact that you want to forward.

1. Choose **Forward**. The forward opens with the original message and thread below the message body.

1. In the **To** field, enter one email address. To reach a team, enter its distribution list address, such as `support-team-distro@anycompany.com`. To add more recipients, enter them in the **Cc** field.  
![A forward in the CCP, with an external address in the To field and the original message below a short note.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-forward-ccp.png)

1. (Optional) In the message body, add context or instructions for the recipients.

1. (Optional) To attach files, choose the paperclip icon in the toolbar. Attachments from the original email don't carry over to the forward.

1. Choose **Send**.

------
#### [ Agent workspace: legacy layout ]

**To forward an email contact**

1. In the agent workspace, open the email contact that you want to forward.

1. Choose **Forward**. The forward opens with the original message and thread below the message body.

1. In the **To** field, enter one email address. To reach a team, enter its distribution list address, such as `support-team-distro@anycompany.com`. To add more recipients, enter them in the **Cc** field.  
![A forward in the legacy layout of the agent workspace, with an external address in the To field and the original message below a short note.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-forward-agent-workspace-original.png)

1. (Optional) In the message body, add context or instructions for the recipients.

1. (Optional) To attach files, choose the paperclip icon in the toolbar. Attachments from the original email don't carry over to the forward.

1. Choose **Send**.

------
#### [ Agent workspace: Classic layout ]

**To forward an email contact**

1. In the agent workspace, open the email contact that you want to forward.

1. Choose **Forward**. The forward opens with the original message and thread below the message body.

1. In the **To** field, enter one email address. To reach a team, enter its distribution list address, such as `support-team-distro@anycompany.com`. To add more recipients, enter them in the **Cc** field.  
![A forward in the Classic layout of the agent workspace, with an external address in the To field and the original message below a short note.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-forward-agent-workspace-classic.png)

1. (Optional) In the message body, add context or instructions for the recipients.

1. (Optional) To attach files, choose the paperclip icon in the toolbar. Attachments from the original email don't carry over to the forward.

1. Choose **Send**.

------
#### [ Agent workspace: Modern layout ]

**To forward an email contact**

1. In the agent workspace, open the email contact that you want to forward.

1. Choose **Forward**. The forward opens with the original message and thread below the message body.

1. In the **To** field, enter one email address. To reach a team, enter its distribution list address, such as `support-team-distro@anycompany.com`. To add more recipients, enter them in the **Cc** field.  
![A forward in the Modern layout of the agent workspace, with an external address in the To field and the original message below a short note.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-forward-agent-workspace-modern.png)

1. (Optional) In the message body, add context or instructions for the recipients.

1. (Optional) To attach files, choose the paperclip icon in the toolbar. Attachments from the original email don't carry over to the forward.

1. Choose **Send**.

------

Forwarding doesn't end the email contact. The contact stays active in your contact list until you choose **Done**.

## Permissions
<a name="agent-forward-email-permissions"></a>

Your administrator controls whether you can forward emails and which addresses you can forward to. Forwarding requires the **Initiate email conversation** permission in your security profile. For more information, see [Contact Control Panel (CCP)](security-profile-list.md#ccp-permissions-list).

## Best practices for forwarding emails
<a name="agent-forward-email-best-practices"></a>

Follow these best practices when you forward an email:
+ Protect customer privacy: Forward customer data only to authorized recipients, and follow the privacy rules that apply to it.
+ Add context: Include a short message that says why you're forwarding the email and what you need the recipients to do.
+ Review attachments: Review any files you attach. Don't share sensitive information outside your organization.
+ Document the forward: Add notes to the contact record that say you forwarded the email, to whom, and why.

## Forwarding compared to transferring
<a name="agent-forward-email-vs-transfer"></a>
+ Forwarding: Sends a copy of the email to recipients outside Connect Customer. You keep the contact and must continue to handle it or end it.
+ Transferring: Moves the contact to another agent or queue through a quick connect. The contact leaves your contact list. For more information, see [Quick connect scenarios for transferring contacts](how-quick-connects-work.md).

Forward when you need to share information outside Connect Customer and keep the contact. Transfer when another agent or team in your contact center needs to take over the contact.