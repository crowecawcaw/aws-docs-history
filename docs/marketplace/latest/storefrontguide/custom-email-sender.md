

# Custom email sender for storefront groups

You can send your buyers' invitation and password email messages under your own company name, From address and logo, instead of from AWS Marketplace Storefront. You set up a *sender*, verify its From address, and then choose it for a storefront group. A sender is a notification receiver whose **Custom email** is set to **Yes**. The console also says *custom sender*. A notification receiver is someone who gets the storefront's notifications, such as new orders. The receiver's **Custom email** setting is separate from the group's **Custom Email** checkbox. This page also covers the **Support email** shown in the footer of those email messages.

## Finding the page
<a name="custom-email-sender-finding-page"></a>

1. Open the storefront.

1. To set up senders or change the support address, go to **Checkout & Deployment** > **Notification receivers**. The **Support email** field is directly under it.

1. To choose a sender for a group, go to **Governance** > **Groups**, then choose **Add Group**, or open a group's menu and choose **Edit**. The **Custom Email** checkbox is in that dialog.

## Required roles
<a name="custom-email-sender-required-roles"></a>


| Your role | What you can do | 
| --- | --- | 
| Storefront Admin, or organization Owner or Admin | Everything on this page: set up, verify and remove senders, remove receivers, change the Support email, and choose a sender for a group | 
| Content Editor | Add or edit a receiver whose Custom email is No, and change any receiver's Owner name. The Groups tab shows an empty table and no message | 
| Viewer, Reporting Management | Nothing on this page. The Groups tab shows an empty table and no message | 

If you don't see the **Custom Email** checkbox in the group dialog, it isn't turned on for your organization.

## To set up a sender
<a name="custom-email-sender-set-up-sender"></a>

1. Open the storefront and go to **Checkout & Deployment**. Find **Notification receivers**.

1. Fill in **Owner name** and **Owner email**. The owner email is where you get the storefront's notifications. It is not the address your email messages come from.

1. Set **Custom email** to **Yes**.

1. Fill in **Company name**, the name buyers see in the From line, and **From Email**, the address buyers see. Use a From address whose mailbox you can read.

1. Under **Company logo**, choose **Upload image** (or **Replace** if a logo is already saved), pick a PNG or JPG, then choose **Upload**. Picking a file does not upload it. While it uploads you see "Uploading… *N*%", then "Checking your file… this can take a moment for large files." Wait until your logo shows in the field. AWS Marketplace Storefront checks each uploaded file before it uses the file. For more information about file checks, see [Secure file uploads](secure-file-uploads.md).

1. Choose **Add**, or **Update** if you are editing. The receiver is saved straight away, with no success message. You do not need the tab's **Save** button.

## To verify the From address
<a name="custom-email-sender-verify-from-address"></a>

1. Get the verification email sent to the From address:
   + For a new sender, saving does not send it. Choose the Edit (pencil) icon on the receiver's row, then choose **Resend verification**. You see "Owner verification is in Progress". That is expected.
   + If you changed the **From Email**, or set **Custom email** to **Yes** on an existing receiver, the email is sent when you choose **Update**.

1. In the From address mailbox, open the verification email and select the link. The link works for 24 hours.

1. Choose the Edit (pencil) icon on the receiver's row, then choose **Check Status**. You can also choose the warning icon on the row (**Check From Email verification status**).

1. When you see "Owner verified successfully" and the icon turns green (**Email verified**), the sender is ready.

If the email did not arrive, or the link has expired, choose **Resend verification** again. Each time, a new email is sent. If the address is already verified on another of your organization's storefronts, it is verified as soon as you save it.

## To choose a sender for a group
<a name="custom-email-sender-choose-sender-group"></a>

1. Go to **Governance** > **Groups**.

1. Choose **Add Group**, or open a group's menu and choose **Edit**. You must enter a **Name**, an **Admin Email**, and a **Description**. **Admin Email** is not the sender.

1. Tick **Custom Email**. If the storefront has no verified sender yet, the checkbox is greyed out and the dialog tells you to add and verify one first.

1. Under **Custom email address**, pick a sender. The list shows the From address of each of this storefront's verified senders.

1. Choose **Add Group** or **Save**. You see "Group created successfully" or "Group updated successfully".

To stop using a sender, edit the group, untick **Custom Email**, and save. The group goes back to AWS Marketplace Storefront.

