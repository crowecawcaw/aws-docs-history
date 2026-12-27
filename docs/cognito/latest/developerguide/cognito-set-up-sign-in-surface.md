

# Setting up your sign-in surface

Before your users can authenticate, you set up the sign-in surface of your Amazon Cognito user pool. The sign-in surface is the domain, pages, and branding that your users sign in through. For managed login, that means a user pool domain to serve the pages and an app client that points to them, plus the branding you apply. This chapter covers:
+ **User pool domain**—the user pool domain that serves the hosted sign-in pages.
+ **Managed login**—the hosted sign-in pages, the branding editor, and what changes when you move an existing user pool from the classic hosted UI to managed login.

To decide between managed login, the user pools API, and federation in the first place, see [Choose your authentication approach](cognito-authentication-approach.md). For the authentication flows themselves, see [Authentication with Amazon Cognito user pools](authentication.md).

You might want to provide a consistent user experience between your authentication service and your application. You can accomplish this goal either with custom forms and back-end API operations in an AWS SDK, or with managed login. Managed login and the classic hosted UI are web front ends for the component of your application that serves authentication with user pools. You can make these pages fit your brand with custom logos, backgrounds, and styles. You have two customization options: the *branding editor* for managed login, and *hosted UI (classic) branding* for the hosted UI. You can choose your preferred experience in the Amazon Cognito console and with user pool API operations.

**Branding editor**  
The [branding editor](managed-login-brandingeditor.md) is the newest customization option for the newest user pools UI experience, [managed login](cognito-user-pools-managed-login.md). The branding editor provides an updated user experience with the most up-to-date authentication options. The branding editor is a no-code visual editor in the Amazon Cognito console for managed login assets and style. It's also a set of API operations for programmatic configuration of a large number of options. User pools that you configure with a [user pool domain](cognito-user-pools-assign-domain.md) and managed login automatically render the branding editor version of your login pages.

**Hosted UI (classic) branding**  
The [hosted UI (classic) branding experience](hosted-ui-classic-branding.md) provides a familiar user experience for previous adopters of Amazon Cognito user pools. Branding for the hosted UI is file-based. You upload a custom logo image and a cascading style sheet (CSS) file that sets values for a fixed set of style options. You can set these options in the Amazon Cognito console or with the [SetUICustomization](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_SetUICustomization.html) API operation. When the service launched, Amazon Cognito had only this option. User pools that you configure with a [user pool domain](cognito-user-pools-assign-domain.md) and the hosted UI branding version automatically render the classic version of your login pages. Your [feature plan](cognito-sign-in-feature-plans.md) might also support only the hosted UI.

**Note**  
The branding editor and the classic branding experience modify the visual properties of your hosted authentication service. Currently, you can't modify the text that's displayed on your managed login pages, except to apply localization into one of several languages. For more information about localization, see [Managed login localization](managed-login-localization.md).

The branding editor isn't available in all feature plans for user pools. For more information, see [User pool feature plans](cognito-sign-in-feature-plans.md).

## Choose a branding experience
<a name="managed-login-branding-choose"></a>

In the Amazon Cognito console, new user pools default to the **Managed login** branding experience. User pools that you set up before managed login was available have **Hosted UI (classic)** branding. You can switch between managed login and hosted UI branding. When you change your **Branding version**, Amazon Cognito immediately applies the change to the user-interactive pages of your user pool domain. With the hosted UI, each app client displays its own CSS and logo settings, or the default settings of your user pool.

Each app client can display a distinct branding *style*, but a user pool domain serves either managed login or the hosted UI. With a style, you can assign a set of customization settings to app clients. You can assign one style to several app clients, so that a change to the style applies to all of them. You can set up one [custom domain](cognito-user-pools-add-custom-domain.md) and one [prefix domain](cognito-user-pools-assign-domain-prefix.md) per user pool. You can assign different branding versions to your custom and prefix domains. However, a prefix domain isn't fully functional when you also have a custom domain—the `.well-known` OIDC discovery endpoints *only* present custom-domain paths. You can only use the prefix domain for operations that don't require endpoint discovery (`openid-configuration`) in a user pool with this configuration. Because of these properties of user pools, you can effectively choose one branding version per user pool.

