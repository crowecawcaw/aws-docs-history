

# Terms documents

You can configure the managed login pages of your Amazon Cognito user pool to display links to your **Terms of use** and **Privacy policy** documents when users sign up. When you set up both terms documents in your app client, users see the following text during sign-up: **By signing up, you agree to our Terms of use and Privacy policy.** The phrases **Terms of use** and **Privacy policy** appear in your managed login page, hyperlinked to your documents.

Terms documents support language-specific URLs that align with managed login localization. When users select a language with the `lang` query parameter, Amazon Cognito displays links to your terms documents in that language. If you haven't configured a URL for a specific language, Amazon Cognito uses the default URL that you configured for the app client.

To configure terms documents for your app client, navigate to the **Managed login** menu in your user pool. Under **Terms documents**, choose **Create terms document**.

------
#### [ Amazon Cognito console ]

**To create a terms document**

1. Navigate to your user pool and choose the **Managed login** menu. Locate **Terms documents**.

1. Choose **Create terms document**.

1. Select the app clients that you want to display the terms document. You can select more than one, or create the document without app clients and assign it later.

1. Enter a **Terms name**. This identifies your document in the console.

1. Under **Links**, choose a **Language** and enter the **URL** where you host your terms document in that language.

1. To add URLs for additional languages, choose **Add another**.

1. Choose **Create**.

**Note**  
You can assign a set of terms documents to a maximum of 100 app clients. For more information about the limit, see [Amazon Cognito user pools resource quotas](quotas.md#resource-quotas-cup).

------
#### [ Amazon Cognito user pools API ]

The following is an example [CreateTerms](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_CreateTerms.html) request body. It causes the sign-up page for app client `1example23456789` to render links for a French-language and a Portuguese-language (Brazil) version of the privacy policy when managed login is localized to that language. A separate request is required to set URLs for `terms-of-use` before managed login renders links at the sign-up page.

```json
{
   "ClientId": "1example23456789",
   "Enforcement": "NONE",
   "Links": { 
  "cognito:default" : "https://example.com/privacy/",
  "cognito:french" : "https://example.com/fr/privacy/",
  "cognito:portuguese-brazil" : "https://example.com/pt/privacy/"
   },
   "TermsName": "privacy-policy",
   "TermsSource": "LINK",
   "UserPoolId": "us-east-1_EXAMPLE"
}
```

------

**Note**  
You must create both a terms of use and a privacy policy document for your app client before Amazon Cognito displays terms documents in your managed login pages.

## Share one set of terms documents between app clients
<a name="managed-login-terms-documents-share"></a>

When several app clients in a user pool point users to the same terms of use and privacy policy, assign them one set of terms documents instead of maintaining a copy of your URLs for each one. A change to the URLs then applies to every app client that displays them. You can assign a set of terms documents to a maximum of 100 app clients. For more information about the limit, see [Amazon Cognito user pools resource quotas](quotas.md#resource-quotas-cup).

------
#### [ Amazon Cognito console ]

**To assign terms documents to more app clients**

1. In your user pool, choose the **Managed login** menu. Under **Terms documents**, choose the set of documents that you want to share.

1. Under **App clients**, choose **Assign app clients**.

1. Select the app clients that you want to display the documents, then choose **Assign**. The app clients that you assigned now link to the terms documents in their sign-up pages, and later updates to the URLs apply to all of them.

To stop an app client from displaying the documents, select it under **App clients** and choose **Remove**.

Work from the app client when you want to change what one app client displays and not the documents themselves.

**To change the terms documents of an app client**

1. In your user pool, choose the **App clients** menu and choose your app client.

1. On the **Login pages** tab, locate **Terms documents** and choose **Edit**.

1. Choose the set of terms documents that you want the app client to display. The sets available here are the sets in your user pool, so you can choose one that other app clients already display.

1. Choose **Save changes**. The sign-up page of the app client now links to the terms documents that you chose. The set that the app client left remains in your user pool.

------
#### [ Amazon Cognito user pools API ]

Omit `ClientId` from your [CreateTerms](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_CreateTerms.html) request to create terms documents that no app client displays yet. Record the `TermsId` from the response, then assign the documents to each app client with an [AssociateTerms](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AssociateTerms.html) request. The following is an example JSON request body:

```json
{
   "ClientId": "1example23456789",
   "TermsId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
   "UserPoolId": "us-east-1_EXAMPLE"
}
```

Replace the example values with your own:
+ `ClientId`: the ID of the app client that you want to display the terms documents.
+ `TermsId`: the ID of the terms documents, from the `CreateTerms` response.
+ `UserPoolId`: the ID of your user pool.

An app client displays one set of terms documents for each `TermsName`—one `terms-of-use` document and one `privacy-policy` document. To move an app client to a different set of documents with the same `TermsName`, send an `AssociateTerms` request with the other `TermsId`. To stop an app client from displaying a set of documents, send a [DisassociateTerms](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_DisassociateTerms.html) request. To find the app clients that display a set of documents, pass its ID to [ListTermsAssociations](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_ListTermsAssociations.html).

------

**Note**  
You can delete terms documents that have no app clients or one app client. To delete documents that several app clients display, first remove the other assignments. This restriction prevents the deletion of terms documents from changing the managed login pages of app clients that you didn't intend to change.  
You can't rename terms documents that more than one app client displays. To give an app client terms documents with a different name, assign it another set of documents. To change where the current documents point, update their links.  
Deleting an app client doesn't delete the terms documents that it displayed. The documents remain in your user pool, and you can assign them to other app clients or delete them.