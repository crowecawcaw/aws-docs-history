

# Two-factor authentication

Two-factor authentication (2FA) adds a second step to sign-in. After their password, each user enters a 6-digit code from an authenticator app on their phone. Examples are Google Authenticator, Microsoft Authenticator, and Authy. As an organization Owner, you turn it on for the whole organization. You don't set it up for each user. Members set it up the next time that they sign in.

**Important**  
There are no backup or recovery codes, and you can't reset 2FA in the console. If a user loses their authenticator app, they must contact awsmp-storefront-notifications@amazon.com. This address is also shown on every code screen. Keep more than one Owner in the organization. Then one lost phone can't lock you out of the security settings.

## To require two-factor authentication
<a name="security-settings-require-two-factor-authentication"></a>

Only the organization Owner sees the **Security** tab. The tab appears when two-factor authentication is available for the organization.

1. Open the organization's settings and choose the **Security** tab.

1. In **Security Settings**, turn on **Require Two-Factor Authentication for users**. As the setting explains, users set up an authenticator app the next time that they sign in. Setup takes about a minute, and it applies in all of their organizations.

1. Choose **Save**. The button is available after you change the switch. The message "Security settings saved successfully" confirms the change.

To stop requiring 2FA, turn the switch off and choose **Save**. Then AWS Marketplace Storefront removes each member's saved authenticator setup. The exception is a member whose other organization still requires 2FA. If you turn the requirement on again later, members scan a new QR code. They do it at their next sign-in.

## After you save the setting
<a name="security-settings-happens-after-save"></a>

After you save the setting, the following happens:
+ The requirement applies to every member who signs in with an email and password. It's checked at sign-in. Members who are already signed in continue their session. They set up 2FA the next time they sign in. In large organizations the change can take a few minutes to reach every member.
+ 2FA follows the person, not the organization. Say one of a user's organizations requires it. Then that user enters a code at every sign-in.
+ Owners of organizations where 2FA was turned on might see a one-time notice titled **Two-factor Authentication enabled**. It says that two-factor authentication is on for every member. It also says that you can turn it off in **Organization → Settings → Security**. Choose **Acknowledge** to close it. It doesn't come back.

## What your team sees at sign-in
<a name="security-settings-team-sees-at-sign"></a>

**First sign-in after 2FA is required (one-time setup):**

1. The user signs in with their email and password as usual.

1. A **Two-Factor Authentication** screen opens: "For your security, two-factor authentication (2FA) is required to access your account. Please scan the QR code below using a two-factor authentication app on your device (such as Google Authenticator, Authy, or Microsoft Authenticator)."

1. The user adds a new account in their authenticator app by scanning the QR code, then chooses **Continue**.

1. Under **Verification Code**, the user types or pastes the 6-digit code from the app. The console submits the code when the user enters the sixth digit, and the user is signed in. The back arrow returns to the QR code if they need to scan it again.

New team members who join by invitation go through the same QR code setup. They do it right after they set their password.

**Later sign-ins:** after the password, the screen asks the user to "Enter the 6-digit code from the authenticator app on your registered device." The user needs a code each time, because devices aren't remembered.

## Messages you might see
<a name="security-settings-messages-may-see"></a>

You might see the following messages:
+ "The username or password you provided is invalid." – Also appears when a 2FA code isn't accepted. Codes change every 30 seconds and each code can be used once. Wait for the app to show a new code, and enter it before it changes. Check that you are reading the entry for this account.
+ "Too many attempts. Please try again later." – Appears after repeated code entries. Stop entering codes, and sign in again later.
+ Codes are never accepted: the phone's clock is probably out of sync. Turn on automatic date and time on the phone, then try a new code.
+ Setup wasn't finished after scanning the QR code: a new QR code appears at the next sign-in. Delete the old entry from the authenticator app and scan the new code.