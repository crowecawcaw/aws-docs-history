

# Set up your business profile

Before you can accept live payments and receive payouts, you set up your business profile and complete verification with Stripe. This chapter describes what you provide, how registration and payouts work, and how to share a business profile across apps. For your tax responsibilities, see [Taxes](taxes.md).

**Topics**
+ [Seller registration overview](#seller-registration-overview)
+ [Countries and territories where buyers can pay](buyer-countries.md)
+ [Information you provide](#seller-information)
+ [Share a business profile across apps](#business-profile-multi-app)
+ [Payments and payouts](#seller-payments-payouts)

## Seller registration overview
<a name="seller-registration-overview"></a>

AWS App Monetization is available to sellers in the United States. Your buyers can pay from more than 185 countries, and AWS App Monetization supports charging and issuing invoices in US dollars. For the countries and territories where buyers can pay, see [Countries and territories where buyers can pay](buyer-countries.md).

Each app has a payment registration. You can create a new registration for an app, or share one that you already created for another app. For more information, see [Share a business profile across apps](#business-profile-multi-app).

A live registration is required before you can publish paid plans or one-time prices and receive payouts. Sandbox needs its own lightweight registration for testing, which doesn't process real payments, so you can build and test your setup first.

US sellers provide a US tax registration number during registration. Provide an Employer Identification Number (EIN) for a business, or a Social Security number (SSN) for an individual.

## Information you provide
<a name="seller-information"></a>

Your business profile holds your legal details and your tax registrations. Have the following ready before you register:
+ **Business type** — Individual if you sell as yourself, or Registered business if you sell as a company.
+ **Legal name** — for a registered business, your name as registered with the IRS; for an individual, your full name as it appears on your tax records.
+ **Tax identification number** — your EIN if you're a registered business, or your SSN if you're an individual.
+ **Business contact email** — used to contact you about your account. It isn't shown to your customers. If you don't provide one, AWS App Monetization uses your support email.
+ **Business address** — street, city, state, and ZIP code. The country must be the United States; selling is available to United States businesses only.
+ **Tax registrations (optional)** — the US states and other countries where you're registered for tax, so that tax is calculated for buyers there. For more information, see [Tax registrations](tax-registrations.md).

You can update your business profile after you save it. However, you can't change your business type after you save the profile. If you need a different business type, create a new business profile.

### Invoice preferences
<a name="seller-invoice-preferences"></a>

Invoice preferences are the details that your customers see on their invoices. In the console, you set them in **Invoice preferences** on your app's **Payments and payouts** tab.
+ **Display name** — the business name that customers see on invoices, if it differs from your legal name, up to 255 characters.
+ **Business support email** — shown on your invoices so customers can reach you.
+ **Business support phone number** — shown on your invoices, up to 32 characters.
+ **Logo** — shown on your invoices. The logo must be a PNG or JPEG file, up to 100 KiB. After you upload a logo, you can replace it, but you can't download it again.

If other apps share the same payment registration, changes to your invoice preferences also apply to those apps.

## Share a business profile across apps
<a name="business-profile-multi-app"></a>

You can share one business profile, for an individual or a registered business, across several apps. When you register an app and you already have a business profile for another app, you choose whether to add a new business or use an existing one:
+ **Add a new business** — enter legal details that only this app uses.
+ **Use an existing business** — this app shares the legal details, tax registrations, and invoice preferences you already entered.

Through the API, you share a registration by calling `UpdateAppPaymentRegistration` for the new app with the `paymentRegistrationId` of the existing registration.

You can share a registration with more apps only after its status is `ACTIVE`. While verification is still in progress, or if it failed, you can't add more apps to the registration.

When you edit a business profile that other apps share, your saved changes also apply to those apps.

## Payments and payouts
<a name="seller-payments-payouts"></a>

To charge customers and receive your revenue, you set up payouts. AWS App Monetization works with Stripe to process credit card payments on your behalf and to send payouts to you. Your banking details are stored by Stripe, not by AWS App Monetization.

You must complete payout setup before you can publish a paid plan or a one-time price. You can publish a configuration that has only free plans and no one-time prices without it.

To complete payout setup, you open a hosted Stripe registration page. Through the API, `CreateAppPaymentRegistration` returns the page's URL, which expires, and you pass the URLs to return to when you finish or when the page expires.

To use Stripe, you complete a Know Your Customer (KYC) verification. Stripe verifies your identity and your business, and collects information such as:
+ Your legal name and date of birth
+ Your business name and tax identification number (EIN or SSN)
+ Your business address
+ Your bank account details for receiving payouts

Stripe might also request a government-issued identification document or additional documentation. Verification is usually near instant, but can take up to 72 hours in complex cases.

A registration has one of the following statuses:
+ `PENDING` — Onboarding hasn't completed yet.
+ `ACTIVE` — Onboarding is complete, and the registration can collect payments. You can publish paid plans and one-time prices, and receive payouts.
+ `FAILED` — Onboarding failed, and the registration can't collect payments.

After your registration is `ACTIVE`, you go live by publishing your app. Sandbox remains available, so you can continue to test changes after you go live. For more information, see [Set up and publish your app](getting-started.md#getting-started-flow).