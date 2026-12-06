

# Austria sender ID registration in AWS End User Messaging SMS

All alphanumeric sender IDs used to send SMS messages to Austrian mobile numbers (\+43) must be registered with the RTR (Rundfunk und Telekom Regulierungs-GmbH), the Austrian telecommunications regulator. Starting October 1, 2026, unregistered alphanumeric sender IDs will be blocked by Austrian mobile operators and will not deliver messages to Austrian recipients.

Dedicated phone numbers (local long codes or short codes) are not affected by this regulation and do not require registration.

**Sender ID requirements**

Austria sender IDs must comply with the following rules:
+ Minimum 3 characters, maximum 11 characters
+ Permitted characters: A-Z, a-z, 0-9, space, \+, -, \_, &
+ German umlauts (ä, ö, ü, ß) are not permitted
+ Cannot begin with a plus sign (\+)
+ Cannot have leading or trailing spaces
+ Cannot resemble a phone number
+ Generic terms are not permitted (for example: doctor, pharmacy, OTP, SMS info)
+ Case-sensitive — registering "MyBrand" does not cover "MYBRAND"

**How to register your sender ID for Austria**

1. Open the AWS End User Messaging SMS console at [https://console.aws.amazon.com/sms-voice/](https://console.aws.amazon.com/sms-voice/).

1. In the navigation pane, under **Registrations**, choose **Create registration**.
**Note**  
If you already created a registration when requesting the origination identity, use that existing registration form.

   For **Registration form name**, enter a friendly name.

   Choose **Next**.

1. In the **Sender ID info** section, enter the following:
   + For **Sender ID**, enter the sender ID to register. The sender ID must be between 3 and 11 characters, using only permitted characters (A-Z, a-z, 0-9, space, \+, -, \_, &). No German umlauts are allowed. The value is case-sensitive — register the exact casing you intend to use when sending messages.
   + For **Sender ID description**, provide a description of how this sender ID relates to your company. If the connection between your sender ID and your company name is not obvious, upload proof such as a trademark certificate in the **Proof of sender ID connection** field.

   Choose **Next**.

1. In the **Company info** section, enter the following:
   + For **Company name**, enter your company name as officially registered.
   + For **Company address**, enter your company's registered address including postal code.
   + For **Contact email**, enter the email address for communications about this registration.

   Choose **Next**.

1. In the **Proof of sender ID connection** section:
   + If your sender ID does not obviously match your company name, upload supporting documentation such as a trademark certificate that demonstrates your right to use the sender ID.

   Choose **Next**.

1. In the **Letter of authorization** section:
   + Download, complete, and attach the [letter of authorization](/sms-voice/latest/userguide/samples/Austria_SenderId_LetterOfAuthorization.zip). Valid upload file types are PDF, PNG, and JPEG with a maximum file size of 500KB.

   Choose **Next**.

1. In **Messaging Use Case**, do the following:
   + For **Use case category**, choose the category that best describes your messaging use case.
   + For **Use case description**, provide additional context about how you will use this sender ID.

   Choose **Next**.

1. In **Message samples**, do the following:
   + For **Message Sample 1**, enter an example SMS message body that will be sent to your end users.
   + For **Message Sample 2 – optional** and **Message Sample 3 – optional**, enter additional example messages if needed.

   Choose **Next**.

1. On the **Review and submit** page, verify the information you are about to submit is correct. To make updates, choose **Edit** next to the section.

1. Choose **Submit registration**.

**Common denial reasons**

If your registration is denied, the AWS End User Messaging SMS console shows a denial reason on the registration. The following are the most common reasons Austria registrations are denied and what to do about each one.

Sender ID invalid  
The console shows the denial reason **Sender ID invalid** (`SENDER_ID_INVALID`): "The sender ID you provided is not valid for this country."  
This means RTR rejected or deleted your sender ID registration. RTR does not share the reason with AWS. It sends the reason only to the brand owner, at the contact email address provided in the registration.  
**What to do:** Check the inbox for the contact email address on the registration for a message from RTR. If there is no message, contact RTR at `sms_regulierung@rtr.at` to get the reason. The reason usually concerns the supporting documents. Fix the issue that RTR names, then create a new version of the registration and resubmit it.

Letter of authorization invalid  
The console shows the denial reason for an invalid letter of authorization (`LETTER_OF_AUTHORIZATION_INVALID`).  
This happens when your letter of authorization does not use the official Austria template that you can download on this page ([letter of authorization](/sms-voice/latest/userguide/samples/Austria_SenderId_LetterOfAuthorization.zip)), you did not complete every field (you left sample placeholder values in), or it does not match the sender ID or company on the registration.  
**What to do:** Download the template from this page, complete every field for the actual sender ID owner, and sign it. Upload the completed template in the **Letter of authorization** field, then resubmit.

Missing required document  
The console shows the denial reason for a missing conditional field (`MISSING_CONDITIONAL_FIELD`).  
This means you did not attach the letter of authorization or the proof of sender ID connection.  
**What to do:** Attach both the letter of authorization and the proof of sender ID connection, then resubmit.

A denied registration can be updated and resubmitted as a new version by following the directions in [Edit a registration in AWS End User Messaging SMS](registrations-edit.md).

**Frequently asked questions**

What happens if I send messages with an unregistered sender ID after October 1, 2026?  
Messages sent using an unregistered alphanumeric sender ID will be blocked by Austrian mobile operators and will not be delivered.

Can I update my registration details after submitting?  
No. Once a registration is submitted, the associated information cannot be amended. You must create a new registration and wait for the 14-day activation period to complete.

Can I re-register a deleted sender ID?  
Yes, but you must wait 30 days after deletion before you can re-register the same sender ID.

Are dedicated phone numbers affected by this regulation?  
No. Dedicated phone numbers (local long codes, short codes) are not affected and do not require registration.

Is my sender ID case-sensitive?  
Yes. Austria sender ID registrations are case-sensitive. If you register "MyBrand", messages sent as "MYBRAND" or "mybrand" are treated as different sender IDs and will be blocked if not separately registered.