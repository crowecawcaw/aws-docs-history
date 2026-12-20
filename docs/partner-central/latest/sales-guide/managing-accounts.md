

# Managing accounts

Use the **Account Mapping** page in AWS Partner Central to find out which of your accounts are active in AWS. You import your account list as a comma-separated values (CSV) file, and we match each account against the AWS database. We enrich each matched account with AWS data, such as program eligibility, AWS Marketplace engagement score, AWS Marketplace solution score, and account planning qualification. Use the enrichment to decide which accounts to prioritize. For a qualified account, you can request a planning session with the AWS Seller.

Account Mapping works in four steps:

1. **Import your account list** – Upload a CSV file with one row for each account that you want to match.

1. **Match and enrich** – We match each account against the AWS database and add AWS data to each matched account.

1. **Review results** – Filter your accounts by status, and choose an account to view its full record and AWS enrichment.

1. **Take action** – Request planning sessions with AWS Sellers for qualified accounts. For your other accounts, use the AWS enrichment to plan outreach and demand generation.

The **Account Mapping** page has four tabs:
+ **Accounts** – Where you review your accounts, view an account's AWS enrichment, request a planning session, and delete accounts.
+ **Insights** – Where you see charts that summarize your enriched accounts.
+ **Session requests** – Where you track the planning session requests that you sent to AWS Sellers.
+ **Imports** – Where you track each file that you imported and download error reports.

## Prerequisites
<a name="accounts-prerequisites"></a>

Your organization must be ACE eligible to import accounts and view match results. If your organization isn't ACE eligible, the **Account Mapping** page shows **Not eligible for account mapping**. To check your organization's status, contact your partner development manager.

Your AWS Identity and Access Management (IAM) user or role needs permission to use Account Mapping. The `AWSPartnerCentralOpportunityManagement` and `AWSPartnerCentralFullAccess` managed policies grant these permissions.

## How we use your account list
<a name="accounts-privacy"></a>

Your account list stays private, and we use it only to match your accounts. The following rules apply to your account list:

Your account list is never shared with other AWS Partners.

We use your account list for matching only, and never to train or improve AI models.

We keep account mappings that have no match in your own scope. They stay in your list until you delete them.

## Account status
<a name="account-status"></a>

Each account on the **Accounts** tab has one of the following statuses:


|  **Account status**  |  **Description**  | 
| --- | --- | 
| Pending | We haven't finished matching the account. The status changes when matching completes. | 
| Enriched | We matched the account against the AWS database and added AWS data to it. Use the enrichment to prioritize outreach and to see whether the account qualifies for a planning session. | 
| Action required | The account needs attention before it can be enriched. Either required information is missing or not valid, or the account matches a customer that's already in your account list. Open the account to see what to do. | 
| No match found | We didn't find a match for the account. The account stays in your list, and we don't share it with AWS. | 

## Viewing an account
<a name="viewing-an-account"></a>

To view an account, choose its name on the **Accounts** tab. The account page shows the following information:
+ **Company details** and **Account details** – The information that you imported for the account.
+ **AWS enrichment** – The account's **Account planning qualification** and AWS Marketplace solution score, and the recommended **Next steps** for the account. Qualification can change as AWS data updates.
+ **AWS insights** – What we know about the matched customer, such as its industry, segment, geography, country, program eligibility, and AWS Marketplace engagement score. Scores are levels (high, medium, or low), not numbers.
+ **Tags** – The tags on the account.

If the account status is **Action required** because the account matches a customer that's already in your list, choose **View the matched account** to open that account.

## Tagging an account
<a name="tagging-an-account"></a>

A tag is a label that consists of a key and an optional value. Use tags to label your accounts, for example by team or region. An account can have up to 50 tags. You can add tags in the CSV file when you import accounts, or change them later on the account page.

**To change the tags on an account**

1. On the **Accounts** tab, choose the account name.

1. In the **Tags** section, choose **Manage tags**.

1. Add, change, or remove tags, and then choose **Save changes**.

## Deleting an account
<a name="deleting-an-account"></a>

Deleting an account permanently removes its account mapping. You can't undo a deletion. To restore the mapping, import the account again.

**To delete an account**

1. On the **Accounts** tab, select the account.

1. Choose **Delete**.

1. Enter **confirm**, and then choose **Delete**.

**Note**  
To correct the information for an account, delete the account, correct the row in your CSV file, and import it again. Importing a file again creates a new import. It doesn't update the accounts that you already imported.