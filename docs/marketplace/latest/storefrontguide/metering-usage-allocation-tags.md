

# Metering usage allocation tags

When you report metered usage, you can split the quantity into usage allocations. An allocation is a share of the total, such as 70 of 100 units. You can label each share with tags, such as `Department` = `Engineering`. The tags go to AWS Marketplace and appear in the buyer's AWS cost and usage reports, so the buyer can charge the cost to their own teams. Tags are optional. Buyers see them, so don't put anything in a tag that you don't want the customer to see. This page covers tagging usage in bulk, one at a time and on a schedule, and what happens afterwards.

## Finding the page
<a name="metering-usage-allocation-tags-finding-page"></a>

1. In your list of accounts, open the AWS account you report usage for.

1. Choose **Metering**.

1. Choose **Add New** > **Bulk import with tags** for a file, or open **Active Subscriptions** and choose an agreement to tag usage one record at a time.

## Required roles
<a name="metering-usage-allocation-tags-required-roles"></a>


| Your role | What you can do | 
| --- | --- | 
| Organization Owner or Admin | Submit usage with or without tags, see All, Failed, Verified and Scheduled, and change or delete scheduled records | 
| Account Admin on that AWS account | The same, for that AWS account | 
| Reporting Management | View only the Scheduled tab | 
| Any other role, including Viewer | Nothing on this page | 

If you don't see **Bulk import with tags** on the **Add New** menu, it isn't turned on for your organization.

To submit usage, the AWS account must also be connected: in your list of accounts, its status reads **Connected** or **Updating**.

## To tag usage in bulk
<a name="metering-usage-allocation-tags-tag-usage-bulk"></a>

1. On **Metering**, choose **Add New** and download **Multi-Row Template (with tags)** (one row per allocation, easiest to read) or **JSON Column Template (advanced)** (one row per record).

1. Fill in the file. Replace the sample products and customers, and replace or clear the sample timestamps, which are too old to pass. Save as CSV.

1. Choose **Add New** > **Bulk import with tags** and pick your file. Nothing is sent yet. Uploaded files are checked before they're used. For more information about file checks, see [Secure file uploads](secure-file-uploads.md).

1. The **Review metering records** dialog checks every record. If anything is wrong, it lists every error and you cannot submit. Fix the file and pick it again.

1. When every record passes, you see "All records valid" and a count of records, tagged records, allocations and tag keys. Expand a row to see each allocation and its tags.

1. Choose **Submit *N*** **records** (the label adds "(*N* with tags)" when records have tags). You see "Bulk metering request submitted".

**Cancel** closes the dialog and sends nothing.

### Choosing a file format
<a name="metering-usage-allocation-tags-file-format-should-use"></a>

The console works out the format from the file's header row. In **Multi-Row Template (with tags)** one row is one allocation. In **JSON Column Template (advanced)** one row is one record, with all its allocations in one cell.


| Column | Format | Required? | What to put | 
| --- | --- | --- | --- | 
| RecordId | Multi-Row | No | The same value on every row of one record. Those rows must match except for AllocatedQuantity and the tags. If blank, matching rows form one record | 
| Product Code, Dimension | Both | Yes | The product's code, and the dimension you are reporting | 
| CustomerIdentifier | Both | Yes | The customer's AWS Marketplace customer reference ID | 
| Quantity | Both | Yes | The record's total. A whole number greater than 0 | 
| Timestamp | Both | No | Blank means the time you submit. Otherwise a time less than 24 hours old, with a time zone, for example 2026-01-15T09:00:00Z | 
| AllocatedQuantity | Multi-Row | For tagged rows | This row's share of Quantity. Leave blank to send the record without tags | 
| Tag1\_Key and Tag1\_Value through Tag5\_Key and Tag5\_Value | Multi-Row | No | Up to 5 tags for this allocation. A value without a key is ignored | 
| UsageAllocations | JSON Column | For tagged rows | The record's allocations as JSON. Copy the sample row in the template. Leave empty to send the record without tags | 

