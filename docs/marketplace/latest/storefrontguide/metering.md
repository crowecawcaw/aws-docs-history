

# Metering

Metering in AWS Marketplace Storefront is where you report your customers' usage to AWS Marketplace. AWS uses these usage records to bill buyers for the usage-based (pay-as-you-go) dimensions in their agreements. A usage record is an amount reported against one dimension of one agreement, such as 500 API requests or 10 users.

This page applies to seller accounts.

**Topics**
+ [Agreements you can report usage for](#metering-send-usage)
+ [Ways to send usage](#metering-ways-send-usage)
+ [The Metering page](#metering-metering-page)
+ [How a usage record flows](#metering-usage-record-flow)
+ [Key rules](#metering-key-rules)
+ [Submitting usage for an agreement](#submitting-usage)
+ [Bulk metering import](#bulk-metering-import)
+ [Scheduled and recurring metering](#managing-scheduled-metering)
+ [Metering records and troubleshooting](#metering-records-troubleshooting)
+ [CPPO agreements](#cppo-agreements)
+ [Metering usage allocation tags](metering-usage-allocation-tags.md)
+ [Related topics](#metering-related)

## Agreements you can report usage for
<a name="metering-send-usage"></a>

You can send usage only for agreements that meet these conditions:
+ The agreement is Active and its end date hasn't passed.
+ The product is a software as a service (SaaS) Contract or SaaS Subscription.
+ The agreement includes usage-based pricing (dimensions with a price per unit).

These agreements are listed on the **Active Subscriptions** tab.

## Ways to send usage
<a name="metering-ways-send-usage"></a>
+ **One-time** – Sends the usage right away. Use it to report usage now.
+ **Scheduled** – Sends once, at a date and time you choose.
+ **Recurring** – Sends repeatedly on the interval and days you choose, until an end date or a number of submissions.
+ **Bulk import** – Sends many records from one CSV file, one record per row. AWS Marketplace Storefront checks each uploaded file before it uses the file. For more information about file checks, see [Secure file uploads](secure-file-uploads.md).

## The Metering page
<a name="metering-metering-page"></a>

To open the Metering page, choose **Metering** on the left menu. The page has the following tabs.
+ **Active Subscriptions** – Choose an agreement and submit usage, one-time or on a schedule.
+ **All** – Every usage record sent to AWS.
+ **Failed** – Records that were not successful.
+ **Verified** – Records AWS accepted.
+ **Scheduled** – View, edit, disable or activate, and delete scheduled and recurring meterings. This tab appears when metering scheduling is enabled for your organization.

**Add New** opens the bulk import options. **Export** downloads the records on the **All**, **Failed**, or **Verified** tab as a CSV file.

## How a usage record flows
<a name="metering-usage-record-flow"></a>

1. You submit usage: each record covers one agreement, one dimension, and one quantity.

1. The record is sent to AWS Marketplace. One-time and bulk records are sent immediately. Scheduled and recurring meterings are sent when they are due.

1. The record shows as pending until AWS responds, then successful (also shown on **Verified**) or failed (shown on **Failed**).

1. AWS bills the buyer for accepted usage at the dimension's price.

## Key rules
<a name="metering-key-rules"></a>
+ You can send one one-time record for each dimension of an agreement in each clock hour (UTC). If you send a second record in the same hour, submit it again in the next hour.
+ Each product and dimension can have one active schedule. To change it, edit or delete the existing schedule.
+ Quantities must be whole numbers.
+ Sent usage can't be undone. Disabling or deleting a schedule stops future submissions but doesn't cancel records already sent.
+ Recurring schedules stop on their own when they reach their end date or submission count, or when the agreement expires.

## Submitting usage for an agreement
<a name="submitting-usage"></a>

You report a customer's usage from the **Active Subscriptions** tab. To open it, choose **Metering** on the left menu. Then choose the **Active Subscriptions** tab, and select the agreement.

The tab lists every agreement you can meter. Each row shows the agreement and offer IDs, the buyer's and seller's account IDs, the product and offer names, dates, and renewal details. The search box filters by any of these, and the column menu shows more columns.

Selecting a row opens the agreement's details. They show its terms, metadata, the contract dimensions that the buyer bought, and scheduled payments for flexible payment schedule offers. They also show the usage dimensions that you can meter. You submit usage in that last section.

Sent usage can't be undone, and quantities are whole numbers.

### To send usage now (One-time)
<a name="submitting-usage-send-usage-now-one-time"></a>

1. Choose **Metering**, open **Active Subscriptions**, and select the agreement.

1. In **Additional usage fee (USD) outside of contract**, enter a **Quantity** for each dimension you are reporting. Leave the other dimensions empty. The Total shows the charge for what you entered (quantity times price, summed).

1. Choose **One-time**. The button is enabled after you enter at least one quantity.

1. In **Submit Metering**, type **confirm** and choose **Submit**.

The message **Metering submitted successfully** appears, and the record shows on the **All** tab as pending until AWS responds.

You can send one one-time record for each dimension of an agreement in each clock hour (UTC). The console refuses a second record in the same hour. It shows the message **A metering record for this customer, product and dimension was already submitted in the current hour. Please submit it again in the next hour.**

### To use the submission form
<a name="submitting-usage-use-submission-form"></a>

To open the submission form, choose **Schedule** on the agreement. The form can also send several dimensions in one submission:
+ **Product Title** and **Customer AWS Account ID** – Filled in from the agreement and read-only.
+ **Dimension API ID** – Required. Choose a usage dimension. The list doesn't offer dimensions that another card already uses.
+ **Quantity** – Required. A whole number, 1 or more.
+ **Schedule** – To send the record right away as a one-time record, keep it turned off. The one-per-hour rule applies. To send later, turn it on. For scheduling and recurrence, see [Scheduled and recurring metering](#managing-scheduled-metering).

To add a card for another dimension of the same agreement, choose **Add New**. You can add one card for each dimension, up to 25 cards, each with its own quantity and schedule settings. A delete icon appears on cards when there is more than one. All cards are submitted together.

To submit, choose **Submit**, then confirm in the **Submit metering request** dialog ("Are you sure you want to submit this metering request? This action cannot be undone."). The message **Metering request submitted** appears and you return to the **All** tab.

## Bulk metering import
<a name="bulk-metering-import"></a>

Bulk import sends many usage records to AWS Marketplace from one CSV file. Each row becomes one usage record and is sent immediately. Use it when you have many records across customers or dimensions. To send a few records for one agreement, or to send usage later or repeatedly, use the Active Subscriptions flow instead.

### The CSV file
<a name="bulk-metering-import-csv-file"></a>

The first row must contain these 4 headers, spelled exactly as shown. The columns can be in any order:
+ **Product Code** – The AWS Marketplace product code of the SaaS product.
+ **Customer Reference ID** – The customer identifier for the buyer's subscription.
+ **Dimension API ID** – The dimension's API identifier, as set on the product.
+ **Quantity** – The usage amount, a whole number.

Make sure every row has all 4 values filled in. The console reports rows that fail the checks and doesn't import them.

### To import a file
<a name="bulk-metering-import-import-file"></a>

1. Choose **Metering** in the left menu, then **Add New** and **Bulk import**. The import dialog opens and lists the accepted headers.

1. Choose **Upload CSV File**, and select your file. The console checks the file before it sends anything:
   + Wrong headers show **Invalid CSV file - Imported file does not have required headers**.
   + The console lists values that break a rule as errors. Correct the file and upload it again.
   + A valid file shows **Imported Successfully** and a preview table of the rows. **Clear** removes the file so that you can choose another.

1. Check the preview, then choose **Submit**.

The message **Bulk metering request submitted** confirms the send. To stop, close the dialog before choosing **Submit**.

### After you submit a bulk import
<a name="bulk-metering-import-happens-after-submit"></a>

The console makes each row a separate usage record and sends it to AWS right away. If AWS doesn't accept some rows, the console still creates and sends the others. Each record appears on the **All** tab with the bulk record type, as pending until AWS responds, then successful (also on **Verified**) or failed (also on **Failed**). Sent usage can't be undone.

## Scheduled and recurring metering
<a name="managing-scheduled-metering"></a>

A scheduled metering sends a usage record later. It sends once at a chosen time, or again and again on an interval. You create one from the submission form (see [Submitting usage for an agreement](#submitting-usage)) by turning on **Schedule**, and manage it on the **Scheduled** tab. The tab and the **Schedule** button appear when metering scheduling is enabled for your organization.

Each product and dimension can have one active schedule. If you create a second, the console refuses it and shows the message **A scheduled metering record for this product and dimension already exists. You can either edit the existing scheduled record or remove it to create a new one.**

### To schedule a one-off send
<a name="managing-scheduled-metering-schedule-one-off-send"></a>

1. On the submission form, turn on **Schedule**.

1. Choose the **Date and time** to send.

1. Leave **Recurring Schedule** off and choose **Submit**, then confirm.

The schedule appears on the **Scheduled** tab as ACTIVE. At the chosen time a record appears on the **All** tab, Records Submitted becomes 1, and the schedule's status changes to EXPIRED.

### To set up a recurring send
<a name="managing-scheduled-metering-set-up-recurring-send"></a>

1. Set up the schedule as described in the preceding procedure. The **Date and time** is when the first submission can happen.

1. Turn on **Recurring Schedule** (available when **Schedule** is on) and fill in:
   + **Repeat Every** – A number, 1 or more, with a unit of **Minutes**, **Hours**, **Days**, **Weeks**, or **Months**.
   + The day toggles (Mon through Sun) – Usage is sent only on the selected days, in your organization's time zone.
   + **Ends** – **On** an end date and time, or **After** a number of submissions.

1. Choose **Submit**, then confirm.

The console checks schedules every 5 minutes, so shorter intervals run at most every 5 minutes. It sends a submission when 3 things are true. The start time has passed, today is a selected day, and the interval has passed since the last submission. Each send adds a record on the **All** tab and increases Records Submitted. The schedule stops, with status EXPIRED, when it reaches its end date or submission count, or when the buyer's agreement ends.

### To manage schedules on the Scheduled tab
<a name="managing-scheduled-metering-manage-schedules-scheduled-tab"></a>

The tab lists each schedule with the agreement, buyer account, product, dimension, quantity, start time, status, and how many records it has submitted. The statuses are ACTIVE (running), DISABLE (paused by you), EXPIRED (finished), and ERROR. ERROR means that the last send to AWS failed. Check the record on the **Failed** tab.

Open a row's actions menu to choose:
+ **View** – A read-only summary of the schedule and its recurrence settings.
+ **Edit** – Change the schedule settings: date and time, recurrence, days, and how it ends. The product, customer, dimension, and quantity can't be changed. To change those, delete the schedule and create a new one. The message **Metering details updated successfully** confirms the save. Edit is unavailable for EXPIRED schedules.
+ **Disable** / **Activate** – Pause or resume the schedule. In **Confirm Status Change**, type **update me** and choose **Update**. The message **Metering status updated successfully** confirms it. While the schedule is disabled, the console sends no usage. It doesn't send the missed runs after you resume.
+ **Delete** – Remove the schedule permanently. In **Confirm Deletion**, type **delete me** and choose **Delete**. The message **Metering deleted successfully** confirms it. Records already sent to AWS stay on the **All** tab and aren't canceled.

## Metering records and troubleshooting
<a name="metering-records-troubleshooting"></a>

The **All**, **Failed**, and **Verified** tabs show every usage record sent to AWS Marketplace and the result AWS returned. The console creates a record each time it sends usage. That's one record for each dimension in a one-time submission, for each CSV row in a bulk import, and for each run of a scheduled or recurring metering. Usage that hasn't been sent yet appears on the **Scheduled** tab instead.
+ **All** – Every record, newest first.
+ **Failed** – Every record that isn't successful yet, including records still pending.
+ **Verified** – Records AWS accepted.

Each row shows when the record was sent (in your organization's time zone), the agreement, the customer, the product code, the status, and the record type (individual or bulk). Selecting a row opens a details panel with the customer reference, the raw result from AWS, the product code, dimension, quantity, submission time, and record type.

### Usage record statuses
<a name="metering-records-troubleshooting-statuses-mean"></a>
+ **Pending** – AWS hasn't confirmed the record yet. Wait a few minutes, and then refresh the page.
+ **Successful** – AWS accepted the usage for billing.
+ **Failed** – AWS did not accept the record, or the request couldn't reach AWS.

### To investigate a failed record
<a name="metering-records-troubleshooting-investigate-failed-record"></a>

1. Choose **Metering**, then the **Failed** tab. Rows still showing pending are being processed and don't need attention yet.

1. Select the failed row and read the status in the details panel. It shows the raw result from AWS. For example, CustomerNotSubscribed means that the buyer isn't subscribed to the product. DuplicateRecord means that the same usage was already sent.

1. Correct the cause (the buyer's subscription, the dimension or product code, or the account's AWS connection), and send the usage again from Active Subscriptions (one-time) or with a bulk import. The console doesn't resend records on its own.

### To export the records
<a name="metering-records-troubleshooting-export-records"></a>

**Export** (top right, next to the tabs) downloads the records on the current tab as a CSV file. It appears on the All, Failed, and Verified tabs. The file is built from the records already loaded on the page, so refresh the page first to include the latest results. Columns you hid in the table are left out of the file. The file name starts with "meterings" and includes your organization, account, and the date and time.

## CPPO agreements
<a name="cppo-agreements"></a>

The **CPPO Agreements** tab under **Metering** lists the agreements that buyers accepted through channel partner private offers (CPPOs) for your products. Its availability depends on your AWS Marketplace Storefront subscription.

Each row shows the **Product title**, **Buyer**, **Agreement ID**, **Start date**, **End date**, **Offer ID**, **Reseller name**, and **Estimated TCV** (total contract value). Choose an agreement to see its details.

## Related topics
<a name="metering-related"></a>
+ [Scheduled and recurring metering](#managing-scheduled-metering)
+ [Submitting usage for an agreement](#submitting-usage)
+ [Agreement tags](agreement-tags.md)