

# Importing accounts

To add accounts to Account Mapping, you import them from a comma-separated values (CSV) file. Each row in the file is one account. Each row that passes validation creates one account mapping. We then match the account against the AWS database. The file can be up to 50 MB and can contain up to 10,000 accounts. You can import up to 10,000 accounts per day.

## CSV template
<a name="account-import-csv-template"></a>

To make sure that your data imports correctly, download the CSV template from the **Import accounts** page. The template includes every supported column. Only the company name is required.

The following table lists the template columns, their formats, and example values.


| Column | Format | Description | Example | 
| --- | --- | --- | --- | 
| Partner Account Identifier | Up to 64 characters | Your own identifier for the account, such as its ID in your customer relationship management (CRM) system. | CRM-0001 | 
| Company Name (required) | Up to 120 characters | The name of the company. | Example Organization | 
| Website Url | 4 to 255 characters | The company's website. | https://example.com | 
| Domain | Up to 253 characters | The company's internet domain. | example.com | 
| Duns | Exactly 9 digits | The company's Data Universal Numbering System (DUNS) number, with no spaces or dashes. | 123456789 | 
| Parent Company Name | Up to 120 characters | The name of the company's parent company. | AnyCompany | 
| Industry | A supported industry | The company's industry. | Automotive | 
| Other Industry | Up to 255 characters | A description of the company's industry, if no supported industry fits. | Agricultural drones | 
| Street Address | Up to 255 characters | The company's street address. | 123 Any Street | 
| City | Up to 255 characters | The company's city. | Any Town | 
| Postal Code | Up to 20 characters | The company's postal code. | 98101 | 
| State Or Region | Text | The company's state or region. | WA | 
| Country Code | ISO 3166-1 alpha-2 code | The two-letter code for the company's country. | US | 
| Tags | Key=Value pairs separated by semicolons | Up to 50 tags for the account. Keys can have up to 128 characters, and values can have up to 256 characters. | Team=Sales;Region=West | 

## Import process
<a name="account-import-process"></a>

**To import accounts**

1. On the **Account Mapping** page, choose **Import accounts**.

1. Choose **Download CSV template**, and then add your accounts to the template.

1. For **Upload file**, choose **Choose file** and select your completed CSV file, or drop the file on the page.

1. Choose **Import accounts**. If some accounts fail validation, see [Fixing failed accounts](#account-import-errors).

After you submit the file, you can leave the page while we process it. To track the import, open the **Imports** tab.

If AWS Partner Central shows **Import limit reached**, wait for your current imports to finish, and then import the file again. Account Mapping limits include the number of active account mappings and the number of imports that run at the same time.

## Import status
<a name="account-import-status"></a>

The **Imports** tab lists each file that you imported. For each import, it shows the number of **Accounts in file**, **Accounts imported**, and **Accounts failed**. An import has one of the following statuses:


|  **Import status**  |  **Description**  | 
| --- | --- | 
| Submitted | We received the file and start processing it soon. | 
| In progress | We are processing the file. Account mappings appear in the import as we process them. | 
| Completed | We processed every account in the file. | 
| Uploaded with errors | Some accounts failed validation and weren't imported. The other accounts were imported. | 
| Failed | No accounts were imported. For example, the file couldn't be read. Check that the file is a CSV file that uses the template columns, and then import it again. | 

To see the accounts from one import, choose **View results** for the import. The results page shows the **Accounts** and **Insights** for that import only.

## Fixing failed accounts
<a name="account-import-errors"></a>

If some accounts in a file fail validation, download the error report. The report is a CSV file that lists each failed row with its row number, an error code, and a message that explains how to fix the value.

**To fix failed accounts**

1. On the **Imports** tab, select the import.

1. Choose **Download error report**.

1. Correct the failed accounts in your CSV file.

1. Import the corrected accounts again.