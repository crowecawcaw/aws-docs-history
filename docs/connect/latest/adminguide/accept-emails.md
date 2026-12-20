

# Handle an email

## Overview
<a name="accept-emails-overview"></a>

Email contacts arrive in the Contact Control Panel (CCP) or agent workspace the same way as calls and chats. You accept an email, read it and its thread, reply, and then end the contact. You can also choose the address you send from, forward an email, and recover a draft. For more information, see [Select a From email address](agent-select-from-email.md), [Forward email contacts to external email addresses](agent-forward-email.md), and [Automatically saving email drafts in the agent workspace](email-drafts.md).

## Receive and accept email contacts
<a name="accept-emails-receiving"></a>

Connect Customer routes email contacts to you based on your routing profile, as it does for calls and chats.

### Email contact notifications
<a name="accept-emails-notification"></a>

When Connect Customer offers you an email, the email appears in your contact list. The contact shows the sender's email address, the subject line, and **Incoming email**. The **Accept email** and **Reject email** buttons appear at the bottom.

------
#### [ CCP ]

![An incoming email in the CCP, with the Accept email and Reject email buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-incoming-notification-ccp.png)


------
#### [ Agent workspace: legacy layout ]

![An incoming email in the legacy layout of the agent workspace, with the Accept email and Reject email buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-incoming-notification-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

![An incoming email in the Classic layout of the agent workspace, with the Accept email and Reject email buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-incoming-notification-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

![An incoming email in the Modern layout of the agent workspace, with the Accept email and Reject email buttons.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-incoming-notification-agent-workspace-modern.png)


------

### Accept an email contact
<a name="accept-emails-accepting"></a>

------
#### [ CCP ]

**To accept an email contact**

1. Choose **Accept email**. The email opens with its header, the message body, and the **Reply All**, **Forward**, and **Done** buttons.  
![An accepted email open in the CCP, ready for a reply.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-accepted-contact-ccp.png)

1. Review the sender, recipients, subject, and message body.

------
#### [ Agent workspace: legacy layout ]

**To accept an email contact**

1. Choose **Accept email**. The email opens with its header, the message body, and the **Reply All**, **Forward**, and **Done** buttons.  
![An accepted email open in the legacy layout of the agent workspace, ready for a reply.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-accepted-contact-agent-workspace-original.png)

1. Review the sender, recipients, subject, and message body.

------
#### [ Agent workspace: Classic layout ]

**To accept an email contact**

1. Choose **Accept email**. The email opens with its header, the message body, and the **Reply All**, **Forward**, and **Done** buttons.  
![An accepted email open in the Classic layout of the agent workspace, ready for a reply.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-accepted-contact-agent-workspace-classic.png)

1. Review the sender, recipients, subject, and message body.

------
#### [ Agent workspace: Modern layout ]

**To accept an email contact**

1. Choose **Accept email**. The email opens with its header, the message body, and the **Reply All**, **Forward**, and **Done** buttons.  
![An accepted email open in the Modern layout of the agent workspace, ready for a reply.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-accepted-contact-agent-workspace-modern.png)

1. Review the sender, recipients, subject, and message body.

------

If you don't accept the email in time, Connect Customer returns it to the queue to offer to another agent. If your administrator turned on auto-accept for email, emails connect automatically.

## Email contact interface
<a name="accept-emails-interface"></a>

After you accept an email, the CCP or agent workspace shows the following areas:
+ Email header: The **From**, **To**, **Cc**, and **Subject** fields.
+ Message body: The content of the current email message.
+ Email thread: Earlier messages in the conversation.
+ Attachments: Files attached to the email. You can download each file.
+ Reply area: A text editor for your response.
+ Action buttons: **Reply All**, **Forward**, and **Done**.

------
#### [ CCP ]

![An accepted email in the CCP, with its header and attachment above the message body.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-interface-components-ccp.png)


------
#### [ Agent workspace: legacy layout ]

![An accepted email in the legacy layout of the agent workspace, with its header and attachment above the message body.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-interface-components-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

![An accepted email in the Classic layout of the agent workspace, with its header and attachment above the message body.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-interface-components-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

![An accepted email in the Modern layout of the agent workspace, with its header and attachment above the message body.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-interface-components-agent-workspace-modern.png)


------

## Review email content
<a name="accept-emails-reading"></a>

### View email details
<a name="accept-emails-viewing-details"></a>

The email header shows the following fields:
+ **From**: The customer's name and email address.
+ **To**: The email addresses that received the message.
+ **Cc**: Any email addresses copied on the message.
+ **Subject**: The email subject line.

The date and time that the customer sent the email appear below the subject.

------
#### [ CCP ]

![An email header in the CCP, with the From through Subject fields boxed and the sent date and time marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-header-details-ccp.png)


------
#### [ Agent workspace: legacy layout ]

![An email header in the legacy layout of the agent workspace, with the From through Subject fields boxed and the sent date and time marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-header-details-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

![An email header in the Classic layout of the agent workspace, with the From through Subject fields boxed and the sent date and time marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-header-details-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

![An email header in the Modern layout of the agent workspace, with the From through Subject fields boxed and the sent date and time marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-header-details-agent-workspace-modern.png)


------

### View email threads
<a name="accept-emails-viewing-thread"></a>

Connect Customer groups related messages into a thread so you can see the full conversation. The latest message is at the top. Earlier messages appear below it, newest first.

To expand or collapse an earlier message, choose the arrow next to its sender. Icons next to each message's date show whether it was a reply or a forward and whether it has attachments. If your administrator allows it, you can also reply to or forward an earlier message with the buttons next to its date.

------
#### [ CCP ]

![An email thread in the CCP, with the latest message at the top and earlier messages collapsed below it.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-thread-view-ccp.png)


------
#### [ Agent workspace: legacy layout ]

![An email thread in the legacy layout of the agent workspace, with the latest message at the top and earlier messages collapsed below it.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-thread-view-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

![An email thread in the Classic layout of the agent workspace, with the latest message at the top and earlier messages collapsed below it.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-thread-view-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

![An email thread in the Modern layout of the agent workspace, with the latest message at the top and earlier messages collapsed below it.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-thread-view-agent-workspace-modern.png)


------

### Download attachments
<a name="accept-emails-attachments"></a>

If an email has attachments, their file names appear below the subject, next to the paperclip icon. To download a file, choose its name.

------
#### [ CCP ]

![An email in the CCP, with an attachment name below the subject. Choosing the name downloads the file.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-attachments-ccp.png)


------
#### [ Agent workspace: legacy layout ]

![An email in the legacy layout of the agent workspace, with an attachment name below the subject. Choosing the name downloads the file.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-attachments-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

![An email in the Classic layout of the agent workspace, with an attachment name below the subject. Choosing the name downloads the file.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-attachments-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

![An email in the Modern layout of the agent workspace, with an attachment name below the subject. Choosing the name downloads the file.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-attachments-agent-workspace-modern.png)


------

If your administrator turned on attachment scanning, you can download only the attachments that pass the scan.

## Respond to an email
<a name="accept-emails-responding"></a>

### Compose a response
<a name="accept-emails-compose"></a>

------
#### [ CCP ]

**To compose a response**

1. Choose **Reply All**. The reply opens with the **To**, **Cc**, and **Subject** fields filled in from the incoming email.  
![A new reply in the CCP, with the address and subject fields already filled in.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-compose-response-ccp.png)

1. (Optional) Edit the **Cc** field. You can't change the **To** field.

1. (Optional) Edit the **Subject** field. It starts as "Re: {{original subject}}".

1. Enter your message in the text editor. Use the toolbar to format text, such as bold or italic, or to add links, images, or tables.

1. (Optional) To attach a file, choose the paperclip icon in the toolbar, and then choose the file.

------
#### [ Agent workspace: legacy layout ]

**To compose a response**

1. Choose **Reply All**. The reply opens with the **To**, **Cc**, and **Subject** fields filled in from the incoming email.  
![A new reply in the legacy layout of the agent workspace, with the address and subject fields already filled in.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-compose-response-agent-workspace-original.png)

1. (Optional) Edit the **Cc** field. You can't change the **To** field.

1. (Optional) Edit the **Subject** field. It starts as "Re: {{original subject}}".

1. Enter your message in the text editor. Use the toolbar to format text, such as bold or italic, or to add links, images, or tables.

1. (Optional) To attach a file, choose the paperclip icon in the toolbar, and then choose the file.

------
#### [ Agent workspace: Classic layout ]

**To compose a response**

1. Choose **Reply All**. The reply opens with the **To**, **Cc**, and **Subject** fields filled in from the incoming email.  
![A new reply in the Classic layout of the agent workspace, with the address and subject fields already filled in.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-compose-response-agent-workspace-classic.png)

1. (Optional) Edit the **Cc** field. You can't change the **To** field.

1. (Optional) Edit the **Subject** field. It starts as "Re: {{original subject}}".

1. Enter your message in the text editor. Use the toolbar to format text, such as bold or italic, or to add links, images, or tables.

1. (Optional) To attach a file, choose the paperclip icon in the toolbar, and then choose the file.

------
#### [ Agent workspace: Modern layout ]

**To compose a response**

1. Choose **Reply All**. The reply opens with the **To**, **Cc**, and **Subject** fields filled in from the incoming email.  
![A new reply in the Modern layout of the agent workspace, with the address and subject fields already filled in.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-compose-response-agent-workspace-modern.png)

1. (Optional) Edit the **Cc** field. You can't change the **To** field.

1. (Optional) Edit the **Subject** field. It starts as "Re: {{original subject}}".

1. Enter your message in the text editor. Use the toolbar to format text, such as bold or italic, or to add links, images, or tables.

1. (Optional) To attach a file, choose the paperclip icon in the toolbar, and then choose the file.

------

### Send a response
<a name="accept-emails-sending"></a>

**To send a response**

1. Review your message for accuracy and completeness.

1. Verify the **From** address. To use a different address, choose it from the **From** list. For more information, see [Select a From email address](agent-select-from-email.md).

1. Choose **Send**. Connect Customer sends the email to the customer.

Sending a response doesn't end the email contact. The contact stays active until you choose **Done**, so you can send more messages on the same contact.

### Use message templates
<a name="accept-emails-templates"></a>

If your administrator created message templates, choose one from the **Template** list in the reply area to insert its content. You can also insert quick responses. For more information, see [Search for quick responses to customers](search-qr-ccp.md).

## Email contact states
<a name="accept-emails-states"></a>

An email contact has three states:
+ Incoming: Connect Customer is offering you the email.
+ Connected: You accepted the email and are working on it.
+ Ended: You finished the email.

Email contacts don't have a hold state. To set an email aside, choose **Pause**. To continue, choose **Resume**. For more information, see [How agents pause and resume emails](concepts-pause-and-resume-emails.md#pause-emails-agent-experience).

------
#### [ CCP ]

![An email contact in the CCP, with the Pause button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-pause-resume-ccp-1.png)


![A paused email contact in the CCP, with the Resume button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-pause-resume-ccp-2.png)


------
#### [ Agent workspace: legacy layout ]

![An email contact in the legacy layout of the agent workspace, with the Pause button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-pause-resume-agent-workspace-original-1.png)


![A paused email contact in the legacy layout of the agent workspace, with the Resume button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-pause-resume-agent-workspace-original-2.png)


------
#### [ Agent workspace: Classic layout ]

![An email contact in the Classic layout of the agent workspace, with the Pause button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-pause-resume-agent-workspace-classic-1.png)


![A paused email contact in the Classic layout of the agent workspace, with the Resume button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-pause-resume-agent-workspace-classic-2.png)


------
#### [ Agent workspace: Modern layout ]

![An email contact in the Modern layout of the agent workspace, with the Pause button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-pause-resume-agent-workspace-modern-1.png)


![A paused email contact in the Modern layout of the agent workspace, with the Resume button marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-pause-resume-agent-workspace-modern-2.png)


------

## Manage email contacts
<a name="accept-emails-managing"></a>

### End an email contact
<a name="accept-emails-ending"></a>

**To end an email contact**

1. After you send your last response, choose **Done**. Connect Customer marks the email contact as complete.

1. Complete any after contact work (ACW) that your contact center requires.

Ending the contact doesn't stop the customer from writing again. If the customer replies after you end the contact, Connect Customer creates a new email contact and routes it like any new email.

### Handle multiple email contacts
<a name="accept-emails-multiple"></a>

You can work on more than one email at a time, up to the limit in your routing profile. To switch emails, choose one in your contact list.

**Topics**
+ [Overview](#accept-emails-overview)
+ [Receive and accept email contacts](#accept-emails-receiving)
+ [Email contact interface](#accept-emails-interface)
+ [Review email content](#accept-emails-reading)
+ [Respond to an email](#accept-emails-responding)
+ [Email contact states](#accept-emails-states)
+ [Manage email contacts](#accept-emails-managing)
+ [Select a From email address](agent-select-from-email.md)
+ [Forward email contacts to external email addresses](agent-forward-email.md)
+ [Automatically saving email drafts in the agent workspace](email-drafts.md)