

# Connecting your AWS Marketplace accounts

A marketplace account connects an AWS account to your organization. The connection is a cross-account AWS Identity and Access Management (IAM) role. You deploy the role with an AWS CloudFormation stack, so you never enter access keys. You add the account in the **Add your marketplace account** wizard. For a seller account, the wizard has 3 steps: **General Information**, **Marketplace Settings**, and **Configure Repository**. For a buyer account, it has 2 steps: **Account Information** and **Buyer Settings**.

To start the wizard, open the organization's accounts page and choose the **Create account** card ("Connect a new cloud account").

## Before you begin: prepare the AWS seller account
<a name="connecting-your-account-before-begin-prepare-aws-seller"></a>

The AWS account must already be registered as an AWS Marketplace seller. To sell paid products, it also needs tax, banking, and disbursement details on file. You complete the steps in the following table in AWS Partner Central and the AWS Billing and Cost Management console. Then you return here to connect the account.


| Step | Where | Who needs it | 
| --- | --- | --- | 
| Register as a seller and create a public profile | AWS Partner Central | Everyone | 
| Complete the tax interview and add tax registration | Partner Central, then Billing and Cost Management | Paid products | 
| Add bank account information | Partner Central, Settings, Payment information | Paid products | 
| Set disbursement preferences | Partner Central, Settings, Payment information | Paid products | 
| Complete Know Your Customer (KYC) | Partner Central, Settings, Know Your Customer (KYC) | Sellers to buyers in Europe, the Middle East, and Africa (EMEA) or South Korea, and sellers registered in Japan | 
| Verify your bank account | Partner Central, Settings, Payment information | Disbursements through the AWS EMEA or Korea invoicing entity | 

Choose the AWS account carefully. After you list a product, you can't change its seller account. Paid products are available only to sellers based in eligible jurisdictions. For more information about eligibility and registration, see [Seller eligibility requirements](https://docs.aws.amazon.com/marketplace/latest/userguide/seller-eligibility.html) and [Registering as a seller on AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/seller-account-registering.html) in the AWS Marketplace Seller Guide.

## To connect a seller account
<a name="connecting-your-account-connect-seller-account"></a>

The **Add your marketplace account** wizard has 3 steps.

### Step 1: General Information
<a name="connecting-your-account-step-1-general-information"></a>

1. On the organization's accounts page, choose the **Create account** card. The **Add your marketplace account** wizard opens.

1. Enter a **Name** – Required. A descriptive name that identifies the account across your organization.

1. Confirm that the cloud is **AWS**.

1. Set the **Account Type** to **Seller**.

1. Choose **Continue**. **Back** returns to the previous page without saving.

### Step 2: Marketplace Settings
<a name="connecting-your-account-step-2-marketplace-settings"></a>

This step connects the AWS account through 4 numbered cards:

1. **Enter your Seller AWS Account ID** – Enter the 12-digit AWS account ID and choose **Confirm**. This generates the **External ID** and names the onboarding resources. The message "Fields updated successfully, continue to save your changes at the end" confirms it. To change a confirmed ID, choose the edit icon next to it. Confirming a new ID asks you to type **proceed** because it overwrites the generated values.

1. **Configure Cloud Formation** – "This will connect AWS Marketplace Storefront into your AWS account. Copy the External ID then click "Launch Stack"." Copy the **External ID**, then choose **Launch Stack**. The AWS CloudFormation console opens in a new tab with the template, the External ID, and a stack name beginning with **FeenixRole-** already filled in. Sign in to the Seller AWS account with privileges to create IAM roles, and deploy the stack.

1. **Seller Account Setup and Configuration** – After the stack completes, copy the role's Amazon Resource Name (ARN). The card explains where to find it: "The role ARN value can be found in the "Resources" tab, after clicking the "Physical ID" and viewing the summary section." Paste it into **Role ARN**. This field is required and must hold a valid ARN that begins with `arn:`. **Start Discovery** opens the Amazon EventBridge console for the connected account.

