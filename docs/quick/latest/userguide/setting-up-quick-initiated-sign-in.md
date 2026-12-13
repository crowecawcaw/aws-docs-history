

# Setting up Quick-initiated sign-in

After you have finished configuring your identity provider with AWS Identity and Access Management (IAM), you can set up service provider–initiated sign in through AWS Quick Enterprise Edition. For Quick-initiated IAM federation to work, you need to authorize Quick to send the authentication request to your IdP. A Quick administrator can configure this by adding the following information provided by the IdP:
+ The IdP URL – Quick redirects users to this URL for authentication.
+ The relay state parameter – This parameter relays the state that the browser session was in when it was redirected for authentication. The IdP redirects the user back to the original state after authentication. The state is provided as a URL.

The following table shows the standard authentication URL and relay state parameter for redirecting the user to the Quick URL that you provide.


| Identity provider | Parameter | Authentication URL | 
| --- | --- | --- | 
| Auth0 |  `RelayState`  |  `https://<sub_domain>.auth0.com/samlp/<app_id>`  | 
| Google accounts |  `RelayState`  |  `https://accounts.google.com/o/saml2/initsso?idpid=<idp_id>&spid=<sp_id>&forceauthn=false` | 
| Microsoft Azure |  `RelayState`  |  `https://myapps.microsoft.com/signin/<app_name>/<app_id>?tenantId=<tenant_id>`  | 
| Okta |  `RelayState`  |  `https://<sub_domain>.okta.com/app/<app_name>/<app_id>/sso/saml`  | 
| PingFederate |  `TargetResource`  |  `https://<host>/idp/<idp_id>/startSSO.ping?PartnerSpId=<sp_id>`  | 
| PingOne |  `TargetResource`  |  `https://sso.connect.pingidentity.com/sso/sp/initsso?saasid=<app_id>&idpid=<idp_id>`  | 

AWS Quick supports connecting to one IdP per AWS account. The configuration page in AWS Quick provides you with test URLs based on your entries, so you can test the settings before you turn on the feature. AWS Quick also provides a parameter (`enable-sso=0`) that temporarily turns off AWS Quick-initiated IAM federation.

## How Quick-initiated sign-in works
<a name="federated-identities-sp-to-idp"></a>

In this scenario, your user initiates the sign-on process from an AWS Quick application portal without being signed on to the identity provider. In this case, the user has a federated account managed by a third-party IdP. The user might have a user account on Quick. Quick sends an authentication request to the IdP. After the user is authenticated, Quick opens. 

Beginning with the user signing into Quick, authentication flows through these steps:

1. The user opens Quick. At this point, the user isn't signed in to the IdP. 

1. The user attempts to sign in to AWS Quick.

1. AWS Quick redirects the user's input to the federation service and requests authentication.

1. The federation service and the IdP authenticate the user:

   1. The federation service requests authentication from the organization's identity store.

   1. The identity store authenticates the user and returns the authentication response to the federation service.

   1. When authentication is successful, the federation service posts the SAML assertion to the user's browser.

   1. The user's browser posts the SAML assertion to the AWS Sign-In SAML endpoint (`https://signin.aws.amazon.com/saml`). 

   1. AWS Sign-In receives the SAML request, processes the request, authenticates the user, and forwards the authentication token to the AWS Quick service.

1. AWS Quick accepts the authentication token from AWS and presents AWS Quick to the user.

From the user's perspective, the process happens transparently. The user starts at an AWS Quick application portal. AWS Quick negotiates authentication with your organization's federation service and AWS. AWS Quick opens, without the user needing to supply any additional credentials.

## To set up AWS Quick as a service provider that can initiate IAM federation for an existing IdP
<a name="qs-setup-sp"></a>

1. Make sure that you already have IAM federation set up in your IdP, in IAM, and AWS Quick. To test this setup, check if you can share a dashboard with another person in your company's domain.

1. Open AWS Quick, and choose **Manage account** from your profile menu at upper right.

   To perform this procedure, you need to be a AWS Quick administrator. If you aren't, you can't see **Manage account** under your profile menu.

1. Under **Identity**, choose **SSO** in the navigation pane.

1. For **Configuration**, **IdP URL**, enter the URL that your IdP provides to authenticate users.

1. For **IdP URL**, enter the parameter that your IdP provides to relay state, for example `RelayState`. The actual name of the parameter is provided by your IdP. 

1. <a name="sp-idp-test"></a>Test signing in:
   + To test signing in with your identity provider, use the custom URL provided in **Test starting with your IdP**. You should arrive at the start page for AWS Quick, for example https://quicksight.aws.amazon.com/sn/start.
   + To test signing in with AWS Quick first, use the custom URL provided in **Test the end-to-end experience**. The `enable-sso` parameter is appended to the URL. If `enable-sso=1`, IAM federation attempts to authenticate. If `enable-sso=0`, AWS Quick doesn't send the authentication request, and you sign in to AWS Quick as before. 

1. Choose **Save** to keep your settings.

## To enable service provider–initiated IAM federation IdP
<a name="qs-sp-enable"></a>

1. Make sure your IAM federation settings are configured and tested. If you're not sure about the configuration, test the connection by using the URLs from the previous procedure.

1. Open AWS Quick, and choose **Manage account** from your profile menu.

1. Under **Identity**, choose **SSO** in the navigation pane.

1. For **Status**, choose **ON**. 

1. Verify that it's working by disconnecting from your IdP and opening AWS Quick. 

## To disable service provider initiated IAM federation
<a name="qs-sp-disable"></a>

1. Open AWS Quick, and choose **Manage account** from your profile menu.

1. Under **Identity**, choose **SSO** in the navigation pane.

1. For **Status**, choose **OFF**. 