

# Launching RCS in the United Kingdom

To launch your Rich Communication Services (RCS) agent in the United Kingdom with AWS End User Messaging SMS, you must submit a country launch registration using the `GB_RCS_LAUNCH_REGISTRATION` registration type. The UK has a multi-step out-of-band approval process that involves direct communication with multiple carriers and third-party verification services.

**Important**  
The UK approval process is more complex than it is for most other countries. Plan for additional time and make sure that your team is prepared to respond to emails from multiple parties. Read this entire section before submitting your registration.

## Registration form (console)
<a name="rcs-country-launch-gb-console"></a>

The UK launch registration uses a custom form with additional fields beyond the standard baseline. The registration form collects the following information:
+ **Brand information** – AWS End User Messaging SMS fills this information from your testing agent configuration.
+ **Use case selection** – Select the use case category for your RCS messaging.
+ **Company name** – Your registered company name as it appears on your official company registration (Companies House for UK companies).
+ **Industry** – The industry sector your company operates in.
+ **Registered company address** – Your company's registered address as shown on your official company registration (Companies House for UK companies). This field accepts up to 65 characters.
+ **Company registration number** – The registration number from your official company registration. For UK companies, enter your Companies House registration number. If your company is registered outside the UK, enter the registration number from your country's official company registry.
+ **Traffic origin** – Choose **LOCAL** if your message traffic originates from within the UK. Choose **INTERNATIONAL** if it originates from outside the UK. This field refers to where your message traffic originates, not where your company is registered.
+ **Screen recording** – A screen recording that demonstrates your RCS messaging experience. For detailed video requirements, see [Launch video requirements](rcs-compliance-video.md).
+ **Privacy policy and terms of service** – URLs to your privacy policy and terms of service pages.

**Note**  
Your company name and address must exactly match your official company registration. Discrepancies cause delays in the approval process.

Companies registered outside the UK can register. You don't need a UK entity. Enter the company name, registered address, and registration number from your official company registration in the country where it is registered.

## Getting carrier approvals (out-of-band requirement)
<a name="rcs-country-launch-gb-out-of-band"></a>

In addition to the console registration, you must complete a multi-step out-of-band approval process. Different carriers use different verification methods, and you receive emails from multiple parties. Your registration isn't fully approved until every carrier approves it.

### Step 1: Proactive brand approval email (Vodafone and Three)
<a name="rcs-country-launch-gb-step1"></a>

After you submit your registration in the AWS End User Messaging SMS console, you must send a proactive brand approval email to Three and Vodafone. This email authorizes these carriers to enable RCS messaging for your brand.

Send one email to `wholesalercs@vodafonethree.com`. This address covers both Vodafone and Three.

CC both `aws-end-user-messaging-rcs-approvals@amazon.com` and `rcs_registrations@infobip.com` on all emails you send as part of this process.

Use the following email template:

```
To: wholesalercs@vodafonethree.com
Subject: [Agent Name] RBM Brand approval
CC: aws-end-user-messaging-rcs-approvals@amazon.com, rcs_registrations@infobip.com

Approval for Agent: [Agent ID]

I at [Brand/Company Name] confirm that I am authorized to use the following
name: [Agent Name], logo and images, as shown in the attached image file(s)
for the RBM agent.

I hereby confirm that I give permission to Infobip to register this RBM agent
and use the logo for the purpose of sending RBM messages to users of Three and
Vodafone Network(s) on our behalf.

[Full Name]
[Job Title]
[Company Name]
```

You can find your `Agent ID` (RCS for Business ID) in the AWS End User Messaging SMS console. Choose **SMS**, **RCS agents**. Then select your agent and open the **Country launch status** tab. The **Launch Status by Country** section shows the `Agent ID` as the RCS for Business ID. The format is `{agent_name}_{unique_id}_agent`.

**Important**  
Attach both your agent logo and banner image to this email. The carriers use these images to validate your agent before they begin their checks. Without these images, the carriers cannot act on your email.

### Step 2: Google brand approval email (Sky and Lycamobile)
<a name="rcs-country-launch-gb-step2"></a>

For Sky and Lycamobile carriers, the brand point of contact listed in your registration receives a brand approval email directly from Google. You do not need to initiate this step. It happens automatically after you submit your registration.
+ Check your inbox for an email from `rbm-support-noreply@google.com` with the subject "Please approve brand use for RCS for Business agent: <Agent ID>".
+ The approval confirms that the agent information is correct and authorizes the agent to represent your brand.

To grant approval, reply to the email with the following statement. Replace [Brand Contact Name] with the name of your brand's point of contact:

```
I, [Brand Contact Name] as a company representative, grant Infobip the right to
operate an RCS for Business agent using the information specified in this email.
```

**Important**  
Make sure that your email system does not block or filter emails from the `@google.com` domain. Add this domain to your email allowlist before submitting your registration. If your email system blocks or filters this email, you miss the brand approval request from Google, and your registration cannot proceed until you locate and respond to it.

### Step 3: Brand Assure verification for BT and EE
<a name="rcs-country-launch-gb-step3"></a>

For BT and EE carrier approval, a third-party service called Brand Assure contacts your brand's point of contact directly. You do not need to initiate this step — it happens automatically after you submit your registration.
+ Brand Assure sends an email from `uksupport@brandassure.com` to the contact person listed in your registration.
+ The email contains instructions for verifying your brand identity for BT/EE.
+ Review all of the information in the email. If everything is correct and you are ready to authorize Infobip to represent your brand, select **Approve**.
+ If anything is incorrect, or you do not approve the request, select **Reject** and provide the reason.

**Important**  
Make sure that your email system does not block or filter emails from the `@brandassure.com` domain. Add this domain to your email allowlist before submitting your registration.

### Step 4: Aegis verification (O2)
<a name="rcs-country-launch-gb-step4"></a>

For O2 carrier approval, a third-party service called Aegis contacts your brand's point of contact directly. You do not need to initiate this step — it happens automatically after you submit your registration.
+ Aegis sends an email from `certify@aegismobile.com` with the subject "Action Required: Verify Your Email Address" to the contact person listed in your registration.
+ The email contains a two-factor authentication (2FA) PIN that you must use to complete the verification.
+ The 2FA PIN is valid for **7 days**. Aegis sends a reminder 48 hours before the PIN expires.
+ Brand vetting and verification remain valid for **45 days**. If you do not complete the 2FA verification within this period, resubmit the Brand Validation form.

**Important**  
Make sure that your email system does not block or filter emails from the `@aegismobile.com` domain. Add this domain to your email allowlist before submitting your registration. If your email system blocks the Aegis email or filters it to spam, you miss the 2FA PIN and the verification expires.

## Approval timeline
<a name="rcs-country-launch-gb-timeline"></a>

The UK approval process includes the following steps:

1. Submit the country launch registration in the AWS End User Messaging SMS console.

1. Send the proactive brand approval email for Vodafone and Three.

1. Approve the Google brand use email for Sky and Lycamobile (arrives automatically).

1. Respond to the Brand Assure email for BT and EE approval by choosing Approve or Reject (arrives automatically).

1. Complete the Aegis 2FA verification for O2 approval (arrives automatically).

1. Each carrier independently completes its review.

**Note**  
Because each carrier has an independent approval process, your agent might reach **PARTIAL** status, which means some carriers have approved your agent, before all carriers complete their review. You can begin sending RCS messages to recipients on approved carriers while waiting for remaining approvals.

For general compliance guidance that applies to all countries, see [RCS country launch compliance guide](rcs-country-launch-compliance.md).