### To check which sender a group is using
<a name="custom-email-sender-check-sender-group-using"></a>

The **Groups** table does not show senders. Open the group's menu, choose **Edit**, and look at **Custom Email**.


| What you see | Which sender the group uses | 
| --- | --- | 
| No Custom Email checkbox, or it is not ticked | AWS Marketplace Storefront | 
| Custom Email is ticked and an address is shown | That sender | 
| Custom Email is ticked but no address, or "No verified custom emails available...", is shown | AWS Marketplace Storefront, because the sender is no longer verified or its Custom email is No. Pick a verified sender or untick Custom Email before you save, or the save fails | 

### To move a buyer to another group
<a name="custom-email-sender-move-buyer-another-group"></a>

1. Go to **Governance** > **Users**.

1. Open the buyer's menu and choose **Edit**.

1. Change **Group** and choose **Save**.

## To change the support address in buyer email messages
<a name="custom-email-sender-change-support-address-buyer-emails"></a>

The footer of the 4 buyer email messages says "For any support related questions please reach out to" followed by a support address, by default <awsmp-storefront-support@amazon.com>. You do not need a custom sender to change it.

1. Go to **Checkout & Deployment**. The **Support email** field is directly under **Notification receivers**.

1. Enter an address, or empty the field to go back to the default.

1. Choose the tab's **Save** button. You see "Successfully updated storefront".

## Limits
<a name="custom-email-sender-limits"></a>


| Rule | Limit | 
| --- | --- | 
| Senders per group | One, or none, from this storefront's verified senders | 
| From addresses per organization | 25 different From addresses across all your storefronts. Each address counts once, and the limit is checked only when you add a new address, so you can always save other changes or remove a sender | 
| Company logo | Required. PNG or JPG, up to 10 MB and 40 megapixels. Resized to fit 400 × 300 px and sent as PNG | 
| Support email | Optional. One email address, with a dot in the part after the @, up to 254 characters, with no spaces or < > " ' characters | 
| Password resets and re-sent invitations | Up to 5 of each a minute | 
| Receivers on a deployed storefront | At least one. The delete icon is greyed out on the last receiver | 

## After you choose a sender for a group
<a name="custom-email-sender-happens-after-choose-sender-group"></a>

The buyer's email shows your company name and From address in the From line, and your logo at the top. The wording does not change. There is no separate Reply-To address, so replies go to your From address. Nothing on the storefront itself changes.

### Emails to your buyers
<a name="custom-email-sender-emails-buyers"></a>

These come from the sender of the buyer's group and show your **Company logo**.


| Email | Subject | Sent when | 
| --- | --- | --- | 
| Invitation | Storefront Invitation | You add a buyer (including approving an access request), or a buyer is approved automatically | 
| Re-sent invitation | Invitation to storefront | You choose Resend invitation for a buyer who has not yet accepted | 
| Password reset | Storefront User reset password | You choose Send Reset Password Link | 
| Forgot password | Storefront User reset password | The buyer asks to reset their password on the storefront | 
+ The sender is chosen when each email is sent, from the buyer's group at that moment. Moving a buyer changes only their future email messages.
+ An auto-approved buyer's invitation comes from the sender of the group they are placed in.
+ A buyer who is not in a group gets email messages from AWS Marketplace Storefront.

### Notifications to you
<a name="custom-email-sender-notifications"></a>

These go to your notification receivers.


| Email | Subject | Sent when | From | 
| --- | --- | --- | --- | 
| Access request | Storefront Access Request - storefront – buyer name | A buyer requests access | The sender of the group marked Default in the Groups table | 
| Auto-approved access | Auto-approved access to the storefront storefront – buyer name | A buyer is approved automatically | The sender of the Default group | 
| New order | New Order Received - ORDER-ID: order ID – buyer's company name | A buyer places an order | Depends on the receiver (see the following list) | 
| Contact request | New Contact Request - storefront | A buyer uses the storefront's contact form | Depends on the receiver (see the following list) | 

You cannot change which group is the default. Access notifications always show the AWS Marketplace Storefront logo. A copy of each auto-approved access notification and each contact request is also sent to an AWS Marketplace Storefront mailbox.

