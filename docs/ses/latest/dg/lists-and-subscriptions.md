

# Managing your recipients in Amazon SES

If you send a newsletter or other email to a list of subscribers, the list keeps changing. People sign up and choose what they want to receive. Later, some of them unsubscribe, and some addresses stop working.

Managing your recipients means keeping the list up to date as these changes happen, so that you send each email only to the people who asked for it. Amazon SES provides a feature for each of these tasks. The following sections describe when to use each feature and where to find the steps.

## Store your contacts and their topics
<a name="recipients-contacts"></a>

A contact list stores the people who you send to, called contacts, and the topics that each contact subscribed to. A topic is one kind of email that you send. For example, if you send a weekly newsletter and product announcements, you create two topics. A contact who wants only the newsletter subscribes to that topic only. Before you send the newsletter, you retrieve the contacts who subscribed to it.

For instructions on creating a contact list and adding, importing, or searching contacts, see [Managing contact lists and topics](sending-email-list-management.md).

When you send transactional email, such as receipts, you can automatically add each recipient to your contact list. For more information, see [List management walkthrough with examples](sending-email-list-management.md#configuring-list-management-list-contacts).

## Let recipients unsubscribe
<a name="recipients-unsubscribe"></a>

A contact who wanted product announcements last year might not want them now. If the email has no way to unsubscribe, the contact's other option is to report it as spam.

Subscription management works with your contact list. Name the contact list and a topic in a send request to add `List-Unsubscribe` headers to the email. The unsubscribe link appears where you place it in the body. SES records each unsubscribe request in the contact list, and it doesn't send that topic to the contact again. A contact who unsubscribes from product announcements still receives the newsletter.

Subscription management also supports the one-click unsubscribe that many email providers require from bulk senders. To add unsubscribe links to your email, see [Using subscription management](sending-email-subscription-management.md).

## Check addresses before you send
<a name="recipients-validation"></a>

A person can mistype an address on a sign-up form. If no mailbox exists at the mistyped address, the email that you send to it bounces.

Email Validation checks whether an address can receive email before you send to it. It checks the syntax of the address, the DNS records of the domain, and whether the mailbox exists. You can check an address at the moment that you collect it, so that a mistyped address never enters your contact list. You can also check every recipient when you send, and send only to the recipients that meet the threshold that you choose. To use either method, see [Email Validation](email-validation.md).

You can also validate addresses when you import contacts. For more information, see [Validating addresses when you import contacts](sending-email-list-management.md#configuring-list-management-import-validation).

## Stop sending to addresses that bounce or complain
<a name="recipients-suppression"></a>

After you send, some email still bounces and some recipients complain. A *suppression list* contains addresses that SES doesn't send to. By default, when an email results in a hard bounce or a complaint, SES adds the address to your account-level suppression list. If you send to that address again, SES accepts the message but doesn't send it. You can also add and remove addresses yourself.

If a recipient tells you that your email didn't arrive, check whether the address is on your account-level suppression list. If you send email on behalf of multiple tenants, each tenant can have its own suppression list. To learn how the suppression lists differ and how to manage each one, see [Suppression lists](suppression-lists.md).