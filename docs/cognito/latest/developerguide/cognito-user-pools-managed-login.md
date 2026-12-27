

# User pool managed login

You can choose a web domain to host services for your user pool. When you add a domain, you get the following functions in your Amazon Cognito user pool, which together make up *managed login*.
+ An [authorization server](https://datatracker.ietf.org/doc/html/rfc6749#section-1.1) that acts as an identity provider (IdP) to applications that work with OAuth 2.0 and OpenID Connect (OIDC). The authorization server [routes requests](authorization-endpoint.md), [issues and manages JSON web tokens (JWTs)](token-endpoint.md), and [delivers user attribute information](userinfo-endpoint.md).
+ A ready-to-use user interface (UI) for authentication operations like sign-in, sign-out and password management. The *managed login pages* act as a web front end for authentication services.
+ A service provider (SP), or relying party (RP), to SAML 2.0 IdPs, OIDC IdPs, Facebook, Login with Amazon, Sign in with Apple, and Google.

The managed login pages are a collection of web interfaces for basic sign-up, sign-in, multi-factor authentication and password-reset activities in your user pool. They also connect users to one or more third-party identity providers (IdPs) when you want to give users a choice of sign-in option. Your app can invoke your managed login pages in users' browsers when you want to authenticate and authorize users.

For more information about constructing requests to managed login and hosted UI services, see [User pool endpoints and managed login reference](cognito-userpools-server-contract-reference.md).

Managed login supports step-up authentication with the `acr_values` and `max_age` parameters on the authorize and login endpoints. For more information, see the [authorize endpoint](authorization-endpoint.md#authorization-endpoint-step-up) and [login endpoint](login-endpoint.md#login-endpoint-step-up).

**Note**  
Amazon Cognito managed login doesn't support custom authentication with [custom authentication challenge Lambda triggers](user-pool-lambda-challenge.md).

**Topics**
+ [Setting up managed login with the Amazon Cognito console](#set-up-managed-login)
+ [Setting up managed login with AWS Amplify](#cognito-user-pools-app-integration-amplify)
+ [Viewing your sign-in page](#view-login-pages)
+ [Assign, update, and delete styles](#managed-login-branding-update)

## Setting up managed login with the Amazon Cognito console
<a name="set-up-managed-login"></a>

The first requirement for managed login is a user pool domain. In the user pools console, navigate to the **Domain** tab of your user pool and add a **Cognito domain** or a **custom domain**. You can also choose a domain during the process of creating a new user pool. For more information, see [Configuring a user pool domain](cognito-user-pools-assign-domain.md). When a domain is active in your user pool, all app clients serve public authentication pages on that domain.

When you create or modify a user pool domain, you set the **Branding version** for your domain to **Managed login**. The branding version applies to all app clients that use the sign-in pages at your domain. To compare managed login with the classic hosted UI, see [Choose a branding experience](cognito-set-up-sign-in-surface.md#managed-login-branding-choose).

The next step is to create an [app client](user-pool-settings-client-apps.md) from the **App clients** tab of your user pool. In the process of creating an app client, Amazon Cognito asks you for information about your application, then prompts you to select a **Return URL**. The return URL is also called the relying party (RP) URL, the redirect URI, and the callback URL. This is the URL that your application runs from, for example `https://www.example.com` or `myapp://example`.

Each app client displays a managed login *style*: a set of visual settings, such as image files and display options, that you design in the [branding editor](managed-login-brandingeditor.md). A style is a separate resource in your user pool, and several app clients can display one style. An app client must have a style before its managed login pages are available. For more information about the branding editor and the feature plans that support it, see [User pool feature plans](cognito-sign-in-feature-plans.md).

You can also customize managed login beyond its visual style. To display your managed login pages in your users' languages, see [Managed login localization](managed-login-localization.md). To display links to your terms of use and privacy policy when users sign up, see [Terms documents](managed-login-terms-documents.md).

After you configure a domain with the managed login branding version, an app client, and a style, your managed login pages become available on the internet.

**To set up managed login in the Amazon Cognito console**

1. Add a user pool domain. In the [Amazon Cognito console](https://console.aws.amazon.com/cognito/home), choose your user pool, open the **Domain** tab, and add a **Cognito domain** (prefix domain) or a **custom domain**. For more information, see [Configuring a user pool domain](cognito-user-pools-assign-domain.md).

1. Set the branding version for the domain to **Managed login**. When you create or modify the domain, choose **Managed login**. This choice applies to all app clients that use the domain.

1. Create an app client. On the **App clients** tab, create an [app client](user-pool-settings-client-apps.md) and set its return URL (also called the callback URL or redirect URI) to the URL that your application runs from.

1. Assign a style to your app client. In the **Managed login** menu, create a style and assign it to your app client, or assign an existing style. Then design the style in the branding editor. For more information, see [Assign, update, and delete styles](#managed-login-branding-update). The branding editor is available in a subset of feature plans; for more information, see [User pool feature plans](cognito-sign-in-feature-plans.md).

1. View your sign-in page. On the **Login pages** tab for your app client, choose **View login pages** to open your managed login pages.

## Setting up managed login with AWS Amplify
<a name="cognito-user-pools-app-integration-amplify"></a>

If you use AWS Amplify to add authentication to your web or mobile app, you can set up your managed login pages in the Amplify command line interface (CLI) and libraries in the Amplify framework. To add authentication to your app, add the `Auth` category to your project. Then, in your application, authenticate user pool users with Amplify client libraries.

You can invoke managed login pages for authentication or you can federate users through an authorization endpoint that redirects to an IdP. After a user successfully authenticates with the provider, Amplify creates a new user in your user pool and passes the user's tokens to your app.

The following examples show how to use AWS Amplify to set up managed login with social providers in your app.
+ [React](https://docs.amplify.aws/react/build-a-backend/auth/concepts/external-identity-providers/)
+ [Swift](https://docs.amplify.aws/swift/build-a-backend/auth/concepts/external-identity-providers/)
+ [Flutter](https://docs.amplify.aws/flutter/build-a-backend/auth/concepts/external-identity-providers/)
+ [Android](https://docs.amplify.aws/android/build-a-backend/auth/concepts/external-identity-providers/)

## Viewing your sign-in page
<a name="view-login-pages"></a>

In the Amazon Cognito console, choose the **View login pages** button in the **Login pages** tab for your app client under the **App clients** menu. This button takes you to a sign-in page in your user pool domain with the following basic parameters.
+ The app client id
+ An authorization code grant request
+ A request for all scopes that you have activated for the current app client
+ The first callback URL in the list for the current app client

The **View login page** button is useful when you want to test the basic functions of your managed login pages. Your login pages match the **Branding version** that you assigned to your [user pool domain](cognito-user-pools-assign-domain.md). You can customize your sign-in URL with additional and modified parameters. In most cases, the automatically generated parameters of the **View login page** link don’t fully match the needs of your app. In these cases, you must customize the URL that your app invokes when it signs in your users. For more information about sign-in parameter keys and values, see [User pool endpoints and managed login reference](cognito-userpools-server-contract-reference.md).

The sign-in webpage uses the following URL format. This example requests an authorization code grant with the `response_type=code` parameter.

```
https://{{<your domain>}}/oauth2/authorize?response_type={{code}}&client_id={{<your app client id>}}&redirect_uri={{<your relying-party url>}}
```

You can look up your user pool domain string from the **Domain** menu in your user pool. In the **App clients** menu, you can identify app client IDs, their callback URLs, their allowed scopes, and other configuration.

When you navigate to the `/oauth2/authorize` endpoint with your custom parameters, Amazon Cognito either redirects you to the `/oauth2/login` endpoint or, if you have an `identity_provider` or `idp_identifier` parameter, silently redirects you to your IdP sign-in page.

**Example request for an implicit grant**  
You can view your sign-in webpage with the following URL for the implicit grant where `response_type=token`. After a successful sign-in, Amazon Cognito returns user pool tokens to your web browser's address bar.

```
https://{{mydomain.auth.us-east-1.amazoncognito.com}}/oauth2/authorize?response_type=token&client_id={{1example23456789}}&redirect_uri={{https://mydomain.example.com}}
```

The identity and access tokens appear as parameters appended to your redirect URL.

The following is an example response from an implicit grant request.

```
https://{{mydomain.example.com}}/#id_token={{eyJraaBcDeF1234567890}}&access_token={{eyJraGhIjKlM1112131415}}&expires_in=3600&token_type=Bearer
```

## Assign, update, and delete styles
<a name="managed-login-branding-update"></a>

A style is the set of visual settings that managed login displays for an app client, and you design it in the [branding editor](managed-login-brandingeditor.md). This section explains how to assign styles to app clients, change which style an app client displays, and delete styles.

Treat a style and the app clients that display it as separate resources. You can create a style with no app clients, assign it to app clients later, and move app clients between styles without re-entering your settings. Because several app clients can display one style, an update to a shared style changes the managed login pages of all of them. You can assign a style to a maximum of 100 app clients. For more information about the limit, see [Amazon Cognito user pools resource quotas](quotas.md#resource-quotas-cup).

------
#### [ Amazon Cognito console ]

Work from the **Managed login** menu of your user pool when you want to change a style itself. The **Styles** table lists each style by name with the app clients that display it. Choose a style to rename it, to assign it to more app clients, or to remove app clients from it. To delete a style, choose it and choose **Delete style**.

**To assign a style to more app clients**

1. In your user pool, choose the **Managed login** menu. Under **Styles**, select the style that you want to share.

1. Under **App clients**, choose **Assign app clients**.

1. Select the app clients that you want to display the style.

1. Choose **Assign**.

The app clients that you assigned now display the style in managed login, and later updates to the style apply to all of them.

To stop an app client from displaying the style, select it under **App clients** and choose **Remove**. The app client then has no style, and its managed login pages are unavailable until you assign one.

Work from the app client when you want to change what one app client displays and not the style itself.

**To change the style of an app client**

1. In your user pool, choose the **App clients** menu and choose your app client.

1. On the **Login pages** tab, locate **Managed login style** and choose **Edit**.

1. Select the style that you want the app client to display. The styles available here are the styles in your user pool, so you can choose one that other app clients already display. You don't have to remove the current style first.

1. Choose **Save changes**. The managed login pages of the app client now render with the style that you chose. The style that the app client left remains in your user pool.

------
#### [ Amazon Cognito user pools API ]

Omit `ClientId` from your [CreateManagedLoginBranding](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_CreateManagedLoginBranding.html) request to create a style that no app client displays yet. The following is an example JSON request body that creates a named style with the default settings that Amazon Cognito provides:

```json
{
   "ManagedLoginBrandingName": "retail-apps",
   "UseCognitoProvidedValues": true,
   "UserPoolId": "us-east-1_EXAMPLE"
}
```

Replace the example values with your own:
+ `ManagedLoginBrandingName`: a name that identifies the style when you list the styles in your user pool.
+ `UseCognitoProvidedValues`: specifies whether the style applies the default settings that Amazon Cognito manages. When you set this to `true`, omit `Settings` and `Assets`.
+ `UserPoolId`: the ID of your user pool.

Record the `ManagedLoginBrandingId` from the response, then assign the style to each app client with an [AssociateManagedLoginBranding](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AssociateManagedLoginBranding.html) request. The following is an example JSON request body:

```json
{
   "ClientId": "1example23456789",
   "ManagedLoginBrandingId": "a1b2c3d4-5678-90ab-cdef-EXAMPLE11111",
   "UserPoolId": "us-east-1_EXAMPLE"
}
```

Replace the example values with your own:
+ `ClientId`: the ID of the app client that you want to display the style.
+ `ManagedLoginBrandingId`: the ID of the style, from the `CreateManagedLoginBranding` response.
+ `UserPoolId`: the ID of your user pool.

To change the style that an app client displays, send an `AssociateManagedLoginBranding` request with the other style's ID. Amazon Cognito reassigns the app client to the other style in one request. The app client keeps a style while you change it. You don't have to remove the current assignment first, and you don't have to delete and re-create a style.

To remove a style from an app client without replacing it, send a [DisassociateManagedLoginBranding](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_DisassociateManagedLoginBranding.html) request. The app client has no style until you assign one, and its managed login pages are unavailable.

`UpdateManagedLoginBranding` changes the settings of a style, not the app clients that display it.

------

**Note**  
You can delete a style that has no app clients or one app client. To delete a style that several app clients display, first remove the other assignments. This restriction prevents the deletion of a style from changing the managed login pages of app clients that you didn't intend to change.  
Deleting an app client doesn't delete the style that it displayed. The style remains in your user pool, and you can assign it to other app clients or delete it.

**Managed login authentication prompt times out**  
Amazon Cognito cancels authentication requests that do not complete within five minutes, and redirects the user to managed login. The page displays a `Something went wrong` error message.