Order and contact notifications do not depend on groups. Each receiver gets them according to its own **Custom email** setting:
+ **No**: they come from AWS Marketplace Storefront.
+ **Yes** and verified: they come from that receiver's sender and show its **Company logo**.
+ **Yes** but not verified: that receiver gets no order or contact notifications at all. If every receiver is in this state, new orders and contact messages reach no one. Keep a receiver whose **Custom email** is **No** until your sender is verified.

Other order, offer, agreement and platform email messages still come from AWS Marketplace Storefront.

## After you change or remove a sender
<a name="custom-email-sender-happens-after-change-remove-sender"></a>


| Change | What happens to groups using this sender | What to do | 
| --- | --- | --- | 
| Change the Company logo or Company name | Nothing. Future email messages show the new logo or name. Email messages already sent keep the old logo | Nothing | 
| Change the From Email | They use AWS Marketplace Storefront until the new address is verified, then your sender again | Verify the new address | 
| Set Custom email to No | They use AWS Marketplace Storefront | Set it back to Yes, fill in Company name, From Email and Company logo again, and verify | 
| Change the Owner email | The sender is removed from those groups | Edit each group and choose the sender again | 
| Remove the receiver (the delete icon, a bin, on its row) | The receiver is removed straight away, with no confirmation, and the sender is removed from those groups. If no other receiver in your organization has this From address verified, you must verify it again when you add it back | Edit each group and choose another sender | 

## Messages you might see
<a name="custom-email-sender-messages-may-see"></a>


| What you see | What it means | What to do | 
| --- | --- | --- | 
| No verified custom emails available. Add a custom email under Checkout & Deployment → Notification receivers and verify it, then it will appear here. | This storefront has no verified sender | Set up and verify a sender | 
| Required field | A required field is empty | In the group dialog: fill in Name, Admin Email, Description, or pick an address or untick Custom Email. In the receiver form: fill in Owner name, Owner email and, when Custom email is Yes, Company name and From Email | 
| Add or Update is greyed out, with no message | The sender has no saved logo yet, and the Company logo has not finished uploading, or you picked a file but did not choose Upload | Upload the logo and wait until it shows in the field. When you replace a logo, Update stays available, and choosing it before the upload finishes keeps the old logo | 
| Name cannot be one of these values: Public \| Private | The group Name is Public or Private, in any mix of capitals | Choose a different Name | 
| email must be a valid email | The Admin Email in the group dialog is not a valid address | Correct the Admin Email | 
| A storefront group with the same name already exists. / A storefront group with the same name exists. | Another group on this storefront has that name | Choose a different Name | 
| Selected custom email is not a verified email for this storefront. | The chosen sender is not a verified sender of this storefront | Open the group again, fix the sender, and redo your changes | 
| {'reason': 'campaign\_locked'} | The console shows this exact text. This storefront is managed through a campaign, so its groups cannot be changed | Nothing on this storefront. You can still edit receivers and the Support email | 
| Pending verification - click Check Status to refresh | The From address is not verified yet | Select the link in the verification email, then choose Check Status | 
| Owner verification is in Progress | The From address is not verified yet. You also see this right after a successful Resend verification | Select the link, then choose Check Status. If the link has expired, resend and use the new link. If you still see this, this address cannot be used as your sender: use a different From address | 
| Owner verified successfully | The From address is verified | You can now choose this sender for a group | 
| Enter a valid email | The Owner email, From Email or Support email is not a valid address | Correct the address | 
| Failed to update storefront | The Support email, and the rest of the tab, was not saved | Try again | 
| Invalid storefront data: support\_email | The Support email has a ' character, no dot after the @, or over 254 characters | Use another address | 
| The sender email address for this notification receiver is not a valid email address. Enter a valid email address and try again. | The From Email was refused, on save or on Resend verification | Re-enter the From Email | 
| This organization has reached the maximum number of custom sender email addresses. Remove a custom sender you no longer use and try again. | Your organization has 25 From addresses | Remove a sender you no longer use | 
| The files extensions accepted are only: PNG, JPG, JPEG | The logo is not a PNG or JPG | Choose a PNG or JPG file | 
| File "file name" exceeds maximum size limit of 10MB | The logo is larger than 10 MB | Use a smaller file | 
| This image is W × H pixels, over the 40 megapixel limit. Upload a smaller image. | The logo has too many pixels, whatever its file size | Export it at smaller dimensions | 
| File "file name" is empty | The logo file has no content | Choose a file that is not empty | 
| "file name" looks like a type file rather than the image its extension claims. Check you picked the right file. | The file's content is not an image, whatever its name says | Choose the right PNG or JPG file | 
| Another upload is in progress here, in another tab or from an earlier visit. Discard it to upload a new file. | A logo upload started elsewhere has not finished | Choose Discard, then upload the logo again | 
| Upload failed | The logo did not upload | Choose Try again, then upload the logo again | 
| The upload was interrupted. Retry to continue from where it stopped. | The connection dropped during the logo upload | Retry | 
| This upload can't be finished. Discard it and upload the file again. | The logo upload cannot be resumed | Discard it and upload the file again | 
| Company logo must be an image uploaded to this storefront. | The logo did not come from this storefront's upload | Upload the logo again in the receiver form | 
| Cannot delete the last notification receiver from a deployed storefront. Please undeploy the storefront first. | This is the last receiver of a deployed storefront | Add another receiver first, or undeploy the storefront | 
| Invitation email sent | The invitation was sent again | Nothing | 
| Password reset email sent | The password reset email was sent | Nothing | 
| Operation Failed | The password reset email was not sent | Try again | 
| Cannot resend invitation to an already onboarded user | The buyer has already accepted their invitation | Choose Send Reset Password Link instead | 
| You don't have access to this storefront | Your role cannot make this change | Ask a Storefront Admin, or an organization Owner or Admin | 
| Too many requests. Please try again in N seconds. | Too many password resets or invitations in a minute. A second error, such as "Operation Failed", might also appear | Wait that long, then try again | 
| Failed to update notification receivers | Your changes were not saved, and the form has closed | Open the form again and re-enter the details | 
| Failed to delete notification receiver | The receiver was not removed | Try again | 
| Failed to verify owner | The status check did not complete | Choose Check Status again | 
| Failed to create group | The group was not saved, and the dialog closed without keeping your changes | Open the group again and redo your changes | 
| An internal error occurred. | Something went wrong on our side, for example while resending a verification email | Try again later | 

