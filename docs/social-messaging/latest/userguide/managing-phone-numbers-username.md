

# Managing a phone number's WhatsApp username in AWS End User Messaging Social

A business username is a unique, searchable name that identifies one of your WhatsApp business phone numbers. WhatsApp users can use the username to find your business without needing your phone number. A phone number can have only one username at a time, and no two WhatsApp phone numbers can have the same username. Adopting a business username does not hide your business phone number in WhatsApp. Usernames are optional, and Meta controls when and how they are visible to WhatsApp users. For more information about business usernames, see [Business usernames](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids#business-usernames) on the Meta for Developers website.

Before you can manage usernames in AWS End User Messaging Social, your AWS account must accept the WhatsApp username agreement. Your username changes are passed through to Meta, and AWS End User Messaging Social does not store your username.

The username section applies to each phone number. If you have more than one phone number, you can give each one a different username.

## Prerequisites
<a name="managing-phone-numbers-username-prereqs"></a>

Before you set a username, make sure of the following:
+ The phone number is linked to your WhatsApp Business Account (WABA) and registered. For more information, see [Add a phone number to a WhatsApp Business Account (WABA)](managing-phone-numbers-add.md).
+ Your account has [accepted the WhatsApp username agreement](#managing-phone-numbers-username-agreement).
+ Your business portfolio meets Meta's eligibility requirements for usernames. Meta determines eligibility, including the messaging limit your business portfolio must have. For more information, see the [WhatsApp documentation](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids#adopt-or-change-a-business-username) on the Meta for Developers website.
+ If a Facebook Page or Instagram account already uses the username that you want, link your phone number to that Facebook Page or Instagram account first. For more information, see [Add a phone number to a Facebook Page or Instagram account](https://www.facebook.com/business/help/4631406400243963) on the Facebook website.
+ The phone number is not also in use with the WhatsApp Business app. Meta requires you to manage the username of such a phone number in the WhatsApp Business app.

## Accepting the WhatsApp username agreement
<a name="managing-phone-numbers-username-agreement"></a>

The username operations return an `AccessDeniedException` until your AWS account accepts the `WhatsAppUsernameBeta` agreement. You accept the agreement for your account, and it applies to every phone number in the account.

------
#### [ Console ]

1. Open the [AWS End User Messaging console](https://console.aws.amazon.com/end-user-messaging/home), and choose **Agreements**.

1. In the **Agreements** list, select the **WhatsAppUsernameBeta** agreement, and then choose **Accept**.

1. Read the terms. Then select **I have read and agree to the terms of WhatsAppUsernameBeta** and choose **Accept**.

If you try to set a username before you accept, the console shows an error with the link **Review the agreement**. Choose the link to go to the agreement. You can withdraw your acceptance later. You manage an acceptance in the Region where you accepted it.

------
#### [ AWS CLI ]

Use the `CreateAgreementAcceptance` operation. The following example accepts the agreement.

```bsh
aws endusermessaging create-agreement-acceptance --agreement-name WhatsAppUsernameBeta
```

For more information about the operation, see [CreateAgreementAcceptance](https://docs.aws.amazon.com/end-user-messaging/latest/APIReference/API_CreateAgreementAcceptance.html) in the *AWS End User Messaging API Reference*.

------

## Viewing a phone number's username
<a name="managing-phone-numbers-username-view"></a>

A phone number's username and its status are part of the phone number's details.

------
#### [ Console ]

1. Open the AWS End User Messaging Social console at [https://console.aws.amazon.com/social-messaging/](https://console.aws.amazon.com/social-messaging/).

1. Choose **Phone numbers**, and then choose a phone number.

1. In the **Username** section, the **Username** and **Status** fields show the current username and its status. If the phone number has no username, both fields show a hyphen (-).

------
#### [ AWS CLI ]

Use the `GetLinkedWhatsAppBusinessAccountPhoneNumber` operation. The `username` and `usernameStatus` fields are in the phone number details of the response. Both fields are omitted when the phone number has no username.

```bsh
aws socialmessaging get-linked-whatsapp-business-account-phone-number --id phone-number-id-01234567890123456789012345678901
```

In the preceding example, `phone-number-id-01234567890123456789012345678901` is an example phone number ID. Use the ID of your phone number. To find the ID, see [View a phone number's ID in AWS End User Messaging Social](managing-phone-numbers-id.md).

------

## Setting or changing a phone number's username
<a name="managing-phone-numbers-username-set"></a>

Set a username so that WhatsApp users can find your business phone number by name. You can change the username at any time. A username must be 3 to 35 characters long and can contain only letters, numbers, periods (.), and underscores (\_). Meta enforces its own username rules, so Meta might reject a username even if it meets these rules. For more information about the complete list of username rules, see [Business usernames](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids#business-usernames) on the Meta for Developers website.

Meta can also suggest usernames that it has reserved for your business portfolio. A reserved suggestion is more likely to be approved.

------
#### [ Console ]

1. Open the AWS End User Messaging Social console at [https://console.aws.amazon.com/social-messaging/](https://console.aws.amazon.com/social-messaging/).

1. Choose **Phone numbers**, and then choose a phone number.

1. In the **Username** section, choose **Set username**. If the phone number already has a username, choose **Change username**.

1. Enter a username, or choose one of the names under **Suggestions from Meta**.

1. Choose **Save**.

   If the username is already in use on another phone number in your business portfolio, the console asks whether to transfer it. Choose **Transfer to this number** to move the username to this phone number. The other phone number loses the username.

------
#### [ AWS CLI ]

1. (Optional) To list the usernames that Meta reserved for your business portfolio, use the `ListWhatsAppUsernameSuggestions` operation.

   ```bsh
   aws socialmessaging list-whatsapp-username-suggestions --origination-phone-number-id phone-number-id-01234567890123456789012345678901
   ```

1. To set or change the username, use the `UpdateWhatsAppUsername` operation.

   ```bsh
   aws socialmessaging update-whatsapp-username --origination-phone-number-id phone-number-id-01234567890123456789012345678901 --username examplecorp
   ```

   The response contains the `status` of the username.

1. If another phone number in your business portfolio already uses the username, the request fails. To move the username to this phone number and remove it from the other phone number, add `--transfer-action force_transfer`. The default value is `none`.

   ```bsh
   aws socialmessaging update-whatsapp-username --origination-phone-number-id phone-number-id-01234567890123456789012345678901 --username examplecorp --transfer-action force_transfer
   ```

In the preceding examples, `phone-number-id-01234567890123456789012345678901` is an example phone number ID and `examplecorp` is an example username. Use your own phone number ID and username.

------

Meta limits how often you can change the username of a phone number. If you exceed the limit, the request fails. For the current limits, see the [WhatsApp documentation](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids#username-change-limit) on the Meta for Developers website.

## Username status values
<a name="managing-phone-numbers-username-status"></a>

Meta determines the status of a username. The status is returned in the `status` and `usernameStatus` fields, and the console shows it in the **Status** field.
+ **Approved** – Meta approved the username, and it is visible to WhatsApp users.
+ **Reserved** – Meta reserved the username for your business phone number, but it is not yet visible to WhatsApp users. It becomes visible when Meta makes usernames available to WhatsApp users.

For more information about business-scoped user IDs, see [Business-scoped user IDs](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids) on the Meta for Developers website.

## Removing a phone number's username
<a name="managing-phone-numbers-username-remove"></a>

This topic shows how to remove the username of a phone number in the console or with the AWS CLI. When you remove a username, WhatsApp users can no longer find the phone number by that username. Other businesses can then claim the username.

------
#### [ Console ]

1. Open the AWS End User Messaging Social console at [https://console.aws.amazon.com/social-messaging/](https://console.aws.amazon.com/social-messaging/).

1. Choose **Phone numbers**, and then choose a phone number.

1. In the **Username** section, choose **Remove username**.

1. In the **Remove username?** dialog box, choose **Remove username**.

------
#### [ AWS CLI ]

Use the `DeleteWhatsAppUsername` operation.

```bsh
aws socialmessaging delete-whatsapp-username --origination-phone-number-id phone-number-id-01234567890123456789012345678901
```

In the preceding example, `phone-number-id-01234567890123456789012345678901` is an example phone number ID. Use the ID of your phone number.

------

## Permissions required to manage usernames
<a name="managing-phone-numbers-username-permissions"></a>

To manage usernames, your IAM identity needs permission for the following actions.

**AWS End User Messaging Social actions**
+ `social-messaging:GetLinkedWhatsAppBusinessAccountPhoneNumber` – View a phone number's username and status.
+ `social-messaging:ListWhatsAppUsernameSuggestions` – List the usernames that Meta suggested.
+ `social-messaging:UpdateWhatsAppUsername` – Set or change a username.
+ `social-messaging:DeleteWhatsAppUsername` – Remove a username.

**AWS End User Messaging actions for the agreement**
+ `end-user-messaging:ListAgreements` and `end-user-messaging:GetAgreement` – Review the agreement.
+ `end-user-messaging:CreateAgreementAcceptance` – Accept the agreement.
+ `end-user-messaging:GetAgreementAcceptance` and `end-user-messaging:ListAgreementAcceptances` – View your acceptance.
+ `end-user-messaging:UpdateAgreementAcceptance` and `end-user-messaging:DeleteAgreementAcceptance` – Change or remove your acceptance.

For more information about the complete list of actions, see the Service Authorization Reference.

## Troubleshooting username errors
<a name="managing-phone-numbers-username-troubleshoot"></a>
+ `AccessDeniedException` – Your AWS account has not accepted the WhatsApp username agreement. See [Accepting the WhatsApp username agreement](#managing-phone-numbers-username-agreement).
+ `ResourceNotFoundException` – The phone number ID does not exist in your AWS account.
+ `InvalidParametersException` – The request failed validation, or Meta rejected it. For example, the username does not follow the format rules, is not available, is in use on another phone number, or your business portfolio is not eligible. AWS End User Messaging Social returns the explanation that Meta provides in the error message. For more information about Meta error codes, see [Adopt or change a business username](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-scoped-user-ids#adopt-or-change-a-business-username) on the Meta for Developers website.
+ `ThrottledRequestException` – Meta throttled the request, or the phone number reached Meta's limit on username changes. Wait, and then try again.
+ `DependencyException` – AWS End User Messaging Social could not complete the request with Meta, or could not verify your agreement acceptance. Try again.
+ `InternalServiceException` – An unexpected error occurred. Try again. If the error continues, contact AWS Support.

The username that you enter is not recorded in CloudTrail event data.