With managed login, each app client in your user pool displays a style, and several app clients can share one style. For more information about how to assign styles to app clients, see [Assign, update, and delete styles](cognito-user-pools-managed-login.md#managed-login-branding-update).

## Things to know about managed login and the hosted UI
<a name="managed-login-things-to-know"></a>

**Managed login and hosted UI session cookie**  
When a user signs in with your login pages or a third-party provider, Amazon Cognito sets a cookie in their browser. With this cookie, users can sign in again with the same authentication method for one hour. When they sign in with their browser cookie, they get fresh tokens that last the duration specified in your app client configuration. Changes to user attributes or authentication factors have no effect on their ability to sign in again with their browser cookie.

Authentication with the session cookie doesn't reset the cookie duration. The duration starts at the user's most recent successful interactive authentication. Users must sign in again if they attempt to access your sign-in pages after this duration ends.

To change how long users can reuse their managed login session, turn on session tracking for your user pool. Session tracking requires a managed login domain and the Essentials or Plus feature plan. You can then set the session duration for each app client. The classic hosted UI always uses a one-hour session cookie. For more information, see [Domain and app client requirements](managing-user-sessions.md#managing-user-sessions-requirements) and [Configure per-client SSO session validity](managing-user-sessions.md#managing-user-sessions-client-settings).

**Confirming user accounts and verifying user attributes**  
For user pool [local users](cognito-terms.md#terms-localuser), managed login and the hosted UI work best when you configure your user pool to **Allow Cognito to automatically send messages to verify and confirm**. When you enable this setting, Amazon Cognito sends a message with a confirmation code to users who sign up. When you instead confirm users as a user pool administrator, your login pages display an error message after sign-up. In this state, Amazon Cognito has created the new user, but hasn't been able to send a verification message. You can still confirm users as an administrator, but they might contact your support desk after they encounter an error. For more information about administrative confirmation, see [Allowing users to sign up in your app but confirming them as a user pool administrator](signing-up-users-in-your-app.md#signing-up-users-in-your-app-and-confirming-them-as-admin).

**Managed login scope of operations**  
Managed login and the classic hosted UI support sign-up, sign-in, and password management. This includes completing sign-in with multi-factor authentication (MFA) and registration of webAuthn authenticators. Managed login doesn't support user self-service profile management like attribute changes and setting of MFA preference. You must implement profile management in your own application code. Managed login also doesn't provide the capacity to confirm attribute changes when you update email addresses and phone numbers as an administrator with the [AdminUpdateUserAttributes](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminUpdateUserAttributes.html) API operation.

**Viewing your changes to configuration**  
If you make style changes to your pages and they do not immediately appear, wait a few minutes and then refresh the page.

**Decoding user pool tokens**  
Amazon Cognito user pool tokens are signed using an RS256 algorithm. You can decode and verify user pool tokens using AWS Lambda. See [Decode and verify Amazon Cognito JWT tokens](https://github.com/awslabs/aws-support-tools/tree/master/Cognito/decode-verify-jwt) on GitHub.
<a name="managed-login-things-to-know-TLSversion"></a>
**TLS version**  
Managed login and hosted UI pages require encryption in transit. User pool domains that are provided by Amazon Cognito require that users' browsers negotiate a minimum TLS version of 1.2. Custom domains support browser connections with TLS version 1.2. The hosted UI (classic) **doesn't require** TLS 1.2 for custom domains, but the newer managed login **requires** TLS version 1.2 both for custom and prefix domains. Because Amazon Cognito manages the configuration of your domain services, you can't modify the TLS requirements of your user pool domain.

**CORS policies**  
Neither managed login nor the hosted UI support custom cross-origin resource sharing (CORS) origin policies. A CORS policy would prevent users from passing authentication parameters in their requests. Instead, implement a CORS policy in your application front end. Amazon Cognito returns an `Access-Control-Allow-Origin: *` response header to requests to the following endpoints.

1. [Token endpoint](token-endpoint.md)

1. [Revoke endpoint](revocation-endpoint.md)

1. [userInfo endpoint](userinfo-endpoint.md)

**Cookies**  
Managed login and the hosted UI set cookies in users' browsers. The cookies conform to the requirements of some browsers that sites not set third-party cookies. They are scoped only to your user pool endpoints and include the following:
+ An `XSRF-TOKEN` cookie for each request.
+ A `csrf-state` cookie for session consistency when a user is redirected.
+ A `csrf-state-legacy` cookie for session consistency, read by Amazon Cognito as a fallback when your browser doesn't have support for the `SameSite` attribute.
+ A `cognito` session cookie that preserves successful sign-in attempts for an hour.
+ A `lang` cookie that preserves a user's choice of [language localization](managed-login-localization.md) in managed login.
+ A `page-data` cookie that persists required data as a user navigates between managed login pages.

In iOS, you can [block all cookies](https://support.apple.com/en-us/105082). This setting isn't compatible with managed login or the hosted UI. To work with users who might enable this setting, build user pool authentication into a native iOS app with an AWS SDK. In this scenario, you can build your own session storage that isn't cookie-based.

**Effects of managed login version change**  
Consider the following effects of adding domains and setting the managed login version.
+ When you add a prefix domain, either with managed login or hosted UI (classic) branding, it can take up to 60 seconds before your login pages are available.
+ When you add a custom domain, either with managed login or hosted UI (classic) branding, it can take up to five minutes before your login pages are available.
+ When you change the branding version for your domain, it can take up to four minutes before your login pages are available in the new branding version.
+ When you switch between managed login and hosted UI (classic) branding, Amazon Cognito doesn't maintain user sessions. They must sign in again with the new interface. While session tracking is on, you can't change a domain to the classic hosted UI or create a classic hosted UI domain. For more information, see [Domain and app client requirements](managing-user-sessions.md#managing-user-sessions-requirements).

**Default style**  
When you create an app client in the AWS Management Console, Amazon Cognito automatically assigns a branding style to your app client. When you programmatically create an app client with the [CreateUserPoolClient](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_CreateUserPoolClient.html) operation, the app client has no style. Its managed login pages aren't available until you assign a style to it. To assign a style, create one for the app client with a [CreateManagedLoginBranding](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_CreateManagedLoginBranding.html) request. You can also assign an existing style with an [AssociateManagedLoginBranding](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AssociateManagedLoginBranding.html) request.