1. **Data Feed Configuration** – AWS Marketplace Storefront fills in the **Amazon S3 Bucket ARN** and **Amazon SNS Topic ARN** for you. Enter the **AWS KMS Key**, which is required. After the Role ARN and KMS key are in place, **Submit Data Feed Storage** becomes available. It opens the data feed configuration page of the AWS Marketplace Management Portal, where you submit these values.

Choose **Continue**.

### Step 3: Configure Repository
<a name="connecting-your-account-step-3-configure-repository"></a>

This step has the following fields:
+ **AWS MP Seller Terms & Conditions** – Record the **Accepted Date** and **Accepted by** for the AWS Marketplace seller terms, and your **Seller ID**. AWS Marketplace Storefront uses the Seller ID to create the procurement URL. The link **Click here to obtain your seller ID.** opens the AWS Marketplace Management Portal. **View Terms & Conditions** and **View Tiered Listing Fees** open the related AWS Marketplace pages.
+ **AWS Partner Network (APN) profile** – Record your APN details: **Accepted Date**, **Accepted by**, **AWS Competencies Obtained**, **ISV-Accelerate Program** (Yes or No), **Date Joined**, **ACE Eligible**, **AWS Account EDP** (Yes or No), **Commitment ($M)**, **Term (Years)**, and **Expiry Date**.
+ **Allowed currencies** – **US Dollar \| USD ($)** is always selected. You can also select **Euro \| EUR (€)**, **British Pound \| GBP (£)**, **Australian Dollar \| AUD (A$)**, and **Japanese Yen \| JPY (¥)**. Make sure the selection matches the bank disbursement methods in your AWS settings.

Choose **Create account** to finish. The message "Account created Successfully" confirms it, and the account opens. When you edit an existing account, the same 3 steps appear as tabs and the button is **Save Changes**.

## To connect a buyer account
<a name="connecting-your-account-connect-buyer-account"></a>

Before you begin, you need the AWS account's 12-digit AWS account ID and a browser session signed in to that account's AWS console.

### Step 1: Account Information
<a name="connecting-your-account-step-1-account-information"></a>

1. On the organization's accounts page, choose the **Create account** card. The **Add your marketplace account** wizard opens.

1. Enter a **Name** – Required. A descriptive name that identifies the account across your organization.

1. Confirm that the cloud is **AWS**.

1. Set the **Account Type** to **Buyer**. If **Buyer** isn't in the list, buyer accounts aren't turned on for your organization.

1. Choose **Continue**. **Back** returns to the previous page without saving.

### Step 2: Buyer Settings
<a name="connecting-your-account-step-2-buyer-settings"></a>

This step connects the AWS account through 3 numbered cards:

1. **Enter your Buyer AWS Account ID** – Enter the 12-digit AWS account ID and choose **Confirm**. This generates the **External ID** and names the onboarding resources. The message "Fields updated successfully, continue to save your changes at the end" confirms it. To change a confirmed ID, choose the edit icon next to it. Confirming a new ID asks you to type **proceed** because it overwrites the generated values.

1. **Configure Cloud Formation** – Copy the **External ID**, then choose **Launch Stack**. The AWS CloudFormation console opens in a new tab with the template, the External ID, and a stack name beginning with **FeenixRole-** already filled in. Sign in to the Buyer AWS account with privileges to create IAM roles, and deploy the stack.

1. **Buyer Account Setup and Configuration** – After the stack completes, copy the role's ARN. The card explains where to find it: "The role ARN value can be found in the "Resources" tab, after clicking the "Physical ID" and viewing the summary section." Paste it into **Role ARN**. This field is required and must hold a valid ARN that begins with `arn:`. **Start Discovery** opens the Amazon EventBridge console for the connected account.

Choose **Create Account** to finish. The message "Account created Successfully" confirms it, and the account opens.

## Account statuses
<a name="connecting-your-account-account-statuses-mean"></a>

The accounts page shows each account's connection state, as described in the following table.


| Status | What it means | 
| --- | --- | 
| Connected | The account is active and the cross-account role is working. | 
| Inactive | The account is saved but not yet connected. | 
| Updating | The connection is being processed. Wait a few minutes, then refresh the page. | 
| Disconnected | The connection could not be established or has stopped working. Edit the account and review the Role ARN and stack. | 