## How your data is protected
<a name="custom-email-sender-data-protected"></a>
+ A group can only use a sender from its own storefront.
+ A From address your organization verifies counts as verified on all of your organization's storefronts that use it. While your organization keeps it verified, another organization that adds the same address cannot send from it. Verify a new From address promptly after you add it.
+ Buyers see **Company name** as the sender's name and as the sign-off of order and contact notifications. It doesn't change the address that the email comes from.
+ AWS Marketplace Storefront checks new logos when you upload them. A logo has a public address so that email apps can load it. Anyone with the link can view it, so use only artwork you are happy to make public.
+ AWS Marketplace Storefront delivers the buyer email messages and notifications on this page to your buyers' and your own mail servers only over an encrypted connection. This doesn't apply to the verification email sent to your From address.

## Notes
<a name="custom-email-sender-notes"></a>
+ The status messages say "Owner", but they're about the From Email. "Owner verified successfully" means that your From address is verified. AWS Marketplace Storefront never verifies your Owner email.
+ After you select the verification link, the status can also update on its own. It updates the next time that you add or update a receiver, or when a buyer places an order or uses the contact form.
+ A logo uploaded some time ago might have a web address that shows your company name, Owner name, Owner email and the logo's original file name. Upload the logo again to get an address that shows none of these. The old address keeps working, because email messages you have already sent use it.
+ Cloning a storefront copies the support email, but not group senders. A storefront cloned into another organization keeps its receivers, but their senders start unverified. Some addresses can't be verified there. Change the **From Email** to an address that your organization owns, and then verify it.
+ You might not see the **Custom Email** checkbox, and saving a group might fail with "Selected custom email is not a verified email for this storefront." If so, the group still has an older sender stored. Verify that sender again, or set its **Custom email** back up, so you can save the group.
+ In the **Custom email address** list, each sender appears under its From address. If 2 receivers share a From address, you see 2 identical entries.
+ AWS Marketplace Storefront verifies only the single From address, not your whole domain. Your domain's email policy might reject mail that other services send for it. If so, ask your email administrator before you use an address on that domain. Otherwise, your buyers might not get these email messages.

## Related topics
<a name="custom-email-sender-related"></a>
+ [Creating and deploying storefronts](storefronts-creating-deploying.md)
+ [Storefront groups and auto-approval](storefronts-governance.md#groups-and-auto-approval)