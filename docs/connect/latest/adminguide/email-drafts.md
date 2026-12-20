

# Automatically saving email drafts in the agent workspace

If your connection drops or your browser closes or refreshes, you don't lose your work. When you return, Connect Customer restores the draft.

Draft auto-save is on by default in the Contact Control Panel (CCP) and agent workspace. You don't need to set anything up.

## How draft auto-save works
<a name="email-drafts-how-it-works"></a>

As you write an email, Connect Customer saves the draft every few seconds. After a save, the composer shows **Draft saved** with the time of the most recent save, such as **Draft saved: 3:22 PM**. The status appears at the bottom of the composer, between **Send** and **Discard**.

------
#### [ CCP ]

To save at any time, choose the options menu (the three-dot icon next to **Send**), and then choose **Save draft**.

![The email composer's options menu open in the CCP, with Save draft first and the Draft saved time next to Send.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-save-draft-ccp.png)


------
#### [ Agent workspace: legacy layout ]

To save at any time, choose the options menu (the three-dot icon next to **Send**), and then choose **Save draft**.

The following image shows the options menu open in the agent workspace email composer. The menu lists **Save draft** first, followed by **Number Pad**, **Create Task**, and **New Email**.

![The email composer's options menu open in the legacy layout of the agent workspace, with Save draft first and the Draft saved time next to Send.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-save-draft-agent-workspace-original.png)


------
#### [ Agent workspace: Classic layout ]

To save at any time, choose the options menu (the three-dot icon next to **Send**), and then choose **Save draft**.

The following image shows the options menu open in the agent workspace email composer. The menu lists **Save draft** first, followed by **Number Pad**, **Create Task**, and **New Email**.

![The email composer's options menu open in the Classic layout of the agent workspace, with Save draft first and the Draft saved time next to Send.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-save-draft-agent-workspace-classic.png)


------
#### [ Agent workspace: Modern layout ]

To save at any time, choose the save icon next to **Send**.

![The email composer in the Modern layout of the agent workspace, with the Save draft icon beside Send and the Draft saved time next to it.](https://docs.aws.amazon.com/connect/latest/adminguide/images/email-save-draft-agent-workspace-modern.png)


------

A draft saves the following:
+ The message body
+ The From, To, and Cc email addresses
+ The subject
+ References to any attachments that you added

You can add or remove CC recipients and attachments while you write, and the draft saves those changes.

If a save fails, for example because a CC address isn't valid, Connect Customer shows the message "Failed to save draft. Please try again." Correct the problem, and the draft saves on the next attempt.

## Recover a draft
<a name="email-drafts-recovering"></a>

When you reopen an email contact that has a saved draft, Connect Customer loads the draft into the email composer. You can keep editing the draft or discard it.

Draft recovery works as follows:
+ Drafts survive across sessions, including after you sign out and sign back in.
+ A draft belongs to one email contact. Connect Customer doesn't reuse it on other contacts.
+ Connect Customer keeps only the most recent draft for a contact. Each save replaces the previous draft.
+ Only you can open the drafts that you create.

## Discard a draft
<a name="email-drafts-discarding"></a>

To delete a draft, choose **Discard**. Connect Customer deletes the saved draft.

## Draft expiry and retention
<a name="email-drafts-expiry"></a>

Drafts expire after 14 days, the same as outbound emails. If you don't send or discard a draft within 14 days, Connect Customer closes it and deletes the saved draft. Your administrator can extend the expiry period with the [UpdateContact](https://docs.aws.amazon.com/connect/latest/APIReference/API_UpdateContact.html) API.

## Considerations
<a name="email-drafts-considerations"></a>

Draft auto-save isn't available in custom agent desktops built on the Connect Customer Streams API.