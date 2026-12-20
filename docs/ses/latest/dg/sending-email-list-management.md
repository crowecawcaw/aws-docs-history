

# Managing contact lists and topics

With Amazon SES list management, you manage your own mailing lists, known as contact lists, so that you send each topic only to the contacts who want it. A *contact list* stores your contacts and the topics that they subscribe to. A *contact* is a person who receives your email. A *topic* is an interest group, theme, or label within a list. Lists can have multiple topics.

To retrieve the contacts who subscribed to a topic, use the [ListContacts](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_ListContacts.html) operation in the SES API v2. You can then send email to them with the [SendEmail](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_SendEmail.html) operation.

For information about subscription management, see [Using subscription management](sending-email-subscription-management.md).

## List management overview
<a name="list-management-overview"></a>

You should consider the following factors when you use list management:
+ You can specify list topics while creating the list.
+ Only one contact list is allowed per AWS account.
+ A list can have a maximum of 20 topics.
+ You can update an existing contact list, including adding new topics to the list, adding or deleting contacts from a list, and updating contact preferences for a list or topic.
+ You can update topic metadata, such as the topic display name or description.
+ You can get a list of contacts in a contact list, contacts subscribed to a topic, contacts unsubscribed from a topic, and contacts unsubscribed from all topics in the list.
+ You can import your existing contact lists to SES using the [CreateImportJob](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateImportJob.html) API.
+ SES will issue a bounce event for a message that is sent to an unsubscribed contact on your contact list. For more information, see [Using subscription management](sending-email-subscription-management.md).
+ Each contact can have associated attributes which you can use to store information about that contact.
+ You can validate addresses when you import contacts, and you can search contacts by email address, topic, or attribute.
+ To keep track of who you recently sent to, you can automatically add the recipients of transactional email that you send to your list. For more information, see [List management walkthrough with examples](#configuring-list-management-list-contacts).

## Configuring list management
<a name="configuring-list-management"></a>

You can use the following operations to configure list management capabilities. For the full list of contact list and contact operations, see the [Amazon SES API v2 Reference](https://docs.aws.amazon.com/ses/latest/APIReference-V2/Welcome.html).

### Creating a contact list
<a name="configuring-list-management-create-contact-list"></a>

To create a contact list, use the [CreateContactList](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateContactList.html) operation in the SES API v2. The following procedure uses the AWS Command Line Interface (AWS CLI). To install and configure the AWS CLI, see the [AWS Command Line Interface User Guide](https://docs.aws.amazon.com/cli/latest/userguide/).

**To create a contact list by using the AWS CLI**
+ At the command line, enter the following command:

  ```
  aws sesv2 create-contact-list --cli-input-json file://{{CONTACT-LIST-JSON}}
  ```

  In the preceding command, replace {{CONTACT-LIST-JSON}} with the path to your JSON file for your [CreateContactList](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateContactList.html) request.

  An example `CreateContactList` input JSON file for the request is as follows:

  ```json
  {
      "ContactListName": "ExampleContactListName",
      "Description": "Creating a contact list example",
      "Topics": [
       {
           "TopicName": "Sports",
           "DisplayName": "Sports Newsletter",
           "Description": "Sign up for our free newsletter to receive updates on all sports.",
           "DefaultSubscriptionStatus": "OPT_OUT",
           "SubscriptionManagement": "ENABLED"
       },
       {
           "TopicName": "Cycling",
           "DisplayName": "Cycling newsletter",
           "Description": "Never miss a cycling update by subscribing to our newsletter.",
           "DefaultSubscriptionStatus": "OPT_IN"
       },
       {
           "TopicName": "NewProducts",
           "DisplayName": "New products",
           "Description": "Hear about new products by subscribing to this mailing list.",
           "DefaultSubscriptionStatus": "OPT_IN"
       },
       {
           "TopicName": "DailyUpdates",
           "DisplayName": "Daily updates",
           "Description": "Start your day with sport updates, Monday through Friday.",
           "DefaultSubscriptionStatus": "OPT_OUT"
       },
       {
           "TopicName": "Receipts",
           "DisplayName": "Receipts",
           "Description": "People who received a receipt or account notification.",
           "DefaultSubscriptionStatus": "OPT_OUT",
           "SubscriptionManagement": "DISABLED"
       }
      ]
  }
  ```

  SES adds unsubscribe links to email that you send with a topic whose `SubscriptionManagement` is `ENABLED`. For more information, see [Using subscription management](sending-email-subscription-management.md).

### Creating a contact
<a name="configuring-list-management-create-contact"></a>

To create a contact, use the [CreateContact](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateContact.html) operation in the SES API v2. The following procedure uses the AWS CLI. To install and configure the AWS CLI, see the [AWS Command Line Interface User Guide](https://docs.aws.amazon.com/cli/latest/userguide/).

SES keeps the address exactly the way that you provide it, including any plus tag. For example, `bob+news@example.com` and `bob@example.com` are different contacts.

**To create a contact by using the AWS CLI**
+ At the command line, enter the following AWS CLI command:

  ```
  aws sesv2 create-contact --cli-input-json file://{{CONTACT-JSON}}
  ```

  In the preceding command, replace {{CONTACT-JSON}} with the path to your JSON file for your [CreateContact](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateContact.html) request.

  An example `CreateContact` input JSON file for the request is as follows:

  ```json
  {
      "ContactListName": "ExampleContactListName",
      "EmailAddress": "john.doe@example.com",
      "UnsubscribeAll": false,
      "TopicPreferences": [
          {
              "TopicName": "Sports",
              "SubscriptionStatus": "OPT_IN"
          }
      ],
      "AttributesData": "{\"Name\": \"John\", \"Location\": \"Seattle\"}"
  }
  ```

  `UnsubscribeAll` specifies whether the contact unsubscribed from all topics. In the preceding example, the value is `false`. You can still send transactional email to a contact whose `UnsubscribeAll` is `true`. To do this, send with `ListManagementOptions` that name a topic whose `SubscriptionManagement` is `DISABLED`.

  `TopicPreferences` includes information about the contact's subscription status to topics. In the preceding example, the contact opted in to the *Sports* topic and receives all email that you send to that topic.

  The `AttributesData` is a JSON field where you can put any metadata about your contact. It must be a valid JSON object.

### Bulk importing contacts to your contact list
<a name="configuring-list-management-bulk-import"></a>

To add many contacts at once, upload them to an Amazon S3 object, and then use the [CreateImportJob](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateImportJob.html) operation in the SES API v2.

You must create a contact list before you import contacts.

To add contacts in bulk to your contact list, complete the following steps.
+ Upload your contacts file to an Amazon S3 bucket in either CSV or JSON format.

  The following rules apply to CSV files.

  The first line of the file must be a header line.

  The `topicPreferences` object needs to be flattened for the CSV format. Every topic in the `topicPreferences` will have a separate header field.

  CSV format example for adding contacts in bulk to a contact list:

  ```
  emailAddress,unsubscribeAll,attributesData,topicPreferences.Sports,topicPreferences.Cycling
  john.doe@example.com,false,{"Name": "John"},OPT_IN,OPT_OUT
  jane.doe@example.com,true,,OPT_OUT,OPT_OUT
  ```

  The following rules apply to JSON files.

  Only newline-delimited JSON files are supported. In this format, each line is a complete JSON object that contains one contact's information.

  JSON format example for adding contacts in bulk to a contact list:

  ```json
  {"emailAddress": "john.doe@example.com", "unsubscribeAll": false, "attributesData": "{\"Name\":\"John\"}", "topicPreferences": [{"topicName": "Sports", "subscriptionStatus": "OPT_IN"}, {"topicName": "Cycling", "subscriptionStatus": "OPT_OUT"}]}
  {"emailAddress": "jane.doe@example.com", "unsubscribeAll": true, "topicPreferences": [{"topicName": "Sports", "subscriptionStatus": "OPT_OUT"}, {"topicName": "Cycling", "subscriptionStatus": "OPT_OUT"}]}
  ```

  In the preceding examples, replace {{john.doe@example.com}} and {{jane.doe@example.com}} with the email addresses you want to add to the contact list. Replace the `attributesData` values with the values specific to the contact. Additionally, replace {{Sports}} and {{Cycling}} with the `topicName` that applies to your contact. The acceptable `topicPreferences` are `OPT_IN` and `OPT_OUT`.

  The following table lists the attributes that you can use in a CSV or JSON file.


<table>
<thead>
  <tr><th>Attribute</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><td><code>emailAddress</code></td><td>The contact's email address. This is a mandatory field.</td></tr>
  <tr><td><code>unsubscribeAll</code></td><td>Specifies whether the contact is unsubscribed from all contact list topics.</td></tr>
  <tr><td><code>topicPreferences</code></td><td>The contact's preferences for being opted-in to or opted-out of topics.</td></tr>
  <tr><td><code>attributesData</code></td><td>The attribute data attached to a contact.</td></tr>
</tbody>
</table>

+ Give SES permission to read the Amazon S3 object.

  When applied to an Amazon S3 bucket, the following policy gives SES permission to read that bucket. For more information about attaching policies to Amazon S3 buckets, see [Using Bucket Policies and User Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-iam-policies.html) in the *Amazon Simple Storage Service User Guide*.
+ Give SES permission to use your AWS KMS key.

  If the Amazon S3 object is encrypted with an AWS KMS key, you need to give Amazon SES permission to use the KMS key. SES can only attain permission from a customer managed key, not a default KMS key. You must give SES permission to use the customer managed key by adding a statement to the key's policy.

  Paste the following policy statement into the key policy to permit SES to use your customer managed key.

  ```json
  {
     "Sid": "AllowSESToDecrypt", 
     "Effect": "Allow",
     "Principal": {
         "Service":"ses.amazonaws.com"
     },
     "Action": [
         "kms:Decrypt"
     ],
     "Resource": "*"
  }
  ```
+ Use the [CreateImportJob](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateImportJob.html) operation in the SES API v2.

**Note**  
The following example assumes that you've already installed the AWS CLI. To install and configure the AWS CLI, see the [AWS Command Line Interface User Guide](https://docs.aws.amazon.com/cli/latest/userguide/).

At the command line, enter the following AWS CLI command. Replace {{amzn-s3-demo-bucket}} with the name of the Amazon S3 bucket and {{contacts.csv}} with the name of the Amazon S3 object.

```
aws sesv2 create-import-job --import-destination 'ContactListDestination={ContactListName=ExampleContactListName,ContactListImportAction=PUT}' --import-data-source S3Url="s3://{{amzn-s3-demo-bucket}}/{{contacts.csv}}",DataFormat=CSV
```

**Note**  
If more than one row has the same address, SES imports the first row and drops the later rows. SES ignores display names when it compares addresses, but it keeps plus tags. For example, `"Bob" <bob@example.com>` and `bob@example.com` are duplicates, but `bob+news@example.com` and `bob@example.com` aren't.

#### Validating addresses when you import contacts
<a name="configuring-list-management-import-validation"></a>

When you import contacts, SES can validate each address first with [Email Validation](email-validation.md). SES imports only the addresses whose confidence verdict meets your threshold.

For more information about the checks and confidence verdicts, see [Email Validation API](email-validation-api.md) and the [GetEmailAddressInsights](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_GetEmailAddressInsights.html) operation.

Validation works only with the `PUT` action. To validate addresses, add `EmailAddressValidation` to the import destination, as in the following AWS CLI command:

```
aws sesv2 create-import-job --import-destination 'ContactListDestination={ContactListName=ExampleContactListName,ContactListImportAction=PUT,EmailAddressValidation={Status=ENABLED,ConfidenceVerdictThreshold=MANAGED}}' --import-data-source S3Url="s3://{{amzn-s3-demo-bucket}}/{{contacts.csv}}",DataFormat=CSV
```

For `ConfidenceVerdictThreshold`, choose one of the following values:
+ `HIGH` – Imports only addresses with a high verdict.
+ `MEDIUM` – Imports addresses with a high or medium verdict.
+ `MANAGED` (default) – SES manages the threshold.

To validate addresses, the caller needs permission to call `CreateImportJob` and needs the following IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ses:GetEmailAddressInsights",
        "ses:GetSuppressedDestination"
      ],
      "Resource": "*"
    }
  ]
}
```

The failed records file lists the addresses that SES doesn't import. To get the file, call [GetImportJob](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_GetImportJob.html) and use the URL in `FailureInfo.FailedRecordsS3Url`.

**Important**  
Validation is a paid feature. SES bills each unique address that gets a verdict in an import job at the `GetEmailAddressInsights` (Email Validation) rate. For pricing, see [Amazon SES pricing](https://aws.amazon.com/ses/pricing/).

### Searching for contacts
<a name="configuring-list-management-search-contacts"></a>

To search by email address, topic, or other attributes, add an `AttributeFilter` to the `Filter` of a [ListContacts](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_ListContacts.html) request. To return attributes for the contacts that match an `AttributeFilter`, include `AttributesToGet` in the same request.

**Important**  
To search with `AttributeFilter` or to return attributes with `AttributesToGet`, you need permission for `ses:GetContact` on the contact list, in addition to `ses:ListContacts`.

The following table lists the attributes that you can search and their operators.


| Attribute | Description | Operators | 
| --- | --- | --- | 
| ses:email | The contact's email address. | EQUALS matches the whole address, including any plus tag. CONTAINS matches anywhere in the address, including @, ., and \+, and needs at least three characters. Also NOT\_EQUALS, NOT\_CONTAINS, EXISTS, and NOT\_EXISTS. | 
| ses:unsubscribeAll | Whether the contact unsubscribed from all topics. | IS\_TRUE, IS\_FALSE | 
| ses:contactExpiryTime | The time at or after which SES deletes a contact that it added when you sent email. This is 60 days after SES added the contact. Only these contacts have this attribute. | BEFORE, AFTER, EXISTS, NOT\_EXISTS | 
| ses:optedInTopics | The topics that the contact is opted in to, either explicitly or through the topic's default. | EQUALS, NOT\_EQUALS | 
| ses:optedOutTopics | The topics that the contact is opted out of. | EQUALS, NOT\_EQUALS | 
| Custom attributes | Attributes in your contact list's AttributesSchema, which you set with [CreateContactList](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateContactList.html) or [UpdateContactList](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_UpdateContactList.html). Each has a type of STRING, NUMBER, BOOLEAN, or DATE. | Depends on the type. See the following table. | 

The following table lists the operators for each custom attribute type.


| Type | Operators | 
| --- | --- | 
| STRING | EQUALS, NOT\_EQUALS, CONTAINS, NOT\_CONTAINS | 
| NUMBER | EQUALS, NOT\_EQUALS, GREATER\_THAN, GREATER\_THAN\_OR\_EQUAL, LESS\_THAN, LESS\_THAN\_OR\_EQUAL | 
| BOOLEAN | IS\_TRUE, IS\_FALSE | 
| DATE | BEFORE, AFTER | 
| Any type | EXISTS, NOT\_EXISTS | 

`NOT_EQUALS` and `NOT_CONTAINS` match only contacts that have the attribute. To include the other contacts too, combine the expression with `NOT_EXISTS` in a filter group that uses `OR`.

You can search only on attributes in the contact list's attribute schema. When a list has a schema, SES rejects contacts whose attributes aren't in the schema. When you add an attribute to the schema, it becomes searchable when its `Status` in the `AttributesSchemaDetails` of a `GetContactList` response changes from `PENDING` to `ACTIVE`.

An `AttributeFilter` combines up to five filter groups with `AND` or `OR`. Each filter group combines its expressions the same way, with up to 30 expressions in the filter. The following request finds contacts whose address contains `example.com` and who are opted in to the `Cycling` topic.

```json
{
    "ContactListName": "ExampleContactListName",
    "Filter": {
        "AttributeFilter": {
            "LogicalOperator": "AND",
            "FilterGroups": [
                {
                    "LogicalOperator": "AND",
                    "Expressions": [
                        {
                            "StringExpression": {
                                "AttributeName": "ses:email",
                                "Operator": "CONTAINS",
                                "Values": ["example.com"]
                            }
                        },
                        {
                            "StringExpression": {
                                "AttributeName": "ses:optedInTopics",
                                "Operator": "EQUALS",
                                "Values": ["Cycling"]
                            }
                        }
                    ]
                }
            ]
        }
    }
}
```

The following request finds contacts that SES deletes before January 15, 2027.

```json
{
    "ContactListName": "ExampleContactListName",
    "Filter": {
        "AttributeFilter": {
            "LogicalOperator": "AND",
            "FilterGroups": [
                {
                    "LogicalOperator": "AND",
                    "Expressions": [
                        {
                            "DateExpression": {
                                "AttributeName": "ses:contactExpiryTime",
                                "Operator": "BEFORE",
                                "Value": "2027-01-15T00:00:00Z"
                            }
                        }
                    ]
                }
            ]
        }
    }
}
```

To list the contacts who opted in to or out of a topic, you can also use a `TopicFilter` in a `ListContacts` request. You can't use `TopicFilter` and `AttributeFilter` in the same request. `AttributeFilter` supports the same topic filtering through `ses:optedInTopics` and `ses:optedOutTopics`.

```json
{
    "ContactListName": "ExampleContactListName",
    "Filter": {
        "FilteredStatus": "OPT_IN",
        "TopicFilter": {
            "TopicName": "Cycling",
            "UseDefaultIfPreferenceUnavailable": true
        }
    },
    "PageSize": 50
}
```

The `FilteredStatus` shows the subscription status for which you want to filter, which is either `OPT_IN` or `OPT_OUT`.

The `TopicFilter` is an optional filter which specifies which topic you want results for, and in the preceding example, that is *Cycling*.

`UseDefaultIfPreferenceUnavailable` can have a value of `true` or `false`. If `true`, SES uses the topic's default preference when the contact doesn't have an explicit preference for the topic. If `false`, only contacts with an explicitly set preference are considered for filtering.

## List management walkthrough with examples
<a name="configuring-list-management-list-contacts"></a>

The following walkthrough provides examples of how you can use list management to list your contacts, utilize `ListManagementOptions` to specify a contact list and topic name in your email, and how to insert unsubscribe links.

1. **List contacts by using the AWS CLI** – You can use the [ListContacts](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_ListContacts.html) operation to retrieve the contacts who subscribed to a topic. You can then send them email with the [SendEmail](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_SendEmail.html) operation.

   At the command line, enter the following command:

   ```
   aws sesv2 list-contacts --cli-input-json file://{{LIST-CONTACTS-JSON}}
   ```

   In the preceding command, replace {{LIST-CONTACTS-JSON}} with the path to your JSON file for your [ListContacts](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_ListContacts.html) request.

   For example requests, see [Searching for contacts](#configuring-list-management-search-contacts).

1. **Send mail with `ListManagementOptions` enabled** – To send email to each contact that you listed, use the [SendEmail](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_SendEmail.html) operation. Use the [ListManagementOptions](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_ListManagementOptions.html) header to specify your contact list and topic name.

   To use `ListManagementOptions` with the `SendEmail` operation, include the `contactListName` and `topicName` to which the email belongs (the `topicName` is optional):

   ```json
   ListManagementOptions:
       String contactListName
       String topicName
   ```

   To apply a contact list and topic to every email that you send with a configuration set, set them in the configuration set's `ContactListOptions`. You can't delete the contact list or remove the topic while a configuration set uses it.

   Sending with `ListManagementOptions` to a recipient who isn't on your contact list adds the recipient to the list. For an `ENABLED` topic, the new contact is opted in to the topic that you specify.

   To help you track who you recently sent to, SES records each recipient as a contact when you send with a topic whose `SubscriptionManagement` is `DISABLED`. SES doesn't add unsubscribe links or `List-Unsubscribe` headers, and doesn't subscribe the contact to any topic.

   Contacts that SES records this way are temporary: their `DefaultSubscriptionStatus` is `OPT_OUT`, and they expire after 60 days (`ContactExpiryTime`). Contacts that you create or import are permanent and use `INHERIT`, so they follow each topic's default subscription status. To keep a recorded contact, opt it in to a topic, or set its `DefaultSubscriptionStatus` to `INHERIT` with [UpdateContact](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_UpdateContact.html). SES adds a recipient only when:
   + The email has exactly one recipient (To, CC, and BCC together).
   + SES delivers the email.
   + Engagement (open or click) tracking is on, and the email has HTML content. For more information, see [Virtual Deliverability Manager settings](vdm-settings.md).

   SES issues a bounce event for a message that you send to an unsubscribed contact on your contact list. You don't need to update your `SendEmail` requests to avoid sending to contacts who have unsubscribed.

1. **Indicate the location for your unsubscribe links** – When utilizing [ListManagementOptions](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_ListManagementOptions.html), you can add unsubscribe footer links to your email. Use the `{{amazonSESUnsubscribeUrl}}` placeholder to specify where SES needs to insert the unsubscribe URL. Placeholder replacement is supported only for HTML and TEXT content types. You can include the placeholder two times maximum. If used more than two times, only the first two occurrences are replaced. For more information, see [Using subscription management](sending-email-subscription-management.md).

   Alternatively, if you're using the SMTP interface to send email, you can use the `X-SES-LIST-MANAGEMENT-OPTIONS` header to specify a list and topic name.

   To specify a list and topic name while sending email using the SMTP interface, add the following email header to your message:

   `X-SES-LIST-MANAGEMENT-OPTIONS: {contactListName}; topic={topicName}`