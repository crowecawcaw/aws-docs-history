

# Messaging WhatsApp users who have a username in AWS End User Messaging Social

WhatsApp users can adopt a username. When a user adopts a username, Meta might not include the user's phone number in the messages and events that you receive. Instead, Meta identifies the user with a business-scoped user ID (BSUID). A BSUID identifies a WhatsApp user for a specific business portfolio, and it is included in your webhooks whether or not the user adopted a username. Because you cannot control whether your customers adopt usernames, make sure that your applications can handle both phone numbers and BSUIDs.

AWS End User Messaging Social passes the webhook content from Meta through to your event destination. For the definitions of the fields and the rules that apply to BSUIDs, see [Business-scoped user IDs](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids) on the Meta for Developers website. This topic describes how they apply when you use AWS End User Messaging Social.

## Understanding the BSUID format
<a name="receive-message-bsuid-format"></a>
+ A BSUID begins with the two-letter ISO 3166 country code of the user, followed by a period and up to 128 alphanumeric characters. For example, `US.13491208655302741918`.
+ A parent BSUID includes `ENT` between the country code and the identifier. For example, `US.ENT.11815799212886844830`. Parent BSUIDs are available only if Meta enrolls your business portfolios. For more information, see [Parent business-scoped user IDs](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids#parent-business-scoped-user-ids) on the Meta for Developers website.
+ Use the entire value, including the country code and the period. Meta rejects a BSUID that is shortened or changed.
+ Meta generates a new BSUID if the user changes their phone number. Meta reports the change in a system message that contains the previous and new identifiers.

## Receiving messages from users who have a username
<a name="receive-message-bsuid-receive"></a>

In the events that AWS End User Messaging Social sends to your event destination, look for the following fields in the WhatsApp webhook content.
+ `user_id` – The user's BSUID, in the `contacts` block of an incoming message. Meta includes it whether or not the user adopted a username. Messages can also carry `from_user_id`.
+ `username` – The user's username, in the `profile` object of the `contacts` block. Meta includes it only if the user adopted a username.
+ `wa_id` and `from` – The user's phone number. If the user adopted a username, Meta might omit these fields.
+ `recipient_user_id` – The user's BSUID, in the `statuses` block of a message status event.
+ `parent_user_id` – The user's parent BSUID, if Meta enrolled your business portfolios in parent BSUIDs.

Store the BSUID with each customer record, and use it to match messages when the phone number is missing. For the complete list of fields and example payloads, see [Messages webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids#messages-webhooks) on the Meta for Developers website.

## Sending a message to a BSUID
<a name="receive-message-bsuid-send"></a>

To send a message to a user when you do not know their phone number, put the user's BSUID in the `recipient` field of the message instead of the `to` field. AWS End User Messaging Social checks that the value is a valid BSUID format. If you specify both `to` and `recipient`, Meta uses `to`.

```bsh
aws socialmessaging send-whatsapp-message \
    --message '{"messaging_product":"whatsapp","recipient_type":"individual","recipient":"US.13491208655302741918","type":"text","text":{"body":"Your order has shipped."}}' \
    --origination-phone-number-id phone-number-id-01234567890123456789012345678901 \
    --meta-api-version v23.0 \
    --cli-binary-format raw-in-base64-out
```

In the preceding example, `US.13491208655302741918` is an example BSUID and `phone-number-id-01234567890123456789012345678901` is an example phone number ID. Use the BSUID from the user's webhook, your own message text, and the ID of your phone number. The `--cli-binary-format raw-in-base64-out` option is required for version 2 of the AWS CLI.

A BSUID is scoped to your business portfolio. A phone number in a different business portfolio cannot message the same BSUID. Meta does not support BSUIDs for one-tap, zero-tap, and copy code authentication templates, which require the user's phone number. For more information, see [Business-scoped user ID](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids#business-scoped-user-id) on the Meta for Developers website.

AWS End User Messaging Social also uses the country code in the BSUID to check the destination country when it applies country restrictions to your messages.