

# Setting up SSO for your organization

Single sign-on (SSO) lets the members of your organization sign in with your company's identity provider (IdP). They don't need a separate email and password. For buyer sign-in to a storefront, see [Setting up SSO for a storefront](sso-storefront.md). For your organization, you can use 2 providers: **OKTA** and **Azure Entra ID**. The **GOOGLE** option also appears in the list. If you select it, you see the warning "This provider is not supported yet", and **Save** stays unavailable. Buyers can sign in to a storefront with Security Assertion Markup Language 2.0 (SAML 2.0). You set that up on each storefront's own SSO Configuration tab.

The **SSO Configuration** tab is in your organization's settings and is shown to Organization Owners.

Setting up SSO has 3 parts. Create an application in your identity provider. Enter its details on the **SSO Configuration** tab, and test it. Then your team signs in with SSO.

## Before you begin
<a name="setting-up-sso-before-begin"></a>
+ You need administrator access to your Okta or Microsoft Entra tenant.
+ Ask support for the sign-in redirect URI to use in your identity provider application. It is different for each environment.

## To create the application in Okta
<a name="setting-up-sso-create-application-okta"></a>

1. In the Okta Admin Console, go to **Applications** and create an app integration with the sign-in method **OIDC - OpenID Connect** and the application type **Web Application**.

1. Paste the redirect URI from support into **Sign-in redirect URIs**, assign the people or groups who need access, and save.

1. Copy the application's **Client ID** and **Client Secret** (both on the app's **General** tab) and your Okta domain, for example your-company.okta.com. You enter these in the configuration form.

## To create the application in Microsoft Entra ID
<a name="setting-up-sso-create-application-microsoft-entra-id"></a>

1. In the Azure portal, open **Microsoft Entra ID** and add an **App registration** with the platform **Web**, pasting the redirect URI from support.

1. On the app's **Overview** page, copy the **Application (client) ID** and the **Directory (tenant) ID**.

1. Create a client secret under **Client credentials** and copy its **Value** immediately: it is shown only once. Don't use the Secret ID.

1. Under **Token configuration**, add the optional ID-token claims email, family\_name, given\_name and upn, and turn on the Microsoft Graph email permission.

1. Under **API permissions**, add the delegated Microsoft Graph permissions openid, profile, email and User.Read, then grant admin consent.

## To configure SSO
<a name="setting-up-sso-configure-sso"></a>

1. On the **SSO Configuration** tab, turn on **Enable SSO** (Allow users to sign in using your organization's identity provider). The **Configuration** form opens.

1. **Identity Provider** – Select **OKTA** or **Azure Entra ID**.

1. **Client ID** – Required. From your identity provider application.

1. **Client Secret** – Required. The field hides the value as you type.

1. **Domain** – Shown only for **OKTA**. Your Okta domain.

1. **Tenant ID** – Shown only for **Azure Entra ID**. The Directory (tenant) ID.

1. Choose **Save**. The message "SSO configuration updated" confirms the save, and the status shows **Pending validation**.

## To test the connection
<a name="setting-up-sso-test-connection"></a>

1. Choose **Test Connection**. A sign-in window for your identity provider opens.

1. Sign in with an account from your identity provider. When the sign-in succeeds, the status changes to **Connected** and the form shows **Last connection check** with the date.

The status next to the **Configuration** heading has 3 values. **Pending validation** means that you saved the setup but haven't tested it yet. **Connected** means that the test sign-in worked. **Error on connection** means that the sign-in test didn't complete. For an error, review the values in your identity provider and in the form, and then test again.

## To change, turn off, or delete the configuration
<a name="setting-up-sso-change-turn-off-delete-configuration"></a>
+ To edit, choose the pencil icon, update the fields, and choose **Save**. The console never shows saved secrets again. The **Client ID** and **Client Secret** fields show placeholder characters, so enter both values again when you edit. Test the connection after saving.
+ To turn SSO off, choose the pencil icon, and then turn off the **Enable SSO** switch.

**Warning**  
Deleting the SSO configuration permanently removes the SSO connection. You can't undo this.

To delete the setup, choose the delete icon. In the **Delete SSO configuration** dialog ("This will permanently delete the SSO connection"), type **delete** and confirm. The message "SSO configuration deleted" confirms that it's gone.