For example, 100 units split 70 to Engineering and 30 to Finance is 2 Multi-Row rows with the same `RecordId` and `Quantity` 100. One has `AllocatedQuantity` 70 and `Department` = `Engineering` in `Tag1_Key` and `Tag1_Value`. The other has 30 and `Department` = `Finance`. The shares must add up to `Quantity`.

## To tag one-time usage
<a name="metering-usage-allocation-tags-tag-one-time-usage"></a>

1. On **Metering**, open **Active Subscriptions** and choose an agreement. The **Details** drawer opens.

1. Under **Additional usage fee (*currency*) outside of contract**, find the dimension, enter its total in **Quantity**, and choose **\+ Add usage allocations (optional)**. The first allocation starts with the whole total.

1. Lower the first allocation to its share (for example, 100 becomes 70).

1. Choose **Add another allocation** for each further share and enter its quantity.

1. For each allocation, choose **Add tag (*N*** **of 5 remaining)** and enter a key and a value. As you type a key, the console suggests keys this AWS account has used recently. The count on the button is for this allocation only. Across the whole record you can use at most 5 different keys.

1. Choose **One-time**, enter `confirm`, and choose **Submit**. You see "Metering submitted successfully". If an allocation breaks a rule (see [Limits](#metering-usage-allocation-tags-limits)), the console shows the first problem and sends nothing.

After you add allocations, **Quantity** shows their sum and you can't enter a value in it. The label "(matches quantity)" always shows, so check **Quantity** yourself before you submit.

To start again, choose **Remove all allocations**: the total stays in **Quantity**, and you can enter a value in it again. Removing the last allocation with its ✕ button resets **Quantity** to 0.

## To tag scheduled or recurring usage
<a name="metering-usage-allocation-tags-tag-scheduled-recurring-usage"></a>

1. In the agreement's **Details** drawer, choose **Schedule**. A separate **Schedule** form opens. Nothing you typed in the drawer is carried over.

1. On each dimension card, choose the **Dimension API ID**, then **\+ Add usage allocations (optional)**, and add allocations and tags as for one-time usage.

1. To report another dimension, choose **Add New** under the cards.

1. Turn on **Schedule** and choose when to send. If it is off, the card is sent as a one-time record.

1. For repeating usage, turn on **Recurring Schedule** (available when **Schedule** is on), set **Repeat Every**, pick the **Recurring** days, and set **Ends** (**On** a date or **After** a number of runs).

1. Choose **Submit**, then **Yes**. You see "Metering request submitted", and the console opens **All**.

Each run sends the same allocations and tags. The console saves each card as its own record. If it refuses one card, it still saves the others and shows the message for the first refused card. Create only the refused cards again. Within the same clock hour (UTC), the console refuses saved one-time cards as duplicates. After that hour, it sends them again, and they're reported twice. Scheduled cards that were saved stay refused as duplicates until their schedule ends.

## To change the tags on a scheduled record
<a name="metering-usage-allocation-tags-change-tags-scheduled-record"></a>

You cannot edit tags after you submit, on any record. Usage sent to AWS cannot be recalled. For a scheduled record that has not ended, you can **Disable** or **Activate** it (enter `update me` to confirm) or change its schedule with **Edit**. You can always **Delete** it. To change its tags, replace it:

1. Open one of the record's runs in **All** (one whose status is not **Submitted**) and note each allocation's quantity and tags under **Usage allocations**. Do this first: **Export** does not include tag keys or values.

1. On **Scheduled**, choose **Delete** and enter `delete me` to confirm. After you refresh the page, the record's past runs, and their tags, are gone from **All**, **Failed** and **Verified**. Usage already sent to AWS is not affected.

1. Create a new scheduled record with the new tags (see [To tag scheduled or recurring usage](#metering-usage-allocation-tags-tag-scheduled-recurring-usage)).

## Limits
<a name="metering-usage-allocation-tags-limits"></a>

The console checks these rules before you submit, and again when you submit.


| Rule | Limit | 
| --- | --- | 
| Allocations per record | Up to 2,500 | 
| Allocation quantity | A whole number greater than 0 | 
| Total of the allocations | Must equal the record's quantity exactly | 
| Different tag keys in one record | At most 5, counted across all of the record's allocations | 
| Tag keys in one allocation | Each key at most once | 
| Tags on 2 allocations in one record | Must differ. Allocations without tags can repeat | 
| Tag key | 1 to 100 characters. Case-sensitive: Department and department are 2 keys | 
| Tag value | 1 to 256 characters | 
| Characters in keys and values | A-Z, a-z, digits, space, and \+ - = . \_ : / @. No accented or non-Latin letters | 
| First character of a key or value | Not =, \+, - or @, even after leading spaces: -5 and  =total are refused | 
| Usage time in a bulk file | Less than 24 hours old and no more than 5 minutes ahead | 
| Records in one bulk file | At most 5,000 | 
| Dimension cards on the Schedule form | At most 25, and no more than the product's dimensions | 
| One-time usage from the drawer, or from the Schedule form with Schedule off | Once per customer, product and dimension in each clock hour (UTC). From the drawer, only the first dimension of each submission is checked, so this does not protect you if you submit several dimensions in one submission. Check All before you send usage again | 
| Scheduled records | One per agreement and dimension that has not ended, including a disabled one | 

## After you submit tagged usage
<a name="metering-usage-allocation-tags-happens-after-submit"></a>

1. The console sends each record to AWS Marketplace from your AWS account. In a bulk file, it sends each record on its own, so one refused record doesn't hold up the rest. From the drawer, it sends all the dimensions that you submit together in one request. If AWS rejects the allocations, a tag, or a timestamp, every dimension in that submission fails with the same **Status**. Only a per-record AWS status, such as CustomerNotSubscribed or DuplicateRecord, affects one dimension on its own.

1. The record appears in **All** after AWS responds, usually within a few minutes. Refresh the page if you do not see it yet. No email or notification is sent.

1. AWS Marketplace adds the allocations to the buyer's cost and usage reports.

Each record then shows one of these statuses:


| Status | Where it appears | What it means | What to do | 
| --- | --- | --- | --- | 
| Verified | All, Verified | AWS accepted the usage and its allocations | Nothing | 
| Failed | All, Failed | AWS refused the record. The reason is in Status in the record's details panel (choose the row) | Correct it and submit a new record | 
| Submitted | All, Failed | Despite the name, the record was not reported. AWS could not process it and it is not retried. Its details panel shows Status as Failed | Submit it again | 

On a recurring record, an earlier run's row can change from **Submitted** to **Failed** after a later run is sent. Either way, that earlier run was not reported.

The **Tags** column reads **No**, **Yes (1 allocation)** or **Yes (N allocations)**. Choose a row to open its details panel. There, **Usage allocations** lists each allocation's quantity and tags, as sent to AWS or as the console tried to send them. For a record with status **Submitted**, the panel doesn't show its tags. **Tags** reads **No**, even if the record went with tags.

## Messages you might see
<a name="metering-usage-allocation-tags-messages-may-see"></a>

Messages can appear at 4 points: when the console checks your file or form, when you submit, when you change a scheduled record, and after AWS responds.

### When the console checks your file or form
<a name="metering-usage-allocation-tags-console-checks-file-form"></a>


| What you see | What it means | What to do | 
| --- | --- | --- | 
| Could not parse the CSV file. Verify that the file is valid CSV and try again. | The file is not readable CSV | Save it again as CSV | 
| This file has no usage allocation tags. Use Bulk import for standard files. | The file has neither an AllocatedQuantity column nor a UsageAllocations column | Use Bulk import, or start from a tag template | 
| N validation errors (or 1 validation error), followed by a list | Some records in the file break the rules | Fix each listed record and pick the file again | 
| Row n (customer): UsageAllocations is not valid JSON. | The cell is not valid JSON, an allocation's quantity (qty) is not a whole number above 0, or a tag value is not in quotes (write "1234", not 1234) | Fix the cell to match the template | 
| Record id: rows sharing a RecordId must have identical CustomerIdentifier, Product Code, Dimension, Quantity, and Timestamp. | Rows with the same RecordId disagree on one of these columns | Make them match, or use different RecordId values | 
| Allocation n: duplicate tag combination. Aggregate usage for same-tag resources into one allocation. | Two allocations have exactly the same tags | Merge them into one allocation | 
| Record: Timestamp cannot be more than 24 hours in the past. | The usage is too old | Use a more recent time, or clear the cell | 

Other messages name the rule that they break, such as "Maximum 5 tag keys allowed per record. Found: 6." or "Allocation 2: Tag keys and values must not start with =, \+, - or @." For more information about the limits, see [Limits](#metering-usage-allocation-tags-limits). In a bulk file, each message starts with its record, such as "Record 1:" (Multi-Row) or "Row 1 (cust-acme-001):" (JSON Column).

### When you submit
<a name="metering-usage-allocation-tags-submit"></a>


| What you see | What it means | What to do | 
| --- | --- | --- | 
| Too many requests. Please try again in N seconds. | You submitted too often. In Bulk import with tags, a second notification also reads "Rate limit exceeded" | Wait that many seconds, then try again | 
| You don't have access to this account (when you open Metering) | The AWS account has metering records, and your role cannot see All, Failed and Verified, for example because you have Reporting Management | Use Scheduled. To submit usage, you need a required role. For more information about these roles, see [Required roles](#metering-usage-allocation-tags-required-roles). | 

**In Bulk import with tags.** Unless the message starts with `{'errors':`, nothing was sent.


| What you see | What it means | What to do | 
| --- | --- | --- | 
| Validation failed. | A problem in the submission, for example a timestamp now more than 24 hours old | Fix the file and submit it again | 
| A message that starts with {'errors':, listing errors and the records that passed. It might be cut off | Some records were refused. The others were accepted and might already have been sent | Check All, then submit only the refused records, or you might report the same usage twice | 
| At most 5000 metering rows can be submitted per request. | The file has more than 5,000 records | Split the file | 
| Usage allocation tags are not currently enabled. | Tags cannot be used at the moment | Submit without tags | 
| This feature is not available on your current plan. Please upgrade. | This feature isn't turned on for your organization. | No action on the console turns it on. | 
| Invalid Role Arn | The AWS account's connection to AWS Marketplace Storefront is not working | Connect the AWS account again. When its status reads Connected, submit again | 
| Account not found. | The AWS account is closed or no longer available | Check that you are on the right AWS account | 

**In the drawer or the Schedule form.** Most refusals show no message.


| What you see | What it means | What to do | 
| --- | --- | --- | 
| Nothing: the drawer or form stays open, or closes with no confirmation | The submission was refused, for example because tags cannot be used at the moment, or the AWS account is not connected | Check All. If nothing new is there and Bulk import with tags is on your Add New menu, send the same usage that way to see the reason (only for customers you identify by customer reference ID). If it is not on the menu, remove the allocations and submit again. If you had no allocations, check that the AWS account reads Connected | 
| A metering record for this customer, product and dimension was already submitted in the current hour. Submit it again in the next hour. | Usage for this customer, product and dimension was already sent this hour, even if AWS refused it | Submit it in the next hour. Check All first, so you do not send the same usage twice | 
| A scheduled metering record for this product and dimension already exists. You can either edit the existing scheduled record or remove it to create a new one. | A scheduled record for this dimension has not ended, even if it is disabled | Edit it, or delete it on Scheduled and create the new one | 
| Error submitting metering request | The drawer or Schedule form could not reach the console | Check All first, then try again | 

### When you change a scheduled record
<a name="metering-usage-allocation-tags-change-scheduled-record"></a>


| What you see | What it means | What to do | 
| --- | --- | --- | 
| Metering deleted successfully | The scheduled record was deleted | Nothing | 
| Failed to delete metering | The record was not deleted | Try again | 
| Metering status updated successfully | The record was disabled or activated | Nothing | 
| Failed to update metering status | The record's status did not change | Try again | 
| Metering details updated successfully | Your Edit changes were saved | Nothing | 
| Failed to update metering details | Your Edit changes were not saved | Try again | 

### After AWS answers
<a name="metering-usage-allocation-tags-after-aws-answers"></a>

These appear in **Status** in the record's details panel (choose the row). The **Status** column in the list shows only **Failed**.


| What you see | What it means | What to do | 
| --- | --- | --- | 
| AWS rejected the usage allocations for this record (InvalidUsageAllocationsException). Check that allocation quantities sum to the record quantity and tag limits are met. | AWS did not accept the allocations | Correct them and submit a new record | 
| AWS rejected a usage allocation tag for this record (InvalidTagException). Check tag key/value length and allowed characters. | AWS did not accept one of the tags | Correct the tag and submit a new record | 
| AWS rejected this metering record (code). | AWS refused the record, for the reason in the code | Correct the record, then submit a new one | 
| AWS rejected this metering record. Contact support if the issue persists. | The record could not be sent, and no AWS reason was given | Submit it again, and contact support if the issue persists | 
| An AWS status such as CustomerNotSubscribed or DuplicateRecord | AWS did not accept the record for that reason | For CustomerNotSubscribed, check the customer's subscription. For DuplicateRecord, AWS already has this usage, so do not send it again | 

## How your data is protected
<a name="metering-usage-allocation-tags-data-protected"></a>
+ In the **All**, **Failed** and **Verified** lists, only the roles that can submit usage can see tagged records. A **Reporting Management** user who has a link to a record's details page can open it and see its **Usage allocations**, including tag keys and values. **Reporting Management** users can also see the tag keys suggested for this AWS account, but not tag values. Some organization API keys can also submit and read metering records for your AWS accounts.
+ Tagged usage is sent through your AWS account's existing connection. Tags need no extra permissions.
+ AWS Marketplace Storefront stores tags with the rest of your metering data, with the same protection. As with the rest of your metering data, the people who run the console can see stored tags.
+ A validation message, or an AWS rejection saved in a record's **Status**, repeats at most the first 20 allowed characters of a tag key. The message that starts with `{'errors':` in **Bulk import with tags** can repeat your own accepted rows, including their tags.
+ No tag can start with `=`, `+`, `-` or `@`. This guards against a tag being run as a formula when the buyer opens their cost report in a spreadsheet.

## Notes
<a name="metering-usage-allocation-tags-notes"></a>
+ **Tags can be dropped without warning.** If the tag controls disappear from **Metering**, you can no longer send tags. Any record or scheduled run sent after that goes in full without tags, and **Tags** reads **No**.
+ **The Scheduled tab does not show tags.** **View** and **Edit** there show the dimension and quantity only. Tags appear in **All**, **Failed** and **Verified** after a run is sent.
+ **The CPPO Subscriptions tab has no allocation editor.** Usage you report from **CPPO Subscriptions** is sent without tags.
+ **A bulk file with tags identifies customers by customer reference ID only.** If your buyers are identified by AWS account ID, tag their usage one record at a time from **Active Subscriptions**, then check its status in **All**.
+ **Tag key suggestions** come from this AWS account's recent records, including failed ones but not deleted ones. Values are never suggested.
+ **These are not agreement tags.** The tags on an agreement's **Tags** card are not sent to AWS Marketplace and are not shown on your storefront. For more information about agreement tags, see [Agreement tags](agreement-tags.md).

## Related topics
<a name="metering-usage-allocation-tags-related"></a>
+ [Agreement tags](agreement-tags.md)
+ [Metering](metering.md)