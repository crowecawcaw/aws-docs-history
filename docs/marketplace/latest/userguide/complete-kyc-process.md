

# Step 5: Complete seller verification

Seller verification confirms your business identity and banking details so AWS Marketplace can process your transactions and disbursements. It includes Know Your Customer (KYC) verification, which verifies your business and the people who represent, own, or control it. AWS Marketplace uses regional invoicing entities to manage local tax, reporting, disbursement, and compliance requirements. Each entity is subject to local laws and regulations, including EU anti-money laundering directives, Korean financial transaction reporting requirements, and Singapore payment services requirements. Disbursements are the payments sent to your bank account.

## When seller verification applies
<a name="when-kyc-applies"></a>

Your verification requirements depend on where your business is registered and where your buyers are located. Follow the verification options and next steps shown on the **Seller verification** page. The following sections explain the requirements for each region.

### If your business is registered in Japan
<a name="when-kyc-applies-japan"></a>

Sellers registered in Japan must complete **Japan Installment Sales Act verification** to sell on AWS Marketplace, regardless of where their buyers are located. This is required under Japanese law and is a separate, self-service process. See [Japan Installment Sales Act verification](#japan-isa-verification).

### If your business is registered in Singapore
<a name="when-kyc-applies-singapore"></a>

Sellers registered in Singapore must complete **Singapore business verification** to sell on AWS Marketplace, regardless of where their buyers are located. This is required for sellers registered in Singapore and is a separate, self-service process. See [Singapore business verification](#singapore-business-verification).

### If your business is registered in South Korea
<a name="when-kyc-applies-korea"></a>

To receive disbursements from the AWS South Korea invoicing entity, your business and bank account must be verified. Follow the verification options available in your seller settings:
+ **South Korea business and bank account verification:** Verify your business and bank account together in AWS Partner Central. See [South Korea business and bank account verification](#korea-business-verification).
+ **EMEA KYC verification through Amazon Payments Europe:** Completed EMEA KYC verification with the required bank account verification can also meet South Korea verification requirements. See [EMEA KYC verification requirements](#kyc-requirements).

You do not need to complete both verification processes to receive disbursements from the AWS South Korea invoicing entity.

If you have already submitted the South Korea business and bank account verification form, continue that process. Contact AWS Marketplace Seller Support before changing verification processes.

If you have already completed EMEA KYC verification, open the **Seller verification** page and find **South Korea** in the **Governed jurisdictions** table. Check **Disbursement status**, and complete any bank account verification requested.

If you use the South Korea business and bank account verification form and also want to use the AWS EMEA invoicing entity, complete the [EMEA KYC verification requirements](#kyc-requirements) separately.

### If your buyers are in Europe, the Middle East, and Africa (EMEA) or South Korea
<a name="when-kyc-applies-buyer-region"></a>

Verification is required to use the AWS Marketplace invoicing entities in the following regions:

1. Europe, Middle East, and Africa: transactions and disbursements

1. South Korea: disbursements

EMEA  
Complete EMEA KYC verification to use the AWS EMEA invoicing entity. Transactions through this entity are processed by Amazon Payments Europe, S.C.A. (APE), a licensed electronic money institution in Luxembourg. Until your business verification is complete, AWS Inc. is the invoicing entity for your transactions in this region. After it is complete, AWS EMEA SARL starts invoicing new subscriptions to your EMEA buyers, where applicable. Previously issued invoices and existing agreements continue to be invoiced by AWS Inc. See [EMEA KYC verification requirements](#kyc-requirements) for the requirements and steps.  
If your business is registered outside South Korea, you can request South Korea business verification in the same submission. See the **Provide jurisdiction preferences** step in [Complete EMEA business verification](#complete-kyc-process-steps).  
For a Channel Partner Private Offer (CPPO), both the Channel Partner and the independent software vendor (ISV) must be KYC verified to use AWS EMEA as the invoicing entity. If either party is not KYC verified, AWS Inc. is the default invoicing entity.  
For information about how the invoicing entity affects tax handling, see [Tax handling for AWS Marketplace sellers](https://aws.amazon.com/tax-help/marketplace-sellers/tax-grid/). For the full terms, see the [AWS Marketplace EMEA Agreement](https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/legal/approved/amazon-payments-europe-aws-marketplace-emea-agreement.pdf).

South Korea  
To receive disbursements from the AWS South Korea invoicing entity, complete business and bank account verification. If your business is registered in South Korea, see [If your business is registered in South Korea](#when-kyc-applies-korea). If your business is registered outside South Korea, follow the verification options and next steps shown in your seller settings.

**Sellers in India**  
This process doesn't apply to sellers in India, as they can only sell to buyers in India. For detailed information, see [Getting started as a seller in India](getting-started-seller-india.md).

**Verification email notifications**  
For EMEA KYC verification, status updates are sent to your AWS account root email address and the custom email address you provide during registration. Requests for more information are sent to the email address of your AWS account root user. Check that inbox for details of what to update. Add the people who manage your KYC verification to your custom email notifications so they receive status updates and requests. For more information, see [Adding or updating email addresses](email-notifications.md#adding-updating-email-addresses).  
For South Korea business and bank account verification, monitor the point-of-contact and business-contact email addresses entered in the verification form for identity-call invitations and requests for corrections.

## Japan Installment Sales Act verification
<a name="japan-isa-verification"></a>

Under Japan's Installment Sales Act, sellers registered in Japan must complete verification to sell on AWS Marketplace. This requirement is based on where your business is registered and is separate from EMEA KYC verification through Amazon Payments Europe. See [EMEA KYC verification requirements](#kyc-requirements). Complete Japan verification in AWS Partner Central.

**Interactive demo available in Japanese**  
To preview the verification screens before you begin, view the [interactive Japan Installment Sales Act verification demo](https://awsmarketplace.storylane.io/share/300dmygmsvyg). The demo walks through each step with screens shown in Japanese.

**What it verifies:** your business details and legal representative identity.

**Before you start:** your business registration number and business address are filled automatically from your **Tax settings** in the Billing console. If your tax registration is incomplete, the verification form is unavailable — complete your tax information in **Tax settings** first (you can also reach **Tax settings** from **Update tax registration** on the **Tax and invoices** page in AWS Partner Central), and then return to this page.

**To complete Japan verification**

1. Open the [Seller verification](https://us-east-1.console.aws.amazon.com/partnercentral/seller-verification) page in AWS Partner Central. You can also open it from the left navigation pane, under **Settings**.

1. Choose the **Japan verification** tab, and then locate **Japan Installment Sales Act verification**.

1. Choose **Start verification**. (If you have already verified, choose **Update verification** to make changes.)

1. **Step 1: Business details** — review your business information (registration number and address are pre-filled from your tax settings), add business information, and add any tags. Choose **Save and continue**.

1. **Step 2: Legal representative information** — enter the legal representative's personal and contact details. Choose **Save and continue**.

1. **Step 3: Review and submit** — review the information you've provided, and then choose **Submit**. You can choose **Edit** to return to a previous step.

You can leave the wizard at any time. If you have unsaved changes on a step, you're prompted to save them before navigating away; your saved progress is retained so you can resume where you left off.

After you submit, we review your submission, and you receive email notifications to your AWS account root email address and custom email address when your status changes. On the **Japan verification** tab, **Japan Installment Sales Act verification** shows these verification statuses:
+ **Not started** — you haven't begun verification.
+ **Under review** — your submission is being verified.
+ **Verified** — verification is complete.
+ **Action required** — more information is needed. Correct the issues shown and resubmit.
+ **Failed** — verification could not be completed. Contact AWS Marketplace Seller Support.

If you update your details after verification, submitting the changes starts reverification. Check your seller settings and email for updates.

## Singapore business verification
<a name="singapore-business-verification"></a>

Businesses registered in Singapore complete this verification in AWS Partner Central. Before you start, review [If your business is registered in Singapore](#when-kyc-applies-singapore). This process is separate from EMEA KYC verification through Amazon Payments Europe. See [EMEA KYC verification requirements](#kyc-requirements).

**Interactive demo available**  
To preview the verification screens before you begin, view the [interactive Singapore business verification demo](https://awsmarketplace.storylane.io/share/u6l2slrlj9mh).

**What it verifies:** your legal business name, registered business address, and business registration number.

**Before you start:** complete your Singapore tax registration in **Tax settings** in the Billing console. The verification form uses your legal business name, registered address, and business registration number from **Tax settings**. You cannot edit these details in the verification form. If your tax registration is incomplete, a banner on the **Seller verification** page asks you to complete it first. For Singapore tax requirements, see [Singapore tax requirements](provide-tax-information.md#singapore-tax-requirements), [AWS Marketplace Tax Help for Sellers on the AWS website](https://aws.amazon.com/tax-help/marketplace-sellers/), and [AWS Singapore FAQs](https://aws.amazon.com/legal/awssg/) on the AWS website.

**To complete Singapore business verification**

1. Open the [Seller verification](https://us-east-1.console.aws.amazon.com/partnercentral/seller-verification) page in AWS Partner Central. You can also open it from the left navigation pane, under **Settings**.

1. Choose the **Singapore verification** tab, and then locate **Singapore seller verification**.

1. Choose **Start verification**. The **Business verification** page opens.

1. Check that your legal business name, address, and business registration number match your registration documents. To correct any of them, update **Tax settings** first.

1. Choose **Submit**. To leave without submitting, choose **Cancel**.

After you submit, most verifications finish within a few minutes. You receive email notifications to your AWS account root email address and custom email address when your status changes. On the **Singapore verification** tab, **Singapore seller verification** shows these verification statuses:
+ **Not started**: you haven't begun verification.
+ **Under review**: your submission is being verified.
+ **Verified**: verification is complete. You can open the **Payment information** tab, add a bank account, and set disbursement preferences.
+ **Action required**: your details could not be verified. Correct your details in **Tax settings**, and then choose **Update verification** to resubmit.
+ **Failed**: verification could not be completed. Contact AWS Marketplace Seller Support.

Until your status is **Verified**, you cannot open the **Payment information** tab. If you change your legal business name, address, or business registration number after verification, choose **Update verification** to verify the new details.

After verification, you receive disbursements from the AWS Inc. invoicing entity to the bank account you choose. You can use a bank account located in Singapore. For more information, see [Step 4: Set disbursement preferences](set-disbursement-preferences.md).

## South Korea business and bank account verification
<a name="korea-business-verification"></a>

Businesses registered in South Korea can complete this verification process in AWS Partner Central. NHN KCP is the verification provider that reviews your business, representative, owner, and bank account information. Before you start, review [If your business is registered in South Korea](#when-kyc-applies-korea) for your verification options and requirements.

**Interactive demo available in Korean**  
To preview the verification screens before you begin, view the [interactive South Korea business and bank account verification demo](https://awsmarketplace.storylane.io/share/nml3qn2oaxy6). The demo shows verification screens in Korean.

**What it verifies:** your business, its representatives and owners, and the bank account you use to receive disbursements.

**Before you start:** complete your Korean tax registration in **Tax settings** in the Billing console.

The form fills in your business registration number (사업자등록번호) and registered business address from **Tax settings**. The number has 10 digits and appears as **Tax registration number (TRN)**. You cannot edit these details in the verification form.

Check that the number and address match your registration documents. To correct either one, update **Tax settings** and refresh the verification page before you submit. If you have already submitted an incorrect business registration number, contact AWS Marketplace Seller Support.

Set up your USD disbursement preference by selecting the bank account for your USD disbursements. Prepare a bankbook copy (통장 사본) for that account. For instructions, see [Step 4: Set disbursement preferences](set-disbursement-preferences.md).

### Prepare your documents
<a name="korea-verification-documents"></a>

The documents you need depend on your business and the people included in the form. Use the list below to prepare, and follow the requirements shown in your verification form:
+ **Business registration document:** select the document type that matches your business and upload it. The form accepts a business registration certificate (사업자등록증), unique identification number certificate (고유번호증), certificate of business registration (사업자등록증명원), or certificate of taxpayer identification number (납세번호증).
+ **Certificate of complete corporate registration (법인등기사항전부증명서, 법인등기부등본):** if requested, provide the complete certificate, issued within the last 3 months. Partial or view-only copies are not accepted.
+ **Identity documents (신분증):** provide the documents requested for the representative or point of contact completing verification. These depend on the person's nationality and residency.

  For a Korean contact, the form accepts a resident registration ID (주민등록증) or driver's license (운전면허증). For a foreign contact, it requests a passport (여권) and one of the following: foreigner registration ID (외국인등록증), permanent resident ID (영주증), or domestic residence report ID (외국국적동포 국내거소신고증).
+ **Letter of authorization (위임장):** your legal representative is the person authorized to represent your business. If a different person completes this verification process as the point of contact, use the [Letter of authorization (위임장) template for South Korea](#kyc-loa-template-korea) when the form requests an authorization document.
+ **Corporate seal certificate (법인인감증명서):** provide the certificate requested for each representative. It must have been issued within the last 3 months.
+ **Corporate seal stamp (법인 인감 도장):** if the form requests a separate seal image, upload a clear image of the seal impression that matches the certificate.
+ **Use seal certificate (사용인감계):** if you use a different seal (사용인감) instead of the registered corporate seal, provide this certificate as instructed in the form.
+ **Proof of actual owner (실제소유자 확인 서류):** provide documents showing who owns or controls the business registered as your AWS Marketplace seller. The form accepts a stockholders' list (주주명부), auditor's report (감사보고서), statement of changes in shareholders' equity (주식변동사항명세서), employee list (사원명부), or list of investors/contributors (출자자명부).

  If the form offers an exemption from individual owner details, upload the requested supporting documents. For an exemption based on DART financial reporting, upload the requested business or annual report (사업보고서, DART 공시). The verification team reviews your exemption and supporting documents.
+ **Bankbook copy (통장 사본):** provide the copy for the bank account selected for your USD disbursements.

Follow the instructions displayed with each upload. If a document contains a Korean resident registration number (주민등록번호), cover the last 7 digits as instructed. Documents must be clear and readable. The verification team can request additional documents after reviewing your submission.

### Letter of authorization (위임장) template for South Korea
<a name="kyc-loa-template-korea"></a>

If you are the point of contact completing South Korea business and bank account verification on behalf of your business's legal representative, use the following template when the form requests a letter of authorization (위임장). Replace the placeholders with your business, legal representative, and point of contact details, and enter the date.

For an individual, the legal representative must sign by hand. For a corporation, the legal representative must affix the corporate seal. If your business has joint representatives, all joint representatives must affix their corporate seals, and you must provide a corporate seal certificate (법인인감증명서) for each. If you affix a use seal (사용인감) instead, provide a use seal certificate (사용인감계) with the corporate seal certificate.

This South Korea verification process does not include authorized user verification.

For EMEA KYC verification through Amazon Payments Europe, use the [Letter of authorization template for EMEA KYC verification](#kyc-loa-template).

```
권한 위임장
(Power of Authority)

주식회사 엔에이치엔케이씨피 귀중
Attn: NHN KCP Corp

위임인 (Legal representative)
상호명 (Business name): **Enter business name**
사업자등록번호 (Business registration number): **Enter business registration number**
대표자명 (Legal representative name): **Enter legal representative name**

대리인 (Point of contact)
성명 (Point of contact name): **Enter point of contact's full name**
생년월일 (Date of birth): **Enter date of birth**
주소 (Address): **Enter address**
위임인과의 관계 (Relationship to legal representative): **Enter relationship**

위임내용 (Scope of authorization)
본 회사의 '자금세탁방지 고객확인 대리 행위'에 관한 일체의 권한
All authority related to acting on behalf of the company
for Anti-Money Laundering (AML) customer due diligence

날짜 (Date): **Year**년 **Month**월 **Day**일

위임인 (Legal representative): ______________________ (서명 / 인)
Legal representative signature/stamp
개인: 자필서명 / 법인: 법인인감도장 날인
Individual: handwritten signature / Corporation: corporate seal
```

### Complete South Korea verification
<a name="korea-verification-steps"></a>

If you have already submitted this verification form, continue that process. Contact AWS Marketplace Seller Support before changing verification processes. For your options, see [If your business is registered in South Korea](#when-kyc-applies-korea).

**Open the South Korea verification form**

1. Open the [Seller verification](https://us-east-1.console.aws.amazon.com/partnercentral/seller-verification) page in AWS Partner Central. You can also open it from the left navigation pane, under **Settings**.

1. Choose the **South Korea verification** tab, and then locate **South Korea KYC verification**. If your business is registered outside South Korea, choose **South Korea** in the **Governed jurisdictions** table instead.

1. Choose **Start verification** to begin or **Update verification** to continue an existing verification. You can also open the [South Korea verification form](https://us-east-1.console.aws.amazon.com/partnercentral/seller-verification/business-verification/KR?region=us-east-1) directly. Follow the verification options and next steps shown for your account.

The following steps describe a new verification. When updating a submitted verification, choose **Continue** where these steps say **Save and continue**, and follow any correction requests in the form. Your changes are sent only when you choose **Resubmit**.

**Complete the verification form**

1. On **Provide business details**, check the information from your tax settings. Enter the remaining business details and upload the requested documents. Choose **Save and continue**.

1. On **Provide representative information**, enter the details for each representative and contact requested by the form. Upload the required identity, seal, and authorization documents. Choose **Save and continue**.

1. On **Add beneficial owner information**, enter the requested details about the people who own or control your business (실제소유자), or select an exemption if it applies. Upload the required documents and choose **Save and continue**.

1. On **Verify bank account**, check that the last four digits match your USD disbursement account, and upload its bankbook copy (통장 사본). Choose **Save and continue**.

1. On **Review and submit**, check your information and documents. Choose **Edit** if you need to correct a previous step. When ready, choose **Submit**.

You can leave the form and return later to continue from your saved progress.

If you cannot start verification, or a message says your business registration number is already in use, contact AWS Marketplace Seller Support.

### After you submit
<a name="korea-verification-review"></a>

After you submit, the verification team reviews your information and documents. Check your seller settings for verification updates and requests for information. Review time varies, particularly if more documents or a video call are needed to verify identity.

On the **South Korea verification** tab, **South Korea KYC verification** can show these statuses:
+ **Not started** — verification has not started. Follow the available verification option.
+ **Under review** — verification is being reviewed. Check for requests in the form or email.
+ **Verified** — the card shows a completed verification status. Check your disbursement status for any remaining requirements.
+ **Action required** — follow the requested corrections, document uploads, or bank account verification steps.
+ **Failed** — verification could not be completed. Contact AWS Marketplace Seller Support.

To check your South Korea disbursement status, open the **Seller verification** page. In the **Governed jurisdictions** table, find **South Korea** and check **Disbursement status**. Choose the status to see what to do next. A **Verified** status on the verification card does not by itself confirm that disbursements are enabled.

NHN KCP may email the point of contact and business contact listed in your form to arrange a recorded video call. Check these email accounts, including their spam folders. If the form or seller settings show **Action required: Check your email**, check your registered business email address for a message from the sender address or domain shown in the alert and follow its instructions. If you receive a call invitation, schedule the call for your representative or point of contact and prepare the required identification.

During the call, the representative or point of contact shows their identification to the camera. When showing a resident registration ID (주민등록증), cover the last 7 digits of the resident registration number (주민등록번호), as instructed during the call.

If you are asked to make corrections, check the messages in your form and any verification email. Open your existing verification and correct the requested information or replace rejected documents. Check the requested changes for each affected representative and beneficial owner, then resubmit.

If the required action is unclear or you cannot make the change, contact AWS Marketplace Seller Support. Include the status and message shown in the form.

If the verification page displays **Verification could not be completed**, contact AWS Marketplace Seller Support.

### If you change your bank account
<a name="korea-verification-bank-changes"></a>

If you change the bank account selected for USD disbursements after business verification is complete, the new account must also be verified.

On the **South Korea verification** tab, choose **Update verification** for **South Korea KYC verification**, if available. If the form opens directly at **Verify bank account**, follow these steps:

1. On **Verify bank account**, check that the last four digits match your new USD disbursement account. Upload that account's bankbook copy (통장 사본).

1. Continue to **Review and submit**. Check the bank account information and choose **Submit**. You do not need to enter your approved business information again.

If the form shows the wrong account, check your USD disbursement preference and refresh the page. If the account still does not match, the bank step is unavailable, or you cannot submit, contact AWS Marketplace Seller Support.

## EMEA KYC verification requirements
<a name="kyc-requirements"></a>

EMEA KYC verification through Amazon Payments Europe requires information and documents to verify your business and the people who represent, own, or control it. Before you start, make sure you can monitor your AWS account root email address. The verification team sends status updates and requests to that address. For more information, see [Managing account communications](managing-account-communications.md) in [Managing your seller account](seller-account-management.md).

On the **EMEA KYC verification** page, the **KYC verification** section shows three steps:

Step 1: Business verification  
Provide your business details and documents, and the details and identity documents of your point of contact, legal representative, and owners. After AWS verifies your business, AWS EMEA SARL invoices new sales to your EMEA buyers. See [Complete EMEA business verification](#complete-kyc-process-steps).  
Provide identity and proof of address documents for these individuals. If someone is not legally authorized to represent the business, you might also need an authorization document on company letterhead, signed by a legal representative.

Step 2: Bank account verification  
Verify each bank account where you want to receive disbursements. Your EMEA disbursements are held until AWS verifies your bank account. You can start this step after your business verification is complete. See [Step 6: Complete bank account verification](complete-bank-verification.md).

Step 3: Authorized user verification (optional)  
Authorized users are people you nominate to manage your KYC and financial details, such as refunds, bank account details, and disbursement settings. Each authorized user completes their own verification before they get access. See [Managing authorized users for seller verification](managing-secondary-users.md).

**Important**  
Gather your proof of address, identity documents, letter of authorization, and bank account statement before you begin. Uploads must be in PDF, JPG, or PNG format and between 10 KB and 10 MB.  
All provided documents must be clear, legible, and on official letterhead where applicable. Business documents should be signed by a legal representative and issued within 180 days unless otherwise specified.  
The verification team can request additional information or documents after reviewing your submission. Follow the requirements shown in your form and any requests from the team.

## Complete EMEA business verification
<a name="complete-kyc-process-steps"></a>

Follow these steps for EMEA business verification through Amazon Payments Europe. To complete the South Korea verification form, follow [Complete South Korea verification](#korea-verification-steps). If your business is based in Singapore or Japan, complete that verification first, and then start EMEA verification.

**Note**  
For accepted document types, templates, and formatting requirements referenced throughout these steps, see the [Templates and best practices for completing the KYC process](#kyc-best-practices) section at the end of this page.  
When you submit, you agree to the [Amazon Payments Europe – AWS Marketplace EMEA Agreement](https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/legal/approved/amazon-payments-europe-aws-marketplace-emea-agreement.pdf). Review it before you begin.  
Each step saves your entries when you choose **Save and continue**, so you can leave and come back where you left off.

**Before you start:** add a disbursement preference in **Payment information**. You can't start verification without one.

1. Open the [Seller verification](https://us-east-1.console.aws.amazon.com/partnercentral/seller-verification) page in AWS Partner Central. You can also open it from the left navigation pane, under **Settings**.

1. In the **Account summary** section, confirm that the **Business location** that is shown is correct.
**Note**  
Your business location comes from the Billing console. To change it, update it there.

1. In the **Governed jurisdictions** table, choose **EMEA**.
**Note**  
The table shows the **AWS invoicing entity**, **KYC verification status**, **Transaction status**, and **Disbursement status** for each jurisdiction. It identifies the invoicing entity that issues your customer's invoices. If **Transaction status** or **Disbursement status** is **Blocked**, choose the status to see what to do next.

1. On the **EMEA KYC verification** page, review your **Invoicing entity** and **Verification summary**. Under **Business verification**, choose **Start verification**. If you already submitted, choose **Update verification**.

1. On **Provide business details**, enter your business information, and then choose **Save and continue**.
   + **Business type**: choose the legal structure of the business registered on this AWS account. If this account belongs to a subsidiary, choose the subsidiary's business type, not the parent company's.
   + **Registration number**: enter it exactly as it appears on your registration or incorporation document, and then upload that document as your **Business registration document**. For a business registered in the United States, if the document is older than 180 days, also include a certificate of good standing, certificate of status, or valid business license.
   + Business address: your legal business name and registered address come from **Tax settings** in the Billing console. To correct them, update **Tax settings**, and then refresh the page.
   + **Proof of address document**: choose the document type, and upload a document dated within the last 180 days that shows your business's legal name and the registered address. See [Accepted proof of address documents](#kyc-proof-of-address).
**Note**  
A registration extract is your company registration or incorporation document.
If you need to upload more than one document for a field, combine them into one file.

1. On **Provide point of contact details**, enter your details, and then choose **Save and continue**.
   + The point of contact is the person submitting this form. Enter your full name as it appears on your identity document. Enter names in Latin letters without accents.
   + Enter your residential address, and upload a document dated within the last 180 days that shows your name and home address.
   + Choose your identity document type, and upload a clear copy of your unexpired identity document with all four corners visible. If it has two sides, include both sides in one file. See [Accepted identity documents](#kyc-identity-documents).
   + Confirm that you are acting on behalf of your business.
**Note**  
The point of contact manages the AWS Marketplace account on behalf of your business. If this person does not have legal capacity to represent your business, you upload a letter of authorization in the next step.

1. On **Confirm legal representative**, choose one of the following, and then choose **Save and continue**:
   + **You're the legal representative**: you can make legally binding decisions for the business. Your point of contact details are reused.
   + **You're submitting on behalf of the legal representative**: enter the legal representative's details, residential address, proof of address, and identity document. Upload a **Letter of authorization from the legal representative** that authorizes you to submit the verification on the business's behalf. See [Letter of authorization template for EMEA KYC verification](#kyc-loa-template).

1. On **Provide ownership details**, enter your ownership information, and then choose **Save and continue**.
   + Under **Shareholder documents**, upload an **Ownership structure document**. It must be current and show the company's full ownership structure and each beneficial owner's ownership percentage. You can use a shareholder register or an ownership chart. See [Organization chart template](#kyc-org-chart).
   + Indicate whether the point of contact and the legal representative are beneficial owners. Choose **Yes** to reuse that person's details and documents.
   + Add every individual who directly or indirectly owns 25% or more of the business or otherwise controls it. If no one qualifies, add one **Senior manager**. Eligible roles are CEO, CFO, managing director, and president.
**Note**  
For a publicly listed company, add a senior manager, such as a chief executive officer, chief financial officer, managing director, or president.
**Ownership structure document (statute document):** This is a governing document for your company. It should include articles of association, bylaws, or the most recent share allotment document, such as a statement of capital, annual return, or share register. For a privately owned company, it should include the full names of each beneficial owner who directly or indirectly owns 25% or more of the shares. If this information is missing, provide an organization chart showing the entire structure of your business. See [Organization chart template](#kyc-org-chart). Requirements vary by country and legal entity type. Provide a document that most closely matches these descriptions.
Ensure these documents are signed by a legal representative, on company letterhead or stamped, and dated within 180 days. If more documents are needed, the verification team contacts you at your AWS account root email address and can provide an example template.

1. On **Provide jurisdiction preferences**, if you also need to receive disbursements from AWS South Korea, choose **Yes** to request South Korea business verification. Choose **No** for EMEA only. You can request South Korea verification later. This step appears only if your business is registered outside South Korea.

1. On **Review and submit**, check each section. Choose **Edit** to make changes.

1. Choose **Submit for verification**. Submitting confirms that you agree to the Amazon Payments Europe – AWS Marketplace EMEA Agreement.

Amazon Payments Europe reviews your submission. The **EMEA KYC verification** page shows one of these statuses:
+ **Not started**: verification has not been started.
+ **Under review**: your verification is being reviewed.
+ **Action required**: you need to provide more information. The page highlights the document or field to fix and, for document requests, shows the reason. A **Verification required by** banner shows your deadline and the days left. Upload the requested documents, and then choose **Resubmit**.
+ **Verified**: verification is complete.
+ **Failed**: verification did not pass. Contact AWS Marketplace Seller Support.
+ **Expired**: the deadline passed. A **Verification overdue** banner asks you to submit the outstanding information. Until we receive it, your ability to disburse funds or transact might be impacted in certain AWS Marketplace operators.

**Important**  
After your business is verified, verify the bank account that receives your disbursements. Until your bank account is verified, your ability to disburse funds might be impacted in certain AWS Marketplace operators. See [Step 6: Complete bank account verification](complete-bank-verification.md).

If you need to add authorized users who can manage KYC information and financial details, see [Managing authorized users for seller verification](managing-secondary-users.md) in [Managing your seller account](seller-account-management.md).

## Templates and best practices for completing the KYC process
<a name="kyc-best-practices"></a>

The following identity and proof-of-address document requirements describe the Amazon Payments Europe process. For documents requested in the South Korea business and bank account verification form, see [Prepare your documents](#korea-verification-documents). For a letter of authorization, use the [Letter of authorization template for EMEA KYC verification](#kyc-loa-template) for EMEA KYC verification or the [Letter of authorization (위임장) template for South Korea](#kyc-loa-template-korea) for the South Korea verification form.

### Accepted identity documents
<a name="kyc-identity-documents"></a>

Accepted identity documents: a passport or a national identity card. If the national identity card has no expiry date, upload a passport instead.

Requirements for identity documents:
+ Document copy/image must be high quality, in color, unobstructed, and legible.
+ File size must be between 10 KB and 10 MB.
+ Accepted formats: PDF, JPG, and PNG.
+ The document must be a copy of a government-issued ID document containing a photo and personal information.
+ The document must contain full name, date of birth, place of birth, and country of citizenship.
+ The document must not be expired.
+ If the identity document has two sides, both sides must be uploaded.
+ The signature page of the document should be provided, where applicable.

### Accepted proof of address documents
<a name="kyc-proof-of-address"></a>

The following documents are accepted as proof of address:
+ Utility bill (gas, water, electricity, TV, Internet, mobile phone, or landline)
+ Bank statement (documents issued by a financial services provider other than a bank, such as third-party providers or online digital banks, are not acceptable as proof of address)
+ Credit union or building society statement
+ Credit card statement or bill
+ Mortgage statement
+ Rent receipt from a local council or letting agent

Requirements for proof of address documents:
+ The proof of address must show the provider's logo.
+ The proof of address must be addressed to the corresponding person or legal entity (names should match the ID/legal document provided).
+ The full name and country of residence must be visible on the document. Other sensitive information such as account balance or card number can be covered.
+ The document must not be a screenshot.
+ The document must be dated within 180 days.

### Letter of authorization template for EMEA KYC verification
<a name="kyc-loa-template"></a>

For EMEA KYC verification through Amazon Payments Europe, use the following template when your verification form requests a letter of authorization. For the South Korea verification form, use the [Letter of authorization (위임장) template for South Korea](#kyc-loa-template-korea).

```
Letterhead of the company

POWER TO ACT ON BEHALF OF THE COMPANY
The undersigned **Enter Company name here** (herein after, the "Company"), duly represented
by (name, date of birth, and function) **add full name, date of birth, and function of the
signatory here**, confirms that **add full name of the Person of Contact here** is authorized
to open Amazon Web Services Marketplace account with Amazon Payments, accept the AWS
Marketplace related Agreement and Policies, have access to the Amazon Web Services
Marketplace account, initiate transactions in the name and on behalf of the Company and
approve new Secondary users added to the account and if required, grant them access to
update listings, respond to buyers and initiate refunds.

    Dated this:

    --------------------------------------------------------------------------
    Signed By:
```

### Organization chart template
<a name="kyc-org-chart"></a>

If requested, provide an organization chart showing the entire structure of your business with your statute document. The following example includes parent companies, subsidiaries, and beneficial owners:

![Example ownership chart showing parent companies and Sally Griffith's 39% indirect ownership. The following text describes the chart and its notes.](https://docs.aws.amazon.com/marketplace/latest/userguide/images/kyc-organization-chart.png)


In this example, three parent companies own the seller business:
+ General Partnership A owns 10%. Its partners are Mr John Smith and Company D. The chart includes the partners of a general partnership, including any parent company.
+ Company B owns 40%. Company E owns 80% of Company B, and Company F owns the other 20%. Company E has multiple shareholders, none of whom owns 25% or more of Company E.
+ Company C owns 50%. Company G owns 22% of Company C, and Company H owns the other 78%. Sally Griffith owns all of Company H. She therefore indirectly owns 39% of the seller business (50% × 78% × 100%).

The chart includes each company's registration number and country of incorporation. It also includes the state or province for companies in the United States or Canada.

The example's summary identifies Sally Griffith as a beneficial owner and gives her ownership percentage. It states that no other person directly or indirectly owns 25% or more of the seller business's shares. The notes describe beneficial owners as people who directly or indirectly own 25% or more of the shares or voting rights, or control the business through other means. The summary includes their full names, ownership percentages, and any information needed to explain the ownership structure.

The notes also describe a chart signed by a legal representative or senior managing official, such as a chief executive officer, chief financial officer, managing director, or president. The chart is dated within 180 days, includes the signer's full name, date, and position, and is printed on registered company letterhead or stamped with a registered company stamp.

### General best practices
<a name="kyc-general-best-practices"></a>

Consider these best practices when completing the KYC process:
+ Prepare the required documents before you start.
+ Use clear, legible documents that meet the date requirements for your verification process.
+ Provide consistent information across all documents and verification steps.
+ Respond promptly to any requests for additional information or clarification.
+ If you're unsure about any requirements, contact AWS Marketplace Seller Support for assistance.

## Next steps
<a name="next-steps-after-kyc"></a>

After completing EMEA business verification through Amazon Payments Europe, proceed to [Step 6: Complete bank account verification](complete-bank-verification.md). For the South Korea verification form, complete the business and bank account steps in [South Korea business and bank account verification](#korea-business-verification).